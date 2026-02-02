# <a id="Kernel_HAL"></a> <img width="24" src="https://img.icons8.com/ios-filled/50/sheets.png" alt="sheets"/> Kernel, Permissões e HAL

Nesta etapa, realizamos a configuração do sistema operacional Android para permitir a comunicação com hardware externo. O foco principal é preparar o ambiente para que o Kernel reconheça corretamente o dispositivo ESP32 conectado ao sistema.

Além disso, são ajustadas as permissões necessárias para garantir que o Android permita o acesso ao dispositivo, respeitando o modelo de segurança da plataforma. Por fim, asseguramos que a HAL (Hardware Abstraction Layer) consiga realizar a leitura dos dados fornecidos pelo ESP32 de forma adequada, sem que as políticas de segurança do SELinux bloqueiem ou restrinjam essa comunicação.

Essas configurações são fundamentais para garantir a integração correta entre o hardware e o sistema, permitindo que as camadas superiores do Android acessem os dados de forma segura e estável.

> **`Notas`**: 
>
> Para que o Android estabeleça comunicação com o ESP32 via USB, o Kernel Linux deve conter os drivers apropriados responsáveis pelo reconhecimento do dispositivo e pela criação da interface de comunicação no espaço de usuário. A ausência ou configuração incorreta desses drivers impede a enumeração correta do dispositivo e inviabiliza o acesso pela HAL ou por aplicações em nível de framework.
>
> De modo geral, o ESP32 pode operar em duas modalidades principais de comunicação USB:
> 
> - **CP210x / FTDI (USB Serial)**:
Comumente utilizado em placas de desenvolvimento que empregam conversores USB–Serial externos. Nessa configuração, o dispositivo é exposto ao sistema como uma interface TTY (ex.: `/dev/ttyUSB*`), sendo necessária a inclusão e habilitação dos drivers `cp210x` ou `ftdi_sio` no Kernel.
>
> - **CDC/ACM (Abstract Control Model)**:
Utilizado por microcontroladores com suporte nativo a USB, como o ESP32-S2 e ESP32-S3, bem como por dispositivos compatíveis com o padrão USB CDC. Nesse modo, o dispositivo é enumerado como uma interface ACM (ex.: `/dev/ttyACM*`), exigindo o driver `cdc_acm` habilitado no Kernel.
>
> A seleção e a correta habilitação do driver dependem da arquitetura do hardware e do modo de operação USB adotado pelo dispositivo, sendo um requisito fundamental para garantir a comunicação estável entre o ESP32 e as camadas superiores do sistema Android.
>
> **Drivers Habilitados**: Para garantir compatibilidade com diferentes variantes de hardware do ESP32 (chips conversores diversos), as seguintes flags de compilação do Kernel (KConfig) são mandatórias:
>
>     CONFIG_USB_SERIAL_CP210X: Suporte a chips Silicon Labs (comuns em DevKits).
>     CONFIG_USB_SERIAL_FTDI_SIO: Suporte a chips FTDI (comuns em placas industriais).
>     CONFIG_USB_ACM: Suporte a USB Nativo (ESP32-S2/S3).

# 🔌 Habilitando Comunicação Serial USB (ESP32/Arduino)

## 🛠️ Etapa 1: Habilitar Drivers no Kernel (Kernel Config)

**Objetivo**: Garantir que, quando o ESP32 estiver conectado, o Kernel reconheça o hardware e crie automaticamente o arquivo de dispositivo (ex: `/dev/ttyUSB0` ou `/dev/ttyACM0`).

>**`Notas`**:
>
> Para o projeto utilizaremos os drivers padrão da indústria (CDC-ACM e USB-SERIAL), movendo a lógica de negócio do Kernel Space para o User Space (HAL) para manter maior estabilidade e compatibilidade com o ecossistema Android. Ou seja, configurar o Android para incorporar, habilitar e usar os drivers dentro AOSP.

