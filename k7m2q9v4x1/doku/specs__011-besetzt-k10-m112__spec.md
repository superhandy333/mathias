# Feature Specification: Belegungszustand mit K10 setzen und M112 melden

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook eingerichtet)

**Created**: 2026-12-14

**Status**: Implementiert und automatisiert geprüft; externe/UI-Abnahme offen

**Input**: User description: „Ergänze telegramme.md um das Kommando K10 'Besetzt' mit den Parametern 0: frei und 1: besetzt, gilt für alle Elemente. Ergänze telegramme.md um die Meldung M112 'Besetzt' mit den Parametern 0: frei und 1: besetzt, gilt für alle Elemente. Elemente sollen im Simulationsmodus dieses Kommando empfangen und den Zustand entsprechend im Element übernehmen und diese Meldung senden, wenn sich der Zustand im Element geändert hat (auch durch interne Frei/Besetztmeldung).“

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../.agents/telegramme.md#aktionen) und [K10/M112](../../.agents/telegramme.md#belegungszustand-k10-und-m112) | Maßgebliche fachliche Vorgabe; K10/M112 gemäß diesem Benutzerauftrag ergänzt | FR-001 bis FR-010; BEST-001 |
| [MQTT-Empfang](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) und [Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung) | Betriebs- und Grenzvorgaben; der dortige K1-Empfangsstand ist durch Folgefeatures erweitert | FR-006 bis FR-010; BEST-002 |
| [Lupe: Simulation](../../.agents/lupeform.md#simulation) und [Laufzeitmodell](../../.agents/estw.md#29-laufzeitmodell-estw-estwelement-und-fahrstraßen-laufzeitobjekt-fs) | Fachliche Vorgaben für Betriebsarten, Sitzungsende und gemeinsamen Belegungszustand; ältere pauschale PUBLISH-Ablehnung überholt | FR-002 bis FR-005; BEST-002, BEST-003 |
| [Stränge und Gleismelder](../../.agents/estw.md#stränge-und-gleismelder) | Aktuelle fachliche Elementstruktur | FR-002; BEST-003 |
| [Fahrstraßenüberwachung](../../.agents/fahrstrasse.md#zyklische-prüfung-der-statusvoraussetzungen), [Reaktion](../../.agents/fahrstrasse.md#reaktion-auf-weggefallene-voraussetzungen), [Zugstraße Status 5](../../.agents/zugstrasse.md#status-5--fahrstrassenüberwachungsebene-zugstrasse-füm-ruhelicht) und [weitere Bedingungen](../../.agents/zugstrasse.md#weitere-bedingungen) | Aktuelle Sicherheits- und Belegungsregeln | FR-003, FR-004; BEST-004 |
| [Rangierstraße Status 4](../../.agents/rangierstrasse.md#status-4--rangierstrasse-eingestellt) und [Auflösung](../../.agents/rangierstrasse.md#3-auflösung-der-rangierstrasse) | Aktuelle fachliche Bestandsregeln | BEST-004 |
| [Elementtypen](../../.agents/datenstrukturen.md#elementtypen), [Elemente](../../.agents/datenstrukturen.md#elemente), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle Querschnittsvorgaben | FR-002, FR-008; BEST-005 |
| [Feature 009: Anforderungen](../009-restliche-telegrammaktionen/spec.md#functional-requirements) | Bestehende Spezifikation für weitere Kommandofreigaben und Änderungsmeldungen | FR-006, FR-009; BEST-001, BEST-002 |
| [Feature 010: Anforderungen](../010-mqtt-fachablehnung/spec.md#functional-requirements) | Verbindliches bestehendes Verhalten bei unbekannter Element-ID | FR-008; BEST-006 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat) und [Feature 009](../009-restliche-telegrammaktionen/spec.md#functional-requirements) trennen Kommandos und tatsächliche Zustandsmeldungen. | Bestehende Actions, Werte und Topics bleiben gültig; K10/M112 verwenden passende ID, Action und ganzzahliges `value`. M112 wird nicht als Kommando ausgeführt. |
| BEST-002 | [MQTT](../../.agents/MQTT.md#grenzen-und-prüfung) und [Simulation](../../.agents/lupeform.md#simulation) begrenzen Verarbeitung und Lebensdauer. | Retained, ungültige und sitzungsfremde Kommandos wirken nicht; Edit/FS-Edit verarbeiten kein K10; ausstehende Kommandos und gespeicherte Zustände überleben das Simulationsende nicht. Bestehende Größen-, Queue- und Duplikatgrenzen bleiben wirksam. |
| BEST-003 | [Laufzeitmodell](../../.agents/estw.md#29-laufzeitmodell-estw-estwelement-und-fahrstraßen-laufzeitobjekt-fs) kennt den gemeinsamen Belegungszustand; [Stränge und Gleismelder](../../.agents/estw.md#stränge-und-gleismelder) legen die Elementstruktur fest. | K10 ändert denselben Zustand, den lokale und interne Abläufe auswerten. Kein zusätzlicher MQTT-Belegungszustand entsteht; Anzahl und Zuordnung der Stränge/Melder bleiben erhalten. |
| BEST-004 | [Zugstraßenüberwachung](../../.agents/zugstrasse.md#status-5--fahrstrassenüberwachungsebene-zugstrasse-füm-ruhelicht) und [allgemeine Reaktion](../../.agents/fahrstrasse.md#reaktion-auf-weggefallene-voraussetzungen) sowie die typabhängige Rangierstraßenlogik bleiben maßgeblich. | Eine durch K10 verursachte Belegung wirkt fachlich wie dieselbe interne Belegung. Ein Frei-Kommando umgeht weder Überwachungsverlust noch Wiederholungssperre; Rangierstraßen erhalten keine neuen Belegungsbedingungen. |
| BEST-005 | [Datenstrukturen](../../.agents/datenstrukturen.md#elemente), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) bleiben unverändert. | Keine neuen Stammdatenfelder, Elementtypen, CSV-Spalten, Datenbankschemata oder Ladeformate entstehen. |
| BEST-006 | [Feature 010](../010-mqtt-fachablehnung/spec.md#functional-requirements) trennt Transportannahme und fachliche ID-Ablehnung. | Formal gültiges K10 an unbekannte ID hält die Verbindung offen, erhält bei QoS 1 PUBACK und erzeugt genau eine M999 mit `value=1` und `command_action=10`; kein Element wird verändert und keine M112 erzeugt. Bestätigte DUPs erzeugen keine zweite Antwort. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001, FR-002, FR-006 | Die bisherige [Aktionstabelle](../../.agents/telegramme.md#aktionen) enthielt weder K10 noch M112. | Gemäß Benutzerauftrag werden beide Actions namens „Besetzt“ für alle Elemente mit `0: frei`, `1: besetzt` ergänzt; K10 erhält eine gezielte Empfangsfreigabe. |
| FR-003 bis FR-005 | [Laufzeitmodell](../../.agents/estw.md#29-laufzeitmodell-estw-estwelement-und-fahrstraßen-laufzeitobjekt-fs) besitzt bereits einen Belegungszustand. | K10 setzt diesen Zustand; jede tatsächliche Änderung, einschließlich interner Änderungen und Reset, löst M112 aus. |
| FR-007 bis FR-010 | [Feature 009](../009-restliche-telegrammaktionen/spec.md#functional-requirements) und [Feature 010](../010-mqtt-fachablehnung/spec.md#functional-requirements) regeln bestehende Nachrichten. | Dieselben Vertrags-, Zustands- und Fehlerregeln werden auf K10/M112 ausgedehnt. |

### Widersprüche und offene Entscheidungen

- `MQTT.md` und `lupeform.md` enthalten noch ältere Aussagen zur allgemeinen PUBLISH-Ablehnung beziehungsweise Beschränkung auf K1. Die verbindlichen Folgefeatures 005 bis 010 haben den Empfang gezielt erweitert. K10 ergänzt diesen bestehenden Empfang; andere Actions werden dadurch nicht freigegeben.
- Die Vorgabe, Originaldokumente bei der Spec-Kit-Einbindung unverändert zu lassen, wird ausschließlich für die ausdrücklich beauftragte Ergänzung von `telegramme.md` übersteuert. Andere fachliche Originaldokumente werden nicht inhaltlich umgeschrieben.
- Vor Umsetzung setzte der Code in `estw/element.cpp` Belegung bereits über `setBesetzt` und Reset; lokale Bedienpfade in `lupe/lupeelement.cpp` und `lupe/lupeweiche.cpp` verwenden diesen Zustand. Die damals noch fehlende Belegungsänderungsmeldung ist inzwischen ergänzt. Diese Feststellung beschreibt den Untersuchungsstand vor Umsetzung; den aktuellen Nachweis enthält [quickstart.md](quickstart.md#abschließender-prüfstand-2026-12-14).
- Der Katalog führt zusätzlich Typ „Test“ (99), für den laut Laufzeitmodell keine eigene Laufzeitklasse belegt ist. „Alle Elemente“ bedeutet alle tatsächlich vorhandenen Laufzeitelemente unabhängig vom Typ; dieses Feature beauftragt keine neue Laufzeitklasse.
- Keine fachlichen Klärungsmarker verbleiben; weitere Auslegungen sind unter Assumptions ausgewiesen.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Belegung von außen setzen (Priority: P1)

Als Nutzer eines angebundenen Simulators möchte ich jedes vorhandene Element gezielt frei oder besetzt melden und den übernommenen Zustand zurückgemeldet bekommen.

**Why this priority**: Damit lässt sich die Simulation von außen mit Belegungszuständen versorgen.

**Independent Test**: Für Gleis, Weiche, Signal, Blindziel und Auflöseelement einzeln K10 mit `1`, nochmals `1` und anschließend `0` senden und Zustand sowie M112 prüfen.

**Acceptance Scenarios**:

1. **Given** ein freies Element in der aktiven Simulation, **When** K10 mit `value=1` verarbeitet wird, **Then** ist dasselbe Element besetzt und genau eine M112 mit dessen ID und `value=1` entsteht.
2. **Given** ein besetztes Element, **When** K10 mit `value=0` verarbeitet wird, **Then** ist es frei und genau eine M112 mit `value=0` entsteht.
3. **Given** das Element hat den gewünschten Zustand bereits, **When** K10 erneut denselben Wert setzt, **Then** bleibt der Zustand gleich und keine zusätzliche M112-Änderungsmeldung entsteht.
4. **Given** mehrere Elemente existieren, **When** ein gültiges K10 verarbeitet wird, **Then** ändert das Kommando unmittelbar nur die adressierte Belegung; die reguläre Folgelogik wertet sie unverändert aus.

---

### User Story 2 - Interne Belegungsänderungen verfolgen (Priority: P1)

Als Nutzer einer angebundenen Anzeige möchte ich auch lokale und interne Frei-/Besetztänderungen sehen, damit die Anzeige den wirklichen Elementzustand wiedergibt.

**Why this priority**: Eine reine Kommandoquittierung würde interne Zustandsänderungen übersehen.

**Independent Test**: Ohne K10 die Belegung intern und über vorhandene lokale Bedienung ändern; anschließend ein besetztes Element zurücksetzen und Meldungen zählen.

**Acceptance Scenarios**:

1. **Given** ein freies Element, **When** eine interne Besetztmeldung seinen Zustand auf besetzt ändert, **Then** entsteht genau eine M112 mit `value=1`.
2. **Given** ein besetztes Element, **When** eine interne Freimeldung oder lokale Bedienung es frei setzt, **Then** entsteht genau eine M112 mit `value=0`.
3. **Given** ein besetztes Element in laufender Simulation, **When** Reset es tatsächlich frei setzt, **Then** entsteht genau eine M112 mit `value=0`; Reset eines bereits freien Elements erzeugt keine M112-Änderungsmeldung.
4. **Given** die Zustandsfolge frei → besetzt → frei, **When** beide Änderungen vor dem nächsten Anzeigezyklus auftreten, **Then** entstehen zwei Änderungsmeldungen in dieser Reihenfolge.

---

### User Story 3 - Empfangsgrenzen und bestehende Sicherung erhalten (Priority: P2)

Als Bediener möchte ich, dass fehlerhafte Telegramme keine Belegung verändern und reguläre Belegungsfolgen weiterhin durch die vorhandene Stellwerkslogik verarbeitet werden.

**Why this priority**: Fremdsteuerung muss mit den bestehenden Betriebs- und Sicherheitsregeln zusammenpassen.

**Independent Test**: Ungültige, retained und unbekannte-ID-Kommandos senden und eine überwachte Zugstraße durch K10 belegen und wieder frei melden.

**Acceptance Scenarios**:

1. **Given** fehlendes `value`, ein Wert außerhalb `0/1`, ein falscher Datentyp oder Widerspruch zwischen Topic und Nutzlast, **When** K10 eingeht, **Then** ändert sich keine Belegung und es entsteht keine M112; die bestehende formale Ablehnung gilt.
2. **Given** ein formal gültiges K10 an eine unbekannte ID, **When** es eingeht, **Then** gelten BEST-006 und M999 ohne M112 oder Elementwirkung.
3. **Given** ein retained K10 oder eine beendete Sitzung, **When** eine Ausführung möglich würde, **Then** bleibt die Ausführung aus; in Edit/FS-Edit gibt es ebenfalls keine Wirkung.
4. **Given** eine überwachte Zugstraße und ein frei zu haltendes Fahrwegelement, **When** K10 dieses belegt und später frei setzt, **Then** treten die bestehenden Überwachungsreaktionen ein; die spätere Freimeldung bewirkt keine unzulässige automatische Wiederfreigabe.

### Edge Cases

- Numerische Ganzzahlen `0/1` sind erforderlich; boolesche Werte, Zeichenketten, Bruchzahlen und `null` sind unzulässig.
- Zwei verschiedene gültige Kommandos werden in Verarbeitungsreihenfolge angewandt. QoS-1-DUP-Wiederholungen folgen der vorhandenen Duplikatbehandlung.
- Eine interne Meldung mit bereits vorhandenem Zustand erzeugt keine zusätzliche Änderungsausgabe.
- Eine fehlende MQTT-Verbindung oder volle Ausgangsqueue darf eine tatsächliche Belegung nicht zurückrollen; der bestehende diagnostizierbare Fehlerpfad gilt.
- M112 ist eine Istmeldung, kein K10-Echo und keine eingehend ausführbare Action.
- K10/M112 betreffen den gesamten Belegungszustand eines Elements. Strang- oder melderbezogene Parameter werden nicht eingeführt, auch nicht bei Signalen mit zwei Gleismeldern.
- Sitzungsende verwirft gespeicherte Zustände und ausstehende Telegramme; es erzeugt keine neue Sitzung mit übernommenen Belegungen.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `telegramme.md` MUSS K10 „Besetzt“ und M112 „Besetzt“ mit `0: frei`, `1: besetzt` und Elementtypen „alle“ enthalten und ihre Richtung sowie Änderungssemantik beschreiben.
- **FR-002**: K10 MUSS in der aktiven Simulation für jedes tatsächlich vorhandene Element unabhängig vom Elementtyp den gesamten Belegungszustand gerichtet setzen: `0` auf frei, `1` auf besetzt.
- **FR-003**: Die gesetzte Belegung MUSS derselbe Zustand sein, den lokale Bedienung, interne Frei-/Besetztmeldungen, Darstellung und bestehende Stellwerkslogik verwenden. K10 DARF keine parallele MQTT-Belegung einführen oder vorhandene Folgeprüfungen umgehen.
- **FR-004**: Jede tatsächliche Änderung dieses Zustands in der laufenden Simulation MUSS genau eine M112-Änderungsmeldung mit der betroffenen ID und dem neuen tatsächlichen Wert erzeugen, unabhängig von K10, interner Meldung, lokaler Bedienung oder Reset als Ursache. Aufeinanderfolgende Änderungen MÜSSEN in ihrer Reihenfolge erhalten bleiben.
- **FR-005**: Unveränderte Zustände, wiederholte Setzversuche und abgewiesene Kommandos DÜRFEN keine M112-Änderungsmeldung erzeugen. Das MQTT-Paket-Retry einer bereits erzeugten Meldung ist keine neue fachliche Änderungsmeldung.
- **FR-006**: K10 MUSS auf `estw3/elemente/<id>/10` von den bisher anonym verbundenen Clients empfangen werden können. Die gezielte zusätzliche Empfangsfreigabe DARF keine anderen Actions freigeben. M112 MUSS ausschließlich ausgehend auf `estw3/elemente/<id>/112` verwendet werden.
- **FR-007**: Beide Telegramme MÜSSEN die Felder `id`, `action` und das erforderliche ganzzahlige `value` verwenden. Topic und Nutzlast MÜSSEN in ID und Action übereinstimmen; ausschließlich `0/1` sind zulässig. Ungültige Formen und retained Kommandos MÜSSEN gemäß vorhandenen formalen Regeln wirkungslos abgewiesen werden.
- **FR-008**: Ein formal gültiges K10 mit unbekannter oder nicht zur aktiven Simulation gehörender Ziel-ID MUSS gemäß Feature 010 transportseitig angenommen und mit M999 (`value=1`, `command_action=10`) fachlich abgewiesen werden; bei QoS 1 erfolgt PUBACK. Kein Element darf dadurch verändert und keine M112 erzeugt werden.
- **FR-009**: Der letzte als M112 gemeldete Zustand MUSS je Element und Action während derselben Sitzung retained abrufbar bleiben. M112 DARF nicht periodisch wiederholt werden. Bestehende Wiederholungen anderer Zustandsmeldungen bleiben erhalten.
- **FR-010**: K10/M112 MÜSSEN bestehende Größen-, Queue-, Duplikat- und Sitzungsgrenzen sowie diagnostizierbare Versandfehlerbehandlung einhalten. In Edit und FS-Edit DARF keine Ausführung oder Meldung erfolgen. Versandfehler DÜRFEN tatsächliche Belegungsänderungen nicht zurückrollen.

### Key Entities *(include if feature involves data)*

- **Simuliertes Element**: Über seine ID adressiertes Objekt der aktiven Sitzung mit einem gemeinsamen Belegungszustand frei/besetzt.
- **K10-Belegungskommando**: Anforderung an genau ein Element, einen der beiden Zielzustände einzunehmen.
- **M112-Belegungsmeldung**: Meldung einer tatsächlichen Zustandsänderung mit ID und neuem Istwert; ihre Ursache ist für den Meldeinhalt unerheblich.
- **Simulationssitzung**: Gültigkeitsbereich von Elementzuordnung, Kommandos und gespeicherten Meldungen.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Für jeden der fünf vorhandenen Laufzeitelementtypen führen frei → besetzt und besetzt → frei in 100 % der Prüfungen zum gewünschten gemeinsamen Zustand und jeweils genau einer passenden Änderungsmeldung.
- **SC-002**: In 100 % der geprüften internen, lokalen und durch Reset verursachten Belegungsänderungen kann eine angebundene Anzeige den neuen Istzustand anhand genau einer Meldung pro Änderung korrekt nachvollziehen.
- **SC-003**: Zehn aufeinanderfolgende Setzversuche mit dem bereits vorhandenen Zustand erzeugen null zusätzliche Änderungsmeldungen; zwei gegensätzliche tatsächliche Änderungen ergeben genau zwei Meldungen in richtiger Reihenfolge.
- **SC-004**: In sämtlichen geprüften ungültigen, retained, unbekannte-ID- und sitzungsfremden Fällen bleiben alle Elementbelegungen unverändert; formal gültige unbekannte-ID-Fälle folgen vollständig dem bestehenden separaten Antwortverfahren.
- **SC-005**: In den geprüften Belegungs- und Freigabefällen einer überwachten Zugstraße bleiben alle bestehenden Sicherungsreaktionen und Grenzen der Wiederfreigabe erhalten.

## Assumptions

- „Alle Elemente“ umfasst Gleis, Weiche, Signal, Blindziel und Auflöseelement sowie sonstige tatsächlich vorhandene Laufzeitelemente; neue Elementklassen sind nicht beauftragt.
- K10/M112 übertragen einen gesamten Elementzustand. Eine Aufteilung auf Signalhälften oder einzelne Gleismelder ist nicht Teil dieses Auftrags.
- Die analogen bestehenden Kommandos liefern die Vorgabe für anonyme Clients, Topics, retained Meldungen und unveränderte Transportgrenzen. Diese Auslegung ist in `telegramme.md` ausdrücklich festgehalten.
- M112 meldet tatsächliche Änderungen während der Sitzung. Eine zusätzliche Anfangsausgabe für noch unveränderte Elemente und eine Erweiterung von K0/GetStatus sind nicht beauftragt; neue Abonnenten erhalten den letzten bereits gemeldeten Zustand.
- Lokale Bedienungen und Reset bleiben verfügbar. Änderungen am Laden oder dauerhaften Speichern der Belegung sind nicht vorgesehen.
- Der fachliche Vertrag ist umgesetzt. Der separate Anwendungsbuild und sieben automatisierte Laufzeittests sind bestanden; aus der ursprünglichen Dokumentenprüfung allein wird kein Implementierungsnachweis abgeleitet. Die externe/UI-Abnahme bleibt separat offen; siehe [Prüfstand](quickstart.md#abschließender-prüfstand-2026-12-14).
