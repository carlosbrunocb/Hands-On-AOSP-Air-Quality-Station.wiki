# AirQuality HAL – Investigação e Resolução de Problemas <br>(LineageOS 21 / Android 14) </br>

Este documento descreve os principais problemas encontrados durante o desenvolvimento e integração da SubHAL de sensores **AirQuality / AirStation (ESP32)** no LineageOS 21 (Android 14), bem como as investigações realizadas e as soluções aplicadas.
***

## 📌 Contexto do Projeto
- Projeto: AirQuality / AirStation
- Plataforma: LineageOS 21 (Android 14)
- Dispositivo: Motorola Nio
- Arquitetura: Sensors HAL 2.0 + MultiHAL
- Comunicação: USB Serial (ESP32)

Objetivo: Integrar sensores externos (ESP32) ao framework Android via SubHAL.

# 1️⃣ Problema: Erro de Dependência do JSON (Soong / Android.bp)

### ❗ Erro

Durante o build muitos erros de compilação foram ocasionado devido a erros de vinculação de bibliotecas e configurações que estavam erradas ou faltando no arquivo `Android.bp`. Um exemplo de erro é apresentado abaixo:
```bash
dependency "libjsoncpp_headers" missing variant
"sensors.airquality" depends on undefined module "libjsoncpp_static"
```

***

# 2️⃣ Problema: Include `V2_0/SubHal.h` Não Encontrado

###❗ Erro
```bash
'V2_0/SubHal.h' file not found
```
### 🔍 Investigação

Busca pelo header:
```
find hardware/interfaces -name "SubHal.h"
```

Resultado:
```
hardware/interfaces/sensors/common/default/2.X/multihal/include/V2_0/SubHal.h
```

### 📌 Conclusão

O header só é exposto via `header_lib` específico da Multihal.

### ✅ Solução

Adicionar:
```json
header_libs: [
    "android.hardware.sensors@2.X-multihal.header",
]
```

***


# 3️⃣ Problema: SubHAL Não Reconhecida (Versão Incorreta)

### ❗ Erro
```
SubHal version was not 2.0
```

### 🔍 Investigação

Busca pelo versionamento oficial:
```
cd hardware/interfaces/sensors/common/default/2.X/multihal
grep -R "SUB_HAL_2_0_VERSION" .
```

Resultado:
```
#define SUB_HAL_2_0_VERSION 0x02000000
```

Verificação no código:
```
grep -R "getSubHalVersion" device/motorola/nio/sensors
```

### 📌 Conclusão

O framework exige valor exato: **`0x02000000`**
Outras variações (ex: SUB_HAL_VERSION_2_0) não funcionam.

### ✅ Solução

Implementar no entry-point:
```cpp
*version = SUB_HAL_2_0_VERSION;
```

***

# 4️⃣ Problema: Dúvida sobre Suporte a HAL &gt; 2.0

### ❗ Hipótese

Suspeita de suporte a HAL 2.1 / 2.X.

### 🔍 Investigação

Verificação no device:
```
adb shell ls /vendor/etc/vintf/manifest
```

Busca por sensores: 
```
adb shell grep -R "sensors" /vendor/etc/vintf/manifest
```

Resultado:
```
android.hardware.sensors@2.0-multihal.xml
```

**Abaixo está descrito a investigação completa**

