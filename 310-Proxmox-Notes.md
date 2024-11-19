Hey,

ich habe gestern auch den CAN-Bus Adapter angeschlossen.

CAN-Stecker von der VX3 abgezogen, Kabel vom Adapter mit angeklemmt, Abschlusswiderstand am Adapter entfernt, Stecker wieder an die VX3 gesteckt. Läuft.

 

Nur mit meiner Ubuntu Proxmox Installation hatte ich Probleme.

Falls es mal jemand liest hier kurz meine Zusammenfassung.
Vom Proxmox helper habe ich diesen genommen:
https://community-scripts.github.io/ProxmoxVE/scripts?id=ubuntu2404-vm
Das Script mit default Einstellungen ist nicht optimal, da die VM zu wenig Speicherplatz hat aber zum testen i.O. Mein Ziel ist später das ganze als LXC Container zum laufen zu bekommen oder aber eine Debian basierte Distro zu finden (Hinweise gerne gelesen) die nach der Installation nicht schon mehr als 3 GB HDD Speicher einnimmt.

Bei der Installation mit dem obigen Script wird ein Ubuntu Cloud Image genutzt, da fehlen ein paar Kernel Module. Dank chatGPT lies sich das schnell lösen:

1. Nach Installation in Proxmox Einstellungen anpassen:

- VM auswählen -> Stoppen

- VM auswählen -> Cloud -init -> User setzen -> Password setzen -> IP Config anpassen -> Regenerate Images auswählen 

- VM auswählen -> Hardware  ->  Add -> USB Device  -> Use USB Vendor/Device ID -> USB2Can auswählen -> add

- VM auswählen -> starten

 

2. notwendige Kerne Module installieren / aktivieren


sudo apt update
sudo apt install linux-headers-$(uname -r)
sudo apt install linux-modules-extra-$(uname -r)

sudo apt install can-utils

sudo modprobe can

sudo modprobe can_raw
sudo modprobe vcan

 

Damit es beim Start geladen wird:
sudo nano /etc/modules-load.d/can-modules.conf

folgendes Eintragen, ein Eintrag pro Zeile:

can
can_raw
vcan

 
sudo reboot


Gruß

 
‎19.11.2024 9:04
[Flopsing](https://community.viessmann.de/t5/user/viewprofilepage/user-id/49056)
Flopsing Profi III