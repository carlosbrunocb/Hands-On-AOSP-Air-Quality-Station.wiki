# Implementação da HAL/Multi-HAL 2.x de Sensores Customizada

Esta página documenta a implementação da camada de abstração de hardware (HAL) para a integração da estação de qualidade do ar (Projeto AirStation/ESP32) no Android 14 (LineageOS 21) rodando no Motorola Moto G100 (Nio).

A solução utiliza a arquitetura **Android Sensors Multi-HAL 2.0**, permitindo a coexistência de sensores customizados externos com os sensores nativos do dispositivo.

---

## 1. Estrutura do Projeto

A implementação segue os princípios **SOLID**, focando na responsabilidade única (SRP) e segregação de interfaces. O código reside em **`device/motorola/nio/sensors/airquality/`**.

### Árvore de Arquivos
```text
sensors/airquality/
├── Android.bp                 # Script de build (Soong)
├── sensors_airquality.xml     # Manifesto de sensores (opcional/moderno)
├── simple_test.cpp            # Ferramenta de teste de sanidade (NDK)
├── AirQualitySubHal.h         # [Controller] Gerencia ciclo de vida e eventos
├── AirQualitySubHal.cpp       # [Controller] Gerencia ciclo de vida e eventos
├── sensors/
│   └── AirQualitySensor.h     # [Model] Definição dos atributos de cada sensor
│   └── AirQualitySensor.cpp   # [Model] Definição dos atributos de cada sensor
├── io/
│   └── SerialReader.h         # [IO] Leitura assíncrona da porta serial (ttyUSB0)
│   └── SerialReader.cpp       # [IO] Leitura assíncrona da porta serial (ttyUSB0)
└── utils/
    ├── JsonParser.h           # [Util] Decodificação de JSON para Float
    ├── JsonParser.cpp         # [Util] Decodificação de JSON para Float
    └── AirData.h              # [DTO] Estrutura de dados intermediária
```

## 2. Arquitetura da Solução Desenvolvida

O sistema opera interceptando dados da porta serial, convertendo-os em eventos do Android e injetando-os no framework de sensores.

### Diagrama de Integração (Hardware ↔ Android)
<img height="142" alt="image" src="https://github.com/user-attachments/assets/9bbd9d41-09c2-4fdc-806e-96790fed0273" />


## 3. Hierarquia de Classes (Design de Código)

A implementação C++ foi estruturada para desacoplar a leitura física (Serial) da lógica de negócios (HAL).
- **AirQualitySubHal**: Implementa a interface **`ISensorsSubHal`** do Google. Atua como **Facade**.
- **SerialReader**: Gerencia a thread de leitura e o descritor de arquivo.
- **JsonParser**: Classe utilitária pura para **conversão de dados**.
- **AirQualitySensor**: Abstração de um sensor individual (PM2.5, CO, etc.).

### Diagrama de Classes
<img height="1256" alt="image" src="https://github.com/user-attachments/assets/b240cfa8-7457-4be6-94a6-5de16b211b75" />

## 4. Compilação e Deploy

Para embarcar a solução no Motorola G100 (LineageOS 21), siga os passos abaixo.

### 4.1. Compilação

No diretório raiz do Android, execute:
```bash
# Carregar ambiente
source build/envsetup.sh
lunch lineage_nio-userdebug

# 1. Compilar a Biblioteca da HAL (.so)
m sensors.airquality

# 2. Compilar a Ferramenta de Teste (Executável)
m airquality_test
```

### 4.2. Instalação (Deploy via ADB)

Como foi modificado a partição **`/vendor`**, é necessário acesso **root** e **remontagem**.
```bash
adb root && adb remount

# 1. Instalar a HAL
adb push out/target/product/nio/vendor/lib64/hw/sensors.airquality.so /vendor/lib64/hw/

# 2. Atualizar Configuração (hals.conf)
# Certifique-se que o arquivo lista: sensors.airquality.so
adb push device/motorola/nio/sensors/airquality/hals.conf /vendor/etc/sensors/

# 3. Instalar Dependência JSON (se necessário)
adb push out/target/product/nio/vendor/lib64/libjsoncpp.so /vendor/lib64/

# 4. Instalar Ferramenta de Teste (No sistema para evitar restrições de linker)
adb push out/target/product/nio/system/bin/airquality_test /system/bin/
adb shell chmod +x /system/bin/airquality_test

# 5. Configurar Permissões de Hardware
adb shell chmod 666 /dev/ttyUSB0
```

## 5. Ciclo de Vida e Fluxo de Dados

Abaixo é detalhado o fluxo desde a solicitação do aplicativo até a entrega do dado. A HAL implementa um gerenciamento inteligente de energia: a leitura da serial só ocorre quando pelo menos um sensor está ativo.

### Fluxograma de Operação
<img width="512" alt="image" src="https://github.com/user-attachments/assets/de0b8599-471d-46f5-b078-d8bd4666c8ab" />


<img height="180" alt="image" src="https://github.com/user-attachments/assets/d1a79f71-df16-4d54-ad2a-d437cd399080" />

## 6. Testes e Validação

