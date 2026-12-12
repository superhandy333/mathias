# Feature Specification: Weichenkommando K2 empfangen

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook eingerichtet)

**Created**: 2026-12-12

**Status**: Draft

**Input**: User description: "Kommandoempfang Weiche umstellen: K2, Parameter -1 = WUL = nach links umstellen, 0 = WU = umstellen (wenn sie links steht, dann nach rechts umstellen; wenn sie rechts steht, dann nach links umstellen; wenn sie weder links noch rechts steht (stellung 0), dann nach rechts umstellen) und Parameter 1= WUR = umstellen nach rechts. Meldung M101 (siehe Tabelle in telegramme.md)"

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegramme: Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) und [Aktionstabelle](../../.agents/telegramme.md#aktionen) | Maßgebliche aktuelle fachliche Vorgabe | FR-001 bis FR-005; BEST-001 |
| [Telegramme: Kommandos und Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen) | Maßgebliche aktuelle Rollen- und Empfangsvorgabe für den Telegrammvertrag | FR-001, FR-004, FR-006; BEST-005 |
| [Weiche: Zungenstellung](../../.agents/weiche.md#zungenstellung), [Stellung](../../.agents/weiche.md#stellung) und [Verschluss](../../.agents/weiche.md#verschluss-einer-weiche) | Aktuelle fachliche Vorgabe | FR-003, FR-004, FR-006; BEST-002, BEST-003 |
| [MQTT: Betriebsregeln](../../.agents/MQTT.md#mqtt-ausgabe-an-signalpanel), [Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) und [Grenzen und Prüfung](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle Betriebs- und Empfangsregeln; anonyme Freigabe gilt bislang ausdrücklich nur für K1 | FR-007 bis FR-011; BEST-004, BEST-005 |
| [Elementmarkierungen per MQTT](../003-element-markierungen/spec.md#requirements-mandatory) | Bestehende Konkretisierung des gemeinsamen Kommandoempfangs für K1 | FR-005, FR-007 bis FR-011; BEST-004, BEST-005 |
| [Weichenstellung mit Action 6 melden](../004-weichenstellung-melden/spec.md) | Historische Entwurfsvorgabe; Action-Nummer und Topic sind durch den aktuellen Telegrammkatalog und Benutzerauftrag überholt | FR-004, FR-005, FR-006; Widerspruch zur aktuellen Action 101 dokumentiert |
| [Elemente](../../.agents/datenstrukturen.md#elemente), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Lademechanismus](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle Querschnittsvorgaben | FR-001, FR-006; BEST-006 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) und [Aktionstabelle](../../.agents/telegramme.md#aktionen) bleiben verbindlich. | K2 enthält numerische `id`, `action=2` und zwingend `value` aus `-1`, `0`, `1`; M101 enthält dieselbe Element-ID, `action=101` und die tatsächliche Stellung aus `-1`, `0`, `1`. |
| BEST-002 | [Stellung](../../.agents/weiche.md#stellung) unterscheidet die fachliche Endlage von der Zungenstellung. `-1` ist Endlage links, `1` Endlage rechts und `0` keine Endlage. | K2-Parameter und M101-Werte verwenden ausschließlich diese fachliche Zuordnung; Darstellung, Rotation oder Spiegelung verändern sie nicht. |
| BEST-003 | [Verschluss](../../.agents/weiche.md#verschluss-einer-weiche), Umstellsperre, Auffahrstatus und bestehende Motorzustände begrenzen zulässige Umstellungen. | K2 wird über dieselben fachlichen Zulässigkeitsregeln wie die vorhandene lokale Weichenbedienung geführt; gesperrte oder sonst unzulässige Umstellungen verändern die Weiche nicht. |
| BEST-004 | [MQTT-Betriebsregeln](../../.agents/MQTT.md#mqtt-ausgabe-an-signalpanel) und [Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung) bleiben erhalten. | Nur die aktive Simulation verarbeitet K2; Edit, FS-Edit und abgeschlossene Simulationssitzungen führen es nicht aus. Netzwerk-, Queue-, Retain- und Diagnosegrenzen bleiben unverändert. |
| BEST-005 | Die bestehende [Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) kennt als anonyme Ausnahme ausschließlich K1. M101 ist eine Meldung und kein eingehender Befehl. Andere Actions erhalten keine unbeabsichtigte Empfangsfreigabe. | Incoming M101 und nicht beauftragte Actions bleiben wirkungslos; die Entscheidung zur K2-Berechtigung wird ausdrücklich geklärt. |
| BEST-006 | [Elementidentität](../../.agents/datenstrukturen.md#elemente), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) bleiben erhalten. | Nur eine vorhandene Weiche des geöffneten Projekts kann adressiert werden. Persistente Elementdaten, Ladeformate und Feldvalidierung werden nicht verändert. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-003 | [Aktionstabelle](../../.agents/telegramme.md#aktionen) definiert K2, der bestehende Empfang ist jedoch auf K1 begrenzt. | K2 für vorhandene Weichen entgegennehmen und die Parameter WUL, WU und WUR eindeutig in Umstellanfragen überführen. |
| FR-004 bis FR-006 | [M101](../../.agents/telegramme.md#aktionen) ist als Stellungsmeldung definiert; vorhandene Feature-004-Artefakte und der Iststand verwenden die inzwischen veraltete Action 6. | Weichenstellungsänderungen künftig als M101 mit Action 101 und passendem Element-Topic melden. |
| FR-007 bis FR-011 | [MQTT-Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) begrenzt den Empfang auf K1 und fordert für weitere Actions eine gesonderte Vorgabe. | K2 als zweiten klar begrenzten Kommandoempfang ergänzen, ohne weitere Actions oder fremde Publishes freizugeben. |

### Widersprüche und offene Entscheidungen

1. Die aktuelle Aktionstabelle ordnet Weichenstellungsmeldungen als M101 der Action 101 zu. Die ältere [Feature-004-Spezifikation](../004-weichenstellung-melden/spec.md) und der vorhandene Iststand verwenden hierfür noch Action 6 und `estw3/elemente/<id>/6`. Der aktuelle Benutzerauftrag bestätigt ausdrücklich M101. Für dieses Feature gilt daher Action 101; bestehende Bestandsteile, die Weichenstellung auf Action 6 ausgeben, müssen auf den aktuellen Vertrag umgestellt werden.
2. Die bisherige anonyme Empfangsausnahme ist ausdrücklich auf K1 beschränkt. Für dieses Feature wird sie gezielt auf K2 erweitert: Alle bestehenden anonymen Clients dürfen K1 und K2 in ihren jeweils festgelegten Element- und Parametergrenzen senden. Andere eingehende Actions, Anmeldung und neue Clientfreigaben werden dadurch nicht eingeführt.

## Clarifications

### Session 2026-12-12

- Q: Welche verbundenen Clients dürfen K2-Weichenkommandos senden? → A: Alle bestehenden anonymen Clients wie bei K1. Die gezielte Ausnahme gilt nur für die festgelegten K2-Weichenkommandos; andere eingehende Actions bleiben ausgeschlossen.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Weiche gerichtet umstellen (Priority: P1)

Als Bediener eines angebundenen Programms möchte ich eine vorhandene Weiche per K2 gezielt nach links oder rechts umstellen.

**Why this priority**: WUL und WUR sind der eindeutige fachliche Kern des neuen Kommandos.

**Independent Test**: Für eine vorhandene Weiche K2 mit `value=-1` und `value=1` in der laufenden Simulation senden und die tatsächlich erreichten Stellungen vergleichen.

**Acceptance Scenarios**:

1. **Given** eine Weiche der aktiven Simulation ist nicht gegen die links gerichtete Umstellung gesperrt, **When** K2 mit `value=-1` verarbeitet wird, **Then** wird ihre Umstellung nach links angefordert und eine tatsächliche Stellungsänderung in Richtung links durch M101 gemeldet.
2. **Given** eine Weiche der aktiven Simulation ist nicht gegen die rechts gerichtete Umstellung gesperrt, **When** K2 mit `value=1` verarbeitet wird, **Then** wird ihre Umstellung nach rechts angefordert und eine tatsächliche Stellungsänderung in Richtung rechts durch M101 gemeldet.
3. **Given** die Weiche steht bereits in der angeforderten Endlage, **When** dasselbe gerichtete K2-Kommando erneut eingeht, **Then** bleibt ihre Stellung unverändert; es wird keine neue M101-Änderungsmeldung erzeugt.

### User Story 2 - Weiche mit WU gegensätzlich umstellen (Priority: P1)

Als Bediener möchte ich mit `value=0` die Weiche ohne Kenntnis ihrer aktuellen Endlage sicher in die jeweils andere Endlage stellen.

**Why this priority**: WU ist die einzige Parameterform, deren Ziel aus dem tatsächlichen Istzustand abgeleitet wird.

**Independent Test**: K2 mit `value=0` jeweils aus Stellung links, rechts und ohne Endlage senden und die Zielrichtung prüfen.

**Acceptance Scenarios**:

1. **Given** Stellung `-1` für links, **When** K2 mit `value=0` verarbeitet wird, **Then** wird die Umstellung nach rechts angefordert.
2. **Given** Stellung `1` für rechts, **When** K2 mit `value=0` verarbeitet wird, **Then** wird die Umstellung nach links angefordert.
3. **Given** Stellung `0`, also weder links noch rechts, **When** K2 mit `value=0` verarbeitet wird, **Then** wird die Umstellung nach rechts angefordert.
4. **Given** ein fachlicher Sperrzustand verhindert die abgeleitete Umstellung, **When** WU verarbeitet wird, **Then** bleibt die tatsächliche Weichenstellung unverändert und M101 meldet keine erfundene Zielstellung.

### User Story 3 - Tatsächliche Stellung als M101 verfolgen (Priority: P1)

Als angebundenes System möchte ich ausschließlich den tatsächlich erreichten Weichenzustand aus M101 nachführen.

**Why this priority**: K2 beschreibt einen Auftrag, M101 beschreibt den Istzustand; nur diese Trennung verhindert falsche Anzeigen.

**Independent Test**: Eine Weiche zwischen Endlagen umstellen und jede tatsächliche Zustandsänderung mit der M101-Folge vergleichen.

**Acceptance Scenarios**:

1. **Given** eine Endlage, **When** die Weiche diese beim Umstellen verlässt, **Then** wird genau einmal M101 mit `value=0` erzeugt.
2. **Given** die Weiche erreicht danach eine Endlage, **When** der tatsächliche Stellungwert auf `-1` oder `1` wechselt, **Then** wird genau einmal die passende M101-Meldung für diese Endlage erzeugt.
3. **Given** eine angenommene K2-Anforderung führt wegen Sperre oder bereits erreichtem Ziel zu keiner Stellungsänderung, **Then** wird ausschließlich deshalb keine M101-Änderungsmeldung erzeugt.
4. **Given** eine M101-Meldung wurde gespeichert, **When** ein Empfänger das passende Weichentopic neu abonniert, **Then** erhält er die letzte tatsächliche Stellung ohne ein neues K2-Kommando.

### User Story 4 - Ungültige Kommandos ohne Nebenwirkung abweisen (Priority: P2)

Als Simulationsbediener möchte ich, dass fehlerhafte oder fremde Telegramme die Weiche nicht verändern.

**Why this priority**: Der neue Schreibpfad darf weder andere Elemente noch abgeschlossene Simulationsläufe beeinflussen.

**Independent Test**: K2 mit unzulässigen Parametern, falschem Elementtyp, unbekannter ID, Topic-Konflikt, fehlendem `value` sowie retained oder nach Simulationsende gesendeten Varianten prüfen.

**Acceptance Scenarios**:

1. **Given** ein K2-Telegramm enthält keinen ganzzahligen zulässigen `value`-Wert aus `-1`, `0`, `1`, **When** es empfangen wird, **Then** wird keine Weiche verändert und die Ablehnung ist diagnostizierbar.
2. **Given** die Ziel-ID gehört nicht zu einer Weiche der aktiven Simulation, **When** K2 verarbeitet wird, **Then** erfolgt keine Umstellung und keine M101-Meldung.
3. **Given** M101 wird als eingehendes Telegramm oder ein K2 als retained Kommando versendet, **When** estw3 es empfängt, **Then** wird dadurch kein Befehl ausgeführt.
4. **Given** mehrere gültige K2-Kommandos erreichen denselben Broker, **When** sie nacheinander verarbeitet werden, **Then** bestimmt die Annahmereihenfolge die Reihenfolge der Umstellanfragen; ausstehende Kommandos verfallen beim Ende der Simulation.

### Edge Cases

- Das Kommando wird erst im Kontext der aktiven Simulation wirksam; ein bloß empfangenes Telegramm verändert noch kein Simulationselement.
- Bei laufendem Motor ist eine neue Umstellanforderung nach den bestehenden Weichenregeln zu beurteilen; die gewünschte Richtung darf nicht als bereits erreicht gemeldet werden.
- Motorlauf, Verschluss, Auffahrstatus oder Sperre können sich ändern, ohne dass sich die fachliche Stellung ändert; dann entsteht keine M101-Änderungsmeldung.
- WU verwendet den bei seiner Verarbeitung gültigen Istzustand. Wenn die Weiche bis dahin noch in Stellung `0` ist, ist rechts das Ziel.
- Ein Wechsel durch lokale Bedienung, Fahrstraße, Auffahren oder Reset bleibt für M101 genauso melderelevant wie eine Änderung aus K2, sofern sich der tatsächliche Stellungswert ändert.
- QoS-1-Transportwiederholung desselben Pakets darf K2 nicht mehrfach verarbeiten; ein neu gesendetes Kommando bleibt von einem Duplikat unterscheidbar.
- Eine volle Empfangsaufnahme, ein getrenntes clientspezifisches Problem oder Brokerfehler dürfen eine bereits vollzogene Weichenänderung nicht zurückrollen. Fehlgeschlagene Aufnahme oder Veröffentlichung wird diagnostiziert.
- Fehlende oder fehlerhafte Typen, boolesche oder als Text übertragene Zahlen, unpassende ID/Action zwischen Topic und Nutzlast sowie zusätzliche nicht durch den Vertrag erlaubte Telegrammelemente werden nicht ausgeführt.
- Nach einem neuen Simulationsstart dürfen weder ausstehende Kommandos noch gespeicherte M101-Zustände des vorherigen Laufs übernommen werden.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: estw3 MUSS im Simulationsmodus K2 für vorhandene Weichen des aktiven Projekts entgegennehmen. Kommandos an unbekannte IDs, andere Elementtypen oder Elemente außerhalb der aktiven Simulation MÜSSEN wirkungslos abgewiesen werden.
- **FR-002**: K2 MUSS das bestehende JSON-Format verwenden und ganzzahlige `id`, `action=2` sowie `value` enthalten. Zulässig sind genau die Parameter `-1`, `0` und `1`. Fehlende, nicht ganzzahlige oder andere Werte MÜSSEN abgewiesen werden.
- **FR-003**: K2 MUSS die Parameter wie folgt überführen: `-1` = WUL und Ziel Endlage links; `1` = WUR und Ziel Endlage rechts; `0` = WU. WU MUSS aus links nach rechts, aus rechts nach links und aus Stellung `0` nach rechts umstellen.
- **FR-004**: Jede tatsächliche Änderung der fachlichen Weichenstellung MUSS als M101 mit der erreichten Stellung `-1`, `0` oder `1` gemeldet werden. Der ausgegebene Wert MUSS der Iststellung entsprechen und DARF weder Sollstellung noch Umstellauftrag darstellen. Unveränderte Stellung DARF keine neue Änderungsausgabe erzeugen.
- **FR-005**: K2 MUSS auf `estw3/elemente/<id>/2` und M101 auf `estw3/elemente/<id>/101` übertragen werden. Topic-ID und Nutzlast-ID sowie Topic-Action und Nutzlast-Action MÜSSEN jeweils übereinstimmen.
- **FR-006**: K2 MUSS die bestehenden Weichenregeln für Verschluss, Umstellsperre, Auffahren, Motorlauf und lokale/Fahrstraßenbedienung verwenden. Ein angenommenes Telegramm darf diese Schutzregeln weder umgehen noch die lokale Bedienoberfläche oder Fahrstraßenlogik unmittelbar verändern.
- **FR-007**: M101 MUSS ausschließlich aus tatsächlichen Änderungen der Stellung entstehen, unabhängig davon, ob K2, lokale Bedienung, Fahrstraße, Auffahren oder Reset die Änderung ausgelöst hat. Letzte M101-Meldung und Retain-Verhalten bleiben wie bei gespeicherten Zustandsmeldungen; die bisherige Fünf-Sekunden-Wiederholung unveränderter Signalzustände wird nicht auf Weichen erweitert.
- **FR-008**: Bei Beendigung der Simulation MÜSSEN ausstehende K2-Kommandos und gespeicherte M101-Zustände verfallen. Ein späterer Simulationslauf DARF keine alten Kommandos oder Retain-Zustände übernehmen. Edit und FS-Edit verarbeiten K2 nicht.
- **FR-009**: Retained K2-Kommandos, eingehende M101-Meldungen, falsche Topics, Topic-/Nutzlastkonflikte und weitere nicht freigegebene Actions MÜSSEN ohne Umstellung abgewiesen werden. QoS-1-Duplikate derselben empfangenen Nachricht dürfen nicht mehrfach angewandt werden.
- **FR-010**: Kommandoaufnahme und Zustandsmeldung MÜSSEN mit der bestehenden begrenzten Verarbeitungskapazität erfolgen. Fehlerhafte, überzählige oder abgewiesene Telegramme DÜRFEN keine Weiche verändern und keinen unbegrenzten Speicherbedarf erzeugen.
- **FR-011**: Ablehnungen und fachlich nicht ausführbare K2-Kommandos MÜSSEN mit nachvollziehbarem Grund und, soweit auswertbar, Element-ID in der Simulationsdiagnose erscheinen. Eine Transportbestätigung DARF nicht als Ausführungsbestätigung gelten; M101 meldet den tatsächlich erreichten Zustand.
- **FR-012**: Alle bestehenden anonym verbundenen Clients MÜSSEN gültige K2-Kommandos innerhalb der in FR-001 bis FR-006 definierten Grenzen senden dürfen. Dafür werden weder Anmeldung noch zusätzliche Clientfreigabe verlangt. Die bisherige Ausnahme wird ausdrücklich und ausschließlich von K1 auf K1 und K2 erweitert; andere eingehende Actions bleiben ausgeschlossen.

### Key Entities *(include if feature involves data)*

- **Weiche**: Element des aktiven Simulationsprojekts mit stabiler ID, fachlicher Iststellung und bestehenden Schutz-/Motorzuständen.
- **K2-Weichenkommando**: Eingehendes Telegramm der Action 2 mit der Ziel-ID und WUL, WU oder WUR als Parameter `-1`, `0` oder `1`.
- **Umstellanforderung**: Aus K2 abgeleitete fachlich geprüfte Anforderung einer Endlage; entspricht nicht automatisch einer bereits erreichten Stellung.
- **M101-Stellungsmeldung**: Ausgehende Meldung der Action 101 mit dem tatsächlichen Stellungswert der adressierten Weiche.
- **Simulationssitzung**: Lebensdauer einer geöffneten Simulation; begrenzt die Gültigkeit von K2-Kommandos und gespeicherten M101-Zuständen.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften, fachlich zulässigen K2-Fälle wird aus Parameter `-1` links, aus `1` rechts und aus `0` gemäß Iststellung gegensätzlich beziehungsweise bei `0` rechts angefordert.
- **SC-002**: In 100 % der geprüften Stellungsänderungen entsteht genau eine M101-Ausgabe mit korrekter Element-ID, Action 101 und tatsächlichem Wert aus `-1`, `0`, `1`; vollständige Endlagenwechsel werden als `0` und anschließende Endlage in richtiger Reihenfolge erkennbar.
- **SC-003**: In 100 % der geprüften ungültigen, gespeicherten, fremden oder abgewiesenen Telegramme bleibt die Weichenstellung unverändert und es entsteht keine M101-Meldung.
- **SC-004**: Lokale Bedienung, Fahrstraßenanforderung, Auffahren und Reset behalten ohne aktiven MQTT-Empfang dasselbe bestehende Weichenverhalten; bei verfügbarem Versand werden ausschließlich tatsächliche Stellungsänderungen zusätzlich als M101 sichtbar.
- **SC-005**: Ein Abonnement nach einer gespeicherten M101-Meldung erhält die letzte Stellung der richtigen Weiche. Nach neuem Simulationsstart werden null M101-Zustände des vorherigen Laufs und null ausstehende K2-Kommandos übernommen.

## Assumptions

- „Links“ und „rechts“ verwenden die fachliche Stellung aus `telegramme.md` und `weiche.md`, nicht die bildliche Richtung der Zungen oder eine abweichende Editoranzeige.
- Ein K2-Kommando beschreibt eine Umstellanforderung. Der bestehende Weichenablauf entscheidet über Zulässigkeit und tatsächlichen Zeitpunkt der Stellungsänderung.
- WU wird gegen den bei Kommandoverarbeitung gültigen Istzustand entschieden. Bereits laufende oder gesperrte Umstellvorgänge unterliegen den bestehenden Regeln.
- M101 verwendet das bisherige elementbezogene Topicmuster auf der neuen, aktuell verbindlichen Action 101. Signal- und Markierungstopics bleiben unverändert.
- M101 wird wie die bestehende Weichenstellungsänderung nur bei tatsächlichen Wertänderungen erzeugt und per Retain für neue Abonnenten bereitgestellt; eine initiale Meldung ohne vorangegangene Änderung und eine regelmäßige Weichenwiederholung werden nicht eingeführt.
- Ein gültiges K2 mit bereits erreichter Zielstellung ist idempotent und erzeugt keine zusätzliche M101-Meldung.
- Die ursprünglichen Dokumente unter `.agents/` bleiben unverändert; dieses Feature behebt den Widerspruch im Code und in abgeleiteten Feature-Artefakten erst in einer späteren Implementierungsphase.