### Diagnóstico: verificação se os módulos do ESP32 estão ativados no kernel do AOSP
**Objetivo**: Verificar a presença dos módulos `usbserial`, `cp210x` ou `ch341` na configuração do Kernel (Kconfig).

> **`Notas`**: 
>
> O Kernel do Android precisa desses drivers para converter os sinais do barramento USB em uma interface de terminal serial (`/dev/ttyUSBx`). Sem essa configuração, o sistema operacional é incapaz de criar o canal de comunicação necessário para que as camadas superiores (HAL e Apps) interajam com o ESP32.

1. Inicie seu emulador AOSP.
2. Abra o terminal no seu PC e rode:
```bash
adb root
adb shell zcat /proc/config.gz | grep "CONFIG_USB_SERIAL"
```

**Resultado Esperado**: procurar por linhas terminadas em **=y** ou **=m**. As mais importantes são:
```
    CONFIG_USB_SERIAL=y (ou m)

    CONFIG_USB_SERIAL_CP210X=y (ou m) -> Para placas ESP32 padrão

    CONFIG_USB_SERIAL_FTDI_SIO=y (ou m) -> Para sua placa atual
```

**SE APARECER**: Ótimo! O passo de ativação está tecnicamente pronto. <br>
**SE NÃO APARECER**: Significa que o kernel genérico veio "pelado", sem os módulos.

> **`Notas`**: 
> 
> Nessa etapa estamos verificando se a configuração do Kernel está com o suporte de comunicação (módulos de controle) ativado para ESP32. Isso é realizado extraindo informações do arquivo config.gz do dispositivo em execução para confirmar o suporte.
>
> Análise dos Drivers:
> - **CONFIG_USB_SERIAL_FTDI_SIO=m**: Presente. Indica suporte ao chip FTDI (nosso hardware atual). O **`=m`** significa que é um módulo carregável.
> - **CONFIG_USB_ACM=m**: Verificado. Necessário para dispositivos que emulam terminais padrão (CDC).
> - **CONFIG_USB_SERIAL_CP210X** is not set: Ausente/Inativo.

## 📂 Localização do Arquivo de Configuração

No caso do dispositivo **Motorola Nio (sm8250)**, a configuração adicional do Kernel é realizada por meio de um arquivo de *ext_config*, que permite **estender a configuração base do SoC (kona) sem modificá-la diretamente**.

Caminho esperado do arquivo:

```text
kernel/motorola/sm8250/arch/arm64/configs/vendor/ext_config/nio-default.config
```

> Notas: <br>
> Caso o arquivo não esteja nessa pasta pode-se fazer uma busca dentro da pasta lineage [AOSP] com comando:
> `find . -name "nio*.config"` ou `find . -name "*.config"` <br>
> Este comando irá retorna a localização dos possíveis arquivos de configuração para habilitar os drivers que irão para o kernel.

Abra (ou crie) o arquivo:

```bash
nano kernel/motorola/sm8250/arch/arm64/configs/vendor/ext_config/nio-default.config
```

> **Nota**
> Caso o arquivo não exista, ele será criado automaticamente. Isso é aceitável, pois o `BoardConfig.mk` do dispositivo já referencia esse arquivo durante o processo de build do Kernel. Esse arquivo se encontra no diretório: `device/motorola/nio/`. E, segundo o seu contéudo, pode-se verificar qual o arquivo alvo de configuração do kernel, como ilustrado abaixo:
> ```bash
> # Kernel
> TARGET_KERNEL_CONFIG += vendor/ext_config/nio-default.config
> BOARD_VENDOR_RAMDISK_RECOVERY_KERNEL_MODULES_LOAD += nova_0flash_mmi.ko
> BOOT_KERNEL_MODULES := $(BOARD_VENDOR_RAMDISK_RECOVERY_KERNEL_MODULES_LOAD)
> ```


## 🧩 Adição dos Drivers USB-Serial

