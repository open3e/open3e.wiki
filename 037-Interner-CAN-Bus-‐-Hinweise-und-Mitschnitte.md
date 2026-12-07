# Interner CAN-Bus: Hinweise und Mitschnitte

## Worum geht es?

Bei den bisherigen E3-Geräten (z. B. Vitocal 250, Vitodens, Vitocharge VX3) arbeitet open3e am **externen CAN-Bus**. Dort spricht normalerweise niemand außer open3e UDS.

Einige Geräte der neuen Generation, z. B. die **Vitocal 200-A ie** (One Base ie), antworten am externen Bus (Stecker 91) nicht auf UDS-Anfragen, sondern nur am **internen CAN-Bus** (Stecker 72). Siehe [Diskussion #393](https://github.com/open3e/open3e/discussions/393). Die **Vitocal 200-S One Base** dagegen antwortet am externen Bus (Stecker 91), siehe [Diskussion #422](https://github.com/open3e/open3e/discussions/422) und [Anschluss](https://github.com/open3e/open3e/wiki/020-Inbetriebnahme-CAN-Adapter-am-Raspberry#vitocal-200-s-one-base).

Am internen Bus ist UDS Teil des normalen Betriebs: Die Regelung im Innengerät nutzt UDS selbst, um andere Einheiten wie die Außeneinheit einzurichten, zurückzusetzen oder mit neuer Software zu versorgen. Das passiert zum Beispiel bei der Inbetriebnahme und bei Software-Updates.

## Warum kann open3e dabei stören?

Eine UDS-Anfrage enthält nur die Adresse des **angesprochenen** Geräts, nicht die des Absenders. Fragt open3e die Außeneinheit ab, sieht die Anfrage für sie genauso aus wie eine Anfrage der eigenen Regelung. Sendet open3e mitten in einer laufenden Übertragung der Regelung, z. B. während eines Software-Downloads, kann diese Übertragung gestört werden.

In [Diskussion #413](https://github.com/open3e/open3e/discussions/413) ist bei einer Vitocal 200-A ie die Außeneinheit ausgefallen, während open3e am internen Bus lief. Ob open3e die Ursache war, ist nicht geklärt. Ausschließen können wir es nicht.

## Bus-Guard (ab Version 0.8.0)

open3e beobachtet den CAN-Bus und hört auf zu senden, sobald ein anderer Teilnehmer, z. B. die Regelung, kritische UDS-Dienste nutzt. Das Konzept stammt von boonkerz aus open3e-esp32; beide Projekte bewerten den Verkehr gleich.

- **Kritisch** sind Wechsel der Diagnose-Session, Reset, Routinen und Software-Download (UDS-Dienste 0x10, 0x11, 0x31, 0x34–0x37). Danach sendet open3e **10 Minuten lang nichts**, gerechnet ab dem letzten kritischen Frame.
- **Normale** fremde Anfragen (Lesen, Schreiben) an dasselbe Gerät: open3e wartet vor der nächsten eigenen Anfrage an dieses Gerät 150 ms Ruhe ab, höchstens 1,5 s. Nur dort teilen sich zwei Tester die CAN-IDs, denn ein Gerät antwortet jedem Tester auf derselben ID. Verkehr mit anderen Geräten, etwa Viessmanns Dienst 0x77 am internen Bus, bremst open3e nicht (siehe [Diskussion #393](https://github.com/open3e/open3e/discussions/393)).
- **Vor dem ersten Senden** beobachtet open3e den Bus: depictSystem und depictSysDev 10 s, der Listener-Modus und topology 2 s, einzelne Kommandozeilen-Aufrufe 150 ms.

Was während einer Sperre passiert:

- **Kommandozeile:** Es wird nichts gesendet, open3e gibt eine Meldung aus und endet mit Exit-Code 2. Mit `-t` werden Zyklen übersprungen, bis die Sperre endet.
- **Listener-Modus:** Zyklisches Lesen wird ausgesetzt. MQTT-Kommandos werden nicht ausgeführt und auf `<topic>/ERR` gemeldet. Schreibbefehle werden nie aufgeschoben.
- **depictSystem, depictSysDev, topology:** Der Scan bricht ab, es werden keine Dateien geschrieben. Die vorhandenen Dateien bleiben erhalten.

Im Listener-Modus steht der Zustand auf `<topic>/busguard` (retained), z. B. `{"state": "hold", "id": "0x69C", "sid": "0x76", "until": …}`. In Home Assistant oder ioBroker lässt sich damit anzeigen, dass open3e gerade pausiert. Mit dem Kommando `{"mode": "busguard-release"}` hebt man die Sperre vorzeitig auf, z. B. wenn die Inbetriebnahme abgeschlossen ist. Auf der Kommandozeile geht das mit `open3e --guard-release`.

Eine Sperre gilt für alle open3e-Prozesse auf demselben Rechner. Sie wird über die Datei `/tmp/open3e-busguard-<interface>.json` geteilt. Unter Docker sehen getrennte Container nicht dasselbe `/tmp`. Dort die Umgebungsvariable `OPEN3E_BUSGUARD_DIR` in allen Containern auf ein gemeinsam gemountetes Verzeichnis setzen.

Die Optionen sind auf der Seite [Kommandozeilen-Argumente](032-Command-Line-Arguments) beschrieben.

**Grenze:** Den ersten fremden Frame sieht der Guard nicht kommen. Eine einzelne Anfrage von open3e kann also noch zeitgleich mit dem Beginn einer Übertragung der Regelung gesendet werden. Der Guard ersetzt deshalb nicht die Empfehlungen unten.

## Empfehlungen

- **Vor Inbetriebnahme, Service-Arbeiten oder Software-Update open3e stoppen**, ebenso alle anderen Programme, die auf den CAN-Bus senden. Im Zweifel den Adapter abziehen.
- **Listener-Modus** (`-l`) statt einzelner Kommandozeilen-Aufrufe verwenden. Er beobachtet den Bus ununterbrochen.
- **Nur lesen**, am internen Bus keine Datenpunkte schreiben.
- **Nur die Regelung abfragen** (in der Regel 0x680), andere Einheiten, insbesondere die Außeneinheit, möglichst nicht.
- **Lange Abfrage-Intervalle** verwenden.

Wie für open3e generell gilt auch hier: Die Nutzung erfolgt ohne Gewähr (siehe [Lizenz](https://github.com/open3e/open3e/blob/master/LICENSE)). Die oben beschriebenen Risiken sollte man vor der Nutzung des internen Busses abwägen.

## Mitschnitte erstellen: so könnt ihr helfen

Wir wollen besser verstehen, was auf den Bussen der neuen Generation passiert, um open3e sicherer zu machen. Dafür brauchen wir Mitschnitte vom internen Bus (Stecker 72) und, falls vorhanden, auch vom externen Bus (Stecker 91).

Alle hier genannten Programme **senden nichts** auf den CAN-Bus, sie hören nur zu. Wer open3e oder andere Clients betreibt, stoppt diese für die Dauer des Mitschnitts.

### Rohdaten mit candump (bitte immer)

`candump` ist Teil von `can-utils` und auf den meisten open3e-Installationen bereits vorhanden (sonst `sudo apt install can-utils`).

    candump -l can0

Das schreibt alle Frames mit Zeitstempel in eine Datei `candump-<Datum>_<Uhrzeit>.log` im aktuellen Verzeichnis. Beenden mit `Strg+C`.

- Möglichst **mehrere Stunden** laufen lassen. Besonders wertvoll ist ein Mitschnitt, der eine Inbetriebnahme, einen Neustart der Anlage oder ein Software-Update enthält.
- Die Datei packen (`gzip candump-*.log`) und in der Diskussion anhängen. Dazu bitte angeben: Gerät, Stecker, Zeitraum und was in dieser Zeit an der Anlage passiert ist.

Diese Datei können wir später beliebig oft abspielen und mit allen unten genannten Werkzeugen auswerten.

### Live-Übersicht (optional)

Wer selbst mitschauen möchte, kann parallel zu candump eines dieser Werkzeuge nutzen. Beide lassen sich per `pip` in der open3e-Umgebung installieren und schreiben eine Zeile pro Ereignis:

- [udsdump](https://github.com/MyHomeMyData/udsdump) zeigt den UDS-Verkehr, eine Zeile pro Anfrage und Antwort:

      pip install udsdump
      udsdump --channel can0

- [e3candump](https://github.com/MyHomeMyData/e3candump) zeigt Collect-Botschaften und Service 77:

      pip install e3candump
      e3candump --channel can0

Auffälligkeiten gerne als Ausschnitt in die Diskussion posten. Den candump-Mitschnitt ersetzen diese Werkzeuge nicht, weil sie nur einen Teil der Botschaften zeigen.

### Listen-only (optional)

Auch im normalen Modus sendet der CAN-Adapter selbst keine Botschaften. Er quittiert aber, wie jeder Teilnehmer, empfangene Botschaften auf Hardware-Ebene. Das ist bei richtig eingestellter Bitrate unproblematisch.

Wer ganz sicher gehen will, schaltet den Adapter in den listen-only-Modus. Dann kann er gar nichts auf den Bus geben, auch nicht bei falscher Bitrate:

    sudo ip link set can0 down
    sudo ip link set can0 up type can bitrate 250000 listen-only on

Zurück in den normalen Modus:

    sudo ip link set can0 down
    sudo ip link set can0 up type can bitrate 250000 listen-only off

Hinweis für den externen Bus: Ist dort außer dem Adapter kein weiterer Teilnehmer angeschlossen, quittiert im listen-only-Modus niemand die Botschaften des Geräts. Es sendet sie dann ständig erneut. Das schadet dem Gerät nicht, der Mitschnitt enthält dann aber viele Wiederholungen. Am externen Bus ist der normale Modus daher meist die bessere Wahl.

### Für Entwickler: Mitschnitt abspielen

    sudo ip link add dev vcan0 type vcan && sudo ip link set vcan0 up
    canplayer -I candump-<Datum>_<Uhrzeit>.log vcan0=can0

Parallel laufen dann `udsdump --channel vcan0`, `e3candump --channel vcan0` oder E3onCAN auf `vcan0` mit den Original-Zeitabständen.
