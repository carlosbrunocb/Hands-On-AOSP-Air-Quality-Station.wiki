# ADB Wireless no LineageOS — Guia Passo a Passo

Esta seção descreve como habilitar e conectar o ADB Wireless (Depuração sem fio) em builds LineageOS, sem necessidade de cabo USB após o pareamento inicial.

## Pré-requisitos

* Telefone e PC na **mesma rede Wi‑Fi**.
* Opções do desenvolvedor habilitadas no telefone.
* `adb` funcional no PC.

## 1) Ativar Depuração sem fio no telefone

No telefone:

```
Configurações
→ Sistema
→ Opções do desenvolvedor
→ Depuração sem fio (Wireless debugging)
```

> * Ative **Depuração sem fio**.
> * Aguarde o serviço iniciar.

## 2) Abrir a tela de pareamento

Ainda em **Depuração sem fio**:

* Toque em:

> **Parear dispositivo com código de pareamento**

Você verá:

* **Endereço IP e Porta de pareamento** (ex.: 192.168.1.8:41391)
* **Código de 6 dígitos** (ex.: 937789)

> ⚠️ **Importante**
> O ip e a porta exibida nesta tela é **apenas para pareamento**.
> Ela não deve ser usada para `adb connect`.

## 3) Parear pelo PC

No PC, use exatamente o **IP** e a **porta de pareamento** mostrados na tela de pareamento por código:

```bash
adb pair IP:PORTA_PAREAMENTO
```

Exemplo:

```bash
adb pair 192.168.1.8:41391
```

Quando solicitado:

```
Enter pairing code: xxxxxx
```

Digite o **código de 6 dígitos** exibido no telefone na tela de Parear dispositivo com código de pareamento.

Resultado esperado:

```
Successfully paired to 192.168.1.8:41391 [guid=...]
```

## 4) Conectar via ADB Wireless

Volte à tela principal de **Depuração sem fio** no telefone.

Anote:

* **Endereço IP e porta** (ex.: 192.168.1.8:38751)

> ⚠️ **Esta é a porta de conexão real do ADB.**

No PC:

```bash
adb connect IP:PORTA_CONEXAO
```

Exemplo:

```bash
adb connect 192.168.1.8:38751
```

## 5) Verificar conexão

```bash
adb devices
```

Resultado esperado:

```
List of devices attached
192.168.1.8:38751    device
```

---

## Erros comuns

### ❌ Usar a porta errada

```bash
adb connect IP:PORTA_PAREAMENTO
```

Resultado:

```
failed to connect: Connection refused
```

**Causa:**

* A porta de pareamento fecha após o pareamento.
* Ela não aceita conexões ADB normais.

### ❌ Erro: Unable to start pairing client

```bash
adb pair IP:PORTA
```

**Causas comuns:**

* Porta incorreta (porta de conexão em vez da de pareamento).
* Serviço ADB Wireless ainda não inicializado no telefone.

**Correção:**

1. Desativar e reativar **Depuração sem fio**.
2. Abrir novamente: Parear dispositivo com código de pareamento
3. Usar o novo IP/porta exibido.

## Fluxo resumido

1. Telefone:
   * Ativar Depuração sem fio
   * Abrir "Parear dispositivo com código de pareamento"

2. PC:
   ```bash
   adb pair IP:PORTA_PAREAMENTO
   Enter pairing code: xxxxxx
   Successfully paired to 192.168.0.5:41391 [guid=adb-0075632217-yHrdlX]
   ```

3. Telefone:
   * Anotar IP e **porta de conexão**

4. PC:
   ```bash
   adb connect IP:PORTA_CONEXAO
   adb devices
   ```

## Observações

* O pareamento só precisa ser feito **uma vez** por rede.
* Se o Wi‑Fi mudar, será necessário parear novamente.
* Em builds Lineage instáveis, a tela de pareamento pode não abrir.
  Nesse caso, apenas `adb connect` pode funcionar.

## Exemplo real (Motorola G100 / Lineage 21)

```bash
adb pair 192.168.1.8:41391
Enter pairing code: 937789
Successfully paired to 192.168.1.8:41391 [guid=adb-0075632217-yHrdlX]

adb connect 192.168.1.8:38751
connected to 192.168.1.8:38751

adb devices
List of devices attached
192.168.1.8:38751    device
```

# Atualização do Kernel via Fastboot (Inclusão de Novos Drivers)

Esta seção descreve o fluxo completo para recompilar **apenas o kernel/boot.img** após alterações em configurações de drivers (ex: USB Serial) e atualizar o dispositivo via Fastboot, sem recompilar a ROM inteira.

## Pré-requisitos

* Ambiente de build LineageOS configurado e funcional
* Árvore de fontes sincronizada (`repo sync` concluído)
* Dispositivo com bootloader desbloqueado
* ADB e Fastboot instalados
* Kernel configurado e integrado ao device tree


## 1) Modificar as configurações do kernel

