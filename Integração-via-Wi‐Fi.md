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

# HACK: Permite que HALs usem sockets de rede (Necessário para a Feature Wi-Fi)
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

## 1.2. BONUS FEATURE: Integração via Wi-Fi (Por que não USB?)


Durante a validação no emulador, optamos por utilizar Sockets **`TCP (Wi-Fi)`** para comunicação entre o Android e o ESP32, em vez de USB Serial.

**O Problema dos Drivers no Kernel Goldfish**

Ao analisar o Kernel 6.1 pré-compilado do emulador (**`goldfish`**), verificamos que ele não possui os drivers necessários para conversores USB-Serial comuns (CP210x e CH340), usados na maioria das placas ESP32.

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




