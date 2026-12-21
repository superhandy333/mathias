# Untersuchung und Entwurfsentscheidungen: Simulationsbefehle sichtbar steuern

Bezug: [spec.md](spec.md), [plan.md](plan.md). Der vorhandene Katalog und Code werden als Istbestand untersucht.

## 1. Maßgebliche BB/SB-Quelle

**Decision**: Die konkreten `SB`-Zellen der aktuellen Katalogtabelle sind maßgeblich. Die ältere pauschale „alle BB“-Aussage wird für dieses Feature nicht als Laufzeitquelle verwendet.

**Rationale**: Der Benutzer hat diesen Widerspruch am 2026-12-20 ausdrücklich entschieden. Eine Caption-basierte Annahme wäre unzuverlässig und würde spätere Katalogänderungen nicht nachvollziehbar übernehmen.

**Alternatives considered**: Alle Einträge als BB behandeln würde die Option wirkungslos machen. Eine neue fachliche Liste unabhängig vom Katalog zu erfinden würde Duplikate und Abweichungen erzeugen.

## 2. Qualifikation im Menüwert

**Decision**: `LupeMenuItem` um eine projektinterne, standardmäßig nicht-SB gesetzte Qualifikation erweitern. SB wird nur an den ausdrücklich belegten Erzeugungsstellen gesetzt.

**Rationale**: Der Bestandsdialog baut `std::vector<LupeMenuItem>` typbezogen auf. Qualifikation direkt am Menüwert erlaubt einen zentralen Filter im `LupeForm` und vermeidet eine zweite Tabelle aus Beschriftungen oder CommandIDs.

**Alternatives considered**: Caption-/CommandID-Mengen im `ShowContextMenu` definieren; IDs wie 13 kollidieren zwischen Signal und Weiche und würden typabhängige Sonderlogik benötigen. Stringfilter könnten Beschriftungsänderungen falsch erfassen.

## 3. Verbindliche SB-Menge

**Decision**: Stand 2026-12-21 gilt die aktualisierte Katalogtabelle mit 35 expliziten SB-Einträgen:

- Alle Elemente: `Reset` (ID 9)
- Weiche: `Besetzt` (ID 13), `Vs++` (ID 14), `Vs--` (ID 15), `Auffahren` (ID 16), `BEAB None` (ID 17), `BEAB Rangier` (ID 18), `BEAB Zug` (ID 19), `BEAC None` (ID 20), `BEAC Rangier` (ID 21), `BEAC Zug` (ID 22)
- Signal: `HSV -3 Kennlicht` (ID 13), `HSV -2 freies RS` (ID 14), `HSV -1 RS mit Fahrstr` (ID 15), `HSV 0` (ID 16), `HSV 100` (ID 17), `BEAA None` (ID 21), `BEAA Rangier` (ID 22), `BEAA Zug` (ID 23), `BEAB None` (ID 24), `BEAB Rangier` (ID 25), `BEAB Zug` (ID 26), `BEAF` (ID 27), `FUEM None` (ID 28), `FUEM Rangier` (ID 29), `FUEM Zug_B` (ID 30), `FUEM Zug_R` (ID 31), `ZIF None` (ID 32), `ZIF Rangier` (ID 33), `ZIF Zug` (ID 34)
- Blindziel: `ZIF None` (ID 14), `ZIF Rangier` (ID 15), `ZIF Zug` (ID 16)
- Auflöseelement: `AUF true` (ID 14), `AUF false` (ID 15)

**Rationale**: Der Benutzerauftrag vom 2026-12-21 ist die ausdrückliche fachliche Freigabe der 23 neuen SB-Zuordnungen. Die ältere Liste mit zwölf Einträgen ist ersetzt. `BES`, `WUE`, `HaGT`, `SS`, `VSV`, `ZS1` und die Gleis-BEA-Einträge bleiben BB. Trennlinien sind keine Befehle.

**Alternatives considered**: Eine Einstufung weiterer Einträge allein nach Wirkung oder Beschriftung bleibt ausgeschlossen.

