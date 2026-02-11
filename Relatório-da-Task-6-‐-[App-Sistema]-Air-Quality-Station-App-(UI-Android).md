# Desenvolvimento do Air Quality Station App

Este documento descreve **todas as etapas de desenvolvimento do App** organizados dentro de **cinco Sprint** focando em garantir a correta interação com HAL para obtenção do dados. Essa estruturação de planejamento e desenvolvimento foi aplicado para garantir a correta implementação do App possibilitando entregas funcionais e parciais em cada etapa. Além disso, essa metodologia permite a depuração por meio de validação de sanidade e identificações de erros em cada Sprint. Isso possibilita a aplicação de correções durante o processo de desenvolvimento em cada fase processo (ou seja, testes parciais).

***

##  📅 Planejamento de Sprints (Roadmap)

### Sprint 1: Infraestrutura e Integração com HAL

**Objetivo**: Configurar o projeto, Injeção de Dependência (Hilt) e ler os dados brutos da HAL no Logcat.
- [X] Configurar `build.gradle` (Compose, Hilt, Coroutines).
- [X] Criar estrutura de pacotes (data, domain, ui, di).
- [X] Implementar `SensorConstants` (Mapear IDs 65537, etc.).
- [X] Criar `SystemSensorDataSource` (Ouve o SensorManager).
- [X] **Entregável**: App abre e mostra no Logcat: "Leitura recebida: PM2.5 = 22.0".

### Sprint 2: Domínio e UI de Monitoramento (Dashboard)