Adicione as seguintes flags de configuração no arquivo `nio-default.config`.
Essas opções instruem o sistema de build a **mesclar essas definições com a configuração base do Kernel** durante a compilação.

```makefile
# --- Drivers USB Serial para Estação de Qualidade do Ar (ESP32) ---

# Habilita o subsistema USB Serial
CONFIG_USB_SERIAL=y

# Driver genérico (fallback)
CONFIG_USB_SERIAL_GENERIC=y

# Silicon Labs CP210x (ESP32 DevKit, NodeMCU)
CONFIG_USB_SERIAL_CP210X=y

# CH340 / CH341 (placas genéricas e clones chineses)
CONFIG_USB_SERIAL_CH341=y

# FTDI (adaptadores industriais)
CONFIG_USB_SERIAL_FTDI_SIO=y

# USB CDC ACM (ESP32-S2 / ESP32-S3 / ESP32-C3 com USB nativo)
CONFIG_USB_ACM=y
```

### 🔧 Compilação Embutida (Built-in)

Todos os drivers foram configurados como **embutidos no Kernel (`=y`)**, em vez de módulos (`=m`).

Essa abordagem elimina a necessidade de:

* Gerenciar carregamento manual de módulos (`insmod`);
* Manter dependência da estrutura `/lib/modules` no Android.

Além disso, garante que os drivers estejam disponíveis **desde o boot**, aumentando a estabilidade e a previsibilidade do sistema.

> **Dica**
> Certifique-se de que não existam entradas conflitantes no arquivo, como:
> `# CONFIG_USB_SERIAL_CH341 is not set`


## 🔁 Recompilação do Kernel

Após alterar a configuração do Kernel, é necessário recompilar a imagem de boot para que as novas opções sejam aplicadas.

```bash
# Volte para a raiz do projeto
croot

# Recompile apenas a boot image (mais rápido que compilar a ROM inteira)
mka bootimage
```

> Em caso de erro relacionado a resíduos de builds anteriores do Kernel, pode ser necessário limpar o ambiente:
>
> ```bash
> cd kernel/motorola/sm8250
> make mrproper
> cd ../../..
> ```

## 📦 Localização da Nova boot.img

Após a compilação, a nova imagem de boot estará disponível em:

```bash
cd out/target/product/nio/
ls -lh boot.img
```

## 🔓 Flash da Nova Imagem de Boot

### Reiniciar em modo bootloader

Com o dispositivo conectado via ADB:

```bash
adb reboot bootloader
```

Caso o sistema não inicialize ou o ADB não esteja disponível:

* Desligue o aparelho
* Pressione **Volume – + Power** até entrar no modo Fastboot

### Verificar conexão Fastboot

```bash
fastboot devices
```

Saída esperada:

```text
0075632217	fastboot
```

### Flash da imagem de boot

```bash
fastboot flash boot boot.img
```

### Reiniciar o sistema

```bash
fastboot reboot
```

## 🔍 Verificação em Runtime (Kernel)

Após o boot completo do sistema, verifique se os drivers foram registrados corretamente:

```bash
adb shell dmesg | grep -iE "cp210|ch34|ftdi|usbserial|cdc"
```

### Saída esperada (exemplo)

```text
usbcore: registered new interface driver usbserial_generic
usbcore: registered new interface driver ch341
usbcore: registered new interface driver cp210x
usbcore: registered new interface driver ftdi_sio
usbcore: registered new interface driver cdc_acm
```

## 🔌 Validação com ESP32 Conectado

Com o ESP32 conectado à porta USB:

```bash
adb shell dmesg | grep cp210x
adb shell ls -l /dev/ttyUSB*
```

### Saída esperada (exemplo)

```text
cp210x 1-1:1.0: cp210x converter detected
usb 1-1: cp210x converter now attached to ttyUSB0
crw-rw---- 1 bluetooth bluetooth 188, 0 /dev/ttyUSB0
```

## ✅ Resultado

Com essa configuração:

