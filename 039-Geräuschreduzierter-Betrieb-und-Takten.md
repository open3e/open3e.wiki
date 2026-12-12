# Geräuschreduzierter Betrieb gegen Takten

## Worum geht es?

Der geräuschreduzierte Betrieb der Vitocal-Wärmepumpen soll die Außeneinheit leiser machen, z. B. nachts. Mehrere Anwender nutzen ihn auch aus einem anderen Grund: Ihre Anlage **taktet damit deutlich weniger**, vor allem in der Übergangszeit.

Mit open3e lässt sich der Modus schalten (ab Version 0.8.2, bis zum Release im [develop-Zweig](https://github.com/open3e/open3e/tree/develop)), z. B. abhängig von der Außentemperatur aus Home Assistant oder ioBroker.

**Das Wichtigste in Kürze**

- Der Modus begrenzt die **maximale** Drehzahl von Ventilator und, je nach Gerät, Verdichter.
- Er hilft, wenn die Anlage mit zu viel Leistung heizt und deshalb bald wieder abschaltet. Er hilft voraussichtlich nicht, wenn das Haus weniger Wärme braucht, als die Wärmepumpe mindestens liefert.
- Laut Viessmann kann er dauerhaft genutzt werden.
- Ob er auch Strom spart, ist noch nicht sauber gemessen. Die Erfahrungen reichen von „kein Unterschied“ bis „deutlich besser“.
- Bei Frost kann die Leistung zu knapp werden.

## Was macht der Modus?

Viessmann beschreibt zwei Stufen [1]: Die maximale Drehzahl des Ventilators „und gegebenenfalls des Verdichters“ wird **wenig** oder **stark** reduziert. In der ViCare App heißen die Stufen „leicht reduziert“ und „maximal“. Viessmann weist darauf hin, dass dadurch die verfügbare Wärmeleistung sinken kann.

Beispiel Vitocal 150-A, 6 kW (Messung von Steph-74, [Diskussion #216](https://github.com/open3e/open3e/discussions/216#discussioncomment-20334801)):

| Stufe | Verdichter max. | Ventilator max. |
|---|---|---|
| leicht reduziert | ca. 50 % | ca. 46 % |
| maximal | ca. 50 % | ca. 30 % |

Bei dieser Anlage galt die Grenze auch für Warmwasser und Abtauen. Bei anderen Modellen kann das anders sein.

## Warum taktet die Anlage dann weniger?

Im [Viessmann-Forum](https://community.viessmann.de/t5/Waermepumpe-Hybridsysteme/Taktung-und-Geraeuschreduzierter-Betrieb/td-p/604476) berichten zwei Besitzer einer Vitocal 250-A, dass ihre Anlage im geräuschreduzierten Betrieb nicht mehr oder deutlich weniger taktet. Ein Viessmann-Mitarbeiter schreibt dort, das „Problem des zu starken Aufheizens des Pufferspeichers“ solle mit dem nächsten Update behoben werden (23.11.2026, noch ohne Termin).

Das passt zusammen: Heizt die Wärmepumpe mit hoher Leistung, ist der Pufferspeicher schnell zu warm und sie schaltet ab. Mit begrenzter Leistung dauert das länger, oder sie läuft durch. Nach dem Update ist dieser Umweg vielleicht nicht mehr nötig.

Braucht das Haus weniger Wärme als die kleinste Leistung der Wärmepumpe, taktet sie voraussichtlich weiter, denn nach allem, was wir wissen, senkt der Modus diese kleinste Leistung nicht. Dann helfen eher eine niedrigere Heizkurve, offene Heizkreise oder mehr Puffervolumen. Die Heizkurve sollte ohnehin zuerst stimmen.

## Was passiert mit dem COP?

Das ist noch offen. Bisher bekannt:

| Quelle | Anlage | Beobachtung |
|---|---|---|
| guschc, [#216](https://github.com/open3e/open3e/discussions/216#discussioncomment-20321808) | Vitocal 250-A, 13 kW | 0 bis 5 °C: mit Modus ca. 2,2 kW Strom und COP 3, ohne ca. 4,5 kW und COP 2,5 |
| Steph-74, [#216](https://github.com/open3e/open3e/discussions/216#discussioncomment-20334801) | Vitocal 150-A, 6 kW | kein direkter Einfluss erkennbar |
| MIB92, Viessmann-Forum | Vitocal 250-A, 16 kW | bei 0 °C „sogar noch effizienter“ |

Dass weniger Leistung oft effizienter ist, ist bei Inverter-Wärmepumpen bekannt: Sie erreichen unter Teillast in der Regel eine höhere Effizienz [2]. Es gibt aber eine Grenze. Bei sehr geringer Teillast bricht die Effizienz im Feld häufig ein [3].

Alle Zahlen oben stammen aus der Regelung der Wärmepumpe oder sind einzelne Beobachtungen ohne gleiche Wetterbedingungen.

## Worauf achten?

- **Frost:** Wird es nicht mehr warm genug, den Modus ausschalten. guschc macht das bei Bedarf unter 0 °C.
- **Elektrischer Zusatzheizer:** Ist er für die Raumbeheizung freigegeben, kann er einspringen, wenn die begrenzte Leistung nicht reicht [4]. Das kostet mehr Strom, als der Modus spart. Beobachten lässt er sich mit DID 2352 (Zustand) und 2487 (Leistung).
- **Warmwasser und Abtauen:** Beides kann länger dauern. Wer volle Leistung für Warmwasser möchte, schaltet den Modus dafür aus.

## Schalten mit open3e

**Voraussetzung:** Der Modus muss für den Betreiber freigegeben sein (Feld `Release` = 1). Fehlt er in der App oder am Gerät, muss ihn der Fachbetrieb freigeben. Außerdem vorher in der App ein Zeitprogramm für den geräuschreduzierten Betrieb anlegen. guschc verwendet täglich 0 bis 24 Uhr „leicht reduziert“ und schaltet dann nur noch ein und aus.

Einschalten (leicht reduziert):
```
open3e -c can0 -j -w 2540='{"Release":1,"Enabled":1,"Unknown_2_4":"000000","Level":1}'
```
Ausschalten:
```
open3e -c can0 -j -w 2540='{"Release":1,"Enabled":0,"Unknown_2_4":"000000","Level":0}'
```
Über MQTT (Listener-Modus), Einschalten:
```
{"mode":"write", "data":[[2540,{"Release":1,"Enabled":1,"Unknown_2_4":"000000","Level":1}]]}
```

`Enabled` und `Level` immer zusammen schreiben: 0/0 = aus, 1/1 = leicht reduziert, 1/2 = maximal. Andere Kombinationen ignoriert das Gerät **ohne Fehlermeldung**. Zur Kontrolle 2540 danach zurücklesen. `Release` unverändert lassen.

Für eine Automatik nur bei einer Änderung schreiben, nicht zyklisch, und einen Abstand zwischen Ein- und Ausschalttemperatur vorsehen, z. B. ein über +3 °C und aus unter 0 °C.

## Selbst messen

Für einen Vergleich zählt, dass die Bedingungen gleich sind:

1. Den Modus tageweise abwechselnd ein- und ausschalten, möglichst über eine Woche mit ähnlicher Außentemperatur. Heizkurve und Raumtemperatur nicht verändern.
2. Jeden Tag kurz vor Mitternacht diese Werte notieren:

| DID | Wert | Wofür |
|---|---|---|
| 2369 | `starts`, `hours` | Starts pro Tag, mittlere Laufzeit je Start |
| 548 | `Today` | Strom für Heizen |
| 1211 | `Today` | erzeugte Wärme für Heizen |
| 274 | `Actual` (über den Tag aufzeichnen) | mittlere Außentemperatur |

```
open3e -c can0 -r 2369,548,1211,274 -v
```

3. Laufzeit je Start = Stunden / Starts. COP des Tages = Wärme / Strom.

Ein eigener Stromzähler vor der Wärmepumpe ist genauer als die internen Werte. Ergebnisse bitte in [Diskussion #216](https://github.com/open3e/open3e/discussions/216) posten, mit Modell, Leistung und Außentemperatur.

## Quellen

1. Viessmann, Bedienungsanleitung Vitocal 200-S/222-S/250-SH, 6229810, 7/2025, Kapitel „Geräuschreduzierter Betrieb“
2. suissetec, [Merkblatt Wärmepumpen mit Invertern](https://merkblatt.suissetec.ch/de-CH/HEIZ224/file/HEIZ224.pdf), 8/2022
3. OST – Ostschweizer Fachhochschule, [Teillastverhalten von invertergeregelten Wärmepumpen](https://www.ost.ch/files/daten/abstracts/pdf/990f3d2f-cae1-4a03-a95e-8e279b8902f2.pdf), Studienarbeit 2026
4. Viessmann, Serviceanleitung One Base, 6200042, 12/2022, Parameter 2340.0 und 2540.0
