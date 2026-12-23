# Strukturvergleich der beiden `estw`-Datenbanken

Stand 23. Dezember 2026

Der Vergleich basiert ausschließlich auf lesenden Metadatenabfragen. Daten und Strukturen blieben unverändert. Tabelleninhalte, laufende AUTO_INCREMENT-Zähler und Erstellungszeitpunkte wurden beim Vergleich ausgeklammert.

## 1. Übersicht

| Eigenschaft | Port 3300 (Docker) | Port 3306 (lokal) |
|---|---:|---:|
| MariaDB-Version | 11.3.2 | 10.11.14 |
| Tabellen | 8 | 6 |
| Tabellenspalten insgesamt | 73 | 38 |
| Views | 1 | 1 |
| Trigger | 2 | 2 |
| Gespeicherte Prozeduren und Funktionen | 0 | 0 |
| Events | 0 | 0 |
| Standardzeichensatz | utf8mb4 | utf8mb4 |
| Standardkollation | utf8mb4_general_ci | utf8mb4_general_ci |

## 2. Vergleich der Tabellen

| Tabelle | Spalten 3300 | Spalten 3306 | Ergebnis |
|---|---:|---:|---|
| elemente | 19 | 19 | identisch |
| elementtypen | 3 | 3 | identisch |
| fahrstrassen | 6 | 5 | zusätzliche Spalten auf 3300 |
| fahrstrassenelemente | 5 | 5 | identisch |
| fahrstrassenelementtypen | 3 | 3 | identisch |
| panelelemente | 6 | – | nur 3300 |
| projekte | 27 | 3 | zusätzliche Spalten auf 3300 |
| signalpanel | 4 | – | nur 3300 |

## 3. Abweichende Tabellen

### `fahrstrassen`

Auf Port 3300 existiert eine zusätzliche Spalte.

| Spalte | Datentyp | NULL erlaubt | Standardwert | 3300 | 3306 |
|---|---|---|---:|---|---|
| `standardfahrstrasse` | tinyint(1) | Nein | 0 | vorhanden | fehlt |

Alle übrigen Spalten, Indizes und Fremdschlüssel sind identisch.

### `projekte`

Auf Port 3300 existieren 24 zusätzliche Spalten für acht Koordinaten- und Zoomgruppen. Alle sind als `NOT NULL` definiert.

| Spalten | Datentyp | Standardwert | 3300 | 3306 |
|---|---|---:|---|---|
| `x1`, `y1` | int(11) | 0 | vorhanden | fehlt |
| `zoom1` | float | 1 | vorhanden | fehlt |
| `x2`, `y2` | int(11) | 0 | vorhanden | fehlt |
| `zoom2` | float | 1 | vorhanden | fehlt |
| `x3`, `y3` | int(11) | 0 | vorhanden | fehlt |
| `zoom3` | float | 1 | vorhanden | fehlt |
| `x4`, `y4` | int(11) | 0 | vorhanden | fehlt |
| `zoom4` | float | 1 | vorhanden | fehlt |
| `x5`, `y5` | int(11) | 0 | vorhanden | fehlt |
| `zoom5` | float | 1 | vorhanden | fehlt |
| `x6`, `y6` | int(11) | 0 | vorhanden | fehlt |
| `zoom6` | float | 1 | vorhanden | fehlt |
| `x7`, `y7` | int(11) | 0 | vorhanden | fehlt |
| `zoom7` | float | 1 | vorhanden | fehlt |
| `x8`, `y8` | int(11) | 0 | vorhanden | fehlt |
| `zoom8` | float | 1 | vorhanden | fehlt |

## 4. Fehlende Tabellen auf Port 3306

Beide Tabellen verwenden InnoDB und den Standardzeichensatz utf8mb4 mit der Kollation utf8mb4_general_ci.

### `signalpanel`

| Spalte | Datentyp | NULL erlaubt | Besonderheit |
|---|---|---|---|
| `id` | int(11) | Nein | Primärschlüssel |
| `bezeichnung` | varchar(50) | Nein | UNIQUE |
| `beschreibung` | varchar(254) | Ja | DEFAULT NULL |
| `zoom` | float | Nein | DEFAULT 1 |

Die Prüfbedingung `zoom > 0` verlangt einen positiven Zoomwert.

### `panelelemente`

| Spalte | Datentyp | NULL erlaubt | Besonderheit |
|---|---|---|---|
| `ID` | int(11) | Nein | Primärschlüssel, AUTO_INCREMENT |
| `panel_id` | int(11) | Nein | Fremdschlüssel |
| `element_id` | int(11) | Nein | Fremdschlüssel |
| `posx` | int(11) | Nein | |
| `posy` | int(11) | Nein | |
| `art` | enum('KS','HV','HL') | Nein | ASCII, ascii_bin |

#### Indizes und Beziehungen

| Typ | Definition |
|---|---|
| PRIMARY KEY | `ID` |
| UNIQUE | `panel_id`, `posx`, `posy` |
| INDEX | `element_id` |
| FOREIGN KEY | `element_id` → `elemente.id` |
| FOREIGN KEY | `panel_id` → `signalpanel.id` |
| CHECK | `art IN ('KS','HV','HL')` |

## 5. Views

Die Definition von `v_fse` einschließlich SQL-Abfrage und Definer ist auf beiden Instanzen identisch.

## 6. Trigger

Die beiden Trigger auf `fahrstrassenelemente` haben auf beiden Instanzen jeweils denselben Programmcode.

| Trigger | Programmcode | SQL-Modus |
|---|---|---|
| `check_projekt_id_on_insert` | Identisch | Unterschiedlich |
| `check_projekt_id_on_update` | Identisch | Unterschiedlich |

Der gespeicherte SQL-Modus kann das Ausführungsverhalten beeinflussen.

- **Port 3300** verwendet `STRICT_TRANS_TABLES,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION`.
- **Port 3306** verwendet `NO_AUTO_VALUE_ON_ZERO`.

## 7. Zusammenfassung

| Vergleichsergebnis | Anzahl |
|---|---:|
| Identische Tabellen | 4 |
| Unterschiedliche gemeinsame Tabellen | 2 |
| Fehlende Tabellen auf 3306 | 2 |
| Fehlende Spalten in gemeinsamen Tabellen auf 3306 | 25 |
| Fehlende Spalten einschließlich fehlender Tabellen auf 3306 | 35 |
| Identische Views | 1 |
| Trigger mit unterschiedlichem SQL-Modus | 2 |
| Fehlende Tabellen auf 3300 | 0 |

Die Docker-Datenbank auf Port 3300 enthält sämtliche Tabellen und Spalten von Port 3306. Die zusätzlichen Strukturen betreffen hauptsächlich die Signalpanels, die Speicherung von Koordinaten und Zoomstufen sowie die Standardfahrstraße.