**Objetivo:** Verificar e confirmar se o AOSP do Lineage tem suporte para HAL superior 2.0. Para isso investigamos as configurações do sistema:
* Listar os scripts de inicialização (.rc) - serviços de sensores que serão inicializados com o dispositivo
```
user-dev@user:~/android/lineage$ adb shell ls /vendor/etc/init | grep sensor
android.hardware.sensors@2.0-service-multihal.rc
init.vendor.sensors.rc
vendor.qti.hardware.sensorscalibrate@1.0-service.rc
vendor.sensors.qti.rc
vendor.sensors.sscrpcd.rc
```
* Investigar a inicialização da HAL de sensores pelas busca da palavra **"sensors"** em uma lista de arquivos de configuração de inicialização (.rc)
```
user-dev@user:~/android/lineage$ adb shell grep sensors /vendor/etc/init/*.rc
/vendor/etc/init/android.hardware.sensors@2.0-service-multihal.rc:service vendor.sensors-hal-2-0-multihal /vendor/bin/hw/android.hardware.sensors@2.0-service.multihal
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors/sns.reg
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors/sensors_list.txt
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors/registry
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors/registry/registry
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors/registry/registry/sensors_registry
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors/sensors_settings
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors/registry/sns_reg_config
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors/registry/sns_reg_version
/vendor/etc/init/init.vendor.sensors.rc:    chown system system /mnt/vendor/persist/sensors/registry/config
/vendor/etc/init/init.vendor.sensors.rc:    chmod 0664 /mnt/vendor/persist/sensors/sensors_settings
/vendor/etc/init/init.vendor.sensors.rc:    #sensors log dir
/vendor/etc/init/init.vendor.sensors.rc:    mkdir /data/vendor/sensors 0777 system system
/vendor/etc/init/init.vendor.sensors.rc:    mkdir /data/vendor/sensors/scripts 0777 system system
/vendor/etc/init/vendor.qti.hardware.sensorscalibrate@1.0-service.rc:service sensorscal-hal-1-0  /vendor/bin/hw/vendor.qti.hardware.sensorscalibrate@1.0-service
/vendor/etc/init/vendor.sensors.qti.rc:service vendor.sensors.qti /vendor/bin/sensors.qti
/vendor/etc/init/vendor.sensors.qti.rc:service vendor-sensor-sh /vendor/bin/init.qcom.sensors.sh
/vendor/etc/init/vendor.sensors.sscrpcd.rc:service vendor.sensors /vendor/bin/sscrpcd sensorspd
```
* Listar todos os arquivos de manifesto VINTF
```
user-dev@user:~/android/lineage$ adb shell ls /vendor/etc/vintf/manifest
android.hardware.atrace@1.0-service.xml
android.hardware.boot@1.1.xml
android.hardware.cas@1.2-service.xml
android.hardware.drm-service.clearkey.xml
android.hardware.gnss@2.1-service-qti.xml
android.hardware.graphics.mapper-impl-qti-display.xml
android.hardware.health-service.qti.xml
android.hardware.lights.motokona.xml
android.hardware.neuralnetworks@1.3-service-qti.xml
android.hardware.power-service.lineage.xml
android.hardware.sensors@2.0-multihal.xml
android.hardware.thermal@2.0-service.qti.xml
android.hardware.usb@1.3-service-qti.xml
android.hardware.wifi-service.xml
android.hardware.wifi.hostapd.xml
android.hardware.wifi.supplicant.xml
bluetooth_audio.xml
c2_manifest_vendor.xml
manifest_android.hardware.drm@1.3-service.widevine.xml
memtrack_qti.xml
vendor.lineage.livedisplay@2.1-service.moto_kona.xml
vendor.lineage.touch@1.0-service.moto_kona.gesture.xml
vendor.qti.gnss@4.0-service.xml
vendor.qti.hardware.display.allocator-service.xml
vendor.qti.hardware.display.composer-service.xml
vendor.qti.hardware.vibrator.service.xml
```
* Buscar recursivamente dentro de todos os fragmentos de manifesto para encontrar qual arquivo XML está declarando o serviço de sensores e qual versão ele exige.
```
user-dev@user:~/android/lineage$ adb shell grep -R "sensors" /vendor/etc/vintf/manifest
/vendor/etc/vintf/manifest/android.hardware.sensors@2.0-multihal.xml:        hardware/interfaces/sensors/2.0/multihal/android.hardware.sensors@2.0-multihal.xml
/vendor/etc/vintf/manifest/android.hardware.sensors@2.0-multihal.xml:        <name>android.hardware.sensors</name>
```
* Localizar o executável (binário) que gerencia os sensores no seu Moto G100.
```
user-dev@user:~/android/lineage$ adb shell find /vendor/bin -name "*sensors*"
/vendor/bin/hw/android.hardware.sensors@2.0-service.multihal
/vendor/bin/hw/vendor.qti.hardware.sensorscalibrate@1.0-service
/vendor/bin/init.qcom.sensors.sh
/vendor/bin/sensors.qti
```

### 📌 Conclusão

LineageOS 21 no dispositivo suporta apenas: 
- Sensors HAL 2.0
- MultiHAL 2.0
Não há suporte ativo para 2.1+.

### ✅ Solução

Desenvolver a SubHAL estritamente compatível com 2.0.

***

# 5️⃣ Problema: SubHAL Não Carregava (Entry-Point)

### ❗ Erro
```
Failed to load subHal
```
ou
```
SubHal version was not 2.0
```

### 🔍 Investigação

Análise do carregamento:
```
adb logcat -s SensorsMultiHal
```
ou
```
adb logcat -v color -s AirQualitySubHal AirQualitySerial SensorsMultiHal
```

