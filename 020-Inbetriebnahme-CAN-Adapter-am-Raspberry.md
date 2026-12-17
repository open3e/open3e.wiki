# USB-CAN Adapter
## USB2CAN Adapter von INNO-Maker
Der USB2CAN Adapter von INNO Maker ist z.B. bei Amazon zu bekommen:

[USB auf CAN Modul ohne Gehäuse](https://www.amazon.de/dp/B07Q812QK8?ref=ppx_yo2ov_dt_b_product_details&th=1)

[USB auf CAN Kabel mit Gehäuse](https://www.amazon.de/dp/B09K3LL93Q?ref=ppx_yo2ov_dt_b_product_details&th=1)

[USB auf CAN Box mit Gehäuse und 2 Kanälen](https://www.amazon.de/dp/B09FLQM7QH/ref=twister_B095BRJ3KD?_encoding=UTF8&psc=1)

![HerrP_0-1692178527286](https://github.com/TheSmartGerman/open3e/assets/9676982/ee04bbb2-9002-495f-b95f-0a06d6fda793)

Dieser wird auch gleich mit einem passenden DSUB-9 Adapter geliefert.

![grafik](https://github.com/open3e/open3e/assets/56207383/ebff36d5-7e8a-4119-af2a-5837987ce8c7)

Eine Treiberinstallation ist i.d.R. nicht notwendig.

### Handbücher zum CAN2USB-Adapter
Hier noch einige Referenzen zum USB2CAN-Adapter, hier wird auch die Inbetriebnahme / Testen etc. beschrieben.
- https://github.com/INNO-MAKER/usb2can
- https://docs.rs-online.com/5b40/A700000008257389.pdf

### Gehäuse für USB2CAN Adapter
Noch zu prüfen, aber es scheint ein 3D-Druck Gehäuse zu geben: 
- https://www.printables.com/de/model/535609-innomaker-usb2can-module-case
- https://www.printables.com/de/model/463413-usb2can-enclosure

## Weitere CAN-Adapter

Adapter wie der CANable gibt es mit zwei Arten von Firmware:
* **Candlelight:** Der Adapter erscheint unter Linux als `can0` und wird wie unten beschrieben eingerichtet.
* **slcan** (CAN over serial link), beim CANable oft ab Werk: Der Adapter erscheint als serielle Schnittstelle, z. B. `/dev/ttyACM0`. open3e kann ihn ab Version 0.9.0 direkt nutzen, siehe [Adapter mit slcan-Firmware](#adapter-mit-slcan-firmware). Ältere Versionen brauchen Candlelight.

Wer die Wahl hat, nimmt unter Linux besser Candlelight: `can0` können mehrere Programme gleichzeitig nutzen, einen slcan-Adapter nur ein Programm.

Ein weiterer USB-CAN-Adapter ohne Serielle Schnittstelle und mit ~20€ relativ günstig. Die CAN-Leitung wird direkt am Adapter angeschlossen. Funktioniert mit Open3e und Vitocal 250. Der ist allerdings ohne galvanische Trennung.

[DSD TECH USB zu CAN Bus Adapter basierend auf Open Hardware Canable](https://www.amazon.de/dp/B0BQ5G3KLR)

![grafik](https://github.com/user-attachments/assets/a8ca6810-10ba-4fa3-a463-5f33728634af)

## Adapter mit slcan-Firmware
Ab Version 0.9.0 arbeitet open3e direkt mit der seriellen Schnittstelle des Adapters. `can0` muss dafür nicht eingerichtet werden, die Abschnitte zum CAN Interface weiter unten entfallen. Die Bitrate (250 kbit/s) stellt open3e selbst ein. Das funktioniert auch unter macOS und BSD. Windows ist vorgesehen, aber noch nicht getestet.

1. In der virtuellen Umgebung von open3e das Paket `pyserial` installieren:
   ```
   pip install pyserial
   ```
2. Schnittstelle suchen:
   ```
   ls -l /dev/serial/by-id/
   ```
   Der Name unter `/dev/serial/by-id/` bleibt immer gleich, `/dev/ttyACM0` kann sich mit mehreren USB-Geräten ändern. Unter Windows steht der COM-Port im Geräte-Manager.
3. Testen:
   ```
   open3e -c /dev/ttyACM0 -r 268 -v
   ```

**Gut zu wissen:**
* **Nur ein open3e-Prozess pro Adapter:** Ein zweiter bricht mit „in use by another process“ ab. Läuft open3e schon als Listener, schickt man weitere Anfragen per MQTT an ihn.
* **„Permission denied“:** Der Benutzer muss in der Gruppe `dialout` sein: `sudo usermod -aG dialout $USER`, danach neu anmelden.
* **Adapter ist belegt, obwohl open3e nicht läuft:** Andere Programme wie `slcand` dürfen den Adapter nicht gleichzeitig nutzen.

# CAN Interface auf Funktion prüfen
Der CAN Adapter sollte vom System automatisch erkannt werden mit `ls usb` können angeschlossene USB Geräte angezeigt werden. Ist dies der Fall sollte als weiters Interface _can0_ zur Verfügung stehen.

Mit ‘ifconfig -a’ kann geprüft werden ob Geräte ‘can0’ im System vorhanden ist

```
ifconfig -a
```

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/85b71286-ae36-4687-ae1b-b86ee69199ca)

Ist der CAN-Adapter nicht im System vorhanden, kann mit _dmesg_ geprüft werden, ob es eine entsprechende Fehlermeldung im System gibt. 

Man kann die Ausgabe auch auf _CAN_ Filtern:

```
dmesg | grep CAN
```

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/a86a92b4-4300-493b-9ace-872db29cbeae)

## CAN Interface initialisieren und starten
Damit das CAN Interface verwendet werden kann, muss es mit der richtigen Bitrate gestartet werden.

```bash
sudo ip link set can0 up type can bitrate 250000
```


## Tool zum CAN Testen installieren
Die Installation eines Tools, in diesem Fall _can-utils_ ist nicht zwingend notwendig. Kann aber bei der Fehlersuche helfen.

```
sudo apt-get install can-utils
```

Hiermit ist _candump_ verfügbar

## Tool CANDUMP mit Filter

```shell
$ candump can0,680:7FFFFF,690:7FFFFF
can0 680 [4] 03 22 01 0C
can0 690 [8] 10 0C 62 01 0C 1C 01 17
can0 680 [3] 30 00 00
can0 690 [8] 21 01 4E 02 1B 01 00 55
```


## CAN Status abfragen

```
ip -details link show can0
```

# CAN Interface automatisch starten
Damit das CAN-Interface nach jedem Neustart auch wieder verfügbar ist, muss dieses jeweils initialisiert werden. Persönlich gefällt mir die Varianten mit _systemd-networkd_ am besten.

Hier die gesamte Anleitung: https://www.pragmaticlinux.com/2021/07/automatically-bring-up-a-socketcan-interface-on-boot/ "NetworkManager versus systemd-networkd for managing SocketCAN network interfaces"

Hier die Kurzfassung:
systemd-networkd service aktivieren:

```
sudo systemctl start systemd-networkd
```

```
sudo systemctl enable systemd-networkd
```

Damit sollte der _systemd-networkd_ Service beim booten starten

Nun den das _SocketCAN_ Netzwerkinterface konfigurieren:

Mit _nano_ die 80-can.network Datei öffenen:

```
sudo nano /etc/systemd/network/80-can.network
```

Folgendes eintragen (für CAN0 und 250K):

```
[Match]
Name=can0

[CAN]
BitRate=250K
RestartSec=100ms
```
Datei speichern und beenden.

Achtung: Die Zeile "RestartSec=100ms" kann unter bestimmten Umständen Probleme verursachen. Ein Hinweis liefert `systemctl status systemd-networkd` : "can0: Failed to set CAN interface configurations: Device doesn't support restart from Bus Off. Operation not supported".

Achtung: Kein `ListenOnly=yes` eintragen, wenn der Adapter am Bus der einzige Partner des Geräts ist, z. B. am externen Bus einer Wärmepumpe ohne weitere Teilnehmer. Im listen-only-Modus quittiert der Adapter keine Botschaft. Das Gerät bekommt dann nie ein ACK und sendet denselben Frame ohne Ende erneut, in [Diskussion #422](https://github.com/open3e/open3e/discussions/422) etwa 3.000 Mal pro Sekunde. Im normalen Modus quittiert der Adapter nur und sendet selbst nichts, solange open3e keine Anfrage stellt. Siehe auch [Listen-only](https://github.com/open3e/open3e/wiki/037-Interner-CAN-Bus-%E2%80%90-Hinweise-und-Mitschnitte#listen-only-optional).

Nun den Dienst neu starten um die Anpassungen zu übernehmen:

```
sudo systemctl restart systemd-networkd
```

Püfen ob die CAN-Einstellungen passen, die Bitrate sollte nun auf 250000 stehen

```
ip -details -statistics link show can0
```

Sollte es Probleme geben, kann der Status wie folgt abgefragt werden:

```
sudo systemctl status systemd-networkd
```



# Geräteverbindung
## E380

Diese Anbindung ist bei einem isolierten, also Potential-freien CAN Interface nicht unbedingt empfehlenswert. Ein isolierter Adapter sollte tunlichst an ein Bezugs-Potential gebunden werden, damit die Signale nicht clipen. Bei CAN_HI/LO handelt es sich zwar um ein differentielles Signal, jedoch muss jeder Port bei üblichen Transceivern und ebenso bei dem ISO 1050 im Bereich -27..40V gegenüber CAN_GND liegen.

Es wird empfohlen, den Adapter mit einer 3-Draht-Verbindung an ein Viessmann One-Base Gerät anzuschliessen und nicht an den ohne erkennbaren Ground ausgeführten zugekauften Energiezähler.

Die Erfahrung hat allerdings gezeigt, dass in der Praxis eine 2-Draht Verbindung am Energiezähler häufig trotzdem funktioniert, da im Transceiver eine Beschaltung ist, die bei nicht allzu starken Störeinflüssen das Bezugspotential passend 'zurechtrückt'. Wichtig ist was `ip -details -statistics link show can0` ergibt, auch nach einer Weile Betrieb.

![grafig](https://github.com/open3e/open3e/assets/56207383/4dc1f542-c6b8-4a54-a371-ae508bf98502)

## Vitocharge VX3

![grafik](https://github.com/TheSmartGerman/open3e/assets/122479122/28fff713-9719-4f1c-a832-41b98864b39a)

```
CAN   d-Sub
 L  - Pin 2
GND - Pin 3
 H  - Pin 7
```

## Vitocal 250-A

Aus der "Montage- und Serviceanleitung für die Fachkraft" (6169469 DE 10/2021)

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/e8ef8f93-c79a-4af4-bdde-34efc9211fd1)

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/17abccaa-f390-4a72-bd4b-c8ebcbdac3af)

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/0510532b-5ab5-426f-aa1d-20c6505b0cf9)

In der "Montage- und Serviceanleitung für die Fachkraft" (6216437 DE 11/2024) ist bei Stecker 91 die Klemme 2 GND nicht mehr belegt.

## Vitocal 200-S One Base

Aus der "Montage- und Serviceanleitung" der Inneneinheit (Viessmann 6176424, Seite 55-56) und dem Verdrahtungsplan 6171680 (Blatt 1), nach Angaben aus [Diskussion #422](https://github.com/open3e/open3e/discussions/422):

Der externe CAN-Bus liegt an der 6-poligen Anschlussbuchse links an der Unterseite der Inneneinheit. Intern führt die Buchse auf Stecker 91 der HPMU, wie bei der Vitocal 250-A.

```
CAN   Klemme
 L  - 1
 –  - 2 (frei, keine Masse)
 H  - 3
```

Bei Geräten mit integriertem Heizkreis liegt an den Klemmen 5 und 6 derselben Buchse der Fühler des externen Puffers. Der Stecker ist dann meist schon teilweise belegt, CAN L und CAN H werden mit dazu geklemmt.

Der werkseitige Stecker 91 enthält bereits den Abschlusswiderstand von 120 Ω, die Wärmepumpe ist also ein Busende. Den zweiten Abschluss setzt der Adapter.

Die Anleitung (Seite 63-64) beschreibt den Abschlusswiderstand im werkseitigen Stecker 91 und sagt ausdrücklich: „CAN Ground (GND) nicht anschließen“. Mit zwei Adern und einem galvanisch getrennten Adapter (INNO-Maker USB2CAN, ISO1050) läuft der Bus fehlerfrei. Die Fehlerzähler prüft man mit `ip -details -statistics link show can0`, siehe auch den Abschnitt zum E380.

Die Vitocal 200-S One Base antwortet am externen Bus auf UDS-Anfragen. Anders als die Vitocal 200-A ie ist der interne Bus also nicht nötig.

Fotos von Joerg ([Diskussion #422](https://github.com/open3e/open3e/discussions/422#discussioncomment-20177793)), aufgenommen vor dem Verkabeln. Die Buchse sitzt links unten, Klemme 1 ist markiert. An den Klemmen 5 und 6 ist der Fühler schon angeschlossen:

<img width="600" alt="Vitocal 200-S One Base, CAN-Buchse" src="https://github.com/user-attachments/assets/1642ac8f-e566-4b11-bf38-b217935b3a54" />

Das Anschlussschild (6173927) zeigt die Belegung der Buchse: 1 CAN L, 3 CAN H, 5/6 NTC 10 kΩ, 2 und 4 frei:

<img width="600" alt="Vitocal 200-S One Base, Anschlussschild" src="https://github.com/user-attachments/assets/840d194d-e7f8-4f37-a109-9f083134cf7f" />

# CAN Bus - Aufbau, Terminierung

Ein CAN Bus soll gewöhnlich in Form eines linienförmigen Hauptstranges aufgebaut werden und an jedem der zwei Enden mit je genau einem Widerstand a 120 (121) Ohm zwischen CAN_HI und CAN_LO beschaltet sein. 

<img width="480" height="240" alt="grafik" src="https://github.com/user-attachments/assets/e9996ccd-e8ef-42f6-9f6a-280c6c119840" />
<br>

Zu hoher oder zu niedriger Widerstand auf dem Bus ist eine der häufigsten Ursachen von Kommunikationsproblemen beim CAN Bus. Eine wichtige Aufgabe der Widerstände ist es, einen rezessiven Zustand (also alle Treiber hochohmig) auf 0 Volt Differenzspannung 'zusammen zu ziehen'. Bei zu hohem Widerstand wird das Signal nicht schnell genug klein genug, bei zu niedigem Widerstand schafft es der eine dann dominate Driver nicht, das Signal schnell genug hoch zu bekommen - so ein Bus hat auch immer eine Kapazität, die so gering wie möglich gehalten werden sollte. Stichleitungen sollen vergleichsweise kurz gehalten werden, CAN ist da aber nicht sonderlich empfindlich. 

Es ist gewöhnlich wichtiger und effektiver, die Adern CAN_HI und CAN_LO miteinander zu verdrillen, als diese abzuschirmen. Beides zusammen schadet in den seltensten Fällen. Für sehr lange Leitungen und sehr hohe Baudraten gibt es ganz tolle teure Kabel, aber schon mit einem alten LAN Kabel erzielt man beste Ergebnisse, wenn man die verdrillten Paare nutzt (man kann auch zwei Paare parallel benutzen, aber nicht unbedingt zu viele - der Kapazität wegen). Bei 'gewöhnlichen' Längen kann man eine zuverlässige Verbindung auch schon mit verdrilltem Klingeldraht herstellen ;-)

Sollten 'Verständigungsprobleme' in der CAN Kommunikation auftreten, erhält man mit folgendem Kommando weitreichende Informationen, die bei der Fehlersuche durchaus nützlich sein können:

```
ip -details -statistics link show can0
``` 

# CAN-Bus Leitung Spezifikation
Auszug aus der Viessmann Planungsanleitung (6175107 DE 3/2023)

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/10b5ec52-cc94-4ed6-9d55-ce9e422ff081)

# Verbindung mit Open3E

_**ACHTUNG!** Folgendes stammt noch aus der Zeit vor pip Installation! Starten von open3e bitte entsprechend dem README ( https://github.com/open3e/open3e#usage )_   

Sollte soweit alles funktioniert haben, ist das CAN-Interface verfügbar. Wenn open3e schon installiert wurde, kann aus dem Open3E Ordner der Client gestartet werden

```
python3 Open3Eclient.py -c can0 -dev vcal -r 268 -v
```

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/3e869d36-caac-46ee-b431-caf4209a425d)









