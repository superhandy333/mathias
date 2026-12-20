# Phase 0: Technische Untersuchung

## Entscheidung 1: Windows-Transport projektlokal kapseln

**Decision**: `estw3` verwendet WinHTTP über einen projektspezifischen `BigTableConnectionClient`. Externe gemeinsame Dateien werden nicht geändert.

**Rationale**: WinHTTP ist auf der Windows-Zielplattform verfügbar, prüft TLS-Zertifikate, unterstützt Zeitlimits und vermeidet maschinengebundene libcurl-Pfade. Der Adapter liest URL und Schlüssel aus der Umgebung, kodiert Formulare, prüft Antworten und unterdrückt rohe Antwort-/Fehlertexte.

**Alternatives considered**:
- Direkter BigTable-Aufruf aus Formularen wurde verworfen, weil Tests, Konfliktprüfung und secretsichere Fehlerbehandlung mehrfach dupliziert würden.
- Der vorhandene gemeinsame HTTP-Client wurde verworfen, weil seine aktuelle libcurl-Einbindung ein nicht portables absolutes Werkzeug- und Laufzeitpfadmodell besitzt.
- Eine Änderung von `../../tools/http_client.*` wurde verworfen, weil dies außerhalb der erlaubten Änderungszone liegt.

## Entscheidung 2: Lokale Konfiguration Version 2 ohne Zugangsdaten

**Decision**: Die neue Konfiguration enthält `version=2`, DataSource, CSV, MQTT, aktive Profil-ID und Migrationsstatus/-zuordnung. Zentral geladene Profile befinden sich nur im Laufzeitspeicher. Altprofile werden für eine anstehende Migration aus den alten KVS-Formaten nur bei Bedarf gelesen.

**Rationale**: Damit erfüllt die lokale Konfiguration die Forderung nach keiner dauerhaften Vollkopie. Die stabile lokale aktive ID bleibt nach Neustart verfügbar, während der zentrale Bestand unabhängig geändert werden kann.

**Alternatives considered**:
- Weiterhin lokale Kopien nur als Cache speichern wurde verworfen, weil dies die zentrale Quelle untergräbt und Geheimnisse dupliziert.
- Sofortige Löschung aller Altwerte wurde verworfen; bereinigen ist erst nach Zustimmung zulässig.

## Entscheidung 3: Migration explizit und wiederanlauffähig

**Decision**: Der Gesamtprozess arbeitet in den Zuständen `nicht erforderlich`, `ausstehend`, `teilweise übertragen`, `zurückgestellt` und `abgeschlossen`. Einzelne Zuordnungen verwenden `ausstehend`, `bestätigt`, `zurückgestellt` oder `abgeschlossen`. Vor dem ersten Upload wird eine Vorschau gezeigt. Jeder importierte Altverweis erhält eine GUID-Zuordnung; Abschluss wird erst nach zentralem Rücklesen und lokalem Speichern des Markers gesetzt.

**Rationale**: Abbruch, Timeout und Teilerfolg müssen ohne stilles Überschreiben oder Duplikat wiederholbar sein.

**Alternatives considered**:
- Automatischer Upload beim Start wurde wegen fehlender Benutzerkontrolle verworfen.
- Ein pauschaler Import aller Profile pro Setup wurde verworfen, weil Konflikte und Teilerfolge nicht nachvollziehbar wären.

## Entscheidung 4: Repository trennen, UI nur Arbeitskopie

**Decision**: `ConnectionRepository` besitzt den fachlichen zentralen Bestand, erzeugt Diffs, prüft Konflikte und koordiniert Wiederholungen. `MariaConnectionListForm` arbeitet weiterhin mit einer Arbeitskopie und kennt keinen Transport. `ConfigForm` ruft das Repository beim Öffnen/Laden und beim bestätigten Speichern auf.

