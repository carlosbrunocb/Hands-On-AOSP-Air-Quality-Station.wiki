# Introdução

Este projeto implementa uma Camada de Abstração de Hardware (HAL) customizada para integrar uma estação de monitoramento de qualidade do ar (baseada em ESP32) ao Android 14.

O projeto foi validado em dois ambientes:

- **Ambiente Simulado:** AOSP Genérico (Android 14) rodando no Emulador (**`x86_64`**).

- **Ambiente Real**: LineageOS 21 (Android 14) rodando no Motorola Moto G100 (**`nio`**).

# Parte 1: Ambiente de Desenvolvimento (AOSP Emulator)

Para validar a lógica da HAL sem depender de hardware físico imediato, criamos um dispositivo virtual personalizado herdando do ecossistema do Google.

## 1.1. Criação do Dispositivo (**`devtitans_emulator`**)

Em vez de modificar os arquivos originais do Google, criamos um novo produto que herda as configurações do **`sdk_phone_x86_64`**.

**Caminho:** device/devtitans/emulator/

- Regras de Produto e Herança (**`devtitans_emulator.mk`**)

Define o produto e herda as configurações base.

```text
# Herda as configurações do emulador (produto sdk_phone_x86_64)
$(call inherit-product, $(SRC_TARGET_DIR)/product/sdk_phone_x86_64.mk)

# Sobrescreve algumas variáveis com os dados do novo produto
PRODUCT_NAME := devtitans_emulator
PRODUCT_DEVICE := emulator
PRODUCT_BRAND := KrakenBrand
PRODUCT_MODEL := KrakenEmulator

# --- Integração da HAL AirQuality ---

# 1. Compilação dos Pacotes
PRODUCT_PACKAGES += \
    sensors.airquality \
    libjsoncpp \
    airquality_test

# 2. Copiar arquivos de configuração (Hals.conf)
# Nota: No emulador, muitas vezes o arquivo base de hals.conf pode não existir ou ser diferente.
# Vamos garantir que o nosso seja copiado.
PRODUCT_COPY_FILES += \
    device/devtitans/emulator/sensors/airquality/hals.conf:$(TARGET_COPY_OUT_VENDOR)/etc/sensors/hals.conf

# 3. Copiar Manifesto e Permissões (Se necessário)
PRODUCT_COPY_FILES += \
    device/devtitans/emulator/sensors/airquality/sensors_airquality.xml:$(TARGET_COPY_OUT_VENDOR)/etc/sensors/sensors_airquality.xml

```

- Registro e Validação (**`AndroidProducts.mk`**)

Registra o produto no menu **`lunch`**.

```text
COMMON_LUNCH_CHOICES := devtitans_emulator-eng
PRODUCT_MAKEFILES := $(LOCAL_DIR)/devtitans_emulator.mk

```

- Configuração e políticas de segurança (**`BoardConfig.mk`**)

```text
include build/make/target/board/emulator_x86_64/BoardConfig.mk

# Adiciona diretório de políticas SELinux customizadas
BOARD_VENDOR_SEPOLICY_DIRS += device/devtitans/emulator/sepolicy

# Permite que HALs usem sockets de rede (Necessário para a Feature Wi-Fi)
# Apenas para builds de engenharia (-eng/userdebug)
SELINUX_IGNORE_NEVERALLOWS := true

```

Agora para validar esta etápa, faça:

```bash
cd ~/aosp
source build/envsetup.sh
lunch devtitans_emulator-env
m -j16 # instrui o uso de 16 threads.

```

## 1.2. BONUS FEATURE: Integração via Wi-Fi


Durante a validação no emulador, optamos por também utilizar Sockets **`TCP (Wi-Fi)`** para comunicação entre o Android e o ESP32, além de USB Serial.

**O Problema dos Drivers no Kernel Goldfish**

Ao analisar o Kernel 6.1 pré-compilado do emulador (**`goldfish`**), verificamos que ele não possui os drivers necessários para conversores USB-Serial comuns (CP210x e CH341), usados na maioria das placas ESP32.

Executando diagnósticos no shell do emulador:

```bash
# Verificando configuração do Kernel
adb shell zcat /proc/config.gz | grep "CONFIG_USB_SERIAL_"

```

Resultado da Análise:

