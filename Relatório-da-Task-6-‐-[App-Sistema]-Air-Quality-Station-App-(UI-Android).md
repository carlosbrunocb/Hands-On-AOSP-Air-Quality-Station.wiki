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

### Sprint 2: Interface de Usuário e Visualização de Dados (Dashboard)

**Objetivo**: Transformar dados brutos em objetos úteis e exibir na tela.
- [X] Criar Modelos de Domínio (`AirQualityReading`, Enum `QualityStatus`).
- [X] Criar SensorMapper (Converte `SensorEvent` &#10142; `AirQualityReading`).
- [X] Implementar `DashboardViewModel` com `StateFlow`.
- [X] Criar UI em Compose: Cards de Sensores (PM2.5, Temperatura, etc.).
- [X] **Entregável**: Tela com valores atualizando em tempo real e cores mudando conforme o status.

### Sprint 3: Persistência de Dados e Histórico Visual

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

### Sub-Sprint 4.1: Sistema Gráfico e Visualização Avançada

**Objetivo**: Enriquecer a interface visual com análise comparativa de dados em tempo real e gráficos detalhados legíveis.
- [X] Implementar fluxo combinado no `DashboardViewModel` para ler múltiplos sensores simultaneamente.
- [X] Criar card de "Tendência Geral" na `DashboardScreen` com gráfico multi-linha e legenda de cores.
- [X] Mapear dados para `FloatEntry` para garantir compatibilidade com a biblioteca Vico Compose.
- [X] Configurar formatação de Tempo (Eixo X) e Valores Numéricos (Eixo Y) na `HistoryScreen`.
- [X] **Entregável**: Gráfico multi-linha (PM2.5, Temp, Umidade) na tela inicial e gráficos individuais com eixos de tempo/valores visíveis e precisos.


### Sprint 5: Alertas Críticos de Sobrevivência e Exportação de Dados

**Objetivo**: Implementar um alarme vital para detecção de Monóxido de Carbono (CO), aprimorar a precisão dos alertas de partículas (PM2.5) e adicionar a funcionalidade de exportação de histórico para o usuário.
- [X] **Alarme Letal de CO:** Criar um canal de notificação de altíssima prioridade com um alerta sonoro contínuo de 20 segundos (ou até o usuário cancelar), focando na prevenção de asfixia silenciosa.
- [X] **Filtro Anti-Falso Positivo (PM2.5):** Atualizar o AirQualityWorker para consultar as últimas N leituras do banco de dados e calcular uma média antes de disparar o alerta, evitando notificações por picos isolados.
- [X] **Exportação de Dados:** Adicionar um botão na tela de Configurações para gerar um arquivo CSV (compatível com Excel) contendo as leituras dos últimos 30 minutos.
- [X] **Lógica de Arquivos e Feedback:** Garantir que o arquivo exportado tenha data e hora no nome (ex: `AirQuality_20260212_2030.csv`) e exibir um Pop-up (Dialog/Toast) informando se não houver dados disponíveis para exportação.
- [X] **Entregável:** App emitindo som de sirene para CO alto, alertas de PM2.5 mais inteligentes e botão funcional gerando planilhas de histórico na pasta de downloads do celular.

***

## Sprint 1: Infraestrutura e Integração com HAL

**Status**: ✅ Concluído <br>
**Data**: 10/02/2026 <br>
**Foco**: Arquitetura Clean, Configuração de Injeção de Dependência (Hilt) e Leitura de Sensores Customizados.

***

### 1. Visão Geral

O objetivo desta sprint foi estabelecer a fundação arquitetural do aplicativo **AirQualityStation**, seguindo os princípios de **Clean Architecture** e **MVVM**. A meta funcional principal foi **conectar o aplicativo à camada de abstração de hardware (HAL) customizada**, lendo sensores padrão (Temperatura, Umidade) e sensores proprietários (PM2.5, PM10, CO, LPG) definidos na Task 5.

**Entregáveis**
- [x] Estrutura de pastas escalável (Data, Domain, UI, DI).
- [x] Configuração do Dagger Hilt para Injeção de Dependência.
- [x] Implementação da camada de dados (`DataSource`) capaz de escutar IDs de sensores customizados (ex: 65537).
- [x] Conversão de dados brutos (`SensorEvent`) para modelos de domínio (`AirQualityReading`).
- [x] Validação do fluxo de dados via Logcat.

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
     - Exibi os dados recebidos da HAL no logcat e uma tela (Activity) com a mensagem:

**TELA**
```text
 |-----------------------------------------|
 |  AirStation Sprint 1                    |
 |  Sensores Ativos.                       |
 |  Verifique o Logcat (AirStationApp)     |
 |                                         |
 |                                         |
 |                                         |
 |                                         |
 |                                         |
 |-----------------------------------------|
```
<br>

**TERMINAL LINUX (Logcat)**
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
...
...
```
<br>

**ANDROID STUDIO (Logcat Terminal)**

<img width="1024" alt="Captura de tela de 2026-02-10 23-53-28" src="https://github.com/user-attachments/assets/ad76228b-e602-4c2a-a0ea-97ef7d490fc4" />

### 4. Fluxo de Dados (Sequence Diagram)

O diagrama abaixo ilustra o caminho de um dado desde o evento físico até o Logcat.

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/e6dcf22e-f58b-4ab0-9d62-2db6b17b2f3a" />

### 5. Configuração de Ambiente (Build)

Para suportar as tecnologias modernas utilizadas, o arquivo `build.gradle.kts (Module: App)` foi configurado com:
 - **Compile SDK**: 35 (Android 15) - Necessário para compatibilidade com AndroidX Core 1.15.0.
 - **Java Version**: 17.
 - **Kotlin**: 2.0.21.
 - **Build Features**: Compose ativado.

### 6. Roteiro de Teste e Validação

Em decorrência da limitação de **porta USB única** no dispositivo alvo (Moto G100), onde a porta é usada para comunicação serial com o **ESP32**, o procedimento de teste utiliza **ADB Wireless**.

#### Pré-requisitos

1. Moto G100 e PC na mesma rede Wi-Fi.
2. ESP32 com firmware simulador carregado.

#### Passo a Passo

1. **Habilitar TCP/IP:**
   - Conecte o Moto G100 ao PC via cabo USB.
   - Execute: adb tcpip 5555.
   - Desconecte o cabo USB.

2. **Configurar Hardware:**
   - Conecte o ESP32 à porta USB-C do Moto G100 (via OTG).
   - Verifique se o ESP32 ligou.

3. **Conexão de Debug:**
   - No PC, execute: `adb connect <IP_DO_CELULAR>:5555`.
   - Verifique a conexão: `adb devices`.

4. **Execução:**
   - No Android Studio, selecione o dispositivo Wi-Fi e clique em Run.
   - Abra a aba **Logcat**.
   - Filtre pela tag: `AirStationApp`.

#### Resultado Esperado
O Logcat deve exibir entradas contínuas indicando a recepção, mapeamento e entrega dos dados:
```bash
I/AirStationHAL: ✔ Sensor conectado: Air Quality PM2.5 Sensor (ID: 65537)
I/AirStationHAL: ✔ Sensor conectado: Temperature (ID: 13)
...
D/AirStationApp: Fluxo Completo: PM25 = 41.9 µg/m³
D/AirStationApp: Fluxo Completo: TEMPERATURE = 27.4 °C
D/AirStationApp: Fluxo Completo: CO = 0.5 ppm
```

### 7. Conclusão

A Sprint 1 validou com sucesso a pilha completa de comunicação, desde o hardware externo até a camada de aplicação Android, passando pela HAL customizada. A arquitetura está pronta para receber a implementação da UI (Jetpack Compose) e Banco de Dados (Room) nas próximas sprints.

***

## 📘 Sprint 2: Interface de Usuário e Visualização de Dados (Dashboard)

**Status**: ✅ Concluído <br>
**Data**: 11/02/2026 <br>
**Foco**: UI com Jetpack Compose, Gerenciamento de Estado (MVVM), Lógica de Cores e UX.

***

### 1. Visão Geral

O objetivo desta sprint foi transformar o fluxo de dados brutos (implementado na Sprint 1) em uma interface gráfica (GUI) intuitiva e reativa. O foco foi a experiência do usuário (UX), permitindo a leitura instantânea da qualidade do ar através de feedback visual semântico (cores de alerta).

**Entregáveis:**
- [x] Implementação da camada de UI com **Jetpack Compose**.
- [x] Criação de lógica de estado (`State Management`) com `StateFlow`.
- [x] Desenvolvimento da lógica de classificação de risco (Bom, Moderado, Crítico).
- [x] Criação de componentes visuais reutilizáveis (`SensorCard`).

### 2. Arquitetura da Solução (MVVM + Clean Arch)

A aplicação mantém o padrão **Clean + MVVM** (Model-View-ViewModel), estendendo a camada de apresentação (`ui`) para suportar o ciclo de vida do Android e renderização declarativa.. Nesta sprint, o foco foi conectar a ViewModel à View de forma reativa.

<img width="1256" alt="image" src="https://github.com/user-attachments/assets/728fbef5-c72c-48f4-a0ca-0aa34729bf36" />

1. **Hardware/HAL:** A origem dos dados. Envia eventos brutos do sistema (`SensorEvent`) provenientes do driver físico para a camada de dados.
2. **Repository:** Atua como mediador. Recebe os eventos do sistema e converte-os num fluxo reativo e estruturado (`Flow`) de objetos de domínio.
3. **DashboardViewModel:** A lógica da apresentação. Consome o fluxo do repositório e executa a Lógica de UI (subgrafo), calculando a cor e o status de risco (Bom/Crítico) para cada leitura.
4. **UI State:** O resultado do processamento. É um mapa imutável exposto via `StateFlow` que armazena o último estado válido (Valor + Status) de todos os sensores.
5. **DashboardScreen (UI):** A camada de visualização. Observa as alterações no StateFlow e renderiza os componentes gráficos (`SensorCard`) para o Utilizador Final.

###  3. Detalhamento dos Componentes Implementados

Abaixo, a descrição da responsabilidade de cada arquivo criado ou modificado nesta etapa (Sprint).

#### 3.1. Camada de Domínio (`domain/model`)

**`SensorStatus.kt`**

Arquivo responsável pela **Regra de Negócio** da classificação da qualidade do ar. Ele não depende de frameworks Android, apenas lógica pura.
 - **Enum** `QualityLevel`: Define os estados possíveis: `GOOD` (Verde), `MODERATE` (Amarelo), `CRITICAL` (Vermelho).
 - **Object** `AirQualityStandard`: Contém a função `getStatus(type, value)` que compara o valor lido com as tabelas de referência (OMS/EPA) para determinar o nível de perigo.

#### 3.2. Camada de Interface (`ui`)

**`components/SensorCard.kt`**

Componente visual (Widget) reutilizável.
 - **Função**: Renderizar um cartão individual para um sensor.
 - **Interação**: Recebe um AirQualityReading, calcula a cor de fundo dinamicamente e exibe o ícone, nome, valor e unidade.
 - **Design**: Utiliza `Material3` com cantos arredondados e opacidade dinâmica para indicar o status.

**`dashboard/DashboardViewModel.kt`**

A lógica de negócio da tela.
 - **Responsabilidade**: Assinar o fluxo de dados do Repositório (Sprint 1) e converter para um estado que a UI consiga ler (StateFlow).
 - **Estrutura de Dados**: Mantém um `Map<SensorType, AirQualityReading>`. Isso garante que, ao receber um novo valor de PM2.5, o valor antigo seja substituído, mas os valores de CO e Temperatura sejam preservados na tela.

**`dashboard/DashboardScreen.kt`**

A tela principal do aplicativo.
 - **Responsabilidade**: Organizar o layout.
 - **Funcionamento**: Observa o `viewModel.uiState`. Usa uma `LazyColumn` (lista de rolagem eficiente) para empilhar os SensorCards. Define a ordem de prioridade de exibição dos sensores.

#### 4. Lógica de Classificação (Thresholds)

A tabela abaixo documenta os limiares configurados no `SensorStatus.kt` para determinar a cor dos cards (feedback visual), baseados em aproximações de normas ambientais (EPA/WHO).

Sensor    | Unidade | 🟢 Bom (Good) | 🟡 Moderado (Moderate) | 🔴 Crítico (Critical)
--------- | ------- | ------------- | ---------------------- | --
PM 2.5    | µg/m³   | 0 - 25        | 25.1 - 50              | > 50
PM 10     | µg/m³   | 0 - 50        | 50.1 - 100             | > 100
CO        | ppm     | 0 - 9         | 9.1 - 35               | > 35
LPG       | ppm     | 0 - 500       | 501 - 1000             | > 1000
Temp/Umid | -       | Sempre Verde  | -                      | -

#### 5. Hierarquia de Classes e Arquivos
```plaintext
com.airstation.app
├── domain
│   └── model
│       └── SensorStatus.kt       (NOVO: Lógica de Cores/Risco)
└── ui
    ├── MainActivity.kt           (MODIFICADO: Inicia DashboardScreen)
    ├── components
    │   └── SensorCard.kt         (NOVO: UI do Card Individual)
    └── dashboard
        ├── DashboardScreen.kt    (NOVO: Tela Principal / Lista)
        └── DashboardViewModel.kt (MODIFICADO: Gerencia o StateFlow)
```

#### 6. Resultados da Entrega

Ao final desta sprint, o sistema entrega:
1. **Dashboard em Tempo Real**: Uma lista de cards que se atualiza automaticamente sem necessidade de "**_pull-to-refresh_**".
2. **Feedback Visual Imediato**: O usuário identifica perigo (cor vermelha) instantaneamente.
3. **Persistência de Estado em Memória**: Se o sensor de temperatura envia dados a cada 1s e o de CO a cada 10s, a tela mantém o último valor de CO visível enquanto atualiza a temperatura.

#### 7. Roteiro de Testes (QA)

Para validar a entrega, foi executado o seguinte roteiro:

**Teste A: Renderização Inicial**
1. Inicie o aplicativo.
2. **Resultado Esperado**: A tela deve carregar com o título "**_Air Quality Station_**" e exibir cards vazios ou aguardando dados (dependendo da velocidade da HAL).

**Teste B: Atualização de Dados**
1. Gere estímulos nos sensores (ex: soprar no sensor de umidade/temperatura ou aproximar álcool/gás do sensor de LPG).
2. **Resultado Esperado**: Os números na tela devem mudar em tempo real.

**Teste C: Validação de Cores (Thresholds)**<br>
Este teste pode exigir simulação via HAL se o ambiente estiver limpo.
1. **Cenário**: O valor de PM2.5 sobe para 60 µg/m³.
2. **Resultado**: O card de PM2.5 deve mudar o fundo e a badge para **Vermelho (Critical)**.
3. **Cenário**: O valor cai para 10 µg/m³.
4. **Resultado**: O card volta para **Verde (Bom)**.

#### 7. Conclusão da Sprint

A Sprint 2 entregou com sucesso a camada de apresentação. O sistema agora é capaz de ler dados do hardware customizado e apresentá-los de forma amigável ao usuário final, cumprindo o requisito funcional de "**Monitoramento Visual em Tempo Real**".

***

## 📘 Sprint 3: Persistência de Dados e Histórico Visual

**Status**: ✅ Concluído <br>
**Data**: 12/02/2026 <br>
**Foco**: Persistência Local (Room), Gráficos (Vico) e UI Profissional.

***

### 1. Visão Geral

Nesta etapa, o foco do desenvolvimento migrou de apenas "**ler dados em tempo real**" para "**armazenar e analisar dados**". Implementamos um banco de dados **local SQLite (via Room)** para salvar leituras periodicamente e **criamos uma tela de histórico** capaz de renderizar gráficos de linha para análise de tendências (PM2.5, Temperatura, etc.). Além disso, a **interface do usuário (UI) recebeu uma reformulação completa baseada em blocos e navegação por abas**.

### 2. Arquitetura e Hierarquia de Arquivos

Abaixo, a lista dos principais arquivos criados ou modificados nesta sprint, organizados por camada da **_Clean Architecture_**.

<img height="400" alt="image" src="https://github.com/user-attachments/assets/2f3c0bc0-a430-4e92-a444-37a0a61a5fc3" />


**📂 Estrutura de Diretórios Modificada**
```plaintext
app/src/main/java/com/airstation/app/
├── data/
│   ├── local/
│   │   ├── AppDatabase.kt       (🆕 Configuração do Banco de Dados)
│   │   ├── ReadingDao.kt        (🆕 Interface de acesso aos dados - CRUD)
│   │   └── entity/
│   │       └── AirReadingEntity.kt (🆕 Tabela 'readings')
│   ├── repository/
│   │   └── AirQualityRepositoryImpl.kt (🔄 Atualizado: Salvar e Ler Histórico)
├── domain/
│   ├── model/
│   │   └── AirQualityReading.kt
│   ├── repository/
│   │   └── AirQualityRepository.kt (🔄 Novas assinaturas: saveReading, getHistory)
│   └── usecase/
│       └── SaveReadingUseCase.kt (🆕 Lógica de Throttling - salvar a cada 5s)
├── di/
│   └── AppModule.kt (🔄 Injeção do Room Database e DAO)
└── ui/
    ├── MainActivity.kt (🔄 Adição de Bottom Navigation Bar)
    ├── dashboard/
    │   ├── DashboardScreen.kt (🔄 Layout em Cards/Blocos)
    │   └── DashboardViewModel.kt (🔄 Gestão de Estado Híbrido: Realtime + Histórico)
    ├── history/
    │   └── HistoryScreen.kt (🆕 Tela com Gráfico Vico)
    └── sensors/
        └── SensorsScreen.kt (🆕 Lista detalhada de sensores)
```

### 3. Detalhamento Técnico

#### 3.1. Persistência de Dados (Room Database)

Para garantir que os dados não sejam perdidos ao fechar o app, utilizamos a biblioteca Room.
- **Entidade (`AirReadingEntity`):** Representa a tabela `readings`. Armazena o tipo do sensor (`Enum`), o valor (`Float`) e o timestamp (`Long`).
- **DAO (`ReadingDao`):** Contém as queries SQL abstraídas.
  - `insertReading()`: Inserção assíncrona.
  - `getReadingsBySensor()`: Retorna um `Flow<List>` filtrado por tipo e janela de tempo (ex: últimos 10 min).

#### 3.2. Regra de Negócio (Use Case)

Para evitar "inundar" o banco de dados com leituras a cada milissegundo (já que o sensor é rápido), foi criado o `SaveReadingUseCase`.
 - **Responsabilidade**: Atua como um filtro (Throttle).
 - **Lógica**: Só permite salvar uma leitura do mesmo sensor se passarem **5 segundos** desde a última gravação.

#### 3.3. Visualização Gráfica (Vico)

Utilizamos a biblioteca **Vico** para plotar os gráficos.
 - **O gráfico é reativo**: Assim que uma nova leitura entra no banco, o `Flow` do Room notifica a UI, e o gráfico se atualiza automaticamente.
 - **Tratamento de erro**: Se houver menos de 2 pontos de dados, exibimos um estado de "**Coletando dados...**" para evitar crashes visuais.

#### 4. Diagramas de Implementação

**🔄 Fluxo de Dados: Leitura e Salvamento**

Como o dado sai do sensor e chega ao banco de dados.<br>
<img height="512" alt="image" src="https://github.com/user-attachments/assets/bf3399f6-a907-481c-9f3e-efa57bc5bf35" />

**📊 Fluxo de Dados: Exibição do Histórico**

Como o gráfico obtém os dados de forma reativa. <br>
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c9d698f4-0c7a-48b9-9d4b-587aea7decb2" />

### 5. Entregas da Sprint (_Definition of Done_)

O que foi efetivamente entregue e está funcional nesta versão:
1. **Navegação Principal:**
   - Barra inferior com 3 abas: **_Dashboard_**, **_Sensores_**, **_Histórico_**.
2. **Dashboard Moderno:**
   - Cards coloridos indicando status (Amarelo/Moderado, Verde/Bom).
   - Exibição consolidada de Ambiente e Ar.
3. **Persistência:**
   - O App mantém os dados salvos mesmo após ser fechado e reaberto.
   - Banco de dados local (**`air_station_db`**) configurado.
4. **Gráficos:**
   - Gráfico de linha funcional na aba Histórico.
   - Filtro por tipo de sensor (PM2.5, Temperatura, CO, etc.).
   - Eixo X (Tempo) e Eixo Y (Valor) dinâmicos.

### 6. Roteiro de Testes (QA)

Para validar a entrega, execute os passos abaixo no emulador ou dispositivo físico.

**✅ Teste 1: Coleta e Visualização em Tempo Real**
1. Abra o App na aba **Dashboard**.
2. Verifique se os números de PM2.5 e Temperatura estão mudando.
3. **Resultado Esperado:** Os valores devem atualizar instantaneamente conforme o sensor emite dados.

**✅ Teste 2: Persistência (Regra dos 5s)**
1. Mantenha o app aberto por **20 segundos**.
2. Vá para a aba **Histórico**.
3. **Resultado Esperado:** O gráfico deve mostrar aproximadamente 4 a 5 pontos (20s / 5s = 4 leituras). Se houvesse 1 ponto por milissegundo, o gráfico estaria ilegível.

**✅ Teste 3: Troca de Contexto de Gráfico**
1. Na aba **Histórico**, o padrão é PM2.5.
2. Clique na aba superior "Temperatura".
3. **Resultado Esperado:** O gráfico deve limpar e redesenhar a linha correspondente à temperatura (geralmente mais estável/reta).

**✅ Teste 4: Persistência Pós-Reboot**
1. Feche o App completamente (mate o processo).
2. Abra o App novamente.
3. Vá direto para **Histórico**.
4. **Resultado Esperado:** Os dados coletados na sessão anterior devem aparecer no gráfico imediatamente (recuperados do banco SQLite).

### 7. Dependências Adicionadas (Build.gradle)
```ks
// Room (Banco de Dados)
implementation("androidx.room:room-runtime:2.6.1")
implementation("androidx.room:room-ktx:2.6.1")
ksp("androidx.room:room-compiler:2.6.1")

// Vico (Gráficos)
implementation("com.patrykandpatrick.vico:compose:1.13.0")
implementation("com.patrykandpatrick.vico:compose-m3:1.13.0")
implementation("com.patrykandpatrick.vico:core:1.13.0")

// Ícones Estendidos
implementation("androidx.compose.material:material-icons-extended:1.6.0")
```

### 8. Conclusão

A **Sprint 3** representou a transformação do aplicativo de um simples "leitor de sensores em tempo real" para uma verdadeira **Estação de Monitoramento**.

Com a implementação da persistência local (**Room**) e da visualização histórica (**Vico**), o sistema agora oferece valor a longo prazo para o usuário, permitindo a análise de tendências de qualidade do ar e variações de temperatura. 

A arquitetura **MVVM + Clean Architecture** provou-se robusta: a introdução do banco de dados e dos casos de uso de salvamento (`SaveReadingUseCase`) não impactou a lógica da UI, mantendo o código desacoplado e testável.

**O que foi alcançando:**
- **✅ Robustez:** O App não perde dados se for fechado ou reiniciado.
- **✅ Performance:** O uso de **_Throttling_** (gravação a cada 5s) impede o travamento do banco de dados e superaquecimento do dispositivo.
- **✅ UX Profissional:** A nova interface com Dashboard em blocos e gráficos interativos eleva o nível de usabilidade do produto.

***

## 📘 Sprint 4: Monitoramento em Segundo Plano e Sistema de Alertas

**Status**: ✅ Concluído <br>
**Data**: 12/02/2026 <br>
**Foco**: Background Tasks (`WorkManager`), Notificações Críticas (`Heads-up`) e UX de Segurança.

***

### 1. Visão Geral

O objetivo desta sprint foi transformar o AirQualityStation de uma ferramenta passiva (que requer abertura manual) em um sistema de segurança ativo. Implementamos um mecanismo de monitoramento contínuo que opera independentemente da interface do usuário (UI), garantindo que níveis perigosos de poluição (PM2.5) sejam notificados imediatamente, mesmo com o dispositivo bloqueado.

### 2. Arquitetura da Solução

A solução baseia-se na integração de três componentes principais da arquitetura Android moderna:
1. **WorkManager**: Para agendamento robusto e eficiente de tarefas periódicas.
2. **NotificationManager**: Para comunicação prioritária com o usuário.
3. **Repository Pattern**: Reutilização da lógica de acesso a dados existente (Clean Architecture).

**Diagrama de Fluxo de Dados**

O fluxo de execução segue a seguinte lógica:
1. O Sistema Operacional acorda o App (via WorkManager).
2. O Worker consulta as preferências do usuário (se notificações estão ativas).
3. O Worker coleta dados do sensor via `Repository`.
4. Se `Valor > Limite`, o `NotificationHelper` dispara o alerta visual/sonoro.

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/a8cb99d1-4e90-40ef-b7dd-df1633dd1f8c" />

### 3. Hierarquia de Arquivos e Modificações

Abaixo, a estrutura de arquivos impactada nesta sprint, detalhando o que foi novo e o que foi alterado.
```plaintext
app/src/main/java/com/airstation/app/
├── service/
│   ├── NotificationHelper.kt  (✨ Novo)
│   └── AirStationHAL.kt       (📚 Leitura)
├── worker/
│   └── AirQualityWorker.kt    (✨ Novo)
├── ui/
│   └── MainActivity.kt        (✏️ Modificado)
└── AirQualityApplication.kt   (✏️ Modificado - Hilt Config)
```

### 4. Detalhamento Técnico dos Componentes

#### A. `AirQualityWorker.kt` (O Agendador)**
**Responsabilidade**: Executar lógica de negócios em segundo plano de forma periódica, respeitando as restrições de bateria do Android (Doze Mode).

**Funcionamento:**
- **Injeção de Dependência**: Utiliza `@HiltWorker` para injetar o `AirQualityRepository` e `UserPreferencesRepository`.
- **Lógica de Decisão:**
  1. Verifica `preferencesRepository.notificationsEnabled`. Se `false`, encerra.
  2. Executa leitura do sensor com `withTimeoutOrNull(5000)` para evitar travamentos (Wakelocks infinitos).
  3. Compara o valor lido com `preferencesRepository.pm25Threshold`.

- Resultado: Retorna Result.success() se completou ou Result.retry() se houve falha de sensor.

#### B. NotificationHelper.kt (O Comunicador)

**Responsabilidade**: Gerenciar canais de notificação e exibir alertas visuais/sonoros.

**Funcionamento:**
 - **Canais (Channels)**: Cria o canal `air_quality_alert_channel_high` com `IMPORTANCE_HIGH`. Isso é crucial para que a notificação apareça como "Heads-up" (pop-up sobre a tela).
 - **Compatibilidade**: Implementa verificações de versão do Android (SDK O+ para canais, SDK Tiramisu+ para permissões).
 - **Configuração de Alerta**: Define vibração, som de alarme e ícone de prioridade máxima.

#### C. `MainActivity.kt` (O Gatilho)

**Responsabilidade**: Iniciar o agendamento do Worker quando o app é aberto pela primeira vez.

**Implementações:**
 - Adicionado método `setupPeriodicWork()`.
 - Configura o `PeriodicWorkRequest` para rodar a cada 15 minutos (tempo mínimo permitido pelo Android).
 - Utiliza `ExistingPeriodicWorkPolicy.KEEP` para evitar duplicar tarefas se o usuário abrir o app várias vezes.

### 5. Entregas da Sprint

Artefato                    | Descrição                                               | Resultado Esperado
--------------------------- | ------------------------------------------------------- | ---------------------------------------------
Worker de Monitoramento     | Classe Kotlin (CoroutineWorker) que roda em background. | O app deve logar "👷 Worker Iniciado" no Logcat mesmo fechado.
Sistema de Notificações     | Helper class para disparar alertas.                     | O celular deve vibrar e mostrar pop-up vermelho em caso de perigo.
Integração com Preferências | Conexão do Worker com o DataStore.                      | O usuário pode ligar/desligar o monitoramento via Configurações.
Permissões Android 13       | Lógica de POST_NOTIFICATIONS.                           | O app não deve crashar em Android 13+ se a permissão for negada.

### 6. Roteiro de Testes (QA)

Para validar a implementação, utilizamos testes manuais forçados via ADB, já que esperar o intervalo de 15 minutos do WorkManager é inviável para desenvolvimento.

**Cenário 1: Disparo de Notificação (Simulação de Perigo)**

**Pré-condição**: App instalado, limite de alerta definido baixo (ex: 10.0), sensor simulando valor alto (ex: 35.0).
1. Abra o terminal/Logcat no Android Studio.
2. Feche o aplicativo no emulador/celular.
3. Execute o comando ADB para forçar o Worker:
```bash
adb shell cmd jobscheduler run -f com.airstation.app [JOB_ID]
```    
> **Nota:** O JOB_ID pode ser encontrado nos logs ou listando os jobs.
> - **comando:** `adb shell dumpsys jobscheduler | grep -i "com.airstation.app"`
>   - Procure por: **`JOB #u0a193/48: 7cde8fe com.airstation.app/androidx.work.impl.background.systemjob.SystemJobService`**

**Cenário 2: Respeito às Configurações**

**Pré-condição**: Vá em Configurações do App e desative "Habilitar Notificações".
1. Repita o comando ADB do Cenário 1.
2. **Resultado Esperado:**
 - Nenhuma notificação visual.
 - Logcat exibe: `🚫 Usuário desativou notificações. Parando.`

### 7. Conclusão

A Sprint 4 foi decisiva para a utilidade real do produto. O sistema deixou de ser apenas um visualizador de dados para se tornar um **dispositivo de segurança ativa**.

A complexidade principal envolveu a gestão de threads em segundo plano e a garantia de que o sistema operacional não matasse o processo durante a leitura dos sensores. Com o uso do **Jetpack WorkManager** e **Hilt**, garantimos uma solução estável, testável e eficiente energeticamente. O código está pronto para evoluir para sincronização em nuvem nas próximas etapas.

***

## 📊 Sub-Sprint 4.1: Sistema Gráfico e Visualização Avançada

Para entregar uma experiência analítica superior, foi integrado e customizado a biblioteca Vico Compose para desenhar gráficos complexos.

### 4.1. Dashboard: Gráfico Multi-linha (Visão Geral)

Foi criado um card de "Tendência Geral" na DashboardScreen.
- **Objetivo:** Mostrar a correlação entre PM2.5, Temperatura e Umidade no mesmo plano visual.
- **Implementação Técnica:** O `DashboardViewModel` utiliza o operador `combine` do Kotlin Flow para buscar o histórico de todos os sensores simultaneamente.
  - Os dados são mapeados de `AirQualityReading` para o formato estrito do Vico: `FloatEntry(x, y)`. Isso resolveu os problemas de Type Mismatch ao usar o `entryModelOf`.
  - **Acessibilidade Visual:** Foi definido uma paleta de cores estrita e uma legenda nativa (Vermelho para PM2.5, Laranja para Temperatura, Azul para Umidade).

### 4.2. Histórico: Eixos Formato e Legibilidade
A `HistoryScreen` foi aprimorada para deixar de ser apenas uma "linha flutuante" e se tornar um gráfico de análise técnica.
 - **Eixo X (Tempo):** Implementamos um `AxisValueFormatter` que calcula o timestamp retroativo com base no índice da amostra, exibindo a hora exata da leitura (`HH:mm:ss`) com rotação de 45 graus para evitar sobreposição de texto.

 - **Eixo Y (Valores):** Formatação ativada para exibir valores numéricos com uma casa decimal (`%.1f`), garantindo a compreensão imediata da escala da poluição.

---
## 📘 Sprint 5: Monitoramento em Background, Alertas Críticos e Exportação (CSV)

Status: ✅ Concluído <br>
Data: 20/02/2026 
Foco: WorkManager (Background), Notificações de Alta Prioridade, Jetpack DataStore e Geração de Relatórios.

---

### 1. Visão Geral

O objetivo desta sprint foi transformar o aplicativo de um simples monitor passivo em um **sistema ativo de segurança vital**. O foco foi garantir que o usuário seja alertado sobre níveis perigosos de poluição (PM2.5) e gases letais (CO) mesmo com o aplicativo fechado ou em segundo plano. Além disso, implementamos a persistência de configurações do usuário e a exportação de dados para auditoria.

Entregáveis:

- [x] Implementação de monitoramento em segundo plano com WorkManager.
- [x] Lógica Anti-Falso Positivo (Média móvel de 10 minutos para PM2.5).
- [x] Alarme Crítico de Sobrevivência (Sirene de 20s para Monóxido de Carbono).
- [x] Tela de Configurações com persistência via Jetpack DataStore.
- [x] Exportação do histórico de leituras para arquivo .CSV local.

### 2. Arquitetura e Hierarquia de Arquivos

Abaixo, a lista dos principais arquivos criados ou modificados nesta sprint, estendendo nossa _Clean Architecture_ para suportar serviços de background e armazenamento de preferências.

**📂 Estrutura de Diretórios Modificada**

```plaintext
app/src/main/java/com/airstation/app/
├── data/
│   └── repository/
│       └── UserPreferencesRepository.kt (🆕 DataStore para salvar limites e toggles)
├── service/
│   └── NotificationHelper.kt            (🆕 Gerenciador de Canais e Sirenes)
├── ui/
│   └── settings/
│       ├── SettingsScreen.kt            (🆕 UI com Sliders e Botão de Exportar)
│       └── SettingsViewModel.kt         (🆕 Lógica de preferências e geração do CSV)
└── worker/
    └── AirQualityWorker.kt              (🆕 Tarefa assíncrona que roda em background)
```

### 3. Detalhamento Técnico

#### 3.1. Monitoramento Contínuo (WorkManager)

Para não drenar a bateria do dispositivo, utilizamos o CoroutineWorker. Ele acorda o aplicativo periodicamente, realiza as verificações vitais usando os repositórios injetados (via Hilt) e volta a dormir.

#### 3.2. Lógica Anti-Falso Positivo (PM2.5)

Sensores de partículas podem sofrer picos instantâneos (ex: alguém espirrando desodorante perto do sensor). Para evitar notificações falsas, o Worker acessa o **Room Database** (Sprint 3) e calcula a **média matemática dos últimos 10 minutos**. A notificação só é disparada se a média ultrapassar o limite configurado.

#### 3.3. Alarme de Gás Letal (CO)

Diferente do PM2.5, o Monóxido de Carbono é fatal rapidamente. O Worker realiza uma leitura **imediata** e, se o valor for superior ao limite configurado, aciona o `NotificationHelper` que:

1. Emite uma notificação visual vermelha (Categoria Alarme).

2. Toca o `RingtoneManager.TYPE_ALARM` (fura bloqueios de silêncio padrão) por exatos 20 segundos.

#### 3.4. Exportação de Dados (Relatório CSV)

Os dados persistidos no Room agora podem ser extraídos para análise externa (Excel/Google Sheets). O arquivo é gerado na pasta pública Downloads do dispositivo Android.

**Padrão do Arquivo `.csv` Gerado:** <br>
O arquivo segue a nomenclatura `AirQuality_YYYYMMDD_HHmm.csv` (ex: `AirQuality_20260220_1530.csv`) com o seguinte formato de cabeçalho e dados:

```csv
Data/Hora,Sensor,Valor,Unidade
2026-02-20 15:30:01,PM25,36.5,µg/m³
2026-02-20 15:30:06,PM25,38.2,µg/m³
2026-02-20 15:30:11,CO,12.0,ppm
2026-02-20 15:30:16,PM25,40.1,µg/m³
```

### 4. Diagrama de Implementação (Notificação em Background)

Abaixo, o fluxo lógico do `AirQualityWorker` decidindo se deve ou não alertar o usuário.

<img height="1356" alt="image" src="https://github.com/user-attachments/assets/6fcbb51b-4802-4f11-a1ee-7e5d0fa9824e" />

### 5. Entregas da Sprint (Definition of Done)

O que foi efetivamente entregue e está funcional nesta versão:
1. **Preferências Salvas:** O usuário pode definir limites para PM2.5 e CO, e esses dados persistem usando `DataStore`.
2. **Alertas em Background:** O app vigia o ar mesmo fechado.
3. **Escalonamento de Severidade:**
   - **_Aviso_**: Notificação padrão de cabeçalho para Poluição alta.
   - **_Crítico_**: Sirene ininterrupta de 20s para gás letal.
4. **Exportação Funcional:** Botão na tela de configurações gera o `.csv` corretamente com feedback visual (Toast) em caso de sucesso ou erro.

### 6. Roteiro de Testes (QA)

Para validar a entrega, execute os passos abaixo no emulador ou dispositivo físico.

**✅ Teste 1: Alarme Letal de CO**

 1. Vá na tela de "Configurações".

 2. Reduza o Limite de Monóxido de Carbono (CO) para o mínimo (10 ppm).

 3. Saia do aplicativo e simule um pico de CO na HAL (Hardware Abstraction Layer).

 4. **Resultado Esperado:** O celular deve tocar a sirene de alarme por 20 segundos e mostrar uma notificação em vermelho.

**✅ Teste 2: Anti-Falso Positivo do PM2.5**

 1. Vá nas Configurações e coloque o limite do PM2.5 em 35 µg/m³.

 2. Gere um pico no sensor para 100 µg/m³ por apenas 2 segundos, voltando para 10 µg/m³ logo em seguida.

 3. Deixe o Worker rodar.

 4. **Resultado Esperado:** O aplicativo **NÃO** deve notificar o usuário, pois a média dos últimos 10 minutos continuará abaixo de 35 µg/m³.

**✅ Teste 3: Exportação de CSV**

 1. Deixe o aplicativo rodar e coletar dados por 1 minuto.

 2. Vá nas Configurações e clique em "Exportar Últimos 30 Minutos".

 3. Abra um gerenciador de arquivos no celular e vá até a pasta Downloads.

 4. **Resultado Esperado:** Um arquivo AirQuality_DATA.csv deve estar lá. Ao abrir, as colunas e os dados devem estar formatados com vírgula de forma legível.

### 7. Conclusão

A Sprint 5 eleva a maturidade do aplicativo, transformando-o em um produto de segurança confiável. A arquitetura implementada previne a fadiga de alertas (falsos positivos) enquanto garante que perigos imediatos nunca sejam ignorados. Com a funcionalidade de exportação, o app atende também a necessidades técnicas e de auditoria de hardware.

---

## 📡 Simulação de Sensores para Validação da Sprint 5 (Versão Final)

### 1. Objetivo da Simulação
<p>Para validar corretamente as funcionalidades críticas implementadas na <strong>Sprint 5</strong>, foi desenvolvido um <strong>sketch dedicado para ESP32</strong> que simula o comportamento real da HAL de sensores, sem necessidade de comandos externos ou reconfiguração dinâmica.</p><p>Esta simulação tem como finalidade:</p><ul><li><p>Validar o sistema de notificações críticas.</p></li><li><p>Testar a média móvel de 10 minutos do PM2.5.</p></li><li><p>Confirmar o disparo do alarme de CO.</p></li><li><p>Garantir o correto funcionamento da exportação CSV.</p></li><li><p>Simular cenários reais de poluição e contaminação.</p></li></ul><p>O firmware envia continuamente dados via porta serial no mesmo formato esperado pela HAL Android, permitindo testes end-to-end.</p>

### 2. Princípios de Projeto do Simulador
<p>O simulador foi projetado seguindo os seguintes critérios:</p><ul><li><p>❌ <strong>Nenhum comando adicional de controle</strong></p></li><li><p>❌ <strong>Nenhuma modificação na HAL Android</strong></p></li><li><p>✅ Execução totalmente autônoma</p></li><li><p>✅ Ciclos temporais previsíveis</p></li><li><p>✅ Compatível com WorkManager e Room</p></li></ul><p>O ESP32 inicia automaticamente a simulação ao ser ligado.</p>

<h3>3. Estrutura dos Ciclos de Teste</h3><p>O sketch implementa <strong>4 ciclos consecutivos de 10 minutos</strong>, totalizando 40 minutos de validação automática.</p><p>Cada ciclo simula um cenário específico:</p>

Ciclo | Duração | PM2.5 Médio | CO Médio | Resultado Esperado
-- | -- | -- | -- | --
1 | 10 min | < 10 µg/m³ | < 9 ppm | Nenhuma notificação
2 | 10 min | < 10 µg/m³ | > 10 ppm | Alerta de CO
3 | 10 min | > 10 µg/m³ | < 9 ppm | Alerta de PM2.5
4 | 10 min | > 10 µg/m³ | > 10 ppm | Ambos alertas

<p>Ao final do quarto ciclo, o sistema reinicia automaticamente o processo.</p>

<h3>4. Comportamento da Média Móvel do PM2.5</h3><p>O simulador foi calibrado para respeitar a lógica anti-falso positivo:</p><ul><li><p>Durante os ciclos 3 e 4, o PM2.5 permanece <strong>consistentemente acima de 10 µg/m³</strong>.</p></li><li><p>Isso garante que a média dos últimos 10 minutos ultrapasse o limite configurado.</p></li><li><p>Evita disparos baseados apenas em picos isolados.</p></li></ul><p>Essa abordagem valida diretamente a implementação do <code>AirQualityWorker</code>.</p>

<h3>5. Fluxo de Execução da Simulação</h3><pre><code class="language-text">[ESP32 Ligado]
      ↓
Inicialização Serial
      ↓
Ciclo 1 (Normal)
      ↓
Ciclo 2 (CO Alto)
      ↓
Ciclo 3 (PM2.5 Alto)
      ↓
Ciclo 4 (Crítico Total)
      ↓
Reinício Automático
</code></pre><p>Cada leitura é transmitida respeitando o intervalo configurado para o sensor real.</p>

<h3>6. Integração com o App Android</h3><p>O sketch é conectado ao Moto G100 via USB-OTG.</p><p>Fluxo de dados:</p><pre><code class="language-text">ESP32 → USB Serial → Kernel → HAL → SensorManager → App
</code></pre><p>Nenhuma adaptação especial é necessária no aplicativo.</p><p>O sistema interpreta os dados como se fossem provenientes do hardware real.</p>

<h3>7. Procedimento de Validação</h3><p>Para executar os testes da Sprint 5:</p><ol><li><p>Grave o sketch simulador no ESP32.</p></li><li><p>Conecte o ESP32 ao smartphone via OTG.</p></li><li><p>Inicie o aplicativo AirQualityStation.</p></li><li><p>Ative o monitoramento em segundo plano.</p></li><li><p>Acompanhe o Logcat e as notificações.</p></li></ol><p>Comando recomendado:</p><pre><code class="language-bash">adb logcat -s AirStationApp AirStationHAL AirQualityWorker
</code></pre>

<h3>8. Resultados Esperados</h3><p>Durante a simulação completa, devem ser observados:</p><ul><li><p>✅ Ciclo 1: Nenhuma notificação.</p></li><li><p>✅ Ciclo 2: Sirene de CO por 20s.</p></li><li><p>✅ Ciclo 3: Notificação de PM2.5.</p></li><li><p>✅ Ciclo 4: Sirene + Notificação simultânea.</p></li><li><p>✅ Arquivos CSV coerentes com os valores simulados.</p></li></ul>

<h3>9. Benefícios para a Sprint 5</h3><p>A utilização deste simulador permitiu:</p><ul><li><p>Testes reprodutíveis.</p></li><li><p>Validação contínua sem hardware real.</p></li><li><p>Depuração precisa do Worker.</p></li><li><p>Redução de falsos positivos.</p></li><li><p>Garantia de confiabilidade dos alertas.</p></li></ul><p>Este recurso foi fundamental para a validação da <strong>versão final do aplicativo</strong>.</p>

<h3>10. Conclusão</h3><p>O sketch simulador consolidou a Sprint 5 como uma etapa de maturidade técnica do projeto.</p><p>Ele garante que todo o pipeline — do sensor até a notificação crítica — funcione de forma integrada, previsível e segura.</p><p>Essa abordagem permite futuras regressões automatizadas e testes de campo com alto nível de confiabilidade.</p></body></html>