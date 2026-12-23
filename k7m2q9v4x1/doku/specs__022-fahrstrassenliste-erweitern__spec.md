# Feature Specification: Fahrstrassenliste mit Start, Ziel und Standard erweitern

**Feature Branch**: `master` (kein Branch-Hook konfiguriert)

**Created**: 2026-12-23

**Status**: Draft

**Input**: User description: "Die Fahrstrassenliste soll Start, Ziel und Standardkennzeichnung jeder Fahrstrasse unmittelbar anzeigen. Beschreibung bleibt in den Details, entfällt aber als Listenspalte. Gilt auch für den aus dem Projektfenster aufgerufenen Dialog."

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Datenstrukturen: Fahrstrassen](../../.agents/datenstrukturen.md#fahrstrassen) | Aktuelle fachliche Datenquelle für Typ, Beschreibung und dauerhafte Standardkennzeichnung | FR-003 bis FR-005; BEST-003 |
| [Datenstrukturen: Fahrstrassenelemente](../../.agents/datenstrukturen.md#fahrstrassenelemente) | Aktuelle fachliche Datenquelle für die Verknüpfung von Fahrstraße, Element und Rolle | FR-006 bis FR-009; BEST-004 |
| [Validierungsregeln: Zusätzliche Konsistenzprüfungen je Fahrstrasse](../../.agents/rules_isvalid_estwdata.md#zusätzliche-konsistenzprüfungen-je-fahrstrasse-bezogen-auf-ihre-fahrstrassenelemente) | Aktuelle Sollvorgabe: je Fahrstraße genau ein Start- und ein Zielelement; Ziel darf Signal oder Blindziel sein | FR-006 bis FR-009; BEST-004 |
| [Allgemeine Fahrstraßenlogik: Einschalten und Zulassungsprüfung](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung) | Aktuelle Bedeutung von Startsignal und Zielsignal beziehungsweise Blindziel | FR-006, FR-007; BEST-004 |
| [Datensatzdetails](../../.agents/DETAILBEARBEITUNG.md) | Aktuelle Bedienvorgabe für globale und projektspezifische Listen, Detailöffnung, Standardwert und Beschreibung | FR-004, FR-005, FR-010 bis FR-013; BEST-001 bis BEST-005 |
| [Feature 016: Fahrstraßentyp anzeigen](../016-fahrstrassentyp-anzeigen/spec.md#functional-requirements) | Bestehende Spezifikation der Typ-Spalte und stabilen Tabellenbedienung | FR-001, FR-010 bis FR-013; BEST-001, BEST-002, BEST-005 |
| [Feature 019: Fahrstraßenauswahl mit Standardkennzeichnung](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements) | Bestehende Spezifikation des dauerhaften booleschen Standardflags | FR-003, FR-005; BEST-003 |
| [Listenkonvertierung](../../converts.cpp), [Listenaufbau](../../datensatzdetails.cpp) und [Aufrufstellen](../../main.cpp) | Gelesener Istzustand; globale und projektspezifische Fahrstraßenlisten nutzen denselben Tabellenaufbau, die projektbezogene Ansicht filtert danach nur Zeilen | FR-001, FR-011, FR-012; BEST-001, BEST-002 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Die globale und die aus dem Projektfenster aufgerufene Fahrstraßenliste verwenden denselben zentralen Listenaufbau; die projektspezifische Ansicht begrenzt nur die Zeilen ([Istzustand](../../datensatzdetails.cpp), [Aufrufstellen](../../main.cpp)). | Eine Tabellenänderung erscheint mit derselben Spaltenfolge und Darstellung in beiden Aufrufwegen. |
| BEST-002 | Die stabile Fahrstraßen-ID bleibt maßgeblich für Auswahl, Doppelklick, Detailöffnung, Filterung und Aktualisierung ([Feature 016](../016-fahrstrassentyp-anzeigen/spec.md#functional-requirements)). | Jede sichtbare Zeile öffnet und aktualisiert weiterhin genau ihre zugehörige Fahrstraße. |
| BEST-003 | Das boolesche Fahrstraßenflag `Standard` ist dauerhaft und verändert sich durch reine Listenanzeige nicht ([Feature 019](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements)). | Die Darstellung erzeugt null Änderungen am gespeicherten Standardwert. |
| BEST-004 | Eine gültige Fahrstraße besitzt genau einen Start und genau ein Ziel; das Ziel kann Signal oder Blindziel sein ([Validierung](../../.agents/rules_isvalid_estwdata.md#zusätzliche-konsistenzprüfungen-je-fahrstrasse-bezogen-auf-ihre-fahrstrassenelemente)). | Gültige Zeilen können beide Elementnamen eindeutig aus den bestehenden Zuordnungen ableiten. |
| BEST-005 | `Beschreibung` bleibt ein Fahrstraßenfeld und ist in der Detailansicht verfügbar ([Datensatzdetails](../../.agents/DETAILBEARBEITUNG.md#bearbeitbare-felder), [Datenstrukturen](../../.agents/datenstrukturen.md#fahrstrassen)). | Nach Entfernen der Spalte bleibt die Beschreibung lesbar, bearbeitbar gemäß bestehender Rechte und beim Öffnen der Details unverändert sichtbar. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001, FR-002 | `Typ` und `Standard` sind bereits Bestand; `Start` und `Ziel` fehlen in der gemeinsamen Fahrstraßenliste ([Istzustand](../../converts.cpp)). | `Start`, `Ziel` und das bereits vorhandene `Standard` unmittelbar nach `Bezeichnung` gruppieren; Start und Ziel als neue reine Anzeigespalten ergänzen. |
| FR-005 | Die vorhandene Standardspalte zeigt derzeit laut Istzustand `J` oder `N`. | Für `true` genau `x` und für `false` eine leere Zelle anzeigen. |
| FR-010 | Die Beschreibung ist derzeit eine Listenspalte ([Istzustand](../../converts.cpp)). | `Beschreibung` ausschließlich aus der Liste entfernen; Datenfeld und Detaildarstellung bleiben erhalten. |

### Widersprüche und offene Entscheidungen

1. **Gemeinsamer Istzustand bestätigt:** Beide „Fahrstrassen“-Dialoge verwenden dieselbe Tabellenkonvertierung. Die aus dem Projektfenster aufgerufene Ansicht ist daher keine getrennte Implementierung.
2. **Vorhandene Standarddarstellung weicht ab:** Die Tabelle zeigt das vorhandene Flag derzeit als `J` beziehungsweise `N`; der Auftrag verlangt `x` beziehungsweise eine leere Zelle.
3. **Fehlende oder mehrdeutige Rollen sind zulässiger Zwischenstand im Dialog:** Die Fachvalidierung verlangt zwar genau einen Start und genau ein Ziel, lässt fehlerhafte oder unvollständige Arbeitsstände jedoch grundsätzlich als speicherbare beziehungsweise sichtbare Projektdaten zu. Für die reine Listenanzeige wurde geklärt, dass die jeweilige Zelle leer bleibt.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start, Ziel und Standard direkt erkennen (Priority: P1)

Als Benutzer möchte ich in der Fahrstraßenliste unmittelbar nach der Bezeichnung sehen, von welchem Element eine Fahrstraße startet, wo sie endet und ob sie Standard ist, damit ich die Zeile ohne Öffnen der Details zuordnen kann.

**Why this priority**: Dies liefert den unmittelbaren fachlichen Informationsgewinn des Auftrags.

**Independent Test**: Eine gültige Fahrstraße mit Startsignal, Zielsig­nal beziehungsweise Blindziel und gesetztem oder ungesetztem Standardflag in beiden Aufrufwegen anzeigen.

**Acceptance Scenarios**:

1. **Given** eine Fahrstraße ist gültig mit genau einem Start und genau einem Ziel projektiert, **When** ihre Listenzeile angezeigt wird, **Then** erscheinen unmittelbar nach `Bezeichnung` die Spalten `Start`, `Ziel` und `Standard` in genau dieser Reihenfolge.
2. **Given** eine Fahrstraße hat ein projektiertes Startelement, **When** die Liste angezeigt wird, **Then** zeigt `Start` den Namen dieses Elements.
3. **Given** eine Fahrstraße hat ein Zielsignal, **When** die Liste angezeigt wird, **Then** zeigt `Ziel` den Namen dieses Signals.
4. **Given** eine Fahrstraße hat ein Blindziel als Fahrstraßenziel, **When** die Liste angezeigt wird, **Then** zeigt `Ziel` den Namen dieses Blindziels.
5. **Given** das Standardflag einer Fahrstraße ist `true`, **When** die Liste angezeigt wird, **Then** enthält `Standard` genau `x`.
6. **Given** das Standardflag einer Fahrstraße ist `false`, **When** die Liste angezeigt wird, **Then** ist die Zelle `Standard` leer.
7. **Given** die Spaltenüberschriften werden geprüft, **When** die Liste angezeigt wird, **Then** gibt es genau eine Spalte mit der Überschrift `Standard`.

---

### User Story 2 - Beschreibung nur in den Details verwenden (Priority: P1)

Als Benutzer möchte ich die lange Beschreibung aus der Übersicht entfernt sehen, ohne das vorhandene Datenfeld oder seine Detailansicht zu verlieren.

**Why this priority**: Dadurch entsteht Platz und die wichtigsten Fahrstraßeneigenschaften bleiben direkt sichtbar.

**Independent Test**: Eine Fahrstraße mit nicht leerer Beschreibung anzeigen, doppelklicken und die Detailwerte prüfen.

**Acceptance Scenarios**:

1. **Given** die Fahrstraßenliste ist geöffnet, **When** die Spaltenüberschriften geprüft werden, **Then** ist `Beschreibung` nicht vorhanden.
2. **Given** eine Fahrstraße besitzt eine Beschreibung, **When** sie per Doppelklick geöffnet wird, **Then** ist die vollständige Beschreibung weiterhin in der Detailansicht vorhanden.
3. **Given** Beschreibung, Typ oder Standard werden in einem bestehenden Bearbeitungsweg geändert, **When** die Änderung erfolgreich übernommen und die Liste aktualisiert wird, **Then** bleiben Datenfeld, Detailwert und vorhandene Persistenzregeln unverändert.

---

### User Story 3 - Tabellenänderung an allen Aufrufstellen sehen (Priority: P1)

Als Benutzer möchte ich dieselbe aktualisierte Fahrstraßenliste sowohl über das Hauptfenster als auch aus einem Projektfenster erhalten.

**Why this priority**: Unterschiedliche Darstellungen würden denselben Fahrstraßendatensatz widersprüchlich präsentieren.

**Independent Test**: Dieselben Spalten, Werte und Detailaktionen in der globalen und in der projektspezifischen Liste vergleichen.

**Acceptance Scenarios**:

1. **Given** dieselbe Fahrstraße ist global und projektspezifisch sichtbar, **When** beide Dialoge geöffnet werden, **Then** stimmen Spaltenfolge und Anzeigen von Typ, Start, Ziel und Standard überein.
2. **Given** der Dialog aus einem Projektfenster geöffnet wird, **When** die Liste angezeigt wird, **Then** enthält sie nur Fahrstraßen dieses Projekts und bleibt funktional dieselbe Tabelle.
3. **Given** eine Zeile im projektspezifischen Dialog markiert oder geöffnet wird, **When** die vorhandene Aktion ausgeführt wird, **Then** wird dieselbe Fahrstraßen-ID wie in der globalen Liste angesprochen.

---

### User Story 4 - Breite Liste weiterhin bedienen (Priority: P2)

Als Benutzer möchte ich auch bei begrenzter Dialogbreite alle neuen Spalten erreichen und ihre Inhalte lesbar machen können.

**Why this priority**: Durch das Hinzufügen von zwei Namensspalten kann die Gesamtbreite größer als der Dialog-Inhaltsbereich werden.

**Independent Test**: Den Dialog bei der vorgesehenen Standardgröße und anschließend mit begrenzter Breite öffnen, durch die Tabelle navigieren und Spalten lesen.

**Acceptance Scenarios**:

1. **Given** die Summe der Spaltenbreiten überschreitet den sichtbaren Dialogbereich, **When** nach rechts navigiert oder gescrollt wird, **Then** sind Start, Ziel und Standard erreichbar.
2. **Given** ein Elementname ist länger als die zunächst sichtbare Spaltenbreite, **When** eine vorhandene Spaltenbreitenanpassung der Tabelle verwendet wird, **Then** kann der Name vollständig lesbar gemacht werden.
3. **Given** die Spaltenbreiten werden durch den Benutzer verändert, **When** Auswahl, Doppelklick oder Filterung ausgeführt wird, **Then** bleiben diese Funktionen unverändert.

### Edge Cases

- Eine gültige Fahrstraße besitzt genau einen Start- und Zieleintrag; beide werden anhand ihrer Rollen und nicht anhand ihrer Position in der Zuordnungsliste bestimmt.
- Ein Blindziel ist nur als Ziel darzustellen; sein Name wird wie der Name eines Signals behandelt.
- Eine fehlende Start- oder Zielzuordnung und mehrere gleichartige Zuordnungen bleiben fachlich fehlerhafte Projektdaten; die jeweilige Zelle bleibt leer.
- Eine nicht auflösbare Elementreferenz darf nicht stillschweigend als gültiger Elementname erscheinen.
- Leere Fahrstraßenlisten enthalten weiterhin Spaltenüberschriften, aber keine Datenzeilen.
- Entfernte Beschreibungen dürfen nicht versehentlich aus der Detailansicht, aus Datenhaltung oder Persistenz entfernt werden.
- `Standard` darf trotz vorhandener alter Darstellung nicht als zweite Spalte ergänzt werden.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Der globale Dialog „Fahrstrassen“ MUSS nach `Bezeichnung` unmittelbar die Spalten `Start`, `Ziel`, `Standard` in genau dieser Reihenfolge anzeigen.
- **FR-002**: Die Spalte `Standard` MUSS genau einmal vorhanden sein; es DARF keine zweite Standardspalte erzeugt werden.
- **FR-003**: Die vollständige Spaltenfolge MUSS `Proj-ID`, `Projekt`, `FS-ID`, `Typ`, `Bezeichnung`, `Start`, `Ziel`, `Standard` sein.
- **FR-004**: Die Spalten `Start` und `Ziel` MÜSSEN reine Anzeigespalten sein und DÜRFEN weder Zuordnungen noch Elementdaten verändern.
- **FR-005**: Die Spalte `Standard` MUSS bei einem gesetzten Flag exakt `x` und bei einem nicht gesetzten Flag eine leere Zelle anzeigen.
- **FR-006**: Für eine gültige Fahrstraße MUSS `Start` den Namen des Elements anzeigen, das in ihren Fahrstraßenelementen genau einmal mit der Rolle Fahrstraßenstart zugeordnet ist.
- **FR-007**: Für eine gültige Fahrstraße MUSS `Ziel` den Namen des Elements anzeigen, das in ihren Fahrstraßenelementen genau einmal mit der Rolle Fahrstraßenziel zugeordnet ist.
- **FR-008**: Ein als Fahrstraßenziel zugeordnetes Blindziel MUSS unter `Ziel` mit seinem Elementnamen erscheinen.
- **FR-009**: Bei null, mehr als einer passenden Start- oder Zielzuordnung oder einer nicht auflösbaren Elementreferenz MUSS die jeweilige Start- beziehungsweise Zielzelle leer bleiben.
- **FR-010**: `Beschreibung` MUSS aus der Fahrstraßenliste entfernt werden, DARF jedoch im zugrunde liegenden Fahrstraßendatensatz und in der Detailansicht nicht verändert oder entfernt werden.
- **FR-011**: Der aus dem Projektfenster aufgerufene Dialog „Fahrstrassen“ MUSS dieselben Spalten, Spaltenfolge und Zellenregeln wie der globale Dialog verwenden.
- **FR-012**: Auswahl, Doppelklick, Detailöffnung, Filterung, Sortierung, Breitenänderung und Listenaktualisierung MÜSSEN weiterhin dieselbe Fahrstraße anhand ihrer stabilen ID bearbeiten.
- **FR-013**: Alle vorhandenen Spalten und Funktionen des Dialogs außerhalb der ausdrücklich geänderten Darstellung MÜSSEN unverändert bleiben.
- **FR-014**: Bei begrenzter Dialogbreite MÜSSEN alle Spalten erreichbar sein und Elementnamen durch vorhandene horizontale Navigation sowie anpassbare Spaltenbreiten lesbar gemacht werden können.
- **FR-015**: Das Anzeigen oder Aktualisieren der Liste DARF keine Fahrstraßen-, Element-, Zuordnungs-, Standard- oder Beschreibungsdaten schreiben.

### Key Entities *(include if feature involves data)*

- **Fahrstraße**: Bestehende Projektentität mit stabiler ID, Typ, Bezeichnung, Beschreibung und boolescher Standardkennzeichnung.
- **Fahrstraßenelement**: Zuordnung zwischen einer Fahrstraße und einem Element; ihre Rollenkennung bestimmt Start oder Ziel.
- **Element**: Referenziertes Stellwerkselement; die Anzeige verwendet dessen bestehende Bezeichnung und akzeptiert beim Ziel auch Blindziele.
- **Fahrstraßenliste**: Gemeinsame Tabellenansicht für globale und projektspezifische Fahrstraßenauswahl mit stabiler Zeilen-ID.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften globalen und projektspezifischen Listen lautet die Spaltenfolge `Proj-ID`, `Projekt`, `FS-ID`, `Typ`, `Bezeichnung`, `Start`, `Ziel`, `Standard`.
- **SC-002**: In 100 % der geprüften Tabellen erscheint `Standard` genau einmal und die Überschrift `Beschreibung` nullmal.
- **SC-003**: In 100 % der geprüften gültigen Fahrstraßen entsprechen `Start` und `Ziel` den Namen der eindeutig zugeordneten Elemente, einschließlich Blindziel als Ziel.
- **SC-004**: In 100 % der geprüften Zeilen wird `true` als `x` und `false` als leere Zelle dargestellt.
- **SC-005**: In 100 % der geprüften Detailöffnungen bleibt die ursprüngliche Fahrstraßenbeschreibung vollständig verfügbar.
- **SC-006**: In 100 % der geprüften Auswahl-, Doppelklick-, Filter-, Sortier- und Aktualisierungsfälle wird dieselbe Fahrstraßen-ID wie vor der Änderung angesprochen.
- **SC-007**: Bei der vorgesehenen Dialogbreite sind `Start`, `Ziel` und `Standard` durch vorhandene Tabellenbedienung erreichbar; ein repräsentativer langer Elementname kann vollständig lesbar gemacht werden.
- **SC-008**: Anzeigen und Aktualisieren der Liste erzeugen null Schreiboperationen an Fahrstraßen- oder Elementdaten.

## Assumptions

- `Start` und `Ziel` werden ausschließlich aus vorhandenen Fahrstraßenelementzuordnungen der jeweiligen Fahrstraße abgeleitet.
- Rollennummern und Elementnamen werden aus den bestehenden Datenstrukturen übernommen; für einen gültigen Datensatz ist die Zuordnung eindeutig.
- Die Spalten sind nicht direkt editierbar. Bestehende Detail- und Bearbeitungswege bleiben maßgeblich.
- Die bestehende Tabelle kann bei zu großer Gesamtbreite horizontal navigiert werden und ihre Spaltenbreiten können mit den vorhandenen Tabellenfunktionen angepasst werden.
- Der globale und der projektspezifische Dialog bleiben dieselbe fachliche Ansicht; nur die sichtbare Zeilenmenge unterscheidet sich.
- Diese Spezifikation beauftragt noch keine Implementierung und keine Änderung an Anwendungscode.