- **`CONFIG_USB_SERIAL_CP210X is not set`** (Falta suporte para ESP32 DevKit v1/Heltec)
- **`CONFIG_USB_SERIAL_CH341 is not set`** (Falta suporte para clones chineses)
- **`CONFIG_USB_ACM=m`** (formato built-in )
- **`CONFIG_USB_SERIAL_FTDI_SIO=m`** (formato built-in )

Como a placa de desenvolvimento utilizada (Heltec) usa o chip CP2104, o Kernel do emulador reconhece o evento USB (via passthrough do QEMU), mas não consegue carregar o driver (**`/dev/ttyACM0`** nunca aparece).

## 1.3 Recompilação do Kernel Goldfish (Suporte Nativo USB)

O Kernel padrão do emulador (**`goldfish`**) é uma imagem genérica (GKI) que não inclui drivers de conversão USB-Serial por padrão. Para habilitar o suporte a dispositivos ESP32 (CP210x, CH341) diretamente no boot, recompilamos o kernel alterando os drivers de módulos (**`=m`**) para embutidos (**`=y`**).

### 1.3.1. Preparando o Ambiente e Baixando o Código (Git/Repo)

Diferente do código do Android, o Kernel possui seu próprio manifesto e ferramentas de compilação (Clang/Bazel). Vamos baixar o branch **`common-android14-6.1`**.

```bash
# 1. Sair do diretório do AOSP e criar um diretório para o Kernel
cd ~
mkdir android-kernel
cd android-kernel

# 2. Inicializar o repositório do Kernel (Branch Android 14 - Kernel 6.1)
# O 'repo' aqui é essencial pois baixa o git do código fonte ("common") 
# E TAMBÉM as ferramentas de build (clang, build-tools, bazel) necessárias.
repo init -u https://android.googlesource.com/kernel/manifest -b common-android14-6.1

# 3. Baixar os arquivos (Isso pode demorar um pouco)
repo sync

```

> **Notas:** <br>
> Se você quisesse usar apenas `git clone` puro sem o `repo`, teria que clonar manualmente o repositório `common` e também os repositórios `prebuilts/clang/host/linux-x86` e `prebuilts/build-tools`, configurando o PATH manualmente. O método acima é o padrão oficial para garantir que a compilação funcione.

### 1.3.2. Aplicando o Patch de Drivers (Configuração)

O Android 14 utiliza o sistema GKI (Generic Kernel Image). Para a arquitetura **`x86_64`** (emulador), devemos editar o arquivo de configuração base.

- Localize o arquivo de configuração: **`common/arch/x86/configs/gki_defconfig`**

- Edite o arquivo:

```bash
nano common/arch/x86/configs/gki_defconfig

```
- Adicione/Altere as seguintes linhas para o final do arquivo: 

```bash
# --- Integração AirStation (Drivers USB Nativos) ---

# Habilita o subsistema core obrigatório para qualquer driver serial USB funcionar
CONFIG_USB_SERIAL=y

# Permite debug do Kernel e acesso ao terminal de boot via porta serial USB
CONFIG_USB_SERIAL_CONSOLE=y

# Driver de fallback para dispositivos compatíveis com CDC sem driver específico
CONFIG_USB_SERIAL_GENERIC=y

# Suporte genérico para dispositivos serial simples de diversos fabricantes (Google, HP, Motorola)
CONFIG_USB_SERIAL_SIMPLE=y

# Drivers ESP32 e Clones
CONFIG_USB_SERIAL_CP210X=y
CONFIG_USB_SERIAL_CH341=y
CONFIG_USB_ACM=y
CONFIG_USB_SERIAL_FTDI_SIO=y
```

Garante que estejam setadas como **`=y`** e não **`=m`** ou **`is not set`**. Além disso, não coloque os comentários no arquivo, o Bazel exige que o arquivo de configuração **`defconfig`** siga  uma ordem canônica para garantir consistência. Verifique o 1.3.3 para saber qual o bloco a ser copiado.

Foi identificado que o bazel, tem uma política bem rígida com a order em que os arquivos são escritos.

### 1.3.3. Compilando o Kernel (Bazel/Kleaf) e Resolução de Conflitos

O Android 14 utiliza o Bazel (via wrapper **`tools/bazel`**) para compilar o Kernel. O processo é rigoroso e requer atenção a dois pontos críticos que causaram falhas durante o desenvolvimento: a **ordenação canônica** do arquivo de configuração e a **lista de módulos** esperados.

