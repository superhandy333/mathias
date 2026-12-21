# Element-Kontextmenüs im Simulationsmodus

Stand: 2026-12-20. Dieser Katalog übernimmt auf ausdrücklichen Benutzerauftrag
die im aktuellen Code vorhandenen Menüeinträge. Die Qualifikation ist verbindlich:
**BB = Bedienbefehl**, **SB = Simulationsbefehl**. Im Simulationsfenster steuert
die projektbezogene Ansichtoption `Simulationsbefehle` ausschließlich die
Sichtbarkeit der mit `SB` markierten Einträge. BB-Einträge und die bestehende
Ausführung der Befehle bleiben unverändert.

## Leseregeln und Quellen

- **Index** bezeichnet die vorhandene `CommandID`, nicht die laufende Menüposition.
  Er ist nur im Kontext des jeweiligen Elementtyps zu interpretieren.
- **Befehlskürzel** übernimmt die Menübeschriftung unverändert. `<Elementname>`
  steht für die dynamisch durch `getName()` gelieferte Beschriftung.
- **Beschreibung** übernimmt ausschließlich den Kommentar an der jeweiligen
  Einfügestelle. `—` bedeutet, dass dort kein Kommentar vorhanden ist.
- **Alle Elemente** bildet den gemeinsamen Anfang jedes Menüs. Die danach
  aufgeführten typspezifischen Einträge werden in ihrer Tabellenreihenfolge
  angehängt. Blindziele und Auflöseelemente übernehmen zusätzlich die
  Gleis-Einträge vor ihren eigenen Ergänzungen.
- `---` mit Index `0` ist eine Trennlinie, kein ausführbarer Befehl. Trennlinien
  werden nicht als SB qualifiziert. Nach dem Ausfiltern eines SB-Blocks werden
  führende, doppelte und abschließende Trennlinien entfernt.
- `WUE` wird bei Weichen nur bei gesetzter Simulationskennzeichnung eingefügt und
  steht unmittelbar unter `WUS`. Die Einstufung BB erweitert diese Sichtbarkeit nicht.

Bestandsquellen sind die Methoden `GetMenuItemList()` in
[LupeElement](../lupe/lupeelement.cpp), [LupeWeiche](../lupe/lupeweiche.cpp),
[LupeSignal](../lupe/lupesignal.cpp), [LupeGleis](../lupe/lupegleis.cpp),
[LupeBlind](../lupe/lupeblind.cpp) und [LupeAufloese](../lupe/lupeaufloese.cpp).
[LupeForm::ShowContextMenu](../lupeform.cpp) setzt die Liste in das sichtbare
Kontextmenü um. Der Code ist hier die ausdrücklich beauftragte Quelle des
Menüinventars; fachliche Wirkungen werden nicht aus den Kürzeln abgeleitet.
Die Qualifikation wird deshalb am jeweiligen Menüeintrag gesetzt und weder aus
Beschriftung noch aus einer globalen `CommandID` abgeleitet.

## Menükatalog

| Elementtyp | Index | Befehlskürzel | Qualifikation (BB/SB) | Beschreibung |
| --- | --- | --- | --- | --- |
| Alle Elemente | 1 | `<Elementname>` | BB | — |
| Alle Elemente | 2 | `BFS` | BB | Befahrbarkeitssperre |
| Alle Elemente | 3 | `BES` | SB | Besetzt |
| Alle Elemente | 9 | `Reset` | SB | — |
| Alle Elemente | 0 | `---` | BB | — |
| Weiche | 10 | `WU` | BB | — |
| Weiche | 11 | `WUS` | BB | — |
| Weiche | 23 | `WUE` | BB | — |
| Weiche | 12 | `AWU` | BB | — |
| Weiche | 0 | `---` | BB | — |
| Weiche | 13 | `Besetzt` | SB | — |
| Weiche | 14 | `Vs++` | SB | — |
| Weiche | 15 | `Vs--` | SB | — |
| Weiche | 16 | `Auffahren` | SB | — |
| Weiche | 0 | `---` | BB | — |
| Weiche | 17 | `BEAB None` | SB | — |
| Weiche | 18 | `BEAB Rangier` | SB | — |
| Weiche | 19 | `BEAB Zug` | SB | — |
| Weiche | 0 | `---` | BB | — |
| Weiche | 20 | `BEAC None` | SB | — |
| Weiche | 21 | `BEAC Rangier` | SB | — |
| Weiche | 22 | `BEAC Zug` | SB | — |
| Weiche | 0 | `---` | BB | — |
| Signal | 11 | `HaGT` | BB | — |
| Signal | 12 | `SS` | BB | — |
| Signal | 0 | `---` | BB | — |
| Signal | 13 | `HSV -3 Kennlicht` | SB | — |
| Signal | 14 | `HSV -2 freies RS` | SB | — |
| Signal | 15 | `HSV -1 RS mit Fahrstr` | SB | — |
| Signal | 16 | `HSV 0` | SB | — |
| Signal | 17 | `HSV 100` | SB | — |
| Signal | 0 | `---` | BB | — |
| Signal | 18 | `VSV 0` | BB | — |
| Signal | 19 | `VSV 100` | BB | — |
| Signal | 0 | `---` | BB | — |
| Signal | 20 | `ZS1` | BB | — |
| Signal | 0 | `---` | BB | — |
| Signal | 21 | `BEAA None` | SB | — |
| Signal | 22 | `BEAA Rangier` | SB | — |
| Signal | 23 | `BEAA Zug` | SB | — |
| Signal | 0 | `---` | BB | — |
| Signal | 24 | `BEAB None` | SB | — |
| Signal | 25 | `BEAB Rangier` | SB | — |
| Signal | 26 | `BEAB Zug` | SB | — |
| Signal | 0 | `---` | BB | — |
| Signal | 27 | `BEAF` | SB | — |
| Signal | 0 | `---` | BB | — |
| Signal | 28 | `FUEM None` | SB | — |
| Signal | 29 | `FUEM Rangier` | SB | — |
| Signal | 30 | `FUEM Zug_B` | SB | — |
| Signal | 31 | `FUEM Zug_R` | SB | — |
| Signal | 0 | `---` | BB | — |
| Signal | 32 | `ZIF None` | SB | — |
| Signal | 33 | `ZIF Rangier` | SB | — |
| Signal | 34 | `ZIF Zug` | SB | — |
| Gleis (auch Blindziel und Auflöseelement) | 11 | `BEA None` | BB | — |
| Gleis (auch Blindziel und Auflöseelement) | 12 | `BEA Rangier` | BB | — |
| Gleis (auch Blindziel und Auflöseelement) | 13 | `BEA Zug` | BB | — |
| Blindziel | 0 | `---` | BB | — |
| Blindziel | 14 | `ZIF None` | SB | — |
| Blindziel | 15 | `ZIF Rangier` | SB | — |
| Blindziel | 16 | `ZIF Zug` | SB | — |
| Auflöseelement | 0 | `---` | BB | — |
| Auflöseelement | 14 | `AUF true` | SB | — |
| Auflöseelement | 15 | `AUF false` | SB | — |
