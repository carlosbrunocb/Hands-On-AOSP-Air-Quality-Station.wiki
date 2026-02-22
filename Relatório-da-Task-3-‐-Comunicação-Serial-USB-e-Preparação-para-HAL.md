# [Task 3] Comunicação Serial USB e Preparação da HAL

**Status:** ✅ Concluído <br>
**Data:** 28/01/2026 <br>
**Contexto:** Implementação da camada física e de protocolo para a estação de monitoramento de qualidade do ar baseada em AOSP/LineageOS.

## 1. Objetivo

Estabelecer um **canal de comunicação bidirecional, estável e determinístico** entre o hardware de sensores (neste estágio, **simulado por um ESP32**) e o sistema operacional **Android (AOSP/LineageOS)** por meio de uma interface **USB-Serial (`/dev/ttyUSB0`)**. 

O objetivo principal foi **validar a camada física, permissões e o protocolo de comunicação em JSON**, garantindo que a solução esteja pronta para a futura implementação da **HAL (Hardware Abstraction Layer)** sem necessidade de alterações adicionais no kernel ou nas políticas de segurança.

### 1.1. Objetivo Específico
- Habilitar Drivers no Kernel (Kernel Config) para garantir que, quando o ESP32 estiver conectado, o Kernel reconheça o hardware e crie automaticamente o arquivo de dispositivo (ex: `/dev/ttyUSB0` ou `/dev/ttyACM0`).
- Configurar as permissões de acesso ao sistema a interface de comunicação serial (**ueventd**).
- Definir as políticas SELinux Associadas para autorizar o acesso da HAL à porta serial.

## 2. Firmware – Simulador de Hardware

Como os sensores físicos (**SDS011, MQ-2, MQ-7**) ainda serão integrados em etapas posteriores, foi desenvolvido um **Simulador de Sensores no ESP32**.

Esse firmware é responsável por:

* Gerar dados realistas utilizando funções senoidais e ruído aleatório
* Responder a comandos ASCII recebidos via Serial USB
* Encapsular todas as respostas em mensagens **JSON bem formadas**

### 2.1 Dependências

* **ArduinoJson v7.4.2**
  Utilizada com gerenciamento automático de memória, evitando fragmentação e simplificando o parsing no lado Android.

### 2.2 Código Fonte (ESP32)

O firmware implementa:

* Leitura serial **não-bloqueante**
* Controle de estado do stream
* Intervalo configurável de envio
* Simulação individual ou agregada dos sensores

