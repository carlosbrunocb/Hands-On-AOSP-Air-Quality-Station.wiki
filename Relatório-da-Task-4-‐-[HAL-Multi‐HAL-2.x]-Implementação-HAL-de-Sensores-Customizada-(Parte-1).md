# Implementação da HAL/Multi HAL 2.X de Sensores Customizada

**Status:** ✅ Concluído <br>
**Data:** 05/02/2026 <br>
**Contexto:** Desenvolvimento da camada de abstração de hardware (HAL) para integrar a estação de qualidade do ar (ESP32) ao framework de sensores do Android 14 (LineageOS 21).

## 1. Objetivo

Implementar uma **Sub-HAL (Hardware Abstraction Layer)** compatível com o padrão **Android Multi-HAL 2.X**. O objetivo é transformar os dados brutos JSON recebidos via serial (validados na Task 3) em eventos de sensores padronizados (`sensors_event_t`) que possam ser consumidos por qualquer aplicativo Android através da API `SensorManager`.

A entrega engloba a arquitetura C++, scripts de compilação, configuração de permissões e ferramentas de validação.

## 2. Arquitetura da Solução

O projeto foi estruturado seguindo os princípios **SOLID**, separando responsabilidades de I/O, lógica de negócio e definição de modelos. A implementação reside em **`device/motorola/nio/sensors/airquality/`**.

### 2.1 Estrutura de Classes

- **`AirQualitySubHal` (Controller):** Implementa a interface ISensorsSubHal. Gerencia o ciclo de vida, ativação de sensores e roteamento de eventos.
- **`SerialReader` (I/O):** Gerencia a thread de comunicação com `/dev/ttyUSB0`. Implementa um loop de **Polling Ativo (Solicitação-Resposta)**.
- **`JsonParser` (Utility):** Utiliza a biblioteca `libjsoncpp` para converter strings JSON do ESP32 em estruturas C++.
- **`AirQualitySensor` (Model):** Define os atributos estáticos (Vendor, Power, Range) de cada sensor (PM2.5, CO, Temperatura, etc.).

### 2.2 Fluxo de Dados (Hardware ↔ Framework)

O diagrama abaixo ilustra o ciclo de vida implementado, onde a HAL atua como cliente solicitando dados ao ESP32 (servidor/passivo).

<img height="230" alt="image" src="https://github.com/user-attachments/assets/182c9b8e-c17c-417d-9e6a-502cb8755b92" />

## 3. Implementação e Configuração

Para integrar a solução ao sistema de build do Android (Soong/Make), foram configurados os seguintes arquivos:

### 3.1 Definição de Build (`Android.bp`)

Criação da biblioteca compartilhada **`sensors.airquality.so`** e do binário de testes.
```json
cc_library_shared {
    name: "sensors.airquality",
    vendor: true,
    srcs: [
        "AirQualitySubHal.cpp",
        "io/SerialReader.cpp",
        "utils/JsonParser.cpp",
        // ... outros fontes
    ],
    shared_libs: [
        "libbase", "liblog", "libutils", "libjsoncpp",
        "android.hardware.sensors@2.0",
        "android.hardware.sensors@2.0-ScopedWakelock",
    ],
    // ...
}
```

### 3.2 Integração ao Sistema (`device.mk`)

Instruções para copiar a biblioteca e configurações para a partição `/vendor`.
```mk
# Pacotes da HAL
PRODUCT_PACKAGES += sensors.airquality libjsoncpp

# Registro no Multi-HAL
PRODUCT_COPY_FILES += \
    device/motorola/nio/sensors/airquality/hals.conf:$(TARGET_COPY_OUT_VENDOR)/etc/sensors/hals.conf
```

### 3.3 Registro (`hals.conf`)

Arquivo que informa ao **`android.hardware.sensors@2.1-service.multihal`** quais bibliotecas carregar:
```so
sensors.moto.so        # HAL Nativa Motorola
sensors.ssc.so         # Sensor Hub Qualcomm
sensors.airquality.so  # <--- HAL que foi Implementada
```

## 4. Validação e Testes

A validação foi realizada em três etapas: carregamento do módulo, verificação do sistema e teste funcional de ponta a ponta.

### 4.1 Carregamento do Módulo (Logcat)

Verificação se o processo principal da HAL encontrou e carregou a biblioteca customizada.

**Comando:**
```bash
adb logcat -v color -s SensorsMultiHal AirQualitySubHal
```

**Resultado:**
```bash
I SensorsMultiHal: Config file: /vendor/etc/sensors/hals.conf
I SensorsMultiHal: Loaded HAL: sensors.airquality.so
D AirQualitySubHal: Entry Point CHAMADO! Versão reportada: 2
```

### 4.2 Registro no SensorService (Dumpsys)

Confirmação de que o Android reconheceu os sensores e os expôs para os aplicativos.

**Comando:**
```Bash
adb shell dumpsys sensorservice | grep -iE "AirStation" -A 4
```

**Resultado:**
```bash
Sensor: Sensor de Particulas PM2.5
  Type: 65537 (Custom)
  Vendor: Projeto AirStation (ESP32)
  Version: 1
  Power: 0.1 mA
  MaxRange: 1000.0
```

### 4.3 Teste de Sanidade (Functional Test)

Foi desenvolvida uma ferramenta CLI (`simple_test.cpp`) compilada via NDK para simular um aplicativo consumindo dados.

**Comando:**
```Bash
adb shell airquality_test
```

**Log de Saída (Sucesso):**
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

## 5. Desafios e Soluções

Desafio                 | Solução Aplicada
----------------------- | --------------------------
**Parsing JSON em C++** | Integração da `libjsoncpp` diretamente no vendor, garantindo parsing robusto sem reinventar a roda.
**Sincronia Serial**    | Implementação de **Active Polling** na thread de leitura. A HAL envia `GET DATA` e aguarda resposta, evitando buffers desatualizados.
**Build System**        | Ajuste no `device.mk` para incluir `libjsoncpp` no `/vendor/lib64`, resolvendo erros de linkagem em tempo de execução (`dlopen failed`).

## 6. Conclusões da Task

A **Task 4** foi concluída com sucesso. O Moto G100 agora possui uma camada de abstração funcional que traduz a comunicação física (USB/Serial) em eventos de alto nível do Android.

**O que foi entregue:**
- Biblioteca `.so` da HAL compilada e funcional.
- Integração transparente com sensores nativos (Acelerômetro, Giroscópio, etc.).
- Estabilidade verificada em testes de longa duração.

## 7. Estado Final

Com a conclusão desta task, a **implementação da HAL (Hardware Abstraction Layer) de Sensores (C++)** está finalizada e operacional.

O sistema atingiu o nível de Integração Total de Plataforma:
- **HAL (Nativo):** A biblioteca `sensors.airquality.so` gerencia o hardware e expõe os sensores com IDs proprietários (ex: `0x10001` para PM2.5).
- **Preparação do Framework (Java):** Como parte da estratégia de integração (iniciada na Task 5), a classe `android.hardware.Sensor` foi preparada para reconhecer estes novos IDs, eliminando o uso de "magic numbers" na camada de aplicação.
- **Disponibilidade:** Os sensores estão visíveis no `SensorService` e prontos para serem consumidos por aplicações via constantes padronizadas.

**Próximo Passo:** Documentar as alterações na API do Framework Android (Task 5) e desenvolver a aplicação final de visualização dos dados (App/Widget).




