# Feature Specification: Weichenstellung mit Action 6 melden

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook eingerichtet)

**Created**: 2026-12-07

**Status**: Implementiert; Build und automatisierte Laufzeittests bestanden, manuelle UI-Abnahme offen

**Input**: User description: "Wenn bei Weichen der Wert von 'Stellung' sich geändert hat, soll das entsprechende Telegramm der Action 6 gesendet werden"

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat) und [Aktionen](../../.agents/telegramme.md#aktionen) | Maßgebliche aktuelle fachliche Vorgabe | FR-001, FR-002; BEST-001 |
| [Weiche: Stellung](../../.agents/weiche.md#stellung) und [Zungenstellung](../../.agents/weiche.md#zungenstellung) | Aktuelle fachliche Vorgabe | FR-001, FR-003; BEST-002 |
| [Verschluss](../../.agents/weiche.md#verschluss-einer-weiche) und [Umlaufmelder](../../.agents/weiche.md#umlaufmelder) | Aktuelle fachliche Vorgabe | FR-003, FR-004; BEST-003 |
| [MQTT-Betrieb](../../.agents/MQTT.md#mqtt-ausgabe-an-signalpanel), [Telegrammvertrag](../../.agents/MQTT.md#telegrammvertrag), [Grenzen und Prüfung](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle Betriebsregeln; alter Signal-Nutzlastvertrag ausdrücklich abgelöst | FR-004 bis FR-006; BEST-004, BEST-005 |
| [Signalzustände](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) | Aktuelle fachliche Vorgabe für Signale | BEST-005; Abgrenzung zum Weichenversand |
| [Kommandos und Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen) | Aktuelle Quelle mit Verweis auf geplante Markierungserweiterung | FR-002, FR-007; Vorbild für Element-Topics, keine Implementierungsabhängigkeit von Feature 003 |
| [Elemente](../../.agents/datenstrukturen.md#elemente) und [Elementtypen](../../.agents/datenstrukturen.md#elementtypen) | Aktuelle fachliche Vorgabe | FR-002, FR-004; BEST-006 |
| [Validierung: In Element](../../.agents/rules_isvalid_estwdata.md#in-element) | Aktuelle fachliche Vorgabe; Feldtypen gemäß structs.h | BEST-006 |
| [Lademechanismus](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle fachliche Vorgabe | BEST-006; keine Erweiterung persistenter Daten |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) und [Aktionstabelle](../../.agents/telegramme.md#aktionen) bleiben verbindlich. | Jede neue Stellungsmeldung enthält numerisch `id`, `action=6`, `value` mit genau einem Wert aus `-1`, `0`, `1`; kein altes Signalformat wird gesendet. |
| BEST-002 | [Stellung](../../.agents/weiche.md#stellung): Zungenstellung `10` ergibt Stellung `-1`, `-10` ergibt `1`, alle Zwischenwerte ergeben `0`. | Beide Umstellrichtungen melden die fachliche Stellung; weder Zungenwinkel noch Motorlaufrichtung oder Bildspiegelung verändern die Wertzuordnung. |
| BEST-003 | [Verschluss](../../.agents/weiche.md#verschluss-einer-weiche) und [Umlaufmelder](../../.agents/weiche.md#umlaufmelder): tatsächlicher Laufzeitzustand, Schutzregeln und abweichende Editoranzeige bleiben erhalten. | Abgewiesene Umstellung ohne Stellungsänderung erzeugt keine Action 6; Verschluss und Melder verhalten sich unverändert. |
| BEST-004 | [MQTT-Betrieb](../../.agents/MQTT.md#mqtt-ausgabe-an-signalpanel): Server nur in Simulation; Schließen verwirft gespeicherte Zustände; bei Startfehler läuft die Simulation weiter. | Edit und FS-Edit senden keine Meldungen; nach Schließen sind keine alten Zustände abrufbar; ein Portkonflikt verhindert nicht die Weichensimulation. |
| BEST-005 | [Signalzustände](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) und [MQTT-Vertrag](../../.agents/MQTT.md#telegrammvertrag) bleiben erhalten. | HSV/VSV behalten ihre Action-Topics, Anfangsausgabe, Änderungsfilterung, Retain und Fünf-Sekunden-Wiederholung; QoS-1-Wiederzustellung bleibt möglich. |
| BEST-006 | [Elementidentität](../../.agents/datenstrukturen.md#elementtypen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) bleiben erhalten. | Meldungs-ID ist die bestehende Element-ID der Weiche des geöffneten Projekts; Anzeigenamen beeinflussen die Typzuordnung nicht. Datenformate, Validierung und Ladezeitpunkte benötigen keine neuen Felder oder Schritte. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-003 | [Action 6](../../.agents/telegramme.md#aktionen) definiert Stellung und Werte, aber keinen aktiven Weichen-Änderungsversand. | Jede tatsächliche Stellungsänderung als Zustandsmeldung veröffentlichen, damit angeschlossene Anzeigen den Weichenzustand verfolgen können. |
| FR-002, FR-005 | [Signal-Topics](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) und [geplante Element-Topics](../../.agents/telegramme.md#kommandos-und-meldungen) definieren noch kein Weichentopic. | Neues Meldungstopic `estw3/elemente/<id>/6`; Speicherung der letzten Meldung analog zu bestehenden Zustandsmeldungen. Signal-Topics bleiben erhalten. |
| FR-004, FR-006, FR-007 | [MQTT-Empfangsgrenzen](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) | Ausschließlich ausgehende Action 6 ergänzen; keine zusätzlichen Bedienkommandos, Initialabfragen oder periodischen Weichenausgaben. |

### Widersprüche und offene Entscheidungen

Keine fachlichen Widersprüche zwischen den verwendeten Originalquellen festgestellt. Zungenstellung und Stellung bezeichnen verschiedene Werte. Für Action 6 gilt ausschließlich die Stellungstabelle, auch wenn die Zungen links liegen und der Fahrweg rechts führt.

Der gelesene Iststand enthält bereits die öffentliche Methode `Weiche::getStellung() const -> WeicheStellung`, deklariert in [weiche.h](../../estw/weiche.h) und implementiert in [weiche.cpp](../../estw/weiche.cpp). Sie liefert bei Zungenstellung `-10` den Wert `Rechts` (`1`), bei `10` den Wert `Links` (`-1`) und sonst `None` (`0`). Das entspricht BEST-002. Motorlauf, Auffahren und Reset verändern die zugrunde liegende Zungenstellung. Eine neue Umrechnung ist für dieses Feature nicht erforderlich; für die Action-6-Meldung ist der durch die bestehende Methode bestimmte Stellungswert maßgeblich. Die [Weicheninitialisierung im LupeForm](../../lupeform.cpp) bindet derzeit keinen MQTT-Stellungsversand an; der Signalversand ist dort bereits angebunden. Die Funktionslücke betrifft somit Änderungserkennung und Versand. Historische Berichte und frühere Prompts werden nicht als Sollquellen verwendet.

Der oben beschriebene fehlende Versand ist der Ausgangsstand vor Feature 004. Zum 2026-12-07 sind Änderungserkennung und Action-6-Versand implementiert und Regressionen ergänzt; Build und automatisierte Laufzeittests sind bestanden; die manuelle UI-Abnahme steht aus. Der konkrete Prüfstand ist in [quickstart.md](quickstart.md#implementierungs--und-prüfstand-2026-12-07) dokumentiert.

Topic, Retain und Begrenzung auf Änderungsausgaben sind in den Annahmen ausdrücklich festgelegt. Es verbleiben keine ungeklärten fachlichen Entscheidungen.

## Clarifications

### Session 2026-12-07

- Q: Enthält das Weichenelement bereits eine Methode zur Umsetzung von Zungenstellung zu Stellung? → A: Ja. Die vorhandene Methode heißt exakt `getStellung()` und liefert bereits die fachlich korrekten Werte `-1`, `0` und `1`. Die Prüfung bestätigt die bestehende Zuordnung; neu hinzukommen sollen Änderungserkennung und Action-6-Versand.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Tatsächliche Stellungswechsel verfolgen (Priority: P1)

Als Betreiber möchte ich auf einer angebundenen Anzeige sehen, wann eine Weiche ihre Endlage verlässt und welche Endlage sie erreicht.

**Why this priority**: Nur die erreichte Stellung beschreibt den tatsächlich verfügbaren Fahrweg; ein Umstellauftrag allein reicht dafür nicht.

**Independent Test**: Eine Weiche in der Simulation in beide Richtungen umstellen und Meldungsfolge mit tatsächlichen Stellungen vergleichen.

**Acceptance Scenarios**:

1. **Given** Stellung `-1` und funktionsfähige Verbindung, **When** die Weiche zur anderen Endlage umstellt, **Then** werden genau zwei neue Stellungsmeldungen in der Reihenfolge `0`, `1` für dieselbe Element-ID erzeugt.
2. **Given** Stellung `1`, **When** die Weiche zurück umstellt, **Then** werden entsprechend `0` und anschließend `-1` gemeldet.
3. **Given** Stellung `0`, **When** die Zungen sich ohne Erreichen einer Endlage weiterbewegen, **Then** entsteht keine weitere Stellungsmeldung.
4. **Given** eine Umstellung durch eine bestehende Fahrstraßenanforderung, **When** sich die tatsächliche Stellung ändert, **Then** gilt dieselbe Meldungsfolge wie bei lokaler Bedienung.

### User Story 2 - Sonderfälle ohne falsche Meldungen erkennen (Priority: P2)

Als Betreiber möchte ich auch beim Auffahren oder Zurücksetzen den tatsächlichen Zustand erhalten und bei unveränderter Stellung keine scheinbare Änderung sehen.

**Why this priority**: Die Anzeige muss unabhängig von der Ursache eines Stellungswechsels verlässlich bleiben.

**Independent Test**: Auffahren und Reset aus verschiedenen Stellungen auslösen; anschließend eine gesperrte Umstellung und Reset ohne Stellungsänderung versuchen.

**Acceptance Scenarios**:

1. **Given** eine Endlage, **When** Auffahren die Stellung auf `0` ändert, **Then** wird einmal `0` gemeldet; erneutes Auffahren bei Stellung `0` erzeugt keine weitere Meldung.
2. **Given** eine von der Resetstellung abweichende Stellung, **When** Reset die Stellung ändert, **Then** wird einmal die erreichte Resetstellung gemeldet. Bei bereits gleicher Stellung entsteht keine Meldung.
3. **Given** eine gegen Umstellen gesicherte Weiche, **When** eine Anforderung ohne Stellungsänderung abgewiesen wird, **Then** entsteht keine Stellungsmeldung.
4. **Given** zwei Weichen, **When** nur eine ihre Stellung ändert, **Then** enthält die Meldung ausschließlich deren Element-ID; für die andere entsteht keine Änderungsausgabe.

### User Story 3 - Letzte Meldung erneut abrufen (Priority: P2)

Als Betreiber möchte ich nach einer Unterbrechung die zuletzt gemeldete Stellung wieder abrufen können.

**Why this priority**: Nach einer bereits erfolgten Änderung soll ein neu verbundenes Panel keinen weiteren Umstellvorgang abwarten müssen.

**Independent Test**: Nach einem Stellungswechsel das Meldungstopic erneut abonnieren; anschließend Simulation schließen und neu öffnen.

**Acceptance Scenarios**:

1. **Given** eine seit Simulationsbeginn bereits gemeldete Stellung, **When** ein Client `estw3/elemente/<id>/6` neu abonniert, **Then** erhält er die letzte Stellungsmeldung mit Retain, ohne eine neue Stellungsänderung auszulösen.
2. **Given** eine neu geöffnete Simulation ohne Stellungsänderung, **When** ein Client das Weichentopic abonniert, **Then** erhält er keine alte Stellung des vorherigen Simulationslaufs und keine eigens erzeugte Anfangsmeldung.

### Edge Cases

- Beginnender Motorlauf bei noch bestehender Endlage: Erst der tatsächliche Wechsel auf `0` löst die Meldung aus.
- Gemeinsam nachgeholte Bewegungsschritte: Verlassen und Erreichen einer Endlage bleiben als zwei Änderungen in ihrer Reihenfolge erkennbar.
- Richtungswechsel innerhalb der Zwischenstellung bleibt Stellung `0` und löst allein keine Meldung aus.
- Reset kann eine Endlage unmittelbar durch die andere ersetzen; dann wird genau der neue Wert gemeldet, ohne eine nicht durchlaufene Stellung `0` zu erfinden.
- Motorlauf, Verschluss, Besetztzustand oder Markierung ändern sich ohne Stellungsänderung: keine Action 6.
- Editoranzeigen, Rotation und Spiegelung ändern weder Wertezuordnung noch Versandverhalten.
- Fehlender Server, volle Versandkapazität oder getrennte Clients dürfen die Weichenlogik nicht anhalten; fehlgeschlagene Aufnahme muss nach bestehenden Diagnosekonventionen erkennbar sein. Eine verlustfreie Ereignishistorie bei Ausfällen ist nicht zugesichert.
- Erneute QoS-1-Zustellung und Retain-Auslieferung sind keine neuen fachlichen Stellungsänderungen.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Jede tatsächliche Änderung der fachlichen Stellung einer Weiche der aktiven Simulation MUSS eine ausgehende Action-6-Meldung mit der erreichten Stellung auslösen. Bei funktionsfähigem Versand MUSS jede Änderung genau eine neue fachliche Meldung erzeugen; unveränderte Stellung DARF keine Änderungsausgabe auslösen. Dies gilt auch für aufeinanderfolgende Änderungen innerhalb eines gemeinsamen Verarbeitungslaufs. Abnahme: Story 1, Szenarien 1–3 und Edge Case nachgeholte Schritte.
- **FR-002**: Jede Meldung MUSS die bestehende Element-ID, `action=6` und tatsächliche Stellung als `value=-1`, `0` oder `1` im geltenden JSON-Telegrammformat enthalten. Topic MUSS `estw3/elemente/<id>/6` sein; Topic-ID und Nutzlast-ID MÜSSEN übereinstimmen. Andere Werte oder Zielstellungen DÜRFEN nicht als Iststellung gemeldet werden. Abnahme: Stellungsfolgen und Story 2, Szenario 4.
- **FR-003**: Die Meldung MUSS unabhängig von der Ursache erfolgen: lokale Umstellung, bestehende Fahrstraßenanforderung, Auffahren und Reset eingeschlossen. Wiederholte Anforderungen oder Änderungen anderer Zustände ohne Stellungswechsel DÜRFEN keine Meldung auslösen. Abnahme: Story 1, Szenario 4; Story 2, Szenarien 1–3; Edge Cases.
- **FR-004**: Der Versand MUSS auf Weichen des geöffneten Simulationsprojekts begrenzt sein. Edit und FS-Edit DÜRFEN keine Action 6 erzeugen. Bestehende Umstell-, Schutz-, Anzeige- und Datenladeregeln DÜRFEN nicht verändert werden. Abnahme: BEST-002, BEST-003, BEST-004 und BEST-006.
- **FR-005**: Je Weiche MUSS die letzte erfolgreich zur Veröffentlichung angenommene Action-6-Meldung mit Retain gespeichert und bei passendem neuen Abonnement ausgeliefert werden. Schließen der Simulation MUSS diesen Zustand verwerfen. Abnahme: Story 3 sowie getrennte Retain-Werte für zwei Weichen.
- **FR-006**: MQTT-Ausfälle oder ausgeschöpfte Versandkapazität DÜRFEN Stellungsänderungen weder verhindern noch zurücknehmen. Fehlgeschlagene Aufnahme MUSS gemäß bestehenden Diagnosekonventionen gemeldet werden; QoS-1-Wiederzustellung bleibt vom fachlichen Auslösen getrennt. Abnahme: unveränderte Umstellung bei fehlendem Server und ausgeschöpfter Kapazität; BEST-004, BEST-005.
- **FR-007**: Das Feature DARF weder eingehende Action-6-Steuerung noch weitere neue Actions freigeben. Es DARF für Weichen keine zusätzliche Anfangsausgabe und keine regelmäßige Wiederholung unveränderter Stellungen erzeugen. Abnahme: Abonnement vor erster Änderung, unveränderte Stellung über mehr als zwei bestehende Fünf-Sekunden-Signalintervalle und unveränderte Empfangsregeln.

### Key Entities *(include if feature involves data)*

- **Weiche**: Element des aktiven Simulationsprojekts mit stabiler Element-ID und fachlicher Iststellung; Stellung ist von Zungenstellung, Motorlauf und Sollstellung zu unterscheiden.
- **Stellungsänderung**: Übergang zwischen verschiedenen Werten aus `-1`, `0`, `1`; bestimmt betroffene Weiche und erreichten Wert.
- **Stellungsmeldung**: Ausgehendes Telegramm der Action 6 für genau eine Weiche; letzte Meldung bleibt während des Simulationslaufs auf ihrem Topic gespeichert.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Bei störungsfreier Abnahme entsprechen 100 % der geprüften Stellungsänderungen genau einer neuen fachlichen Meldung mit korrekter Element-ID und erreichtem Wert. Beide Umstellrichtungen, Fahrstraßenanforderung, Auffahren und Reset sind vertreten.
- **SC-002**: Ein vollständiger Wechsel zwischen den Endlagen ist in beiden Richtungen als genau zwei neue Meldungen erkennbar: zuerst keine Endlage, anschließend erreichte Endlage; kein Übergang wird zusammengefasst oder vertauscht.
- **SC-003**: In allen geprüften Fällen mit unveränderter Stellung entstehen null neue Änderungsmeldungen, einschließlich abgewiesener Bedienung, Zwischenbewegung und unverändertem Reset.
- **SC-004**: Nach einer bereits erfolgten Meldung erhält ein erneut verbundener Empfänger bei jedem geprüften Abonnement die letzte gemeldete Stellung der richtigen Weiche, ohne einen weiteren Wechsel abzuwarten. Nach neuem Simulationsstart werden null alte Zustände ausgeliefert.
- **SC-005**: Sämtliche geprüften Schutz- und Bedienfälle ergeben dieselben tatsächlichen Weichenzustände mit und ohne verfügbaren Meldungsversand; alle betroffenen BEST-Regeln bleiben erfüllt.

## Assumptions

- „Stellung“ meint den fachlichen Laufzeitwert gemäß weiche.md, nicht Zungenstellung, gewünschte Endlage oder abweichende Editoranzeige.
- Der Auftrag gilt für tatsächliche Stellungsänderungen während einer aktiven Simulation. Die erstmalige Erzeugung einer Weiche legt nur den Vergleichsausgangswert fest. Reset einer bereits vorhandenen Weiche kann dagegen eine Änderung sein.
- Der neue Topicvertrag verwendet den für Elementmeldungen vorgesehenen Namensraum `estw3/elemente/<id>/<action>` mit Action 6. Die Implementierung von Feature 003 wird nicht vorausgesetzt.
- Retain übernimmt das bestehende Muster gespeicherter Zustandsmeldungen. Ohne vorherige Änderung existiert bewusst noch kein gespeicherter Action-6-Wert. Anfangsausgabe, periodische Weichenwiederholung und GetStatus sind außerhalb dieses Auftrags.
- Eine Meldung pro Änderung ist bei laufendem Server und verfügbarer Versandkapazität zugesichert. Bestehende Transportwiederholungen bleiben zulässig; dauerhafter Ereignisspeicher und Nachlieferung sämtlicher Änderungen während Ausfällen sind nicht Bestandteil.
- Originaldokumente bleiben unverändert. Keine neuen persistenten Daten oder Datenquellenmigrationen. Build und automatisierte Laufzeitprüfungen führt seit Benutzerfreigabe vom 2026-12-07 der Agent aus; diese Spezifikation meldet keine Implementierungsabnahme.
