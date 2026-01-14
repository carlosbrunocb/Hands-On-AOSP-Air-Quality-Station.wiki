# **![Ícone do IoT](https://img.icons8.com/material/24/android-os--v1.png) [DevTitans] Equipe 01:  Hands-On Air Quality Station**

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

### Sobre