### 6.1. Verificações Parciais (Carregamento do Módulo)

Para confirmar se a HAL foi carregada corretamente pelo Multi-HAL:
```bash
# Reinicia a camada de HAL
adb shell stop vendor.sensors-hal-2-0-multihal
adb shell start vendor.sensors-hal-2-0-multihal

# Verifica nos logs se a biblioteca foi encontrada
adb logcat -v color -s SensorsMultiHal AirQualitySubHal
```

**_Saída esperada_**: `AirQualitySubHal: Entry Point CHAMADO!`

### 6.2. Teste de Hardware (Kernel)

Verificar se o kernel reconheceu o conversor USB-Serial:
```bash
adb shell dmesg -w | grep tty
```

**_Saída esperada_**: `cp210x converter now attached to ttyUSB0`

###  6.3. Teste de Sanidade (End-to-End)

Utilize a ferramenta `airquality_test` compilada anteriormente. Ela simula um cliente do **SensorManager** sem precisar de UI.
```bash
# Executar teste
adb shell airquality_test
```

**Saída de Sucesso**:
```bash
==========================================
   TESTE DE SANIDADE - PROJETO AIRSTATION 
==========================================
Varrendo sensores do sistema...
>>> SENSOR ENCONTRADO! <<<
Nome:   Sensor de Particulas PM2.5
Vendor: Projeto AirStation (ESP32)

[1/3] Solicitando ativacao...
[2/3] Sensor ATIVO. Aguardando dados...
   -> [DADO RECEBIDO] PM2.5: 12.50 (Timestamp: 879123123)
   -> [DADO RECEBIDO] PM2.5: 13.10 (Timestamp: 879124123)
SUCESSO: Recebemos leituras do hardware!
```

***

# Configuração do Ecossistema (Build System)

Para que o Android reconheça e compile a nova HAL, três arquivos principais precisam ser configurados corretamente.

## 1. Lista de Carregamento (`hals.conf`)
O Multi-HAL lê este arquivo em tempo de execução para saber quais bibliotecas `.so` deve carregar.

* **Local:** `device/motorola/nio/sensors/airquality/hals.conf`
* **Destino no dispositivo:** `/vendor/etc/sensors/hals.conf`

**O que alterar:**
Adicione o nome da biblioteca gerada (`sensors.airquality.so`) ao final da lista existente.

```text
sensors.moto.so        # HAL Original da Motorola
sensors.ssc.so         # Sensor Hub Qualcomm
sensors.airquality.so  # <--- INSERIR ESTA LINHA (Nova HAL)
```

## 2. Regras de Produto (`device.mk`)

Este arquivo diz ao sistema de build (Make) quais módulos devem ser incluídos na imagem final da ROM e onde copiar os arquivos de configuração.
- **Local**: `device/motorola/nio/device.mk` (ou `nio.mk`)

### Insira o seguinte bloco:
```mk
# --- Integração da Estação AirQuality (ESP32) ---

# 1. Pacotes para compilar e instalar
# Inclui a HAL e a biblioteca JSON necessária para o parser
PRODUCT_PACKAGES += \
    sensors.airquality \
    libjsoncpp

# 2. Configuração do Multi-HAL
# Substitui o hals.conf original pelo nosso modificado que inclui a nova HAL
PRODUCT_COPY_FILES += \
    device/motorola/nio/sensors/airquality/hals.conf:$(TARGET_COPY_OUT_VENDOR)/etc/sensors/hals.conf

# 3. Permissões (Opcional, mas recomendado para produção)
# Garante que o arquivo de manifesto XML seja copiado (se estiver usando HIDL moderno)
PRODUCT_COPY_FILES += \
    device/motorola/nio/sensors/airquality/sensors_airquality.xml:$(TARGET_COPY_OUT_VENDOR)/etc/sensors/sensors_airquality.xml
```

## 3. Script de Compilação (`Android.bp`)

Define como o código C++ será transformado em binário. É crucial definir as dependências corretas para evitar erros de linkagem (como "missing symbol").
- **Local**: `device/motorola/nio/sensors/airquality/Android.bp`

**Configuração Crítica da Biblioteca HAL** (`cc_library_shared`):
```groovy
cc_library_shared {
    name: "sensors.airquality",  // Nome usado no PRODUCT_PACKAGES
    vendor: true,                // Instala em /vendor/lib64/
    relative_install_path: "hw", // Instala dentro de hw/ (caminho padrão de HALs)
    proprietary: true,

    srcs: [
        "AirQualitySubHal.cpp",
        "io/SerialReader.cpp",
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
    ],
}
```

**Configuração da Ferramenta de Teste** (`cc_binary`): Para o binário de teste (`airquality_test`), removemos a flag `vendor: true` para facilitar o uso de bibliotecas de sistema durante a depuração.
```groovy
cc_binary {
    name: "airquality_test",
    srcs: ["simple_test.cpp"],
    
    // Não definir 'vendor: true' permite acesso fácil a libandroid (System)
    // Isso facilita testes rápidos via adb shell
    
    shared_libs: [
        "libandroid", // Acesso ao SensorManager
        "liblog",
        "libutils",
    ],
}
```