**Objetivo**: Transformar dados brutos em objetos úteis e exibir na tela.
- [X] Criar Modelos de Domínio (`AirQualityReading`, Enum `QualityStatus`).
- [X] Criar SensorMapper (Converte `SensorEvent` &#10142; `AirQualityReading`).
- [X] Implementar `DashboardViewModel` com `StateFlow`.
- [X] Criar UI em Compose: Cards de Sensores (PM2.5, Temperatura, etc.).
- [X] **Entregável**: Tela com valores atualizando em tempo real e cores mudando conforme o status.

### Sprint 3: Persistência de Dados (Histórico)

**Objetivo**: Salvar leituras para gerar gráficos.
- [X] Configurar Room Database (`AppDatabase`, `ReadingDao`, `ReadingEntity`).
- [X] Criar SaveReadingUseCase (Salvar a cada X segundos).
- [X] Criar Tela de Histórico com biblioteca de gráficos (Vico ou MPAndroidChart).
- [X] `Entregável`: Gráfico de linha mostrando a evolução do ar nos últimos 10 minutos.

### Sprint 4: Background Service e Notificações

**Objetivo**: Monitorar qualidade do ar mesmo com app fechado.
- [X] Implementar `MonitoringService` (Foreground Service).
- [X] Criar Lógica de Alerta (`CheckThresholdUseCase`).
- [X] Configurar `NotificationManager` para alertas críticos.
- [X] **Entregável**: Notificação "Qualidade do Ar Crítica!" aparece na barra de status.

### Sprint 5: Integração AOSP (System App)

**Objetivo**: Integrar na build do LineageOS.
- [X] Criar arquivo `Android.bp`.
- [X] Ajustar `AndroidManifest.xml` (permissões privileged).
- [X] Compilar junto com a ROM (`m AirQualityStation`).
- [X] **Entregável**: App instalado como sistema, sem opção de desinstalar.

## Sprint 1: Infraestrutura e Integração com HAL

**Status**: ✅ Concluído <br>
**Data**: 10/02/2026 <br>
**Foco**: Arquitetura Clean, Configuração de Injeção de Dependência (Hilt) e Leitura de Sensores Customizados.

***

### 1. Visão Geral

O objetivo desta sprint foi estabelecer a fundação arquitetural do aplicativo **AirQualityStation**, seguindo os princípios de **Clean Architecture** e **MVVM**. A meta funcional principal foi **conectar o aplicativo à camada de abstração de hardware (HAL) customizada**, lendo sensores padrão (Temperatura, Umidade) e sensores proprietários (PM2.5, PM10, CO, LPG) definidos na Task 5.

**Entregáveis**
- Estrutura de pastas escalável (Data, Domain, UI, DI).
- Configuração do Dagger Hilt para Injeção de Dependência.
- Implementação da camada de dados (`DataSource`) capaz de escutar IDs de sensores customizados (ex: 65537).
- Conversão de dados brutos (`SensorEvent`) para modelos de domínio (`AirQualityReading`).
- Validação do fluxo de dados via Logcat.

### 2. Arquitetura do Sistema

O projeto segue a arquitetura em camadas unidirecional.

<img height="512" alt="image" src="https://github.com/user-attachments/assets/055fe149-4109-471f-8bba-6530c1dfa75c" />

### 3. Detalhamento da Implementação
#### 3.1. Estrutura de Pacotes

A organização física dos arquivos reflete a separação lógica:
```plaintext
com.airstation.app
├── AirstationApp.kt           # Entry point do Hilt
├── data                       # Implementações concretas
│   ├── mapper                 # Conversores de dados
│   ├── repository             # Implementação da lógica de repositório
│   └── source                 # Acesso direto à API do Android/Hardware
├── di                         # Módulos de Injeção de Dependência
├── domain                     # Regras de negócio puras (Kotlin puro)
│   ├── model                  # Data classes (POJOs)
│   └── repository             # Interfaces (Contratos)
└── ui                         # Interface com o usuário (Compose/ViewModels)
    └── dashboard
```

#### 3.2. Componentes Desenvolvidos

**A. Camada de Dados (`data`)**

Responsável por saber **COMO** buscar os dados (neste caso, via `SensorManager`).
- `source/SensorConfig.kt`: Arquivo estático que mapeia os IDs numéricos definidos na HAL (C++) para constantes no Kotlin.
  - Ex.: `TYPE_PM25 = 65537`
- **source/SystemSensorDataSource.kt**:
  - Usa a API nativa `SensorManager`.
  - Registra um `SensorEventListener` para os IDs listados no `SensorConfig`.
  - Emite dados via `Flow<SensorEvent>` (Coroutines).
  - Gerencia o ciclo de vida (registra ao iniciar, desregistra ao fechar).
- mapper/SensorMapper.kt:
  - Transforma o **objeto de baixo nível do framework Android** (`SensorEvent`) em um **objeto de domínio** (`AirQualityReading`) estruturado para uso interno.
  - Resolve unidades de medida (ex: converte tipo 13 para "°C").
- `repository/AirQualityRepositoryImpl.kt`:
  - Orquestra a chamada ao DataSource e aplica o Mapper.

**B. Camada de Domínio (`domain`)**

Responsável por definir **O QUE** são os dados, independente de ser Android ou iOS.
 - `model/AirQualityReading.kt`: Uma `data class` simples.
```kt
data class AirQualityReading(
    val type: SensorType,
    val value: Float,
    val unit: String,
    val timestamp: Long = System.currentTimeMillis()
)
```
 - `repository/AirQualityRepository.kt`: Interface que define o contrato. O resto do app só conhece essa interface, nunca a implementação.

**C. Injeção de Dependência (`di`)**
 - `SensorModule.kt`: Define para o Hilt as regras de provisão e escopo das dependências `SensorManager` e `AirQualityRepository`, garantindo sua correta instanciação como singleton quando aplicável.

**D. Apresentação (`ui`)**
 - `DashboardViewModel.kt`:
   - Injeta o `AirQualityRepository`.
   - Coleta o fluxo de dados (`collect`).
   - **Nesta Sprint**: Apenas loga os dados recebidos para validação técnica.
     - Exibi os dados recebidos da HAL no logcat:
```text
AirStation Sprint 1
Sensores Ativos.
Verifique o Logcat (AirStationApp)
```

     - E uma tela (Activity) com a mensagem:

```bash
cb-dev@alien-cb:~$ adb logcat -s "AirStationApp" "AirStationHAL"
--------- beginning of main
02-10 22:12:57.406  8120  8120 I AirStationApp: Activity onCreate: Iniciando UI...
02-10 22:12:57.456  8120  8120 E AirStationHAL: >>> INICIANDO A BUSCA POR SENSORES <<<
02-10 22:12:57.457  8120  8120 I AirStationHAL: ✔ Sensor conectado: Sensor de Particulas PM2.5 (ID: 65537)
02-10 22:12:57.458  8120  8120 I AirStationHAL: ✔ Sensor conectado: Sensor de Particulas PM10 (ID: 65538)
02-10 22:12:57.459  8120  8120 I AirStationHAL: ✔ Sensor conectado: Sensor de Monoxido de Carbono (CO) (ID: 65539)
02-10 22:12:57.460  8120  8120 I AirStationHAL: ✔ Sensor conectado: Sensor de Gas Inflamavel (LPG) (ID: 65540)
02-10 22:12:57.461  8120  8120 I AirStationHAL: ✔ Sensor conectado: Termometro Ambiente (DHT) (ID: 13)
02-10 22:12:57.461  8120  8120 I AirStationHAL: ✔ Sensor conectado: Umidade Relativa (DHT) (ID: 12)
02-10 22:12:57.462  8120  8120 I AirStationApp: ViewModel HashCode: 183501770
02-10 22:12:59.294  8120  8120 D AirStationApp: Fluxo Completo: PM25 = 18.0 µg/m³
02-10 22:12:59.296  8120  8120 D AirStationApp: Fluxo Completo: PM10 = 27.1 µg/m³
02-10 22:12:59.297  8120  8120 D AirStationApp: Fluxo Completo: CO = 1.67 ppm
02-10 22:12:59.299  8120  8120 D AirStationApp: Fluxo Completo: LPG = 213.0 ppm
02-10 22:12:59.301  8120  8120 D AirStationApp: Fluxo Completo: TEMPERATURE = 23.2 °C
02-10 22:12:59.303  8120  8120 D AirStationApp: Fluxo Completo: HUMIDITY = 50.9 %
02-10 22:13:00.294  8120  8120 D AirStationApp: Fluxo Completo: PM25 = 14.2 µg/m³
02-10 22:13:00.295  8120  8120 D AirStationApp: Fluxo Completo: PM10 = 21.2 µg/m³
02-10 22:13:00.297  8120  8120 D AirStationApp: Fluxo Completo: CO = 0.94 ppm
02-10 22:13:00.298  8120  8120 D AirStationApp: Fluxo Completo: LPG = 201.0 ppm
02-10 22:13:00.300  8120  8120 D AirStationApp: Fluxo Completo: TEMPERATURE = 24.7 °C
02-10 22:13:00.301  8120  8120 D AirStationApp: Fluxo Completo: HUMIDITY = 49.8 %
02-10 22:13:01.300  8120  8120 D AirStationApp: Fluxo Completo: PM25 = 11.1 µg/m³
02-10 22:13:01.301  8120  8120 D AirStationApp: Fluxo Completo: PM10 = 16.6 µg/m³
02-10 22:13:01.302  8120  8120 D AirStationApp: Fluxo Completo: LPG = 189.0 ppm
02-10 22:13:01.303  8120  8120 D AirStationApp: Fluxo Completo: TEMPERATURE = 23.2 °C
02-10 22:13:01.304  8120  8120 D AirStationApp: Fluxo Completo: HUMIDITY = 51.0 %
02-10 22:13:02.303  8120  8120 D AirStationApp: Fluxo Completo: PM25 = 9.9 µg/m³
02-10 22:13:02.304  8120  8120 D AirStationApp: Fluxo Completo: PM10 = 14.8 µg/m³
02-10 22:13:02.306  8120  8120 D AirStationApp: Fluxo Completo: CO = 0.57 ppm
02-10 22:13:02.308  8120  8120 D AirStationApp: Fluxo Completo: LPG = 177.0 ppm
02-10 22:13:02.310  8120  8120 D AirStationApp: Fluxo Completo: TEMPERATURE = 25.2 °C
02-10 22:13:02.311  8120  8120 D AirStationApp: Fluxo Completo: HUMIDITY = 50.4 %
02-10 22:13:03.308  8120  8120 D AirStationApp: Fluxo Completo: PM25 = 11.4 µg/m³
02-10 22:13:03.309  8120  8120 D AirStationApp: Fluxo Completo: PM10 = 17.1 µg/m³
02-10 22:13:03.310  8120  8120 D AirStationApp: Fluxo Completo: LPG = 167.0 ppm
02-10 22:13:03.311  8120  8120 D AirStationApp: Fluxo Completo: TEMPERATURE = 25.4 °C
02-10 22:13:03.312  8120  8120 D AirStationApp: Fluxo Completo: HUMIDITY = 50.4 %
02-10 22:13:04.313  8120  8120 D AirStationApp: Fluxo Completo: PM25 = 14.9 µg/m³
02-10 22:13:04.314  8120  8120 D AirStationApp: Fluxo Completo: PM10 = 22.4 µg/m³
02-10 22:13:04.315  8120  8120 D AirStationApp: Fluxo Completo: CO = 1.0 ppm
02-10 22:13:04.316  8120  8120 D AirStationApp: Fluxo Completo: LPG = 158.0 ppm
02-10 22:13:04.320  8120  8120 D AirStationApp: Fluxo Completo: TEMPERATURE = 24.2 °C
02-10 22:13:04.320  8120  8120 D AirStationApp: Fluxo Completo: HUMIDITY = 51.5 %

```

