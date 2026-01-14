# **![Ícone do IoT](https://img.icons8.com/material/24/android-os--v1.png) [DevTitans] Equipe 01:  Hands-On Air Quality Station**
> [Introdução](#Introdução)
> [Firmware](#Firmware)
> [HAL](#HAL)
> [App](#App)

# Introdução
Repositório do projeto de desenvolvimento e implementação da estação de monitoramento da qualidade do ar integrado ao sistema Android (AOSP). 
O projeto abrange quatro etapas de desenvolvimento:
- `SENSORIAMENTO DO AR` Prototipação do hardware e implementação do Firmware.
  - Montagem do ESP32 com os sensores de partículas (SDS011); gás (MQ2); monóxido de carbono (MQ7); e, temperatura e umidade (DHT11).
  - Firmware de controle dos sensores e protocolo de comunicação serial (USB/Wi-Fi).
- `Kernel e HAL` Definir arquivos de configuração para suporte e carregamento de driver e permissões SE-Linux; e Implementação da HAL customizada (Multi-HAL) para injetar dados no Framework Android.
- `Integração do Framework` Configuração XML de sensores, Dynamic Sensors e SensorManager.
- `APP Nativo` Implementação de uma aplicação de usuário para o sistema Android customizado.
  - App para visualizar as leituras dos sensores e para emitir notificações caso a qualidade do ar esteja em níveis perigosos a saúde humana.

## Sobre o Projeto
### O QUE É?
Uma estação de monitoramento da qualidade do ar baseada em hardware ESP32, equipada com sensores de partículas (SDS011 - PM2.5/PM10), gases inflamáveis (MQ2), gás tóxico (MQ7, Monóxido de Carbono - CO), e, temperatura e umidade (DHT11). E, integrada como um recurso nativo do sistema Android (AOSP).

### POR QUE?
Para tornar dados ambientais acessíveis a qualquer aplicativo do sistema através da API padrão `SensorManager`. Isso habilita o desenvolvimento de apps de saúde, automação residencial e alertas nativos sem depender de SDKs proprietários ou apps externos.

### COMO FUNCIONA
- **Coleta**: ESP32 lê sensores continuamente.
- **Transporte**: Envio serial via USB (CDC/ACM) ou Wi-Fi.
- **Integração**: HAL customizada (Multi-HAL) injeta dados no Framework Android.
- **Uso**: App de Sistema exibe gráficos e dados sensoriados em tempo real.

# Firmware

# HAL

# APP