**Rationale**: Bestehende UI-Verträge bleiben erhalten, Transport ist automatisiert testbar und Detail-Speichern erzeugt weiterhin keinen zentralen Schreibzugriff.

**Alternatives considered**:
- BigTable direkt im Dialog speichern wurde verworfen, weil Detail-Speichern und Setup-Speichern dann nicht mehr sauber getrennt wären.
- Einen vollständigen zentralen Zustand aus jedem Formularzugriff neu laden wurde verworfen; geladen wird beim Öffnen und vor Schreibvorgängen.

## Entscheidung 5: Keine Löschoperation auf Daten- oder UI-Ebene

**Decision**: Das Kontextmenü enthält ausschließlich Bearbeiten. Repository, Client und Vertrag enthalten nur Aktionen 12 und 21. Es gibt keinen Löschstatus, Löschdiff oder Action 22.

**Rationale**: Dies entspricht dem expliziten Auftrag. Ein rein ausgeblendeter Button würde unzureichend sein, weil Test- oder Reparaturpfade weiterhin Löschen könnten.

**Alternatives considered**:
- Löschen vorbereiten, aber nicht anzeigen, wurde verworfen, weil unzulässiger Betrieb möglich bliebe.
- Fehlende lokale Auswahl als implizites Löschen behandeln wurde verworfen; es bleibt eine Auswahlkorrektur.

## Entscheidung 6: Konflikte ohne atomare Versionszusage

**Decision**: Vor dem Schreiben wird der betroffene Bestand vollständig neu geladen, IDs und Namen werden mit dem Ausgangsstand verglichen und neue/extern geänderte Zielprofile werden nicht ungefragt überschrieben. Nach jedem unklaren Ergebnis wird rückgelesen.

**Rationale**: Der vorhandene Vertrag liefert keine atomare Compare-and-Swap-Semantik. Die Prüfung verringert Konflikte und Wiederholung erzeugt denselben Zielzustand, darf aber keine Race-Freiheit versprechen.

**Alternatives considered**:
- Direktes Upsert ohne Vorabprüfung wurde wegen Überschreibungsrisiko verworfen.
- Gemeinsames Manifest/Versionsdokument wurde verworfen, weil es das vorhandene Profilformat und abhängige Leser ändern würde.

## Entscheidung 7: Asynchrone UI-Ausführung mit begrenzter Synchronisationsfläche

**Decision**: Lang laufende zentrale Vorgänge werden in einem Worker ausgeführt und melden nur abgeschlossene, secretsichere Ergebnisse zurück. Die modale Oberfläche zeigt Fortschritt, bleibt für Abbrechen/Statusverarbeitung verfügbar und verhindert parallele Speicheraktionen.

**Rationale**: Die Feature-Anforderung fordert Bedienbarkeit während längerer Netzanforderungen. Die Implementierung darf keine gleichzeitigen Setup-Speichervorgänge oder gleichzeitige Änderungen derselben Arbeitskopie erzeugen.

**Alternatives considered**:
- Synchrones Laden mit blockierender Statusanzeige wurde verworfen.
- Freier Parallelbetrieb mehrerer Upserts wurde verworfen, da Konflikt- und Fehlerzustände unübersichtlich würden.

## Entscheidung 8: Gemeinsames Testdoppelt über Transportgrenze

**Decision**: Repository- und Client-Tests injizieren ein Transportobjekt, das Formulare und Antworten aufzeichnet. UI-Tests injizieren alternativ ein Repository oder verwaltete vorbereitete Ergebnisse.

**Rationale**: Damit lassen sich Action, Kodierung, Duplikate, Konflikte, Fehler und Löschgrenzen prüfen, ohne BigTable-Produktivzugriff.

**Alternatives considered**:
- Nur Live-Service-Tests wurden wegen Produktivrisiko verworfen.
- Nur Parser-Unit-Tests wurden verworfen, weil Setup-Komposition und Wiederanlauf ungeprüft blieben.
