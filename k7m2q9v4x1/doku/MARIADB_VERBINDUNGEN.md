# MariaDB-Verbindungen im Setup

## Bedienung

Bei DataSource **MariaDB** zeigt Setup nur die Combobox **Verbindung** und den
Button **Verbindungen verwalten**. Zugangsdaten und Verbindungstest befinden sich
im separaten Detailfenster. Die Auswahl wird beim erfolgreichen Setup-Abschluss
zur aktiven Verbindung der Instanz. Das Hauptfenster zeigt Namen, Host und Port.

**Verbindungen verwalten** öffnet eine modale Liste mit Name, Host, Port,
Database, User und der Kennzeichnung der aktiven Verbindung. Passwörter erscheinen
nicht in der Liste. Eine markierte Zeile ist das Bearbeitungsziel; die aktive
Verbindung wird weiterhin in der Setup-Combobox bestimmt.

- **Neu** öffnet ein Detailfenster mit leerem Namen und Zugangsdaten; Port ist
  mit `3306` vorbelegt. Erst **Speichern** fügt einen gültigen Eintrag hinzu.
  Eine bestehende aktive Verbindung bleibt ausgewählt. Der erste Eintrag einer
  leeren Liste wird automatisch aktiv.
- Das Kontextmenü einer Zeile enthält ausschließlich **Bearbeiten** und ist auch
  per Kontextmenütaste beziehungsweise Shift+F10 erreichbar. Ein Doppelklick
  öffnet ebenfalls die Bearbeitung.
- **Bearbeiten** lädt genau den Eintrag der angeklickten Zeile ins Detailfenster.
  Dort stehen Name, Host, Port, Database, User, maskiertes Passwort sowie
  **Testen**, **Speichern** und **Abbrechen** bereit. Änderungen bleiben bis zum
  erfolgreichen Detail-Speichern außerhalb des Listenbestands. Abbrechen fragt
  bei veränderten Feldern nach dem Verwerfen.
- Namen dürfen nach Entfernen äußerer Leerzeichen nicht leer oder doppelt sein.
  Die bestehende groß-/kleinschreibungsabhängige Eindeutigkeit bleibt erhalten.
  Host, Database, User und Passwort dürfen beim Detail-Speichern nicht leer sein.
  Das Passwort wird unverändert übernommen.
- **Testen** verwendet alle fünf aktuell eingegebenen Zugangsdaten, ohne den
  Eintrag oder die aktive Auswahl zu speichern. Erfolg und Fehler werden mit
  verständlichen Meldungen angezeigt; Treiberfehler werden nicht ausgegeben.
  Der Test bestätigt den Verbindungsaufbau, nicht ESTW-Tabellen oder Schreibrechte.
- Verbindungsprofile können nicht gelöscht werden. Es gibt weder einen
  Löschmenüpunkt noch einen Löschbefehl an den zentralen Verbindungsbestand.
- **OK** oder Schließen beendet die Verwaltung und aktualisiert die Setup-
  Combobox. Umbenennen erhält die stabile ID und damit die aktive Auswahl.
- Erst **Speichern im Setup** übernimmt Liste, aktive Auswahl, DataSource,
  CSV-Pfad und MQTT-Einstellungen dauerhaft. Bei Speicherfehlern bleiben Setup
  und Arbeitsbestand erhalten. Schließen des Setups ohne Speichern verwirft nach
  Bestätigung auch die Verwaltungsänderungen. MariaDB ohne Verbindung bleibt
  speicherbar; ein Datenzugriff fordert dann zur Korrektur im Setup auf.

Zentrale Profile speichern Ports von 1 bis 65535. Die bisherige Portprüfung von
1024 bis 49151 gilt für Testen und die aktive MariaDB-Verbindung. Andere formal
gültige Ports bleiben sichtbar und bearbeitbar, blockieren aber ihre eigene aktive
Nutzung bis zur Korrektur.
Andere DataSources erzwingen keinen MariaDB-Port.
MariaDB-Einträge und Auswahl bleiben bei einem Wechsel zu CSV oder mrdb erhalten.
Der Verbindungstest bleibt freiwillig und Daten werden weiterhin verzögert geladen.
Nach jedem erfolgreichen Setup wird der gesamte geladene Datenbestand verworfen.

## Aufbau und Vorbild signalpanel

Untersucht wurden `ConnectionListForm.cs`, `ConnectionEditForm.cs` und die
Einbindung in `MainForm.cs` unter `D:/csharp/ESTW/SignalPanel/src/SignalPanel.App`.
Übernommen sind die Trennung in Auswahl, Liste und Detailfenster, Neu über das
Detailfenster, zeilenbezogene Kontextmenüs, maskierte Passwörter und die
Verwerfungsabfrage. signalpanel wurde dabei nicht geändert.

