# Datensatzdetails

In **Elementtypen**, **Elemente**, **Fahrstrassen**,
**Fahrstrassenelementtypen** und **Fahrstrassenelemente** öffnet ein Doppelklick
auf eine belegte Zeile das `DetailForm`. Dies gilt auch für die Elemente- und
Fahrstrassenlisten im Projektfenster. Die angeklickte Zeile liefert ihre stabile
`rowID`; ein leerer Bereich öffnet kein Fenster, selbst wenn noch eine Zeile
ausgewählt ist. Meldungslisten benötigen keinen Detailhandler.

Das PropertyGrid zeigt Feldname und aktuellen Wert. Primärschlüssel und
Referenz-IDs sind entsprechend beschriftet. Schreibgeschützte Eigenschaften
erscheinen grau und lassen sich weder per Maus noch per F2/Enter ändern.
Lange Datensätze, insbesondere Fahrstrassen einschließlich sämtlicher
Zuordnungsfelder, lassen sich mit Scrollleiste, Mausrad und Pfeiltasten ansehen.
Die bestehende Typsemantik des Grids gilt weiterhin: Text, Integer, Decimal,
Bool und ComboBox. Die Liste **Projekte** öffnet beim Doppelklick direkt den
Dialog **Projekt** mit Stammdaten, Kennzahlen und den Modus-Buttons.
Die globale und projektspezifische Fahrstraßenliste enthält zwischen `FS-ID`
und `Bezeichnung` die reine Anzeigespalte `Typ`. Sie zeigt `Rangier` für
Typ-ID 1 und `Zug` für Typ-ID 2. Die Spalte verändert weder Auswahl,
Doppelklick, Filter, Persistenz noch Detailbearbeitung; die stabile Fahrstraßen-ID
bleibt `RowID`.
Projektstammdaten werden dort gemeinsam über **Speichern** übernommen; die
übrigen Detailfenster speichern weiterhin jede gültige Eigenschaft sofort.

## Bearbeitbare Felder

| Datensatz | Bearbeitbar bei MariaDB/MRDB | Schreibgeschützt |
|---|---|---|
| Projekt (im Dialog `Projekt`, gemeinsam speichern) | Bezeichnung, Beschreibung | ID und Kennzahlen; Referenzen aus Elementen und Fahrstrassen bleiben unverändert |
| Elementtyp/Fahrstrassenelementtyp | keine | vollständiger Typkatalog; fachlich feste Kategorien |
| Element | Bezeichnung, Beschreibung, Unterelementart, Rotation, Gespiegelt, zum Elementtyp passende Programmfälle | ID, Projekt-ID, Elementtyp-ID, Rasterkoordinaten und nicht passende Programmfälle; Topologieänderungen erfolgen im spezialisierten Editmodus |
| Fahrstrasse | Bezeichnung, Beschreibung, Typ 1/2 | ID, Projekt-ID, zugehörige Zuordnungen; neue/löschbare Zuordnungen werden im FS-Edit-Modus verwaltet |
| Fahrstrassenelement | Fahrstrassenelementtyp-ID, Sollstellung | ID, Fahrstrassen-ID und Element-ID; eine andere Elementverknüpfung erfordert eine neue Zuordnung |

Alle neun Programmfälle eines Elements werden angezeigt. Bearbeitbar sind
`PR/PZ` für Gleise, `PSSL/PSSR` für Weichen, `PRS/PRZ/PZS/PZZ/PZSP` für
Signale und `PRZ/PZZ` für Blindziele. Auflöseelemente besitzen keine
bearbeitbaren Programmfälle. CSV bleibt in der Detailbearbeitung vollständig lesend.
Bei MRDB wird zusätzlich der Tabellenschreibschutz berücksichtigt; für
Fahrstrassen und ihre Elemente müssen beide Fahrstrassentabellen schreibbar sein.

## Übernahme und Speicherung

