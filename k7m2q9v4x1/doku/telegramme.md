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

Action `1` ist ein **Kommando**: estw3 empfängt es und setzt oder entfernt die
Fahrstraßenauswahlmarkierung des adressierten Elements im Simulationsmodus.
Action `100` ist eine **Meldung**: estw3 sendet den tatsächlich erreichten
Fahrstraßenauswahlzustand des Elements.
Beide Actions gelten ausschließlich für vorhandene Signale und Blindziele der
aktiven Simulation (`ElementTypId::Signal` und `ElementTypId::Blindziel`).

Die Erweiterung wurde in
[Elementmarkierungen per MQTT](../specs/003-element-markierungen/spec.md)
eingeführt und durch
[Fahrstraßenauswahlmarkierung](../specs/013-fahrstrassenauswahl-markierung/spec.md)
auf denselben Zustand wie die lokale Fahrstraßenauswahl ausgerichtet. Folgende
Entscheidungen gelten:

- K1 und die lokale Simulationsauswahl verändern denselben fachlichen
  Fahrstraßenauswahlzustand. Action `100` meldet ausschließlich diesen Zustand.
  Lokales Setzen/Entfernen, K1, Abbrechen, Verarbeiten und Reset verändern M100
  nur bei einem tatsächlichen Zustandswechsel.
- Die Fahrstraßenauswahl ist unabhängig von der allgemeinen Elementmarkierung,
  insbesondere den Kreis- und Rollendarstellungen im Edit- und
  Fahrstraßen-Editmodus. Das Entfernen einer Markierungsart verändert die andere
  nicht.
- Beide Actions verwenden nur `0` und `1`. „Markierung negieren“ entfällt
  vollständig; Parameter `2` ist unzulässig.
