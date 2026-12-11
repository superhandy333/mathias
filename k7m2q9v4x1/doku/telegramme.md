# Telegramme für den MQTT-Datenaustausch

## Zweck und Geltungsbereich

Dieses Dokument ist die maßgebliche Spezifikation für das Verschicken von
Telegrammen zwischen estw3 und den angebundenen Programmen mittels MQTT.
Das hier festgelegte JSON-Format und die Aktionstabelle lösen das bisherige
Übertragungsformat ab. Das Dokument wird schrittweise um weitere Aktionen und
deren Beschreibungen ergänzt.

## Datenaustauschformat

Ein Telegramm ist ein JSON-Objekt mit folgenden Datenelementen:

| Datenelement | Bedeutung |
| --- | --- |
| `id` | Element-ID; identifiziert das betroffene Element. |
| `action` | Kennung der Aktion. |
| `value` | Optionaler Parameterwert der Aktion; in der Aktionstabelle als `parameter` aufgeführt. Dieses Datenelement darf je nach `action` fehlen. |

Beispiel: `id=123,action=1,value=1`.

Als JSON-Nutzlast:

```json
{"id":123,"action":1,"value":1}
```

Aktionen ohne Parameter werden ohne das Datenelement `value` übertragen.

## Kommandos und Meldungen

Action `1` ist ein **Kommando**: estw3 empfängt es und setzt die Markierung
des adressierten Elements im Simulationsmodus. Action `2` ist eine **Meldung**:
estw3 sendet den tatsächlich erreichten Markierungszustand des Elements.
Beide Actions gelten ausschließlich für vorhandene Signale und Blindziele der
aktiven Simulation (`ElementTypId::Signal` und `ElementTypId::Blindziel`).

Die Erweiterung wird in
[Elementmarkierungen per MQTT](../specs/003-element-markierungen/spec.md)
spezifiziert. Folgende Entscheidungen gelten für die geplante Erweiterung:

- Die MQTT-Markierung ist ein eigener, sichtbar erkennbarer Zustand unabhängig
  von der lokalen Fahrstraßenauswahl. Action `2` meldet ausschließlich diesen
  MQTT-Zustand. Auswahländerungen, Abbrechen und Verarbeiten ändern ihn nicht;
  MQTT-Kommandos verändern weder die lokale Auswahl noch den Verarbeiten-Button.
- Beide Actions verwenden nur `0` und `1`. „Markierung negieren“ entfällt
  vollständig; Parameter `2` ist unzulässig.