**In den PropertyGrid-Detailfenstern wird jede gültige Eigenschaftsänderung sofort gespeichert.** Das Fenster
kennzeichnet diesen Modus im Titel mit „sofort speichern“. Enter beziehungsweise
das Verlassen des Eingabefeldes beendet die Eingabe; Escape verwirft die noch
nicht übernommene Eingabe. Schließen beendet eine laufende Eingabe ebenfalls.
Bereits gespeicherte Änderungen bleiben beim Schließen erhalten.
Ein einzelner Klick auf **Schließen** beendet die laufende Grid-Eingabe und
schließt das Fenster. Bei einem Fokuswechsel bleibt der Fokus auf dem
angeklickten Button; das Grid darf den begonnenen Klick nicht abbrechen.

Die Änderung wird zunächst an einer Kopie geprüft. Für Elemente gelten die
vorhandenen Elementregeln, einschließlich Pflichttexten, Textlängen (50/254),
Eindeutigkeit, Rotation und Unterelementart. Fahrstrassendetails und Änderungen
von Rolle/Sollstellung verwenden `FahrstrassenEditor` mit denselben Regeln wie
der spezialisierte Editor. Technische IDs und geschützte Felder werden auch im
ESTW-Änderungspfad abgewehrt, unabhängig vom Grid-Schreibschutz.

Die vorhandene vollständige Fahrstrassenprüfung bleibt aktiv. Unvollständige
oder fachlich fehlerhafte Fahrstrassen erzeugen wie im FS-Edit-Modus Warnungen
und dürfen als Projektierungsstand gespeichert werden. Ungültige einzelne
Eingaben (etwa Rolle Auflöseelement an einem Signal oder Sollstellung 17)
werden vorher abgewiesen.

`persistProjectDetails`, `persistElementChanges` und `persistFahrstrassenChanges` übernehmen
die vollständige Speicherung: MariaDB mit Transaktion und Konfliktprüfung,
MRDB mit bestehender Zugriffssperre und Rücksicherung. Erst bei erfolgreicher
Speicherung werden die vorbereiteten Arbeitsdaten einschließlich des bestehenden
`FullProjekt`-Caches ausgetauscht. Dessen Objektadresse bleibt erhalten.
Ungültige Eingaben und fehlgeschlagene Speicherung lassen Arbeitsmodell und
Liste unverändert; das Grid stellt den letzten angenommenen Wert wieder her.

Die aufrufende Liste ersetzt anschließend ihre Zeilen über
`replaceListViewRows`. Spalten, Spaltenbreiten, Filtereingaben und bereits
angewendete Filter bleiben erhalten; die Auswahl wird über `rowID`
wiederhergestellt, sofern die Zeile noch sichtbar ist. Erfüllt eine geänderte
Zeile den Filter nicht mehr, verschwindet sie korrekt. Ein eingegebener,
noch nicht mit Enter angewendeter Filter wird nicht versehentlich angewendet.

## Architektur und geänderte Dateien

Win32Form enthält eine projektunabhängige `DetailForm` in `dataform.h/.cpp`,
den optionalen Feldschreibschutz `Property::readOnly`, optionales Grid-Scrolling,
`finishPropertyGridEdit` und `replaceListViewRows` in `win32form.h/.cpp`.
Der Änderungs-Callback erhält Eigenschaftsname und Grid-Daten; eine Exception
weist die Änderung ab. Bestehende Grids bleiben standardmäßig bearbeitbar und
ohne Scrolling. Die ListView-Doppelklickverarbeitung liest den Schlüssel der
tatsächlich angeklickten Zeile aus `lParam` statt aus einer alten Auswahl.
Win32Form kennt keine ESTW-Strukturen oder Datenbanktabellen.

ESTW-spezifische Beschreibungen, Feldfreigaben, Zeilendaten und Speicheranbindung
stehen in `datensatzdetails.h/.cpp`. Projektmetadaten verwenden zusätzlich
`projektpersistence.h` mit Implementierung in `aktionen.cpp` sowie
`mrdbstore.h/.cpp`. `main.cpp`, `estwlistform.h/.cpp` und
`projektlistform.h/.cpp` verbinden die Listen mit den jeweiligen Fenstern.
Die Projektliste ruft direkt das `ProjektForm` auf; projektspezifische
PropertyGrid-Beschreibungen und Einzeländerungs-Callbacks wurden entfernt.
Die gemeinsame `DetailForm` bleibt für die anderen Datensatzarten erhalten.
`CMakeLists.txt`, `tests/detail_tests.cpp` und `tests/mrdb_tests.cpp` binden
die Prüfungen ein. `.agents/mainform.md` und `.agents/estw.md` dokumentieren den
neuen Einstieg. Die vorhandenen spezialisierten Editoren und Speicherpfade
werden wiederverwendet.