* O Kernel reconhece automaticamente o ESP32 ao conectar via USB;
* A interface serial é criada no espaço de usuário (`/dev`);
* A comunicação pode ser realizada diretamente pela HAL ou por aplicações;
* O sistema permanece compatível com o modelo de segurança do Android.

Essa base prepara o ambiente para as próximas etapas:

* Configuração de permissões;
* Ajustes de políticas SELinux;
* Implementação da HAL de comunicação serial.

# 🔐 Liberação da Porta Serial USB no Android (ueventd)

Esta seção documenta o processo de **liberação da porta serial USB** (`/dev/ttyUSB*` e `/dev/ttyACM*`) no **LineageOS / AOSP**, resolvendo o conflito padrão existente em dispositivos baseados em **Qualcomm**, onde interfaces USB-Serial são frequentemente atribuídas ao grupo `bluetooth`.

Essa etapa complementa a **habilitação dos drivers no Kernel**, garantindo que a interface criada possa ser acessada corretamente pela **HAL e pelo User Space**.


## 🎯 Objetivo

Por padrão, dispositivos Qualcomm (como o **Motorola Nio – sm8250**) incluem regras no `ueventd.qcom.rc` que atribuem permissões restritivas a dispositivos `ttyUSB`, normalmente associando-os ao usuário/grupo `bluetooth`.

Exemplo de regra problemática:

```text
/dev/ttyUSB0 0660 bluetooth bluetooth
```

Essa configuração é herdada de implementações voltadas para **debug de rádio ou Bluetooth**, mas acaba **capturando indevidamente a porta USB** que deveria ser utilizada por dispositivos externos como o ESP32.

O objetivo desta etapa é:

* Impedir que o subsistema Bluetooth capture a interface USB-Serial;
* Garantir que o dispositivo seja criado com permissões `system:system`;
* Permitir acesso direto pela HAL e por processos do sistema Android.

## 🛠️ Arquivo Responsável (ueventd)

O daemon **`ueventd`** é responsável por:

* Criar dispositivos em `/dev` durante o boot;
* Aplicar permissões (owner, group e mode);
* Resolver conflitos entre diferentes subsistemas.

No device tree Qualcomm, o arquivo relevante é:

```text
device/motorola/sm8250-common/rootdir/etc/ueventd.qcom.rc
```

Esse arquivo é empacotado na partição **/vendor** durante o build.

## ✏️ Alterações Necessárias no ueventd.qcom.rc

Abra o arquivo:

```bash
nano device/motorola/sm8250-common/rootdir/etc/ueventd.qcom.rc
```

### 🔹 Alteração 1 – Neutralizar a Regra do Bluetooth

Localize a linha que associa a porta USB ao grupo `bluetooth` e **comente-a** ou altere o owner/group:

```text
# Regra padrão Qualcomm (deve ser comentada ou removida)
# /dev/ttyUSB0 0660 bluetooth bluetooth
```

Essa regra é a principal responsável por bloquear o acesso do sistema à porta serial do ESP32.


### 🔹 Alteração 2 – Adicionar Regras do Projeto

Ao **final do arquivo**, adicione as regras abaixo:

```text
# --- Estação de Qualidade do Ar (ESP32) ---
# Garante acesso para a HAL (system) e previne captura pelo bluetooth
/dev/ttyUSB* 0660 system system
/dev/ttyACM* 0660 system system
```

Essas regras garantem que **qualquer dispositivo USB-Serial** conectado seja atribuído corretamente ao usuário `system`.

> **Notas:** `Configuração de Permissões de Dispositivo (ueventd)`
>
> O Android, por padrão, restringe o acesso aos arquivos em `/dev` apenas ao usuário root. Para que a nossa HAL (que roda com usuário de sistema ou restrito) acesse o USB, precisamos configurar o daemon de eventos (ueventd). Para isso, é necessário editar regras adicionais.
>
> Explicação das Permissões:
> - `0660`: Permissão de Leitura e Escrita para o Dono e para o Grupo.
> - `system`: Dono do arquivo.
> - `system`: Grupo do arquivo. Isso permite que serviços do sistema (como nossa HAL) acessem o hardware sem precisar de root total.

