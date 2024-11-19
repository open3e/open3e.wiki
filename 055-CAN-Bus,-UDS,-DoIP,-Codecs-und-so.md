eine ganz kurze 'Zusammenfassung':
 
### CAN Bus

Die Viessmann One Base Geräte (E3 Generation) haben ja bekanntlich einen CAN Bus, und open3e benutzt den (vorrangig), um mit den Geräten zu kommunizieren.

**CAN Bus** (Controller Area Network) ist ein ziemlich genialer Bus zur Kommunikation zwischen allen möglichen "Geräten". Er wurde 1983 von Bosch entwickelt vornehmlich zum Einsatz in Kraftfahrzeugen, wo er auch heute noch Standard ist (langsam hält da auch Ethernet Einzug). Er ist sehr robust (gegen Störungen uns so) und er ist ein Multi-Master System: Jeder darf was sagen, im Gegensatz zu Master-Slave Systemen, wo gewöhnlich ein Slave nur dann sprechen darf, wenn er vom Master gefragt wird. Je niedriger die COB-ID (bei uns meist dieses 680/690h und so), desto höher die Priorität, falls grad mehrere was sagen wollen (-> Arbitrierung).
 
**CAN 2.0** (Bosch) realisiert die beiden untersten Schichten des Osi Modells - die pyhsikalische Schicht (die 2/3 Drähte und die Sache mit dominantem und rezessivem 'Signal') und den Data Link Layer. Zweiteres ist das, was candump auswirft - diese **Frames mit COB-ID und den 8 Datenbytes** (es steckt noch etwas mehr drin, aber das ist für uns nicht soo relevant, das ist mehr zum Funktionieren des Data Links).
 
### UDS on CAN, ISO-TP 
Auf den beiden Schichten CAN 2.0 kommen sog. higher-layer Protokolle zum Tragen. Das sind 'Vereinbarungen', wie die 8 Datenbytes und die COB-ID benutzt werden. Auch **CANopen** ist auch so ein higher-Layer Protokoll, was sich über mehrere Schichten erstreckt und beispielsweise von dem (von Viessmann zugekauften) Energiezähler E380 benutzt wird. Wenn gewisse Regeln beachtet werden, ist es möglich, mehrere unterschiedliche höhere Protokolle nebeneinander auf unteren Schichten zu benutzen.


**ISO-TP** (standradisiertes Transport Protokoll, 'DoCAN' in der Grafik unten) bildet die verwendete Form zum Übertragen von mehr als 8 Bytes (und auch für kurze Daten).

**UDS** (Unified Diagnostic Services) setzt wiederum auf ISO-TP auf und definiert darin sog. 'Services' wie Read or Write Data by Identifier (DID - Data Identifier).

### DoIP
**DoIP** (Diagnostics over Internet Protocol) ersetzt im 'WLAN Access Point Modus' (und auch bei der Viessmann-Server Kommunikation) den CAN Bus und ISO-TP, funktioniert 'nach oben' aber 'genauso'. Also kann auch da drauf UDS laufen und das tut es ja auch.
  
