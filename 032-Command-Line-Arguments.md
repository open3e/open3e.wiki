# Kommandozeilen-Argumente von Open3Eclient.py
## Kommunikations-Schnittstelle
Es wird genau eine Kommunikations-Schnittstelle angegeben, über die Open3E Daten überträgt. Wird keines der beiden Argumente angegeben, so wirkt das Default CAN Kommunikation an can0.
  
### -c | --can
Bei Benutzung eines CAN Adapters wird hier der Name des CAN Device angegeben, so wie er von ifconfig ausgegeben wird. Gewöhnlich ist das 'can0', so das Interface nicht vorher umbenannt wurde. Also z.B.

`-c can0`

Seit neuestem ist 'can0' als Default programmiert, man kann es also komplett weg lassen, wenn man den Interface-Kanal 'can0' verwendet. 

Ab Version 0.9.0 sind weitere Angaben möglich:

| Angabe | Bedeutung |
|---|---|
| `-c can0` | SocketCAN, wie bisher |
| `-c /dev/ttyACM0` | Adapter mit slcan-Firmware unter Linux, macOS oder BSD |
| `-c COM3` | Adapter mit slcan-Firmware unter Windows (noch nicht getestet) |
| `-c gs_usb:0` | anderes [python-can Interface](https://python-can.readthedocs.io/en/stable/interfaces.html), allgemein `interface:channel` |

Für slcan wird das Paket `pyserial` benötigt, und nur ein open3e-Prozess kann den Adapter nutzen. Einrichtung siehe [Adapter mit slcan-Firmware](020-Inbetriebnahme-CAN-Adapter-am-Raspberry#adapter-mit-slcan-firmware).

### -d | --doip
Dieses Argument muss angegeben werden, wenn statt eines CAN Adapters eine Verbindung per Access Point Modus des E3 Gerätes hergestellt werden soll. In diesem Fall ist die entsprechende IP Adresse anzugeben, also bsw.

`-d 192.168.12.34`

Diese Option überschreibt die Angabe eines CAN Interfaces, wenn `-d` angegeben wurde, wird auf jeden Fall versucht, eine DoIP Verbindug herzustellen.

Das Gerät bedient nur eine DoIP-Verbindung gleichzeitig. Es darf also immer nur ein open3e-Prozess per DoIP darauf zugreifen. Bis Version 0.8.2 kam es deshalb mit einer `devices.json` zu Timeouts und „Broken pipe“ ([Issue #338](https://github.com/open3e/open3e/issues/338)), ab 0.9.0 teilen sich alle Steuergeräte eine Verbindung.

## Lesen & Schreiben per Kommandozeile
### -r | --read
Mit diesem Argument zeigt man Open3E an, dass Datenpunkte ausgelesen werden sollen. Hierzu wird die Nummer des Datenpunktes - der Data Identifier (DID) hinter dem -r angegeben. Soll die BusIdentification des Führungsgerätes gelesen werden, schreibt man 

`-r 256`

Es können mehrere zu lesende Datenpunkte mit Komma getrennt benannt werden. Möchte man ein paar DIDs auslesen, lautet die Angabe bsw.

`-r 257,258,259,260`

Soll von einem anderen als dem Führungsgerät (also von einer von der Default ECU Adresse abweichenden Adresse) gelesen werden, so muss diese Adresse per Punkt getrennt vorangestellt werden, bsw. 

`-r 0x68C.256` oder gleichbedeutend `-r 1676.256`

### -w | --write
Mit diesem Argument wird Open3e angewiesen, einen Wert auf einen Datenpunkt zu schreiben. Bislang (_edit:_ nicht mehr - siehe unten) müssen hierbei hexadezimale Raw-Werte verwendet werden, es muss also gleichzeitig die Option `-raw` gesetzt sein. Soll der DomesticHotWaterTemperatureSetpoint (DID 396) auf 47°C geschrieben werden, lautet das Kommandozeilenargument hierfür

`-raw -w 396=D601`

Der DID 396 ist ein 16bit Integer Wert in 1/10°C (scale=10): 47,0°C -> 470 -> 0x01D6 
Das Ganze ist dann auch noch lsb..msb, also muss der Wert D601 geschrieben werden.

Noch komplizierter wird es bei komplexen Datenpunkten, also bei DIDs, die mehr als nur einen Wert beinhalten. Hier muss zunächst der Wert ausgelesen werden, dann die zu ändernden Bytes angepasst und der geänderte Wert dann komplett geschrieben werden.

DID 2855, MixerOneCircuitFrostProtectionConfiguration, enthält zunächst ein Byte (wahrscheinlich ein Modus) und dahinter die Temperaturgrenze zur Pumpenansteuerung, die wieder wie oben aufgebaut ist, als 1/10°C 2-Byte Int Wert. Per Default steht die Grenze auf +3°C, man wird also wahrscheinlich 011E00 auslesen.
 
-9.0°C -> -90 -> 0xFFA6 -> A6FF lsb..msb

Das erste Byte wird unverändert übernommen, damit ergibt sich dann das Kommando zum Schreiben der Frostschutzgrenze auf -9°C

`-raw -w 2855=01A6FF`

Soll auf eine andere als die Default-ECU Adresse geschrieben werden, so muss diese durch Punkt getrennt dem DID vorangestellt werden:

`-raw -w 0x6A1.927=02`

Es kann immer nur ein Datenpunkt pro Aufruf geschrieben werden. Schreiben kann nicht zusammen mit einer anderen Funktion (Lesen, MQTT Listen) verwendet werden.

Bei vielen Datentypen ist inzwischen auch das Schreiben von 'Klarwerten' implementiert, also

`-w 0x6A1.927=2` oder `-w 0x680.2855.1=-9.0` 

Gegebenfalls mal in die codecs.py schauen.

### komplexe Adressierung

Wenn eine andere als die Default ECU Adresse angesprochen werden soll, so muss diese, wie oben bereits erwähnt, mittels eines Punktes getrennt dem DID vorangestellt werden. Hexadezimale und dezimale Schreibweise der ECU Adresse ist möglich

`0x68C.256` oder gleichbedeutend `1676.256`

Es kann auch eine Liste von DIDs von einer (non-default) ECU Adresse gelesen werden:

`-r 0x68C.[257,259,261]`

Die komplexen Adressierungen können auch kombiniert werden:

`-r 256,257,396,0x68C.[257,259,261],1697.327`
 
Seit einer Weile können auch die einzelnen 'Untereinträge' von komplexen DIDs adressiert werden. Dafür wird der Index des Untereintrags (erster Untereintrag hat den Index 0) per Punkt getrennt an den DID angehängt. Um eine Verwechselung mit ECU.DID zu vermeiden muss dabei immer(!) auch die ECU Adresse mit spezifiziert werden: `ECU.DID.SubIdx`

`-r 0x680.274.0` liest den Untereintrag _Actual_ des Datenpunktes `OutsideTemperatureSensor` auf der ECU _0x680_.

Es besteht inzwischen auch die Möglichkeit, DID und Subs in Klartext zu spezifizieren:

`-r 0x680.OutsideTemperatureSensor.Actual`

Die Adressierung von Untereinträgen ist auch in Verbindung mit `write` Requests möglich, was eine erhebliche Steigerung des Komforts in Zusammenhang mit komplexen DIDs bedeutet.


## zyklisches Lesen per Kommandozeile
### -t | --timestep

Mit diesem Argument wird bewirkt, dass die in der Read List (`-r ...`) aufgeführten Datenpunkte zyklisch gelesen und ausgegeben werden. Die Zykluszeit wird in Sekunden angegeben: 

`-r 268,269 -t 10`

Die Ausgabe erfolgt gewöhnlich in dem Konsolenfenster. Wenn die MQTT Option gesetzt ist, werden die Daten zum MQTT Empfänger gesendet. 

## Lesen aller Datenpunkte
### -a |--scanall

Das Setzen dieser Option bewirkt, dass alle Datenpunkte ausgelesen und ausgegeben werden. Hierbei wird anhand der zugrundeliegenden Datenpunktlisten vorgegangen. Diese sind in der Konfigurationsdatei (gewöhnlich devices.json) benannt, die `open3e_depictSystem` erstellt.  

## Raw Modus, Ausgabeformate, Verbose Information

Normalerweise, ohne einen der Optionen _-raw_ oder _-j_, wird für jeden Sensor im DID ein Blatt im MQTT-Baum erzeugt. z.B.
```
open3e/688_376_MassFlowSensor/Actual = 16.0
open3e/688_376_MassFlowSensor/Minimum = 0.0
open3e/688_376_MassFlowSensor/Maximum = 153.1
open3e/688_376_MassFlowSensor/Average = 13.7
open3e/688_376_MassFlowSensor/Error = 0
```
Wenn das DID nur einen Sensor hat, also nicht komplex oder ein Liste ist, wird auch nur ein Blatt erzeugt. z.B.
```
open3e/680_627_CentralHeatingOneCircuitName = Heizkreis 1
```

### -raw | --raw

Erzeugt nur ein Blatt mit dem hexadezimalen Inhalt des gesamten DIDs. z.B.
```
open3e/688_376_MassFlowSensor = 00000000fb05040000
```
### -j | --json

Erzeugt nur ein Blatt mit dem JSON-formatierten Inhalt des gesamten DIDs. z.B.
```
open3e/688_376_MassFlowSensor =  {"Actual": 16.5, "Minimum": 0, "Maximum": 153.1, "Average": 15.4, "Error": 0}
```

### -J | --jsonout

Gibt die Ergebnisse eines Lesedurchgangs (`-r`) als eine JSON-Liste auf stdout aus, ein Eintrag pro Datenpunkt. Das ist praktisch für Skripte, z. B. mit `jq`. Mit `-t` kommt pro Durchgang eine Zeile (JSON Lines). Gilt nur für die Ausgabe auf dem Terminal, mit `-m` gehen die Werte wie gewohnt an den MQTT-Broker. z.B.
```
open3e -c can0 -r 268,269 -J
[{"ecu": "0x680", "did": 268, "id": "FlowTemperatureSensor", "value": {"Actual": 39.6, "Minimum": 19.3, "Maximum": 63.4, "Average": 38.2, "SensorStatus": {"ID": 0, "Text": "no_error"}}}, {"ecu": "0x680", "did": 269, "id": "ERR/0x680.269", "value": "Device rejected this read access. ..."}]
```
Ein fehlgeschlagener Lesezugriff ist ebenfalls ein Eintrag, mit `"id": "ERR/<ecu>.<did>"` und dem Fehlertext als Wert. Hinweise (z. B. fehlende `devices.json`) gehen nach stderr, stdout enthält also nur JSON. Verfügbar ab Version 0.8.0.

### -v | --verbose

Erweitert die Ausgabe auf dem Terminal, verändert aber nicht den an den MQTT-Broker gesendeten Inhalt. 

## MQTT Verbindung und Darstellung
### -m | --mqtt
Die Angabe dieses Arguments bewirkt, dass die ausgelesenen Daten an einen MQTT Broker gesendet werden, so dass sie von dort aus bsw. in eine Hausautomatisierung weiterverteilt werden. Es wird durch Doppelpunkte getrennt die IP Adresse des Brokers, der Port für MQTT und der MQTT Topic angegeben. Der Topic ist frei definierbar.

`-m 192.168.0.1:1883:open3e`

### -muser | -- mqttuser
Wenn beim MQTT Broker eine Benutzer/rechte/verwaltung aktiviert ist, wird mit diesem Argument Benutzername und Passwort für die Verbindung mit dem Broker angegeben

`-muser ichuser:meinpasswrd` 

### -mfstr | --mqttformatstring
Mit dieser Option wird das Format spezifiziert, wie die Identifikation der Informationen für den MQTT Broker dargestellt wird.
`-mfstr {ecuAddr:03X}_{device}_{didNumber:04d}_{didName}`
bewirkt die Darstellung
- 680_0x680_0256_BusIdentification

Die Sachen hinter dem Doppelpunkt sind Python Formatierungsoptionen für Zahlen. 'X' für hexadezimal, 'd' für dezimale Ganzzahl, '0' für Auffüllen mit führenden Nullen, die Zahl dahinter für die Anzahl Ziffern.

Das 'device' kann in der devices.json auch umbenannt werden, in dem dort der hex Ausdruck vor dem Doppelpunkt und der geschweiften Klammer geändert wird. Wird bsw. `"0x680": {` geändert in `"VitoCal": {`, dann erscheint in der MQTT App
- 680_VitoCal_0256_BusIdentification

Es können natürlich auch Angaben ausgelassen werden, bsw.
`-mfstr {device}_{didName}`
ergibt die Ausgabe
- VitoCal_BusIdentification

### -mcid | --mqttclientid
Optional kann die MQTT Client-ID festgelegt werden, mit der sich Open3E beim MQTT-Broker anmeldet. Als Default verwendet Open3E die ID "Open3E_xxxxxx", wobei "xxxxxx" jeweils durch den aktuellen Linux Timestamp ersetzt wird. Dadurch ist es möglich, mehrere Open3E-Tasks parallel zu nutzen, denn jede Task meldet sich mit einer anderen Client-ID an.

`-mcid Meine-Open3E-Client-ID`

## MQTT Listener Modus
### -l | --listen
Diese Information bewirkt, dass open3e auf Kommandos lauscht, die ihm per MQTT Broker zukommengelassen werden. Damit kann man aus der MQTT App / Hausautomatisierung heraus die Viessmann Geräte auslesen und auch steuern (genauer gesagt Werte von Datenpunkten lesen und schreiben). Hinter dem --listen Argument wird der dafür abonierte Topic angegeben. Der Topic ist frei definierbar.

`-l open3e/cmnd`

[Beispiele](https://github.com/open3e/open3e/tree/develop#listener-mode) für entsprechende MQTT json Strings (Kommandos) finden sich im Readme von open3e.

## ECU (Electronic Control Unit - Steuergerät)
Ein Viessmann One-Base (E3 Generation) System umfasst gewöhnlich mehrere ECUs. Die folgenden Parameter dienen dazu, Open3E Informationen zu dem System an die Hand zu geben. 

Grundsätzlich ist es nicht notwendig, auch nur einen der folgenden Parameter anzugeben. In diesem Fall arbeitet Open3E mit dem kompletten Informationssatz aus Open3Edatapoints.py primär auf die Adresse der MCU (Main Control Unit - Führungsgerät) 0x680. In diesem Fall ist von einem `--scanall` abzusehen, weil im Zuge eins Solchen früher oder später versucht wird, einen Datenpunkt auszulesen, der bei der angesprochenen ECU nicht existiert. Gewöhnlich steigt Open3E dann mit der Fehlermeldung 'Conditions not correct - 22h' aus.
 
### -dev | --device (entfernt in 0.10.0)
Die Option `-dev` wurde mit Version 0.10.0 entfernt, ebenso die Gerätelisten Open3EdatapointsVcal.py, …Vdens.py, …Vair.py und …Vx3.py ([Issue #433](https://github.com/open3e/open3e/issues/433)). Stattdessen einmal `open3e_depictSystem` ausführen, open3e verwendet die erzeugte devices.json dann automatisch. Eine vorhandene devices.json funktioniert unverändert weiter. Wird open3e noch mit `-dev` aufgerufen, bricht es mit einem Hinweis ab.

### -tx | --ecuaddr
`-tx 68c` bewirkt, dass die Default ECU Adresse statt der MCU Adresse 680h auf die Adresse 68Ch geändert wird. 

### -cnfg | --config
`cnfg devices.json` bewirkt, dass die Informationen über die Struktur der Anlage der angegebenen Datei im json Format entnommen wird. `cnfg dev` ist Kurzform von `cnfg devices.json`, jede andere Datei muss explizit benannt werden und im entsprechenden json Format vorliegen. 

### Die Konfigurationsdatei
Die Datei sieht bsw. so aus:
```
{
  "0x680": {
    "tx": "0x680",
    "dpList": "Open3Edatapoints_680.py",
    "prop": "HPMUMASTER"
  },
  "0x684": {
    "tx": "0x684",
    "dpList": "Open3Edatapoints_684.py",
    "prop": "HMI"
  },
  "0x68c": {
    "tx": "0x68c",
    "dpList": "Open3Edatapoints_68c.py",
    "prop": "VCMU"
  },
  "0x6c3": {
    "tx": "0x6c3",
    "dpList": "Open3Edatapoints_6c3.py",
    "prop": "BACKENDGATEWAY"
  },
  "0x6c5": {
    "tx": "0x6c5",
    "dpList": "Open3Edatapoints_6c5.py",
    "prop": "BACKENDGATEWAY"
  },
  "0x6cf": {
    "tx": "0x6cf",
    "dpList": "Open3Edatapoints_6cf.py",
    "prop": "EHCU"
  }
}
```
* mit "tx" wird die ECU Adresse angegeben
* mit "dpList" wird das zugehörige Datapoint-Overlay angegeben
* bei "prop" steht die mit der Bus Identification ausgelesene Property der ECU

Der 'Main Topic' (`"0x680": { ...`) ist per Default die Adresse der ECU. Er kann auch umbenannt werden bsw. in `"VitoCal": { ...`. Dann taucht bei MQTT unter `{device}` 'VitoCal' auf, und bei komplexer Adressierung kann man dann auch `-r VitoCal.256` benutzen.

Den Namen der dpList kann man auch sprechend gestalten, das muss dann aber in der json Datei wie mit der Overlay Liste gleichermassen geschehen.


## Bus-Guard
Der Bus-Guard beobachtet den CAN-Bus und hält open3e an, solange ein anderer Teilnehmer ein Steuergerät programmiert. Details auf der Seite [Interner CAN-Bus](037-Interner-CAN-Bus-‐-Hinweise-und-Mitschnitte#bus-guard-ab-version-080). Die Optionen gibt es ab Version 0.8.0.

### --busguard on|off
Schaltet den Bus-Guard ein (Standard) oder aus. Gilt auch für `open3e_depictSystem`, `open3e_depictSysDev` und `open3e_topology`. Bei DoIP gibt es keinen Bus-Guard.

### --guard-hold MIN
Minuten ohne Senden nach dem letzten kritischen Frame, Standard 10. Gilt auch für `open3e_depictSystem` und `open3e_depictSysDev`.

### --guard-dir DIR
Verzeichnis der Statusdatei, über die sich open3e-Prozesse eine Sperre teilen. Standard ist der Wert der Umgebungsvariable `OPEN3E_BUSGUARD_DIR`, sonst `/tmp`. Gilt für alle Tools.

### --guard-release
Hebt eine laufende Sperre auf, z. B. wenn die Inbetriebnahme abgeschlossen ist. Ein neuer kritischer Frame startet die nächste Sperre.

`open3e --guard-release`

### --guard-observe S
Nur `open3e_depictSystem` (Standard 10 s), `open3e_depictSysDev` (10 s) und `open3e_topology` (2 s): Sekunden, die der Bus vor dem ersten Senden beobachtet wird.

## Kommandozeilen-Parameter in Datei 
### @argsfile

# Kommandozeilen-Argumente von Open3E_depictSystem.py
## Kommunikations-Schnittstelle
### -c | --can ,  -d | --doip
Die Funktion der Kommandozeilen-Argumente zur Bestimmung der Kommunikations-Schnittstelle ist identisch mit der beim Open3EClient.

## Schreiben der Snapshot Daten-Dateien 
### -s | --simul
Durch das Setzen dieser Option wird das Schreiben der sowieso ausgelesenen Daten in die Dateien virtdata_6yz.txt aktiviert. Diese Dateien ermöglichen, die [virtualE3](https://github.com/philippoo66/vitualE3) mit einem realen Datensatz (Snapshot) zu erfüllen. Dies ist zu unterschiedlichen Simulations- und weiteren Zwecken der Erkenntnisgewinnung nützlich.

**Wer das Entwickeln von Open3E unterstützen möchte, setzt diesen Schalter und sendet den gesamten Datensatz**, bestehend aus den Dateien _devices.json_, _Open3Edatapoints_6**.py_ und _virtdata_6**.txt_ sowie einer kurzen Beschreibung des Systems (verbaute Komponenten, Busverbindungen), an die Entwickler. Bitte schickt die Dateien **an _open3e/at/web.de_**

**ACHTUNG**: Ladet die Dateien, speziell die virtdata_*.txt NICHT irgendwo öffentlich zugänglich hoch, da die Dateien ggf. Angaben wie Seriennummern, SSIDs und weitere persönliche oder der DSGVO unterliegende Daten enthalten/können. 

Das Setzen des Schalters erfolgt durch einfaches Aufführen in der Kommandozeile.

`python3 Open3E_depictSystem.py -s`

Wir, das Entwicklerteam, versichern die absolut vertrauliche Behandlung Euer Daten. Wer die Daten(inhalte) nicht teilen möchte, lässt die _virtdata_6**.txt_ weg und schickt uns nur die _devices.json_ und die _Open3Edatapoints_6**.py_. 
Danke!
Phil