
# Raspberry aufsetzen
Im Internet gibt es genug Anleitungen ein Raspberry aufzusetzen. Diese ist sicher sehr Umfangreich: https://www.raspberrypi.com/documentation/computers/getting-started.html

Empfehlung (persönlicher Geschmack):
- Mit Raspberry Pi Imager SD-Karte erstellen
- Lite OS (ohne Desktop)
- Alle Einstellungen am Raspberry Pi Imager vornehmen
  - Wifi Netzwerk / Password
  - Sprache / Zeitzone
  - Hostname
  - SSH aktiviren
  - alternativen User (nicht Pi)

Im prinzip kann, wenn alles aufgesetzt ist und der Pi nur noch von CAN auf MQTT umsetzt die SD Karte auf "nur lesen" gesetzt werden. 
https://www.hamspirit.de/10871/raspberry-pi-mit-read-only-filesystem-optimieren-ideal-fuer-den-portablen-einsatz/




# Open3E Installieren
Anweisungen auf der Startseite folgen:
- readme.md

## Open3e von Gibhub updaten
Die Entwicklung schreitet stetig vorran. Wie kann ich die aktuellsten Daten von GitHub laden.

ToDo

# Scannen der Systems

Das Tool _Open3E_depictSytem.py_ scannt das System ab und erstellt die Konfigurationsdatei devices.json sowie die datapoints_Xy.py. Open3Eclient dann mit der Kommandozeilenoption `-cnfg devices.json` ausführen

Der Ablauf von

```
python3 Open3E_depictSystem.py
```

ist sehr zeitaufwendig, dies kann einige Minuten in Anspruch nehmen.

# Args per File übergeben

ihr könnt jetzt die Kommandozeilenargumente in eine Datei schreiben und die einfach mit '@FILENAME' aufrufen. Ein Template mit Namen args ist auch beigefügt, drin steht

![HerrP_0-1700582677300](https://github.com/TheSmartGerman/open3e/assets/9676982/dbc5339f-a4a7-4724-b4ab-4d9330ba2034)

Sollte in vielen Fällen passen, ansonsten einfach entsprechend bearbeiten. Der Aufruf von open3e erfolgt dann einfach mit

```
python3 Open3Eclient.py @args
```
ihr könnt auch noch Argumente wie -r 256 und so dahinter schreiben und natürlich auch im args File ergänzen.

Hier noch eine Umfangreichere Konfig:

```
--can
can0
--read
268,269,271,274,284,318,320,321,322,324,325,355,381,389,391,396,1043,1769,1771,1772,1775,1776,2333,2334,2346,2351,2487,2488,2496,2735,3016
--timestep
30
--mqtt
192.168.178.100:1883:open3e/vitocal250
--mqttformatstring
{device}_{ecuAddr:03X}_{didNumber:04d}_{didName}
--mqttuser
mqttusr:mqttpw
--listen
open3e/cmnd
--config
devices.json

```

Die Angabe des Gerätes kann entweder direkt übergeben werden:

```
--dev
vcal
```

oder über die *.json

```
--config
devices.json
```

## MQTT mit Username/Password

Falls Du MQTT mit Username und Passwort verwendest, musst Du diese Angaben in einer Option zusammenfassen, siehe Readme:

`-muser MQTTUSER:PASSW`

## Hinweise
- seitdem es depictSystem gibt, sollte eigentlich überhaupt nicht mehr mit -dev irgwas gearbeitet werden, sondern nur noch mit -cnfg devices.json (oder kurz -cnfg dev geht auch).

 

Die datapointsVdens, Vcal, VX3, ... sind nicht mehr auf Stand (oder auf einem ganz bestimmten) und passen in vielen Fällen nicht zur Anlage. 

# Script bei Systemstart automatisch starten

Hier verwendet _systemd_ letztlich hat [diese Anleitung](https://www.codementor.io/@ufuksfk/how-to-run-a-python-script-in-linux-with-systemd-1nh2x3hi0e) zum Erfolg geführt -> Script im Verzeichnis ausführen. Mit dem Ausführen des Python Scripts in _/usr/bin/python_ mit dem Übergabeparamter @args war nicht möglich. Vermutlich muss das "args" File auch kopiert werden. Daher die folgende Lösung:

Erst einmal einen Service anlegen, hier passend open3e benannt:

```
sudo nano /lib/systemd/system/open3e.service
```

Script anlegen, Achtung auf User anpassen

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/aa8b0be0-7138-43ce-b115-cdff0746b5f8)

```shell
[Unit]
Description=Open3e Service Script
After=multi-user.target

[Service]
Type=simple
ExecStartPre=/bin/sleep 30
Restart=on-failure
User=your-user-name
ExecStart=/bin/bash -c 'cd /home/your-user-name/open3e/ && python Open3Eclient.py @args'

[Install]
WantedBy=multi-user.target
```
Laut Anleitung die Berechtigung anpssen:

```
sudo chmod 644 /lib/systemd/system/open3e.service
```

Nun einen Reload durchführen und den Service aktivieren:

```
sudo systemctl daemon-reload
sudo systemctl enable open3e.service
```

Nun kann der Status abgefragt werden:

```
systemctl status open3e.service
```

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/7c56cfd9-6502-4c5e-8ddc-33bed0f301a5)

Weitere Kommandos die hilfreich sein können:
```
# start a service
sudo systemctl start application.service
sudo systemctl start application

# stop a service
sudo systemctl stop application.service

# restart a service
sudo systemctl restart application.service

# reload a service
sudo systemctl reload application.service

# enable a service
sudo systemctl enable application.service

# disable a service
sudo systemctl disable application.service

# get the status log of a service
systemctl status application.service
```

Sollte sowohl der CAN und open3e eingerichtet worden sein, kann testweise ein Neustart erfolgen. Wenn alles erfolgreich war, sollte das CAN-Interface aktiv sein und open3e "aktive (running)"

## systemd und Virtual Environment

siehe hierzu auch den Beitrag [Virtual Environment](https://github.com/open3e/open3e/issues/98) von @fabian727 

## Fehlerbehebung





 