Exemplo: habilitar drivers USB Serial para ESP32 e adaptadores comuns.

Arquivo:

```bash
nano ~/android/lineage/kernel/motorola/sm8250/arch/arm64/configs/vendor/ext_config/nio-default.config
```

Adicionar:

```bash
# --- Drivers USB Serial para Estação de Qualidade do Ar (ESP32) ---
CONFIG_USB_SERIAL=y
CONFIG_USB_SERIAL_GENERIC=y
CONFIG_USB_SERIAL_CP210X=y
CONFIG_USB_SERIAL_CH341=y
CONFIG_USB_SERIAL_FTDI_SIO=y
CONFIG_USB_ACM=y
```

## 2) Voltar para a raiz do projeto

```
croot
```

## 3) Limpeza opcional do kernel (recomendado se houver erro de build)

```
cd kernel/motorola/sm8250
make mrproper
cd ../../../..
```

> **Observação**: esta limpeza remove artefatos antigos do kernel. Não é necessária em todo rebuild.

## 4) Recompilar apenas a imagem de boot

```
mka bootimage
```

> Isso irá gerar uma nova `boot.img` com o kernel atualizado.

## 5) Localizar a nova boot.img

```
cd out/target/product/nio/
ls -lh boot.img
```

## 6) Reiniciar o dispositivo em modo bootloader

Dispositivo conectado via adb use:

```
adb reboot bootloader
```

Se o dispositivo não inicializa, conecta via adb ou o touch não funciona:

* Desligue o aparelho
* Pressione **Volume – + Power** até entrar no Fastboot

## 7) Verificar conexão Fastboot

```
fastboot devices
```

Deve retornar algo como:

```
0075632217	fastboot
```

## 8) Flash da nova imagem de boot

```
fastboot flash boot boot.img
```

## 9) Reiniciar o sistema

```
fastboot reboot
```

## 10) Verificação em runtime (exemplo: USB Serial)

Após o boot:

```
adb shell dmesg | grep -iE "cp210|ch34|ftdi|usbserial|cdc"
```

Saída esperada (exemplo):

```
usbcore: registered new interface driver usbserial_generic
usbcore: registered new interface driver ch341
usbcore: registered new interface driver cp210x
usbcore: registered new interface driver ftdi_sio
usbcore: registered new interface driver cdc_acm
```

Conectar o ESP32 e validar:

```
adb shell dmesg | grep cp210x
adb shell ls -l /dev/ttyUSB*
```

Saída esperada:

```
cp210x 1-1:1.0: cp210x converter detected
usb 1-1: cp210x converter now attached to ttyUSB0
crw-rw---- 1 bluetooth bluetooth 188,   0 /dev/ttyUSB0
```

## Observações importantes

* Este fluxo atualiza **apenas o kernel** (boot.img)
* Não altera `system`, `vendor` ou `dtbo`
* Ideal para:
  * novos drivers
  * ajustes de config
  * debug rápido

## Problemas comuns

### Bootloop após flash

* Reverter para boot.img anterior:

```
fastboot flash boot boot.img.backup
```

### Dispositivo não reconhece USB Serial

* Verificar se o driver está habilitado:

```
adb shell zcat /proc/config.gz | grep USB_SERIAL
```

* Verificar logs:

```
adb shell dmesg | grep usb
```

---

## Conclusão

Este procedimento permite iterar rapidamente em mudanças de kernel sem recompilar toda a ROM, reduzindo o tempo de ciclo e facilitando o debug de drivers e integrações de hardware.

***

# 🐞 Guia de Debug e Testes - AirQuality HAL

Este secção descreve os procedimentos padrão para depurar, monitorar e reiniciar a camada de abstração de hardware (HAL) dos sensores de qualidade do ar (Projeto AirStation/ESP32).

## Pré-requisitos
* Acesso ADB configurado.
* Dispositivo com build `userdebug` ou `eng` (para acesso root).
* Comandos executados via terminal.

## 1. Monitoramento em Tempo Real (Logcat)

Para visualizar o fluxo de dados entre o Hardware (ESP32) e o Android, utilizamos o `logcat` filtrando pelas tags específicas da nossa implementação.

### Comandos

```bash
# 1. Limpa o buffer de logs antigos para facilitar a leitura
adb logcat -c

# 2. Inicia o monitoramento filtrado (Recomendado)
adb logcat -v color -s AirQualitySubHal AirQualitySerial SensorsMultiHal
```

### O que as tags significam?

- **AirQualitySubHal**: Exibi o ciclo de vida (Inicialização, `activate`, `batch`, `flush`). Permite averiguar se o Android acionou a HAL e o monitoramento dos sensores.
- **AirQualitySerial**: Exibi a comunicação RAW (bruta), entrada e saída de dados da interface serial (`dev/ttyUSB*`). Monitora o JSON chegando do ESP32 e o resultado do parse.
- **SensorsMultiHal**: Exibi logs do "Gerente" do Android (útil para ver se a biblioteca .so foi carregada corretamente).

