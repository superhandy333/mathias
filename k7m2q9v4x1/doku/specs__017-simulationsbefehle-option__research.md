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

**Decision**: Genau die folgenden Einträge qualifizieren:

- Allgemein: `Reset` ID 9
- Weiche: `Besetzt` 13, `Vs++` 14, `Vs--` 15, `Auffahren` 16, `BEAB None/Rangier/Zug` 17–19, `BEAC None/Rangier/Zug` 20–22
- Signal: `HSV -3 Kennlicht` 13

**Rationale**: Diese Menge folgt direkt dem aktuellen Menükatalog. Alle anderen Einträge bleiben BB, einschließlich `WUE`, `HaGT`, übriger Signalwert-Funktionen, Gleis-/Blindziel-/Auflöseelement-Befehle und Trennlinien.

**Alternatives considered**: `BES`, `HSV 0`, `VSV` oder andere Zustandssetter wegen ihrer Wirkung als SB einstufen ist ausdrücklich nicht beauftragt.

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