- Alle bestehenden anonym verbundenen Clients dürfen gültige Action-1-Kommandos
  senden. Ausschließlich dafür entfällt die bisherige Forderung nach Anmeldung
  und gesonderter Sendeberechtigung; siehe die dokumentierte Ausnahme in
  [MQTT.md](MQTT.md#vorbereitung-des-späteren-telegrammempfangs).
- Kommandotopic: `estw3/elemente/<id>/1`; Meldungstopic:
  `estw3/elemente/<id>/2`. ID und Action in Topic und Nutzlast stimmen überein.
  Retained Kommandos werden nicht ausgeführt oder gespeichert.

Der Empfangspfad ist noch nicht implementiert. Die bestehenden Signal-Topics
und deren Versandregeln bleiben unverändert.

## Aktionen

Jede Aktion hat die in der Tabelle angegebene Nummer. Parameter-Varianten
desselben Namens behalten dieselbe Action.
Parameter und Beschreibungen entsprechen der gelieferten Tabelle; leere Angaben
bleiben leer. Weitere Einträge und Ergänzungen folgen.

| action | Name | parameter | beschreibung |
| --- | --- | --- | --- |
| 0 | GetStatus |  | Aktuellen Status anfordern |
| 1 | Markierung | 0 | Markierung entfernen |
| 1 | Markierung | 1 | Markierung setzen |
| 2 | Markiert | 0 | nicht markiert |
| 2 | Markiert | 1 | markiert |
| 3 | WUL | -1 | Weiche nach links umstellen |
| 4 | WU | 0 | Weiche umstellen |
| 5 | WUR | 1 | Weiche nach rechts umstellen |
| 6 | Stellung | -1 | Weiche Endlage links |
| 6 | Stellung | 0 | Weiche keine Endlage |
| 6 | Stellung | 1 | Weiche Endlage rechts |
| 7 | AUFF |  | Weiche auffahren |
| 8 | Aufgefahren | 0 | Weiche ist nicht (mehr) aufgefahren |
| 8 | Aufgefahren | 1 | Weiche ist aufgefahren |
| 9 | AWU |  | Aufgefahrene Weiche umstellen |
| 10 | Fest | 0 | Element ist nicht festgelegt |
| 10 | Fest | 1 | Element ist festgelegt |
| 11 | Motorlauf | -1 | Linkslauf |
| 11 | Motorlauf | 0 | kein Motorlauf |
| 11 | Motorlauf | 1 | Rechtslauf |
| 13 | Verschluss | 0 | Unverschlossen |
| 13 | Verschluss | 1 | Verschlossen |
| 14 | WUS | 1 | Weiche gegen Umstellen sperren |
| 15 | WUE | 0 | Weiche zum Umstellen entsperren |
| 16 | Umstellsperre | 0 | Weiche ist entsperrt |
| 16 | Umstellsperre | 1 | Weiche ist gesperrt |
| 17 | BEFE | 0 | Befahrbarkeitssperre entsperren |
| 18 | BEFS | 1 | Befahrbarkeitssperre setzen |
| 19 | Befahrbarkeitssperre | 0 | Keine Befahrbarkeitssperre gesetzt |
| 19 | Befahrbarkeitssperre | 1 | Befahrbarkeitssperre gesetzt |
| 20 | HSV | V | Hauptsignalgeschwindigkeit |
| 21 | VSV | V | Vorsignalgeschwindigkeit |
| 22 | WSP | 0 | Wiederholungssperre ist nicht gesetzt |
| 22 | WSP | 1 | Wiederholungssperre ist gesetzt |
| 23 | HAGT |  | HAGT Signal auf Halt |
| 24 | SE | 0 | Signal entsperren |
| 25 | SS | 1 | Signal sperren |
| 26 | Signalsperre | 0 | Signal ist entsperrt |
| 26 | Signalsperre | 1 | Signal ist gesperrt |
| 27 | Ersatzsignal | 0 | Ersatzsignal ist aus |
| 27 | Ersatzsignal | 1 | Ersatzsignal ist ein |
| 28 | EE | 1 | Ersatzsignal ein |
| 29 | ELDG |  | Elementdatenspeicher anfordern |

## Topics und gespeicherte Signalzustände

Signalzustände werden auf `estw3/signale/<id>/<action>` gesendet. Die beiden
Topicsegmente enthalten die dezimale Element-ID und Aktionsnummer und müssen
mit `id` und `action` der JSON-Nutzlast übereinstimmen.

| Signalwert | Topic für Element 123 | Nutzlastbeispiel |
| --- | --- | --- |
| HSV | `estw3/signale/123/20` | `{"id":123,"action":20,"value":6}` |
| VSV | `estw3/signale/123/21` | `{"id":123,"action":21,"value":10}` |

Je Element und Action bleibt der letzte Zustand unabhängig mit Retain gespeichert.
Ein neues Abonnement beider Topics liefert beide letzten Werte mit RETAIN, ohne
eine Änderung oder die nächste Fünf-Sekunden-Wiederholung abzuwarten. Die
regelmäßige Wiederholung sendet beide Werte auf ihren jeweiligen Topics.

Der Filter für alle Signalzustände lautet `estw3/signale/+/+`; für alle
Signalzustände von Element `123` lautet er `estw3/signale/123/+`. Der bisherige
Filter `estw3/signale/+` muss angepasst werden. Das bisherige gemeinsame Topic
`estw3/signale/<id>` wird abgelöst; dort erfolgt kein paralleler Versand.

## Ablösung des bisherigen Telegrammvertrags

Der bisherige SignalPanel-Vertrag in
[MQTT.md, Telegrammvertrag](MQTT.md#telegrammvertrag) mit den Feldern
`element_id`, `hsv` und `vsv` ist als Nutzlastformat abgelöst. Für den Versand
gelten ausschließlich `id`, `action` und gegebenenfalls `value` gemäß diesem
Dokument. Ein paralleler Versand des alten Formats ist nicht vorgesehen.

Die bisher zusammen übertragenen Signalgeschwindigkeiten werden als einzelne
Telegramme gesendet: HSV mit Action `20`, VSV mit Action `21`. Der jeweilige
tatsächliche Geschwindigkeitswert wird als JSON-Ganzzahl in `value` übertragen;
`V` in der Tabelle ist ein Platzhalter für diesen Wert.

Beispiel für Element `123` mit HSV `6` und VSV `10`:

```json
{"id":123,"action":20,"value":6}
{"id":123,"action":21,"value":10}
```

Die Zahlen der Aktionstabelle sind verbindlich.
Empfänger müssen das neue Format unterstützen. Eingehende Steuertelegramme
werden durch diese Versandvorgabe nicht freigegeben.

Der estw3-Signalversand ist im Quellcode auf dieses Format und die getrennten
Action-Topics umgestellt. Die bestehenden Signal-Callbacks und fachlichen
Signalprüfungen bleiben erhalten. Die erste Ausgabe umfasst beide Werte,
spätere Änderungsausgaben nur die tatsächlich geänderten Werte. Beide Werte
bleiben unabhängig gespeichert und werden regelmäßig wiederholt.

Stand 2026-12-06: Die zugehörigen Regressionen sind ergänzt, Build und
Laufzeitabnahme stehen noch aus und werden vom Benutzer durchgeführt.

## Zuordnung Action zu Elementtyp (unfertig)

Kommando (K): estw3 empfängt von der Peripherie.
Meldung (M): estw3 sendet an die Peripherie.

| Art | Action | Name                 | Elementtypen      |
|-----|-------:|----------------------|-------------------|
| K   | 0      | GetStatus            | alle              |
| K   | 1      | Markierung           | Signale, Blindziel |
| M   | 2      | Markiert             | Signale, Blindziel |
| K   | 3      | WUL                  | Weiche            |
| K   | 4      | WU                   | Weiche            |
| K   | 5      | WUR                  | Weiche            |
|     | 6      | Stellung             | Weiche            |
|     | 7      | AUFF                 | Weiche            |
| K   | 8      | Aufgefahren          | Weiche            |
| K   | 9      | AWU                  | Weiche            |
| M   | 10     | Fest                 | Weiche            |
| M   | 11     | Motorlauf            | Weiche            |
|     | 13     | Verschluss           | Weiche            |
|     | 14     | WUS                  | Weiche            |
|     | 15     | WUE                  | Weiche            |
|     | 16     | Umstellsperre        | Weiche            |
|     | 17     | BEFE                 | alle              |
|     | 18     | BEFS                 | alle              |
|     | 19     | Befahrbarkeitssperre | alle              |
|     | 20     | HSV                  | Signal            |
|     | 21     | VSV                  | Signal            |
|     | 22     | WSP                  | Signal            |
|     | 23     | HAGT                 | Signal            |
|     | 24     | SE                   | Signal            |
|     | 25     | SS                   | Signal            |
|     | 26     | Signalsperre         | Signal            |
|     | 27     | Ersatzsignal         | Signal            |
|     | 28     | EE                   | Signal            |
|     | 29     | ELDG                 | alle              |