## 2. Verificação de Registro no Sistema (Dumpsys)

Para confirmar se o Framework do Android (SensorService) reconheceu e registrou os sensores corretamente na lista global do sistema.

**Comando**:
```Bash
adb shell dumpsys sensorservice | grep -iE AirStation -A 5
```

**Resultado esperado**:

Blocos de informações contendo o nome do sensor, o handle e o consumo de energia:
```bash
... Sensor de Particulas PM2.5 | Projeto AirStation (ESP32) | ver: 1 | type: com.airstation.sensor.pm25(65537)       ...
... Sensor de Particulas PM10 | Projeto AirStation (ESP32) | ver: 1 | type: com.airstation.sensor.pm10(65538)        ...
... Sensor de Monoxido de Carbono (CO) | Projeto AirStation (ESP32) | ver: 1 | type: com.airstation.sensor.co(65539) ...
```

## 3. Depuração de Hardware/Kernel (Dmesg)

Se o logcat não mostrar dados chegando, deve -se verificar se o Kernel Linux detectou a conexão USB física com o ESP32.
Comando
```Bash
adb shell dmesg -w | grep tty
```

**Resultado esperado**:
- Ao conectar o USB, deve aparecer: **`cp210x converter now attached to ttyUSB0`**.
- Se aparecerem erros de "disconnect" ou falha de permissão, o problema é físico (cabo/porta) ou de permissão (chmod).

## 4. Reiniciar a HAL (Hot Reload)

Durante o desenvolvimento, se você fizer um adb push de uma nova versão da biblioteca `.so`, não é necessário reiniciar o celular inteiro. Basta reiniciar o serviço da HAL.

**Comandos**:
```Bash
# Ganhar acesso root (necessário para parar serviços de vendor)
adb root

# Parar o serviço da Multi-HAL 2.0
adb shell stop vendor.sensors-hal-2-0-multihal

# Iniciar novamente (a nova lib será recarregada)
adb shell start vendor.sensors-hal-2-0-multihal
```

**Nota**: Ao reiniciar a HAL, os sensores ficarão indisponíveis por alguns segundos. O SensorService tentará se reconectar automaticamente.

# 📘 Redução de Tamanho da Partição Vendor no LineageOS 21

## 📌 Contexto

Durante o desenvolvimento e integração de novos drivers e módulos (como o Sub-HAL de sensores), foi identificado um erro recorrente durante a geração da imagem `vendor.img`:
```
No space left on device
```

Esse problema ocorre porque a partição **vendor** em dispositivos baseados no SoC **Qualcomm SM8250** possui um tamanho físico limitado (≈ 608 MB).

Para viabilizar a inclusão dos novos componentes, foi necessário reduzir o tamanho da imagem removendo pacotes não essenciais.

## 🎯 Objetivo

Liberar espaço na partição `vendor` removendo aplicativos e serviços proprietários não críticos, garantindo espaço suficiente para:
- Drivers customizados
- HALs adicionais
- Configurações específicas do projeto

## 📂 Arquivo Modificado

O ajuste foi realizado no seguinte arquivo:
```
vendor/motorola/sm8250-common/sm8250-common-vendor.mk
```

Este arquivo define os pacotes incluídos na imagem `vendor.img`.

## 🛠️ Modificação Realizada

No arquivo `.mk`, foram removidos (ou comentados) pacotes pesados dentro da variável:
```
PRODUCT_PACKAGES += \
```

### Pacotes Removidos

Os seguintes componentes foram desabilitados:
Pacote              | Descrição
------------------- | --
CneApp              | Connectivity Engine da Qualcomm
ImsRcsService       | Serviços RCS (Rich Communication Services)
QtiTelephonyService | Extensões de telefonia Qualcomm
WfdService          | Wi-Fi Display / Miracast
ims                 | Dependências do subsistema IP Multimedia

### Exemplo de Alteração

Antes:
```
PRODUCT_PACKAGES += \
    CneApp \
    ImsRcsService \
    QtiTelephonyService \
    WfdService \
    ims
```

Depois:
```
# PRODUCT_PACKAGES += \
#     CneApp \
#     ImsRcsService \
#     QtiTelephonyService \
#     WfdService \
#     ims
```

Ou remoção direta, conforme política do projeto.

## 📈 Resultado Obtido

Após a modificação:
- 📉 Redução do tamanho da `vendor.img`: **~30MB a 50MB**
- ✅ Build concluído com sucesso
- ❌ Erro "No space left on device" eliminado
- 📦 Espaço liberado para novos módulos

## ⚠️ Impactos e Considerações

### Funcionalidades Afetadas

Com a remoção dos pacotes, as seguintes funcionalidades podem ser parcialmente impactadas:
- RCS (mensagens avançadas)
- Wi-Fi Display (Miracast)
- Serviços IMS proprietários
Essas funcionalidades **não são essenciais** para o funcionamento do sensor de qualidade do ar ou para o desenvolvimento do projeto.
