# Feature Specification: Umstellsperre und AWU korrekt kombinieren

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook eingerichtet)

**Created**: 2026-12-12

**Status**: Draft

**Input**: User description: "Wenn eine Weiche bei eingelegter Umstellsperre WUS aufgefahren wird, muss es in diesem Zustand möglich sein, die Umstellsperre durch WUE wieder entfernen. Das Kommando AWU darf natürlich nur dann wirksam werden, wenn die Weiche nicht besetzt ist. Beim Auffahren während des Motorlaufs wird der Motor sofort abgeschaltet; Stellung 0 bleibt. Im aufgefahrenen Zustand bringt AWU die Weiche in die sichere Endlage rechts."

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegramme: K5, K4/AWU und M105](../../.agents/telegramme.md#aktionen) | Maßgebliche aktuelle Telegrammvorgabe | FR-001 bis FR-006; BEST-001 |
| [Telegramme: Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) und [Kommandos und Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen) | Maßgebliche MQTT-Vertragsquelle | FR-001, FR-003, FR-006; BEST-001, BEST-002 |
| [Weiche: Verschluss und Anlagensperren](../../.agents/weiche.md#verschluss-einer-weiche), [Verschluss- und Umstellmelder](../../.agents/weiche.md#verschluss--und-umstellmelder) | Aktuelle Bestandsregeln zu Sperren und Darstellung | FR-002, FR-004, FR-007; BEST-003, BEST-004 |
| [Weiche: Stellung](../../.agents/weiche.md#stellung) und [Umlaufmelder](../../.agents/weiche.md#umlaufmelder) | Aktuelle Zustands- und Anzeigevorgaben | FR-004, FR-005; BEST-005 |
| [Feature 006: K3/K4 und M102](../006-weichen-k3-auffahren/spec.md#functional-requirements) | Aktuelle Feature-Spezifikation; AWU-, Auffahr- und Melderegeln bleiben grundsätzlich erhalten, solange sie mit dem Benutzerauftrag vereinbar sind | FR-004, FR-005, FR-007 |
| [MQTT-Empfang](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) und [Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle Betriebs- und Empfangsregeln | FR-006 bis FR-010; BEST-006 |
| [Elementtypen](../../.agents/datenstrukturen.md#elementtypen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md) | Querschnittsvorgaben | FR-001, FR-009; BEST-007 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [K5](../../.agents/telegramme.md#aktionen) unterscheidet `0 = WUE` und `1 = WUS`; [M105](../../.agents/telegramme.md#aktionen) meldet den tatsächlichen Sperrzustand. | K5 verarbeitet gerichtete Zielzustände statt einer ungerichteten Umschaltung. M105 ist `0` für entsperrt und `1` für gesperrt. |
| BEST-002 | [Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) und bestehender MQTT-Empfang bleiben maßgeblich. | ID und Action stimmen zwischen Topic und Nutzlast überein; nur vorhandene Weichen der aktiven Simulation sind adressierbar. |
| BEST-003 | Die [Umstellsperre](../../.agents/weiche.md#verschluss--und-umstellmelder) ist ein eigener Zustand und wird durch den bestehenden Verschluss-/Umstellmelder sichtbar gemacht. | WUE entfernt genau die Umstellsperre; Verschluss, Auffahrzustand, Motorlauf und Besetztzustand bleiben dabei unverändert. |
| BEST-004 | Auffahren, AWU und Reset bleiben vorhandene Weichenvorgänge; M101/M102 beschreiben getrennt Stellung und Auffahrzustand. | WUE erzeugt allein keine M101- oder M102-Meldung; AWU erzeugt nur bei tatsächlichen Änderungen die jeweiligen vorhandenen Meldungen. |
| BEST-005 | [Stellung](../../.agents/weiche.md#stellung) und [Umlaufmelder](../../.agents/weiche.md#umlaufmelder) bleiben maßgeblich. | K5/WUE ändert die Stellung nicht; AWU verhält sich anschließend wie die normale vorhandene Umstellung. |
| BEST-006 | Auffahrzustand und Motorlauf sind getrennte Weichenzustände. Der Auffahrzustand allein sagt nichts über laufenden Motor aus. | Eine aufgefahrene Weiche kann und muss im Ruhezustand Motor `aus` haben; M102 meldet Auffahren und M103 später Motorlauf unabhängig. |
| BEST-007 | [MQTT-Betrieb](../../.agents/MQTT.md#grenzen-und-prüfung) begrenzt Aufnahme, Threads, Retain und Simulationslebensdauer. | K5 und M105 verwenden bestehende Queue-, Retain-, Diagnose- und Sitzungsregeln; Edit/FS-Edit verarbeiten kein K5. |
| BEST-008 | [Elementidentität](../../.agents/datenstrukturen.md#elementtypen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md) bleiben unverändert. | Keine neuen persistenten Felder, Datenquellen oder Ladewege; nur Weichen können K5 empfangen. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-003 | Der vorhandene WUS-Toggle lehnt jede Änderung ab, solange die Weiche keine Endlage besitzt oder aufgefahren ist. | WUE muss als gerichtetes Entsperren auch bei Stellung `0` und aufgefahrener Weiche zulässig sein, darf bei laufendem Motor jedoch nicht ausgeführt werden. WUS bleibt nur in seiner bisherigen zulässigen Lage einsetzbar. |
| FR-004, FR-005 | Feature 006 behandelt eine gesetzte Umstellsperre als AWU-Blocker; gleichzeitig kann die bisherige lokale WUS-Logik im Auffahrzustand nicht entsperren. | Die Umstellsperre bleibt AWU-Blocker, muss aber durch gerichtetes WUE im aufgefahrenen Zustand entfernbar sein. Besetzt wird ausdrücklich als unverzichtbarer AWU-Ablehnungsgrund festgehalten. |
| FR-006 bis FR-010 | K5/M105 sind in der Aktionstabelle definiert, aber noch nicht als Empfang beziehungsweise Meldung freigegeben. | K5 und M105 in den bestehenden anonymen Weichenkommandoempfang aufnehmen, ohne weitere Actions freizugeben. |

### Widersprüche und offene Entscheidungen

1. Feature 006 spezifizierte eine eingelegte Umstellsperre als AWU-Ablehnungsgrund. Der neue Auftrag bestätigt diese Reihenfolge: Eine aufgefahrene Weiche muss per WUE entsperrt werden können; anschließend kann AWU ausgeführt werden, sofern die übrigen Voraussetzungen erfüllt sind. Besetzt bleibt zwingender AWU-Ablehnungsgrund.
2. Der vorhandene lokale WUS-Mechanismus ist eine Umschaltung und kann bei Auffahrstellung nicht bedient werden. Für diesen Auftrag wird er fachlich in die gerichteten Befehle WUE (`entsperrt`) und WUS (`gesperrt`) getrennt. Wiederholtes WUE/WUS wird idempotent.
3. Feature 006/der vorhandene Auffahrpfad schreibt das Abschalten eines laufenden Motors beim Auffahren noch nicht ausdrücklich fest. Diese Spezifikation präzisiert den Vorgang verbindlich: Auffahren stoppt den Motor sofort; die Stellung bleibt dabei `0`. Motorlauf ist kein Nebenmerkmal des Auffahrzustands.
4. Motorlauf und Verschluss bleiben als bestehende AWU-Ablehnungsgründe erhalten. Die Umstellsperre darf vor AWU nicht als Ersatzprüfung dienen.

Keine offenen fachlichen Entscheidungen verbleiben.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - WUE an aufgefahrener Weiche (Priority: P1)

Als Bediener möchte ich eine eingelegte Umstellsperre auch dann mit WUE entfernen können, wenn die Weiche aufgefahren ist und keine Endlage besitzt.

**Why this priority**: Dies ist die ausdrücklich geforderte Korrektur gegenüber dem aktuellen WUS-/AWU-Zusammenspiel.

**Independent Test**: Eine Weiche mit eingelegter Umstellsperre auffahren, WUE ausführen und Auffahrzustand, Stellung und Besetztzustand vergleichen.

**Acceptance Scenarios**:

1. **Given** eine Weiche ist mit WUS gesperrt und in einer Endlage, **When** sie aufgefahren wird, **Then** bleibt die Umstellsperre zunächst gesetzt.
2. **Given** diese aufgefahrene Weiche mit Stellung `0` ist mit WUS gesperrt, **When** WUE verarbeitet wird, **Then** ist die Umstellsperre entfernt, während Auffahrzustand und Stellung unverändert bleiben.
3. **Given** der Motor der Weiche läuft, auch wenn sie aufgefahren ist und die Umstellsperre gesetzt ist, **When** WUE verarbeitet wird, **Then** bleibt die Umstellsperre gesetzt und eine diagnostizierbare Abweisung erfolgt.
4. **Given** die Umstellsperre ist bereits entfernt, **When** WUE erneut eingeht, **Then** bleibt die Weiche entsperrt und es entsteht keine zusätzliche M105-Meldung.
5. **Given** die Weiche ist aufgefahren, **When** WUS erneut auf Sperren verlangt wird, **Then** bleibt die Weiche gesperrt; die bereits gesetzte Sperre wird nicht versehentlich aufgehoben.
6. **Given** die Weiche befindet sich in einem laufenden Umstellvorgang, **When** sie aufgefahren wird, **Then** wird der Motor sofort abgeschaltet, der Auffahrzustand wird gesetzt und die Stellung bleibt auf `0`.
7. **Given** eine Weiche ist bereits aufgefahren und der Motor steht, **When** der Zustand geprüft wird, **Then** bleibt der Motor aus; „aufgefahren“ erzeugt keinen neuen oder fortgesetzten Motorlauf.

### User Story 2 - AWU nur bei unbesetzter Weiche (Priority: P1)

Als Bediener möchte ich eine aufgefahrene Weiche per AWU zurückstellen können, sobald die Weiche nicht besetzt und die übrigen bestehenden Bedingungen erfüllt sind.

**Why this priority**: AWU darf nur aufgefahrene, unbesetzte Weichen in die Endlage rechts bringen; eine zuvor gesetzte Umstellsperre muss durch WUE entfernt werden.

**Independent Test**: Eine aufgefahrene, unbesetzte Weiche mit und ohne WUS per AWU prüfen; denselben Fall bei besetzter Weiche wiederholen.

**Acceptance Scenarios**:

1. **Given** eine Weiche ist aufgefahren, entsperrt, unbesetzt, Motor steht und Verschluss ist `0`, **When** AWU verarbeitet wird, **Then** wird der Auffahrzustand aufgehoben und die Weiche nach Bedienung AWU in die Endlage rechts (`Stellung=1`) gebracht.
2. **Given** eine aufgefahrene, unbesetzte Weiche ist noch mit WUS gesperrt, **When** AWU verarbeitet wird, **Then** bleibt sie aufgefahren und AWU wird wegen der Umstellsperre abgewiesen, bis WUE die Sperre entfernt hat.
3. **Given** eine Weiche ist aufgefahren und besetzt, auch wenn die Umstellsperre entfernt ist, **When** AWU verarbeitet wird, **Then** bleiben Auffahrzustand, Stellung und Umstellsperre unverändert; es erfolgt eine diagnostizierbare Abweisung.
4. **Given** Motorlauf oder Verschluss verhindert die vorhandene AWU-Operation, **When** AWU verarbeitet wird, **Then** bleibt die Weiche aufgefahren und unverändert.

### User Story 3 - Umstellsperrzustand als M105 verfolgen (Priority: P2)

Als angebundenes System möchte ich ausschließlich tatsächliche Änderungen der Umstellsperre als M105 sehen.

**Why this priority**: Gerichtete WUE/WUS-Befehle und der Istzustand müssen getrennt nachvollziehbar sein.

**Independent Test**: WUE und WUS an Endlage und aufgefahrener Weiche ausführen, M105 abonnieren und Wiederholungen sowie late subscription prüfen.

**Acceptance Scenarios**:

1. **Given** die Umstellsperre ist gesetzt, **When** WUE sie entfernt, **Then** wird genau eine M105 mit `value=0` erzeugt.
2. **Given** die Umstellsperre ist entfernt, **When** WUS sie setzt, **Then** wird genau eine M105 mit `value=1` erzeugt.
3. **Given** der Zielzustand ist bereits erreicht, **When** WUE oder WUS erneut eingeht, **Then** entsteht keine zusätzliche M105.
4. **Given** eine M105 ist gespeichert, **When** ein Empfänger das Topic neu abonniert, **Then** erhält er den letzten tatsächlichen Sperrzustand; unveränderte M105 wird nicht periodisch wiederholt.

### Edge Cases

- WUE auf aufgefahrener Weiche mit Stellung `0` ist ausdrücklich zulässig und entfernt nur die Umstellsperre.
- WUE bei laufendem Motor wird abgewiesen; Auffahrzustand, Stellung und Umstellsperre bleiben unverändert.
- Ein Auffahrbefehl während laufendem Motor stoppt den Motor sofort. Die Zunge wird nicht weiterbewegt; die fachliche Stellung bleibt `0`.
- „Aufgefahren“ ist unabhängig von Motorlauf. Eine aufgefahrene Weiche im Ruhezustand besitzt Motorlauf `aus`.
- WUS auf aufgefahrener Weiche bleibt gerichtet idempotent: bei bereits gesetzter Sperre keine Umschaltung auf entsperrt.
- AWU bleibt bei besetzter Weiche abgewiesen, unabhängig von WUE/WUS. Eine gesetzte Umstellsperre blockiert AWU und muss im Auffahrzustand zuerst durch WUE entfernt werden.
- Motorlauf und Verschluss bleiben bestehende AWU-Ablehnungsgründe.
- K5 mit Wert `0` bedeutet WUE, mit Wert `1` WUS; andere Werte, fehlendes `value` oder zusätzliche Felder werden abgewiesen.
- Retained K5, fremde eingehende M105, falsche Elementtypen und Meldungen als Befehle verändern nichts.
- Eine Sperränderung erzeugt weder M101 noch M102. AWU kann anschließend M102 `0` und bei Endlagenwechsel M101 erzeugen.
- Reset, Simulationsende und neue Sitzungen übernehmen keine alten K5-Kommandos oder M105-Retainzustände.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: estw3 MUSS K5 im Simulationsmodus für vorhandene Weichen des aktiven Projekts entgegennehmen. K5 MUSS `id`, `action=5` und ganzzahliges `value` enthalten; `0` bedeutet WUE und `1` WUS. Andere Werte oder Zieltypen MÜSSEN abgewiesen werden.
- **FR-002**: WUE MUSS die Umstellsperre gerichtet auf entsperrt setzen. Dies MUSS auch gelten, wenn die Weiche aufgefahren ist oder Stellung `0` besitzt. Bei laufendem Motor MUSS WUE wirkungslos abgewiesen werden. Auffahrzustand, Stellung, Besetztzustand, Motorlauf und Verschluss DÜRFEN durch WUE nicht verändert werden.
- **FR-003**: WUS MUSS die Umstellsperre gerichtet auf gesperrt setzen. Wiederholtes WUS DARF eine bereits gesetzte Sperre nicht entfernen. WUS an einer nicht zulässigen Endlage oder während eines anderen bestehenden Sperrguards DARF weiterhin nach den vorhandenen Regeln abgewiesen werden.
- **FR-004**: AWU MUSS bei aufgefahrener, besetzter Weiche immer wirkungslos bleiben und eine Diagnose erzeugen. Besetztzustand ist ein zwingender Ablehnungsgrund unabhängig vom Wert der Umstellsperre.
- **FR-005**: AWU ist ausschließlich für eine aufgefahrene Weiche bestimmt und führt diese nach Bedienung AWU in die Endlage rechts (`Stellung=1`, Zungenstellung `-10`). Eine gesetzte Umstellsperre MUSS AWU blockieren; WUE muss sie zuvor auch im aufgefahrenen Zustand entfernen können. AWU DARF nur bei unbesetzter, entsperrter Weiche, stehendem Motor und fehlendem Verschluss fortfahren.
- **FR-006**: Jede tatsächliche Änderung der Umstellsperre MUSS als M105 mit `action=105` und `value=0` für entsperrt beziehungsweise `value=1` für gesperrt gemeldet werden. Unveränderter Sperrzustand DARF keine M105 erzeugen.
- **FR-007**: K5 MUSS auf `estw3/elemente/<id>/5` und M105 auf `estw3/elemente/<id>/105` übertragen werden. Topic-ID und Nutzlast-ID sowie Topic-Action und Nutzlast-Action MÜSSEN übereinstimmen.
- **FR-008**: Letzte M105 MUSS je Weiche als tatsächlicher Zustand verfügbar bleiben und bei neuem Abonnement geliefert werden; unveränderte M105 DARF nicht periodisch wiederholt werden. Simulationsende verwirft gespeicherte M105.
- **FR-009**: Retained K5, eingehende M105, falsche Topics, unbekannte IDs, fremde Elementtypen und andere nicht freigegebene Actions MÜSSEN ohne Sperr- oder AWU-Wirkung abgewiesen werden. QoS-1-Duplikate dürfen nicht mehrfach angewandt werden.
- **FR-010**: K5-Wirkung und AWU-Diagnose MÜSSEN im Kontext der aktiven Simulation erfolgen. Fehler oder abgewiesene Befehle DÜRFEN keinen unbegrenzten Speicherbedarf oder eine Teiländerung anderer Weichenzustände erzeugen.
- **FR-011**: Auffahren MUSS den Motorlauf sofort auf `aus` setzen, wenn der Motor beim Eintritt in den Auffahrzustand läuft. Die Weiche MUSS im Auffahrzustand Stellung `0` behalten; keine weitere Zungenbewegung DARF nach dem Auffahren stattfinden.
- **FR-012**: Der Auffahrzustand DARF nicht als laufender Motor interpretiert werden. Solange kein neuer Umstell- oder AWU-Ablauf wirksam wird, MUSS eine aufgefahrene Weiche Motorlauf `aus` behalten.

### Key Entities *(include if feature involves data)*

- **Umstellsperre**: Laufzeitstatus einer Weiche mit den Zuständen entsperrt/gesperrt; unabhängig von Auffahr-, Stellungs- und Besetztzustand.
- **K5-Sperrkommando**: Gerichtete Action 5 mit `value=0` für WUE oder `value=1` für WUS.
- **M105-Sperrmeldung**: Ausgehende Action 105 mit dem tatsächlich erreichten Sperrzustand.
- **AWU-Ablauf**: Aufheben des Auffahrzustands und gerichtete Umstellung nach Bedienung AWU in die Endlage rechts, nur bei unbesetzter Weiche und erfüllten bestehenden Betriebsbedingungen.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften aufgefahrenen Weichen mit WUS und stehendem Motor entfernt WUE die Sperre, ohne Stellung, Auffahrzustand, Besetztzustand, Motorlauf oder Verschluss zu ändern. Bei laufendem Motor bleibt die Sperre in 100 % der geprüften Fälle unverändert.
- **SC-002**: In 100 % der geprüften besetzten Weichen bleibt AWU wirkungslos, unabhängig vom WUS-/WUE-Zustand; es entsteht weder M101 noch M102.
- **SC-003**: In 100 % der geprüften unbesetzten, aufgefahrenen und durch WUE entsperrten Weichen mit sonst erfüllten Bedingungen führt AWU zur Endlage rechts (`Stellung=1`); bei gesetzter Umstellsperre bleibt AWU wirkungslos.
- **SC-004**: Jede tatsächliche Sperränderung erzeugt genau eine M105 mit korrekter Element-ID und Wert; bei unverändertem Zielzustand entstehen null zusätzliche M105.
- **SC-005**: Neue Abonnenten erhalten die letzte M105 der richtigen Weiche; nach neuem Simulationslauf werden weder alte K5-Kommandos noch M105-Retainzustände übernommen.
- **SC-006**: In 100 % der geprüften Auffahrvorgänge mit laufendem Motor wird der Motor sofort auf `aus` gesetzt und bleibt aus. Die Stellung bleibt bis zu einem späteren AWU/WU auf `0`.

## Assumptions

- WUE und WUS werden als gerichtete Zielzustände behandelt; der bisherige lokale Toggle wird für die Bedienung entsprechend auf den gewünschten Wert abgebildet.
- K5 gilt nur für vorhandene Weichen des aktiven Projekts. M105 ist eine Meldung und niemals ein eingehender Befehl.
- Motorlauf und Verschluss bleiben für AWU als bestehende Ablehnungsgründe erhalten. Die besetzte Weiche ist zusätzlich ein zwingender Ablehnungsgrund.
- Laufender Motor ist auch für WUE ein zwingender Ablehnungsgrund; WUE darf nur nach Stillstand des Motors die Umstellsperre ändern.
- Eine Weiche darf weiterhin aufgefahren und zugleich gesperrt sein. Erst WUE entfernt die Sperre ausdrücklich.
- Keine Änderungen an persistenten Daten, Datenquellen oder Projektierungsformaten.