![grafik](https://github.com/TheSmartGerman/open3e/assets/122479122/6f5fab60-11b5-4f52-8e08-bbbc1dffd324)

_(Quelle: https://www.csselectronics.com/pages/uds-protocol-tutorial-unified-diagnostic-services)_

Der ganze Kram kommt nach wie vor aus der Kommunikation in und mit Kraftfahrzeugen, und Viessmann hat das einfach für seine One Base / E3 Geräte übernommen/adaptiert.

### Open3E
**Open3E** benutzt die udsoncan Python Bibliothek von [Pier-Yves Lessard](https://github.com/pylessard) und darin implizit auch seine isotp Library (das was uns die ganzen Timeout Probleme beschert, wobei Pier-Yves da nichts für kann und einen sehr guten Job gemacht hat), um damit mit den Viessmann Geräten zu kommunizieren, die eben UDS implementiert haben.

### DID 
**DID**s (Data Identifier, ein Begriff aus UDS) sind die Nummern, die Viessmann ihren 'Datenpunkten' (**datapoints**) zugeordnet hat. Das sind die **Parameternummern**, die man auch in den Handbüchern findet.

### Codecs, datapoints Dateien
Pier-Yves hat sein System so aufgebaut, dass es die Datenbytes eines Datenpunktes gleich in eine menschenlesbare Form umwandelt (dekodiert oder auch enkodiert beim Schreiben) mittels **Codec**. Diese **Codecs** haben wir für jeden Datenpunkt in die **Open3Edatapoints\**.py** Dateien reingeschrieben und in **Open3Ecodecs.py** definiert. Warum es mehrere datapoints Dateien gibt wird gleich erklärt.

### ECU-Adressen
Eine **ECU** (Electronic Control Unit) ist ein Steuergerät. In fast jedem Viessmann E3 Gerät gibt es mehrere davon (wie auch im Auto - Motorsteuergerät, Steuergeräte für die Xenon Scheinwerfer, ...), und gewöhnlich auch ein Führungsgerät, die **MCU** (Main Control Unit). Dieses hat bei E3 immer die Adresse (tx COB-ID) 680h und antwortet unter 690h.

Leider hat Viessmann die Kodierung der Daten der Datenpunkte nicht durchgängig gemacht, sondern machmal hat die gleiche Parameternummer auf unterschiedlichen Steuergeräten (**ECU**s) etwas unterschiedliche Formate/Inhalte. Deswegen die unterschiedlichen datapoints Dateien für unterschiedliche ECUs. Die Kennzeichnung der datapoints Datei erfolgt hierbei mittel per Unterstrich angehängter tx COB-ID des Gerätes (ECU). Die Geschichte mit den datapoints Dateien und dem **Overlay Mechanismus** habe ich ja mal grob [hier](https://github.com/open3e/open3e/wiki/035-Open3Edatapoints-%E2%80%90-die-Zusammenhänge) beschrieben.
 
Zusätzlich dienen die datapoints Dateien dazu, die in einem Gerät vorhandenen Datenpunkte aufzuzählen, damit es bei einem ReadAll (--scanall) nicht zu einem Fehler kommt, weil ein Datenpunkt nicht gelesen werden kann, weil er nicht da ist.

|ECU-Abkürzung|ECU-Name|Beschreibung|ECU-Adresse|
|---|---|---|---|
|HPMU / HPMUMASTER|Heat Pump Management Unit|Hauptsteuergerät der Vitocal|Vitocal Standalone: 0x680|
|EHCU|Electronic Heater Control Unit|Regelungselektronik Inneneinheit Vitocal|Vitocal Standalone: 0x6CF|
|VCMU|Vapor Cycle Management Unit|Kältekreisregler Außeneinheit Vitocal|Vitocal Standalone: 0x68C|
|HMI|Human Machine Interface|Bedienteil Inneneinheit Vitocal|Vitocal Standalone: 0x684|
|BACKENDGATEWAY|TCU Gateway 1|Backend Verbindung Internet / Mobilfunk?|Vitocal Standalone: 0x6C5|
|BACKENDGATEWAY|TCU Gateway 2|Backend Verbindung Internet / Mobilfunk?|Vitocal Standalone: 0x6CF|
|EMCU / EMCUMASTER|Electric Main Control Unit|Backend Verbindung Internet / Mobilfunk?|Vitocharge Standalone: 0x680|
|BMCU|Battery Management Control Unit|Backend Verbindung Internet / Mobilfunk?|Vitocharge Standalone: 0x68F|
|HMI|Human Machine Interface|Backend Verbindung Internet / Mobilfunk?|Vitocharge Standalone: 0x684|
|INVERTER|Wechselrichter|Backend Verbindung Internet / Mobilfunk?|Vitocharge Standalone: 0x6C2|
|BACKENDGATEWAY|TCU Gateway|Backend Verbindung Internet / Mobilfunk?|Vitocharge Standalone: 0x6C3|
|CSC|Cell Supervision Controller 1|Batteriemodulüberwachung 1|Vitocharge Standalone: 0x6CC|
|CSC|Cell Supervision Controller 2|Batteriemodulüberwachung 2|Vitocharge Standalone: 0x6CD|
|CSC|Cell Supervision Controller 3|Batteriemodulüberwachung 3|Vitocharge Standalone: 0x6CE|
|CSC|Cell Supervision Controller 4|Batteriemodulüberwachung 4|Vitocharge Standalone: 0x6CF|

