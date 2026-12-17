
# Raspberry aufsetzen
Im Internet gibt es genug Anleitungen ein Raspberry aufzusetzen. Diese ist sicher sehr umfangreich: https://www.raspberrypi.com/documentation/computers/getting-started.html

Empfehlung (persönlicher Geschmack):
- Mit Raspberry Pi Imager SD-Karte erstellen
- Lite OS (ohne Desktop)
- Alle Einstellungen am Raspberry Pi Imager vornehmen
  - Wifi Netzwerk / Password
  - Sprache / Zeitzone
  - Hostname
  - SSH aktivieren
  - alternativen User (nicht Pi)

Im Prinzip kann, wenn alles aufgesetzt ist und der Pi nur noch von CAN auf MQTT umsetzt die SD Karte auf "nur lesen" gesetzt werden. 
https://www.hamspirit.de/10871/raspberry-pi-mit-read-only-filesystem-optimieren-ideal-fuer-den-portablen-einsatz/

# Open3E installieren
Mit der folgenden Beschreibung wird Open3E auf einem Pi im Verzeichnis `/home/pi/open3e` in einer virtuellen Python-Umgebung installiert (verwendet wurde Python 3.12). Dabei wird angenommen, dass der User `pi` ist.

### Python virtualenv installieren
Dieser Schritt ist nur notwendig, wenn virtualenv auf dem System noch nicht installiert wurde.
```
sudo apt install python3-virtualenv
```

### Verzeichnis für Open3E Nutzerdaten erstellen und zum Arbeitsverzeichnis machen
```
mkdir ~/open3e && cd ~/open3e
```

### Virtuelle Umgebung erstellen und aktivieren
```
python3 -m venv .venv && source .venv/bin/activate
```
### Open3E installieren (siehe auch [Readme](https://github.com/open3e/open3e#readme))
```
pip install git+https://github.com/open3e/open3e.git
```
Mit diesem Schritt wurde Open3E im Verzeichnis `/home/pi/open3e/.venv/lib/python3.12/site-packages/open3e` installiert, einschließlich aller notwendigen Bibliotheken. Um die Befehle, z.B. `open3e` nutzen zu können, muss die virtuelle Umgebung aktiv sein. Meldet man sich neu am System an, ist dazu folgendes Kommando notwendig: `cd ~/open3e && source .venv/bin/activate`. Ist die virtuelle Umgebung aktiv, erscheint am Beginn des Terminal-Prompts der Text `(.venv)`.
Möchte man die virtuelle Umgebung verlassen, geht das ganz einfach mit `deactivate`.

### Open3E aktualisieren
Die Entwicklung schreitet stetig voran. Ein Update auf die neuste Version kann einfach durchführt werden:
```
pip install --upgrade git+https://github.com/open3e/open3e.git
```
wenn auf den Stand im develop branch upgedatet werden soll
```
pip install --upgrade git+https://github.com/open3e/open3e.git@develop
```
um garantiert upzudaten auch wenn die Versionsnummer gleich geblieben ist (geht natürlich auch ohne _@develop_ um aus main upzudaten)
```
pip install --upgrade --force-reinstall --no-cache-dir git+https://github.com/open3e/open3e.git@develop
```

