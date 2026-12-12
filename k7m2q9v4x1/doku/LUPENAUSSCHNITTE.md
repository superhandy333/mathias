# Acht Lupenausschnitte je Projekt

Im Simulationsmodus rufen **F1 bis F8** den jeweiligen Ausschnitt auf.
**Shift+F1 bis Shift+F8** speichern die aktuelle Position und den Zoom in diesem
Speicherplatz. Im ToolForm bieten die acht Buttons F1 bis F8 dieselbe Funktion;
**Shift+Klick** speichert. Die Tastenkürzel funktionieren auch mit Fokus im
ToolForm und dessen CommandLine. Ctrl-/Alt-Kombinationen und andere Fenster
werden nicht umbelegt. Tastenwiederholung löst kein erneutes Speichern aus.

Die Ausschnittbuttons stehen oberhalb der CommandLine und werden bei Bedarf auf
mehrere Zeilen verteilt. Bei einem sehr klein gezogenen ToolForm werden sie
ausgeblendet, damit CommandLine und vorhandene Aktionsbuttons nutzbar bleiben.
Die Tastenkürzel stehen weiterhin zur Verfügung. Edit und Fahrstrassen-Edit
erhalten keine Ausschnittbuttons und keine neue F-Tastenbelegung.

Ein Ausschnitt enthält den CadForm-Viewpoint in Client-Pixeln (`int x`, `int y`)
und den tatsächlichen Zoom (`float`). Beim Abruf übernimmt `setCadView` alle drei
Werte gemeinsam und fordert genau einmal ein Neuzeichnen an. Gültige Zoomwerte
liegen zwischen 0.1 und 10; alle acht unkonfigurierten Plätze beginnen mit
`x = 0`, `y = 0`, `zoom = 1`. Der Start der Simulation ruft keinen Platz automatisch
auf. Position und Zoom sind von den im KVS gespeicherten Sichtbarkeitsoptionen
für Gitter, Namen usw. unabhängig.

`Projekt::ausschnitte` enthält acht `Lupenausschnitt`-Einträge. `FullProjekt`, die
Projektprojektion und beide Projekt-Caches übernehmen diese Werte. Beim Speichern
wird zuerst dauerhaft geschrieben und anschließend der jeweilige Speicherplatz
in beiden Caches und in der geöffneten Lupe aktualisiert. Ein Schreibfehler wird
angezeigt; die bisherigen gespeicherten Werte bleiben erhalten. Späteres Speichern
von Projektbezeichnung/Beschreibung überschreibt keine Ausschnitte.

## Datenquellen

Die feste Reihenfolge lautet `x1,y1,zoom1,x2,y2,zoom2,...,x8,y8,zoom8`.
Eine Änderung prüft den ursprünglichen Wert des betroffenen Platzes auf einen
zwischenzeitlichen Schreibzugriff. Änderungen anderer Plätze bleiben erhalten.

### MariaDB

Vor der ersten Ausschnittspeicherung die additive Migration
[sql/projekte_ausschnitte.sql](../sql/projekte_ausschnitte.sql) in der gewünschten
estw3-Datenbank ausführen. Die Anwendung führt keine DDL-Anweisungen automatisch
aus. Die Migration ergänzt `projekte` um 16 `INT`- und acht `FLOAT`-Spalten mit
`NOT NULL DEFAULT 0` für Positionen und `NOT NULL DEFAULT 1` für Zoom. Sie kann
wiederholt ausgeführt werden und entfernt keine vorhandenen Spalten oder Daten.

Der Projekt-Lesepfad berücksichtigt alle 24 Spalten. Alte Tabellen mit nur
`id,bezeichnung,beschreibung` bleiben lesbar; fehlende oder NULL-Ausschnittwerte
erhalten Standards. Solange die Migration fehlt, wird eine Speicherung mit einem
Hinweis auf das SQL-Skript abgewiesen. Ein UPDATE ändert nur die drei Spalten des
ausgewählten Platzes; Vergleich und Änderung erfolgen mit Zeilensperre in einer
Transaktion. Neu angelegte Projekte erhalten die Schema-Defaults.

### mrdb

`Mapping<Projekt>` bildet alle 24 Felder auf `X1,Y1,ZOOM1` bis `X8,Y8,ZOOM8` ab
(mrdb verwendet entsprechend der bestehenden Tabellenkonvention Großbuchstaben).
Alte dreispaltige Tabellen bleiben beim Lesen unverändert und erhalten im Modell
Standards. Beim ersten Schreibzugriff werden Spalten und Standardwerte innerhalb
der bestehenden ESTW-Journalabsicherung ergänzt. Ein Fehler stellt das vorherige
Schema und die vorherigen Daten wieder her. Logische Projekt-IDs und mrdb-RowIDs
bleiben unverändert. Ausschnittspeicherung schreibt keine Element- oder
Fahrstraßendaten.

