# Feature Specification: Verbleibende Telegrammaktionen umsetzen

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook eingerichtet)

**Created**: 2026-12-13

**Status**: Draft

**Input**: User description: "setze laut tabelle in telegramme.md die fehlenden Kommandos (K5 bis K8 und K13), sowie die fehlenden Meldungen (??) um"

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat) und [Aktionstabelle](../../.agents/telegramme.md#aktionen) | Maßgebliche aktuelle fachliche Vorgabe | FR-001 bis FR-015; BEST-001 bis BEST-004 |
| [Kommandos und Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen) sowie [Topics und gespeicherte Signalzustände](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) | Maßgebliche aktuelle Vorgabe für Telegrammrollen, Topics und gespeicherte Zustände | FR-006 bis FR-012; BEST-001, BEST-002, BEST-005 |
| [Weiche: Verschluss](../../.agents/weiche.md#verschluss-einer-weiche), [Stellung](../../.agents/weiche.md#stellung) und [Umstellmelder](../../.agents/weiche.md#verschluss--und-umstellmelder) | Aktuelle Vorgaben zu Sperren, Motorlauf und Weichenstellung | FR-001, FR-007, FR-008; BEST-003, BEST-006 |
| [Signale: Zustandslogik](../../.agents/signale.md#zustandslogik) | Aktuelle Wertebereiche und Haltbedeutung | FR-003 bis FR-009; BEST-007 |
| [MQTT: Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) und [Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle Betriebs- und Empfangsregeln; der dokumentierte K1-Stand ist durch spätere Features erweitert | FR-010 bis FR-014; BEST-005, BEST-008 |
| [Feature 007: K5 und M105](../007-umstellsperre-awu/spec.md#functional-requirements) | Bestehende Spezifikation des bereits umgesetzten K5-/M105-Pfads | FR-001, FR-010; BEST-003 |
| [Datenstrukturen](../../.agents/datenstrukturen.md#elementtypen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md) | Aktuelle Querschnittsvorgaben | FR-002 bis FR-006; BEST-009 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) verwendet `id`, `action` und optional `value`. | Sämtliche K5-, K6-, K7-, K8-, K13- und neuen M-Telegramme entsprechen diesem Format; Topic und Nutzlast stimmen überein. |
| BEST-002 | [Aktionstabelle](../../.agents/telegramme.md#aktionen) ordnet jedem Kommando und jeder Meldung eine feste, tabellenweite eindeutige Action zu. | K5/K6/K7/K8/K13 verwenden 5/6/7/8/13 und die Meldungen M103/M104/M106/M107/M108/M109/M110/M111 ihre jeweiligen Actions. |
| BEST-003 | [K5 und M105](../../.agents/telegramme.md#aktionen) sowie Feature 007 trennen gerichtetes WUE/WUS vom tatsächlichen Umstellsperrzustand. | K5 mit `0/1` und M105 bleiben unverändert funktionsfähig; dieses Feature führt keinen zweiten K5- oder M105-Pfad ein. |
| BEST-004 | Kommandos werden nur an vorhandene Elemente der aktiven Simulation adressiert; die zulässigen Elementtypen stehen in der [Aktionstabelle](../../.agents/telegramme.md#aktionen). | K6 erreicht alle Elementtypen, K7/K8/K13 nur Signale, K5 nur Weichen; fremde Typen bleiben unverändert. |
| BEST-005 | [MQTT-Betrieb](../../.agents/MQTT.md#grenzen-und-prüfung) begrenzt Empfang, Queue, Sitzungsdauer und Protokollbetrieb. | Erweiterte Telegrammaktionen nutzen dieselbe begrenzte Übergabe, lehnen Retained-Kommandos ab und wirken nicht in Edit oder FS-Edit. |
| BEST-006 | Der [Weichenverschluss](../../.agents/weiche.md#verschluss-einer-weiche) ist ein gemeinsamer Zähler; `0` bedeutet unverschlossen und jeder Wert größer `0` verschlossen. | M104 meldet `1`, solange mindestens ein Verschluss besteht, und `0` erst bei Übergang des Zählers auf null. |
| BEST-007 | HSV `0` ist laut [Signalvorgabe](../../.agents/signale.md#hauptsignalgeschwindigkeit) die tatsächliche Haltstellung; Kennlicht und Rangierfahrt sind keine Haltbegriffe. | K13 erzeugt Halt ausschließlich durch tatsächliches `HSV=0`; K8 und K7 verwenden die vorhandenen fachlichen Signalprüfungen. |
| BEST-008 | Anonyme Kommandoabwicklung ist bereits für K1 bis K5 freigegeben und im Simulationskontext begrenzt. | K6 bis K8 und K13 erhalten nur die ausdrücklich erforderliche Freigabe; unbekannte Actions und Meldungen bleiben als Befehle ausgeschlossen. |
| BEST-009 | [Elementtypen](../../.agents/datenstrukturen.md#elementtypen), Validierung und Laden bleiben unverändert. | Es entstehen keine neuen persistenten Elementfelder, Datenquellen oder Ladeformate. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 | K5/M105 sind bereits in Feature 007 spezifiziert und umgesetzt. | K5 gehört zum angeforderten Bereich, wird aber ausschließlich als unverändert beizubehaltender vorhandener Pfad behandelt und nicht doppelt implementiert. |
| FR-002 bis FR-006 | [Aktionstabelle](../../.agents/telegramme.md#aktionen) definiert K6, K7, K8 und K13; für diese Kommandos fehlt noch die vollständige Empfangsfreigabe und Ausführung. | Die gerichteten Sperrbefehle sowie Ersatzsignal und HaGT gemäß vorhandenen fachlichen Zustandsregeln entgegennehmen und ausführen. |
| FR-007 bis FR-009 | M103, M104, M106, M109, M110 und M111 stehen in der Tabelle, werden aber noch nicht bei tatsächlichen Zustandsänderungen versendet. | Für Motorlauf, Verschluss, Befahrbarkeitssperre, Wiederholungssperre, Signalsperre und Ersatzsignal vollständige Istmeldungen ergänzen. |
| FR-007 bis FR-012 | HSV/VSV sind laut Tabelle M107/M108; bestehende Dokumentations- und Codepfade enthalten noch die älteren Zahlen 20/21 beziehungsweise widersprüchliche Beschreibungen. | Bestehende Signalwertversendung auf die verbindlichen Actions 107 und 108 ausrichten; fachlicher HSV-/VSV-Wert und Änderungsverhalten bleiben erhalten. |

### Widersprüche und offene Entscheidungen

1. `telegramme.md` ist für die Action-Nummern maßgeblich und nennt M107/M108. Im Bestand existieren noch ältere Hinweise sowie Versandkonstanten auf 20/21. Dieses Feature löst den Widerspruch zugunsten der verbindlichen Aktionstabelle; 20/21 bleiben danach keine Signal-Telegrammaktionen.
2. K5 und M105 sind im aktuellen Bestand bereits umgesetzt. Sie sind Teil des vom Benutzer genannten Bereichs, aber keine neue Implementierungsaufgabe; bestehendes Verhalten wird regressionsseitig erhalten.
3. Die Tabelle beschreibt K6 als „BEFE/BEFS“ und K7 als „SE/SS“. Dafür werden gerichtete Zielzustände `0` und `1` verwendet, keine Toggle-Semantik. Wiederholungen desselben Zielzustands sind wirkungslos.

Keine weiteren fachlichen Entscheidungen bleiben offen.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Befahrbarkeitssperre gezielt steuern (Priority: P1)

Als Bediener eines angebundenen Systems möchte ich für jedes vorhandene Element K6/BEFE oder K6/BEFS senden und den tatsächlichen Sperrzustand als M106 erhalten.

**Why this priority**: K6 betrifft alle Elementtypen und ist damit die breiteste noch fehlende Kommando- und Meldungsfähigkeit.

**Independent Test**: Eine vorhandene Weiche, ein Signal und ein Blindziel mit K6 sperren und entsperren und jeweils M106 beobachten.

**Acceptance Scenarios**:

1. **Given** ein vorhandenes Element ist ungesperrt, **When** K6 mit `value=1` verarbeitet wird, **Then** ist die Befahrbarkeitssperre gesetzt und es entsteht genau eine M106 mit `value=1`.
2. **Given** das Element ist gesperrt, **When** K6 mit `value=0` verarbeitet wird, **Then** ist die Sperre entfernt und es entsteht genau eine M106 mit `value=0`.
3. **Given** das gewünschte Sperrziel ist bereits erreicht, **When** dasselbe K6 erneut eingeht, **Then** ändert sich kein Zustand und es entsteht keine zusätzliche M106.
4. **Given** die Ziel-ID ist unbekannt oder gehört nicht zur aktiven Simulation, **When** K6 eingeht, **Then** bleibt jedes Element unverändert.

---

### User Story 2 - Signalkommandos K7, K8 und K13 ausführen (Priority: P1)

Als Bediener eines angebundenen Systems möchte ich Signalsperre, Ersatzsignal und Haltgriff ausschließlich mit den tabellierten gerichteten beziehungsweise parameterlosen Kommandos setzen können.

**Why this priority**: Diese drei Kommandos decken die noch fehlenden Sicherheitseingriffe an Signalen ab.

**Independent Test**: Für ein vorhandenes Signal K7/SS, K7/SE, K8 und K13 einzeln ausführen und die vorhandenen Signalbedingungen sowie Istmeldungen prüfen.

**Acceptance Scenarios**:

1. **Given** ein Signal zeigt Halt und ist nicht signalsperrt, **When** K7 mit `value=1` verarbeitet wird, **Then** wird die Signalsperre gesetzt und M110 mit `value=1` gesendet.
2. **Given** die Signalsperre ist gesetzt, **When** K7 mit `value=0` verarbeitet wird, **Then** wird sie entfernt und M110 mit `value=0` gesendet.
3. **Given** das Signal erfüllt die vorhandenen Voraussetzungen für Ersatzsignal, **When** K8 ohne `value` verarbeitet wird, **Then** ist das Ersatzsignal ein und M111 meldet `1`.
4. **Given** Signal, Ersatzsignal oder Signalgeschwindigkeit besitzen einen von der Grundstellung abweichenden Zustand, **When** K13 ohne `value` verarbeitet wird, **Then** ist das Signal tatsächlich auf Halt, die Ersatzsignalstellung gelöscht und die betroffenen tatsächlichen Änderungen werden gemeldet.
5. **Given** Zieltyp ist keine Signalinstanz oder ein K7-/K8-/K13-Telegramm besitzt eine falsche Parameterform, **When** es eingeht, **Then** bleibt das Signal unverändert.

---

### User Story 3 - Weichenzustände vollständig melden (Priority: P1)

Als angebundene Gegenstelle möchte ich Motorlauf, Verschluss und Umstellsperre jeder Weiche mit ihren tatsächlichen M-Werten verfolgen können.

**Why this priority**: Ohne M103 und M104 fehlen wesentliche Weichenzustände; M105 ist als vorhandene Meldung abzugleichen.

**Independent Test**: Eine Weiche normal umstellen, zum Ende fahren, verschließen, entsperren, mehrfach verschließen und wieder vollständig freigeben und die erzeugten Meldungen zählen.

**Acceptance Scenarios**:

1. **Given** der Weichenmotor steht, **When** er nach links oder rechts anläuft, **Then** wird M103 mit `value=-1` beziehungsweise `value=1` erzeugt.
2. **Given** der Motor läuft, **When** er stehen bleibt oder durch vorhandenes Auffahren gestoppt wird, **Then** wird genau eine M103 mit `value=0` erzeugt.
3. **Given** der Weichenverschlusszähler wechselt von `0` auf größer als `0`, **When** der Vorgang abgeschlossen ist, **Then** wird M104 mit `value=1` erzeugt.
4. **Given** mehrere Verschlüsse bestehen, **When** der Zähler abnimmt, aber über `0` bleibt, **Then** wird keine M104 erzeugt; erst beim Übergang auf `0` folgt M104 mit `value=0`.
5. **Given** K5 verändert die Umstellsperre, **When** der tatsächliche Zielzustand erreicht wird, **Then** bleibt M105 mit dem bisherigen `0/1`-Verhalten erhalten.

---

### User Story 4 - Signalzustände vollständig und mit richtiger Action melden (Priority: P1)

Als angebundene Gegenstelle möchte ich alle in der Tabelle definierten Signal-Istwerte mit den verbindlichen Action-Nummern beobachten können.

**Why this priority**: Panels benötigen nicht nur HSV/VSV, sondern auch die Sperr- und Ersatzsignalzustände; falsche Actions machen vorhandene Ausgaben unbrauchbar.

**Independent Test**: Signalgeschwindigkeiten, Wiederholungssperre, Signalsperre und Ersatzsignal ändern und jede tatsächliche Änderung den M103/M106/M109/M110/M111- beziehungsweise M107/M108-Verträgen zuordnen.

**Acceptance Scenarios**:

1. **Given** HSV oder VSV ändert sich tatsächlich, **When** die Meldung gesendet wird, **Then** verwendet HSV Action `107` und VSV Action `108`, jeweils auf dem eigenen Topic.
2. **Given** Wiederholungssperre, Signalsperre oder Ersatzsignal ändern sich, **When** ihr Zielzustand erreicht wird, **Then** wird M109, M110 beziehungsweise M111 mit `value=0` oder `1` erzeugt.
3. **Given** ein Zustand bleibt unverändert, **When** dasselbe Kommando erneut verarbeitet wird, **Then** entsteht für diesen Zustand keine zusätzliche Meldung.
4. **Given** ein neuer Empfänger abonniert ein Zustands-Topic während derselben Simulation, **When** der letzte Wert vorhanden ist, **Then** erhält er den gespeicherten tatsächlichen Wert.

---

### User Story 5 - Ungültige und veraltete Telegramme wirkungslos ablehnen (Priority: P1)

Als Simulationsbediener möchte ich, dass nur exakt definierte Kommandos in der laufenden Simulation wirksam werden.

**Why this priority**: Die Erweiterung darf keine weiteren Schreibrechte oder rückwirkende Bedienvorgänge eröffnen.

**Independent Test**: Falsche Actions, Elementtypen, Felder, JSON-Typen, retained Kennzeichnung und Duplikate für K6, K7, K8 und K13 senden.

**Acceptance Scenarios**:

1. **Given** ein Kommando enthält zusätzliche Felder, unpassendes oder falsch typisiertes `value` oder widersprüchliche Topic-/Nutzlastwerte, **When** es verarbeitet wird, **Then** bleibt jeder Simulationszustand unverändert und die Ablehnung ist diagnostizierbar.
2. **Given** K8 oder K13 enthält `value`, **When** es eingeht, **Then** wird es als falsch geformt abgewiesen.
3. **Given** K6 oder K7 benötigt einen Parameter, **When** `value` fehlt oder nicht `0` beziehungsweise `1` ist, **Then** wird es abgewiesen.
4. **Given** eine retained oder veraltete Kommandoinstanz wird empfangen, **When** sie bewertet wird, **Then** wirkt sie nicht in der neuen oder laufenden Simulation.
5. **Given** eine Meldungs-Action wird als eingehende Nachricht gesendet, **When** sie bewertet wird, **Then** wird sie nie als Bedienkommando ausgeführt.

### Edge Cases

- K5 bleibt gerichtet: `0` bedeutet WUE, `1` WUS. Bestehende M105-Regeln werden weder durch K6 noch durch Signalaktionen verändert.
- K6 mit `value=0` ist kein Toggle. Bereits entsperrte Elemente werden nicht erneut gesperrt.
- K7 wirkt nur auf Signale; vorhandene fachliche Signalbedingungen bleiben maßgeblich, insbesondere darf die Signalsperre nicht beliebig in einem Fahrtbegriff umgeschaltet werden.
- K8 setzt ausschließlich den Zustand „Ersatzsignal ein“. Wiederholtes K8 bei bereits eingeschaltetem Ersatzsignal erzeugt keine neue M111.
- K13 setzt ausschließlich durch den vorhandenen Haltablauf `HSV=0`, `VSV=0` und entfernt das Ersatzsignal. Andere unabhängige Sperrzustände werden nicht als Nebenwirkung geräumt.
- M103 unterscheidet Linkslauf `-1`, kein Motorlauf `0` und Rechtslauf `1`. Eine bloße Richtungsumschaltung ohne Stehen meldet den neuen tatsächlichen Motorlauf unmittelbar.
- M104 bildet den booleschen Verschlusszustand des gemeinsamen Verschlusszählers ab. Änderungen zwischen positiven Zählerwerten sind keine boolesche Zustandsänderung.
- M106 gilt für alle Elemente der Tabelle; seine Erzeugung ist unabhängig vom Elementtyp, sobald sich der Sperrzustand tatsächlich ändert.
- M109 meldet Änderungen der Wiederholungssperre, auch wenn sie nicht unmittelbar durch eines der neu freigegebenen K-Kommandos, sondern durch eine vorhandene Signallogik entstehen.
- Reset, Schließen und erneutes Öffnen der Simulation verwerfen gespeicherte Werte und ausstehende Kommandos der vorherigen Simulationssitzung.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: K5 MUSS als vorhandener gerichteter Weichenkommando- und M105-Meldepfad unverändert erhalten bleiben. Dieses Feature DARF weder einen parallelen K5-Parser noch eine abweichende Sperrsemantik einführen.
- **FR-002**: estw3 MUSS K6 für vorhandene Elemente aller in der Aktionstabelle zulässigen Elementtypen entgegennehmen. `value=0` MUSS BEFE/entsperren, `value=1` BEFS/Befahrbarkeitssperre setzen.
- **FR-003**: estw3 MUSS K7 ausschließlich für vorhandene Signale entgegennehmen. `value=0` MUSS SE/Signalsperre entfernen, `value=1` SS/Signalsperre setzen; die vorhandenen fachlichen Signalbedingungen MÜSSEN dabei gelten.
- **FR-004**: estw3 MUSS K8 ausschließlich für vorhandene Signale entgegennehmen. K8 MUSS `value` vollständig weglassen und DARF ausschließlich den vorhandenen „Ersatzsignal ein“-Ablauf anfordern.
- **FR-005**: estw3 MUSS K13 ausschließlich für vorhandene Signale entgegennehmen. K13 MUSS `value` vollständig weglassen und DARF ausschließlich den vorhandenen Halt-/HaGT-Ablauf anfordern, einschließlich Löschen des Ersatzsignals.
- **FR-006**: K5 bis K8 und K13 MÜSSEN `estw3/elemente/<id>/<action>` verwenden. K6/K7 MÜSSEN genau `id`, `action` und ganzzahliges `value` enthalten; K8/K13 genau `id` und `action`. Topic-ID und -Action MÜSSEN mit der Nutzlast übereinstimmen.
- **FR-007**: Jede tatsächliche Änderung des Motorlaufzustands einer Weiche MUSS M103 erzeugen: `-1` Linkslauf, `0` kein Motorlauf, `1` Rechtslauf.
- **FR-008**: Jede tatsächliche Änderung des booleschen Weichenverschlusszustands MUSS M104 erzeugen: `0` bei Verschlusszähler `0`, sonst `1`. M104 DARF sich bei Übergängen zwischen positiven Zählerständen nicht wiederholen.
- **FR-009**: Jede tatsächliche Änderung von Befahrbarkeitssperre, Wiederholungssperre, Signalsperre beziehungsweise Ersatzsignal MUSS M106, M109, M110 beziehungsweise M111 mit `value=0` oder `1` erzeugen.
- **FR-010**: M107 MUSS die tatsächliche Hauptsignalgeschwindigkeit und M108 die tatsächliche Vorsignalgeschwindigkeit melden. Die älteren Actions 20 und 21 DÜRFEN für neue Ausgaben nicht mehr verwendet werden.
- **FR-011**: Meldungen M103/M104/M106/M107/M108/M109/M110/M111 MÜSSEN das zum adressierten Element passende Topic unter `estw3/elemente/<id>/<action>` beziehungsweise den bereits verbindlichen Signal-Topic-Namensraum für M107/M108 verwenden.
- **FR-012**: Für unveränderte Zustände DÜRFEN keine zusätzlichen Änderungsmeldungen erzeugt werden. Der letzte tatsächliche Wert je Element und Action MUSS innerhalb der Simulationssitzung für neue Abonnenten abrufbar bleiben. Ausgenommen von der bestehenden regelmäßigen Wiederholung M107/M108 DÜRFEN die übrigen Zustandsmeldungen nicht periodisch wiederholt werden.
- **FR-013**: Der neue Kommandoumfang MUSS dieselbe anonyme, begrenzte Empfangskette wie die bereits freigegebenen K1 bis K5 verwenden. Weitere Actions erhalten dadurch keine Freigabe; Meldungs-Actions dürfen nie als Befehle ausgeführt werden.
- **FR-014**: Retained Kommandos, unbekannte oder fremde Elementtypen, falsche Topics, doppelte oder nicht passende Felder, ungültige JSON-Typen und übergroße Telegramme MÜSSEN wirkungslos und diagnostizierbar abgewiesen werden. Eine Annahmebestätigung DARF nicht als bereits ausgeführtes Kommando dargestellt werden.
- **FR-015**: Abgewiesene Kommandos DÜRFEN keine Teiländerung mehrerer Zustände erzeugen. Kommandowirkungen MÜSSEN im Kontext einer aktiven Simulationssitzung erfolgen; beim Schließen oder Wechseln der Simulation DÜRFEN keine gespeicherten Kommandos oder Meldungszustände übernommen werden.

### Key Entities *(include if feature involves data)*

- **Elementkommando**: Eingehendes JSON-Telegramm mit stabiler Element-ID, Action und abhängig von der Action optionalem gerichteten Wert.
- **Befahrbarkeitssperre**: Unabhängiger Laufzeitstatus jedes Elements; `0` entsperrt, `1` gesperrt.
- **Weichenbetriebszustände**: Motorlauf und boolescher Verschlusszustand einer Weiche; der Verschluss wird aus dem gemeinsamen, nichtnegativen Zähler abgeleitet.
- **Signalbetriebszustände**: HSV, VSV, Wiederholungssperre, Signalsperre und Ersatzsignal; nur der tatsächlich erreichte Zustand wird gemeldet.
- **Zustandsmeldung**: Ausgehendes Telegramm einer M-Action mit dem aktuellen Wert des zugehörigen Betriebszustands.
- **Simulationssitzung**: Zeitlicher Geltungsbereich für Kommandoannahme, gespeicherte Zustände und Empfangsfähigkeit.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften gültigen K6-Fälle wird nur das adressierte Element auf den gewünschten Befahrbarkeitszustand gesetzt und genau eine zugehörige M106 je tatsächlicher Änderung erzeugt.
- **SC-002**: In 100 % der geprüften K7-, K8- und K13-Fälle tritt genau derselbe Istzustand ein wie bei der entsprechenden vorhandenen lokalen Signaloperation; fremde Elementtypen und fachlich abgewiesene Anforderungen bleiben unverändert.
- **SC-003**: Alle tatsächlichen Motorlauf-, Verschluss-, Sperr- und Ersatzsignaländerungen erzeugen in 100 % der Prüfungen höchstens eine Meldung je Aktion und Zustandsübergang mit dem richtigen `0/1`- beziehungsweise `-1/0/1`-Wert.
- **SC-004**: Unveränderte Ziele, wiederholte K8, positive Zwischenstände des Verschlusszählers und idempotente K6/K7 erzeugen null zusätzliche Zustandsmeldungen.
- **SC-005**: In 100 % der geprüften Signalgeschwindigkeitsausgaben verwenden HSV Action `107` und VSV Action `108`; neue Ausgaben verwenden weder Action `20` noch `21`.
- **SC-006**: Ein neuer Abonnent erhält die letzte gespeicherte Meldung des korrekten Elements und der korrekten Action. Nach Simulationsende sind keine alten Meldungswerte oder ausstehenden Kommandos aus diesem Lauf mehr wirksam.
- **SC-007**: In 100 % der geprüften ungültigen, retained, veralteten oder typfremden Telegramme bleibt jeder betroffene Simulationszustand unverändert und die Ablehnung wird diagnostisch erkennbar.

## Assumptions

- Die Platzhalterangabe „Meldungen (??)“ bezeichnet die laut Tabelle noch fehlenden M103, M104, M106, M109, M110 und M111; zusätzlich wird der bestehende Versand von HSV/VSV auf die tabellierten Actions M107/M108 korrigiert.
- K5 und M105 sind bereits vorhanden und werden nicht erneut als neue Funktion ausgeführt, sondern als geforderter Bestand mit Regression geprüft.
- Gerichtete `0/1`-Kommandos setzen einen Zielzustand. Sie sind keine Umschaltbefehle.
- K8 und K13 besitzen keine Parameter. `value=0`, `value=null` und ein leeres `value` sind nicht gleichbedeutend mit einem fehlenden Datenelement.
- Die Initialausgabe der neuen Zustandsmeldungen erfolgt beim Aufbau der aktiven Simulation; danach werden nur tatsächliche Änderungen ausgegeben.
- Keine Änderungen an persistenten Daten, Projektdateien, Datenquellen oder lokalen Bedienkonzepten.