## Prüfungen

Mit `ESTW_BUILD_TESTS=ON` enthält CTest die Prüfreihe `datensatz_details`:

```text
cmake -S . -B build -DESTW_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

`tests/detail_tests.cpp` prüft Doppelklicks und rowID-Auflösung in mehreren
Datensatzlisten, leere Bereiche, Projektliste, vollständige und lesende
Darstellung, typisierte Eingaben, Feldschreibschutz, Grid-Rücksetzung bei
fachlicher Ablehnung, Scrolling, Sofortaktualisierung, Filter und Auswahl,
schreibgeschützte Quellen/Tabellen, geschützte IDs, Speicherkonflikte und
MRDB-Speichern/Neuladen für alle freigegebenen Datensatzarten. Die bestehenden
Prüfreihen decken außerdem die technische MRDB-Rücksicherung und die
spezialisierten Editoren ab. Der Testbestand liegt ausschließlich unter dem
Buildverzeichnis und verwendet keine Produktionsdaten.

### Ausgeführter Prüfstand am 9. Oktober 2026

- CMake-Konfiguration und Build von Anwendung sowie beiden Testprogrammen mit
  dem vorhandenen Clang-/Ninja-Setup und C++20 erfolgreich.
- `ctest --test-dir build --output-on-failure`: **4/4 bestanden**
  (`mrdb_integration`, `fahrstrassen_persistence`, `datensatz_details`,
  `aufloese_melder`), letzter Gesamtdurchlauf 26,15 Sekunden.
- Die automatische Dialogprüfung wartet auf sichtbare, aktivierte Fenster;
  die Dialogaktionen und deren Hit-Test wurden damals geprüft. Der vorhandene
  Seitenleistenbutton **Neues Projekt** wird nach Größenänderungen vor seinem
  Geschwisterpanel gehalten, damit er weiterhin per Maus bedienbar bleibt.
- Diff-Prüfung der geänderten Dateien ohne Whitespacefehler. Die vorgefundenen
  Benutzeränderungen in `.agents/prompts.md` wurden nicht verändert.
- Bestehende Buildwarnungen: unbehandelter `PropertyGrid`-Enumwert in einem
  allgemeinen Control-Switch und importiertes `DllMain` der MariaDB-Bibliothek.
- MariaDB verwendet die vorhandenen vollständigen Update-/Transaktionspfade;
  ein echter MariaDB-Roundtrip wurde mangels bereitgestellter Testverbindung
  nicht ausgeführt.

Die Aufgabe fordert ausdrücklich Build und Prüfungen; für diesen Auftrag wurde
dies als Ausnahme von der allgemeinen Projektregel gegen automatische Builds
behandelt.

### Nachträgliche Korrektur: Schließen bei aktiver Grid-Eingabe

Beim Zerstören eines PropertyGrid-Editors wird der Fokus nur dann zurück ins
Grid gesetzt, wenn er zuvor noch beim Editor oder einem seiner Kindfenster
lag. Hat bereits ein Button den Fokus erhalten, bleibt dieser erhalten.
Dadurch kann **Schließen** den ersten Mausklick vollständig verarbeiten.
Die Regression `checkSingleClickClose` prüft Drücken, dazwischen abgearbeitete
Fokusverlustnachrichten und Loslassen für Text, Integer, Decimal, Bool und
ComboBox sowie unveränderte und ungültige Eingaben.

Für diese nachträgliche Korrektur wurden gemäß der allgemeinen Projektregel
kein Build und keine ausführbaren Tests gestartet. Die Diff-Prüfung ist
fehlerfrei; der oben aufgeführte CTest-Prüfstand gehört zur vorherigen Version.

### Ergänzung: Projektbezeichnung und -beschreibung

Bei MariaDB/MRDB sind beide Texte im Dialog **Projekt** editierbar. Die Bezeichnung
ist ein Pflichtfeld mit höchstens 50 Zeichen und muss über alle Projekte hinweg
eindeutig sein. Die Beschreibung ist optional, darf höchstens 254 Zeichen haben
und darf bei nichtleerem Inhalt nicht ausschließlich aus Whitespace bestehen.
Die vorhandenen Projektregeln werden vor dem Schreiben erneut geprüft.

MariaDB sperrt die Projektzeilen für Originalstands- und Eindeutigkeitsprüfung
und schreibt beide Texte innerhalb einer Transaktion. MRDB verwendet seine
bestehende Zugriffssperre und sein Sicherungsjournal; synchronisiert wird
ausschließlich die Projekttabelle. Elemente, Fahrstrassen, Zuordnungen und
Typkataloge werden dabei nicht gespeichert. Änderungen der Metadaten bleiben
dadurch auch bei unvollständiger Fahrstrassenprojektierung und bei einem
Schreibschutz der Elementtabelle möglich.

Bei Erfolg aktualisieren Projektliste und bestehender `FullProjekt`-Cache
sofort ihre Texte; die Projekt-ID und Objektadresse bleiben erhalten. Filter
und Auswahl verhalten sich wie in den übrigen Datensatzlisten. CSV-Daten
bleiben lesend. Eine schreibgeschützte MRDB-Projekttabelle weist die Speicherung
mit einer Fehlermeldung ab. Konflikte, ungültige Texte und Schreibfehler übernehmen
keine Änderung in die Arbeitsdaten; die Eingaben bleiben im Dialog erhalten.

Beim Öffnen merkt sich `ProjektForm` beide geladenen Texte. Ohne Änderungen sind
**Simulation**, **Edit** und **FS-Edit** sichtbar; **Speichern** ist ausgeblendet.
Jede Änderung an Bezeichnung oder mehrzeiliger Beschreibung kehrt diese
Sichtbarkeit um. Zusätzlich verhindern die Modus-Callbacks einen Start bei
ungespeicherten Texten. Das Wiederherstellen beider Vergleichswerte stellt den
Ausgangszustand ohne Speicherung wieder her. Bei Erfolg bilden die gespeicherten
Texte den neuen Vergleichsstand. ID und beide Kennzahlen bleiben schreibgeschützt.
Die Buttons **Elemente** und **Fahrstrassen** liegen auf der jeweiligen
Kennzahlenzeile und sind wie deren Eingabefelder exakt 20 Pixel hoch.

Die Textänderungen werden über `Win32Form::setMemoTextChanged` für die Beschreibung
und `Win32Form::setTextBoxTextChanged` für die Bezeichnung erfasst. Ein lokaler
Win32-Subclass-Hook im Projektfenster ist dafür nicht mehr erforderlich. Da die
Tools-Bibliothek keinen Memo-Textleser anbietet, wird der mehrzeilige Text weiterhin
über den lokalen UTF-8-Adapter gelesen.
`applyProjectDetails` übernimmt die bisherige Cache-Aktualisierung und verwendet
den vorhandenen gemeinsamen Speicherweg `persistProjectDetails`; es gibt keine
zweite Implementierung für Datenbankzugriffe. Die Projektliste aktualisiert ihre
Zeilen nach erfolgreichem Speichern einschließlich Filter und Auswahl.

`tests/projekt_tests.cpp` (`checkProjectDialog`, eingebunden in `mrdb_datensatz`)
prüft direkten Doppelklick, Quellenfreigaben einschließlich MariaDB, beide
Änderungsfelder, Undo, Modussperren, neuen Vergleichsstand, gemeinsame
MRDB-Speicherung, Listen-/Filteraktualisierung, Referenzerhalt und Layoutmaße.
Validierungsfehler, Schreibschutz und Konflikte müssen die Eingaben und den
Änderungszustand erhalten. Der MariaDB-Roundtrip benötigt eine Testverbindung.

### Prüfstand für den direkten Projekt-Dialog am 5. November 2026

- Vollständige CMake-Konfiguration und Build mit Clang/Ninja und C++20 erfolgreich.
  Da `build/estw3.exe` geöffnet war, erfolgte der Build separat unter
  `build-projekt-dialog`; die laufende Anwendung blieb geöffnet.
- `ctest --test-dir build-projekt-dialog --output-on-failure`: **6/6 aktive
  Prüfreihen bestanden** (`validation`, `mrdb_element_cascade`,
  `mrdb_fahrstrassen`, `mrdb_datensatz`, `aufloese_melder`, `rangierstrassen`),
  Gesamtdauer 60,19 Sekunden. `mrdb` ist bereits in CMake deaktiviert.
- Die neue Projektprüfung bestätigt Feldfreigaben, Doppelklick, Änderung/Undo,
  Modussperren, gemeinsamen MRDB-Roundtrip, Fehlererhalt und exakte Layoutmaße.
- Keine verbliebenen projektspezifischen Detaildialog-Aufrufe oder alten
  Öffnungsaktionen; Diff-Prüfung ohne Whitespacefehler.
- Bestehende Warnungen im allgemeinen Control-Switch (`PropertyGrid`) und
  zur importierten MariaDB-Funktion `DllMain` bleiben unverändert.
- MariaDB-Feldfreigaben sind geprüft; ein echter MariaDB-Roundtrip wurde ohne
  bereitgestellte Testverbindung nicht ausgeführt.

### Korrektur: Überzeichnete Projektbuttons

Das vom `DataForm` erzeugte rechte Hintergrundpanel überlappte die direkt auf
dem Projektformular liegenden Buttons. Beim Aus-/Einblenden wurde es erneut
gezeichnet und übermalte große Teile der Buttons. Im `ProjektForm` bleibt das
ungenutzte Panel jetzt ausgeblendet. Nach einem tatsächlichen Wechsel zwischen
Modus-Buttons und Speichern wird das Formular einschließlich der sichtbaren
Steuerelemente vollständig neu gezeichnet. Weitere Texteingaben innerhalb
desselben Änderungszustands lösen keinen erneuten Sichtbarkeitswechsel aus.

Die Regression prüft zusätzlich neun Mausklickpunkte je sichtbarem Button,
auch nach Änderung und Undo im sichtbaren Fenster. Damit werden Überlagerungen
erkannt, die eine reine Prüfung von `WS_VISIBLE` nicht erfassen konnte.
Prüfung der Korrektur am 5. November 2026: Anwendung und MRDB-Testprogramm im
Verzeichnis `build-projekt-dialog` erfolgreich gebaut;
`ctest --test-dir build-projekt-dialog -R '^mrdb_datensatz$' --output-on-failure`
bestanden (32,69 Sekunden). Die Diff-Prüfung ist ohne Whitespacefehler.

### Noch manuell gegen eine MariaDB-Testdatenbank zu prüfen

1. Ein Testprojekt mit Signal, Weiche und Fahrstrassen öffnen und in Setup die
   MariaDB-Testdatenbank auswählen.
2. In der gefilterten Elementliste Bezeichnung/Beschreibung, Rotation,
   Spiegelung und passende Programmfälle ändern. Sofortige Anzeige prüfen.
3. In Fahrstrassen Bezeichnung/Beschreibung/Typ ändern; in Fahrstrassenelementen
   eine zulässige Rolle und Sollstellung ändern. Auch Filterausschluss prüfen.
4. Ungültige Eingaben (leere Bezeichnung, Rotation 4, Sollstellung 17 am Signal,
   unzulässige Rolle) und einen konkurrierenden Datenbank-Edit versuchen.
   Arbeitsdaten, Grid und Liste müssen bei Ablehnung unverändert bleiben.
5. Anwendung schließen, Daten erneut laden und sämtliche Änderungen prüfen.
   Einen Schreibfehler in der Testdatenbank erzeugen und kontrollieren, dass
   die Transaktion keine teilweise geänderten Datensätze hinterlässt.
6. CSV-Daten und Typkataloge lesend prüfen; Simulation, Edit und FS-Edit
   über **Projekte → Doppelklick → Projekt** weiterhin bedienen. Im Projektfenster
   beide Texte ändern, Modussperre und gemeinsames Speichern prüfen; nach einem
   Fehler müssen Eingaben und Speichern-Button erhalten bleiben.

Eine echte MariaDB-Verbindung ist für diese Tests erforderlich. Ohne eine
bereitgestellte Testverbindung kann der MariaDB-Roundtrip nur als offen gelten.