### Lokale CSV-Dateien

`projekte.csv` akzeptiert weiterhin drei Felder. Das erweiterte Format enthält
27 Felder mit dem bestehenden Trenner `[[SEP]]`: zuerst ID, Bezeichnung und
Beschreibung, danach die acht X/Y/Zoom-Tripel. Beim ersten Speichern wird nur die
betroffene Projektzeile auf 27 Felder erweitert. Gemischte Dateien mit alten und
erweiterten Zeilen sind zulässig. Leere Werte und `\N` in den Ausschnittfeldern
erhalten Standards; ungültige Zahlen oder Zoomwerte werden abgewiesen.

Das gemeinsame [export.sql](../../sql/export.sql) exportiert die Projektfelder genau
in dieser Reihenfolge. Es setzt für alle sechs CSV-Dateien `CHARACTER SET utf8mb4`,
damit auch Texte aus Latin-1-Tabellen als UTF-8 ausgegeben werden. Vor dem Export
muss die oben beschriebene MariaDB-Migration ausgeführt sein. Das Schema für neue
Datenbanken in [create_database.sql](../../sql/create_database.sql) enthält die
24 Ausschnittfelder bereits mit ihren Standardwerten.

Die Datei wird unter einer eigenen Sperre über eine temporäre Datei ersetzt.
Die bisherige Datei bleibt bei einem fehlgeschlagenen Ersetzen erhalten. Dafür
sind Schreibrechte auf Datei und Verzeichnis erforderlich. Die Schreibbarkeit
der Projektierungsdaten aus CSV wird dadurch nicht erweitert.

## Prüfung nach dem Build

Die folgenden CTest-Einträge prüfen Modell, Persistenz und Bedienung:

```powershell
ctest --test-dir build -R '^ausschnitt_(modell|persistenz_ui)$' --output-on-failure
```

`ausschnitt_modell` prüft acht unabhängige Plätze, Defaults, die 24 Feldnamen,
SQL- und F-Tasten-Zuordnung, Float-Roundtrip und ungültige Werte.
`ausschnitt_persistenz_ui` prüft mrdb-Altschema und Migration, Rücksicherung bei
Schreibschutz, Wiederladen aus mrdb/CSV, Cache-Aktualisierung,
Schreibkonflikte, Metadatenänderungen und den Fokus in Lupe, ToolForm und dessen
Eingabefeld. Außerdem werden Buttons, Shift+Klick, Tastenwiederholung,
deaktivierte/fremde Fenster und die atomare CadForm-Übernahme geprüft.
Der UI-Test öffnet eigene Testfenster und benötigt eine interaktive Windows-Sitzung.

Der zusätzliche MariaDB-Roundtrip ist für eine **eigene, bereits migrierte
Testdatenbank** mit mindestens einem Projekt vorgesehen. Ihr Name muss mit
`estw_test_` beginnen. Er ist in CTest standardmäßig deaktiviert und kann direkt
gestartet werden. Dazu `ESTW_AUSSCHNITT_TEST_HOST`, `ESTW_AUSSCHNITT_TEST_PORT`,
`ESTW_AUSSCHNITT_TEST_DATABASE`, `ESTW_AUSSCHNITT_TEST_USER` und
`ESTW_AUSSCHNITT_TEST_PASSWORD` in der Umgebung setzen und ausführen:

```powershell
.\build\estw_mrdb_tests.exe --mariadb-ausschnitte
```

Er prüft alle acht Plätze über den echten MariaDB-Lese-/Schreibpfad einschließlich
Konflikten und stellt danach die ursprünglichen Ausschnitte wieder her. Andere
Projektfelder werden nicht geändert. Dieser Test benötigt eine erreichbare
Testdatenbank und wurde noch nicht ausgeführt.

Manuell zusätzlich Shift+F1 bis Shift+F8 und Abruf nach Schließen/Öffnen einer
echten Simulation sowie nach vollständigem Programmneustart prüfen. Bei einem
Speicherfehler müssen Meldung und bisherige gespeicherte Werte erhalten bleiben.

Technische Referenzen: [MariaDB ALTER TABLE](https://mariadb.com/docs/server/reference/sql-statements/data-definition/alter/alter-table),
[Microsoft GetMsgProc](https://learn.microsoft.com/en-us/windows/win32/winmsg/getmsgproc).