```cpp
#include <Arduino.h>
#include <ArduinoJson.h>

// ==========================================
// VARIAVEIS DE ESTADO E SIMULAÇÃO
// ==========================================
String inputBuffer = "";
bool streamActive = false;
unsigned long lastStreamTime = 0;
unsigned long streamInterval = 1000; // Padrão 1s

// Variáveis de Calibração Simuladas
float calib_sds = 1.0;
float calib_mq2 = 9.8;
float calib_mq7 = 15.2;
float calib_temp = -1.0;
float calib_hum = 2.0;

void setup() {
  Serial.begin(115200);
  inputBuffer.reserve(200);
  randomSeed(analogRead(0));
}

void loop() {
  // 1. Leitura Não-Bloqueante
  while (Serial.available()) {
    char c = (char)Serial.read();
    if (c == '\n') {
      inputBuffer.trim();
      processCommand(inputBuffer);
      inputBuffer = "";
    } else {
      inputBuffer += c;
    }
  }

  // 2. Stream de Dados
  if (streamActive) {
    if (millis() - lastStreamTime >= streamInterval) {
      lastStreamTime = millis();
      sendSensorData("ALL");
    }
  }
}

// Lógica de Processamento de Comandos
void processCommand(String cmd) {
  cmd.toUpperCase(); 

  if (cmd == "GET DATA" || cmd == "GET DATA ALL") sendSensorData("ALL");
  else if (cmd == "GET DATA SDS011") sendSensorData("SDS011");
  else if (cmd == "GET DATA MQ2") sendSensorData("MQ2");
  else if (cmd == "GET DATA MQ7") sendSensorData("MQ7");
  else if (cmd == "START STREAM") {
    streamActive = true;
    sendAck("start_stream", "active");
  }
  else if (cmd == "STOP STREAM") {
    streamActive = false;
    sendAck("stop_stream", "idle");
  }
  else if (cmd.startsWith("SET INTERVAL ")) {
    int newVal = cmd.substring(13).toInt();
    if (newVal > 50) {
      streamInterval = newVal;
      sendAckValue("set_interval", newVal);
    }
  }
  else if (cmd == "GET STATUS") sendStatus();
  else if (cmd == "GET METADATA") sendMetadata();
}

// Funções Auxiliares (Simulação e JSON)
float simulateValue(float base, float variance, float speed) {
  return base + (sin(millis() / speed) * variance) + ((random(-10, 10) / 10.0));
}

void sendSensorData(String target) {
  JsonDocument doc;
  doc["type"] = "data";
  doc["ts"] = millis();
  doc["src"] = "serial";
  
  if (target != "ALL") {
    target.toLowerCase();
    doc["sensor"] = target;
  }

  JsonObject payload = doc["payload"].to<JsonObject>();
  
  // Geração de valores
  float temp = simulateValue(26.0, 2.0, 5000.0); 
  float pm25 = simulateValue(30.0, 20.0, 3000.0);
  
  if (target == "ALL" || target == "sds011") {
    payload["pm25"] = round(pm25 * 10) / 10.0;
    payload["pm10"] = round((pm25 * 1.5) * 10) / 10.0; 
  }
  if (target == "ALL" || target == "mq2") {
    payload["lpg_ppm"] = (int)simulateValue(200, 50, 4000);
    payload["smoke_ppm"] = (int)simulateValue(120, 30, 4000);
    if (target == "mq2") payload["raw_val"] = random(1400, 1500);
  }
  if (target == "ALL" || target == "mq7") {
    payload["co_ppm"] = round(simulateValue(0.5, 0.4, 10000) * 100) / 100.0;
  }
  if (target == "ALL" || target == "dht") {
    payload["temp_c"] = round(temp * 10) / 10.0;
    payload["humid_p"] = round(simulateValue(60.0, 10.0, 8000.0) * 10) / 10.0;
  }

  serializeJson(doc, Serial);
  Serial.println();
}

void sendAck(String cmd, String status) {
  JsonDocument doc;
  doc["type"] = "ack"; doc["cmd"] = cmd; doc["status"] = status;
  serializeJson(doc, Serial); Serial.println();
}

void sendAckValue(String cmd, int val) {
  JsonDocument doc;
  doc["type"] = "ack"; doc["cmd"] = cmd; doc["new_val"] = val; doc["status"] = "saved";
  serializeJson(doc, Serial); Serial.println();
}

void sendStatus() {
  JsonDocument doc;
  doc["type"] = "status"; doc["uptime_sec"] = millis() / 1000;
  doc["wifi_status"] = "disconnected";
  JsonObject sensors = doc["sensors"].to<JsonObject>();
  sensors["sds011"] = "ok"; sensors["mq2"] = "ok"; sensors["mq7"] = "ok"; sensors["dht11"] = "ok";
  serializeJson(doc, Serial); Serial.println();
}

void sendMetadata() {
  JsonDocument doc; doc["type"] = "metadata";
  JsonArray sensors = doc["sensors"].to<JsonArray>();
  // (Metadados omitidos para brevidade, ver código completo)
  serializeJson(doc, Serial); Serial.println();
}
```

## 3. Protocolo de Comunicação Definido

O protocolo validado é **orientado a texto (ASCII)** para comandos e **JSON** para respostas, com todas as mensagens terminadas por **`\n` (newline)**.

### 3.1 Comandos Implementados