Busca no código fonte da Multihal:
```
grep -R "sensorsHalGet\|SubHalVersion" hardware/interfaces/sensors

```

Resultado:
```
./common/default/2.X/multihal/tests/fake_subhal/SensorsSubHal.h:template <class SubHalVersion>
./common/default/2.X/multihal/tests/fake_subhal/SensorsSubHal.h:class ContinuousSensorsSubHal : public SubHalVersion {
./common/default/2.X/multihal/tests/fake_subhal/SensorsSubHal.h:template <class SubHalVersion>
./common/default/2.X/multihal/tests/fake_subhal/SensorsSubHal.h:class OnChangeSensorsSubHal : public SubHalVersion {
./common/default/2.X/multihal/tests/fake_subhal/SensorsSubHal.h:template <class SubHalVersion>
./common/default/2.X/multihal/tests/fake_subhal/SensorsSubHal.h:class AllSensorsSubHal : public SubHalVersion {
./common/default/2.X/multihal/tests/fake_subhal/SensorsSubHal.cpp:::android::hardware::sensors::V2_0::implementation::ISensorsSubHal* sensorsHalGetSubHal(
./common/default/2.X/multihal/tests/fake_subhal/SensorsSubHal.cpp:::android::hardware::sensors::V2_1::implementation::ISensorsSubHal* sensorsHalGetSubHal_2_1(
./common/default/2.X/multihal/include/V2_1/SubHal.h: * dynamic library that exposes sensorsHalGetSubHal (defined below). This library will be loaded by
./common/default/2.X/multihal/include/V2_1/SubHal.h: * implementation of sensorsHalGetSubHal.
./common/default/2.X/multihal/include/V2_1/SubHal.h:     * sensorsHalGetSubHal() by the HalProxy. Sub-HALs should use this to initialize any state and
./common/default/2.X/multihal/include/V2_1/SubHal.h:sensorsHalGetSubHal_2_1(uint32_t* version);
./common/default/2.X/multihal/include/V2_0/SubHal.h: * dynamic library that exposes sensorsHalGetSubHal (defined below). This library will be loaded by
./common/default/2.X/multihal/include/V2_0/SubHal.h: * implementation of sensorsHalGetSubHal.
./common/default/2.X/multihal/include/V2_0/SubHal.h:     * sensorsHalGetSubHal() by the HalProxy. Sub-HALs should use this to initialize any state and
./common/default/2.X/multihal/include/V2_0/SubHal.h:__attribute__((visibility("default"))) extern "C" ISensorsSubHal* sensorsHalGetSubHal(
./common/default/2.X/multihal/HalProxy.cpp:                SensorsHalGetSubHalFunc* sensorsHalGetSubHalPtr =
./common/default/2.X/multihal/HalProxy.cpp:                        (SensorsHalGetSubHalFunc*)dlsym(handle, "sensorsHalGetSubHal");
./common/default/2.X/multihal/HalProxy.cpp:                if (sensorsHalGetSubHalPtr != nullptr) {
./common/default/2.X/multihal/HalProxy.cpp:                    std::function<SensorsHalGetSubHalFunc> sensorsHalGetSubHal =
./common/default/2.X/multihal/HalProxy.cpp:                            *sensorsHalGetSubHalPtr;
./common/default/2.X/multihal/HalProxy.cpp:                    ISensorsSubHalV2_0* subHal = sensorsHalGetSubHal(&version);
./common/default/2.X/multihal/HalProxy.cpp:                            (SensorsHalGetSubHalV2_1Func*)dlsym(handle, "sensorsHalGetSubHal_2_1");
./common/default/2.X/multihal/HalProxy.cpp:                        ALOGE("Failed to locate sensorsHalGetSubHal function for library: %s",
./common/default/2.X/multihal/HalProxy.cpp:                        std::function<SensorsHalGetSubHalV2_1Func> sensorsHalGetSubHal_2_1 =
./common/default/2.X/multihal/HalProxy.cpp:   
```

### 📌 Conclusão

O entry-point precisa exportar:
```
extern "C" int getSubHalVersion(uint32_t* version);
```

E retornar valor válido.

✅ Solução

Implementar corretamente:
```cpp
extern "C" {

    __attribute__((visibility("default")))
    android::hardware::sensors::V2_0::implementation::ISensorsSubHal* sensorsHalGetSubHal(uint32_t* version) {
        if (version != nullptr) {
            *version = SUB_HAL_2_0_VERSION;
        } else {
            ALOGE("AirQualitySubHal: ERRO CRÍTICO - Ponteiro version é nulo!");
        }
        static AirQualitySubHal subHal;
        return &subHal;
    }
}
```

