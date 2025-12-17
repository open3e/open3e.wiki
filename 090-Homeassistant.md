# Homeassistant

## Automatisch: Einrichtung durch ein HomeASsistant Addon
[MojoOli/open3e-ha](https://github.com/MojoOli/open3e-ha)

1. Add this repository as a custom repository in HACS.
2. Install the addon within HACS.
3. Install the integration within the settings for regular integrations (outside HACS).
4. Follow the wizard in HA. To this point of writing: reboot home assistant.

## Manuell: MQTT Sensor in configuration.yaml anlegen

Um die Übersichtlichkeit der configuration.yaml zu wahren, können getrennte MQTT-Config-Dateien genutzt werden.<br>
Sinnvoll ist es z.B. pro angebundener Hardware eine Datei zu generieren.<br>

Folgende Programmzeile ist in der "config/configuration.yaml" zu hinterlegen:

```yaml
mqtt:
  - sensor: !include_dir_merge_list mqtts/
```

Die einzelnen MQTT-Konfigurationen werden dann in einem Unterverzeichnis namens "mqtts" hinterlegt. Dieses muss händisch erstellt werden.

In diesem Verzeichnis können die .yaml gesammelt werden (bestehende MQTT-Sensoren und die neuen).

Die .yaml Datei muss die passenden MQTT Topics enthalten um zu den DIDs passende Sensoren abzubilden z.B.

```yaml
    - state_topic: open3e/vitocal/268
      name: Open3e Vitocal 268      
      unique_id: open3e_vitocal_268
      icon: mdi:tbd
```

Nun müssen die .yaml Dateien an dieser Stelle abgelegt werden.
HomeAssistant wird jede der Dateien beim Boot einlesen und auswerten.

## MQTT Topics
Je nach Formatierung des Formatstrings, sehen die Topic unterschiedlich aus. diese müssen ggf. in der YAML angepasst werden.

```
-mfstr MQTTFORMATSTRING, --mqttformatstring MQTTFORMATSTRING
                        mqtt formatstring e.g. {ecuAddr:03X}_{device}_{didNumber:04d}_{didName}
```

TBD - Sinnvolle Formatierung



## Einfaches Beispiel

```
mqtt:
  sensor:
    - name: "Heizung_Aussentemperatur"
      unique_id: "Heizung_Aussentemperatur"
      state_topic: "open3e/OutsideTemperatureSensor/Actual"
      unit_of_measurement: "°C"
      state_class: measurement
      device_class: temperature
```


Ergibt:

![Stefan_Ge_0-1702142209325](https://github.com/TheSmartGerman/open3e/assets/9676982/4f18f1a0-3a80-4b56-aaa7-ef2b841f1420)


## Homeassistant Thermostat anlegen (für Device, Entity, Card, Service)

Beispielkonfiguration in der configuration.yaml für eine Vitodens 300-W für die MQTT HVAC/Climate Integration bzw. Entity/Card, sowie die entsprechenden Climate Services, inklusive Zuordnung zu einem Device:

```
mqtt:
  climate:
    - name: Heizkörper
      unique_id: "Heizung_Heizkoerper"
      device:
        name: Heizung
        identifiers: "S/N: 7690297906125111"
        manufacturer: "Viessmann"
        model: "Vitodens 300-W"
      modes:
        - "off"
        - "auto"
      mode_state_topic: "open3e/MixerOneCircuitOperationState/Mode"
      mode_state_template: "{{'off' if value_json == 0 else 'auto'}}"
      mode_command_topic: "open3e/cmnd"
      mode_command_template: >
        {% set values = { 'auto':'0102', 'off':'0000'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[1415, values[value]]]} %}
        {{ cmd | to_json }}
      payload_on: "1"
      payload_off: "0"
      power_command_topic: "open3e/cmnd"
      power_command_template: >
        {% set values = { '1':'0102', '0':'0000'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[1415, values[value]]]} %}
        {{ cmd | to_json }}
#        {% set cmd = {'mode': 'write', 'data':[[1415, value]]} %}
#        {{ cmd | to_json }}
      temperature_state_topic: "open3e/MixerOneCircuitRoomTemperatureSetpoint/Standard"
      temperature_command_topic: "open3e/cmnd"
      temperature_command_template: >
        {% set values = { 3:'b4001e00b40000003c', 4:'b4002800b40000003c', 5:'b4003200b40000003c', 6:'b4003c00b40000003c', 7:'b4004600b40000003c', 8:'b4005000b40000003c', 9:'b4005a00b40000003c', 10:'b4006400b40000003c', 11:'b4006e00b40000003c', 12:'b4007800b40000003c',13:'b4008200b40000003c', 14:'b4008c00b40000003c', 15:'b4009600b40000003c', 16:'b400a000b40000003c', 17:'b400aa00b40000003c', 18:'b400b400b40000003c', 19:'b400be00b40000003c', 20:'b400c800b40000003c', 21:'b400d200b40000003c', 22:'b400dc00b40000003c', 23:'b400e600b40000003c', 24:'b400f000b40000003c', 25:'b400fa00b40000003c', 26:'b4000401b40000003c',27:'b4000e01b40000003c', 28:'b4001801b40000003c', 29:'b4002201b40000003c', 30:'b4002c01b40000003c', 31:'b4003601b40000003c', 32:'b4004001b40000003c', 33:'b4004a01b40000003c', 34:'b4005401b40000003c', 35:'b4005e01b40000003c', 36:'b4006801b40000003c', 37:'b4007201b40000003c'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[424, values[value]]]} %}
        {{ cmd | to_json }}
      current_temperature_topic: "open3e/MixerOneCircuitRoomTemperatureSensor/Actual"
      precision: 0.1
      max_temp: 37
      min_temp: 3
      temperature_unit: "C"
    - name: Fussbodenheizung
      unique_id: "Heizung_Fussbodenheizung"
      device:
        name: Heizung
        identifiers: "S/N: 7690297906125111"
        manufacturer: "Viessmann"
        model: "Vitodens 300-W"
      modes:
        - "off"
        - "auto"
      mode_state_topic: "open3e/MixerTwoCircuitOperationState/Mode"
      mode_state_template: "{{'off' if value_json == 0 else 'auto'}}"
      mode_command_topic: "open3e/cmnd"
      mode_command_template: >
        {% set values = { 'auto':'0102', 'off':'0000'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[1416, values[value]]]} %}
        {{ cmd | to_json }}
      payload_on: "1"
      payload_off: "0"
      power_command_topic: "open3e/cmnd"
      power_command_template: >
        {% set values = { '1':'0102', '0':'0000'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[1416, values[value]]]} %}
        {{ cmd | to_json }}
#        {% set cmd = {'mode': 'write', 'data':[[1416, value]]} %}
#        {{ cmd | to_json }}
      temperature_state_topic: "open3e/MixerTwoCircuitRoomTemperatureSetpoint/Standard"
      temperature_command_topic: "open3e/cmnd"
      temperature_command_template: >
        {% set values = { 3:'b4001e00b40000003c', 4:'b4002800b40000003c', 5:'b4003200b40000003c', 6:'b4003c00b40000003c', 7:'b4004600b40000003c', 8:'b4005000b40000003c', 9:'b4005a00b40000003c', 10:'b4006400b40000003c', 11:'b4006e00b40000003c', 12:'b4007800b40000003c',13:'b4008200b40000003c', 14:'b4008c00b40000003c', 15:'b4009600b40000003c', 16:'b400a000b40000003c', 17:'b400aa00b40000003c', 18:'b400b400b40000003c', 19:'b400be00b40000003c', 20:'b400c800b40000003c', 21:'b400d200b40000003c', 22:'b400dc00b40000003c', 23:'b400e600b40000003c', 24:'b400f000b40000003c', 25:'b400fa00b40000003c', 26:'b4000401b40000003c',27:'b4000e01b40000003c', 28:'b4001801b40000003c', 29:'b4002201b40000003c', 30:'b4002c01b40000003c', 31:'b4003601b40000003c', 32:'b4004001b40000003c', 33:'b4004a01b40000003c', 34:'b4005401b40000003c', 35:'b4005e01b40000003c', 36:'b4006801b40000003c', 37:'b4007201b40000003c'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[426, values[value]]]} %}
        {{ cmd | to_json }}
      current_temperature_topic: "open3e/MixerOneCircuitRoomTemperatureSensor/Actual"
      precision: 0.1
      max_temp: 37
      min_temp: 3
      temperature_unit: "C"
```
Beispiel Device mit Climate, Water Heater und Sensoren:

![image](https://github.com/TheSmartGerman/open3e/assets/93849564/8977c796-d4b6-4db2-90fe-c457291e49cd)

![image](https://github.com/TheSmartGerman/open3e/assets/93849564/dedb77d9-ac4c-4024-bb6b-e0d50a7ac9b4)

## Homeassistant Water_Heater Entity anlegen (für Device, Entity, Card, Service)

Beispielkonfiguration in der configuration.yaml für eine Vitodens 300-W für die MQTT Water_Heater Integration bzw. Entity/Card, sowie den Water Heater Service, inklusive Zuordnung zu einem Device in HA:
```
mqtt:
  water_heater:
    - name: Warmwasser
      unique_id: "Heizung_Warmwasser"
      device:
        name: Heizung
        identifiers: "S/N: 7690297906125111"
        manufacturer: "Viessmann"
        model: "Vitodens 300-W"
      modes:
        - "off"
        - "gas"
      mode_state_topic: "open3e/DomesticHotWaterOperationState/State"
      mode_state_template: "{{'off' if value_json == 0 else 'gas'}}"
      mode_command_topic: "open3e/cmnd"
      mode_command_template: >
        {% set values = { 'gas':'0101', 'off':'0000'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[531, values[value]]]} %}
        {{ cmd | to_json }}
      payload_on: "1"
      payload_off: "0"
      power_command_topic: "open3e/cmnd"
      power_command_template: >
        {% set values = { '1':'0101', '0':'0000'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[531, values[value]]]} %}
        {{ cmd | to_json }}
#        {% set cmd = {'mode': 'write', 'data':[[531, value]]} %}
#        {{ cmd | to_json }}
      temperature_state_topic: "open3e/DomesticHotWaterTemperatureSetpoint"
      temperature_command_topic: "open3e/cmnd"
      temperature_command_template: >
        {% set cmd = {'mode': 'write', 'data':[[396, value]]} %}
        {{ cmd | to_json }}
      current_temperature_topic: "open3e/DomesticHotWaterSensor/Actual"
      precision: 0.1
      max_temp: 60
      min_temp: 10
      temperature_unit: "C"
```
So sieht die Card aus (kein HA Default-Template, deshalb andere Farben/Background): 

![image](https://github.com/TheSmartGerman/open3e/assets/93849564/8b577ea4-3929-4a1b-9cff-2acc756eb204)


## Homeassistant Sensoren anlegen

Beispielkonfiguration in der configuration.yaml für einige Sensoren einer Vitodens 300-W, so dass diese zu einem MQTT Device "Heizung" zugeordnet werden:

```
mqtt:
  sensor:
    - name: Aussentemperatur
      unique_id: "Heizung_Aussentemperatur"
      device:
        name: Heizung
        identifiers: "S/N: 7690297906125111"
        manufacturer: "Viessmann"
        model: "Vitodens 300-W"
      state_topic: "open3e/OutsideTemperatureSensor/Actual"
      unit_of_measurement: "°C"
      state_class: measurement
      device_class: temperature
    - name: Brennermodulation
      unique_id: "Heizung_Brennermodulation"
      device:
        name: Heizung
        identifiers: "S/N: 7690297906125111"
        manufacturer: "Viessmann"
        model: "Vitodens 300-W"
      state_topic: "open3e/ModulationCurrentValue"
      unit_of_measurement: "%"
#      state_class: measurement
      device_class: power_factor
    - name: Vorlauf Heizkörper
      unique_id: "Heizung_Vorlauf_Heizkoerper"
      device:
        name: Heizung
        identifiers: "S/N: 7690297906125111"
        manufacturer: "Viessmann"
        model: "Vitodens 300-W"
      state_topic: "open3e/MixerOneCircuitFlowTemperatureSensor/Actual"
      unit_of_measurement: "°C"
      state_class: measurement
      device_class: temperature
    - name: Vorlauf Fussbodenheizung
      unique_id: "Heizung_Vorlauf_Fussbodenheizung"
      device:
        name: Heizung
        identifiers: "S/N: 7690297906125111"
        manufacturer: "Viessmann"
        model: "Vitodens 300-W"
      state_topic: "open3e/MixerTwoCircuitFlowTemperatureSensor/Actual"
      unit_of_measurement: "°C"
      state_class: measurement
      device_class: temperature
    - name: Anlagendruck
      unique_id: "Heizung_Anlagendruck"
      device:
        name: Heizung
        identifiers: "S/N: 7690297906125111"
        manufacturer: "Viessmann"
        model: "Vitodens 300-W"
      state_topic: "open3e/WaterPressureSensor/Actual"
      unit_of_measurement: "bar"
      state_class: measurement
      device_class: pressure
  binary_sensor:
    - name: Brennerstatus
      unique_id: "Heizung_Brennerstatus"
      device:
        name: Heizung
        identifiers: "S/N: 7690297906125111"
        manufacturer: "Viessmann"
        model: "Vitodens 300-W"
      state_topic: "open3e/Flame"
      payload_on: 1.0
      payload_off: 0.0
#      unit_of_measurement: "°C"
```

So sieht das dann als Entities-card aus, inklusive der weiter oben angelegten Climate und Water_Heater MQTT Konfiguration:

![image](https://github.com/TheSmartGerman/open3e/assets/93849564/a7841b3d-aa14-41dc-bf95-9ed43624ff01)


## Homeassistant Werte schreiben 

Beispiel-Automation welche zu bestimmten Wochentagen und Uhrzeiten die Soll-Temperaturen schreibt, unter Verwendung des HA Services "MQTT Publish". 
_Hierbei ist es nicht notwendig, obenstehende MQTT HVAC/Climate Konfiguration vorzunehmen (wenn man diese aber vorgenommen hat, dann siehe weiter unten ein einfacheres Beispiel über den Service "Climate")._

```
alias: Heizkreis 2 Mo-Do
description: ""
trigger:
  - platform: time
    at: "04:00:00"
    id: Komfort
  - platform: time
    at: "10:00:00"
    id: Normal
  - platform: time
    at: "16:00:00"
    id: Komfort
  - platform: time
    at: "22:00:00"
    id: Ausschalten
condition:
  - condition: state
    entity_id: input_boolean.automatik_heizung
    state: "on"
  - condition: time
    before: "00:00:00"
    weekday:
      - mon
      - tue
      - wed
      - thu
    after: "00:00:00"
action:
  - choose:
      - conditions:
          - condition: trigger
            id: Normal
        sequence:
          - service: mqtt.publish
            data:
              topic: open3e/cmnd
              payload: "{\"mode\": \"write-raw\", \"data\":[[426,\"c800c800c80000003c\"]]}"
          - delay:
              hours: 0
              minutes: 0
              seconds: 5
              milliseconds: 0
          - service: mqtt.publish
            data:
              topic: open3e/cmnd
              payload: "{\"mode\": \"write-raw\", \"data\":[[1416,\"0102\"]]}"
      - conditions:
          - condition: trigger
            id: Komfort
        sequence:
          - service: mqtt.publish
            data:
              topic: open3e/cmnd
              payload: "{\"mode\": \"write-raw\", \"data\":[[426,\"b400dc00b40000003c\"]]}"
          - delay:
              hours: 0
              minutes: 0
              seconds: 5
              milliseconds: 0
          - service: mqtt.publish
            data:
              topic: open3e/cmnd
              payload: "{\"mode\": \"write-raw\", \"data\":[[1416,\"0102\"]]}"
      - conditions:
          - condition: trigger
            id: Ausschalten
        sequence:
          - service: mqtt.publish
            data:
              topic: open3e/cmnd
              payload: "{\"mode\": \"write-raw\", \"data\":[[1416,\"0005\"]]}"
mode: single
```

Alternativ und wenn die weiter obenstehende MQTT Climate Integration vorher konfiguriert wurde, kann natürlich auch der Service Climate verwendet werden, wie folgt:

```
alias: Heizkreis 1 Mon-Don
description: ""
trigger:
  - platform: time
    at: "05:00:00"
    id: Komfort
  - platform: time
    at: "09:00:00"
    id: Normal
  - platform: time
    at: "12:30:00"
    id: Komfort
  - platform: time
    at: "19:30:00"
    id: Normal
  - platform: time
    at: "22:00:00"
    id: Ausschalten
condition:
  - condition: state
    entity_id: input_boolean.automatik_heizung
    state: "on"
  - condition: time
    before: "00:00:00"
    weekday:
      - mon
      - tue
      - wed
      - thu
    after: "00:00:00"
action:
  - choose:
      - conditions:
          - condition: trigger
            id: Normal
        sequence:
          - service: climate.set_temperature
            target:
              entity_id: climate.heizung_heizkorper
            data:
              temperature: 18
          - delay:
              hours: 0
              minutes: 0
              seconds: 5
              milliseconds: 0
          - service: climate.turn_on
            target:
              entity_id: climate.heizung_heizkorper
            data: {}
      - conditions:
          - condition: trigger
            id: Komfort
        sequence:
          - service: climate.set_temperature
            target:
              entity_id: climate.heizung_heizkorper
            data:
              temperature: 20
          - delay:
              hours: 0
              minutes: 0
              seconds: 5
              milliseconds: 0
          - service: climate.turn_on
            target:
              entity_id: climate.heizung_heizkorper
            data: {}
      - conditions:
          - condition: trigger
            id: Ausschalten
        sequence:
          - service: climate.turn_off
            target:
              entity_id: climate.heizung_heizkorper
            data: {}
mode: single
```

## Beispielkonfigurationen
Basieren auf dieser Vorlage (ioBroker): https://github.com/MyHomeMyData/iob.vis.vitocal250 Daten für Homeassistant. 
* [Vitocal250](../homeautomation/homeassistant/mqtt_sensors.txt)
direkter Link geht wohl nicht, habe hier aktuell einen branch aufgemacht:
- open3e -> Branch:Homeassistant -> Homeautomation / Homeassistant

Weitere Vorlagen könnten hier abgelegt werden.
* VX3
* ...

## MQTT Explorer als Hilfestellung
Mit Hilfe des MQTT Explorer können die Topics eingesehen und eingepflegt werden

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/42896b55-5814-4e5e-94ac-528677036ddc)

## MQTT und Homeassistant Konfiguration für VX3

Sensoren für die VX3 können über folgende Konfiguration entweder über einen mqtt pub (vom Raspi o.ä. über mosquitto-client z.B.) direkt an den mqtt gepusht werden oder über eigene Sensor Konfiguration eingespeist werden.

Ein mögliches Endergebnis könnte wie folgt aussehen:

**MQTT in Homeassistant:**

![image](https://github.com/open3e/open3e/assets/137618380/cbf808d4-da5b-4e8d-bbe5-6fe3d99e2dfb)

**Energie Dashboard in Homeassistant:**

![image](https://github.com/open3e/open3e/assets/137618380/3b8b0250-8eec-458c-beb2-49c422330cd8)

### Sensor YAML Konfiguration Beispiele

Nachfolgend die Sensorkonfiguration für die wichtigsten Werte der VX3.

**Batterieladung über den Tag:**
```yaml
unique_id: PVBatteryChargeTodayFromCAN
name: Battery Charge Today from CAN
device:
  name: VitochargeVX3
  identifiers:
    - vitochargevx3
state_topic: open3e/ElectricalEnergyStorageEnergyTransferStatistic/BatteryChargeToday
device_class: energy
unit_of_measurement: kWh
value_template: '{{ value_json | float / 1000.0 }}'
state_class: total_increasing
qos: 0
retain: true
platform: mqtt
```

**Batterieentladung über den Tag:**
```yaml
unique_id: PVBatteryDischargeTodayFromCAN
name: Battery Discharge Today from CAN
device:
  name: VitochargeVX3
  identifiers:
    - vitochargevx3
state_topic: open3e/ElectricalEnergyStorageEnergyTransferStatistic/BatteryDischargeToday
device_class: energy
unit_of_measurement: kWh
value_template: '{{ value_json | float / 1000.0 }}'
state_class: total_increasing
qos: 0
retain: true
platform: mqtt
```

**Aktuelle Batterieladung in %:**
```yaml
unique_id: PVBatteryChargeStateFromCAN
name: Battery State of Charge from CAN
device:
  name: VitochargeVX3
  identifiers:
    - vitochargevx3
state_topic: open3e/ElectricalEnergyStorageStateOfCharge
device_class: battery
unit_of_measurement: '%'
qos: 0
retain: true
platform: mqtt
```

**Aktueller Batterieload (Laden/Entladen der Batterie):**
```yaml
unique_id: PVBatteryLoadFromCAN
name: Current Battery Load from CAN
device:
  name: VitochargeVX3
  identifiers:
    - vitochargevx3
state_topic: open3e/ElectricalEnergyStorageCurrentPower
device_class: power
unit_of_measurement: W
qos: 0
retain: true
platform: mqtt
```

**Aktuelle Produktion von String1:**
```yaml
unique_id: PVProductionString1FromCAN
name: PV Production on String1 from CAN
device:
  name: VitochargeVX3
  identifiers:
    - vitochargevx3
state_topic: open3e/PhotovoltaicCurrentStringPower/String1
device_class: power
value_template: |-

  {% if value_json | float < 65000.0 %}
      {{ value_json | float }}
  {% endif %}
unit_of_measurement: W
qos: 0
retain: true
platform: mqtt
```

**Aktuelle Produktion von String2:**
```yaml
unique_id: PVProductionString2FromCAN
name: PV Production on String2 from CAN
device:
  name: VitochargeVX3
  identifiers:
    - vitochargevx3
state_topic: open3e/PhotovoltaicCurrentStringPower/String2
device_class: power
value_template: |-

  {% if value_json | float < 65000.0 %}
      {{ value_json | float }}
  {% endif %}
unit_of_measurement: W
qos: 0
retain: true
platform: mqtt
```

**Aktuelle Produktion von String3:**
```yaml
unique_id: PVProductionString3FromCAN
name: PV Production on String3 from CAN
device:
  name: VitochargeVX3
  identifiers:
    - vitochargevx3
state_topic: open3e/PhotovoltaicCurrentStringPower/String3
device_class: power
value_template: |-

  {% if value_json | float < 65000.0 %}
      {{ value_json | float }}
  {% endif %}
unit_of_measurement: W
qos: 0
retain: true
platform: mqtt
```

**Gesamt PV Produktion pro Tag:**
```yaml
unique_id: PVProductionTodayFromCAN
name: Photovoltaic Production Today from CAN
device:
  name: VitochargeVX3
  identifiers:
    - vitochargevx3
state_topic: open3e/EnergyProductionPhotovoltaic/PhotovoltaicProductionToday
device_class: energy
unit_of_measurement: kWh
value_template: '{{ value_json | float / 1000.0 }}'
state_class: total_increasing
qos: 0
retain: true
platform: mqtt
```

Darüber hinaus sollte ein Helpersensor erstellt werden, welcher die Produktion der drei Strings addiert. Nachfolgend ein Beispiel für diesen Helper:
```yaml
Beispiel folgt bald
```

### MQTT Discovery Konfiguration über Bash Script

Alternativ kann auch die MQTT Discovery direkt über ein Script auf dem Raspi o.ä. durchgeführt werden. Anbei ein Beispiel für ein Bash Skript, welches die MQTT Discovery Konfiguration durchführt.

Dafür die Mosquitto-clients installieren.
```
sudo apt-get install mosquitto-clients
```

```
$host = 'Your FQDN or IP of the MQTT Server'
$user = 'mqtt Username'
$pass = 'mqtt user password'

mosquitto_pub -h $host -t homeassistant/sensor/open3e/PVBatteryChargeToday/config -m '{
	"unique_id": "PVBatteryChargeTodayFromCAN",
	"name": "Battery Charge Today from CAN",
	"device": {
		"name": "VitochargeVX3",
		"identifiers": ["vitochargevx3"]
	},
	"state_topic": "open3e/ElectricalEnergyStorageEnergyTransferStatistic/BatteryChargeToday",
	"device_class": "energy",
	"unit_of_measurement": "kWh",
	"value_template": "{{ value_json | float / 1000.0 }}",
	"state_class": "total_increasing",
	"qos": 0,
	"retain": true
}' -u $user -P $password
echo "Set MQTT Config for PVBatteryChargeToday"

# MQTT Homeassistant Configuration for Battery Discharge Entity
mosquitto_pub -h $host -t homeassistant/sensor/open3e/PVBatteryDischargeToday/config -m '{
	"unique_id": "PVBatteryDischargeTodayFromCAN",
	"name": "Battery Discharge Today from CAN",
	"device": {
	  "name": "VitochargeVX3",
	  "identifiers": ["vitochargevx3"]
	},
	"state_topic": "open3e/ElectricalEnergyStorageEnergyTransferStatistic/BatteryDischargeToday",
	"device_class": "energy",
	"unit_of_measurement": "kWh",
	"value_template": "{{ value_json | float / 1000.0 }}",
	"state_class": "total_increasing",

	"qos": 0,
	"retain": true
}' -u $user -P $password
echo "Set MQTT Config for PVBatteryDischargeToday"
	
# MQTT Homeassistant Configuration for Battery Charge State Entity
mosquitto_pub -h $host -t homeassistant/sensor/open3e/PVBatteryChargeState/config -m '{
	"unique_id": "PVBatteryChargeStateFromCAN",
	"name": "Battery State of Charge from CAN",
	"device": {
	  "name": "VitochargeVX3",
	  "identifiers": ["vitochargevx3"]
	},
	"state_topic": "open3e/ElectricalEnergyStorageStateOfCharge",
	"device_class": "battery",
	"unit_of_measurement": "%",

	"qos": 0,
	"retain": true
}' -u $user -P $password
echo "Set MQTT Config for PVBatteryChargeState"
	
# MQTT Homeassistant Configuration for Battery Load Entity
mosquitto_pub -h $host -t homeassistant/sensor/open3e/PVBatteryLoad/config -m '{
	"unique_id": "PVBatteryLoadFromCAN",
	"name": "Current Battery Load from CAN",
	"device": {
	  "name": "VitochargeVX3",
	  "identifiers": ["vitochargevx3"]
	},
	"state_topic": "open3e/ElectricalEnergyStorageCurrentPower",
	"device_class": "power",
	"unit_of_measurement": "W",
	"qos": 0,
	"retain": true
}' -u $user -P $password
echo "Set MQTT Config for PVBatteryLoad"

# MQTT Homeassistant Configuration for PV Current Power Production on String 1
mosquitto_pub -h $host -t homeassistant/sensor/open3e/PVProductionString1/config -m '{
	"unique_id": "PVProductionString1FromCAN",
	"name": "PV Production on String1 from CAN",
	"device": {
	  "name": "VitochargeVX3",
	  "identifiers": ["vitochargevx3"]
	},
	"state_topic": "open3e/PhotovoltaicCurrentStringPower/String1",
	"device_class": "power",
	"value_template": "\n{% if value_json | float < 65000.0 %}\n    {{ value_json | float }}\n{% endif %}",
	"unit_of_measurement": "W",
	"qos": 0,
	"retain": true
}' -u $user -P $password
echo "Set MQTT Config for PVProductionString1"

# MQTT Homeassistant Configuration for PV Current Power Production on String 2
mosquitto_pub -h $host -t homeassistant/sensor/open3e/PVProductionString2/config -m '{
	 "unique_id": "PVProductionString2FromCAN",
	"name": "PV Production on String2 from CAN",
	"device": {
	  "name": "VitochargeVX3",
		  "identifiers": ["vitochargevx3"]
	},
	"state_topic": "open3e/PhotovoltaicCurrentStringPower/String2",
	"device_class": "power",
		"value_template": "\n{% if value_json | float < 65000.0 %}\n    {{ value_json | float }}\n{% endif %}",
	"unit_of_measurement": "W",
	"qos": 0,
	"retain": true

}' -u $user -P $password
echo "Set MQTT Config for PVProductionString2"

# MQTT Homeassistant Configuration for PV Current Power Production on String 3
mosquitto_pub -h $host -t homeassistant/sensor/open3e/PVProductionString3/config -m '{
		 "unique_id": "PVProductionString3FromCAN",
	"name": "PV Production on String3 from CAN",
	"device": {
	  "name": "VitochargeVX3",
		  "identifiers": ["vitochargevx3"]
	},
	"state_topic": "open3e/PhotovoltaicCurrentStringPower/String3",
	"device_class": "power",
		"value_template": "\n{% if value_json | float < 65000.0 %}\n    {{ value_json | float }}\n{% endif %}",
	"unit_of_measurement": "W",
	"qos": 0,
	"retain": true

}' -u $user -P $password
echo "Set MQTT Config for PVProductionString3"

# MQTT Homeassistant Configuration for PV Production Today
mosquitto_pub -h $host -t homeassistant/sensor/open3e/PVProductionToday/config -m '{
	"unique_id": "PVProductionTodayFromCAN",
	"name": "Photovoltaic Production Today from CAN",
	"device": {
	  "name": "VitochargeVX3",
	  "identifiers": ["vitochargevx3"]
	},
	"state_topic": "open3e/EnergyProductionPhotovoltaic/PhotovoltaicProductionToday",
	"device_class": "energy",
	"unit_of_measurement": "kWh",
	"value_template": "{{ value_json | float / 1000.0 }}",
	"state_class": "total_increasing",

	"qos": 0,
	"retain": true
}' -u $user -P $password
echo "Set MQTT Config for PVProductionToday"
```


## weitere Beispiele

findet ihr auch unter https://github.com/open3e/open3e/discussions/54