## 🚀 Aplicando as Mudanças

Existem dois métodos para aplicar essas alterações: **via build (recomendado)** ou **hot-swap para desenvolvimento**.

## 🧱 Método 1 – Build Oficial (Recomendado)

Como o arquivo reside na partição `/vendor`, é necessário recompilar a imagem correspondente.

### Compilar a vendor image

```bash
croot
mka vendorimage
```

### Flash da imagem

```bash
fastboot flash vendor vendor.img
fastboot reboot
```

Esse método garante que a alteração seja **persistente e compatível com builds de produção**.

## ⚡ Método 2 – Hot-Swap (Desenvolvimento / Testes)

> ⚠️ **Atenção**: Este método é indicado apenas para ambientes de desenvolvimento (`userdebug` ou `eng`).

### Pré-requisitos

* Dispositivo com LineageOS (userdebug ou eng);
* Acesso ADB funcional;
* Arquivo `ueventd.qcom.rc` previamente editado no host.

### Passo a passo

#### 1. Desabilitar verificação de integridade

```bash
adb root
adb disable-verity
adb disable-verification
adb reboot
```

Aguarde o dispositivo reiniciar.

#### 2. Remontar partições como leitura/escrita

```bash
adb root
adb remount
```

Saída esperada:

```text
remount succeeded
```

#### 3. Enviar o arquivo modificado

> ⚠️ Importante: No device tree o arquivo se chama `ueventd.qcom.rc`, mas **no dispositivo ele deve substituir `/vendor/ueventd.rc`**.

```bash
adb push device/motorola/sm8250-common/rootdir/etc/ueventd.qcom.rc /vendor/ueventd.rc
```

#### 4. Reiniciar o sistema

```bash
adb reboot
```

O daemon `init` carrega esse arquivo **apenas durante o boot**.

## 🔍 Verificação e Diagnóstico

### A. Detecção do ESP32 pelo Kernel

Conecte o ESP32 via USB:

```bash
adb shell dmesg | grep -iE "cp210|ch34|ftdi"
```

Saída esperada:

```text
usb 1-1: cp210x converter now attached to ttyUSB0
```

### B. Verificação de Permissões

```bash
adb shell ls -l /dev/ttyUSB*
```

✅ **Sucesso**:

```text
crw-rw---- 1 system system ... /dev/ttyUSB0
```

❌ **Falha (regra antiga ativa)**:

```text
crw-rw---- 1 bluetooth bluetooth ... /dev/ttyUSB0
```

### C. Confirmação da Regra no Dispositivo

```bash
adb shell grep "ESP32" /vendor/ueventd.rc
```

Isso confirma que o arquivo correto foi carregado.

## ✅ Resultado Final

Com o Kernel configurado **e** o `ueventd` ajustado:

* O ESP32 é corretamente enumerado pelo Kernel;
* A interface `/dev/ttyUSB*` ou `/dev/ttyACM*` é criada com permissões adequadas;
* A HAL consegue acessar a porta sem elevação de privilégios;
* O conflito com o subsistema Bluetooth é eliminado.

Essa etapa conclui a **integração de baixo nível (Kernel + Vendor)**, preparando o ambiente para a implementação da **HAL Serial e das políticas SELinux associadas**.

# 🔐 Políticas SELinux Associadas

Esta etapa descreve a realização da **integração das políticas SELinux** necessárias para permitir que a **HAL de Sensores** do Android acesse fisicamente a porta serial USB (`/dev/ttyUSB*` ou `/dev/ttyACM*`), onde o ESP32 está conectado.

No Android, o SELinux opera em modo **Enforcing**. Isso significa que **permissões de arquivo (chmod / ueventd)** não são suficientes por si só: se não existir uma regra explícita de permissão, o Kernel bloqueará o acesso, mesmo para processos do sistema.

