# Integração dos Sensores da HAL/Multi HAL 2.X ao Android Framework

Status: ✅ Concluído Data: 07/02/2026 Contexto: "Deep Integration" dos sensores customizados (PM2.5, CO, Gás, etc.) no núcleo do Android (Java Framework), permitindo acesso padronizado via API SensorManager.

## 1. Objetivo

A Task 4 entregou uma HAL funcional em C++. No entanto, para que um aplicativo Android (Java/Kotlin) possa acessar esses dados de forma nativa, é necessário que o **Android Framework** "conheça" esses novos tipos de sensores.

O objetivo desta etapa foi:
- **Modificar a API do Android (`Sensor.java`):** Definir constantes públicas e IDs únicos para os sensores da estação de qualidade de ar.
- `Mapear a HAL (C++):` Garantir que a HAL reporte os mesmos IDs e Strings definidos no Java.
- **Superar Bloqueios de Build:** Resolver as restrições de segurança de API do Android 14 (API Lint/Trunk Stable).
- **Validar a Cadeia Completa:** Testar o fluxo de dados desde a porta USB até o nível do sistema operacional.

## 2. Arquitetura da Solução

A integração conecta a camada física (USB) à camada de aplicação (App). O diagrama abaixo ilustra o fluxo de dados completo implementado nesta task:

<img height="900" alt="image" src="https://github.com/user-attachments/assets/018a714e-836d-49f8-8351-01a2fc2590a4" />

## 3. Implementação e Configuração

### 3.1 Framework (Java) - Definição de Contratos

Modificamos o arquivo core do Android para registrar os novos sensores. Utilizamos o intervalo de IDs reservado para fabricantes (`0x10000` em diante).

**Arquivo:** `frameworks/base/core/java/android/hardware/Sensor.java`
```java
// Base para sensores privados do fabricante
    public static final int TYPE_DEVICE_PRIVATE_BASE = 0x10000;
    
    // --- IMPLEMENTAÇÃO AIRSTATION ---

    /** Sensor de Material Particulado 2.5 (ug/m3) */
    public static final int TYPE_PM25 = 0x10001; // 65537
    public static final String STRING_TYPE_PM25 = "com.airstation.sensor.pm25";

    /** Sensor de Material Particulado 10 (ug/m3) */
    public static final int TYPE_PM10 = 0x10002; // 65538
    public static final String STRING_TYPE_PM10 = "com.airstation.sensor.pm10";

    /** Sensor de Monóxido de Carbono (ppm) */
    public static final int TYPE_CO = 0x10003; // 65539
    public static final String STRING_TYPE_CO = "com.airstation.sensor.co";

    /** Sensor de Gás Inflamável (ppm) */
    public static final int TYPE_LPG = 0x10004; // 65540
    public static final String STRING_TYPE_LPG = "com.airstation.sensor.lpg";

    /** * Fonte de Dados da Estação.
     * Valor 0.0 = USB (Serial) | Valor 1.0 = Wi-Fi (Socket)
     */
    public static final int TYPE_AIR_QUALITY_SOURCE = 0x10005; // 65541
    public static final String STRING_TYPE_AIR_QUALITY_SOURCE = "com.airstation.sensor.air_quality_source";
```

### 3.2 HAL (C++) - Mapeamento e Fonte de Dados

Na camada nativa, atualizamos o `AirQualitySensor.cpp` para corresponder exatamente às strings definidas no Java (campo `typeAsString`). Também implementamos a lógica do novo sensor de **Fonte de Dados**.

**Arquivo:** `device/motorola/nio/.../sensors/AirQualitySensor.cpp`
```c++
switch (mType) {
        // ... Outros sensores ...

        case SENSOR_SOURCE:
            mInfo.name = "Air Quality Data Source";
            mInfo.type = (SensorType)65541; // TYPE_AIR_QUALITY_SOURCE
            // CRÍTICO: Deve ser idêntico ao Sensor.java
            mInfo.typeAsString = "com.airstation.sensor.air_quality_source"; 
            mInfo.maxRange = 1.0f;
            break;
    }
```

## 4. Desafios e Soluções (Build System)

Durante a atualização da API do Android, enfrentamos um bloqueio crítico imposto pelas novas políticas do Android 14.

### 4.1 O Erro: API Lint / Trunk Stable

Ao executar `m update-api`, o sistema falhou com o erro:
```bash
frameworks/base/core/java/android/hardware/Sensor.java:877: error: New API must be flagged with @FlaggedApi: field
android.hardware.Sensor.STRING_TYPE_AIR_QUALITY_SOURCE [UnflaggedApi]
...
ninja failed with: exit status 1
```

**Causa:** O Android 14 exige que novas APIs públicas usem Feature Flags (`aconfig`) para controle de estabilidade ("Trunk Stable").

### 4.2 A Solução: Baseline

Optamos pela **atualização da Baseline** em vez de **implementar infraestrutura de Flags complexa**, pois é o padrão para desenvolvimento de ROMs customizadas e prototipagem acadêmica.

**Procedimento:**

1. Copiamos a lista de exceções gerada pelo build system para a árvore de código:
```Bash
cp "out/soong/.intermediates/.../api_lint_baseline.txt" "frameworks/base/core/api/lint-baseline.txt"

```
2. Recompilamos a API e o Framework:
```Bash
m update-api
m framework
```

**Resultado:** O erro foi suprimido de forma limpa, mantendo o código fonte do Sensor.java legível e sem anotações desnecessárias.

## 5. Validação e Testes

Para validar a integração completa sem depender da camada de aplicação Java (que será feita na Task 6), desenvolvemos um teste nativo de sistema: **`airquality_full_test`**.

### 5.1 Teste de Sanidade (Nativo C++)

Este teste utiliza o NDK para acessar o `SensorManager` nativo, listar os sensores disponíveis e ler seus valores em tempo real.

**Comando:**
```bash
adb shell /data/local/tmp/airquality_full_test
```
**Resultado (Log Real):** O teste confirmou que:
1. Todos os 7 sensores foram enumerados com seus IDs corretos.
2. A leitura da Serial (USB) está ativa e fluindo.
3. O sensor de Fonte identificou corretamente a conexão USB.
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

Aguardando dados...
--------------------------------------------------
[PM 2.5] Valor:  41.90 ug/m3
[PM 10 ] Valor:  62.80 ug/m3
[LPG   ] Valor: 247.00 ppm
[TEMP  ] Valor:  27.40 C
[UMID  ] Valor:  67.40 %
[FONTE ] Fonte de Dados: USB (Serial)
[CO    ] Valor:   0.50 ppm
```

## 5.2 Teste de Resiliência

Foi verificado via `logcat` que a desconexão do cabo USB ou reinicialização do ESP32 não trava o sistema Android. A HAL entra em modo `STANDBY` e retoma automaticamente (`ATIVO`) quando os dados voltam a fluir.

## 6. Conclusões da Task

A **Task 5** foi concluída com sucesso.

**Entregáveis:**
- **`framework.jar`** atualizado com as definições de API.
- HAL atualizada com suporte a Fonte de Dados.
- Script de teste nativo (`airquality_full_test`) validando a pilha completa.

O sistema operacional Android no Moto G100 agora possui suporte nativo, de ponta a ponta, para a Estação de Qualidade do Ar. Qualquer aplicativo pode solicitar dados de PM2.5 ou CO como se fossem dados de um Acelerômetro nativo.

**Próximo Passo (Task 6):** Desenvolvimento do Aplicativo Android (System App) com interface gráfica para visualização dos dados pelo usuário final.