In estw3 implementieren `MariaConnectionListForm` und `MariaConnectionEditForm`
in `mariaconnectionforms.h/.cpp` diese Fenster mit `ListViewForm`, dem bestehenden
estw-Listenlayout und `Win32Form`. Das native Kontextmenü nutzt eine projektlokale
Fenstersubklasse und RAII für das Menühandle; gemeinsame Tools bleiben unverändert.
Setup verwendet weiterhin `ConfigForm` und seinen Persistenzcallback.

Anders als signalpanel schreibt die estw3-Verwaltung nicht sofort in eine eigene
JSON-Datei und ändert beim Markieren einer Listenzeile nicht die aktive Verbindung.
Die Auswahl bleibt Aufgabe des Setups; dessen Arbeitskopie und gemeinsamer
Speicherabschluss bleiben erhalten. Ebenso bleiben der bestehende Portbereich,
die Namensvergleichsregel und die Zulässigkeit leerer Passwörter maßgeblich.

## Modell und Zugriff

`ConfigData::mariaDb` enthält `MariaDbSettings` mit `profiles` und `activeId`.
Ein `MariaDbProfile` besitzt eine stabile technische `id`, einen eindeutigen
`name` und die fünf Werte in `ConnectionData connection`. Umbenennen verändert
die ID nicht. Eine nicht leere Liste hat genau eine gültige aktive ID.
`ConfigData::Connection` existiert nicht mehr.

`activeMariaProfile()` und `activeMariaConnection()` in
`configsettings.h/.cpp` lösen die Auswahl zentral auf. Alle sechs
Connectorpfade verwenden denselben Konverter: Test, Laden aller Tabellen,
Elemente, Fahrstraßen, Projekttexte und Lupenausschnitte. Die bestehenden
modalen Bearbeitungsabläufe sowie Konfliktprüfungen bleiben erhalten.

`fahrstrassen.standardfahrstrasse` wird beim Laden optional abgefragt, damit
alte Datenbanken ohne die Spalte weiterhin mit `false` verwendbar bleiben. Vor
einem Fahrstraßenschreibzugriff wird die Spalte additiv als
`BOOLEAN NOT NULL DEFAULT 0` angelegt. Die nachfolgende Fahrstraßenaktualisierung
verwendet dieselbe Transaktion und Konfliktprüfung wie Bezeichnung, Typ und
Beschreibung.

## Speicherung und Migration

Die dauerhafte Quelle für MariaDB-Verbindungsprofile ist die BigTable-Datenbank
`Connections`. Pro Profil wird ein versioniertes Dokument unter seiner stabilen
GUID gespeichert. estw3 ist die Verwaltungsoberfläche; abhängige Konsumenten
lösen dasselbe Profil über ID und Dokumentformat auf. Die lokale Konfiguration
enthält ausschließlich die aktive Profil-ID, keine lokale Vollkopie eines Profils
und keine Zugangsdaten.

Der Endpunkt wird über `ESTW_BIGTABLE_URL` und der Sicherheitsschlüssel über
`ESTW_BIGTABLE_SECURITY_KEY` bereitgestellt. Der Schlüssel wird nicht lokal
gespeichert. Zur Kommunikation werden ausschließlich Laden und
Anlegen/Aktualisieren verwendet; ein Löschvorgang existiert nicht. Rohdaten,
Passwörter und Sicherheitsschlüssel werden nicht ausgegeben.

Die neue lokale Konfiguration unter `estw3_config_v2` enthält DataSource, CSV,
MQTT, aktive Profil-ID und Migrationsstatus. Der bisherige Schlüssel
`estw3_config_v1` sowie die alten Einzelschlüssel bleiben bis zur bestätigten
Übernahme lesbar. Beim Öffnen der Verbindungsverwaltung wird eine Vorschau mit
Namen und Konflikten angezeigt. Ohne Bestätigung erfolgt kein Upload. Nach
erfolgreichem zentralen Rücklesen und lokal gespeichertem Abschlussmarker werden
Altprofile nicht erneut importiert. Alte Werte werden nur nach gesonderter
Zustimmung gezielt bereinigt.

Der bestehende KVS-Pfad `d:/rentsch/database/` bleibt für lokale Einstellungen
unverändert. `estw3_config_v2` enthält:

