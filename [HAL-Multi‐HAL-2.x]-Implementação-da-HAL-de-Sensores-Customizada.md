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

## 2. Arquitetura da Solução Desenvolvida

O sistema opera interceptando dados da porta serial, convertendo-os em eventos do Android e injetando-os no framework de sensores.
Diagrama de Integração (Hardware ↔ Android)

<img width="8192" height="755" alt="image" src="https://github.com/user-attachments/assets/23eee1e4-d469-4ae3-b53b-cca248f49c9d" />


