# Feature Specification: MQTT-Kommandos fachlich ablehnen

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook eingerichtet)

**Created**: 2026-12-13

**Status**: Draft

**Input**: User description: "Wenn estw3 ein Kommando mit einer unbekannten Element-ID empfängt, soll estw3 es nicht als fachlichen Fehler einstufen. Es kein MQTT-Verbindungsfehler. Sinnvolles Verhalten ist:

- estw3 sendet das PUBACK für gültig empfangene MQTT-Pakete,
- hält die Verbindung offen,
- meldet die fachliche Ablehnung über ein separates Antwort-/Fehlertelegramm."

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegramme: Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat), [Kommandos und Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen) und [Aktionstabelle](../../.agents/telegramme.md#aktionen) | Maßgebliche aktuelle Telegrammvorgabe | FR-001 bis FR-008; BEST-001, BEST-002, BEST-005 |
| [MQTT: Telegrammvertrag](../../.agents/MQTT.md#telegrammvertrag) und [Vorbereitung des Telegrammempfangs](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) | Aktuelle Transport-, Empfangs- und Betriebsregeln | FR-001 bis FR-010; BEST-003, BEST-004 |
| [MQTT: Grenzen und Prüfung](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle Grenzen und Verifikationsvorgaben | FR-007, FR-008, FR-010; BEST-004 |
| [Feature 009: verbleibende Telegrammaktionen](../009-restliche-telegrammaktionen/spec.md#functional-requirements) | Umgesetzte Spezifikation des aktuellen K1–K8/K13-Empfangs; bestehendes Ist-Verhalten bleibt nur soweit mit diesem Auftrag vereinbar | FR-001 bis FR-010; BEST-001, BEST-003, BEST-004 |
| [Elementtypen](../../.agents/datenstrukturen.md#elementtypen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md) | Aktuelle Querschnittsvorgaben für aktive Element-IDs | FR-002, FR-003, FR-009; BEST-005 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) verlangt `id`, `action` und optional `value`. | Ein fachlich abgelehntes, formal gültiges Kommando bleibt im bestehenden Telegrammformat eindeutig referenzierbar. |
| BEST-002 | [Kommandos und Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen) trennen eingehende Befehle von ausgehenden Meldungen. | Eine Ablehnung ist ein separates ausgehendes Antwort-/Fehlertelegramm und wird nie als auszuführendes Kommando behandelt. |
| BEST-003 | [MQTT-Protokollregeln](../../.agents/MQTT.md#telegrammvertrag) erhalten QoS 0/1, PUBACK und bestehende Duplikatbehandlung. | Ein gültig empfangenes QoS-1-Kommandopaket erhält das zugehörige PUBACK unabhängig vom fachlichen Resultat. |
| BEST-004 | [MQTT-Betrieb und Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung) begrenzen Empfangsqueue, Telegrammgröße und Simulationssitzung. | Eine fachliche Ablehnung erzeugt weder eine unbegrenzte Antwortschleife noch eine dauerhafte Verbindungstrennung. |
| BEST-005 | Nur Elemente des aktiven Projekts sind fachlich adressierbar; Elementidentität und Validierung bleiben maßgeblich. | Eine unbekannte Element-ID kann keine Simulationselemente verändern und bleibt in der Ablehnung anhand ihrer numerischen ID erkennbar. |
| BEST-006 | Retained, formal ungültige oder nicht freigegebene Empfangstelegramme bleiben vom Protokollvertrag ausgeschlossen. | Das neue Verfahren für unbekannte IDs ersetzt weder den bestehenden Parser noch die vorhandenen Abweisungen anderer Fehlerklassen. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001, FR-004 | Der bestehende Brokerpfad behandelt eine unbekannte Element-ID wie einen abzubrechenden Clientfehler. | Eine formal gültige, aber fachlich nicht adressierbare ID wird nicht als MQTT-Verbindungsfehler bewertet. |
| FR-002, FR-003 | Feature 009 bestätigt unbekannte IDs als wirkungslos, verlangt aber noch keine verbindliche fachliche Antwort. | Die Ablehnung wird nach erfolgreicher Protokollannahme als separates ausgehendes Telegramm berichtet. |
| FR-005 bis FR-008 | Bestehende Diagnoseausgaben enden im UI-/Simulationsthread. | Die Fehlerantwort wird so definiert, dass eine angebundene Gegenstelle Ablehnung, Element-ID, Kommando-Action und Grund maschinenlesbar zuordnen kann. |

### Widersprüche und offene Entscheidungen

Die vorhandene Aktionstabelle enthält bislang keine Antwort-/Fehler-Action. Für dieses
Feature wird M999 als neue Meldungs-Action unter
`estw3/antworten/<id>/999` festgelegt. `value=1` kennzeichnet „unbekannte
Element-ID“; das zusätzliche Feld `command_action` referenziert die ursprüngliche
Kommando-Action.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Gültiges Paket trotz unbekannter Element-ID bestätigen (Priority: P1)

Als angebundenes System möchte ich, dass estw3 ein formal gültiges Kommando mit QoS 1
auch bei unbekannter Element-ID transportseitig bestätigt und die MQTT-Verbindung offen
hält.

**Why this priority**: Der Transportzustand muss von einem normalen fachlichen
Ablehnungsfall getrennt bleiben; andernfalls entstehen unnötige Wiederverbindungen und
Dubletten.

**Independent Test**: Ein gültiges QoS-1-Kommando für eine nicht vorhandene Element-ID
senden, PUBACK beobachten, anschließend dasselbe vorhandene PING/SUBSCRIBE- oder
Kommando über dieselbe Verbindung ausführen.

**Acceptance Scenarios**:

1. **Given** eine MQTT-Verbindung ist offen und die Ziel-ID gehört keinem Element der aktiven Simulation, **When** ein formal gültiges QoS-1-Kommando eingeht, **Then** erhält der Sender PUBACK mit derselben Paket-ID.
2. **Given** das unbekannte-ID-Kommando wurde mit QoS 1 transportseitig bestätigt, **When** anschließend ein PING oder ein anderes gültiges Telegramm über dieselbe Verbindung gesendet wird, **Then** arbeitet die Verbindung unverändert weiter.
3. **Given** das Paket wird mit QoS 0 gesendet, **When** die Ziel-ID unbekannt ist, **Then** wird kein PUBACK erzeugt, die Verbindung bleibt aber offen.

---

### User Story 2 - Fachliche Ablehnung separat melden (Priority: P1)

Als angebundenes System möchte ich den fachlichen Grund einer unbekannten Element-ID
über ein eigenes Antwort-/Fehlertelegramm erkennen, statt eine Verbindungsstörung zu
interpretieren.

**Why this priority**: Nur eine separate fachliche Antwort erlaubt dem Sender,
Empfangserfolg und Adressierungsfehler zuverlässig zu unterscheiden.

**Independent Test**: Unbekannte ID einmal als QoS 1 und einmal als QoS 0 senden und
jeweils das separate Ablehnungstelegramm mit Bezug auf die ursprüngliche ID und Action
prüfen.

**Acceptance Scenarios**:

1. **Given** ein Kommando besitzt zulässige Syntax, freigegebene Action und erlaubte Parameter, **When** die Ziel-ID unbekannt ist, **Then** entsteht genau ein separates fachliches Ablehnungstelegramm.
2. **Given** das Ablehnungstelegramm wird erzeugt, **When** es vom Empfänger ausgewertet wird, **Then** sind ursprüngliche Element-ID, ursprüngliche Kommando-Action und ein maschinenlesbarer Grund „unbekannte Element-ID“ erkennbar.
3. **Given** dasselbe QoS-1-Paket wird mit DUP und bereits bestätigter Paket-ID wiederholt, **When** estw3 es erkennt, **Then** bleibt die vorhandene Duplikatbehandlung erhalten und es entsteht keine zweite fachliche Ablehnung.

---

### User Story 3 - Protokoll- und Fachfehler trennen (Priority: P2)

Als Betreiber möchte ich, dass nur tatsächlich unbrauchbare MQTT-Pakete zu einer
Verbindungsablehnung führen, während fachliche Ablehnungen den Client weiterhin
zulassen.

**Why this priority**: Dies erhält die vorhandenen Protokoll- und Sicherheitsgrenzen,
ohne normale Bedienfehler mit einer Transportstörung zu vermischen.

**Independent Test**: Je einen Fall mit unbekannter ID, ungültigem JSON, nicht
freigegebener Action und retained Kommando senden und Verbindung beziehungsweise
Antwortverhalten vergleichen.

**Acceptance Scenarios**:

1. **Given** ein Kommando ist formal ungültig, retained oder nicht freigegeben, **When** es eingeht, **Then** gelten weiterhin die bestehenden Protokoll-Abweisungsregeln; die neue unbekannte-ID-Antwort wird dafür nicht missbraucht.
2. **Given** ein fachlich abgewiesenes Kommando betrifft ein bekanntes Element, aber eine vorhandene fachliche Sperrbedingung, **When** es verarbeitet wird, **Then** kann dasselbe separate Antwortverfahren verwendet werden, sofern der Fehler nicht vom Transport herrührt.
3. **Given** die Antwortqueue ist voll, **When** eine unbekannte-ID-Ablehnung gemeldet werden soll, **Then** wird die bestehende Queuegrenze eingehalten, der fachliche Fehler wird diagnostiziert und die MQTT-Verbindung bleibt nicht allein deshalb offen oder geschlossen ohne nachvollziehbare Diagnose.

### Edge Cases

- Unbekannte Element-ID ist ein fachlicher Fehler, kein MQTT-Protokollfehler.
- QoS-1-Pakete werden nach gültigem Empfang bestätigt, bevor oder unabhängig von
  der späteren fachlichen Auswertung.
- QoS 0 erzeugt kein PUBACK, darf aber eine separate fachliche Antwort erzeugen.
- Eine DUP-Wiederholung darf weder den Befehl erneut ausführen noch dieselbe
  fachliche Ablehnung wiederholen.
- Der ursprüngliche Wert muss nur soweit in der Antwort erscheinen, wie er für eine
  eindeutige fachliche Korrelation erforderlich ist.
- Die Antwort darf keine Elementänderung auslösen und niemals selbst als eingehendes
  Kommando freigegeben werden.
- Der Fehlertext darf keine unbegrenzte Nutzlast erzeugen; eine stabile Fehlerkennung
  und die ursprüngliche Zielzuordnung sind erforderlich.
- Mehrere fachliche Ablehnungen dürfen dieselbe Verbindung weiterverwenden können.
- Simulationsende verwirft ausstehende Kommandos und Antworttelegramme gemäß den
  bestehenden Sitzungsgrenzen.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: estw3 MUSS ein formal gültiges, freigegebenes MQTT-Kommandopaket mit unbekannter Element-ID transportseitig als empfangen behandeln und DARF die Verbindung deshalb nicht schließen.
- **FR-002**: Für QoS 1 MUSS estw3 PUBACK mit der Paket-ID des gültig empfangenen Pakets senden, unabhängig davon, dass die adressierte Element-ID fachlich nicht auflösbar ist.
- **FR-003**: Für QoS 0 DARF kein PUBACK erzeugt werden; die unbekannte Element-ID DARF die Verbindung dennoch nicht trennen.
- **FR-004**: Nach der transportseitigen Annahme MUSS estw3 prüfen, ob die Ziel-ID zum erlaubten Elementtyp und zur aktiven Simulationssitzung gehört. Bei unbekannter ID MUSS jede Elementwirkung ausbleiben.
- **FR-005**: Bei unbekannter Element-ID MUSS estw3 zusätzlich zum Transportzustand genau ein separates ausgehendes Antwort-/Fehlertelegramm erzeugen.
- **FR-006**: Das Antwort-/Fehlertelegramm MUSS die ursprüngliche Element-ID, die ursprüngliche Kommando-Action und eine stabile maschinenlesbare Kennung für „unbekannte Element-ID“ enthalten.
- **FR-007**: Das Antwort-/Fehlertelegramm MUSS als M999 auf `estw3/antworten/<id>/999` übertragen werden. Seine Nutzlast MUSS `id=<ursprüngliche Element-ID>`, `action=999`, `value=1` und `command_action=<ursprüngliche Kommando-Action>` enthalten. M999 gilt ausschließlich als Meldung und DARF niemals als Kommando ausgeführt werden.
- **FR-008**: Die vorhandene QoS-1-Duplikatbehandlung MUSS erhalten bleiben. Ein bereits bestätigtes DUP darf weder den Befehl erneut noch dieselbe fachliche Ablehnung mehrfach erzeugen.
- **FR-009**: Formal ungültige, retained, nicht freigegebene oder übergroße Telegramme DÜRFEN nicht in das neue fachliche Antwortverfahren umklassifiziert werden; ihre bisherigen Protokoll- und Sicherheitsregeln bleiben bestehen.
- **FR-010**: Die fachliche Fehlerantwort MUSS die bestehenden Größen-, Queue-, Sitzungs- und Lebensdauergrenzen einhalten und eine diagnostizierbare Behandlung bei voller Antwortqueue besitzen. Eine Antwortqueue-Störung DARF nicht nachträglich den tatsächlich erreichten MQTT-Empfangszustand verändern.

### Key Entities *(include if feature involves data)*

- **Kommandoempfang**: Formal geprüftes MQTT-Paket mit Paket-ID, QoS, Element-ID, Action und optionalem Wert.
- **Fachliche Adressierung**: Zuordnung einer Element-ID zur erlaubten Menge der aktiven Simulation und Zielklasse der Action.
- **Fachliche Ablehnungsantwort**: Separates ausgehendes Telegramm mit Bezug auf ursprüngliche ID und Action sowie stabiler Fehlerkennung.
- **Transportannahme**: MQTT-seitige Bestätigung, die den Paketempfang beschreibt und unabhängig vom fachlichen Ergebnis ist.
- **Simulationssitzung**: Lebensdauer der gültigen Elementmengen, Kommandos und Antworten.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften formal gültigen QoS-1-Kommandos mit unbekannter Element-ID erhält der Sender PUBACK mit derselben Paket-ID und die Verbindung bleibt für mindestens eine weitere Nachricht verwendbar.
- **SC-002**: In 100 % der geprüften QoS-0-Fälle bleibt die Verbindung offen; es wird kein PUBACK erzeugt und die fachliche Ablehnungsantwort bleibt verfügbar.
- **SC-003**: Jedes nicht erneut als DUP gesendete unbekannte-ID-Kommando erzeugt genau eine fachliche Antwort mit korrekter ursprünglicher Element-ID, Kommando-Action und Fehlerkennung.
- **SC-004**: Kein fachlich abgelehntes Kommando verändert in 100 % der Prüfungen einen Element-, Weichen-, Signal- oder Fahrstraßenstatus.
- **SC-005**: Bereits bestätigte QoS-1-DUPs erzeugen null zusätzliche Kommandowirkungen und null zusätzliche fachliche Antworten.
- **SC-006**: Formal ungültige, retained, nicht freigegebene und übergroße Telegramme folgen in 100 % der Regressionen den bisherigen Ablehnungsregeln und werden nicht fälschlich als unbekannte-ID-Fall beantwortet.

## Assumptions

- „Gültig empfangen“ bezeichnet eine formal gültige, freigegebene PUBLISH-Form; nicht automatisch eine fachlich ausführbare Aktion.
- Fachliche Ablehnungen werden nur für vollständig gelesene und syntaktisch ausgewertete Telegramme erzeugt.
- Eine separate Antwort ist auf den fachlichen Fehler „unbekannte Element-ID“ ausgerichtet; weitere fachliche Gründe können denselben Antwortweg später nutzen, ohne Transportfehler umzudefinieren.
- Die ursprüngliche Element-ID darf auch dann in der Antwort erscheinen, wenn ihr kein Elementname oder andere Objektinformationen zugeordnet werden können.
- Die Antwort wird nicht retained gespeichert, da sie einem einzelnen Kommandoereignis folgt.
- `value=1` an M999 ist die stabile Kennung für „unbekannte Element-ID“; weitere Fehlerwerte sind nicht Bestandteil dieses Features.