| Feld | Inhalt |
| --- | --- |
| `version` | Ganzzahl `2` |
| `dataSource` | `0` (CSV), `1` (MariaDB), `3` (mrdb) |
| `csvPath` | CSV-Verzeichnis |
| `mqttMode`, `mqttAddress` | MQTT-Bindungsart 0 bis 2 und lokale Adresse |
| `activeId` | lokal aktive Profil-ID, bei leerer Auswahl leerer String |
| `connectionMigration` | Status und Zuordnungen; keine Zugangsdaten |

Quelle, Auswahl, lokale Einstellungen und Migrationsstatus werden in einem
KVS-Aufruf geschrieben. Es gibt keine neue INI-Datei und keine Änderungen an
gemeinsamen Tools oder Fachtabellen.
Die bisherige instanzbezogene Schlüsselstruktur mit Präfix `estw3_` bleibt
maßgeblich; es wird keine neue Trennung gemeinsam gestarteter Prozesse eingeführt.

Nur für eine noch nicht abgeschlossene Übernahme werden die bisherigen Schlüssel
`estw3_maria_host`, `estw3_maria_port`, `estw3_maria_database`,
`estw3_maria_user` und `estw3_maria_password` eingelesen und als aktive Verbindung
**Standard** übernommen. Unvollständige Altwerte einschließlich Passwort
bleiben erhalten; sind alle fünf Werte leer, entsteht eine leere Liste.
Die bisherigen Schlüssel für DataSource, CSV und MQTT werden ebenfalls importiert.
Die Migration schreibt erst beim erfolgreichen Setup-Speichern.

Die frühere Datenquelle mit Wert `2` wurde entfernt. Sowohl alte Einzelschlüssel
als auch bestehende JSON-Gesamtsätze mit dieser Auswahl werden beim Laden auf CSV
umgestellt. CSV-Pfad, MariaDB-Profile, Auswahl und MQTT-Einstellungen bleiben dabei
erhalten. Beim nächsten Speichern wird der Wert `0` geschrieben; `2` wird nicht
neu vergeben.

Ein vorhandener abgeschlossener neuer Gesamtsatz ist allein maßgeblich, auch wenn
die zentrale Liste leer ist. Altprofile werden daher nach Abschluss nicht erneut
importiert. Beschädigte Daten,
unbekannte Versionen, doppelte IDs/Namen und ungültige aktive IDs werden
abgewiesen. KVS-Lesefehler und doppelte estw3-Schlüssel werden nicht als fehlende
Konfiguration behandelt. Parsefehler enthalten keine Originaldaten.

Passwörter werden ausschließlich im zentralen Profildokument gespeichert, im
Dialog maskiert und unverändert übertragen. Die Zugriffsbeschränkung der zentralen
Ablage ist betrieblich sicherzustellen. Eine Ausgabe der lokalen Konfiguration mit
Passwort entfällt. Fehler des
Verbindungsaufbaus werden ohne Treiberdetails angezeigt, die Zugangsdaten
enthalten könnten. Alte Schlüssel werden nicht weitergeschrieben oder gelöscht;
sie können deshalb weiterhin das alte Passwort enthalten. Alte Programmversionen
lesen ausschließlich ihren alten Konfigurationsstand.

Der einzelne KVS-Schreibaufruf ist keine Zusage einer atomaren, absturzsicheren
Dateiersetzung. Es gibt keinen zusätzlichen Prozesslock für parallele Setup-
Änderungen; zuletzt gespeicherte Änderungen gewinnen. Die bestehende gemeinsame
Nutzung von Ansichtsschlüsseln bei identischen Projekt-IDs bleibt erhalten.

## Abgleich mit dem Untersuchungsbericht

Grundlage ist [die Analyse vom 11. November 2026](MARIADB_VERBINDUNGEN_ANALYSE.md).
Relevante Änderungen und Entscheidungen gegenüber diesem historischen Stand:

- Setup war bereits 480 × 450 Pixel groß und enthielt MQTT-Einstellungen.
  Das reduzierte Setup-Layout ist jetzt 480 × 335 Pixel groß und erhält diese
  Einstellungen; die Zugangsdaten stehen in einem separaten Detailfenster.
- `ConfigData` besaß inzwischen zusätzlich `mqtt`. Die Persistenz enthält daher
  das gesamte Setup einschließlich MQTT und CSV statt nur eines MariaDB-Arrays.
- Mit der Lupenausschnittspeicherung existiert ein sechster Connectorpfad.
- Der aktuelle Auftrag erlaubt kein Löschen. Entfallen ist deshalb die frühere
  Auswahlwahl nach dem Löschen; verbleibt ein leerer oder fehlender Verweis,
  wird keine Ersatzverbindung automatisch ausgewählt.
- Neu und Bearbeiten erfolgen im Detailfenster. Erst dessen erfolgreicher
  Abschluss übernimmt den Eintrag in den Setup-Arbeitsbestand; ein Abbruch
  hinterlässt keinen neuen oder teilweise geänderten Eintrag.
