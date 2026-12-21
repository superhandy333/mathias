# mrdb als Datenquelle

`DataSource::Mrdb` hat den gespeicherten Wert **3**. Die bisherigen Werte
`LocalCsv = 0` und `MariaDB = 1` bleiben erhalten. Die frühere Quelle mit Wert `2`
ist entfernt; alte Konfigurationen mit diesem Wert wechseln beim Laden zu CSV.

## Bedienung

Im **Setup** (`ConfigForm`) kann **mrdb** gewählt werden. Die Auswahl wird über
den bestehenden KVS-Mechanismus gespeichert. CSV-Pfad und MariaDB-Zugangsdaten
sind bei mrdb ausgeblendet; insbesondere wird kein MariaDB-Port verlangt.

Über **Neues Projekt** in der rechten Seitenleiste des Projekte-Fensters können
Bezeichnung und Beschreibung eines neuen mrdb-Projekts eingegeben werden. In einer leeren Datenbank werden dabei
die fachlich vorgesehenen Typkataloge angelegt. Der vorhandene **Edit**-Modus
unterstützt anschließend das Hinzufügen, Ändern und Löschen von Elementen.
Im Untermodus **Auswahl** werden Bezeichnung, Beschreibung, Unterelementart,
Rotation, Spiegelung und die vom jeweiligen Elementtyp unterstützten
Programmfälle über das PropertyGrid bearbeitet. `saveProjectElements(...)`
persistiert diese Änderungen gemeinsam mit dem übrigen Elementdatensatz.
Im Projektfenster öffnet **FS-Edit** den grafischen Fahrstrasseneditor mit
Fahrstrassenliste, Rollenauswahl und Zuordnung per Klick in der Topologie.
Bedienung und Speicherablauf stehen in [estw.md, Abschnitt 3.8](estw.md#38-fahrstraßen-editmodus).

## Zugriffsschicht und Daten

`mrdbstore.h/.cpp` kapselt die vorhandene Bibliothek `../../tools/mrdb.h`:

- `loadData()` liest alle sechs flachen Tabellen. `generate_estw_data()` baut
  daraus wie bei den bisherigen Quellen die vollständigen Projekte auf.
- `saveData(data)` synchronisiert den vollständigen Bestand einschließlich
  beider Typkataloge. Nicht mehr enthaltene Datensätze werden gelöscht.
- `saveProject(projekt)` speichert ein vollständiges `FullProjekt` mit seinen
  Elementen, Fahrstraßen und Fahrstraßenelementen. Andere Projekte und die
  vorhandenen Typkataloge bleiben erhalten. IDs müssen positiv und eindeutig
  sein; benötigte Typen müssen bereits vorhanden sein.
- `createProject(name, beschreibung)` vergibt eine neue Projekt-ID.
- `saveProjectElements(...)` wird vom bestehenden Speicherablauf aufgerufen.
  Es prüft konkurrierende Elementänderungen und ersetzt temporäre negative IDs
  durch positive IDs.
- `saveProjectFahrstrassen(...)` speichert die Fahrstrassen und Zuordnungen des
  grafischen Editors. Es prüft konkurrierende Element- und Fahrstrassenänderungen,
  vergibt dauerhafte IDs und verwendet die vorhandene Rücksicherung.

Alle Felder aus `structs.h` werden gespeichert, insbesondere die neun
Programmfall-Flags, Koordinaten, Rotation, Spiegelung und Sollstellungen. Die
fachliche `ID` wird als eigene Spalte gespeichert und ist
unabhängig von der internen mrdb-RowID. Zahlen werden mit vollständiger
Bereichs-/Syntaxprüfung gelesen, Bool-Werte ausschließlich als `0`/`1`.

Tabellen:

| Tabelle | Inhalt |
| --- | --- |
| `estw_projekte` | Projektstammdaten |
| `estw_elementtypen` | Elementtypkatalog |
| `estw_elemente` | Elemente einschließlich aller Eigenschaften |
| `estw_fahrstrassen` | Rangier- und Zugstraßen einschließlich `STANDARDFAHRSTRASSE` |
| `estw_fahrstrassenelementtypen` | Fahrstrassenelementtypkatalog |
| `estw_fahrstrassenelemente` | Zuordnungen und Sollstellungen |

mrdb normalisiert Tabellen- und Spaltenverzeichnisse intern in Großbuchstaben.

Eine ältere `estw_fahrstrassen`-Tabelle mit fünf Spalten bleibt lesbar; fehlende
`STANDARDFAHRSTRASSE` wird als `false` interpretiert. Beim nächsten
Fahrstraßenschreibzugriff wird die Spalte im bestehenden Journaling-/Rücksicherungsweg
ergänzt und anschließend vollständig zurückgelesen und verglichen.

## Pfad und Fehlerbehandlung

Der Produktionspfad wird zentral aus `kvs::DATABASE_DIRECTORY` übernommen:
**`d:/rentsch/database/`**. Es gibt keine neue Pfadkonfiguration. KVS und ESTW
verwenden denselben mrdb-Kontext, aber getrennte Tabellen (`KVS` bzw. `estw_*`).
Dadurch können sich ihre globalen mrdb-Verzeichniseinstellungen nicht
gegenseitig überschreiben.

Vor Schreibzugriffen erfolgt die bestehende fachliche Validierung. Beim Speichern
aus dem Fahrstrasseneditor werden ihre Meldungen als Warnungen zurückgegeben und
blockieren das Schreiben nicht; technische Prüfungen, Konflikte und Schreibfehler
bleiben blockierend. Ein Dateihandle auf `.estw.lock` verhindert gleichzeitige
ESTW-Zugriffe durch andere Anwendungsinstanzen; ein Mutex serialisiert Zugriffe innerhalb des Prozesses.
Die Sperre gilt für diese Zugriffsschicht, nicht für externe mrdb-Werkzeuge.

Da mrdb keine Transaktionen anbietet, werden vor einer Änderung ausschließlich
die sechs ESTW-Tabellen im abgeleiteten Nachbarverzeichnis
`d:/rentsch/database_estw_transaction/` gesichert. Jede geschriebene Tabelle
wird vollständig zurückgelesen und verglichen. Fehler lösen eine Rücksicherung
aus; ein nicht abgeschlossenes Journal wird auch beim nächsten Öffnen erkannt
und zurückgesichert. Scheitert die Rücksicherung, bleibt das Journal erhalten
und der Zugriff meldet einen Fehler. Das ist keine Zusicherung gegen Stromausfall
oder Hardwarefehler. KVS-Daten sind nicht Teil der Rücksicherung.

## Verifikation

```powershell
cmake -S . -B build -DESTW_BUILD_TESTS=ON
cmake --build build --parallel 4
ctest --test-dir build --output-on-failure
```

Der Test verwendet ausschließlich das für das Test-Target einkompilierte
Verzeichnis `build/mrdb-test-data/`; Produktivdaten und KVS-Einstellungen werden
nicht verändert. Die UI-Prüfungen benötigen eine Windows-Desktopsitzung.

Automatisiert geprüft:

- Initialisierung, vollständiges Wiederladen aller sechs Tabellen und Aufbau
  der vollständigen Projekte; Umlaute, Zeilenumbrüche und alle Elementfelder.
- Anlegen und Aktualisieren von Projekten sowie Löschen von Fahrstraßen und
  Zuordnungen beim vollständigen Speichern.
- Element-Insert/Update/Delete, temporäre IDs, unveränderte Daten,
  Konflikterkennung und abgelehnte Löschung referenzierter Elemente.
- Rücksicherung nach abgelehntem Schreiben in eine schreibgeschützte Tabelle,
  Wiederherstellung eines unterbrochenen Vorgangs und Zugriffssperre.
- Fehler bei beschädigten Zahlen/Bool-Werten und doppelten fachlichen IDs.
- Tatsächlicher Setup-Dialog: Anzeige aller bisherigen Auswahlwerte, Auswahl
  und Bestätigung von mrdb sowie ausgeblendete Eingabefelder ohne Portprüfung.
- Tatsächlicher Dialog „Neues Projekt“ einschließlich Speicherung von Umlauten;
  der Button bleibt bei verschiedenen Fenstergrößen frei von Überdeckungen und
  ist per Mausklick erreichbar.
- CSV-Laden und unveränderte Schreibsperren für diese Quelle.
- Ausschließlich sechs `estw_`-Tabellen und vollständiges Löschen des Bestands.

Für die ursprüngliche mrdb-Integration wurden Build und Integrationstest erfolgreich ausgeführt. Keine
Compilerwarnungen; der Linker meldet aus der vorhandenen MariaDB-Importbibliothek
`skipping imported DllMain symbol`.

Noch manuell zu prüfen: Neustart mit dauerhaft gespeicherter mrdb-Auswahl im
produktiven KVS, Zugriff auf das produktive Datenverzeichnis, visuelle Kontrolle
der Dialoge sowie ein Lese-/Schreibdurchlauf gegen einen echten MariaDB-Server.

Für den ergänzten Fahrstrasseneditor sind in `tests/fahrstrassen_tests.cpp`
weitere Prüfungen vorbereitet: Anlegen/Ändern/Löschen, alle acht Rollen,
Auswahlwechsel, Sollstellung, mrdb-Roundtrip, Cache-Aktualisierung,
Konflikterkennung, nicht blockierende fachliche Validierungswarnungen und
Rücksicherung bei Schreibfehlern. Zusätzlich stehen die visuelle Kontrolle der
Lupe und Werkzeuge sowie die Prüfung der Dialoge, Bestätigungs- und Abbruchwege aus.