A. Ajuste de Configuração (**`gki_defconfig`**)

O sistema de build exige que o arquivo **`common/arch/x86/configs/gki_defconfig`** siga uma ordem específica de dependências. Adicionar linhas no final do arquivo causará erro de validação (**`savedefconfig does not match`**).

Procedimento Correto:

- 1. Não adicione as linhas no final do arquivo.
- 2. Insira as configurações no meio do arquivo, logo após **`CONFIG_USB_SERIAL=y`**.
- 3. Respeite a ordem interna dos drivers (ex: **`CH341`** deve vir antes de **`CP210X`** na árvore alfabética do **`gki_defconfig`**).


Bloco a ser inserido (Linha ~476):

```bash
CONFIG_USB_SERIAL=y
CONFIG_USB_SERIAL_CONSOLE=y
CONFIG_USB_SERIAL_GENERIC=y
CONFIG_USB_SERIAL_SIMPLE=y
CONFIG_USB_SERIAL_CH341=y
CONFIG_USB_SERIAL_CP210X=y
CONFIG_USB_SERIAL_FTDI_SIO=y

```

B. Ajuste de Módulos (**`modules.bzl`**)


Ao alterar os drivers de Módulo (**`=m`**) para Embutido (**`=y`**), os arquivos **`.ko`** (ex: **`cdc-acm.ko`**, **`usbserial.ko`**) deixam de ser gerados separadamente, pois agora fazem parte do binário principal **`bzImage`**.

No entanto, o Bazel possui uma "lista de verificação" de arquivos que ele espera encontrar. Se não removermos esses arquivos da lista, a compilação falhará com erro **`Unable to find drivers/....`**.

**Arquivo a editar:** **`common/modules.bzl`**

**Ação:** Comentar ou remover as linhas referentes aos drivers que foram integrados ao Kernel.

```bash
# "drivers/usb/serial/usbserial.ko",  <-- REMOVER/COMENTAR
# "drivers/usb/serial/ftdi_sio.ko",   <-- REMOVER/COMENTAR
# "drivers/usb/class/cdc-acm.ko",     <-- REMOVER/COMENTAR

```

C. Executando a Compilação

Com os ajustes feitos, inicie o processo de build:

```bash
# Dentro da pasta ~/android-kernel

# Limpar cache (Recomendado após alterações em arquivos .bzl)
tools/bazel clean

# Compilar a imagem do Kernel para x86_64
tools/bazel run //common:kernel_x86_64_dist -- --dist_dir=out/dist
```

Resultado de Sucesso:

```bash
INFO: Build completed successfully...
[dist] INFO: Copying to .../out/dist

```

O novo kernel estará localizado em: **`~/android-kernel/out/dist/bzImage`**.

### 1.3.4. Integrando o Novo Kernel ao AOSP

Agora precisamos injetar o arquivo bzImage customizado na árvore de fonte do Android (**`~/aosp`**), substituindo o kernel padrão do Google.

- 1. Copie o Kernel para o seu dispositivo:


```bash
# Cria a pasta de kernel no seu device tree
mkdir -p ~/aosp/device/devtitans/emulator/kernel

# Copia a imagem compilada
cp ~/android-kernel/out/dist/bzImage ~/aosp/device/devtitans/emulator/kernel/

```

- 2. Aponte o Kernel no **`BoardConfig.mk`** e no **`devtitans_emulator.mk`**:

Edite o arquivo **`~/aosp/device/devtitans/emulator/BoardConfig.mk`**.


```bash
nano ~/aosp/device/devtitans/emulator/BoardConfig.mk

```

Adicione/Modifique as linhas para forçar o uso do seu kernel local:

```bash
# --- Configuração de Kernel Customizado (AirStation) ---
# Remove referência ao kernel prebuilt padrão e aponta para o nosso
TARGET_PREBUILT_KERNEL := device/devtitans/emulator/kernel/bzImage

# Garante que o build system não tente validar módulos antigos
TARGET_KERNEL_USE := 6.1
BOARD_KERNEL_IMAGE_NAME := bzImage
```

Agora edite o arquivo em **`~/aosp/device/devtitans/emulator/devtitans_emulator.mk`**.

