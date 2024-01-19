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

Die Installation muss im Moment noch per GitHub-Adresse oder als npm package gemacht werden. Demnächst wird der Adapter auch über das Beta-Respository von ioBroker verfügbar sein.

Den Adapter incl. README findet man [hier](https://github.com/MyHomeMyData/ioBroker.e3oncan).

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

* Zunächst muss in ioBroker der Admin-Modus aktiviert werden (Schritt 1 im Bild).
* Dann klickt man auf das Installationssymbol (2), gibt die GitHub-Adresse ein (https://github.com/MyHomeMyData/ioBroker.e3oncan) und bestätigt den Dialog.
* Ist die 'Installation durchgelaufen, erzeugt man eine Instanz wie gewohnt.
* Eine Schritt-für-Schritt-Anleitung für die Konfiguration gibt's im [README ](https://github.com/MyHomeMyData/ioBroker.e3oncan) des Adapters.
* **Bitte bei der ersten Konfiguration ggf. open3e stoppen**, falls das läuft. Sonst könnte es bei den Scans Konflikte auf dem Bus geben.

![e3oncan_installation](https://github.com/open3e/open3e/assets/144950531/9b58d571-e920-4c3c-ade7-3cef78c9377d)