- Namen sind frei wählbar und eindeutig; IDs bleiben davon unabhängig.
- Ein Persistenzcallback speichert vor dem Schließen. Der Hauptablauf übernimmt
  danach direkt das erfolgreich gespeicherte Ergebnis, statt es erneut einzulesen.
- Die aktive Nutzungs-Portregel, die übrigen DataSources und der vollständige
  Cache-Reset bleiben erhalten. Die lokale Klartextablage der Profile entfällt;
  die Passwortausgabe bleibt unterbunden.

## Überprüfung

`configsettings` prüft Altimport einschließlich Sonderzeichen im Passwort,
unvollständige Altbestände, Neu/Bearbeiten, stabile Identität, aktive Auswahl,
Serialisierung/Neustart, leere Listen ohne Reimport, ungültige Namen/IDs,
beschädigte und unbekannte Formate, Speicherfehler sowie alle DataSources und
die Migration der MQTT-Bindungsarten. Ein temporärer Dateirundlauf und injizierte
Speicheradapter verwenden keine produktiven KVS-Daten.

`configsettings_ui` bedient Setup, Liste, Kontextmenü-Aktionen und Detailfenster.
Es prüft Neu, Bearbeiten, Auswahl, Passwortmaskierung, das ausschließlich
vorhandene Bearbeiten-Menü, Namensvalidierung ohne Eingabeverlust,
Verbindungstest mit den aktuellen Eingaben einschließlich bereinigter Fehler,
Aktualisierung nach Umbenennen, Speicherfehler mit erneutem Speichern und
Abbruch auf Detail- und Setup-Ebene. Zusätzlich laufen die bisherigen Setup- und
CSV-Lader-Regressionen. Der optionale MariaDB-Ausschnitttest verwendet nun
ebenfalls ein Profil statt der entfernten Einzelwerte.

`configsettings_connection` prüft mit zwei temporären lokalen TCP-Listenern
alle sechs tatsächlichen Connectorpfade jeweils für beide aktiven Profile.
Nur der ausgewählte Listener darf angesprochen werden. Der Listener beendet den
Handshake vor Authentifizierung oder SQL; dadurch werden weder Zugangsdaten
gesendet noch Datenbanken verändert. Ohne aktive Verbindung darf kein Listener
angesprochen werden.

Historischer Prüfstand des Dialogumbaus vom 25. November 2026: Vollständiger CMake/Ninja-Build
mit Clang 21.1.8 in `.cache/mariadb-verbindungen-build` erfolgreich. Alle 14
aktivierten CTest-Fälle waren erfolgreich. Nach Ergänzung der Prüfungen für
Maus-/Tastatur-Kontextziele, leere Listen und erste Neuanlage wurden die drei
Konfigurationsregressionen nochmals erfolgreich ausgeführt. Die im Projekt
deaktivierten Fälle `mrdb` und `ausschnitt_mariadb` wurden nicht ausgeführt.
Der Linker meldet die bestehende `importeddllmain`-Warnung der MariaDB-Bibliothek.

Die Testsitzung konnte die Verwaltungsfenster nicht in den Vordergrund bringen;
`TrackPopupMenu` wurde dadurch sofort abgebrochen. Die Kontextmenütests prüfen
deshalb den tatsächlichen Menüaufbau, Zielauflösung per `WM_CONTEXTMENU` mit
Mauskoordinaten und Tastaturposition sowie die Aktionen mit einer injizierten
Menüauswahl. Die native Popup-Anzeige und physische Rechtsklick-/Tastenbedienung
müssen in einer interaktiven Sitzung zusätzlich geprüft werden. Der Test-Button
wird mit injizierten erfolgreichen und fehlschlagenden Testern geprüft; die
echten Connectorpfade werden separat mit lokalen TCP-Endpunkten geprüft.

Es waren keine
`ESTW_AUSSCHNITT_TEST_*`-Zugangsdaten für eine isolierte MariaDB-Testdatenbank
gesetzt. Erfolgreiche Anmeldung, Schema und SQL-Schreibzugriffe gegen zwei echte
MariaDB-Datenbanken sind deshalb nicht geprüft. Die produktive KVS-Konfiguration
wurde weder geöffnet noch verändert; der echte KVS-Datei-Schreibpfad und ein
Prozessneustart mit produktivem KVS sind nicht Teil des automatisierten Tests.

Die Entfernung der eingebauten Datenquelle und die Migration des früher
gespeicherten Quellenwerts `2` sind ebenfalls Bestandteil dieses Builds und der
Konfigurationsregressionen.