Esta seção complementa as etapas de **Kernel** e **ueventd**, concluindo a integração de baixo nível necessária para a comunicação **`ESP32 ↔ Android`**.

## 🎯 Objetivo

Permitir que a HAL responsável pela leitura dos dados do ESP32:

* Acesse dispositivos USB-Serial rotulados pelo sistema;
* Leia e escreva dados na porta serial;
* Execute operações de controle da interface (ioctl);
  * Sem violar o modelo de segurança do Android.


## 🛠️ Configuração do Sistema de Build (BoardConfig.mk)

Para que o Android inclua nossas políticas SELinux personalizadas durante a compilação, é necessário registrar o diretório onde elas estão localizadas.

Edite o arquivo:

```text
device/motorola/nio/BoardConfig.mk
```

Adicione (caso ainda não exista):

```makefile
BOARD_VENDOR_SEPOLICY_DIRS += device/motorola/nio/sepolicy/vendor
```

ou, de forma equivalente:

```makefile
BOARD_VENDOR_SEPOLICY_DIRS += $(DEVICE_PATH)/sepolicy/vendor
```

### 📌 Explicação

Essa variável instrui o sistema de build a:

* Escanear o diretório informado;
* Coletar arquivos `.te` (Type Enforcement) e `.fc` (File Contexts);
* Mesclar essas regras com a política SELinux geral do dispositivo.

## 📄 Definição da Regra de Permissão (airquality.te)

Criamos uma política específica para autorizar o acesso da HAL à porta serial.

### Arquivo

```text
device/motorola/nio/sepolicy/vendor/airquality.te
```

### Código

```te
# --- Política SELinux para AirQuality HAL ---

# Permitir buscar o arquivo no diretório /dev
allow hal_sensors_default device:dir r_dir_perms;

# Permissão Completa:
# - open/read/write: Leitura e escrita básica
# - ioctl: Configuração de BaudRate (essencial para corrigir o buffer overflow)
# - getattr: Verificar se o arquivo existe
# - lock: Bloqueio exclusivo da porta
# - append: Adicionar dados (raro em serial, mas parte do set padrão)
allow hal_sensors_default usb_serial_device:chr_file { open read write ioctl getattr lock append map };
```

## 🧠 Anatomia da Regra SELinux

A linha abaixo é interpretada pelo Kernel como uma **exceção explícita de segurança**:

```te
allow hal_sensors_default usb_serial_device:chr_file rw_file_perms;
```

### 1. `allow`

Cria uma permissão explícita. Sem essa instrução, o acesso é negado automaticamente.

### 2. `hal_sensors_default` (Domínio de Origem)

* Representa o processo que solicita o acesso;
* É o domínio no qual a HAL de sensores é executada;
* Indica que **a HAL é quem está acessando o hardware**.

### 3. `usb_serial_device` (Tipo de Destino)

* Rótulo SELinux aplicado automaticamente a dispositivos `/dev/ttyUSB*`;
* Definido pelo próprio AOSP;
* Representa dispositivos USB-Serial genéricos (CP210x, FTDI, CH34x).

### 4. `chr_file` (Classe do Objeto)

* Indica que o alvo é um **arquivo de caractere**;
* Portas seriais transmitem dados como stream contínuo;
* Diferente de arquivos de bloco (`blk_file`).

### 5. `rw_file_perms` (Permissões)

Macro que agrupa permissões comuns:

* `open`
* `read`
* `write`
* `getattr`
* `lock`
* `append`

Essas permissões permitem leitura e escrita completas na interface serial.

## ⚠️ Resolução de Conflito de Rótulos (file_contexts)

Durante o desenvolvimento, foi realizada uma tentativa inicial de criar um rótulo personalizado para `/dev/ttyUSB*`, o que resultou em erro de build.

### ❌ O Problema

O AOSP já define:

```text
/dev/ttyUSB* → usb_serial_device
```

