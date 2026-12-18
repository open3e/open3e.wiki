# ioBroker-Adapter e3oncan

Der ioBroker-Adapter **e3oncan** bindet Viessmann-Geräte der E3-Serie (z. B. Vitocal 250, Vitocal 200-A ie, Vitodens, Vitocharge VX3, Vitoair) direkt in ioBroker ein. Er baut auf open3e auf, braucht aber **keine Installation von open3e**: Konfiguration über Dialoge, Daten direkt im Objektbaum, kein MQTT nötig.

* Adapter und vollständige Dokumentation: [github.com/MyHomeMyData/ioBroker.e3oncan](https://github.com/MyHomeMyData/ioBroker.e3oncan) ([deutsches README](https://github.com/MyHomeMyData/ioBroker.e3oncan/blob/main/README.de.md))
* Installation: im Admin unter **Adapter** nach „e3oncan“ suchen (Stable- oder Beta-Repository).
* Stand dieses Artikels: Version 1.5.1 (Dezember 2026)

<!-- BILD: Übersicht, z. B. Instanz mit Schaltfläche "Datenpunkte" oder Datenpunkte-Seite -->
<img width="600" height="50" alt="image" src="https://github.com/user-attachments/assets/523016a4-ab2e-46c4-b6cc-df78e71b79b3" />


## Zwei Betriebsarten, kombinierbar

| Modus | Was passiert |
|---|---|
| **Collect** | Hört passiv auf dem CAN-Bus mit, was die Geräte untereinander austauschen. Sendet nichts. Werte in Echtzeit, ideal für Energiefluss, Leistungen, Temperaturen. |
| **UDSonCAN** | Liest und schreibt Datenpunkte aktiv per UDS – wie open3e. Nötig für Sollwerte, Zeitprogramme und alles, was nicht spontan gesendet wird. |

Collect ist bekannt für Vitocal (HPMUMASTER, `0x693`, interner Bus) sowie Vitocharge VX3 und Vitoair (EMCUMASTER, `0x451`). Beide Modi laufen gleichzeitig; alle Daten landen pro Gerät in **einem** Objektbaum.

## Anbindung an den CAN-Bus

* **Lokaler CAN-Adapter** (USB-to-CAN, CAN-HAT) am ioBroker-Rechner, unter Linux z. B. als `can0`. Einrichtung siehe [020 Inbetriebnahme CAN-Adapter am Raspberry](020-Inbetriebnahme-CAN-Adapter-am-Raspberry). Externer und interner CAN-Bus können gleichzeitig genutzt werden.
* **open3e-esp32-Gateway** (seit 1.2.0): Ein ESP32 mit CAN-Transceiver hängt am Bus, ioBroker spricht mit ihm per WLAN/LAN – REST-API für UDS, MQTT für die mitgehörten Frames. Kein CAN-Adapter am ioBroker-Rechner nötig. Firmware: [open3e-esp32](https://github.com/boonkerz/open3e-esp32).

![Gateway-Anbindung](https://raw.githubusercontent.com/MyHomeMyData/ioBroker.e3oncan/main/docs/gateway_diagram.png)

## Funktionen

* **Gerätescan:** findet alle E3-Geräte am Bus und die Energiezähler **E380** und **E3100CB**; Gerätenamen für den Objektbaum frei wählbar.
* **Datenpunktscan** (entspricht *depict* von open3e): ermittelt, welche Datenpunkte jedes Gerät hat, inkl. gerätespezifischer Varianten. Dauert einige Minuten.
* **Lesen:** pro Datenpunkt einmalig beim Start und/oder zyklisch; jederzeit auf Abruf über `cmnd.udsReadByDid`, z. B. `[3350, 3351]`.
* **Schreiben:** State-Wert ändern und **ohne „Bestätigt“** speichern – fertig. Der Adapter schreibt, liest nach ca. 2,5 s zurück und bestätigt den Wert. Auch einzelne Felder komplexer Datenpunkte (z. B. eine Schaltzeit im Zeitprogramm) lassen sich ändern. Seit 1.5.1 sind auch die Geräuschreduzierung der Wärmepumpe (DID 2540, bitte immer komplett über `json` schreiben) und ihre Zeitprogramme (DIDs 1439–1445) dekodiert und schreibbar. Erlaubt sind die Datenpunkte der Whitelist `info.udsDidsWritable` (erweiterbar); auf dem internen Bus wird bei Bedarf Service 0x77 genutzt.
* **Drei Formate pro Datenpunkt:** `json`, `raw` und `tree` (einzelne Werte als Zahl, direkt für Skripte und Visualisierung).
* **Datenpunkte-Seite** (Schaltfläche **Datenpunkte** an der Instanz): alle Geräte und Zähler als Karten, Suche nach Name oder ID, Leseintervalle und Collect je Gerät einstellen.
* **Anlagenprofil und Bus-Topologie** (seit 1.4.0): Nach dem Datenpunktscan zeigt die Schaltfläche **Topology** Wärmeerzeuger, Steuergeräte, Kältekreis/Kessel, Fühler, Warmwasser, Puffer, Heizkreise, Stromspeicher usw. Auch als JSON (`info.plantProfile`) und als HTML für vis/jarvis (`info.topologyHtml`).
* **Bus-Guard** (seit 1.5.0): Der Adapter stellt seine Anfragen ein, solange ein anderes Gerät ein Steuergerät programmiert (Inbetriebnahme, Software-Update) – wichtig z. B. am internen Bus der Vitocal 200-A ie. Gleiche Funktion wie in open3e und open3e-esp32; Zustand in `info.busguard`.
* **Datenpunktlisten** werden laufend mit open3e abgeglichen und mit jeder Adapterversion aktualisiert.

<!-- BILD: Datenpunkte-Seite mit aufgeklappter Gerätekarte und Zeitplänen -->
<img width="1474" height="639" alt="image" src="https://github.com/user-attachments/assets/360366da-185c-406e-ad06-8482ba3ade90" />

<!-- BILD: tab.html -->
<img width="1401" height="358" alt="image" src="https://github.com/user-attachments/assets/cb5e3af6-6ec5-4d67-9906-b93c94b5d856" />

<!-- BILD: Topologie-Dialog mit Anlagenprofil -->
<img width="1133" height="1074" alt="image" src="https://github.com/user-attachments/assets/47064a02-894e-444f-b0fd-c36efec4fb8d" />

<!-- BILD: Objektbaum mit json / raw / tree -->
<img width="1307" height="768" alt="image" src="https://github.com/user-attachments/assets/4b02378d-565f-4b7a-9bb9-e6478f22e7e5" />

## Erste Schritte

1. Adapter installieren, Instanz öffnen.
2. Tab **CAN Adapter**: lokalen CAN-Adapter oder das open3e-esp32-Gateway eintragen, speichern.
3. Tab **Liste der UDS-Geräte**: Geräte scannen.
4. Tab **Liste der Datenpunkte**: Datenpunkte scannen.
5. Seite **Datenpunkte**: Leseintervalle festlegen, Collect einschalten, speichern.

> **Wichtig:** UDS-Zugriffe von e3oncan und open3e auf **dieselben Geräte gleichzeitig** stören sich gegenseitig. Nur Collect in e3oncan verträgt sich problemlos mit open3e. Während der Ersteinrichtung open3e bitte stoppen.

> Nach einem SW-Update an einem Viessmann-Gerät oder einem Update des Adapters lohnt sich ein erneuter Datenpunktscan.

## Kleine Demo: Zeiträume der Zirkulationspumpe ändern

Im Adapter wird der json-Datenpunkt 727 der Vitocal (`DomesticHotWaterCirculationTimeScheduleTuesday`) geändert: Zeitraum am Vormittag verschoben, Zeitraum am Nachmittag hinzugefügt. Nach dem Speichern des Datenpunkts – mehr ist nicht zu tun – sieht das in der ViCare-App so aus:

https://github.com/open3e/open3e/assets/144950531/82f86ca1-1fbc-4cf2-84cb-0980f73e8509

## Fragen und Austausch

* Fehler und Wünsche: [Issues](https://github.com/MyHomeMyData/ioBroker.e3oncan/issues)
* Fragen, Anlagen, Anwendungsbeispiele: [Discussions](https://github.com/MyHomeMyData/ioBroker.e3oncan/discussions), z. B. [Gerätetopologie](https://github.com/MyHomeMyData/ioBroker.e3oncan/discussions/34) und [Anwendungsfälle](https://github.com/MyHomeMyData/ioBroker.e3oncan/discussions/35)
* Nur mithören, ohne ioBroker, Ausgabe per MQTT: [E3onCAN](https://github.com/MyHomeMyData/E3onCAN) (Python)
