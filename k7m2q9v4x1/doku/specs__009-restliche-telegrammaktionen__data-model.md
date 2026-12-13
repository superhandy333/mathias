# Data Model: Verbleibende Telegrammaktionen

## Übersicht

Das Feature ergänzt keine persistente Projektstruktur. Es verwendet bestehende
Laufzeitobjekte und beschreibt die Zustandsänderungen, anhand derer Kommandos
angenommen und Meldungen erzeugt werden.

## Entitäten

### Elementkommando

| Feld | Typ/Format | Regeln |
| --- | --- | --- |
| `id` | ganzzahlig | Muss ungleich `0`, kanonisch im Topic und in der aktiven Ziel-ID-Menge enthalten sein |
| `action` | ganzzahlig | Erlaubte neue Actions: 6, 7, 8, 13 |
| `value` | optional ganzzahlig | Für 6/7 genau `0` oder `1`; für 8/13 verboten |
| `generation` | nicht im Telegramm | Kennzeichnet die aktive Simulationsfreigabe |

**Beziehungen**: verweist anhand `id` auf ein vorhandenes `EstwElement`; Actions 7,
8 und 13 verlangen zusätzlich den Laufzeittyp `Signal`.

### Befahrbarkeitssperre

| Feld | Typ | Bedeutung |
| --- | --- | --- |
| Status | boolesch | `false` = BEFE, `true` = BEFS |

**Übergänge**:

- `false -> true`: M106 `1`
- `true -> false`: M106 `0`
- gleicher Zielwert: kein Übergang, keine Meldung

### Weichenbetriebszustand

| Feld | Typ | Meldung |
| --- | --- | --- |
| Motorlauf | `None`, `Linkslauf`, `Rechtslauf` | M103: `0`, `-1`, `1` |
| Verschlusszähler | nichtnegative ganze Zahl | M104 aus `0` gegenüber `>0` |
| Umstellsperre | boolesch | vorhandene M105 |
| Auffahrzustand | boolesch | vorhandene M102 |
| Stellung | Links/keine/Rechts | vorhandene M101 |

**Motorübergänge**:

- Motor aus -> Linkslauf: M103 `-1`
- Motor aus -> Rechtslauf: M103 `1`
- Linkslauf -> Rechtslauf oder umgekehrt: direkt neue M103
- jeder Motorlauf -> aus: M103 `0`
- Reset/Auffahren stoppen den Motor und melden `0` nur bei zuvor laufendem Motor

**Verschlussübergänge**:

- `0 -> positive Zahl`: M104 `1`
- positive Zahl -> andere positive Zahl: keine M104
- positive Zahl -> `0`: M104 `0`

### Signalbetriebszustand

| Feld | Typ/Werte | Meldung |
| --- | --- | --- |
| HSV | -3 bis 16 | M107 |
| VSV | 0 bis 16 | M108 |
| Wiederholungssperre | boolesch | M109 |
| Signalsperre | boolesch | M110 |
| Ersatzsignal | boolesch | M111 |

**Wichtige Beziehungen**:

- K7 ändert Signalsperre nur nach bestehender `Signal`-Prüfung.
- K8 fordert `Ersatzsignal=true` durch die bestehende Ersatzsignallogik an.
- K13 setzt HSV auf Halt `0`, VSV auf `0` und Ersatzsignal auf `false`; unabhängige
  Sperrzustände werden nicht gelöscht.
- Positive HSV-Anforderungen können die Wiederholungssperre setzen; Rücknahme
  nach Fahrstraßenauflösung kann sie entfernen. Jede echte Änderung wird als M109 gemeldet.

### Zustandsmeldung

| Feld | Typ/Format | Regeln |
| --- | --- | --- |
| `id` | ganzzahlig | Element-ID des geänderten Modells |
| `action` | ganzzahlig | M-Action aus Tabelle |
| `value` | ganzzahlig | Im Wertebereich des Zustands |

Die Meldung ist nur nach tatsächlichem Modellübergang zulässig. Ein Transportfehler
ändert den bereits erreichten Modellzustand nicht.

### Simulationssitzung

| Zustand | Verhalten |
| --- | --- |
| Aktiv | Broker nimmt freigegebene Actions an und modelliert Iständerungen |
| Beendet | Retainwerte und ausstehende Kommandos verfallen mit dem Broker |
| Neu geöffnet | neue Generation und Initialmeldungen; keine alten Werte oder Kommandos |

## Validierungsregeln

1. Topic und JSON müssen dieselbe `id` und `action` enthalten.
2. JSON-Felder sind exakt, zusätzliche oder doppelte Felder werden abgewiesen.
3. Werte müssen JSON-Ganzzahlen sein; Zeichenketten, Bool und Fließkomma sind ungültig.
4. Typfremde IDs werden anhand der Action-spezifischen ID-Menge abgewiesen.
5. Idempotente Ziele erzeugen keinen Callback.
6. Ein Callbackwert muss den intern gültigen Wertebereich besitzen.
7. Es gibt keine persistente Migration oder Veränderung des Projektformats.