- Alle bestehenden anonym verbundenen Clients dürfen gültige Action-1-Kommandos
  senden. Ausschließlich dafür entfällt die bisherige Forderung nach Anmeldung
  und gesonderter Sendeberechtigung; siehe die dokumentierte Ausnahme in
  [MQTT.md](MQTT.md#vorbereitung-des-späteren-telegrammempfangs).
- Kommandotopic: `estw3/elemente/<id>/1`; Meldungstopic:
  `estw3/elemente/<id>/100`. ID und Action in Topic und Nutzlast stimmen überein.
  Retained Kommandos werden nicht ausgeführt oder gespeichert.
- Ein formal gültiges K1 für eine vorhandene ID eines anderen Elementtyps wird
  fachlich abgewiesen, ohne Element-, Auswahl- oder Markierungszustand zu ändern.
  Die Antwort erfolgt als M999 mit `value=2` und `command_action=1`; unbekannte
  IDs behalten M999 mit `value=1`.

Der Empfangspfad ist implementiert. Die bestehenden Signal-Topics und deren
Versandregeln bleiben unverändert.

## Aktionen

Jede Aktion hat die in der zugehörigen Tabelle angegebene Nummer. Kommandos sind
fortlaufend ab `0`, Meldungen fortlaufend ab `100` nummeriert. Die
Action-Nummern sind über beide Tabellen hinweg eindeutig. Parameter-Varianten
desselben Namens behalten dieselbe Action.
Die Parameter werden gemeinsam mit ihrer Bedeutung angegeben; leere Angaben
bleiben leer. Weitere Einträge und Ergänzungen folgen.

### Kommandos

estw3 empfängt Kommandos (K) von der Peripherie.

| Art | Action | Name | Parameter | Beschreibung | Elementtypen |
| --- | --- | --- | --- | --- | --- |
| K | 0 | GetStatus |  | Aktuellen Status anfordern | alle |
| K | 1 | Fahrstraßenauswahlmarkierung | 0: Auswahlmarkierung entfernen<br>1: Auswahlmarkierung setzen |  | Signale, Blindziel |
| K | 2 | Weiche umstellen | -1 WUL: nach links umstellen<br>0 WU: umstellen<br>1 WUR: nach rechts umstellen |  | Weiche |
| K | 3 | Weiche auffahren |  | AUFF | Weiche |
| K | 4 | Aufgefahrene Weiche umstellen |  | AWU | Weiche |
| K | 5 | Umstellsperre sperren/entsperren | 0 WUE: Weiche zum Umstellen entsperren<br>1 WUS: Weiche gegen Umstellen sperren |  | Weiche |
| K | 6 | Befahrbarkeitssperre sperren/entsperren | 0 BEFE: entsperren<br>1 BEFS: setzen |  | alle |
| K | 7 | Signalsperre sperren/entsperren | 0 SE: Signal entsperren<br>1 SS: Signal sperren |  | Signal |
| K | 8 | Ersatzsignal ein |  | Ersatzsignal ein | Signal |
| K | 10 | Besetzt | 0: frei<br>1: besetzt | Belegungszustand im Simulationsmodus setzen | alle |
| K | 13 | HAGT |  | Signal auf Halt stellen bzw. Ersatzsignal löschen | Signal |

### Meldungen

estw3 sendet Meldungen (M) an die Peripherie.

| Art | Action | Name | Parameter | Beschreibung | Elementtypen |
| --- | --- | --- | --- | --- | --- |
| M | 100 | Für Fahrstraße ausgewählt | 0: nicht ausgewählt<br>1: ausgewählt |  | Signale, Blindziel |
| M | 101 | Stellung | -1: Weiche Endlage links<br>0: Weiche keine Endlage<br>1: Weiche Endlage rechts |  | Weiche |
| M | 102 | Aufgefahren | 0: Weiche ist nicht (mehr) aufgefahren<br>1: Weiche ist aufgefahren |  | Weiche |
| M | 103 | Motorlauf | -1: Linkslauf<br>0: kein Motorlauf<br>1: Rechtslauf |  | Weiche |
| M | 104 | Verschluss | 0: Weiche ist unverschlossen<br>1: Weiche ist verschlossen |  | Weiche |
| M | 105 | Umstellsperre | 0: Weiche ist entsperrt<br>1: Weiche ist gesperrt |  | Weiche |
| M | 106 | Befahrbarkeitssperre | 0: Keine Befahrbarkeitssperre gesetzt<br>1: Befahrbarkeitssperre gesetzt |  | alle |
| M | 107 | Hauptsignalgeschwindigkeit | -3..16: HSV |  | Signal |
| M | 108 | Vorsignalgeschwindigkeit | 0..16: VSV |  | Signal |
| M | 109 | Wiederholungssperre | 0: Wiederholungssperre ist nicht gesetzt<br>1: Wiederholungssperre ist gesetzt |  | Signal |
| M | 110 | Signalsperre | 0: Signal ist entsperrt<br>1: Signal ist gesperrt |  | Signal |
| M | 111 | Ersatzsignal | 0: Ersatzsignal ist aus<br>1: Ersatzsignal ist ein |  | Signal |
| M | 112 | Besetzt | 0: frei<br>1: besetzt | Tatsächliche Änderung des Belegungszustands melden | alle |

## Belegungszustand: K10 und M112

K10 „Besetzt“ setzt im Simulationsmodus den Belegungszustand des adressierten
Elements: `value=0` bedeutet frei, `value=1` bedeutet besetzt. Das Kommando gilt
für alle vorhandenen Elemente der aktiven Simulation, unabhängig vom Elementtyp.
Der Wert ist ein gerichteter Zielzustand, keine Umschaltung. Andere Werte oder
ein fehlender Parameter sind unzulässig.

M112 „Besetzt“ meldet den tatsächlich geänderten Belegungszustand desselben
Elements mit `value=0` für frei beziehungsweise `value=1` für besetzt. Jede
tatsächliche Änderung erzeugt eine Änderungsmeldung, unabhängig davon, ob K10,
eine lokale Bedienung, eine interne Frei-/Besetztmeldung oder Reset die Änderung
ausgelöst hat. Wiederholtes Setzen desselben Zustands erzeugt keine zusätzliche
Änderungsmeldung. Die bestehende Belegungs- und Fahrstraßenlogik verarbeitet den
Zustand unverändert weiter.

Kommandotopic ist `estw3/elemente/<id>/10`, Meldungstopic ist
`estw3/elemente/<id>/112`. ID und Action in Topic und JSON-Nutzlast müssen
übereinstimmen. Beispiel für Element 123:

```json
{"id":123,"action":10,"value":1}
{"id":123,"action":112,"value":1}
```

Für K10 dürfen dieselben anonym verbundenen Clients wie bei den bestehenden
freigegebenen Kommandos senden; die Empfangsfreigabe wird gezielt um K10
erweitert. Retained Kommandos werden weder ausgeführt noch gespeichert. M112
ist ausschließlich eine ausgehende Meldung. Ihr letzter gemeldeter Zustand
bleibt je Element und Action innerhalb der Simulationssitzung retained
gespeichert; eine periodische Wiederholung ist nicht vorgesehen.
Ein formal gültiges K10 mit unbekannter Element-ID wird entsprechend
[Feature 010](../specs/010-mqtt-fachablehnung/spec.md) transportseitig angenommen
und separat mit M999 (`value=1`, `command_action=10`) fachlich abgewiesen.

Die Erweiterung ist in [Feature 011](../specs/011-besetzt-k10-m112/spec.md)
spezifiziert. Stand 2026-12-14: Die Erweiterung ist implementiert. Der separate
Anwendungsbuild und sieben automatisierte Laufzeittests sind bestanden;
die externe/UI-Abnahme bleibt offen. Einzelheiten stehen im
[Prüfstand](../specs/011-besetzt-k10-m112/quickstart.md#abschließender-prüfstand-2026-12-14).

## Topics und gespeicherte Signalzustände

Signalzustände werden auf `estw3/signale/<id>/<action>` gesendet. Die beiden
Topicsegmente enthalten die dezimale Element-ID und Aktionsnummer und müssen
mit `id` und `action` der JSON-Nutzlast übereinstimmen.

| Signalwert | Topic für Element 123 | Nutzlastbeispiel |
| --- | --- | --- |
| HSV | `estw3/signale/123/107` | `{"id":123,"action":107,"value":6}` |
| VSV | `estw3/signale/123/108` | `{"id":123,"action":108,"value":10}` |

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
Telegramme gesendet: HSV mit Action `107`, VSV mit Action `108`. Der jeweilige
tatsächliche Geschwindigkeitswert wird als JSON-Ganzzahl in `value` übertragen;
`V` in der Tabelle ist ein Platzhalter für diesen Wert.

Beispiel für Element `123` mit HSV `6` und VSV `10`:

```json
{"id":123,"action":107,"value":6}
{"id":123,"action":108,"value":10}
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
