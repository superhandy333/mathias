# Feature Specification: Weiche per K3/K4 behandeln und M102 melden

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook eingerichtet)

**Created**: 2026-12-12

**Status**: Draft

**Input**: User description: "Kommandoempfang Weiche auffahren, K3 ohne Parameter. Meldung M102 gehört dazu. Füge K4/AWU hinzu."

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegramme: Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) und [Aktionstabelle](../../.agents/telegramme.md#aktionen) | Maßgebliche aktuelle fachliche Vorgabe | FR-001 bis FR-007; BEST-001 |
| [Telegramme: Kommandos und Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen) | Maßgebliche aktuelle Rollen- und Empfangsvorgabe | FR-001, FR-004 bis FR-006; BEST-002 |
| [Weiche: Stellung](../../.agents/weiche.md#stellung), [Verschluss](../../.agents/weiche.md#verschluss-einer-weiche), [Verschluss- und Umstellmelder](../../.agents/weiche.md#verschluss--und-umstellmelder) und [Umlaufmelder](../../.agents/weiche.md#umlaufmelder) | Aktuelle fachliche Vorgaben zum Weichenzustand und dessen Darstellung | FR-003 bis FR-008; BEST-003, BEST-005 |
| [Fahrstraße: Keine aufgefahrene Weiche](../../.agents/rangierstrasse.md#1-zulassungsprüfung) und [Zugstraße: Keine aufgefahrene Weiche](../../.agents/zugstrasse.md#1-zulassungsprüfung) | Aktuelle fachliche Folgen des Auffahrzustands | FR-008; BEST-006 |
| [MQTT: Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) und [Grenzen und Prüfung](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle Betriebs- und Empfangsregeln; dokumentierter K1-Stand ist durch Feature 005 für K2 erweitert | FR-008 bis FR-012; BEST-002, BEST-007 |
| [Feature 005: K2 und M101](../005-weichen-k2-empfangen/spec.md#functional-requirements) | Bestehende Spezifikation des gemeinsamen Elementkommandoempfangs; K2-Umfang bleibt getrennt | FR-008 bis FR-011; BEST-002 |
| [Elementtypen und Elemente](../../.agents/datenstrukturen.md#elementtypen), [Elementvalidierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Lademechanismus](../../.agents/lademechanismus_daten.md) | Aktuelle Querschnittsvorgaben | FR-001, FR-006; BEST-008 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat), [K3, K4 und M102](../../.agents/telegramme.md#aktionen) bleiben verbindlich. | K3/K4 enthalten numerisch `id` und `action=3/4`; `value` fehlt. M102 enthält `action=102` und `value=0` oder `1` für den tatsächlichen Auffahrzustand. |
| BEST-002 | K1/K2 verwenden den [bestehenden begrenzten Kommandoempfang](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) und die durch Feature 005 festgelegte anonyme Clientgruppe. | K1- und K2-Verhalten bleibt unverändert; K3/K4 erweitern die erlaubten eingehenden Actions ausschließlich um die Actions 3 und 4 für Weichen. |
| BEST-003 | [Stellung](../../.agents/weiche.md#stellung): Auffahren lässt keine Endlage bestehen und setzt die fachliche Stellung auf `0`, falls zuvor eine Endlage vorlag. | K3 aus Endlage führt zum Stellungswert `0`; die vorhandene M101-Logik meldet ausschließlich diese tatsächliche Stellungsänderung. |
| BEST-004 | [M102](../../.agents/telegramme.md#aktionen) beschreibt ausschließlich den Istzustand „Aufgefahren“; eine Meldung ist kein Bedienkommando. | Jede tatsächliche Änderung des Auffahrzustands führt zu M102 mit `0` oder `1`; eingehende M102 wird nie ausgeführt. |
| BEST-005 | [Verschluss- und Umstellmelder](../../.agents/weiche.md#verschluss--und-umstellmelder) und [Umlaufmelder](../../.agents/weiche.md#umlaufmelder) bleiben in ihrer Darstellungslogik unverändert. | Eine aufgefahrene oder durch AWU zurückgestellte Weiche wird weiterhin durch die bestehenden Weichenanzeigen dargestellt; K3/K4 verändern keine außerhalb des vorhandenen Zustandsablaufs liegende Darstellung. |
| BEST-006 | Eine aufgefahrene Weiche verhindert die Zulassung einer betroffenen [Rangierstraße](../../.agents/rangierstrasse.md#1-zulassungsprüfung) und [Zugstraße](../../.agents/zugstrasse.md#1-zulassungsprüfung). | Nach wirksamem K3 ist dieselbe bestehende Fahrstraßenablehnung wie nach lokaler AUFF-Bedienung zu beobachten. |
| BEST-007 | [MQTT-Betriebsregeln](../../.agents/MQTT.md#mqtt-ausgabe-an-signalpanel): Broker nur in der Simulation, begrenzte Aufnahme, Retain-Ablehnung und Simulationslebensdauer bleiben erhalten. | Edit/FS-Edit verarbeiten K3/K4 nicht; Kommandos aus früheren Sitzungen wirken nicht nach; volle oder fehlerhafte Aufnahme verändert keine Weiche. |
| BEST-008 | [Elementidentität](../../.agents/datenstrukturen.md#elementtypen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md) bleiben erhalten. | Nur eine vorhandene Weiche des geöffneten Projekts ist adressierbar; kein persistentes Feld, Datenformat oder Ladezeitpunkt ändert sich. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-007 | [K3/AUFF, K4/AWU und M102/Aufgefahren](../../.agents/telegramme.md#aktionen) sind definiert, aber bisher nicht als eingehende Kommandos beziehungsweise ausgehende Zustandsmeldung freigegeben. | K3 und K4 ohne Parameter empfangen, dieselben vorhandenen Auffahr- beziehungsweise Rückstellregeln auslösen und den tatsächlichen Auffahrzustand als M102 melden. |
| FR-005 bis FR-014 | [Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) lässt bislang nur den historisch dokumentierten K1-Stand zu; Feature 005 erweitert diesen bereits auf K2. | K3 und K4 als eng begrenzte Empfangsfälle derselben anonymen Kommando-Clientgruppe freigeben und M102 als dazugehörige Zustandsmeldung ergänzen. Weitere Actions bleiben ausgeschlossen. |

### Widersprüche und offene Entscheidungen

1. Die Originaldokumentation nennt die anonyme PUBLISH-Ausnahme noch ausschließlich für K1. Feature 005 erweitert sie für K2; dessen Spezifikation und die implementierte Kommandoaufnahme sind der aktuellere Teilentwurf. Für dieses Feature wird dieselbe Clientgruppe gezielt auf K3 und K4 erweitert. Andere Actions erhalten dadurch keine Freigabe.
2. M102 gehört laut Benutzerkorrektur ausdrücklich zum Feature. Sie meldet ausschließlich den tatsächlichen Auffahrzustand; eine wiederholte Ausgabe eines unveränderten Zustands ist nicht erforderlich.
3. Die lokale AUFF-Bedienung besitzt keine zusätzliche Verschluss-, Besetzt- oder Umstellsperrenprüfung. K3 soll dieses Verhalten unverändert auslösen. AWU prüft dagegen die vorhandenen Motor-, Verschluss-, Besetzt-, Umstellsperren- und Auffahrbedingungen; K4 muss diese Prüfung unverändert übernehmen.

Keine offenen fachlichen Entscheidungen verbleiben.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Weiche per K3 auffahren (Priority: P1)

Als Bediener eines angebundenen Programms möchte ich eine vorhandene Weiche mit dem parameterlosen Kommando K3 auffahren.

**Why this priority**: Der Empfang von K3 ist der unmittelbar beauftragte Funktionsumfang.

**Independent Test**: In einer aktiven Simulation ein K3-Telegramm für eine Weiche senden und den sichtbaren Auffahrzustand sowie die Stellungsänderung prüfen.

**Acceptance Scenarios**:

1. **Given** eine vorhandene Weiche steht in einer Endlage, **When** ein gültiges K3 verarbeitet wird, **Then** ist die Weiche aufgefahren und ihre fachliche Stellung ist `0`.
2. **Given** dieselbe Weiche ist bereits aufgefahren und besitzt Stellung `0`, **When** K3 erneut verarbeitet wird, **Then** bleibt sie aufgefahren und es entsteht keine zusätzliche Stellungsänderungsmeldung.
3. **Given** eine aufgefahrene Weiche wird als Fahrwegelement einer Rangier- oder Zugstraße angefordert, **When** die Zulassung geprüft wird, **Then** wird sie aus demselben bestehenden Grund wie nach lokaler AUFF-Bedienung abgewiesen.
4. **Given** der Motor läuft bei Eingang von K3, **When** K3 verarbeitet wird, **Then** gilt genau dasselbe vorhandene Auffahrverhalten wie bei lokaler AUFF-Bedienung; K3 führt keine zusätzliche oder andere Schutzprüfung ein.

### User Story 2 - Aufgefahrene Weiche per K4 zurückumstellen (Priority: P1)

Als Bediener eines angebundenen Programms möchte ich eine aufgefahrene Weiche mit dem parameterlosen Kommando K4/AWU aus dem Auffahrzustand lösen und wieder umstellen.

**Why this priority**: K4 ist die fachliche Gegenoperation zu K3 und wurde ausdrücklich in den Umfang aufgenommen.

**Independent Test**: Eine aufgefahrene Weiche mit K4 anfordern und den wirksamen AWU-Ablauf sowie die Ablehnungsfälle prüfen.

**Acceptance Scenarios**:

1. **Given** eine Weiche ist aufgefahren, Motor steht und weder Verschluss, Besetztzustand noch Umstellsperre verhindert AWU, **When** K4 verarbeitet wird, **Then** wird der Auffahrzustand aufgehoben; soweit die vorhandenen weiteren WU-Regeln zulassen, beginnt anschließend die normale Umstellung.
2. **Given** K4 wurde wirksam und die anschließende WU ist zulässig, **When** der Auffahrzustand von `1` auf `0` wechselt, **Then** wird M102 mit `value=0` erzeugt; der spätere Wechsel der Stellung von `0` auf die erreichte Endlage wird als M101 gemeldet.
3. **Given** die Weiche ist nicht aufgefahren oder Motor, Verschluss, Besetztzustand oder Umstellsperre verhindert AWU, **When** K4 verarbeitet wird, **Then** bleibt der Auffahrzustand unverändert, die Weiche wird nicht umgestellt und eine diagnostizierbare Abweisung erscheint.
4. **Given** M102 wechselt durch K4 auf `0`, **When** anschließend eine weitere K4-Anforderung eingeht, **Then** wird sie als nicht aufgefahren abgewiesen und erzeugt keine zusätzliche M102.

### User Story 3 - Ungültige K3/K4 wirkungslos ablehnen (Priority: P1)

Als Simulationsbediener möchte ich, dass K3 und K4 nur in genau der vereinbarten parameterlosen Form und nur für Weichen wirksam werden.

**Why this priority**: Der neue Schreibpfad darf weder andere Elemente noch Meldungen als Befehle behandeln.

**Independent Test**: K3 oder K4 mit `value`, falscher Action, falscher ID, fremdem Elementtyp, unbekannter ID oder retained Kennzeichnung senden.

**Acceptance Scenarios**:

1. **Given** ein K3- oder K4-Telegramm enthält ein Datenelement `value`, **When** estw3 es empfängt, **Then** wird keine Weiche verändert und die Ablehnung ist diagnostizierbar.
2. **Given** eine K3-/K4-Ziel-ID gehört nicht zu einer Weiche der aktiven Simulation, **When** es verarbeitet wird, **Then** wird kein Element aufgefahren oder zurückgestellt.
3. **Given** Topic-ID, Topic-Action oder Nutzlast-Action stimmen nicht mit K3/K4 überein, **When** das Telegramm eingeht, **Then** bleibt der Weichenzustand unverändert.
4. **Given** K3 oder K4 wird retained, in Edit/FS-Edit oder außerhalb einer aktiven Simulation gesendet, **Then** wirkt es nicht und erzeugt keine spätere Auffahraktion.

### User Story 4 - Auffahrzustand als M102 verfolgen (Priority: P1)

Als angebundenes System möchte ich den tatsächlichen Auffahrzustand jeder Weiche als M102 nachführen können.

**Why this priority**: M102 ist die verbindliche Rückmeldung, dass K3 oder eine andere vorhandene Bedienung den Zustand tatsächlich verändert hat.

**Independent Test**: Den Auffahrzustand durch lokale Bedienung, K3 und Zurücksetzen ändern und jede tatsächliche `0/1`-Änderung mit M102 vergleichen.

**Acceptance Scenarios**:

1. **Given** eine Weiche ist nicht aufgefahren, **When** K3 oder eine gleichwertige vorhandene Bedienung sie auffährt, **Then** wird genau eine M102 mit `value=1` erzeugt.
2. **Given** die Weiche ist bereits aufgefahren und K3 wird erneut verarbeitet, **Then** entstehen weder eine zusätzliche M102 noch eine zusätzliche M101.
3. **Given** eine vorhandene Bedienung oder K4/AWU hebt den Auffahrzustand auf, **When** der tatsächliche Zustand zu nicht aufgefahren wechselt, **Then** wird genau eine M102 mit `value=0` erzeugt.
4. **Given** eine M102 ist gespeichert, **When** ein Empfänger das passende Topic neu abonniert, **Then** erhält er den letzten tatsächlichen Auffahrzustand ohne erneutes K3 oder K4.

### Edge Cases

- Die K3-/K4-JSON-Objekte enthalten genau `id` und `action`; fehlendes `value` ist vorgeschrieben und kein unvollständiges Telegramm.
- Wiederholtes K3 bleibt hinsichtlich Auffahrzustand idempotent. Wiederholtes K4 nach wirksamer AWU wird wegen „nicht aufgefahren“ abgewiesen.
- Ein QoS-1-Duplikat desselben MQTT-Pakets darf die vorhandene Auffahr-/AWU-Aktion nicht mehrfach ausführen; ein neu gesendetes K3/K4 bleibt ein neues Kommando.
- Annahmereihenfolge mehrerer K3-/K4-Kommandos bleibt erhalten; Simulatorzustand und Darstellung werden erst im Kontext der aktiven Simulation verändert.
- Unbekannte oder fremde Elementtypen, ungültige JSON-Typen, zusätzliche Felder, falsche Action und retained K3/K4 verändern kein Element.
- Das Auffahren oder AWU darf keine Fahrstraße direkt anfordern oder auflösen; bestehende Zulässungsregeln reagieren erst auf den neuen Weichenzustand.
- Nach Simulationsende oder Reset dürfen ausstehende K3-/K4-Kommandos nicht nachwirken.
- K4 darf nur eine aufgefahrene Weiche behandeln und verwendet dieselben vorhandenen AWU-Ablehnungsbedingungen wie lokale Bedienung.
- M102 meldet nur tatsächliche Zustandsänderungen; K3 ist nicht selbst die Meldung und eine unveränderte Auffahrung erzeugt keinen neuen Wert.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: estw3 MUSS im Simulationsmodus K3 und K4 für vorhandene Weichen des aktiven Projekts entgegennehmen. Unbekannte IDs, andere Elementtypen und Elemente außerhalb der Simulation MÜSSEN wirkungslos abgewiesen werden.
- **FR-002**: K3/K4 MÜSSEN das bestehende JSON-Format verwenden und ganzzahlige `id` sowie `action=3` beziehungsweise `action=4` enthalten. Das Datenelement `value` DARF bei beiden Kommandos nicht vorhanden sein. Zusätzliche Felder, fehlende Pflichtfelder und nicht ganzzahlige Werte MÜSSEN abgewiesen werden.
- **FR-003**: Ein gültiges K3 MUSS dieselbe Auffahroperation auslösen wie die vorhandene lokale AUFF-Bedienung. Es DARF keine abweichenden zusätzlichen Sperr-, Verschluss-, Besetzt- oder Motorregeln einführen.
- **FR-004**: K3 MUSS den Weichenzustand tatsächlich auf aufgefahren setzen. Lag die Weiche zuvor in einer Endlage, MUSS die Stellung dadurch `0` werden und gemäß bestehender M101-Regel gemeldet werden. Bereits vorhandene Stellung `0` DARF keine zusätzliche M101 auslösen.
- **FR-005**: Ein gültiges K4 MUSS dieselbe AWU-Operation wie die vorhandene lokale Bedienung auslösen. AWU DARF nur bei aufgefahrener Weiche und ohne laufenden Motor, Verschluss, Besetztzustand oder Umstellsperre angenommen werden; die vorhandenen weiteren Umstellregeln bleiben maßgeblich.
- **FR-006**: Jede tatsächliche Änderung des Auffahrzustands MUSS als M102 mit demselben Element, `action=102` und `value=1` für aufgefahren beziehungsweise `value=0` für nicht aufgefahren gemeldet werden. Unveränderter Auffahrzustand DARF keine M102-Änderungsmeldung erzeugen.
- **FR-007**: K3, K4 und M102 MÜSSEN auf `estw3/elemente/<id>/3`, `/4` beziehungsweise `/102` übertragen werden. Topic-ID und Nutzlast-ID sowie Topic-Action und Nutzlast-Action MÜSSEN übereinstimmen.
- **FR-008**: K3/K4 DÜRFEN bestehende Weichenfolgen nicht verändern: aufgefahrene Weichen bleiben für betroffene Rangier- und Zugstraßen nicht zulässig, lokale AUFF/AWU-Darstellung und vorhandene Melderlogik bleiben maßgeblich.
- **FR-009**: Die anonyme Empfangsfreigabe MUSS gezielt von K1/K2 auf K1/K2/K3/K4 erweitert werden. Gültige K3/K4 dürfen alle bereits für K1/K2 zugelassenen anonymen Clients senden; andere Actions erhalten keine neue Empfangsfreigabe.
- **FR-010**: Retained K3/K4, eingehende M101/M102, falsche Topics, Topic-/Nutzlastkonflikte und weitere nicht freigegebene Actions MÜSSEN ohne Auffahr-/AWU-Wirkung abgewiesen werden. QoS-1-Duplikate derselben empfangenen Nachricht dürfen nicht mehrfach angewandt werden.
- **FR-011**: Kommandoaufnahme und Ausführung MÜSSEN die bestehende begrenzte, vom Simulationsthread getrennte Übergabe verwenden. Eine Transportbestätigung DARF nicht als bereits ausgeführtes Auffahren, AWU oder M102 dargestellt werden.
- **FR-012**: Letzte M102 MUSS je Weiche als letzter tatsächlicher Zustand verfügbar bleiben und bei neuem Abonnement geliefert werden. Simulationsende MUSS gespeicherte M102 und ausstehende K3-/K4-Kommandos verwerfen. Eine regelmäßige Wiederholung unveränderter Auffahrzustände DARF nicht erzeugt werden.
- **FR-013**: Fehler, ungültige Zieltypen und abgewiesene K3/K4 MÜSSEN mit Grund und, soweit auswertbar, Element-ID diagnostizierbar sein, ohne unbegrenzten Speicherbedarf oder Änderung anderer Elemente.
- **FR-014**: Dieses Feature DARF weitere Weichenkommandos ab K5 nicht freigeben. Eingehende M101/M102 DARF niemals als Befehl ausgeführt werden.

### Key Entities *(include if feature involves data)*

- **Weiche**: Element des aktiven Simulationsprojekts mit stabiler ID, Auffahrzustand, fachlicher Stellung und vorhandenen Motor-/Schutzzuständen.
- **K3-Auffahrkommando**: Parameterloses eingehendes Telegramm der Action 3 mit Ziel-ID einer vorhandenen Weiche.
- **K4-AWU-Kommando**: Parameterloses eingehendes Telegramm der Action 4 mit Ziel-ID einer vorhandenen, aufgefahrenen Weiche.
- **Auffahrzustand**: Bestehender Laufzeitzustand der Weiche, der betroffene Fahrstraßenanforderungen verhindert und nach K3 aus einer Endlage die Stellung `0` bewirkt.
- **M102-Auffahrmeldung**: Ausgehende Meldung der Action 102 mit `value=1` für aufgefahren oder `value=0` für nicht aufgefahren; der Wert beschreibt ausschließlich den erreichten Istzustand.
- **Simulationssitzung**: Lebensdauer einer geöffneten Simulation; begrenzt die Gültigkeit eingehender K3-/K4-Kommandos.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften gültigen K3-/K4-Fälle erreicht dieselbe vorhandene Weiche denselben AUFF-/AWU-Ablauf wie bei lokaler Bedienung; keine andere Element-ID verändert sich.
- **SC-002**: In 100 % der geprüften K3-/K4-Fälle mit zusätzlichem `value`, falscher Action, falscher ID, retained Kennzeichnung, unbekannter ID oder fremdem Elementtyp bleibt jeder Weichen- und Fahrstraßenzustand unverändert.
- **SC-003**: In 100 % der geprüften Auffahrzustandsänderungen entsteht genau eine M102 mit korrekter Element-ID und Wert `0` oder `1`; unveränderte Zustände erzeugen null zusätzliche M102. Endlagenänderung durch K3 erzeugt ergänzend M101 mit `value=0`.
- **SC-004**: Betroffene Rangier- und Zugstraßen lehnen ihre Zulassung nach K3 aus demselben Auffahrgrund ab wie nach lokaler AUFF-Bedienung; wirksames K4 hebt diesen Auffahrgrund durch die normale AWU-Operation auf.
- **SC-005**: Ein neuer Abonnent erhält die letzte M102 der passenden Weiche. Reset verwirft ausstehende K3-/K4-Kommandos und meldet bei tatsächlichem Zustandswechsel den aktualisierten Wert. Simulationsende und Neustart übernehmen weder ausstehende Kommandos noch M102 des vorherigen Laufs. Andere eingehende Actions bleiben mit Ausnahme von K1/K2/K3/K4 ausgeschlossen.

## Assumptions

- „Ohne Parameter“ bedeutet, dass das JSON-Datenelement `value` bei K3 und K4 vollständig fehlt; `value=0`, `null` oder ein leerer Wert sind nicht gleichbedeutend.
- K3/K4 verwenden dieselben anonym verbundenen Kommandoclients und dieselbe begrenzte Empfangskette wie die bereits freigegebenen K1/K2-Kommandos.
- AUFF übernimmt bestehendes Auffahrverhalten einschließlich der vorhandenen Behandlung bei laufendem Motor; es werden keine neuen fachlichen Guards eingeführt.
- M101 ist weiterhin die vorhandene Meldung tatsächlicher Stellungsänderungen. M102 meldet separat und ausschließlich tatsächliche Änderungen des Auffahrzustands.
- M102 wird als gespeicherter letzter Zustand behandelt, aber unverändert nicht regelmäßig wiederholt. Es gibt keine Anfangsmeldung ohne bereits erfolgte Zustandsänderung.
- K4/AWU nutzt die vorhandene lokale AWU-Operation. Weitere Weichenkommandos ab K5 benötigen gesonderte Aufträge.
- Es entstehen keine neuen persistenten Daten, Datenbankfelder oder Lade-/Validierungsschritte.
