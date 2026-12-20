# Feature Specification: Zentrale MariaDB-Verbindungsdaten

**Feature Branch**: `012-mariadb-bigtable`

**Created**: 2026-12-17

**Status**: Draft

**Input**: User description: `Nimmt \CPP\estw\estw3\speckit-estw3-bigtable.md als Specify`

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
|--------------------------------|---------------|--------------------------------------------|
| [MariaDB-Verbindungen: Bedienung](../../.agents/MARIADB_VERBINDUNGEN.md#bedienung) | Aktuelle Fachvorgabe; bestehendes Soll mit beauftragter Abweichung für das Löschen | BEST-001 bis BEST-006; FR-001 bis FR-010 |
| [MariaDB-Verbindungen: Modell und Zugriff](../../.agents/MARIADB_VERBINDUNGEN.md#modell-und-zugriff) | Aktuelle Fachvorgabe | BEST-001, BEST-004; FR-001, FR-003 |
| [MariaDB-Verbindungen: Speicherung und Migration](../../.agents/MARIADB_VERBINDUNGEN.md#speicherung-und-migration) | Aktueller Ist-/Sollstand; lokale Profilablage wird beauftragt abgelöst | FR-011 bis FR-014 |
| [Lademechanismus Daten](../../.agents/lademechanismus_daten.md) | Aktuelle Fachvorgabe | BEST-003, BEST-004; FR-001, FR-005, FR-017 |
| [ConfigData und DataSource](../../.agents/estw.md#28-configdata--datasource) | Aktuelle fachliche und Modellbeschreibung | BEST-002; FR-001, FR-003, FR-018 |
| [MainForm: Datenquellenanzeige](../../.agents/mainform.md) | Aktuelle Bedienvorgabe | BEST-005; FR-004 |
| [Mehrere MariaDB-Verbindungen: Analyse](../../.agents/MARIADB_VERBINDUNGEN_ANALYSE.md) | Historischer Untersuchungsbericht vom 11.11.2026; ausschließlich Kontext | Keine eigenständige Sollquelle |
| [Constitution](../../.specify/memory/constitution.md) | Verbindliche Arbeits- und Nachweisregeln | Quellenstatus, Abweichungstrennung und Verifikation |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
|---------|-------------------------|-----------------------------|
| BEST-001 | [MariaDB-Verbindungen: Modell und Zugriff](../../.agents/MARIADB_VERBINDUNGEN.md#modell-und-zugriff) verwendet eine stabile Profil-ID und löst die aktive Verbindung zentral auf. | Eine Umbenennung oder Feldänderung verändert die ID nicht; alle Datenzugriffe derselben estw3-Instanz verwenden dieselbe lokal ausgewählte ID. |
| BEST-002 | [ConfigData / DataSource](../../.agents/estw.md#28-configdata--datasource) erhält Local CSV, MariaDB und mrdb als getrennte Datenquellen. | CSV und mrdb bleiben ohne Verbindungsdaten vom zentralen Dienst nutzbar; ihre Einstellungen bleiben lokal. |
| BEST-003 | [Lademechanismus](../../.agents/lademechanismus_daten.md) lädt Stellwerksdaten erst bei Bedarf. | Programmstart und Setup öffnen ohne automatisch alle Stellwerksdaten zu laden; der Cache wird nach erfolgreichem Setup-Speichern zurückgesetzt. |
| BEST-004 | [Lademechanismus](../../.agents/lademechanismus_daten.md) behandelt eine fehlende aktive Verbindung als verständlichen Setup-Hinweis. | Ohne gültige Auswahl wird kein anderer Datensatz automatisch verwendet und kein Datenzugriff gestartet. |
| BEST-005 | [MainForm](../../.agents/mainform.md) zeigt bei MariaDB Name, Host und Port der aktiven Verbindung. | Nach Auswahlwechsel oder erfolgreichem Speichern zeigt das Hauptfenster die aufgelösten Werte der aktiven Verbindung. |
| BEST-006 | [MariaDB-Verbindungen: Bedienung](../../.agents/MARIADB_VERBINDUNGEN.md#bedienung) behält Arbeitskopie, maskiertes Passwort, freiwilligen Verbindungstest und Verwerfen bei Abbruch bei. | Detail-Speichern verändert nur die Arbeitskopie; Testen speichert nichts; Abbrechen verwirft nach Rückfrage geänderte Eingaben. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
|---------------------|-----------------------------|------------------------------------|
| FR-006, FR-009 | [Bestehende Bedienung](../../.agents/MARIADB_VERBINDUNGEN.md#bedienung) enthält Bearbeiten und Löschen. | Die Löschfunktion entfällt vollständig. Verbindungsdaten sind zentrale, dauerhafte Stammdaten und werden im Setup ausschließlich angelegt oder bearbeitet. |
| FR-001, FR-011 bis FR-014 | [Speicherung und Migration](../../.agents/MARIADB_VERBINDUNGEN.md#speicherung-und-migration) speichert Profile und Auswahl gemeinsam lokal. | Profile einschließlich Zugangsdaten werden zentral verwaltet; lokal bleibt nur die aktive Profil-ID. Dies ermöglicht abhängigen Konsumenten einen gemeinsamen Bestand. |
| FR-007, FR-008 | Die bestehende Bedienung erlaubt leere Passwörter und verwendet lokale Namens-/Portregeln. | Für zentrale Profile sind alle verbindungsbezogenen Pflichtfelder einschließlich Passwort auszufüllen. Der gültige zentrale Portbereich bleibt vom Bereich für aktive Nutzung getrennt. |

### Widersprüche und offene Entscheidungen

- Die aktuelle Projektdokumentation beschreibt eine Löschfunktion und lokale Profilablage. Diese Vorgaben werden für das neue Feature durch den ausdrücklichen Benutzerauftrag ersetzt; `Kein Löschen` und zentrale Ablage sind daher verbindlich.
- Der zentrale Bestand darf keine atomare Versionsprüfung garantieren. Für dieses Feature wird der Stand vor dem Überschreiben geprüft; das verbleibende Zeitfenster zwischen Prüfung und Schreiben gilt als bekannte Grenze, nicht als verdeckte Zusage.
- Keine fachlich offenen Entscheidungen wurden festgestellt. Wo die Eingangsbeschreibung keine Zahl vorgibt, gelten die nachfolgend dokumentierten Annahmen.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Gemeinsame Verbindung verwenden (Priority: P1)

Als Anwender wähle ich eine zentral vorhandene MariaDB-Verbindung in estw3 aus und verwende sie wie bisher für den Zugriff auf Stellwerksdaten.

**Why this priority**: Dies erhält den Kerngeschäftsablauf der Anwendung und stellt sicher, dass alle abhängigen Konsumenten denselben Verbindungsbestand verwenden.

**Independent Test**: Kann mit einem isolierten Bestand aus drei Testprofilen geprüft werden, indem ein Profil ausgewählt, die Anwendung neu gestartet und anschließend ein Datenzugriff mit dem ausgewählten Profil simuliert wird.

**Acceptance Scenarios**:

1. **Given** ein zentraler Bestand mit mehreren Verbindungsprofilen und eine lokal gespeicherte aktive ID, **When** estw3 MariaDB-Daten benötigt, **Then** wird genau das Profil mit dieser ID aufgelöst und verwendet.
2. **Given** zwei lokale estw3-Konfigurationen mit unterschiedlichen aktiven IDs, **When** eine Konfiguration ihre Auswahl ändert, **Then** bleibt die Auswahl der anderen Konfiguration unverändert.
3. **Given** die aktive ID fehlt im zentralen Bestand, **When** estw3 einen MariaDB-Datenzugriff versucht, **Then** wird keine andere Verbindung automatisch verwendet und der Anwender erhält einen verständlichen Hinweis auf das Setup.

---

### User Story 2 - Verbindung im Setup anlegen oder bearbeiten (Priority: P1)

Als Anwender verwalte ich Verbindungsdaten über das estw3-Setup, indem ich ein Profil neu anlege oder ein bestehendes Profil bearbeite.

**Why this priority**: Ohne diese Benutzerreise kann der gemeinsame Bestand weder aufgebaut noch korrigiert werden.

**Independent Test**: Kann vollständig in der Verbindungsverwaltung mit einem isolierten Testbestand geprüft werden, einschließlich Detaildialog, Test, Abbrechen und endgültigem Setup-Speichern.

**Acceptance Scenarios**:

1. **Given** eine leere Verbindungsverwaltung, **When** ich **Neu** wähle und ein gültiges Profil abschließe, **Then** erhält das Profil eine stabile ID und wird nach bestätigtem Setup-Speichern im gemeinsamen Bestand verfügbar.
2. **Given** ein bestehendes Profil, **When** ich dessen Namen oder Zugangsdaten ändere und das Setup speichere, **Then** bleibt die ID erhalten und abhängige Konsumenten erhalten bei der nächsten Auflösung die geänderten Daten.
3. **Given** geänderte Detaildaten, **When** ich testen oder nur das Detailfenster speichern, **Then** werden keine gemeinsamen Daten geschrieben; erst das bestätigte Speichern des Setups überträgt die Arbeitskopie.
4. **Given** eine markierte Profilzeile, **When** ich Maus- oder Tastaturkontextmenü öffne, **Then** ist ausschließlich **Bearbeiten** verfügbar und es gibt keinerlei Löschoption.

---

### User Story 3 - Lokale Altbestände kontrolliert übernehmen (Priority: P1)

Als Anwender überführe ich vorhandene lokale MariaDB-Verbindungsdaten kontrolliert in den zentralen Bestand, ohne fremde Profile zu überschreiben oder Duplikate zu erzeugen.

**Why this priority**: Bestehende Installationen müssen ohne Datenverlust und ohne manuellen Neuaufbau weiterarbeiten können.

**Independent Test**: Kann mit temporären Altformaten, einem simulierten gemeinsamen Bestand und einem lokalen Testkonfigurationsspeicher vollständig nachvollzogen werden.

**Acceptance Scenarios**:

1. **Given** lokale Profile aus dem bisherigen Gesamtsatz oder aus Einzelschlüsseln, **When** ich die Übernahme öffne, **Then** sehe ich vor jeder Übertragung Ziel, Profilnamen und mögliche Konflikte.
2. **Given** eine Namens- oder ID-Kollision, **When** die Vorschau angezeigt wird, **Then** wird kein fremdes Profil still überschrieben und ich entscheide ausdrücklich über Zuordnung, Korrektur oder Zurückstellen.
3. **Given** eine teilweise ausgeführte oder abgebrochene Übernahme, **When** ich sie wiederhole, **Then** werden bereits übernommene Profile erkannt und nicht dupliziert.
4. **Given** eine erfolgreich abgeschlossene Migration, **When** der zentrale Bestand später leer ist oder ein Profil fehlt, **Then** wird der lokale Altbestand nicht erneut importiert.

---

### User Story 4 - Bei Ausfällen sicher weiterarbeiten (Priority: P2)

Als Anwender erkenne ich bei Netzwerk-, Berechtigungs- oder Datenfehlern eindeutig, was gespeichert wurde und kann mit lokalen Datenquellen weiterarbeiten.

**Why this priority**: Sichere Fehlerbehandlung verhindert Datenverlust, Fehlkonfigurationen und vermeintlich erfolgreiche Speichervorgänge.

**Independent Test**: Kann ausschließlich gegen einen simulierten zentralen Dienst geprüft werden, indem Ausfälle vor und nach Schreibvorgängen erzeugt werden.

**Acceptance Scenarios**:

1. **Given** der zentrale Dienst ist nicht erreichbar, **When** ich CSV oder mrdb verwende, **Then** bleiben Start und Datenzugriff dieser Quellen funktionsfähig.
2. **Given** ein Schreibvorgang endet mit unbekanntem Ergebnis, **When** estw3 den Status abgleicht, **Then** werden bestätigte, offene und unklare Vorgänge getrennt dargestellt und die Arbeitskopie bleibt erhalten.
3. **Given** ein Schreibfehler nach mindestens einem bereits bestätigten Vorgang, **When** ich den Dialog schließe, **Then** wird nicht behauptet, die bereits erfolgten Änderungen seien rückgängig.
4. **Given** ein beschädigtes oder widersprüchliches Profil, **When** der gemeinsame Bestand geladen wird, **Then** wird der Bestand als fehlerhaft bezeichnet und es erfolgen keine Schreibzugriffe.

### Edge Cases

- Ein erfolgreich geladener leerer Bestand ist von einem Netzwerk- oder Berechtigungsfehler unterscheidbar und darf angezeigt werden.
- Beim ersten Profil in einer leeren Liste wird dieses lokal vorausgewählt; bei fehlender lokaler ID wird kein anderes Profil automatisch gewählt.
- Externe Ergänzungen, die nicht betroffen sind, bleiben beim Speichern erhalten.
- Ein externer Konflikt mit einem bearbeiteten Profil führt zu erneuter Prüfung statt ungefragtem Überschreiben.
- Eine Profil-ID fehlt, ist doppelt, widerspricht dem Dokumentinhalt oder entspricht der Null-ID.
- Name, Host, Datenbank, Benutzer oder Passwort ist leer beziehungsweise besteht nur aus Leerraum.
- Namen unterscheiden sich nur durch Groß-/Kleinschreibung oder äußere Leerzeichen.
- Ports 1 bis 65535 sind zentral speicherbar; aktive Nutzung und Test verwenden weiterhin den bestehenden begrenzten Nutzungsbereich.
- Eine Antwort bleibt nach dem Senden unklar, etwa durch einen Timeout; der tatsächliche Zustand muss erneut ermittelt werden.
- Die lokale Speicherung der aktiven Auswahl schlägt fehl, nachdem die zentrale Änderung erfolgreich war.
- Der Benutzer bricht die Migration ab oder die Anwendung beendet sich zwischen Vorschau, zentralem Schreiben und lokalem Migrationsabschluss.
- Während offener Detail-Eingaben wird der zentrale Bestand neu geladen.
- Produktivschlüssel oder Produktivdaten sind in automatisierten Tests nicht vorhanden und dürfen nicht erforderlich sein.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Das System MUSS MariaDB-Verbindungsprofile aus genau einer gemeinsamen, zentralen Quelle laden und für den Datenzugriff durch die lokale aktive Profil-ID auflösen.
- **FR-002**: Das System MUSS lokale DataSource-, CSV-, MQTT-, Start- und Ansichtseinstellungen unabhängig vom zentralen Profilbestand erhalten.
- **FR-003**: Das System MUSS bei mehreren lokalen Installationen eine unabhängige aktive Profil-ID je Installation unterstützen.
- **FR-004**: Das System MUSS bei einer gültigen MariaDB-Auswahl Name, Host und Port im Hauptfenster anzeigen; bei fehlender Auswahl MUSS es den Zustand verständlich kennzeichnen.
- **FR-005**: Das System DARF bei fehlender oder ungültiger aktiver ID keine Ersatzverbindung wählen und MUSS vor einem Datenzugriff auf die Korrektur im Setup verweisen.
- **FR-006**: Das Setup MUSS Verbindungsprofile ausschließlich anlegen oder bearbeiten; es DARF keine Funktion, Schaltfläche, Tastenkombination oder Bestätigung zum Löschen von Profilen bereitstellen.
- **FR-007**: Das System MUSS jedes Profil mit stabiler, eindeutiger ID sowie nichtleeren Werten für Name, Host, Port, Datenbank, Benutzer und Passwort speichern.
- **FR-008**: Das System MUSS Namen nach Entfernung äußerer Leerzeichen ohne Beachtung der Großschreibung eindeutig halten und Ports in ihrem zugelassenen Gesamtbereich unverändert übernehmen.
- **FR-009**: Das System DARF für Verbindungsprofile keinen Löschvorgang auslösen und DARF den zentralen Bestand weder leeren noch als pauschal ersetzten Gesamtsatz behandeln.
- **FR-010**: Detail-Speichern, Verbindungstest, Abbruch und reine Änderung der lokalen Auswahl DÜRFEN keinen zentralen Profilschreibzugriff erzeugen; nur bestätigtes Setup-Speichern überträgt neue oder geänderte Profile.
- **FR-011**: Das System MUSS lokale Profile aus dem bisherigen Gesamtsatz und den bisherigen Einzelschlüsseln als einmalige Migrationsquellen unterstützen und dabei bereits existierende Zielprofile erkennen.
- **FR-012**: Das System MUSS vor der ersten Übertragung eine Vorschau mit Ziel, Namen und Konflikten zeigen und fremde Profile nur nach ausdrücklicher Entscheidung zuordnen oder ändern.
- **FR-013**: Das System MUSS nach abgeschlossener Migration eine erneute Übernahme lokaler Altprofile unterbinden, auch wenn ein zentrales Profil später fehlt.
- **FR-014**: Das System MUSS nach erfolgreicher zentraler Übertragung und Prüfung lediglich die lokale Zuordnung abschließen; alte lokale Daten DÜRFEN nur nach gesonderter Zustimmung bereinigt werden.
- **FR-015**: Das System MUSS die Schreibgrenze so durchsetzen, dass ein beschädigter, unvollständig geladener oder fehlerhaft gelesener Bestand keinen Schreibzugriff auslöst.
- **FR-016**: Das System MUSS vor dem Schreiben den betroffenen Bestand erneut prüfen, externe Änderungen oder Namenskonflikte erkennen und betroffene Profile nicht ungefragt überschreiben.
- **FR-017**: Das System MUSS zentrale Fehler, einen gültig leeren Bestand und lokal gespeicherte Einstellungen eindeutig voneinander unterscheiden.
- **FR-018**: CSV und mrdb MÜSSEN unabhängig von Erreichbarkeit und Berechtigung des zentralen Profildienstes start- und nutzbar bleiben.
- **FR-019**: Das System MUSS nach einem unklaren Schreibausgang den tatsächlichen Zustand neu feststellen und bestätigte, offene und unklare Änderungen getrennt behandeln.
- **FR-020**: Das System MUSS die Arbeitskopie bei Fehlern erhalten, Wiederholungen mit denselben Profil-IDs ermöglichen und bereits bestätigte Änderungen nicht als rückgängig darstellen.
- **FR-021**: Passwörter und Sicherheitsnachweise DÜRFEN weder in Profilübersichten noch in Benutzerhinweisen, Diagnoseausgaben oder Testberichten erscheinen.
- **FR-022**: Passwörter MUSS das System unverändert übertragen; die gemeinsame Ablage und ihre notwendige Zugriffsbeschränkung MUSS in der Einrichtungsdokumentation benannt werden.
- **FR-023**: Das System MUSS nach erfolgreichem Setup-Speichern den geladenen Stellwerksdatenbestand wie bisher verwerfen und bei nächster Nachfrage neu laden.

### Key Entities *(include if feature involves data)*

- **MariaDB-Verbindungsprofil**: Zentraler Stammdatensatz mit stabiler Identität, Anzeigename, Host, Port, Datenbank, Benutzer und Passwort.
- **Lokale aktive Auswahl**: Verweis einer estw3-Installation auf genau ein Profil; die Auswahl ist nicht Bestandteil des gemeinsamen Profildatensatzes.
- **Migrationszuordnung**: Nachvollziehbare Abbildung einer bisherigen lokalen Profilkennung auf die neue zentrale Identität einschließlich Migrationsstatus.
- **Arbeitskopie der Verbindungsverwaltung**: Noch nicht bestätigte Neu- oder Änderungseingaben einer laufenden Setup-Sitzung.
- **Speichervorgang**: Ergebniszustand eines oder mehrerer beabsichtigter zentraler Profiländerungen: bestätigt, offen oder unklar.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100 % der geänderten oder neu angelegten Testprofile sind nach Neustart unter derselben stabilen ID mit allen Feldern unverändert wieder lesbar.
- **SC-002**: In einer Prüfreihe mit mindestens zwei lokalen Konfigurationen verändert der Auswahlwechsel einer Konfiguration in 0 % der Fälle die Auswahl einer anderen Konfiguration.
- **SC-003**: In automatisierten Ablaufprüfungen lösen Detail-Speichern, Testen, Abbrechen und reine Auswahländerung jeweils 0 Schreibvorgänge aus; bestätigtes Setup-Speichern löst genau die tatsächlich neuen oder geänderten Profile aus.
- **SC-004**: 100 % der Prüfungen stellen sicher, dass weder Oberfläche noch Vorgangsprotokoll einen Verbindungsdatensatz löschen oder den gemeinsamen Bestand leeren kann.
- **SC-005**: Migrationstests für beide Altformate, Wiederholung, Namenskollision und unklare Antwort erzeugen 0 unbeabsichtigte Überschreibungen und 0 Duplikate.
- **SC-006**: Alle definierten Grenzwerte für Ports sowie Umlaute, Formularsonderzeichen und Rand-Leerzeichen im Passwort bestehen den vollständigen Schreib-Lese-Roundtrip unverändert.
- **SC-007**: CSV und mrdb bestehen ihre Start- und Nutzungsprüfungen auch dann zu 100 %, wenn der zentrale Profildienst unerreichbar ist.
- **SC-008**: In allen erfassten Benutzerhinweisen, Diagnoseausgaben und Testberichten erscheinen 0 Testpasswörter und 0 Sicherheitsnachweise.
- **SC-009**: Ein geübter Anwender kann in einer isolierten Abnahme ein Profil anlegen, speichern, auswählen und nach Neustart verwenden, ohne zusätzliche technische Eingriffe.

## Assumptions

- estw3 bleibt die einzige vorgesehene Verwaltungsoberfläche; abhängige Konsumenten lesen den gemeinsamen Bestand, ändern ihn jedoch im Rahmen dieses Features nicht.
- Die zentrale Quelle stellt einen eindeutigen, pro Profil adressierbaren gemeinsamen Bestand mit Lesen und Anlegen/Aktualisieren bereit. Eine Löschfähigkeit wird weder benötigt noch aufgerufen.
- Bestehende Profile können außerhalb einer laufenden estw3-Sitzung durch berechtigte Verwaltungen geändert werden; daher sind Konfliktprüfung und Aktualisierung erforderlich.
- Verbindungsprofile enthalten lesbare Zugangsdaten im gemeinsamen Datensatz. Betrieb, Zugriffsrechte, Übertragungsschutz und Sicherung des zentralen Dienstes müssen dies angemessen schützen.
- Die konkrete technische Schnittstelle zum zentralen Dienst und ihr vorhandener Austauschvertrag werden in der Planungsphase aus den Projektquellen abgeleitet, ohne die fachlichen Anforderungen dieser Spezifikation zu verändern.
- Keine echten Schlüssel oder Produktivdaten werden in automatisierten Tests oder während der Spezifikation verwendet.
- Bestehende Regeln für verzögertes Datenladen, Cache-Reset und Anzeige der aktiven Verbindung bleiben unverändert.