| Comando             | Descrição                          | Resposta Esperada                                          |
| ------------------- | ---------------------------------- | ---------------------------------------------------------- |
| `GET STATUS`        | Verifica saúde do sistema          | `{ "type": "status", "uptime_sec": ... }`                  |
| `GET DATA`          | Leitura única de todos os sensores | `{ "type": "data", "payload": { ... } }`                   |
| `START STREAM`      | Inicia envio contínuo              | `{ "type": "ack", "status": "active" }` + JSONs periódicos |
| `STOP STREAM`       | Encerra envio contínuo             | `{ "type": "ack", "status": "idle" }`                      |
| `SET INTERVAL [ms]` | Ajusta frequência do stream        | `{ "type": "ack", "new_val": 200, "status": "saved" }`     |

Este modelo foi definido visando **simplicidade de parsing**, previsibilidade e compatibilidade direta com bibliotecas C++ na HAL.

## 4. Testes e Validação no Android (AOSP)

Os testes foram executados diretamente no **shell do Android via ADB**, simulando fielmente o comportamento esperado da HAL Serial.

### 4.1 Configuração do Ambiente

* **Interface:** `/dev/ttyUSB0`
* **Baudrate:** `115200`
* **Modo:** Raw (sem echo)

**Abra o primeiro terminal, configure a conexão com adb e execute:**

```bash
adb root
adb shell
stty -F /dev/ttyUSB0 115200 raw -echo
cat /dev/ttyUSB0
```

```bash
user-dev@user:~$ adb root
user-dev@user:~$ adb shell
nio:/ # stty -F /dev/ttyUSB0 115200 raw -echo
nio:/ # cat /dev/ttyUSB0
```

## 5. Teste de Estresse e Resultados

Foi realizado um **teste de estresse com intervalo de 200 ms (5 Hz)** para avaliar:

* Latência
* Integridade do buffer
* Estabilidade do driver serial
* Confiabilidade do parsing JSON

### 5.1 Envio de Comandos

**Abra um segundo terminal e execute:**

```bash
user-dev@user:~$ adb root
user-dev@user:~$ adb shell
nio:/ # echo "SET INTERVAL 200" > /dev/ttyUSB0
nio:/ # echo "START STREAM" > /dev/ttyUSB0
```

### 5.2 Recebimento de Dados

```json
{"type":"ack","cmd":"set_interval","new_val":200,"status":"saved"}
{"type":"ack","cmd":"start_stream","status":"active"}
{"type":"data","ts":490544,"src":"serial","payload":{"pm25":32.9,"pm10":49.4,"lpg_ppm":193,"smoke_ppm":116,"co_ppm":0.23,"temp_c":24.3,"humid_p":50.7}}
{"type":"data","ts":490744,"src":"serial","payload":{"pm25":33.9,"pm10":50.9,"lpg_ppm":191,"smoke_ppm":114,"co_ppm":-0.27,"temp_c":25.4,"humid_p":49.1}}
...
{"type":"ack","cmd":"stop_stream","status":"idle"}
```

Durante todo o teste não foram observadas **perdas de pacotes**, **corrupção de mensagens** ou bloqueios por permissões.

---

## 6. Conclusões da Task

* **Estabilidade:** O Android manteve leitura contínua do fluxo de dados mesmo em alta frequência (200 ms), sem falhas.
* **Driver:** O kernel identificou e manteve estável o dispositivo Serial USB.
* **Permissões:** O acesso ao nó `/dev/ttyUSB0` ocorreu sem conflitos.
* **SELinux:** As políticas aplicadas não bloquearam a comunicação.
* **Parsing:** O formato JSON está pronto para uso direto em bibliotecas C++ padrão (ex.: `jsoncpp`) na HAL.

---

## 7. Estado Final

Com a conclusão desta task, a **integração de baixo nível está finalizada**.

O sistema encontra-se tecnicamente preparado para a **implementação da HAL Serial definitiva** e posterior integração com o **Framework Android**, sem necessidade de ajustes adicionais na camada de kernel, vendor ou políticas de segurança.
