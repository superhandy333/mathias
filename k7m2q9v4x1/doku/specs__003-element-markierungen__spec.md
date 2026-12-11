# Feature Specification: Elementmarkierungen per MQTT

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook konfiguriert)

**Created**: 2026-12-06

**Status**: Draft – fachliche Entscheidungen geklärt, bereit zur Planung

**Ursprünglicher Auftrag**: „Setze die Actions 1 und 2 bei allen Elementen um. Action 1 ist ein Kommando, das estw3 empfängt und im Simulationsmodus am Element umsetzt. Action 2 ist eine Meldung des Markierungszustands.“

**Aktuelle Geltungsbereichsentscheidung**: Action 1 und Action 2 gelten ausschließlich für Signale und Blindziele der aktiven Simulation. Maßgeblich sind `ElementTypId::Signal` und `ElementTypId::Blindziel`.

## Clarifications

### Session 2026-12-06

- Q: Wie sollen MQTT-Markierungen mit der bisherigen Fahrstraßenauswahl zusammenwirken? → A: Q1 A: unabhängig; MQTT-Markierungen sind ein eigener Zustand und ändern die lokale Fahrstraßenauswahl nicht.
- Q: Wie wird „Action 2, Parameter 2: Markierung negieren“ behandelt? → A: Q2 B: Negieren entfällt; Action 1 und Action 2 unterstützen ausschließlich Parameter 0 und 1.
- Q: Welche Clients dürfen Markierungskommandos senden? → A: Q3 B: alle bisher anonym verbundenen Clients; die auf Action 1 begrenzte Ausnahme von MQTT.md ist ausdrücklich zu dokumentieren.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegramme: Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../.agents/telegramme.md#aktionen) und [Kommandos und Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen) | Aktuelle fachliche Vorgabe; Empfangsrolle für Action 1 und Melderolle für Action 2 durch aktuellen Benutzerauftrag konkretisiert | FR-001 bis FR-008 |
| [Telegramme: Signal-Topics](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) | Aktuelle Vorgabe für bestehenden Signalversand | BEST-001; Muster für neue, getrennte Element-Topics |
| [MQTT: Telegrammvertrag](../../.agents/MQTT.md#telegrammvertrag), [Netzwerkbindung](../../.agents/MQTT.md#netzwerkbindung-und-lan-betrieb), [Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) und [Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle fachliche Vorgaben; bisheriger vollständiger Ausschluss fremder PUBLISH-Nachrichten wird gezielt für Action 1 geändert | FR-007 bis FR-011; BEST-001 bis BEST-003 |
| [LupeForm: Simulation](../../.agents/lupeform.md#simulation), [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl) und [Auflöseelemente](../../.agents/lupeform.md#auflöseelemente) | Aktuelle fachliche Vorgaben; MQTT-Markierung bleibt gemäß Q1 von der lokalen Auswahl getrennt | FR-003, FR-004; BEST-002, BEST-004 |
| [Datenstrukturen: Elementtypen](../../.agents/datenstrukturen.md#elementtypen) und [Elemente](../../.agents/datenstrukturen.md#elemente), [Validierung: In Element](../../.agents/rules_isvalid_estwdata.md#in-element), [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle Querschnittsvorgaben; `structs.h` bleibt Master der Datentypen | FR-001, FR-002; BEST-005 |
| [Fahrstraße: Einschalten und Zulassungsprüfung](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung) | Aktuelle fachliche Vorgabe für zentrale Fahrstraßenprüfungen | BEST-004; Markierung ist keine selbsttätige Fahrstraßenanforderung |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Bestehender [Signalversand](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) und [MQTT-Zustellregeln](../../.agents/MQTT.md#telegrammvertrag) bleiben erhalten. | HSV/VSV werden weiter auf Actions 20/21 und ihren bisherigen Action-Topics ausgegeben; Retain, QoS 0/1 und Fünf-Sekunden-Wiederholung funktionieren weiterhin. |
| BEST-002 | [Simulationsbindung](../../.agents/lupeform.md#simulation) und [Netzwerkbindung](../../.agents/MQTT.md#netzwerkbindung-und-lan-betrieb) bleiben erhalten. | Nur eine geöffnete Simulation verarbeitet Markierungskommandos; Edit/FS-Edit bleiben ohne MQTT-Verarbeitung. Adresse, Port und Verhalten bei Bindungsfehlern bleiben erhalten. |
| BEST-003 | [Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs): Übergabe an die Simulation, Größen-/Typ-/Projektprüfung und Behandlung von Duplikaten bleiben verbindlich. | Netzwerkempfang greift nicht direkt auf Simulationsobjekte oder Darstellung zu; übervolle Aufnahme, falsche Daten oder überholte Simulationssitzungen verändern keine Elemente. |
| BEST-004 | Lokale [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl) und [Auflöseelement-Bedienung](../../.agents/lupeform.md#auflöseelemente) bleiben außerhalb ausdrücklich geklärter Änderungen erhalten. | Lokale Auswahl erlaubt weiterhin nur zwei Signale/Blindziele; ein Markierungstelegramm löst keine Fahrstraße aus und löst keine Fahrstraße auf. |
| BEST-005 | [Elementidentität](../../.agents/datenstrukturen.md#elemente), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) bleiben erhalten. | IDs werden nicht umnummeriert; nur vorhandene Signale und Blindziele der aktiven Simulation können adressiert werden. Keine Schema-/Lade-/Validierungsänderung und keine dauerhafte Speicherung der Laufzeitmarkierung. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001, FR-007, FR-009 | [MQTT-Empfang](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) lehnt bisher fremdes PUBLISH vollständig ab. | Für Action 1 einen begrenzten Empfangspfad schaffen, da der Benutzer Markierungskommandos ausdrücklich beauftragt. Andere Kommandos bleiben ausgeschlossen. |
| FR-003, FR-004 | [Lokale Auswahl](../../.agents/lupeform.md#fahrstraßenauswahl) markiert ausschließlich zwei Signale/Blindziele. | MQTT-Markierung gilt für Signale und Blindziele als eigener sichtbarer Zustand; die lokale Auswahl bleibt unverändert und darf diesen Zustand nicht überschreiben. |
| FR-005, FR-006 | [Telegrammtabelle](../../.agents/telegramme.md#aktionen) benennt Action 2, vorhandener Versand umfasst bisher Signalgeschwindigkeiten. | Markierungszustände der Signale und Blindziele als eigene Action-2-Meldungen ausgeben. |
| FR-002 | Die bisherige Tabelle führte „Markierung negieren“ unter Action 2, Parameter 2. | Nach Q2 entfällt Negieren vollständig; der Tabelleneintrag wird entfernt, Parameter 2 bei beiden Actions abgewiesen. |
| FR-008, FR-009 | [Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) fordert Authentifizierung und gesonderte Berechtigungen. | Nach Q3 dürfen alle bestehenden anonymen Clients ausschließlich die hier definierten Action-1-Kommandos senden. Dafür werden keine Anmeldung und keine zusätzliche Clientfreigabe eingeführt; andere Actions bleiben ausgeschlossen. |

### Widersprüche und offene Entscheidungen

1. **Q1 geklärt**: MQTT-Markierung und lokale Fahrstraßenauswahl sind unabhängig. Action 1 steuert ausschließlich die eigene MQTT-Markierung; Action 2 meldet ausschließlich diesen Zustand. Lokale Auswahländerung, Abbrechen und Verarbeiten dürfen MQTT-Markierungen nicht überschreiben. MQTT-Kommandos dürfen weder Auswahl noch Verarbeiten-Button verändern. Beide Zustände müssen in der Darstellung getrennt erkennbar bleiben.
2. **Q2 geklärt**: Negieren entfällt vollständig. Für Action 1 sind nur 0 (entfernen) und 1 (setzen) zulässig; Action 2 meldet nur 0 oder 1. Parameter 2 ist bei beiden Actions unzulässig; ein eingehendes Action-2-Telegramm wird nicht ausgeführt.
3. **Q3 geklärt**: Alle bisher anonym verbundenen Clients dürfen gültige Action-1-Kommandos auf dem festgelegten Kommandotopic senden. Ausschließlich dafür entfällt die bisherige Forderung nach Authentifizierung und gesonderter Sendeberechtigung. Größen-/Typ-/Projektprüfung, Threadtrennung, Ressourcenbegrenzung und Ablehnung anderer Actions bleiben bestehen.

Keine offene fachliche Entscheidung verbleibt. Die bisherigen Einschränkungen werden durch die ausdrücklich beantworteten Benutzerentscheidungen im oben beschriebenen Umfang geändert.

Istzustand: `LupeElement::SetMarked` in `lupe/lupeelement.cpp` steuert einen Markierungskreis und unterdrückt gleiche Werte. `LupeForm::toggleSimulationSelection` schreibt derzeit die Markierung aller Lupenelemente aus der begrenzten Auswahl neu; `clearSimulationSelection` entfernt über `demarkLupeElemente` alle Markierungen. Für die beschlossene Unabhängigkeit sind die Zustände und ihre Darstellung zu trennen, damit lokale Auswahländerungen keine MQTT-Markierung überschreiben. Der Broker besitzt noch keinen Kommandopfad. Diese Stellen beschreiben den Istzustand, keine stillschweigende Erweiterung des Solls.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Element per Kommando markieren (Priority: P1)

Als Bediener eines angebundenen Programms möchte ich jedes vorhandene Signal und Blindziel der aktiven Simulation gezielt markieren oder dessen Markierung entfernen können.

**Why this priority**: Action 1 ist der ausdrücklich beauftragte neue Empfangsfall.

**Independent Test**: Für ein Signal und ein Blindziel Kommandos mit value 1 und 0 senden und die tatsächliche Markierung prüfen. Für Gleis, Weiche und Auflöseelement die Ablehnung der Kommandos und das Ausbleiben von Action 2 prüfen.

**Acceptance Scenarios**:

1. **Given** ein vorhandenes per MQTT unmarkiertes Element und ein anonym verbundener Client, **When** ein gültiges Action-1-Kommando mit value 1 verarbeitet wird, **Then** ist genau dessen MQTT-Markierung sichtbar gesetzt; lokale Auswahl und andere Elemente bleiben unverändert.
2. **Given** ein per MQTT markiertes Element, **When** Action 1 mit value 0 verarbeitet wird, **Then** ist dessen MQTT-Markierung entfernt. Eine zugleich vorhandene lokale Auswahlmarkierung bleibt erhalten; andere Elemente bleiben unverändert.
3. **Given** der Zielzustand ist bereits erreicht, **When** dasselbe Setzen-/Entfernenkommando erneut eingeht, **Then** bleibt der Zustand stabil; es entsteht keine künstliche Änderung.
4. **Given** ungültige Daten oder ein Element außerhalb der aktiven Simulation, **When** das Kommando eingeht, **Then** wird kein Element verändert und eine begründete Ablehnung ist in der Simulation nachvollziehbar.
5. **Given** ein anonym verbundener Client ohne zusätzliche Freigabe, **When** er ein gültiges Action-1-Kommando sendet, **Then** wird es ohne zusätzliche Anmeldung oder Clientberechtigung angenommen; andere Actions erhalten dadurch keine Empfangsfreigabe.

### User Story 2 - Markierungszustände empfangen (Priority: P1)

Als angebundenes Programm möchte ich die tatsächliche Markierung jedes Signals und Blindziels aus Action-2-Meldungen nachführen können.

**Why this priority**: Der gemeldete Istzustand ist die Rückmeldung über die ausgeführte Markierung und darf nicht mit dem Kommando verwechselt werden.

**Independent Test**: Zustandsmeldungen abonnieren, Simulation initialisieren und Markierungen ändern; Meldungen mit dem jeweiligen tatsächlichen Zustand vergleichen.

**Acceptance Scenarios**:

1. **Given** eine gestartete Simulation, **When** die Anfangszustände bereitgestellt werden, **Then** ist für jedes vorhandene Signal und Blindziel eine Action-2-Meldung mit value 0 oder 1 verfügbar.
2. **Given** eine wirksame MQTT-Markierungsänderung durch ein Kommando oder Reset, **When** sie angewandt wird, **Then** wird genau eine Änderung des tatsächlich erreichten MQTT-Markierungszustands als Action 2 gemeldet.
3. **Given** bereits vorhandene Zustände, **When** ein Client neu abonniert, **Then** erhält er die letzten Markierungszustände unabhängig vom nächsten Wiederholungszyklus.
4. **Given** unveränderte Markierungen, **When** der bestehende Fünf-Sekunden-Zyklus wiederholt, **Then** werden auch diese Zustände erneut gemeldet; solche Wiederholungen sind keine zusätzlichen Zustandswechsel.
5. **Given** Action 2 wird von einem Client als eingehendes Kommando gesendet, **When** estw3 sie empfängt, **Then** löst sie keine Änderung aus.
6. **Given** ein unveränderter MQTT-Markierungszustand, **When** eine lokale Fahrstraßenauswahl gesetzt oder entfernt wird, **Then** entsteht keine Action-2-Änderungsmeldung und der gespeicherte MQTT-Zustand bleibt unverändert.

### User Story 3 - Markierung in die Simulation einordnen (Priority: P2)

Als Simulationsbediener möchte ich, dass lokale Bedienung, Reset und Simulationsende mit den Telegrammen konsistent bleiben.

**Why this priority**: Die neue Fernmarkierung darf die vorhandene Fahrstraßenbedienung nicht unbemerkt verändern.

**Independent Test**: MQTT-Markierung und lokale Auswahl unabhängig setzen/entfernen, danach Reset und Schließen/Wiederöffnen prüfen.

**Acceptance Scenarios**:

1. **Given** eine lokale Auswahl, **When** dasselbe oder ein anderes Element per MQTT markiert wird, **Then** bleiben Auswahl und Verarbeiten-Button unverändert; die eigenständige MQTT-Markierung ist sichtbar und wird als Action 2 gemeldet.
2. **Given** markierte Elemente, **When** die Simulation zurückgesetzt wird, **Then** werden die Markierungen gelöscht und tatsächliche Zustandsänderungen gemeldet.
3. **Given** angenommene, aber noch nicht verarbeitete Kommandos, **When** die Simulation endet, **Then** wirken diese Kommandos weder nach dem Schließen noch nach Öffnen einer neuen Simulation weiter.
4. **Given** Edit oder FS-Edit, **When** ein Markierungskommando eingeht, **Then** wird keine Markierung durch MQTT geändert.
5. **Given** MQTT-markierte Elemente und eine lokale Auswahl, **When** die Auswahl geändert, abgebrochen oder verarbeitet wird, **Then** bleiben MQTT-Markierungen und ihre Meldungszustände erhalten. Nur Reset oder ein passendes Action-1-Kommando entfernt die MQTT-Markierung innerhalb derselben Simulation.

### Edge Cases

- Fehlendes oder nicht ganzzahliges `value`, boolesche Werte, Zeichenketten, falsche Action, unpassende Topic-ID, unbekannte Element-ID und IDs anderer Elementtypen werden abgewiesen.
- `value = 0` ist ein gültiger Parameter und kein fehlender Wert.
- Eingehende Action-2-Meldungen werden nicht als Kommandos interpretiert; keine Rückkopplung durch erneutes Empfangen eigener Meldungen.
- Retained Kommandos werden nicht gespeichert oder ausgeführt; die Änderung eines Elements soll nur aus einem aktuellen Kommando entstehen.
- QoS-1-Duplikate dürfen dieselbe empfangene Nachricht nicht mehrfach anwenden. Wiederholte ausdrückliche Setzen-/Entfernenkommandos sind idempotent; eine Negation ist nicht zulässig. Sitzungsübergreifende Erkennung identischer Absichten ohne zusätzliche Kennung wird nicht versprochen.
- Parameter 2 wird sowohl bei Action 1 als auch bei Action 2 abgewiesen. Action 2 wird unabhängig vom Parameter nie als eingehender Befehl ausgeführt.
- Ein lokal ausgewähltes Signal kann unabhängig davon per MQTT unmarkiert sein. Action 2 meldet dann 0; die lokale Auswahlmarkierung darf nicht als MQTT-Markierungszustand gemeldet werden.
- Annahmereihenfolge bestimmt bei mehreren gültigen Kommandos für dasselbe Element die Verarbeitungsreihenfolge. Nach Simulationsende verfallen noch ausstehende Kommandos.
- Ein Action-1-Kommando an ein Auflöseelement wird abgewiesen. Seine lokale Klickbedienung richtet sich nach BEST-004.
- Ein zu langsamer Client, eine volle Empfangsaufnahme oder ein fehlerhaftes Telegramm dürfen den Zustand nicht teilweise ändern und keinen unbeschränkten Speicherverbrauch auslösen.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: estw3 MUSS Action 1 im Simulationsmodus für vorhandene Signale und Blindziele der aktiven Simulation unterstützen. Kommandos für andere Elementtypen MÜSSEN abgewiesen werden.
- **FR-002**: Kommandos MÜSSEN das vorhandene JSON-Format mit ganzzahligen `id`, `action` und `value` verwenden. Action 1 mit value 0 entfernt und mit value 1 setzt die MQTT-Markierung. Andere Parameter, insbesondere value 2, MÜSSEN abgewiesen werden. Action 2 MUSS ausschließlich den tatsächlichen MQTT-Markierungszustand als 0 oder 1 melden; Negieren entfällt vollständig.
- **FR-003**: Ein angenommenes Kommando MUSS am adressierten Element durch die Simulation verarbeitet werden und die zugehörige sichtbare Markierung aktualisieren. Netzwerkempfang DARF keine direkten Änderungen an Darstellung oder Simulationsobjekten vornehmen.
- **FR-004**: MQTT-Markierung MUSS ein von der lokalen Fahrstraßenauswahl unabhängiger, sichtbar erkennbarer Zustand sein. Kommandos DÜRFEN Auswahl und Verarbeiten-Button nicht verändern; lokale Auswahländerung, Abbrechen und Verarbeiten DÜRFEN MQTT-Markierungen nicht überschreiben. Beide Zustände MÜSSEN bei gleichzeitiger Aktivität getrennt erkennbar bleiben. Ein Markierungskommando DARF keine Fahrstraße anfordern oder auflösen.
- **FR-005**: estw3 MUSS Action 2 ausschließlich für vorhandene Signale und Blindziele als Rückmeldung ausschließlich des tatsächlich erreichten MQTT-Markierungszustands senden. Jede wirksame Änderung dieses Zustands MUSS genau eine Änderungsausgabe erzeugen; unveränderte Zustände und reine lokale Auswahländerungen erzeugen keine zusätzliche Action-2-Änderungsausgabe.
- **FR-006**: Für jedes vorhandene Signal und Blindziel MUSS ein Anfangszustand bereitgestellt, sein letzter Action-2-Zustand unabhängig mit Retain gespeichert und alle fünf Sekunden wiederholt werden. Neuabonnenten MÜSSEN den letzten gespeicherten Zustand ohne erneutes Kommando erhalten.
- **FR-007**: Als Erweiterung des bestehenden Action-Topicmusters werden Markierungskommandos auf `estw3/elemente/<id>/1` und Meldungen auf `estw3/elemente/<id>/2` übertragen. ID und Action in Topic und JSON MÜSSEN übereinstimmen. Andere eingehende Actions bleiben ausgeschlossen. Markierungsmeldungen aller Signale und Blindziele sind mit `estw3/elemente/+/2` abonnierbar; die bestehenden Signal-Topics bleiben erhalten.
- **FR-008**: Ungültige Nutzlasten, fremde Element-IDs, falsche Topics, andere eingehende Actions und retained Kommandos DÜRFEN keinen Markierungswechsel auslösen. QoS-1-Wiederholungen derselben Nachricht innerhalb derselben Verbindung DÜRFEN nicht mehrfach angewandt werden; sie sind von neuen Kommandos zu unterscheiden.
- **FR-009**: Alle bisher anonym verbundenen Clients MÜSSEN gültige Action-1-Kommandos auf dem festgelegten Kommandotopic senden dürfen. Dafür werden keine Anmeldung und keine zusätzliche Clientfreigabe verlangt. Diese auf Action 1 begrenzte Ausnahme von der bisherigen Authentifizierungs-/Berechtigungsvorgabe in MQTT.md MUSS ausdrücklich dokumentiert werden; andere eingehende Actions bleiben ausgeschlossen.
- **FR-010**: Kommandoaufnahme MUSS begrenzt sein. Fehler und Ablehnungen MÜSSEN mit Grund und, soweit auswertbar, Element-ID als Simulationsdiagnose erscheinen. Eine Transportbestätigung DARF nicht als Nachweis einer bereits ausgeführten Elementänderung dargestellt werden; die Action-2-Meldung beschreibt den Istzustand.
- **FR-011**: Reset MUSS Markierungszustände löschen und tatsächliche Änderungen melden. Simulationsende MUSS ausstehende Kommandos und gespeicherte Markierungszustände verwerfen. Ein Neustart MUSS mit neuen Anfangszuständen beginnen; Edit und FS-Edit verarbeiten keine MQTT-Markierungskommandos.
- **FR-012**: `telegramme.md`, `MQTT.md` und die Dokumentationsübersicht MÜSSEN Kommandorichtung, Melderichtung, konkrete Topic-/Parameterregeln und die gezielte Änderung gegenüber dem bislang rein lesenden Broker eindeutig beschreiben. Die jetzige Spezifikationsphase behauptet keine bereits implementierte Empfangsfunktion.

### Key Entities

- **Simulationselement**: Bereits vorhandenes Element mit stabiler ID und Typ in der aktiven Simulation; ist bei Typ Signal oder Blindziel durch ein Markierungskommando adressierbar.
- **Markierungskommando**: Eingehende Action 1 mit Ziel-ID und gewünschtem Zustand 0 oder 1; von jedem bestehenden anonym verbundenen Client sendbar.
- **Markierungszustand**: Eigenständiger boolescher MQTT-Zustand, unabhängig von der lokalen Auswahl; sichtbar am Element und als Action 2 gemeldet.
- **Zustandsmeldung**: Ausgehende Action 2 mit derselben Element-ID und erreichtem Zustand 0 oder 1; kein ausführbarer Befehl.
- **Simulationssitzung**: Lebensdauer einer geöffneten Simulation; begrenzt Gültigkeit von Kommandos, Laufzeitmarkierungen und gespeicherten Meldungen.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Setzen und Entfernen funktionieren für jedes vorhandene Signal und Blindziel. Eine Regression prüft beide Zielzustände für beide Typen sowie die Ablehnung von Action 1 und das Ausbleiben von Action 2 für Gleis, Weiche und Auflöseelement.
- **SC-002**: Jede wirksame Änderung des definierten Markierungszustands erzeugt genau eine inhaltlich passende Action-2-Änderungsmeldung. 100 % der Anfangs- und neu abonnierten Zustände entsprechen dem tatsächlichen Zustand.
- **SC-003**: Sämtliche geprüften ungültigen, unzulässigen oder retained Kommandos verursachen 0 Elementänderungen; eine wiederholte QoS-1-Zustellung derselben Nachricht verursacht keinen zweiten Wechsel.
- **SC-004**: Reset und Wiederöffnen hinterlassen 0 übernommene Markierungen oder alte ausstehende Kommandos. Reine lokale Auswahländerungen bewirken 0 MQTT-Markierungsänderungen und umgekehrt; es entsteht keine zusätzliche Fahrstraßenanforderung oder -auflösung.
- **SC-005**: Neue Clients können den letzten Zustand aller Signale und Blindziele ohne manuelle Zustandsänderung abrufen; unveränderte Zustände bleiben durch die Fünf-Sekunden-Wiederholung aktuell verfügbar.

## Assumptions

- Dieser Aufruf erzeugt die Spezifikation. Planung, Aufgabenableitung und Implementierung folgen nach Klärung; der Empfangscode wird hier noch nicht geändert.
- Die bestehende broker-/projektgebundene Identität wird verwendet. Empfangene Kommandos beziehen sich auf die aktive Simulation, nicht auf nicht geladene Projekte.
- Die Topicnamen `estw3/elemente/<id>/1` und `/2` erweitern das vorhandene Muster für typübergreifende Elemente; die bisherigen Signal-Topics bleiben kompatibel.
- Die Markierung ist Laufzeitzustand und wird nicht in Local CSV, MariaDB oder mrdb gespeichert.
- Nur Actions 1 und 2 werden umgesetzt; das Muster dient späteren Actions als Vorbild, erteilt aber keinen Auftrag zu deren Implementierung.
- Neue getrennte Fehler-/Antworttelegramme, zusätzliche Projektfelder und ein allgemeines Befehlsframework werden nicht vorausgesetzt. Diagnose und tatsächliche Zustandsmeldung bilden die hier beschriebenen Rückmeldungen.
- Die Prüfung erfolgt über gezielte Kommando-/Zustands-/Simulationsregressionen sowie manuelle Abnahme; Builds und davon abhängige Testläufe bleiben gemäß Projektvorgabe beim Benutzer.