### Open3E nutzen
Wenn der CAN-Adapter aufgesetzt wurde (siehe [hier](https://github.com/open3e/open3e/wiki/020-Inbetriebnahme-CAN-Adapter-am-Raspberry)), kann nun bereits mit Open3E gearbeitet werden. Eine Übersicht der Befehle erhält man mit
```
open3e --help
```
Steht der CAN-Adapter als `can0` zu Verfügung (ansonsten per Option `-c` übergeben), sollte folgender Befehl funktionieren und Datenpunkt 256 vom Viessmann-Hauptgerät auf Adresse 0x680 lesen:
```
open3e -r 256 -v
```
Bei einem Adapter mit slcan-Firmware (ab Version 0.9.0) gibt man stattdessen die serielle Schnittstelle an. Dafür muss zusätzlich `pyserial` installiert sein, siehe [hier](https://github.com/open3e/open3e/wiki/020-Inbetriebnahme-CAN-Adapter-am-Raspberry#adapter-mit-slcan-firmware):
```
pip install pyserial
open3e -c /dev/ttyACM0 -r 256 -v
```
Eine ausführliche Beschreibung der Befehle und Parameter gibt es [hier](https://github.com/open3e/open3e/wiki/032-Command-Line-Arguments).

Um das volle Potenzial von Open3E zu nutzen, sollte aber zunächst ein Scan des Systems durchgeführt werden.

# Scannen der Systems

Das Tool `open3e_depictSystem` scannt das System und erstellt die Konfigurationsdatei `devices.json` sowie die Dateien `Open3Edatapoints_xyz.py`. `open3e` kann dann mit der Kommandozeilenoption `-cnfg devices.json` ausgeführt werden.
**Damit das funktioniert und die Dateien im richtigen Verzeichnis gespeichert werden, muss die in den vorigen Schritten angelegte virtuelle Umgebung aktiv sein und das Arbeitsverzeichnis stimmen:**
```
cd ~/open3e && source .venv/bin/activate
```
Nun kann der Scan gestartet werden:
```
open3e_depictSystem -c can0 -s
```

Der Scan ist sehr zeitaufwendig und kann viele Minuten in Anspruch nehmen.

# Kommandozeilenargumente per File übergeben
Die Kommandozeilenargumente können nun in einer Datei abgelegt werden und mit `@FILENAME` an Open3E übergeben werden. Ein Template mit Namen _args_ ist auf Github verfügbar, drin steht

<img width="409" height="230" alt="grafik" src="https://github.com/user-attachments/assets/2bec5e83-7ae6-4b64-8274-efa1fa837bc0" /><br>

Das sollte in vielen Fällen passen, ansonsten einfach entsprechend bearbeiten. 

Der Aufruf von open3e erfolgt dann einfach mit
```
open3e @args
```
Dabei steht die _args_ Datei dann im Arbeitsverzeichnis, also in dem Verzeichnis, in dem der Aufruf von open3e erfolgt. Steht die _args_ Datei irgendwoanders, muss der kompette Pfad übergeben werden. 

Weitere Argumente wie `-r 256` können zusätzlich angegeben werden (also `open3e @args -r 256`) oder im args File ergänzt werden.

Hier noch eine umfangreichere Konfigurationsdatei:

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

**Wichtig!** Am Ende der letzten Zeile darf kein Zeilenumbruch stehen, da ansonsten der Interpreter die leere Zeile am Ende anmäkelt.

# Mehrere unabhängige Geräte mit open3E betreiben
Werden mehrere Geräte unabhängig voneinander genutzt, z.B. eine Vitocal und Vitoair, die nicht per CAN vernetzt sind, können beide Geräte über jeweils einen eigenen USB2CAN-Adapter mit open3E betrieben werden. Es ist dabei nur **eine** Installation von open3e notwendig. Wurde die Installation durchgeführt wie oben beschrieben, geht man so vor:
* 2 Unterverzeichnisse anlegen: `mkdir ~/open3e/device0 && mkdir ~/open3e/device1`
* venv aktivieren: `source ~/open3e/.venv/bin/activate`
* Scan für die Device 0 (z.B. Vitocal) ausführen: `cd ~/open3e/device0 && open3e_depictSystem -c can0 -s`
* Scan für die Device 1 (z.B. Vitoair) ausführen: `cd ~/open3e/device1 && open3e_depictSystem -c can1 -s`
* Die beiden Scans können auch parallel in zwei Terminalfenstern laufen
* Nach erfolgreichen Scans nutzt man open3e im jeweiligen Verzeichnis wie oben beschrieben. Für Device 0 also beispielsweise mit
  * `cd ~/open3e/device0 && source ~/open3e/.venv/bin/activate`
  * `open3e --can can0 -cnfg devices.json --verbose --mqtt <ip>:1883:open3e/device0 -mfstr {ecuAddr:03X}/{didNumber:04d}_{didName}  --listen open3e/device0`
* Für jedes Device muss ggf. ein eigener Service eingerichtet werden, siehe nächster Abschnitt.
* Wichtig ist auch, die korrekte Zuordnung der beiden USB2CAN-Adapter sicherzustellen. Das kann per udev erfolgen, siehe [hier](https://github.com/open3e/open3e/blob/master/bestPractices/USB%20Adapter%20and%20udev.md).
* Weitere Infos gibt es [hier](https://github.com/open3e/open3e/discussions/223#discussioncomment-12705987). 

# Open3E als Service einrichten und bei Systemstart automatisch starten
### Service `open3e.service` anlegen, passend zur bisher beschriebenen Installation in einer virtuellen Umgebung:
```
sudo nano /lib/systemd/system/open3e.service
```

Folgenden Text in die Datei einfügen und diese speichern (<STRG>-O und <STRG>-X).
```
[Unit]
Description=Open3e Service Script
After=multi-user.target

[Service]
Type=simple
ExecStartPre=/bin/sleep 5
Restart=on-failure
User=pi
ExecStart=/bin/bash -c 'cd /home/pi/open3e && /home/pi/open3e/.venv/bin/open3e @args'

[Install]
WantedBy=multi-user.target
```
Auf anderen Systemen ggf. **User und Pfade anpassen**.
Es wurde eine Wartezeit von 5 Sekunden vor dem Start von open3e festgelegt (`ExecStartPre=/bin/sleep 5`). Dies sollte ausreichen, um alle Komponenten zu starten, insbesondere den CAN-Adapter. Ggf. diese Wartezeit verlängern.
Sämtliche Kommandozeilenargumente müssen in der Datei `/home/pi/open3e/args` gespeichert sein, siehe oben.

### Berechtigung anpassen
```
sudo chmod 644 /lib/systemd/system/open3e.service
```

### Reload durchführen und den Service aktivieren
```
sudo systemctl daemon-reload
sudo systemctl enable open3e.service
```

Nun kann der Status abgefragt werden
```
systemctl status open3e.service
```

Beim Systemstart sollte nun open3e automatisch gestartet werden. Bei Abbrüchen von Open3E, z.B. wegen Timeout auf dem CAN-Bus, erfolgt ein automatischer Neustart.

### Service manuell starten
```
sudo systemctl start open3e.service
```

### Weitere Kommandos die hilfreich sein können
```
# start a service
sudo systemctl start open3e.service
sudo systemctl start open3e

# stop a service
sudo systemctl stop application.service

# restart a service
sudo systemctl restart open3e.service

# reload a service
sudo systemctl reload open3e.service

# enable a service
sudo systemctl enable open3e.service

# disable a service
sudo systemctl disable open3e.service

# get the status log of a service
systemctl status open3e.service

# get journal
sudo journalctl -u open3e

# recent 100 entries
sudo journalctl -u open3e -n 100

# of last hour
sudo journalctl -u open3e --since "1 hours ago"
```




# Run open3e as service on Alpine Linux 

This is a high level description with assumption that you already know few things.   
Pic below should answer the questions "why should I run Open3E on Alpine Linux?"

<img width="542" height="276" alt="alpine_o3e" src="https://github.com/user-attachments/assets/c981f25e-fe63-4021-a160-232a8cca2824" />  

## Alpine Linux (lxc) 
I use Alpine lxc "on" Proxmox. In case of "normal" Alpine proxmox/lxc CAN related steps can be omitted. 
The steps:
- create apline lxc (privileged)
- pass CAN adapter to LXC [same as here](https://community.viessmann.de/t5/Konnektivitaet/CAN-Bus-Home-Automation-E3-Generation-lokal-und-kostenlos/m-p/458557/highlight/true#M57543)      
       - open to edit lxc .conf file: `nano /etc/pve/nodes/_NODE_/lxc/_ID_.conf`       
       - add these lines at the end. Note that `can_at_host` is the name of CAN interface at the host. It's very likely that at your system you have it as `can0`. I have multiple CAN interfaces in my system (Victron mk3, JKBMS, o3e) so need to be a bit generic here. Also note that `net.1` might be already occupied in your lxc and you need `net.2`. However in this case for sure you certainly know what is needed.     
```bash
              lxc.net.1.type: phys
              lxc.net.1.link: can_at_host
              lxc.net.1.flags: up
              lxc.net.1.name: can0 
```
- make auto-config/start for CAN interface. in my case `lxc.net.1.flags: up` takes care about it. The part of the process at the host is well described at open3e.
- install open3e 



## The script  
I use open3e in listener mode and communicate with it via mqqt (from Node-Red..). So please adapt the script to your needs. Also you might want to modify script location and relevant paths in it. I just put it under `root`. 

create script: 
```bash
nano ./my_o3e_service.sh        
```

with content:
```bash
#!/bin/sh

echo "$(date): enter my_o3e_service script" >> /var/log/my-o3e-service.log

cd /root/open3e 
/root/open3e/.venv/bin/open3e \
       --listen green_home/wp/open3e/cmd \
       --json \
       --mqtt mqtt-green:1883:green_home/wp/state \
       --mqttuser green_mqtt:greenmqtt \
       --mqttformatstring "{ecuAddr:03X}.{didNumber:04d}_{didName}"

echo "$(date):  exit open3e" >> /var/log/my-o3e-service.log
```

and make it executable:
```bash
chmod +x ./my_o3e_service.sh        
```
You might want to run the script now to make sure it does exactly what you need/want. 

## The service 
Below is the adaptation of this tutorial: [Managing System Services in Alpine Linux: Simple Guide](https://krython.com/post/managing-system-services-in-alpine-linux/)  
 

create service file: 
```bash
nano /etc/init.d/my-o3e-service
```

with content: 
```bash
#!/sbin/openrc-run

name="my-o3e-service"
description="My custom service to run open3e"
command="/root/my_o3e_service.sh"
pidfile="/var/run/my-o3e-service.pid"
command_background="yes"

depend() {
    need net
    after networking
}
```

make it executable:  
```bash
chmod +x /etc/init.d/my-o3e-service
```

To test it just run: 
```bash
rc-service my-o3e-service start
rc-service my-o3e-service status
```

And to add the service to the `default` runlevel so it starts on boot:
```bash
rc-update add my-o3e-service default
```

The end.



 

