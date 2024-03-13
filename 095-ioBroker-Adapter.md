# Adapter für ioBroker führt "collect" und UDSonCAN zusammen

Ein Adapter für ioBroker ist als **Testversion** verfügbar. Er kann open3e ersetzen, eine Installation von open3e ist also **keine Voraussetzung** zur Nutzung des Adapters.

Features
* Lauschen auf dem internen und externen Bus (incl. Energy Meter E380).
* Lesen und Dekodieren aller Datenpunkte der gemeinsamen Datenpunkliste. Device spezifische Datenpunkte werden per RawCodec verarbeitet.
* **Schreiben aller für Datenpunkte**, die auf einer editierbaren White-List stehen. Auch komplexe Datenpunkte können geschrieben werden, z.B. kann nur die Anfangszeit für die Zirkulationspumpe eines bestimmten Zeitraumes geändert werden.
* Scan der Devices bei der ersten Einrichtung des Adapters.
* Optional Festlegen des Gerätenamens für den Objektbaum.
* Datenpunkt-Scan aller erkannten Devices (entspricht Depict-Funktion von open3E).
* Auflisten und filtern der gerätespezifischen Datenpunkte.
* Die Daten aus beiden Quellen (collect und UDS) werden pro Device in **einem** Objektbaum gesammelt.
* Für jeden Datenpunkt stehen die Formate json, raw und tree parallel zur Verfügung.
* Individuelle Definition und Konfiguration zur einmaligen oder regelmäßigen Abfrage von Datenpunktlisten.

Installation und Aktualisierung erfolgt über das Beta-Respository von ioBroker, Anleitung s.u.

Den Adapter incl. README findet man [hier](https://github.com/MyHomeMyData/ioBroker.e3oncan).

## 13.03.2024: Neue Version V0.7.0 verfügbar
* Zusätzliche Datenpunkte werden dekodiert, z.B. "1342 GasConsumptionCentralHeatingMonthMatrix"
* Numerische Werte werden nun im Objektbaum "tree" mit Datentyp Zahl statt Zeichenkette gespeichert. Das erleichtert die Nutzung in Skripten, Visualisierungen usw.
* Bitte beachten: Der erste Adapterstart nach dem Update kann mehr als 30 Sekunden dauern

## Ein paar Screenshots:

## Geräteliste
![e3oncan_devlist](https://github.com/open3e/open3e/assets/144950531/d86b6365-962a-449e-beed-8b719e70d93c)

## Konfiguration der gewünschten Daten
![e3oncan_extcan_scheds](https://github.com/open3e/open3e/assets/144950531/2a6bb97d-f3f1-4557-b629-4ee447552c73)

## Objektbaum
![e3oncan_object_tree](https://github.com/open3e/open3e/assets/144950531/35bfc310-0e03-4b8f-8b0e-b47c5b971f2b)

## Kleine Demo: Zeiträume für Zirkulationspumpe ändern
Hier wird im Adapter der json Datenpunkt 727 der Vitocal (DomesticHotWaterCirculationTimeScheduleTuesday) geändert. Zeitraum am Vormittag wird verschoben, Zeitraum am Nachmittag hinzugefügt. Dann passiert nach dem Speichern des Datenpunktes (mehr muss man nicht machen!) in der ViCare-App folgendes:

https://github.com/open3e/open3e/assets/144950531/82f86ca1-1fbc-4cf2-84cb-0980f73e8509

# Anleitung zur Installation

* Der Adapter kann über das Beta-Repository von ioBroker installiert und aktualisiert werden. Normalerweise ist das Stable-Repository ausgewählt, dann muss einmalig auf das Beta-Repo umgestellt werden:
   * Dazu klickt man auf den Schraubenschlüssel für die Basiseinstellungen (1)
   * In den Einstellungen den Tab "Repositories" auswählen (2) und das Häkchen auf "beta" ändern (3). Nach dem Klick auf "Speichern und Schließen" sollte der Adapter auftauchen (5). Sollte das nicht passieren, mit (4) aktualisieren.

* **Bitte bei der ersten Konfiguration ggf. open3e stoppen**, falls das läuft. Sonst könnte es bei den Scans Konflikte auf dem Bus geben.


![Ashampoo_Snap_2024 01 30_18h16m9s_001_adapters - raspi � Mozilla Firefox](https://github.com/open3e/open3e/assets/144950531/30200a0f-ee9b-49ad-bd27-98e5d0f1d693)


![Ashampoo_Snap_2024 01 30_18h17m22s_002_adapters - raspi � Mozilla Firefox](https://github.com/open3e/open3e/assets/144950531/1d4cc6bd-305f-45f0-a108-17cc6c035636)


![Ashampoo_Snap_2024 01 30_18h18m53s_003_adapters - raspi � Mozilla Firefox](https://github.com/open3e/open3e/assets/144950531/4f5a4544-2501-4848-898a-daf145255625)