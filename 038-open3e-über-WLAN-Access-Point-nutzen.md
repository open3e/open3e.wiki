> **Gut zu wissen:**
> - **Die Viessmann-Cloud ist getrennt, solange der Access Point eingeschaltet ist**, auch wenn das Gerät zusätzlich per LAN angeschlossen ist. Der Access Point eignet sich daher für gelegentliche Zugriffe. Für den Dauerbetrieb, z.B. mit Home Assistant oder evcc, ist der [CAN-Bus](020-Inbetriebnahme-CAN-Adapter-am-Raspberry) der richtige Weg, dabei bleibt die Cloud-Verbindung erhalten.
> - **Über LAN funktioniert DoIP nach bisherigem Stand nicht**, das Gerät lehnt die Verbindung ab ("Connection refused").
>
> Beides wurde an einer Vitocal 250-A getestet, siehe [Issue #389](https://github.com/open3e/open3e/issues/389). Bei anderen Geräten kann es abweichen.

Vorbereitung
 
Auf dem Rechner, der per WLAN mit dem Viessmann Access Point verbunden werden soll, muss 
open3e installiert sein und laufen. Am besten vorab mit python3 Open3Eclient.py --help probieren. 
Wenn man open3e normalerweise auf einem Raspi verwendet, kann man natürlich auch diesen 
Rechner per WLAN mit dem Access Point verbinden. Leicht von der Hand geht das aber nur, wenn 
man die grafische Oberfläche nutzen kann. 
Andernfalls ist es vermutlich einfacher, auf dem Arbeitsrechner Python und open3e einzurichten. 
 
Wenn das geschafft ist, 

wird der Viessmann Access Point aktiviert. Das funktioniert auf den 
veschiedenen Viessmann-Geräten unterschiedlich. Auf einer Vitocal 250 geht es so: 
- Hauptmenü -> Service -> Passwort eintippen: viservice -> Access Point ein/aus -> EIN -> 
Rückfragen bestätigen. 
- Jetzt den Arbeitsrechner mit diesem WLAN verbinden. Die Daten stehen auf dem Aufkleber 
für die Inbetriebnahme App. Es sollte VIESSMANN-xxxx heißen. Den WPA-Schlüssel liest 
man vom Aufkleber ab. 
- Nun muss man die IP-Adresse ermitteln, auf der das Viessmann-Gerät antwortet. Unter Linux 
hilft ifconfig und nmap (s.u.). Auf Windows schaut man in die "Netzwerk- und 
Interneteinstellungen" -> Eigenschaften -> IPv4 DNS-Server. Bei mir steht dort 192.168.0.1. 
- Mit dieser Info kann open3e genutzt werden. Ein einfacher Kommandoaufruf sieht so aus: 
python3 Open3Eclient.py -d 192.168.0.1 -v -r 256 
Die IP-Adresse muss natürlich entsprechend angepasst werden. 
- Zum Abschluss den Access Point wieder ausschalten. Für Vitocal: 
Access Point ein/aus -> AUS -> Rückfrage bestätigen. 

Das Gerät sollte sich automatisch wieder mit dem Internet verbinden. 

**Vitodens 100-W**

Für eine Vitodens 100-W (B1HF-19) wurde in [Diskussion #437](https://github.com/open3e/open3e/discussions/437) Folgendes berichtet. Es stammt von einer einzigen Anlage, bei anderen Geräten oder Firmwareständen kann es abweichen:
- Der Access Point wird am Gerät über den Menüpunkt **b.1** eingeschaltet. Den Rechner mit dem WLAN VIESSMANN-xxxx verbinden, die Zugangsdaten stehen auf dem Aufkleber. Das Gerät hat die Adresse 192.168.0.1, der Rechner bekam 192.168.0.2.
- Meldet open3e "Connection refused", obwohl das WLAN verbunden ist, den Access Point über b.1 erneut aktivieren. Danach war die Verbindung möglich.
- Lesen und Schreiben funktionierten, z.B. mit `open3e -d 192.168.0.1 -v -r 256`.
- Ohne Zugriff schaltete sich der Access Point nach etwa einer Stunde ab. Danach muss er am Gerät über b.1 wieder eingeschaltet und das WLAN neu verbunden werden.

Viel Erfolg! 
  
Noch ein Hinweis zu ifconfig und nmap: In der Ausgabe von ifconfig schaut man nach dem Eintrag 
wlan0. Es sollte sich ein Wert finden wie "inet 192.168.0.2". Man kann direkt diese Adresse mit einer 
1 am Ende probieren, also 192.168.0.1. Wenn das nicht geht scannt man mit nmap 
nmap -p 80 192.168.0.0/24 
und probiert alle gefundenen Adressen durch. 

(Juergen-B)  