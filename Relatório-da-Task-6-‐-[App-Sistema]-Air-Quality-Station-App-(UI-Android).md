# Desenvolvimento do Air Quality Station App

Este documento descreve **todas as etapas de desenvolvimento do App** organizados dentro de **cinco Sprint** focando em garantir a correta interação com HAL para obtenção do dados. Essa estruturação de planejamento e desenvolvimento foi aplicado para garantir a correta implementação do App possibilitando entregas funcionais e parciais em cada etapa. Além disso, essa metodologia permite a depuração por meio de validação de sanidade e identificações de erros em cada Sprint. Isso possibilita a aplicação de correções durante o processo de desenvolvimento em cada fase processo (ou seja, testes parciais).

***

##  📅 Planejamento de Sprints (Roadmap)

### Sprint 1: Infraestrutura e "Hello Sensor"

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

