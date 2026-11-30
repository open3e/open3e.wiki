# Open3Edatapoints - wie das System aufgebaut ist

_<vorläufig... nur Merker... aus V-Thread rüberkopiert...>_

```
found 268:9:FlowTemperatureSensor
in dem File Open3Edatapoints_680.py steht
268 : None,
``` 

Wenn in einer Open3Edatapoints_Xyz.py bei einem Datenpunkt `: None` steht heisst das, dass es bei dem Codec (die Interpretation der Daten) keine Änderung gegenüber der (generellen) Open3Edatapoints.py gibt, also es so aussieht wie in Open3Edatapoints.py verzeichnet. Auf dein Beispiel bezogen steht da 

`268 : O3EComplexType(9, "FlowTemperatureSensor", [O3EInt16(2, "Actual", signed=True), O3EInt16(2, "Minimum", signed=True), O3EInt16(2, "Maximum", signed=True), O3EInt16(2, "Average", signed=True), O3EByteVal(1, "Unknown")]),`

und so ist es dann auch bei deinem gescannten Device.

Dass der Datenpunkt trotzdem in der Open3Edatapoints_680.py aufgeführt ist, hat den Zweck, anzuzeigen, dass der Datenpunkt bei ECU 0x680 existiert. In der Open3Edatapoints.py stehen ja auch noch ganz viele Datenpunkte, die auf der 0x680 nicht existieren. Das ist wichtig für ein `--scanall`.

Jörg hat die treffende Bezeichnung '**Overlay**' für die datapoints_Xyz kreiert:

Die Xyz Tabelle wird über die generelle Open3Edatapoints.py drüber gelegt,
* da wo in der Xyz nix steht, ist auch nix.
* da wo in der Xyz 'None' steht, scheint der Eintrag aus der generellen datapoints durch,
* da wo in der Xyz etwas Explizites steht, gilt das Explizite.

Wenn etwas Explizites da steht, kann das zwei Gründe haben:.

1. Es gibt schlicht noch keinen Eintrag in der generellen Open3Edatapoints.py
2. Die Länge der ausgelesenen Daten unterscheidet sich von der in der Open3Edatapoints.py und folglich kann der Codec dort nicht 'unfallfrei' angewendet werden. Dann schaut `open3e_depictSystem` in der Open3EdatapointsVariants.py nach einer passenden Variante (siehe unten). Gibt es keine, schreiben wir den RawCodec hin, weil wir gewöhnlich nichts Tiefergehendes wissen.

Bei 1. wäre es sinnvoll, den Eintrag in die generelle offizielle Open3Edatapoints.py zu übernehmen, damit eine einmal gefundene Decodierung dann automatisch für alle anderen Geräte angewendet wird.

Bei 2. lohnt es nachzusehen, ob es sich in der generellen Tabelle um einen 'einfachen' Codec handelt. Ist es bsw. dort ein O3EUtf8, so liegt die Vermutung nahe, dass es auch ein Utf8 String ist, lediglich mit einer anderen Länge. Dann kann man das in seiner lokalen datapoints_6yz auch so reinschreiben und hat dann die Klartext/de/codierung mit passender Länge. Wenn es etwas complex/er/es ist, muss man gucken...


Für 1. wäre es schön, wenn auf Dauer mal alle Leute entweder ihre _6yx.py's bei uns einschicken (z.B. an open3e/at/web.de) oder selber die entsprechenden Datenpunkte in der Open3Edatapoints.py im [open3e develop branch](https://github.com/open3e/open3e/tree/develop) ergänzen (per Fork -> einpflegen -> zum Mergen pushen).

## Varianten: Open3EdatapointsVariants.py

Manche Datenpunkte haben je nach Gerät oder Softwarestand eine andere Länge. Für bekannte Fälle stehen in der Open3EdatapointsVariants.py **Varianten**: pro Datenpunkt eine oder mehrere Codec-Definitionen, jeweils unter der Länge, für die sie gilt. Beispiel:

```
1006 : { 3: O3EComplexType(3, "TargetQuickMode", [...]),
         6: O3EComplexType(6, "TargetQuickMode", [...]) },
```

`open3e_depictSystem` wählt pro Datenpunkt anhand der gelesenen Länge `dlen` den Codec aus:

1. `dlen` ist gleich der Länge in der Open3Edatapoints.py: `None`, der allgemeine Eintrag gilt.
2. Sonst eine Variante mit genau der Länge `dlen`.
3. Sonst eine Variante mit der Länge `0` (variable Länge, siehe unten), wenn `dlen` zwischen 1 und der Länge in der Open3Edatapoints.py liegt.
4. Sonst `RawCodec`.

## Datenpunkte mit variabler Länge (ab Version 0.7.13)

Bei manchen Datenpunkten hängt die Länge vom Inhalt ab und ändert sich zur Laufzeit. Bekanntes Beispiel sind die Namen der Heizkreise (627–634):

* Eine Vitocal sendet immer 40 Bytes, der Name ist mit Nullen aufgefüllt.
* Eine Vitodens sendet nur den Namen plus ein abschließendes `00`, z. B. `HK1` = `484b3100` (4 Bytes). Benennt man den Heizkreis in ViCare um, ändert sich die Länge.

Solche Datenpunkte bekommen in der Open3EdatapointsVariants.py **genau eine Variante mit der Länge 0**:

```
627 : {  0: O3EUtf8(0, "CentralHeatingOneCircuitName", acc="rw")},
```

Die Länge 0 bedeutet „variabel“. Die Länge in der Open3Edatapoints.py (hier 40) ist die Obergrenze. In der Datenpunktliste (Open3Edatapoints.md) steht dafür „0 (variable)“.

Was dabei passiert:

* **Lesen:** Der Codec nimmt alle Bytes der Antwort und liest den Text bis zum ersten `00`.
* **Schreiben:** Gesendet wird der Text plus genau ein `00`, ohne Auffüllen. Texte, die zusammen mit dem `00` länger als die Obergrenze sind, werden abgelehnt. Geräte mit fester Länge (z. B. die Vitocal) behalten den allgemeinen Eintrag und bekommen den Text wie bisher aufgefüllt.
* **Service 77** (`-f77`) wird für diese Datenpunkte abgelehnt.
* **Umbenennung nach dem Scan:** Liefert ein Gerät später eine andere Länge als beim Scan, dekodiert open3e den Wert trotzdem mit der Variante der Länge 0 und gibt den Hinweis aus, `open3e_depictSystem` erneut laufen zu lassen.

**Wichtig:** Wer eine Anlage mit kurzen Heizkreisnamen hat (z. B. Vitodens), sollte nach dem Update auf 0.7.13 `open3e_depictSystem` erneut ausführen, bevor er die Namen (627–634) schreibt. Sonst kennt die Gerätedatei noch die alte, feste Länge.

Die Varianten mit Länge 0 nutzen auch ioBroker.e3oncan und open3e-esp32. Hintergrund und Diskussion: [#415](https://github.com/open3e/open3e/discussions/415).