## 4. Filterzeitpunkt

**Decision**: Beim Erzeugen jedes Popups `element->GetMenuItemList()` anhand der aktuellen Option filtern. Keine gefilterte Liste speichern.

**Rationale**: Das entspricht der vorhandenen unmittelbaren Menüanwendung und berücksichtigt Umschalten vor dem nächsten Öffnen. Laufende Menüs werden durch Win32 ohnehin nicht dynamisch umgebaut.

**Alternatives considered**: Beim Umschalten alle Listen neu vorbereiten erfordert gespeicherte Zustandlisten pro Element und birgt Inkonsistenzen bei Elementersetzung. Callback-/Datenmodelländerungen sind unnötig.

## 5. Trennlinien

**Decision**: SB-Filterung aus der ungefilterten Reihenfolge vornehmen. Trennlinien nur darstellen, wenn zwischen ihnen mindestens ein sichtbarer regulärer/SB-Eintrag verbleibt; führende, doppelte und abschließende Separatoren entfernen.

**Rationale**: Die Weichenliste trennt mehrere SB-Blöcke. Reines Entfernen einzelner SB-Zeilen kann leere oder doppelte Separatoren hinterlassen und die reguläre Bedienstruktur beeinträchtigen.

**Alternatives considered**: Alle Trennlinien unverändert lassen wäre funktional harmlos, aber visuell unverständlich und verletzt die Forderung unveränderte BB-Menüstruktur.

## 6. View-Option und Persistenz

**Decision**: Eigener anhakbarer `Ansicht`-Eintrag `Simulationsbefehle`, KVS-Schlüssel `simulation_commands_visible`, Default `false`, projektbezogener Präfix über `getViewOptionKey`.

**Rationale**: Das ist dieselbe Struktur wie `frame_visible` und andere Sichtoptionen. `false` entspricht den sicherheitsnahen Sonderansichten.

**Alternatives considered**: Globaler KVS-Schlüssel würde unterschiedliche Projekte koppeln. Default `true` würde zusätzliche Zustandsmanipulationen bei Neuinstallation ungefragt einblenden.

## 7. Lebenszyklus

**Decision**: Option beim Menü erstellen zunächst mit Default false anlegen, in `loadViewOptions` restaurieren, beim Klick und Fensterabschluss speichern. Contextmenu-Filter liest bei jedem Öffnen den Menüzustand.

**Rationale**: `saveViewOptions` wird bereits bei Klicks und Destruktion aufgerufen. Ein zusätzlicher KVS-Schlüssel folgt exakt diesem Lebenszyklus.

**Alternatives considered**: Persistenz nur im Destruktor würde abrupten Schließvorgang beziehungsweise sofortige Testprüfung schlechter abdecken. Separate Datei oder Projektstammdaten sind nicht erforderlich.

## 8. Teststrategie

**Decision**: Bestehende Lupe-/Weichenmenütests erweitern:

- Menülisten von `LupeElement`, `LupeWeiche`, `LupeSignal` gegen SB-Matrix prüfen.
- Filterfunktion in testbare projektinterne Form extrahieren oder über vorhandenen Fensterpfad prüfen.
- Option default/load/save mit zwei Projekt-IDs und KVS-Verhalten prüfen.
- Manuelle Prüfung des tatsächlichen Popups für alle Elementtypen, insbesondere Trennlinien.

**Rationale**: Die vorhandenen Menüliste-Methoden sind ohne vollständige GUI testbar. Persistenz und Win32-Popup-Darstellung benötigen vorhandene Form-/MRDB- beziehungsweise manuelle Abnahme.

**Alternatives considered**: Nur Popup-Screenshots wären brüchig und nicht als vollständige SB-Matrix geeignet.

## Ergebnis

Keine offenen technischen oder fachlichen Klärungen. Umsetzung bleibt auf Menümetadaten, Popupfilter und eine vorhandene KVS-View-Option beschränkt.
