# Integração da HAL ao Android Framework

Esta página documenta as atividades realizadas na Task 5 do projeto, focada na integração profunda (Deep Integration) entre a camada de abstração de hardware (HAL) e o Framework Android (Java). O objetivo foi tornar os sensores customizados (PM2.5, CO, LPG, etc.) visíveis para qualquer aplicativo Android através da API padrão SensorManager.

## 1. Contexto e Arquitetura

Para que aplicativos Android possam acessar os dados do ESP32, é necessário definir "contratos" (IDs e Tipos) no núcleo do sistema operacional.
- **Camada Física**: ESP32 enviando JSON via USB/Serial.
- **HAL (C++)**: sensors.airquality.so lê a serial e converte para eventos do Android.
- **Framework (Java)**: Sensor.java define as constantes públicas para que Apps saibam quais sensores buscar.

## 2. Implementação no Framework (Java)

O arquivo **`Sensor.java`** foi modificado para incluir os novos tipos de sensores da SubHAL da estação de qualidade de ar. Como o Android não possui tipos nativos para PM2.5 ou CO, utilizou-se o intervalo reservado para fabricantes (TYPE_DEVICE_PRIVATE_BASE).

**Caminho do Arquivo**: `frameworks/base/core/java/android/hardware/Sensor.java`
```java
    /**
     * The lowest sensor type vendor defined sensors can use.
     * All vendor sensor types are greater than or equal to this constant.
     */
    public static final int TYPE_DEVICE_PRIVATE_BASE = 0x10000;
    
    // --- IMPLEMENTAÇÃO AIRSTATION ---

    /**
     * @brief Sensor de Material Particulado 2.5 (PM2.5).
     * Unidade: Microgramas por metro cúbico (ug/m3)
     */
    public static final int TYPE_PM25 = 0x10001; // 65537
    public static final String STRING_TYPE_PM25 = "com.airstation.sensor.pm25";

    /**
     * @brief Sensor de Material Particulado 10 (PM10).
     * Unidade: Microgramas por metro cúbico (ug/m3)
     */
    public static final int TYPE_PM10 = 0x10002; // 65538
    public static final String STRING_TYPE_PM10 = "com.airstation.sensor.pm10";

    /**
     * @brief Sensor de Monóxido de Carbono (CO).
     * Unidade: Partes por milhão (ppm)
     */
    public static final int TYPE_CO = 0x10003; // 65539
    public static final String STRING_TYPE_CO = "com.airstation.sensor.co";

    /**
     * @brief Sensor de Gás Inflamável (LPG/Smoke).
     * Unidade: Partes por milhão (ppm)
     */
    public static final int TYPE_LPG = 0x10004; // 65540
    public static final String STRING_TYPE_LPG = "com.airstation.sensor.lpg";

    /**
     * @brief Fonte de Dados da Estação.
     * 0 = USB (Serial), 1 = Wi-Fi (Socket)
     */
    public static final int TYPE_AIR_QUALITY_SOURCE = 0x10005; // 65541
    public static final String STRING_TYPE_AIR_QUALITY_SOURCE = "com.airstation.sensor.air_quality_source";
```