Criar um novo rótulo para o mesmo caminho gerou o erro:

> *Multiple different specifications for the same file*

O SELinux **não permite múltiplos rótulos para o mesmo objeto**.

### ✅ A Solução

* Remover o arquivo `file_contexts` personalizado;
* Utilizar o rótulo padrão do sistema (`usb_serial_device`);
* Ajustar a política `.te` para trabalhar com o tipo já existente.

Essa abordagem é **mais segura, compatível e alinhada ao padrão AOSP**.

## 🔁 Recompilação do Kernel e Imagens do Sistema

Após a definição das **configurações de Kernel**, **regras do ueventd** e **políticas SELinux**, é necessário **recompilar as imagens** para que essas alterações sejam incorporadas de forma definitiva ao sistema.

Esta etapa **garante que todo o stack de baixo nível (Kernel + Vendor) reflita corretamente as mudanças** realizadas para habilitar a comunicação USB-Serial com o ESP32.

## 🚀 1. Compilando as Imagens

Nesta fase, as regras são incorporadas dentro das imagens binárias do Android.

```bash
croot
mka bootimage vendorimage
```

* **bootimage**: contém o Kernel e o ramdisk (drivers USB-Serial, configuração de kernel embutida).
* **vendorimage**: contém regras de permissões, arquivos do ueventd e políticas SELinux específicas do dispositivo.

A compilação deve finalizar com a mensagem:

```bash
build completed successfully
```

## ⚡ 2. Flasheando no Dispositivo (Fluxo Padrão)

Com as imagens geradas, o fluxo tradicional de flash seria:

```bash
# 1. Flash do Boot (Kernel + Ramdisk)
fastboot flash boot boot.img

# 2. Reiniciar para Fastbootd (necessário para partições dinâmicas)
fastboot reboot fastboot

# 3. Flash do Vendor (SELinux, ueventd, configs)
fastboot flash vendor vendor.img

# 4. Reiniciar o sistema
fastboot reboot
```

### ⚠️ Problema Encontrado

Durante os testes, o **Fastbootd travou durante comunicação via hub-usb (comunicação serial)**, fazendo com que:

* A interface USB fosse desligada
* A comunicação com o host fosse perdida

Esse comportamento é relativamente comum em dispositivos com **partições dinâmicas**, especialmente quando há:

* Incompatibilidade entre `boot.img` e `vendor.img`
* Bugs conhecidos no Fastbootd de builds userdebug/eng

Como o **flash do vendor.img depende obrigatoriamente do Fastbootd**, foi necessário utilizar uma abordagem alternativa.

## 🛠️ Solução: Gravação Direta da Partição (Bypass Fastboot)

### O que é o Bypass Fastboot?

O *Bypass Fastboot* consiste em gravar diretamente a imagem na partição de destino usando o próprio Linux do Android, ignorando completamente o bootloader.

Essa técnica é amplamente utilizada em:

* Ambientes de desenvolvimento AOSP
* Recuperação de dispositivos semi-brickados
* Depuração de partições dinâmicas

Ela é possível porque, com acesso root, as partições do sistema são expostas como arquivos em `/dev/block/`.

## 🧪 3. Gravação Direta do vendor.img via ADB + DD

### Pré-requisitos

* LineageOS iniciado normalmente (mesmo com vendor antigo)
* Build **userdebug** ou **eng**
* Acesso root via ADB

### 3.1 Preparação (No PC)

Certifique-se de que o sistema está totalmente iniciado.

```bash
adb root
adb devices
```

### 3.2 Identificar o Slot Ativo

⚠️ **Nunca chute o slot ativo.**

```bash
adb shell getprop ro.boot.slot_suffix
```

* Retorno `_a` → partição alvo: `vendor_a`
* Retorno `_b` → partição alvo: `vendor_b`

### 3.3 Enviar a Imagem para o Dispositivo

```bash
adb push out/target/product/nio/vendor.img /data/local/tmp/vendor.img
```

