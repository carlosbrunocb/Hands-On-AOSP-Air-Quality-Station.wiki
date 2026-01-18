# <a id="Kernel_HAL"></a> <img width="24" height="24" src="" alt="sheets"/> Kernel, Permissões e HAL

Nesta etapa, configuramos o sistema operacional Android para receber o hardware externo. O objetivo é garantir que o Kernel reconheça o ESP32, e que o sistema dê permissão de acesso e que a HAL (Hardware Abstraction Layer) para a leitura dos dados sem ser bloqueada pelo SELinux.

## 🛠️ Etapa 1: Habilitar Drivers no Kernel (Kernel Config)
**Objetivo**: Garantir que, quando o ESP32 estiver conectado, o Kernel crie automaticamente o arquivo /dev/ttyUSB0.

>**`Notas`**:
>
> Para o projeto utilizaremos os drivers padrão da indústria (CDC-ACM e USB-SERIAL), movendo a lógica de negócio do Kernel Space para o User Space (HAL) para manter maior estabilidade e compatibilidade com o ecossistema Android. Ou seja, configurar o Android para incorporar, habilitar e usar os drivers dentro AOSP.

### Diagnóstico: verificação se os módulos do ESP32 estão ativados no kernel do AOSP
**Objetivo**: Verificar a presença dos módulos `usbserial`, `cp210x` ou `ch341` na configuração do Kernel (Kconfig).

> **`Nota`**: 
>
> O Kernel Android precisa desses drivers para converter os sinais do barramento USB em uma interface de terminal serial (`/dev/ttyUSBx`). Sem essa configuração, o sistema operacional é incapaz de criar o canal de comunicação necessário para que as camadas superiores (HAL e Apps) interajam com o ESP32.





1. Verificação e Suporte de Drivers no Kernel

Para que o Android "converse" com o ESP32, o Kernel precisa dos drivers corretos. O ESP32 geralmente se comunica de duas formas via USB:

    CP210x / FTDI (USB Serial): Usado em placas de desenvolvimento comuns. Requer drivers específicos (ftdi_sio ou cp210x).

    CDC/ACM (Abstract Control Model): Usado pelo ESP32-S2/S3 nativo ou Arduino Uno. Requer o driver cdc_acm.

1.1. Diagnóstico do Kernel (config.gz)

Verificamos a configuração do Kernel extraindo o arquivo config.gz do dispositivo em execução para confirmar o suporte.

Análise dos Drivers:

    CONFIG_USB_SERIAL_FTDI_SIO=m: Presente. Indica suporte ao chip FTDI (nosso hardware atual). O =m significa que é um módulo carregável.

    CONFIG_USB_ACM=m: Verificado. Necessário para dispositivos que emulam terminais padrão (CDC).

    CONFIG_USB_SERIAL_CP210X: Ausente/Inativo. Observação para o futuro: Ao migrar para o hardware final (G100), se usarmos chips da Silicon Labs, precisaremos ativar isso no defconfig.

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