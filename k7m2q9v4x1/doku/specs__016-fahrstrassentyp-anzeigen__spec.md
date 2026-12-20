# Feature Specification: Fahrstraßentyp in der Liste anzeigen

**Feature Branch**: `master` (kein Branch-Hook konfiguriert)

**Created**: 2026-12-20

**Status**: Draft

**Input**: User description: "Im Dialog Fahrstrassen soll zwischen FS-ID und Bezeichnung eine Anzeigespalte Typ mit Zug beziehungsweise Rangier ergänzt werden. Daten und vorhandene Funktionen bleiben unverändert; noch nicht implementieren."

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Datenstrukturen: Fahrstrassen](../../.agents/datenstrukturen.md#fahrstrassen) | Aktuelle fachliche Datenquelle; `typ_id = 1` bedeutet Rangierstraße, `2` bedeutet Zugstraße | FR-001, FR-002; BEST-001 |
| [Validierungsregeln: In Fahrstrassen](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen) | Aktuelle Gültigkeitsregel; `TypId` darf ausschließlich 1 oder 2 sein | FR-002, FR-005; BEST-001 |
| [Datensatzdetails: Fahrstrassen](../../.agents/DETAILBEARBEITUNG.md#bearbeitbare-felder) | Aktuelle Dialogvorgabe; Typ 1/2 bleibt weiterhin Bestandteil der Detailbearbeitung | FR-004, FR-005; BEST-002, BEST-003 |
| [Listenkonvertierung](../../converts.cpp) und [Dialogaufruf](../../main.cpp) des bestehenden Dialogs „Fahrstrassen“ | Istzustand als Untersuchungsquelle; aktuelle Reihenfolge ist `Proj-ID`, `Projekt`, `FS-ID`, `Bezeichnung`, `Beschreibung` und `RowID` bleibt die stabile Fahrstraßen-ID | FR-001, FR-003 bis FR-005; BEST-002 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Die Fachwerte von [Fahrstrasse](../../.agents/datenstrukturen.md#fahrstrassen) bleiben 1 = Rangierstraße und 2 = Zugstraße; die [Validierung](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen) lässt keine weiteren Werte zu. | Für jede gültige Fahrstraße ist die Anzeige eindeutig `Rangier` oder `Zug`; Datenwert und Datenmodell bleiben unverändert. |
| BEST-002 | Der bestehende Fahrstraßen-Listendialog verwendet seine stabile Zeilen-ID für Auswahl, Doppelklick und Detailbearbeitung. | Das Hinzufügen der Anzeigespalte verändert weder Auswahl noch Öffnen beziehungsweise Bearbeiten der korrekten Fahrstraße. |
| BEST-003 | Vorhandene Spalten, Filter, Sortierung, Breitenverhalten und Aktionen bleiben außerhalb der neuen Spalte funktionsgleich. | Alle bisherigen Anzeigen und Bedienwege funktionieren weiterhin; die neue Spalte wirkt nur als Anzeige. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-003 | Die Fahrstraßenliste enthält bislang Proj-ID, Projekt, FS-ID, Bezeichnung und Beschreibung, aber keine lesbare Typanzeige. | Eine neue Spalte `Typ` unmittelbar nach `FS-ID` ergänzt die Anzeige, damit Benutzer Rangier- und Zugstraße ohne Öffnen der Details unterscheiden können. |
| FR-002 | Typwerte sind bislang als `TypId` 1/2 im Datenmodell und in Details vorhanden. | In der Liste werden die bestehenden gültigen IDs lesbar als `Rangier` beziehungsweise `Zug` dargestellt. |

### Widersprüche und offene Entscheidungen

Keine fachliche Frage bleibt offen. Das Projektmodell und die zentrale Validierung kennen ausschließlich die Typen 1 und 2; zusätzliche Fahrstraßentypen sind daher derzeit nicht zu unterstützen. Ein unbekannter gespeicherter Typwert wäre bereits ungültige Projektdaten und wird in dieser Anzeige nicht mit einer erfundenen Bezeichnung belegt.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Fahrstraßentyp direkt erkennen (Priority: P1)

Als Benutzer möchte ich im Dialog „Fahrstrassen“ den Typ jeder Zeile direkt sehen, damit ich Zug- und Rangierstraßen unterscheiden kann, ohne die Details zu öffnen.

**Why this priority**: Die neue Spalte ist der Kern des Auftrags und liefert unmittelbar den beabsichtigten Informationsgewinn.

**Independent Test**: Den Dialog mit mindestens einer Rangierstraße und einer Zugstraße öffnen und die neue Spaltenposition sowie beide Anzeigen prüfen.

**Acceptance Scenarios**:

1. **Given** der Dialog enthält mindestens eine Rangierstraße, **When** die Tabelle angezeigt wird, **Then** steht in der Spalte `Typ` der Wert `Rangier`.
2. **Given** der Dialog enthält mindestens eine Zugstraße, **When** die Tabelle angezeigt wird, **Then** steht in der Spalte `Typ` der Wert `Zug`.
3. **Given** die Spaltenüberschriften werden betrachtet, **When** die neue Darstellung aktiv ist, **Then** steht `Typ` unmittelbar nach `FS-ID` und vor `Bezeichnung`.
4. **Given** mehrere Fahrstraßen desselben Typs, **When** die Liste angezeigt wird, **Then** erhält jede Zeile ihren eigenen korrekt abgeleiteten Typwert.

---

### User Story 2 - Bestehende Listenbedienung beibehalten (Priority: P1)

Als Benutzer möchte ich, dass die zusätzliche Spalte keine Auswahl, Detailöffnung oder sonstige bisherige Dialogfunktion verändert.

**Why this priority**: Die neue Spalte dient ausschließlich der Anzeige und darf keine funktionale Regression verursachen.

**Independent Test**: Eine Fahrstraße auswählen, einen Doppelklick ausführen und vorhandene Filter-/Listenfunktionen erneut verwenden.

**Acceptance Scenarios**:

1. **Given** eine Fahrstraßenzeile ist sichtbar, **When** sie markiert oder per Doppelklick geöffnet wird, **Then** wird weiterhin genau die Fahrstraße ihrer stabilen Fahrstraßen-ID bearbeitet.
2. **Given** vorhandene Filter oder Sortierungen werden verwendet, **When** die neue Spalte angezeigt wird, **Then** bleiben die bisherigen Filter- und Sortierfunktionen mit denselben Daten gültig.
3. **Given** eine Fahrstraße wird in Detailansicht oder über den vorhandenen Änderungsweg bearbeitet, **When** die Liste danach aktualisiert wird, **Then** zeigt sie denselben Fahrstraßentyp wie die zugrunde liegenden gültigen Daten, ohne eine Schreiboperation durch die neue Spalte.

### Edge Cases

- Eine gültige Rangier- oder Zugstraße erhält niemals leer, numerisch oder anders beschriftet dargestellt.
- Ein ungültiger `TypId`-Wert wird nicht als dritter Typ erfunden; er bleibt ein Validierungs-/Datenfehler und darf keinen fiktiven Listenwert erhalten.
- Die Typeigenschaft darf beim Doppelklick oder bei Spaltenklicks nicht mit einer editierbaren Anzeige verwechselt werden.
- Leere Tabellen erhalten weiterhin keine Zeilen; die neue Überschrift bleibt dennoch in der geforderten Reihenfolge vorhanden.
- Projektspezifische und globale Fahrstraßenlisten verhalten sich identisch, sofern sie dieselben Fahrstraßendaten darstellen.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Der Dialog „Fahrstrassen“ MUSS zwischen `FS-ID` und `Bezeichnung` eine neue Spalte mit der Überschrift `Typ` anzeigen.
- **FR-002**: Für `Fahrstrasse.TypId = 2` MUSS die neue Spalte `Zug` anzeigen; für `Fahrstrasse.TypId = 1` MUSS sie `Rangier` anzeigen.
- **FR-003**: Die Spaltenreihenfolge MUSS `Proj-ID`, `Projekt`, `FS-ID`, `Typ`, `Bezeichnung`, `Beschreibung` sein.
- **FR-004**: Die Werte der Spalte `Typ` MÜSSEN ausschließlich Anzeige ableiten und DÜRFEN weder Fahrstraßendaten noch Detailwerte, Auswahlstatus oder Persistenz verändern.
- **FR-005**: Es DÜRFEN keine weiteren Typanzeigen für Typwerte erfunden werden; die fachliche Grundlage bleibt auf die zwei gültigen Typen beschränkt.
- **FR-006**: Auswahl, Doppelklick, Detailöffnung, Bearbeitung, Filterung, Sortierung und Listenaktualisierung MÜSSEN mit der neuen Spalte weiterhin dieselbe Fahrstraße anhand ihrer stabilen ID bearbeiten.
- **FR-007**: Die bestehende globale und projektspezifische Fahrstraßenliste MUSS dieselbe lesbare Typdarstellung erhalten, sofern beide denselben Listenaufbau verwenden.

### Key Entities *(include if feature involves data)*

- **Fahrstraße**: Bestehende Projektentität mit stabiler `FS-ID`, `TypId`, Bezeichnung und Beschreibung.
- **Fahrstraßentypanzeige**: Abgeleiteter, nicht persistierter Textwert `Rangier` oder `Zug`.
- **Fahrstraßenliste**: Tabelle im Dialog „Fahrstrassen“, deren Zeilen über die stabile Fahrstraßen-ID auf das Datenobjekt verweisen.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften gültigen Listenzeilen zeigt `Typ` den korrekten Wert `Rangier` beziehungsweise `Zug`.
- **SC-002**: Die Überschrift `Typ` steht in 100 % der geprüften Fahrstraßenlisten unmittelbar zwischen `FS-ID` und `Bezeichnung`.
- **SC-003**: Auswahl, Doppelklick und Detailöffnung bearbeiten in 100 % der Regressionstests dieselbe Fahrstraßen-ID wie vor der Spaltenergänzung.
- **SC-004**: Nach Anzeige und Aktualisierung der Liste bleiben alle bereits gespeicherten Fahrstraßendaten unverändert; die neue Anzeige erzeugt null Schreiboperationen.
- **SC-005**: Keine zusätzliche oder erfundene Typbezeichnung tritt für die beiden fachlich gültigen Fahrstraßentypen auf.

## Assumptions

- Die bestehende zentrale Konvertierung der Fahrstraßenliste ist die maßgebliche gemeinsame Darstellung für globale und projektspezifische Fahrstraßenansichten.
- Die neue Spalte ist eine reine Lesespalte und wird nicht direkt editierbar.
- Eine geeignete Spaltenbreite für `Typ` muss nur den längeren Text `Rangier` vollständig anzeigen; numerische IDs und bestehende Beschreibungen bleiben unverändert.
- Ungültige Daten werden durch bestehende Validierung beziehungsweise Fehlermeldungen behandelt; diese Spezifikation definiert dafür keine neue Anzeigeform.
- Diese Spezifikation beauftragt noch keine Implementierung und keine Änderung an Anwendungscode.