```bash
nano ~/aosp/device/devtitans/emulator/BoardConfig.mk

```

Ao final do arquivo adicione as seguintes linha para garantir que o kernel do google seja ignorado:

```bash
# Isso impede que o emulador tente usar o kernel prebuilt do Google
EMULATOR_KERNEL_FILE := device/devtitans/emulator/kernel/bzImage
PRODUCT_COPY_FILES += \
    $(EMULATOR_KERNEL_FILE):kernel-ranchu-6.1

```
Esse PRODUCT_COPY_FILES final garante que, mesmo que o Google tente copiar o arquivo dele, o seu Makefile vai lá e copia o seu por cima no último segundo, substituindo o arquivo na pasta de saída.

- 3. Script de Compilação (**`Android.bp`**)

Define como o código C++ será transformado em binário. É crucial definir as dependências corretas para evitar erros de linkagem (como "missing symbol").

- **Local:** **`device/devtitans/emulator/sensors/airquality/Android.bp`**

Configuração Crítica da Biblioteca HAL (**`cc_library_shared`**):

```Groovy
cc_library_shared {
    name: "sensors.airquality",  // Nome usado no PRODUCT_PACKAGES
    vendor: true,                // Instala em /vendor/lib64/
    relative_install_path: "hw", // Instala dentro de hw/ (caminho padrão de HALs)
    proprietary: true,

    srcs: [
        "AirQualitySubHal.cpp",
        "io/SerialReader.cpp",
        "io/WifiReader.cpp",    // Incluído para suporte híbrido
        "sensors/AirQualitySensor.cpp",
        "utils/JsonParser.cpp",
    ],

    // Bibliotecas Compartilhadas (Shared Libs)
    // libjsoncpp: Necessária para decodificar o payload do ESP32
    // libpower: Para gerenciar WakeLocks
    shared_libs: [
        "libbase",
        "liblog",
        "libutils",
        "libcutils",
        "libhidlbase",
        "libfmq",
        "libpower",
        "libjsoncpp", 
        "android.hardware.sensors@1.0",
        "android.hardware.sensors@2.0",
        "android.hardware.sensors@2.0-ScopedWakelock",
    ],

    // Headers Obrigatórios para Multi-HAL
    header_libs: [
        "libhardware_headers",
        "android.hardware.sensors@2.X-multihal.header",
    ],

    cflags: [
        "-Wall",
        "-Werror",
        "-Wno-unused-parameter",
    ],
}
```

Configuração da Ferramenta de Teste (**`cc_binary`**):


**Nota Importante**: Para o binário de teste **`(airquality_test)`**, NÃO definimos **`vendor: true`**. Isso o classifica como um binário de sistema, permitindo que ele linke com a **`libandroid`** (SensorManager) sem restrições de VNDK(Vendor Native Development Kit), facilitando a depuração via **`adb shell`**.

```Groovy
cc_binary {
    name: "airquality_test",
    srcs: ["simple_test.cpp"],
    
    // vendor: true, <--- REMOVIDO para permitir acesso à libandroid
    
    shared_libs: [
        "libandroid", // Acesso ao SensorManager
        "liblog",
        "libutils",
        "libbinder",
    ],
    cflags: ["-Wall", "-Werror"],
}
```

Próximo Passo

Após ajustar o **`Android.bp`**, rode novamente:


```bash
cd ~/aosp
source build/envsetup.sh
lunch devtitans_emulator-eng
cd ~/aosp/device/devtitans/emulator/sensors/airquality/
m sensors.airquality airquality_test
```

### 1.3.5. Recompilando o Android

Com o novo Kernel no lugar, reconstruímos a imagem de boot e o sistema.

```bash
croot
# Reconstrói a imagem de boot com o novo bzImage
m bootimage

# Reconstrói o sistema completo (necessário para atualizar módulos de vendor)
m -j16
```

Validação Final:

Ao rodar o emulador agora:

```bash
emulator -verbose -show-kernel -qemu -usb -device usb-host,vendorid=0x10c4,productid=0xea60

```

O log do kernel deverá mostrar os drivers **`cp210x`** sendo carregados nativamente, e o comando **`ls /dev/ttyUSB0`** dentro do adb shell deverá funcionar imediatamente, permitindo que a HAL (em modo USB) se comunique com o ESP32.


