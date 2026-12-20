# Datenmodell: Zentrale MariaDB-Verbindungsdaten

## 1. Zentrales Verbindungsprofil

Ein zentrales Profil wird als genau ein Dokument unter seiner GUID gespeichert.

| Feld | Bedeutung | Regeln |
|------|-----------|--------|
| `schemaVersion` | Version des Profildokuments | Muss `1` sein. |
| `id` | Stabile technische Profilidentität | GUID Standardformat `D`, nicht Null, einmalig; identisch mit dem BigTable-Schlüssel. |
| `name` | Anzeigename | Nach Entfernen äußerer Leerzeichen nicht leer; global ohne Groß-/Kleinschreibung eindeutig. |
| `host` | MariaDB-Host | Nicht leer und nicht nur Leerraum. |
| `port` | Netzwerkport | JSON-Ganzzahl 1 bis 65535; aktive Nutzung/Test weiterhin 1024 bis 49151. |
| `database` | Datenbankname | Nicht leer und nicht nur Leerraum. |
| `user` | Benutzername | Nicht leer und nicht nur Leerraum. |
| `password` | Passwort | Nicht leer und nicht nur Leerraum; Bytes werden unverändert übernommen. |

## 2. Lokale estw3-Konfiguration

Die neue lokale Konfiguration enthält keine Profile und keine Zugangsdaten.

| Feld | Bedeutung |
|------|-----------|
| `version` | Lokales Konfigurationsformat, Zielwert `2`. |
| `dataSource` | Local CSV, MariaDB oder mrdb. |
| `csvPath` | Lokaler CSV-Pfad. |
| `mqttMode` | Lokale MQTT-Bindungsart. |
| `mqttAddress` | Lokale MQTT-Adresse, abhängig von der Bindungsart. |
| `activeMariaProfileId` | Lokaler Verweis auf ein zentrales Profil; darf leer sein. |
| `connectionMigration` | Status und Zuordnung der lokalen Altprofile; enthält weder Passwörter noch andere Zugangswerte. |

## 3. Migrationszuordnung

Eine Zuordnung verbindet eine technische Alt-ID oder den eindeutigen Einzelschlüsselbestand mit einer zentralen GUID.

| Feld | Bedeutung |
|------|-----------|
| `legacyReference` | Bisherige lokale ID beziehungsweise Kennung des Einzelschlüsselformats. |
| `targetProfileId` | Zentrale GUID. |
| `state` | Mappings verwenden `ausstehend`, `bestätigt`, `zurückgestellt` oder `abgeschlossen`. |
| `lastKnownMatch` | Zulässige, secretsichere Vergleichskennung für Wiedererkennung. |

## 4. Arbeitskopie

Die Setup-Arbeitskopie enthält:

- zuletzt geladenen zentralen Ausgangsbestand,
- durch Neu/Bearbeiten geänderte Profile,
- lokale aktive ID,
- offene Migrationsvorschau,
- keine ableitbare Löschmenge.

Detail-Speichern verändert nur diese Arbeitskopie. Bestätigtes Setup-Speichern erzeugt ausschließlich neue oder geänderte Upserts.

## 5. Laufzeitbestände und Beziehungen

```text
Lokale Konfiguration 1 -- 0..1 aktive Profil-ID --> zentrales Profil
Zentrales Profil 1 -- 1 BigTable-Schlüssel --------> Profil-ID
Migrationszuordnung n -> 1 zentrales Profil
Setup-Arbeitskopie n -> zentrale Ausgangsprofile
Connectorzugriff -> aktuelle aktive Profil-ID -> zentrales Laufzeitprofil
```

## 6. Vorgangszustände beim Speichern

| Zustand | Bedeutung | Übergang |
|---------|-----------|----------|
| `offen` | Ein neues oder geändertes Profil wurde validiert, aber noch nicht gesendet. | `bestätigt` oder `unklar`. |
| `bestätigt` | Erfolgreiche Antwort und anschließender konsistenter Rücklesestand. | Abschluss. |
| `unklar` | Ergebnis der Anfrage konnte nicht zuverlässig bestimmt werden. | Rücklesen nach demselben ID-Schlüssel. |
| `konflikt` | Ausgangsstand weicht extern ab oder Name ist belegt. | Erneut laden, nach Benutzerentscheidung erneut planen. |
| `fehlgeschlagen` | Sicher abgewiesener Vorgang ohne Erfolg. | Erneut versuchen oder abbrechen. |

## 7. Migrationszustände

```text
nicht erforderlich -> ausstehend -> teilweise übertragen -> abgeschlossen
                         |                     ^
                         +-> zurückgestellt ---+
```

- Der Gesamtzustand von `connectionMigration` verwendet exakt die fünf Werte `nicht erforderlich`, `ausstehend`, `teilweise übertragen`, `zurückgestellt` und `abgeschlossen`.
- `Migrationszuordnung.state` beschreibt dagegen nur die einzelne Zuordnung und verwendet die vier Mappingwerte aus Abschnitt 3.
- `abgeschlossen` wird nur nach erfolgreicher zentraler Übertragung, Rücklesen und lokaler Speicherung erreicht.
- Ein abgeschlossener Migrationsmarker darf durch ein leeres oder fehlendes Zentralprofil nicht wieder auf `ausstehend` zurückgesetzt werden.
- Lokale Zugangsdaten werden weder in der v2-Konfiguration noch im Migrationsmarker repliziert.

## 8. Invarianten

- Es gibt höchstens eine aktive lokale Profil-ID.
- Eine fehlende aktive ID löst keinen automatischen Ersatz aus.
- Derselbe Profilname ohne Beachtung der Großschreibung darf nur einmal vorkommen.
- Eine Profiländerung behält die ID.
- Keine Modelloperation erzeugt eine Löschmenge oder markiert ein Profil als gelöscht.
- CSV, mrdb und andere lokale Einstellungen benötigen keine zentrale Profilauflösung.
- Fehlertexte und lokale Diagnosedaten enthalten keine Passwörter oder Sicherheitsschlüssel.