***

# 6️⃣ Problema: MultiHAL Não Encontrava hals.conf

### ❗ Log
```
Failed to load subHal config file: /odm/etc/sensors/hals.conf
```

### 🔍 Investigação

Busca do arquivo:
```
adb shell find / -name hals.conf 2>/dev/null
```

Resultado:
```
/vendor/etc/sensors/hals.conf
```

Conteúdo:
```
adb shell cat /vendor/etc/sensors/hals.conf

sensors.moto.so
sensors.ssc.so
sensors.airquality.so
```

### 📌 Conclusão

O sistema tenta primeiro **`/odm`**, depois **`/vendor`**.

O warning não impede funcionamento.

### ✅ Solução
Nenhuma ação necessária.<br>(Warning ignorado)

***

# 7️⃣ Confirmação: HAL Registrada no Sistema

### 🔍 Investigação
```
adb shell dumpsys sensorservice | grep -iE AirStation -A 5
```

Resultado:
```
... Sensor de Particulas PM2.5 | Projeto AirStation (ESP32) | ver: 1 | type: com.airstation.sensor.pm25(65537) ...
... Sensor de Particulas PM10 | Projeto AirStation (ESP32) | ver: 1 | type: com.airstation.sensor.pm10(65538) ...
... Sensor de Monoxido de Carbono (CO) | Projeto AirStation (ESP32) | ver: 1 | type: com.airstation.sensor.co(65539) ...
...
```

### 📌 Conclusão 

A SubHAL está:
- Registrada
- Indexada
- Exposta ao framework

### ✅ Status
Integração concluída com sucesso.

***

# 8️⃣ Problema: Serial Não Abria Automaticamente

### ❗ Sintoma

Ausência de log:
```
Dispositivo encontrado: /dev/ttyUSB0
```

### 🔍 Investigação

Log mostrava:
```
Thread Serial Iniciada. Aguardando ativação...
```

Análise do fluxo:
```
Framework → activate() → SubHAL → Start Serial
```

Verificação do código:
```
grep -R "activate(" device/motorola/nio/sensors
```

Resultado:
```bash
sensors/airquality/AirQualitySubHal.h:    virtual Return<Result> activate(int32_t sensorHandle, bool enabled) override;
sensors/airquality/AirQualitySubHal.cpp:Return<Result> AirQualitySubHal::activate(int32_t sensorHandle, bool enabled) {
```

### 📌 Conclusão

A serial só é aberta quando o sensor é ativado por um app.

### ✅ Solução

Implementar start/stop dentro de:
```
activate(handle, enabled)
```

***

# 9️⃣ Verificação do Dispositivo USB

### 🔍 Investigação
```
adb shell dmesg | grep tty
```

ou

```
adb shell dmesg -w | grep tty
```

Resultado:
```
FTDI USB Serial Device converter now attached to ttyUSB0
```

### 📌 Conclusão

Kernel reconhece o dispositivo corretamente.

O caminho /dev/ttyUSB0 está válido.

***

# 📊 Estado Final do Projeto</h2>
Item                  | Status
--------------------- | ------
Build Soong           | ✅ OK
Entry-point           | ✅ OK
Versionamento         | ✅ OK
MultiHAL              | ✅ OK
Registro no Framework | ✅ OK
Thread Serial         | ✅ OK
Detecção USB          | ✅ OK
Exposição aos Apps    | ✅ OK

# 📌 Lições Aprendidas
- LineageOS 21 mantém compatibilidade apenas com Sensors HAL 2.0.
- O versionamento do SubHAL é estritamente validado.
- Entry-point incorreto impede carregamento.
- headers e libs vendor precisam ter variantes compatíveis.
- A serial só inicia após activate().
- dumpsys sensorservice é a principal ferramenta de debug.

# 📎 Comandos Mais Utilizados
```
adb logcat -s SensorsMultiHal AirQualitySubHal
adb shell dumpsys sensorservice
adb shell find /vendor -name hals.conf
grep -R SUB_HAL_2_0_VERSION hardware/interfaces
adb shell dmesg | grep tty
```

#  ✅ Conclusão

A SubHAL AirQuality foi integrada com sucesso ao LineageOS 21 utilizando Sensors HAL 2.0. Todos os principais problemas foram relacionados a compatibilidade de versão, configuração do build system, entry-point e descoberta do fluxo correto do framework.
Este documento serve como referência para futuras integrações de sensores externos em AOSP/LineageOS.