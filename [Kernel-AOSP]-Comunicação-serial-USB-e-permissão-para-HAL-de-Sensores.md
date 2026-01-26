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
> O Kernel Android precisa desses drivers para converter os sinais do barramento USB em uma interface de terminal serial (`/dev/ttyUSBx`). Sem essa configuração, o sistema operacional é incapaz de criar o canal de comunicação necessário para que as camadas superiores (HAL e Apps) interajam com o ESP32.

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
> - **CONFIG_USB_SERIAL_FTDI_SIO=m**: Presente. Indica suporte ao chip FTDI (nosso hardware atual). O =m significa que é um módulo carregável.
> - **CONFIG_USB_ACM=m**: Verificado. Necessário para dispositivos que emulam terminais padrão (CDC).
> - **CONFIG_USB_SERIAL_CP210X** is not set: Ausente/Inativo.

## 📂 Localização do Arquivo de Configuração

No caso do dispositivo **Motorola Nio (sm8250)**, a configuração adicional do Kernel é realizada por meio de um arquivo de *ext_config*, que permite estender a configuração base do SoC (kona) sem modificá-la diretamente.

Caminho esperado do arquivo:

```text
kernel/motorola/sm8250/arch/arm64/configs/vendor/ext_config/nio-default.config
```

> Notas: <br>
> Caso o arquivo não esteja nessa pasta pode-se fazer um busca dentro da pasta lineage [AOSP] com comando:
> `find . -name "nio*.config"` ou `find . -name "*.config"` <br>
> Este comando irá retorna a localização dos possíveis arquivos de configuração para habilitar os drivers que irão para o kernel.

Abra (ou crie) o arquivo:

```bash
nano kernel/motorola/sm8250/arch/arm64/configs/vendor/ext_config/nio-default.config
```

> **Nota**
> Caso o arquivo não exista, ele será criado automaticamente. Isso é aceitável, pois o `BoardConfig.mk` do dispositivo já referencia esse arquivo durante o processo de build do Kernel. Esse arquivo se encontra no diretório: `device/motorola/nio/`. E, segundo o seu contéudo conseguimos verificar qual o arquivo alvo de configuração do kernel, como ilustrado abaixo:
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


#### 1.1.1. Integração de Drivers USB-Serial no Kernel
Processo de integração nativa de drivers USB-Serial no Kernel do Android (LineageOS 23/Android 16), permitindo a comunicação direta com dispositivos como o ESP32 via emulador.
<br><br>
**a. Alteração de Módulo (`m`) para Embutido (`y`)** <br>
Para garantir a comunicação com o ESP32 sem a necessidade de gerenciar o carregamento manual de módulos (insmod) ou depender da estrutura de pastas `/lib/modules` no Android, alteramos o driver para ser compilado dentro do binário do Kernel.

**Arquivos Modificados** <br>
Edite os fragmentos de configuração do Kernel de acordo com a versão utilizada pelo seu emulador:
- **`kernel/configs/v/android-6.1/android-base.config`**
- **`kernel/configs/v/android-6.6/android-base.config`**

**Linhas a Alterar ou Adicionar** <br>
Adicione ou altere as flags para:
```bash
CONFIG_USB_SERIAL=y
CONFIG_USB_SERIAL_FTDI_SIO=y
CONFIG_USB_SERIAL_CP210X=y
```
<br>

**b. Recompilação e Averiguação** <br>
Faça inicialização do script, carregue as variáveis de ambiente e o dispositivo alvo e compile:
```bash
source build/envsetup.sh
lunch lineage_sdk_phone_x86_64-bp2a-userdebug
m
```

Para verificar se as mudanças realizadas no arquivo `.config` foram aplicadas execute o seguinte comando após iniciada a emuladoção:
```bash
adb shell zcat /proc/config.gz | grep -E "CONFIG_USB_SERIAL|CONFIG_USB_SERIAL_FTDI_SIO|CONFIG_USB_SERIAL_CP210X"
```
- **O que esperar**:
  - Se aparecer `=y`, o driver está embutido (sucesso).
  - Se aparecer `=m`, ele é um módulo (precisa de insmod).
  - Se não aparecer nada ou estiver comentado, o driver não foi incluído.

> **`Nota`**: 
>
> Se o comando `zcat /proc/config.gz` falhar por "arquivo não encontrado", significa que a opção CONFIG_IKCONFIG_PROC não está habilitada no seu kernel.
<br>

**c. Verificação se o driver está ativo** <br>
Execute:
```bash
adb shell dmesg | grep -i usb
```
Procure por linhas que mencionem o fabricante do chip (FTDI ou CP210x). <br>
Exemplo de saída de sucesso: <br>
`usb 1-1: FTDI USB Serial Device converter now attached to ttyUSB0` <br>
ou <br>
`cp210x 1-1:1.0: cp210x converter detected`

