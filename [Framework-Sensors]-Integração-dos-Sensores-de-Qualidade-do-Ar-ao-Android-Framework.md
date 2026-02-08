# Integração dos Sensores da HAL ao Android Framework

Esta página documenta as atividades realizadas na Task 5 do projeto, focada na integração profunda (Deep Integration) entre a camada de abstração de hardware (HAL) e o Framework Android (Java). O objetivo foi tornar os sensores customizados (PM2.5, CO, LPG, etc.) visíveis para qualquer aplicativo Android através da API padrão SensorManager.

## 1. Contexto e Arquitetura

Para que aplicativos Android possam acessar os dados do ESP32, é necessário definir "contratos" (IDs e Tipos) no núcleo do sistema operacional.
- **Camada Física**: ESP32 enviando JSON via USB/Serial.
- **HAL (C++)**: sensors.airquality.so lê a serial e converte para eventos do Android.
- **Framework (Java)**: Sensor.java define as constantes públicas para que Apps saibam quais sensores buscar.

<img height="900" alt="image" src="https://github.com/user-attachments/assets/e8679acb-2d35-43db-a914-f60ea1c99519" />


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

## 3. Mapeamento na HAL (C++)

Na camada da HAL, mantivemos a estrutura existente para os sensores de partículas e gases, mas realizamos uma atualização incremental para suportar a identificação da fonte de dados (USB vs Wi-Fi).

**Alteração no Header:** Foi definido um novo Handle estático para o sensor de fonte.

**Arquivo:** `AirQualitySensor.h`
```C++
// Handles existentes mantidos
static const int32_t HANDLE_PM25  = 5001;
// ...
static const int32_t HANDLE_SRC   = 5099; ///< Novo Handle para Serial/Wifi
```

**Alteração na Implementação:** No arquivo C++, adicionamos o `case` para o novo tipo de sensor `SENSOR_SOURCE`, garantindo que o `typeAsString` coincida exatamente com a string definida no Sensor.java.

**Arquivo:** `AirQualitySensor.cpp`
```C++
    switch (mType) {
        // ... Cases existentes (PM2.5, PM10, etc) permanecem inalterados ...

        case SENSOR_SOURCE:
            mInfo.name = "Air Quality Data Source";
            mInfo.type = (SensorType)65541; // TYPE_AIR_QUALITY_SOURCE
            mInfo.typeAsString = "com.airstation.sensor.air_quality_source"; // String Crítica
            mInfo.maxRange = 1.0f;
            mInfo.resolution = 1.0f;
            mInfo.power = 0.1f;
            mInfo.minDelay = 1000000; // 1Hz
            break;
    }
```

## 4. Desafio de Compilação: API Lint e Android 14

Ao tentar atualizar a API com o comando ****``m update-api``****, o sistema de build do Android 14 (LineageOS 21) ****bloqueia a compilação com o seguinte erro****:
```bash
frameworks/base/core/java/android/hardware/Sensor.java:877: error: New API must be flagged with @FlaggedApi: 
field android.hardware.Sensor.STRING_TYPE_AIR_QUALITY_SOURCE [UnflaggedApi]
...
************************************************************
Your API changes are triggering API Lint warnings or errors.
************************************************************
Your API changes are triggering API Lint warnings or errors.
To make these errors go away, fix the code according to the
error and/or warning messages above.
...
exit status 255
```

### Causa

O Android 14 introduziu a política **"Trunk Stable"**, exigindo que todas as novas APIs públicas sejam protegidas por _Feature Flags_ (`aconfig`). Como adicionamos constantes públicas diretamente no `Sensor.java` sem criar uma flag de infraestrutura, o linter (Metalava) barrou a alteração.

### Solução Adotada: Atualização da Baseline

Foi decidido não implementar a infraestrutura complexa de flags do Google, pois trata-se de um projeto acadêmico/protótipo. Dessa forma, adotamos a solução sugerida pelo próprio erro: adicionar as novas APIs à lista`Sensor.java``Sensor.java` de "exceções permitidas" (baseline).

Por que?
- **Código Limpo**: Mantém o `Sensor.java` limpo, sem precisar adicionar anotações `@SuppressLint("UnflaggedApi")` em cada linha.
- **Manutenibilidade**: Evita conflitos de merge futuros no arquivo principal do framework.
- **Agilidade**: Permite avançar o desenvolvimento sem configurar arquivos `.aconfig` e namespaces de build.

**Comando de Correção**:
```bash
cp "out/soong/.intermediates/frameworks/base/api/api-stubs-docs-non-updatable/android_common/.../api_lint_baseline.txt" "frameworks/base/core/api/lint-baseline.txt"
```
Após a aplicação dessa configuração, a atualização da API poderá ser executada de forma bem sucedida:
```bash
m update-api
m framework
```

E finalmente pode-se realizar a **compilação da HAL** para aplicar as alterações de adição do "sensor de origem":
```bash
m sensors.airquality libjsoncpp android.hardware.sensors@2.0-service.multihal
```
### Deploy (implantação do framework e hal)
```bash
adb root
adb remount
```

**A. O Framework (Java)**
```bash
adb push out/target/product/nio/system/framework/framework.jar /system/framework/
```

**B. As Bibliotecas (C++ HAL e JSON)**
```bash
adb push out/target/product/nio/vendor/bin/hw/android.hardware.sensors@2.0-service.multihal /vendor/bin/hw/
adb push out/target/product/nio/vendor/lib64/hw/sensors.airquality.so /vendor/lib64/hw/
adb push out/target/product/nio/vendor/lib64/libjsoncpp.so /vendor/lib64/
```

C. Reiniciar o LineageSO para aplicar as mudanças
```
adb reboot
```

## 5. Validação e Testes de Sanidade

Para validar a integração sem depender de um App Java inicialmente, foi desenvolvido um teste nativo em C++ (full_sanity_test.cpp). Este binário roda como um executável de sistema e interage diretamente com o SensorManager nativo.

**Comando de Teste:**
```bash
adb shell /data/local/tmp/airquality_full_test
```

**Resultado Obtido (Log Real)**: Confirmação que o Framework reconheceu os IDs customizados e a HAL entregou os dados corretamente.
```bash
=== AirStation: Teste Completo de Sensores (Nativo) ===
Varrendo 59 sensores do sistema...
 -> Encontrado: Sensor de Particulas PM2.5 (Type: 65537)
 -> Encontrado: Sensor de Particulas PM10 (Type: 65538)
 -> Encontrado: Sensor de Monoxido de Carbono (CO) (Type: 65539)
 -> Encontrado: Sensor de Gas Inflamavel (LPG) (Type: 65540)
 -> Encontrado: Termometro Ambiente (DHT) (Type: 13)
 -> Encontrado: Umidade Relativa (DHT) (Type: 12)
 -> Encontrado: Air Quality Data Source (Type: 65541)

Ativando 7 sensores...

Aguardando dados... (Pressione Ctrl+C para sair)
--------------------------------------------------
[PM 2.5] Valor:  41.90 ug/m3
[PM 10 ] Valor:  62.80 ug/m3
[LPG   ] Valor: 247.00 ppm
[TEMP  ] Valor:  27.40 C
[UMID  ] Valor:  67.40 %
[FONTE ] Fonte de Dados: USB (Serial)
[CO    ] Valor:   0.50 ppm
```