### 3.4 Gravação Manual da Partição (DD Command)

Entre no shell do Android:

```bash
adb shell
```

Verifique se a partição existe (exemplo para slot _a):

```bash
ls -l /dev/block/mapper/vendor_a
```

Se o dispositivo existir, execute a gravação:

```bash
dd if=/data/local/tmp/vendor.img of=/dev/block/mapper/vendor_a bs=4M
```

**Parâmetros:**

* `if` (*Input File*): imagem compilada do vendor
* `of` (*Output File*): partição real do sistema
* `bs=4M`: tamanho de bloco maior para acelerar a escrita

Aguarde até o comando finalizar e retornar ao prompt.

### 3.5 Reiniciar o Sistema

```bash
reboot
```

## 🔍 Por que isso funciona?

O Android é, fundamentalmente, um sistema Linux. As partições de boot, vendor e system são expostas como dispositivos de bloco em `/dev/`.
Com acesso **root**, é possível sobrescrever essas partições **enquanto o sistema está em execução**, de forma controlada.

Ao reiniciar:

* O bootloader carrega o mesmo boot.img já funcional
* O novo `vendor.img` é montado
* As regras de **ueventd** e **SELinux** atualizadas entram em vigor

Essa técnica permite continuar o desenvolvimento mesmo quando o Fastbootd se mostra instável ou inutilizável.

## ✅ Resultado Esperado

Após o reboot:
* O ESP32 é corretamente enumerado
* `/dev/ttyUSB*` ou `/dev/ttyACM*` pertence a `system:system`
* A HAL consegue acessar o dispositivo sem violações SELinux

Esta etapa conclui a **integração completa de baixo nível**: Kernel + Vendor + Políticas de Segurança.


# 🧪 Testes e Validação da Integração (Kernel + Vendor + ESP32)

Esta seção valida, de ponta a ponta, toda a cadeia de integração:

**`Kernel → ueventd → SELinux → User Space → ESP32`**


## ✅ Verificando se o Flash Funcionou

Antes de conectar o ESP32, confirme que o dispositivo está executando **a imagem compilada recentemente**.

Entre no shell:

```bash
adb shell
```

### 1. Verificar data de build do Vendor

```bash
getprop ro.vendor.build.date
```

**Esperado**: data/hora correspondente à última compilação.

### 2. Verificar fingerprint do Vendor

```bash
getprop ro.vendor.build.fingerprint
```

Confirme se o fingerprint corresponde ao build (`userdebug`, chaves de teste, etc.).

## 🎯 Testando o ESP32

### 1. Preparar o ESP32 (Código Arduino)

Grave o código abaixo no ESP32:

```cpp
void setup() {
  Serial.begin(115200);
}

void loop() {
  Serial.println("Android, voce esta me ouvindo?");
  delay(1000);
}
```

> ⚠️ A velocidade configurada é **115200** e deve ser usada no Android.

### 2. Preparar o Android (Shell)

```bash
adb root
adb shell
```

#### Passo A – Verificar existência do nó

```bash
ls -l /dev/ttyUSB0
```

Se não existir, reconecte o cabo USB.

#### Passo B – Configurar a porta serial

```bash
stty -F /dev/ttyUSB0 115200 raw
```

Em caso de erro:

```bash
stty -F /dev/ttyUSB0 115200 sane
stty -F /dev/ttyUSB0 raw
```

#### Passo C – Ler os dados

```bash
cat /dev/ttyUSB0
```

## 📟 Resultado Esperado

```text
Android, voce esta me ouvindo?
Android, voce esta me ouvindo?
Android, voce esta me ouvindo?
```

## ✅ Conclusão da Etapa

Com Kernel, ueventd e SELinux corretamente configurados:

* O ESP32 é enumerado sem conflitos;
* A porta serial é acessível pela HAL;
* O SELinux não bloqueia a comunicação;
* O sistema está pronto para a implementação da **HAL Serial definitiva** e integração com o Framework Android.