Se essas linhas forem mostradas no terminal, o kernel reconheceu o hardware e o driver correto foi associado a ele.



### 1.2. Cenário B: Produção no Motorola G100 (nio / ARM64)
Para o hardware real, os drivers de microcontroladores costumam vir desativados por padrão pelos fabricantes (OEMs) precisando ser habilitado no código-fonte do Kernel da Motorola que o LineageOS gerencia.

**Ação Prática: Modificação do arquivo defconfig**
Esta etapa deve ser realizada após o comando `breakfast nio`, que baixa os fontes do kernel para a pasta `kernel/motorola/sm8250`.

1. **Local do arquivo:** `kernel/motorola/sm8250/arch/arm64/configs/vendor/nio_defconfig`
2. **Configuração manual:** Adicionar as seguintes linhas ao final do arquivo para garantir que os drivers sejam compilados como embutidos (**`=y`**):
```bash
# Suporte para Estação de Qualidade do Ar (ESP32)
CONFIG_USB_SERIAL=y
CONFIG_USB_SERIAL_CP210X=y
CONFIG_USB_SERIAL_FTDI_SIO=y
CONFIG_USB_SERIAL_CH341=y
CONFIG_USB_ACM=y
```

> **Por que usar `=y` em vez de `=m`?** <br>
> No G100, ao usar =y (built-in), o driver faz parte do núcleo do kernel. Isso evita a necessidade de gerenciar o carregamento de módulos (insmod) manualmente via script de inicialização, tornando a comunicação com o ESP32 mais estável e automática.

### 1.3. Validação (Comum a ambos os cenários)
Após realizar o Passthrough (no emulador) ou o Flash da imagem (no G100), a confirmação de sucesso é feita verificando a existência do "nó" de dispositivo:
```bash
adb shell ls -l /dev/ttyUSB*
# OU
adb shell ls -l /dev/ttyACM*
```
**Resultado esperado**: `crw-rw---- 1 root dialout 188, 0 /dev/ttyUSB0`

-----------

2. Configuração de Permissões de Dispositivo (ueventd)


O Android, por padrão, restringe o acesso aos arquivos em /dev apenas ao usuário root. Para que a nossa HAL (que roda com usuário de sistema ou restrito) acesse o USB, precisamos configurar o daemon de eventos (ueventd).
2.1. Arquivo Modificado

    Local: device/generic/goldfish/ueventd.ranchu.rc (Emulador) ou device/motorola/g100/ueventd.rc (Hardware Real).

2.2. Regras Adicionadas

Adicionamos regras abrangentes para cobrir qualquer variante de comunicação do ESP32:

    Explicação das Permissões:

        0660: Permissão de Leitura e Escrita para o Dono e para o Grupo.

        system: Dono do arquivo.

        system: Grupo do arquivo. Isso permite que serviços do sistema (como nossa HAL) acessem o hardware sem precisar de root total.

3. Políticas de Segurança (SELinux)

O Android utiliza o SELinux (Security-Enhanced Linux) para controle de acesso obrigatório. Mesmo com as permissões de arquivo (ueventd) corretas, o SELinux bloqueará a HAL se não houver uma política explícita permitindo o acesso.
3.1. Definição do Domínio da HAL (hal_airquality.te)

Criamos um arquivo de política .te (Type Enforcement) para "batizar" nossa HAL e dar superpoderes controlados a ela.

Arquivo: device/generic/goldfish/sepolicy/common/hal_airquality.te
3.2. Mapeamento de Contexto (file_contexts)

Precisamos dizer ao Android que o executável da nossa HAL (o arquivo binário) pertence ao domínio que criamos acima.

Arquivo: device/generic/goldfish/sepolicy/common/file_contexts
4. Estratégia de Implementação (Resumo)

Para garantir robustez e portabilidade do projeto Air Quality Station, adotamos a seguinte arquitetura de drivers:

    Abordagem Híbrida: O sistema foi configurado para suportar tanto a leitura via driver de Kernel (/dev/ttyUSB0) quanto via API de Usuário (/dev/bus/usb/).

    User Space Driver (Recomendado): Optamos por focar o desenvolvimento da HAL utilizando a libusb / Android USB Host API.

        Por que? Isso remove a dependência de drivers específicos compilados no Kernel. Se trocarmos o FTDI por um CH340, não precisaremos recompilar o Kernel do Android, apenas ajustar o VendorID/ProductID na HAL.

    Segurança: Configuramos o ueventd e o SELinux para conceder acesso apenas ao usuário system, evitando que aplicativos maliciosos de terceiros (user apps) acessem os sensores diretamente sem passar pela nossa HAL.