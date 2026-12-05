Wer will, darf hier gerne seine Anlagenkonfiguration eintragen. Im besten Fall kann man jemanden finden, der eine ähnliche Konfiguration hat. Für das möglichst breite Testen von Open3E wäre es optimal, wenn möglichst verschiedene Konfigurationen vorhanden sind.


|User|Anlagen-Konfiguration|Beschreibung|Open3e Umsetzung|
|---|---|---|---|
|@Philip-Wiege|Vitocal 250-A|Nur FBH ohne Puffer, 1 Heizkreis, WW Speicher|Raspberry Pi am externen CAN Bus + HomeAssistant|
|@TheSmartGerman|Vitocal 250-A|2 Heizkreis FBH + HZK, HZ Puffer 600L, WW 250L Puffer|Raspberry Pi ?2? am externen CAN Bus + HomeAssistant|
|@Dreman65|Vitodens 300-W-B3HG|1 Heizkreis, nur HZK, WW Speicher 160L|Raspberry PI4 (64-bit-bookworm light), iobroker + e3oncan-Adapter, Waveshare 2-CH CAN HAT am internen CAN Bus|
|@floh2307|Vitocharge VX3|12kWp, 10kWh Battery|Raspberry PI3 b+ am externen CAN Bus + HomeAssistant auf Raspberry Pi4|
|@riessal|Vitocal 250-A|FBH + Puffer, 1 Heizkreis, WW Speicher, Wohnraumlüftung|Raspberry Pi am externen CAN Bus + HomeAssistant auf Raspberry Pi5|
|@DpunktS|Vitocal 250-A, Vitoair FS 300E|2 Heizkreise FBH + HK + Puffer, WW Speicher|Raspberry Pi Zero 2W als Multihost Slave, interner CAN Bus, e3oncan iobroker Adapter|
|@MacNM|Vitocal 250-A + Vitocharge VX3|2 Heizkreise, Pufferspeicher 500l, WW Speicher|Raspberry Pi3 am externen CAN Bus + HomeAssistant auf IntelNUC|
|@KKeXX|Vitocal 250-A|1 Heizkreis HK, Pufferspeicher 100l, WW 300l|Raspberry Pi4 am externen CAN Bus + Openhab|
|@wangnick|Vitocal 250-A|AWO-E-AC-AF 251.A10, Vitocell 120-E 600l, Vitotrans 353, [4805622_2308_03](https://static.viessmann.com/resources/vitodesk/schemes/4805622_03/Documents/4805622_2308_03.pdf) Variante 1 H20 ohne Z19 plus WMZ C5-IUF IDU/ODU plus C5-IUF H20/H21|RPI3B1.2 (mit mod. SPI MCP2515-Modul am externen CAN-Bus, USB-Mbus-Master am MBus der WMZ, und RXD über HPCL817 am VBus der Vitotrans), open3e.Open3Eclass, MQTT, NodeRED, PostgreSQL|
|@lgraf| Vitocal 252-A + Vitocharge VX3 8.0a5 + E380CA-1|1 Heizkreis FBH, WW 190l (integriert)|Raspberry Pi 4 (externer CAN Bus) + Homeassistant (Intel amd64) |
|@MyHomeMyData| Vitocal 252-A + Vitocharge VX3 6.0A + E380CA |1 Heizkreis HK Pufferspeicher 400l, WW 190l (integriert)| Raspberry Pi 5 8GB + ioBroker e3oncan |
|@hdlange|Vitodens 200-W|1 Heizkreis, nur Heizung|Raspberry Pi Zero 2WH, Waveshare 2-CH CAN HAT+ auf Stecker 91 + HA, [Außensensor synchronisiert mit Wetterstation](https://github.com/hdlange/open3e-configs)|
|@ranma|Vitodens 200-W B2HH-19|2 Heizkreise (HK, FBH mit Mischer und Wärmetauscher), ADIO modul EM-M1/EM-MX, Caleffi Sepcoll hydr. Weiche , WW Verticell-HG/A 160L|Radxa Rock 3a, Canable v2.0 pro Klon an Stecker 91|
|@Backes89| Vitocal 252-A13 |1 Heizkreis, WW 190l (integriert)| Lenovo M710q - Proxmox VM (open3e) / Proxmox LXC ioBroker als Master + Raspberry Pi 4 4GB mit ioBroker als Slave im Multihost mit e3oncan |
|@Cheriour|Vitocharge VX3 + E380CA|11kWp, 5kWh Battery|noch in Arbeit (Windows server mit PEAK CAN Bus + HomeAssistant auf HyperV)|
|@FRMB6|Vitocharge VX3|9,6kWp, 10kWh Battery + 6,2 kWp|Virtuelle Ubuntu Maschine auf einem Mac mini an dem auch beide CAN Bus Module angeschlossen sind, weitere virtuelle Maschine für HA |
|@ClemensElt|Vitocal 250-A|2 Heizkreise (1x HK, 1x FBH/Deckenheizung mit Kühlfunktion), 700l Kombipuffer mit Solarthermie + ext. 100l Kühlpuffer|RaspberryPi5 auf ext. CAN mit HomeassistantCore|
|@pmoeller001|Vitocal 250-A|2 Heizkreise (1x HK, 1x FBH), WW-Pufferspeicher 600 l mit Frischwasserstation|Raspberry PI 4B + Home Assistant|
|@LowLevelExpert|Vitocal 222-S| 1 Kreis für Heizen und Kühlen via Wandflächen, ohne Puffer, integrierter WW-Speicher|Raspberry Pi 1B + Home Assistant|
|@deNobbes|Vitocal 250-A10|1HK mit ext. Pumpen-Mischer Gruppe 850L Sailer WPS Schichtspeicher mit Sailer Frischwasserstation und Solar|Raspberry Pi4 - HomeAssistant
|@joerg1090|Vitocal 200-S One Base (Split)|1 Heizkreis, 1.000-l-Schichtenspeicher, Warmwasser über Frischwasserstation am Speicher (kein WW-Kreis an der WP)|Raspberry Pi 4 mit INNO-Maker USB2CAN am externen CAN-Bus + Home Assistant (MQTT)|
