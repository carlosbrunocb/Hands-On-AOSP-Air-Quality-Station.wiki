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
tools/bazel run //common-modules/virtual-device:virtual_device_x86_64_dist -- --dist_dir=out/dist
```

Resultado de Sucesso:

```bash
INFO: Build completed successfully...
[dist] INFO: Copying to .../out/dist

```

O novo kernel estará localizado em: **`~/android-kernel/out/dist/bzImage`**.

### 1.3.4. Integrando o Novo Kernel ao AOSP (Substituição de Prebuilts)

Devido à arquitetura do Goldfish, o sistema de build do AOSP tende a forçar o uso de kernels pré-compilados do Google (geralmente datados de 2023). Para evitar conflitos de herança em Makefiles, a abordagem mais segura para o emulador é substituir os binários originais.

- 1. No diretório do AOSP (**`~/aosp`**), execute:

```bash
cd ~/aosp

# 1. Substitui o Kernel principal pelo nosso customizado
cp ~/android-kernel/out/dist/bzImage kernel/prebuilts/6.1/x86_64/kernel-6.1

# 2. Substitui todos os módulos do emulador (Garante compatibilidade e evita Tela Preta)
cp ~/android-kernel/out/dist/*.ko kernel/prebuilts/common-modules/virtual-device/6.1/x86-64/
```

- 2. Reempacote as imagens do Android:


```bash
m -j16

```

- 3. Inicie o emulador repassando as portas físicas do host para o QEMU:

```bash
emulator -writable-system -no-snapshot-load \
  -qemu \
  -device qemu-xhci,id=xhci \
  -device usb-host,bus=xhci.0,vendorid=0x10c4,productid=0xea60 \
  -device usb-host,bus=xhci.0,vendorid=0x303a,productid=0x1001

```

### 1.3.5. Configuração de Permissões de Dispositivo (ueventd)

O Android restringe o acesso aos arquivos em **`/dev`** ao usuário **`root`**. Para que a nossa HAL (que roda como **`system`**) acesse o hardware, precisamos configurar o daemon **`ueventd.rc`**. No emulador, o sistema de build Soong sobrescreve regras enviadas via **`PRODUCT_COPY_FILES`**. A solução para desenvolvimento é o Hot-Swap.

**Método Hot-Swap (Desenvolvimento / Testes)**
Crie um arquivo unificado no host (~/aosp/device/devtitans/emulator/ueventd.rc) contendo as regras originais do Goldfish somadas às regras do projeto no final:

Crie um arquivo unificado no host (**~/aosp/device/devtitans/emulator/ueventd.rc`**) contendo as regras originais do Goldfish somadas às regras do projeto no final:

```bash
# ... [Regras originais do Goldfish mantidas (ion, pipe, dri, etc)] ...

# --- Estação de Qualidade do Ar (ESP32 / Heltec) ---
# Garante acesso para a HAL (system) e previne captura por outros serviços
/dev/ttyUSB* 0660 system system
/dev/ttyACM* 0660 system system
```

- 1. Com o emulador rodando (**`-writable-system`**), injete o arquivo e reinicie:


```bash
adb root
adb remount
adb push ~/aosp/device/devtitans/emulator/ueventd.rc /vendor/etc/ueventd.rc
adb reboot
```

- 2. Após o boot, valide as permissões:

```bash
adb shell ls -lh /dev/ttyUSB0
adb shell ls -lh /dev/ttyACM0
# Saída esperada: crw-rw---- 1 system system ...
```


## 📚 Notas Técnicas e Troubleshooting (Registro de Problemas)
Durante o desenvolvimento para o ambiente simulado, os seguintes bloqueios arquiteturais foram resolvidos:

- **Kernel Lockdown (modprobe negado):** Tentativas de usar **`modprobe cp210x`** no Android 14 falham porque o kernel GKI exige que os módulos sejam assinados criptograficamente no momento da build. A solução definitiva foi alterar os drivers de **`=m`** (módulo dinâmico) para **`=y`** (embutido estaticamente no **`bzImage`**).

- **A "Tela Cinza/Preta da Morte" (Conflito de Ramdisk):** Ao forçar a inicialização do novo **`bzImage`** (via flag **`-kernel`**), o emulador travou em uma tela cinza/preta. Isso ocorreu porque o kernel recém-compilado tentou carregar os drivers de vídeo e disco (**`virtio_gpu`**, **`virtio_blk`**) do ramdisk original do Google (desatualizado). A diferença de **`vermagic`** causou rejeição dos módulos. A solução foi compilar o target **`virtual_device_x86_64_dist`** no Bazel e substituir a matriz inteira de **`.ko`** na pasta **`prebuilts`**.

- O Fantasma do Kernel Antigo: O sistema de build (Make/Soong) ignora variáveis simples de sobrescrita de kernel em emuladores devido à complexa cadeia de herança do x86_64-kernel.mk. Por isso, adotou-se a substituição direta na pasta prebuilts/ como tática oficial para o ambiente virtual, reservando o uso do **`BoardConfig.mk`** apenas para a Parte 2 (Dispositivo Físico).

Falhas de Compilação C++ Pós "make clean" (OOM Kill): Ocorreram erros de undefined symbol (ex: **`art::Runtime::instance_`** em bibliotecas do ART). Isso não tem relação com código quebrado, mas sim com o esgotamento de memória RAM durante a compilação com muitas threads (**`-j16`**), fazendo o Linux encerrar silenciosamente o processo do compilador e corrompendo bibliotecas base. A solução é evitar o make clean, retomando a compilação com **`m -j8`** ou compilando as bases primeiro (**`m libart libc`**).

- O Bloqueio do Soong no ueventd.rc: Tentativas de enviar o **`ueventd.rc`** via **`PRODUCT_COPY_FILES`** no Makefile falharam porque o Soong tem prioridade sobre o Make e esmaga o arquivo na etapa final da geração da imagem **`vendor.img`**. A saída adotada foi o Hot-Swap via **`adb push`` para o desenvolvimento da HAL.

# Parte 2: Integração da Arquitetura Híbrida (SubHal + Sockets TCP)

Esta seção documenta a integração do leitor de rede (`WifiReader`) diretamente na interface oficial do Android (`AirQualitySubHal`), permitindo que o `SensorManager` consuma dados do hardware físico via rede local de forma transparente e paralela à conexão USB, através de Worker Threads não-bloqueantes.

## 2.1. Arquitetura Orientada a Eventos
A `AirQualitySubHal` foi modificada para herdar a interface `IAirDataListener`. O fluxo de dados opera da seguinte maneira:
1. O Android solicita a ativação do sensor via método `activate()`.
2. A HAL aciona o polling simultâneo do `WifiReader` e do `SerialReader` (1Hz).
3. Threads isoladas fazem requisições (`GET DATA`) para o ESP32 (via TCP e via `/dev/ttyACM0`), leem as respostas e delegam a decodificação para a classe `JsonParser`.
4. Em caso de sucesso, a Thread dispara um callback (`onDataReceived`) de volta para a SubHal.
5. A SubHal converte o pacote genérico `AirData` para o struct nativo `Event` (incluindo o sensor virtual de Fonte de Dados) e repassa ao `SensorService` usando um `ScopedWakelock`.

<img width="1293" height="300" alt="Screenshot_20260223_140209" src="https://github.com/user-attachments/assets/5f10cae0-faf7-4f68-a84e-1c6fc541eb96" />


---

## 2.2. Validação de Baixo Nível (Raw Hardware Test)

Antes de acionar a camada da HAL (C++), é fundamental garantir que o sistema operacional Android enxerga o hardware físico e consegue trocar pacotes básicos de dados sem bloqueios de permissão.

### A. Teste de Comunicação via Cabo USB (Serial)
Para testar a comunicação direta pelo cabo de cobre, abra duas abas de terminal conectadas ao dispositivo (`adb shell`):

**Terminal 1 (Modo Escuta):**
Ficará travado ouvindo a porta serial e aguardando a resposta da placa:
`adb shell 'cat /dev/ttyACM0'`

**Terminal 2 (Modo Envio):**
Envia a string de gatilho para a placa:
`adb shell 'echo "GET DATA" > /dev/ttyACM0'`

* **Resultado Esperado:** O Terminal 1 deve imprimir o JSON de resposta (`{"type":"data","src":"serial",...}`) e o display da placa (se houver) deve exibir a tag **SERIAL (Cabo)**.

### B. Teste de Comunicação via Rede (Wi-Fi)
Para testar o servidor TCP nativo da placa por dentro do Android, utilizamos a ferramenta nativa de rede do Linux (`nc` - Netcat):
`adb shell 'echo "GET DATA" | nc 192.168.1.219 8080'`

* **Resultado Esperado:** O terminal deve devolver instantaneamente o JSON de resposta (`{"type":"data","src":"wifi",...}`) e o display da placa deve atualizar para a tag **WI-FI (Rede)**.

---

## 2.3. Teste de Sanidade Completo (End-to-End Multissensor)

Para validar a comunicação simultânea de múltiplos sensores através da Arquitetura Híbrida, utilizamos a ferramenta `airquality_full_test`. Este binário em C++ atua como um cliente NDK direto do `SensorManager`, dispensando a necessidade de uma interface gráfica (UI).

**Nota de Compilação (`Android.bp`):** Certifique-se de que o módulo de teste foi devidamente renomeado para `airquality_full_test` no arquivo `Android.bp` e que as dependências de rede e JSON (`io/WifiReader.cpp` e `utils/JsonParser.cpp`) foram incluídas no array `srcs` do binário para evitar erros de *undefined symbol*.

**Execução do Teste:**
```bash
adb root
adb shell airquality_full_test
```

**Saída de Sucesso Esperada:**

O sistema deve reconhecer e listar todos os sensores mapeados pela HAL (PM2.5, PM10, CO, LPG, Temperatura, Umidade e Fonte) e iniciar a varredura contínua. Caso o Wi-Fi seja desconectado, o sistema deve manter o fluxo de dados atestando a redundância da conexão Serial:

```bash
=== AirStation: Teste Completo de Sensores (Nativo) ===
Varrendo 24 sensores do sistema...
 -> Encontrado: Sensor de Particulas PM2.5 (Type: 65537)
 -> Encontrado: Sensor de Particulas PM10 (Type: 65538)
...
Ativando 6 sensores...
[PM 2.5] Valor:  16.60 ug/m3
[TEMP  ] Valor:  25.50 C
```

## 2.4. Comandos de Controle da HAL (Hot-Swap e Troubleshooting)

Para aplicar atualizações na biblioteca sensors.airquality.so sem reiniciar o dispositivo inteiro, é necessário forçar o recarregamento do serviço Multi-HAL do Android. Os comandos variam conforme a arquitetura do ambiente de execução.

**A. Ambiente Simulado (Emulador AOSP / Goldfish)**


O emulador utiliza a estrutura genérica do Android. A reinicialização é feita via interrupção do processo em memória, fazendo com que o daemon **`init`** reviva o serviço imediatamente com a nova **`.so`**.

- **Recarregar a HAL (Kill & Auto-Restart):**

```bash
adb shell killall android.hardware.sensors@2.1-service.multihal
```

> **`Notas`**: 

> O erro "No such process" indica que o processo já estava inativo ou a nomenclatura exata do serviço no emulador pode diferir levemente, sendo seguro prosseguir para o teste).


**B. Hardware Real (Moto G100 "nio" / LineageOS 21)**

Em dispositivos físicos, os serviços de hardware operam sob o regime rigoroso da Vendor Tree (Qualcomm/Motorola). O controle deve ser feito utilizando os manipuladores de propriedades do sistema operacional.

- Parar a HAL (Encerrar o serviço):

```bash
adb shell stop vendor.sensors-hal-2-1-multihal
```

- Iniciar a HAL (Subir o serviço):

```bash
adb shell start vendor.sensors-hal-2-1-multihal
```

Dica de Troubleshooting: Caso o comando retorne que o serviço não existe, o LineageOS pode ter mapeado o serviço utilizando a versão menor. Neste caso, altere o sufixo de **`2-1`** para **`2-0`** (ex: **`stop vendor.sensors-hal-2-0-multihal`**).



## 📚 Notas Técnicas e Resolução de Problemas (Troubleshooting)

Durante a integração da camada de rede e da API 2.0 da HAL, os seguintes desafios arquiteturais foram superados:

* **Erro de Linkagem (Undefined Symbol no Teste NDK):**
  Ao isolarmos o binário de teste (`airquality_test`) da compilação Vendor para driblar o VNDK, o compilador perdeu a referência das implementações das classes de rede.
  * **Solução:** Foi necessário injetar manualmente o `io/WifiReader.cpp`, o `utils/JsonParser.cpp` e a dependência compartilhada `libjsoncpp` na lista de `srcs` e `shared_libs` do bloco `cc_binary` no `Android.bp`.

* **SensorManager "Cego" e a Lista de Chamada (`hals.conf`):**
  Mesmo com a HAL compilada e injetada, o teste do Android (`ASensorManager_getSensorList`) não encontrava os sensores. O daemon `SensorsMultiHal` do Android 14 exige uma lista explícita das bibliotecas autorizadas.
  * **Solução:** A biblioteca `sensors.airquality.so` deve ser obrigatoriamente declarada no arquivo `/vendor/etc/sensors/hals.conf`. **Cuidado no Emulador:** Sobrescrever esse arquivo cegamente desativa os sensores virtuais do Goldfish. O arquivo foi mesclado contendo os drivers `ranchu` junto com o da AirStation.

* **Bloqueio Silencioso de Rede (Políticas do SELinux):**
  Ao testar a Thread Wi-Fi pela SubHal, as políticas restritas do Android impediam a criação de Sockets TCP. Como o hot-swap (`adb push`) não reescreve a `vendor.img`, as regras do arquivo `airquality.te` não são aplicadas ao Kernel em tempo real.
  * **Solução para Desenvolvimento:** Uso do comando `setenforce 0` (Modo Permissive) após o boot para liberar o tráfego de rede das HALs temporariamente.

* **A Exigência do Wakelock (Sensors HAL 2.0+):**
  Ocorreram erros de compilação C++ apontando falha na conversão de `bool` ao enviar eventos para a fila (`mCallback->postEvents`).
  * **Causa:** Na versão 1.0 era possível passar um booleano de wakeup. Na API 2.X, o Google passou a exigir um objeto de gerenciamento de energia.
  * **Solução:** Substituição do parâmetro por `mCallback->createScopedWakelock(false)`.


