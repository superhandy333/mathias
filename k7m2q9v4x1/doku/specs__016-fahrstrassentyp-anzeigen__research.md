# Untersuchung und Entwurfsentscheidungen: Fahrstraßentyp in der Liste

Bezug: [spec.md](spec.md), [plan.md](plan.md). Der vorhandene Code ist Istzustand; fachliche Vorgaben bleiben in den `.agents`-Dokumenten.

## 1. Eindeutiger Typkatalog

**Decision**: Nur `TypId = 1` als `Rangier` und `TypId = 2` als `Zug` anzeigen.

**Rationale**: `FahrstrassenTypId` im Code, Datenmodell und Validierung definieren ausschließlich diese zwei Werte. Die Detailbearbeitung benennt dieselbe Semantik.

**Alternatives considered**: Einen allgemeinen Fallbacktext wie „Unbekannt“ oder die numerische ID anzeigen würde eine Darstellung für ungültige Daten erfinden. Das widerspricht dem Benutzerauftrag.

## 2. Gemeinsamer Listenaufbau

**Decision**: Die neue Spalte ausschließlich in `convert_fahrstrassen_to_listviewdata` ergänzen.

**Rationale**: Sowohl globaler Dialog als auch projektbezogene Liste beziehen ihre `ListViewData` über dieselbe Konvertierung. Ein Zusatz dort erreicht beide Kontexte ohne Duplikate.

**Alternatives considered**: Änderungen in `main.cpp` oder separaten Formularpfaden würden dieselbe Darstellung zweimal implementieren und könnten globale/projektspezifische Listen auseinanderlaufen lassen.

## 3. Spaltenposition und Zeilenform

**Decision**: Header und Zelle unmittelbar nach `FS-ID` einfügen. Endgültige Reihenfolge: `Proj-ID`, `Projekt`, `FS-ID`, `Typ`, `Bezeichnung`, `Beschreibung`.

**Rationale**: Das entspricht dem ausdrücklichen Auftrag und stellt den Typ direkt neben die stabile Fahrstraßenidentität.

**Alternatives considered**: Typ ans Ende setzen wäre leichter für vorhandene Indexannahmen, widerspricht aber der geforderten Position. Etwaige interne Indexabhängigkeiten müssen über Namen beziehungsweise Zeilenmodell statt über die neue Zellposition vermieden werden.

## 4. Stabilität der Auswahl

**Decision**: `RowID` unverändert auf `Fahrstrasse.Id` belassen. Die Anzeigezelle darf nicht als neue Identität oder Schlüssel verwendet werden.

**Rationale**: Auswahl, Doppelklick, Detailbearbeitung und Aktualisierung verwenden `RowID`; die neue Zellposition soll diese Pfade nicht verändern.

**Alternatives considered**: Typ in `RowID` oder Zellbezeichnung codieren würde stabile Referenzen aufbrechen.

## 5. Detailbearbeitung und Persistenz

**Decision**: Detail-PropertyGrid und Schreibpfade nicht ändern. Die vorhandene Typ-ID bleibt dort editierbar, soweit Datenquelle und Validierung dies erlauben. Bei Listenaktualisierung wird der lesbare Text neu aus dem bestehenden `TypId` abgeleitet.

**Rationale**: Die neue Spalte ist ausdrücklich Anzeige. Eine zweite Schreiblogik würde den Auftrag erweitern und bestehende Sofort-Speicherpfade duplizieren.

**Alternatives considered**: Eine editierbare Listenzelle würde bestehende PropertyGrid-Regeln umgehen.

## 6. Breite und Testbarkeit

**Decision**: Eine Spaltenbreite für `Rangier` vorsehen. Konvertierungstests prüfen Header, Zellwerte und `RowID`; bestehende UI-/Detailtests sichern Auswahl und Aktualisierung.

**Rationale**: Exakte Pixelabnahme ist nur beschränkt automatisierbar, aber die geforderte Spaltenfolge und Datenabbildung lassen sich deterministisch testen.

**Alternatives considered**: Nur manueller UI-Test wäre anfälliger für spätere Index-/Headerregressionen.

## Ergebnis

Keine offenen technischen oder fachlichen Klärungen. Die Änderung ist auf den vorhandenen gemeinsamen Listenaufbau begrenzt.
