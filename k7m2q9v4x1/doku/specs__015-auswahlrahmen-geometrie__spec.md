# Feature Specification: Auswahlrahmen-Geometrie

**Feature Branch**: `master` (kein Branch-Hook konfiguriert)

**Created**: 2026-12-20

**Status**: Draft

**Input**: User description: "Der Auswahlrahmen wie in der letzten Spezifikation soll horizontal nur in dem Ausmaß des Signalsymbols bzw. des Dreiecks sein (plus ein paar Pixel Abstand). Nicht so wie jetzt. Auch vertikal soll bei Signalsymbolen etwas mehr Abstand zur oberen bzw. unteren Linie des Rahmen sein. Die senkrechte Linie des Rahmen soll mit ein paar Pixeln Abstand zwischen Signalfuß und Bezeichnungstext gehen."

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [LupeForm: Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl) und [Position der Namensbeschriftungen](../../.agents/lupeform.md#position-der-namensbeschriftungen) | Aktuelle Darstellungs- und Beschriftungsvorgabe | FR-001 bis FR-006; BEST-001, BEST-002 |
| [Feature 013: Fahrstraßenauswahl optisch erkennen](../013-fahrstrassenauswahl-markierung/spec.md#user-story-2---fahrstraßenauswahl-optisch-eindeutig-erkennen-priority-p1) | Umgesetzte Vorgängerspezifikation; die Einbeziehung der Gleislinie bleibt, nur die horizontale Breite wird korrigiert | FR-001 bis FR-006; BEST-001 |
| [Feature 013: Functional Requirements](../013-fahrstrassenauswahl-markierung/spec.md#functional-requirements) | Aktuelle Regeln für Markierungsart, K1/M100, Farbe und Transformation | FR-004 bis FR-007; BEST-001, BEST-003 |
| [Signale: Signalarten](../../.agents/signale.md) | Aktuelle Symbol- und Elementartvorgaben | FR-001, FR-003; BEST-002 |
| [HL-Signalbilder](../../.agents/signalbilder-hl.md) | Aktuelle visuelle Symbolbeschreibung; dient nur der Symbolausdehnung, nicht der neuen Auswahlsemantik | FR-001, FR-003; BEST-002 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl) und [Feature 013](../013-fahrstrassenauswahl-markierung/spec.md#functional-requirements) trennen den rechteckigen Auswahlrahmen von allgemeinen Kreis-/Rollmarkierungen und von K1/M100-Semantik. | K1/M100, Auswahlgrenzen, Markierungsunabhängigkeit und Meldeverhalten bleiben unverändert; nur die Rahmengeometrie ändert sich. |
| BEST-002 | [Beschriftungsposition](../../.agents/lupeform.md#position-der-namensbeschriftungen) hält Signal-/Blindzielnamen relativ zum Symbol lesbar und am vorgesehenen freien Platz. | Der Rahmen überdeckt weder den Namen noch die Symbolsicht; alle vorhandenen Rotation-/Spiegelungsregeln bleiben erhalten. |
| BEST-003 | [Feature 013](../013-fahrstrassenauswahl-markierung/spec.md#functional-requirements) erhält vorläufigen Farbstatus, Rechteckdarstellung sowie Rotation-, Spiegelungs- und Zoomverträglichkeit. | Der Rahmen bleibt ungefüllt, vorläufig Magenta und bei allen unterstützten Orientierungen sichtbar. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001, FR-002 | Die bisherige gemeinsame Rahmengeometrie spannt fast die gesamte Elementbreite. | Der Rahmen wird horizontal auf Signalsymbol beziehungsweise Blindzieldreieck plus kleinen optischen Freiraum begrenzt, umfasst vertikal aber weiterhin den Abschnitt der Gleislinie unter dem Symbol. |
| FR-003 | Die aktuelle korrigierte Zwischenvariante liegt nur um das Signalsymbol und schließt die Gleislinie aus. | Die vertikale Höhe wird nach oben erweitert, damit Gleislinie und Signalsymbol gemeinsam eingeschlossen werden; unten bleibt zusätzlicher Abstand. |
| FR-004, FR-005 | Die linke beziehungsweise rechte senkrechte Kante des Rahmens ist bisher nicht relativ zum Signalfuß und Bezeichnungstext festgelegt. | Die dem Namen zugewandte senkrechte Linie läuft mit kleinem Abstand zwischen Signalfuß und Bezeichnungstext; sie darf weder Symbol noch Name berühren. |

### Widersprüche und offene Entscheidungen

Die ursprüngliche Korrektur formulierte versehentlich, die Gleislinie solle aus dem Rahmen herausfallen. Der mit Screenshot präzisierte Auftrag stellt klar: Die **Gleislinie bleibt eingeschlossen**, während ausschließlich die horizontale Ausdehnung symbolnah begrenzt wird. Die Vorgabe „horizontal den Gleisbereich umfassen“ bleibt damit erhalten, aber nicht die volle Elementbreite. Auswahlsemantik, Telegramme, K1/M100 und allgemeine Markierungen bleiben unverändert.

Keine fachliche Klärung bleibt offen. Der kleine optische Freiraum wird anhand der vorhandenen Lupenausdehnung so gewählt, dass Symbol und Rahmen klar getrennt bleiben, ohne eine neue fachliche Einheit festzulegen.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Auswahlrahmen eng um das Symbol erkennen (Priority: P1)

Als Simulationsbediener möchte ich bei ausgewählten Signalen und Blindzielen einen Rahmen sehen, der nur das jeweilige Zeichen mit wenig Abstand umgibt und nicht fast die gesamte Elementbreite beansprucht.

**Why this priority**: Die aktuelle breite Darstellung ist der konkrete Korrekturgrund und erschwert die visuelle Zuordnung.

**Independent Test**: Signal und Blindziel auswählen, Rahmen und Symbolgrenzen in Normal-, gedrehter und gespiegelter Ansicht vergleichen.

**Acceptance Scenarios**:

1. **Given** ein Signal ist fahrstraßenausgewählt, **When** seine Markierung dargestellt wird, **Then** überragt der Rahmen das Signalsymbol links und rechts nur um einen kleinen gleichmäßigen Freiraum.
2. **Given** ein Blindziel ist ausgewählt, **When** seine Markierung dargestellt wird, **Then** überragt der Rahmen das Dreieck links und rechts nur um einen kleinen gleichmäßigen Freiraum.
3. **Given** ein ausgewähltes Signal oder Blindziel, **When** die Rahmengröße betrachtet wird, **Then** reicht sie horizontal nicht bis zu beiden Begrenzungen der Elementzelle, schließt aber die Gleislinie im betroffenen Symbolabschnitt vertikal ein.

---

### User Story 2 - Signalrahmen und Beschriftung nicht kollidieren (Priority: P1)

Als Bediener möchte ich, dass der Signalrahmen ober- und unterhalb des Signalsymbols ausreichend Luft besitzt und zwischen Signalfuß und Elementbezeichnung verläuft.

**Why this priority**: Der Name muss unverändert lesbar bleiben und der Rahmen darf nicht am Signalfuß anliegen.

**Independent Test**: Verschiedene Signalarten und Signalbegriffe in horizontalen, gedrehten und gespiegelten Ansichten auswählen; Schnittpunkte von Symbol, Name und Rahmen prüfen.

**Acceptance Scenarios**:

1. **Given** ein ausgewähltes horizontales Signal, **When** der Rahmen dargestellt wird, **Then** liegen obere und untere horizontale Rahmenlinie mit sichtbar größerem Abstand über beziehungsweise unter dem Signalsymbol.
2. **Given** ein ausgewähltes Signal mit sichtbarem Bezeichnungstext, **When** die namenseitige senkrechte Rahmenlinie dargestellt wird, **Then** verläuft sie mit kleinem Abstand im freien Zwischenraum zwischen Signalfuß und Bezeichnungstext.
3. **Given** Rotation oder Spiegelung ändert die Symbol- und Namenseite, **When** das ausgewählte Signal neu dargestellt wird, **Then** bleibt die Bezugslinie im entsprechenden Zwischenraum und berührt weder Fuß noch Text.
4. **Given** ein Signalbegriff ändert sichtbare Teilflächen des Symbols, **When** der Begriff gewechselt wird, **Then** bleibt die Rahmengröße stabil und umschließt weiterhin das vollständige Signalsymbol mit den vorgesehenen Abständen.

---

### User Story 3 - Bestehende Auswahlfunktion erhalten (Priority: P2)

Als Bediener möchte ich, dass die geometrische Korrektur Auswahlzustand, K1/M100 und allgemeine Markierungen nicht verändert.

**Why this priority**: Die Rahmenkorrektur darf keine Fachlogik oder Telegramme unbeabsichtigt beeinflussen.

**Independent Test**: Auswahl setzen/entfernen und M100 sowie allgemeine Markierung prüfen, während nur die Darstellung verglichen wird.

**Acceptance Scenarios**:

1. **Given** K1/M100 oder lokale Auswahl ändert einen Signal- oder Blindzielzustand, **When** nur die Rahmengeometrie geändert wurde, **Then** bleiben Auswahl- und Meldungsablauf unverändert.
2. **Given** eine allgemeine Kreis- oder Rollmarkierung ist aktiv, **When** der Auswahlrahmen angezeigt wird, **Then** bleibt die allgemeine Markierung unverändert und klar unterscheidbar.

### Edge Cases

- Bei 90°- und 270°-Drehung bleiben Symbol und Rahmen als gemeinsame orientierte Darstellung erkennbar.
- Bei gespiegelt dargestellten horizontalen Signalen wird „zwischen Fuß und Name“ auf der tatsächlich dargestellten Seite bewertet.
- Sehr lange Elementnamen dürfen nicht von der Rahmenlinie überstrichen oder verdeckt werden.
- Blindziele besitzen keine Signalfuß-/Namenzwischenraumregel; für sie gelten nur enge horizontale und vollständige Symbolumschließung.
- Ungewöhnliche Signalstellungen dürfen keine dynamische Rahmenverschiebung auslösen.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Der Auswahlrahmen eines Signals MUSS horizontal nur die tatsächliche Breite des Signalsymbols plus einen kleinen, beidseitig konsistenten Sichtfreiraum umfassen.
- **FR-002**: Der Auswahlrahmen eines Blindziels MUSS horizontal nur die tatsächliche Breite des Dreiecks plus einen kleinen, beidseitig konsistenten Sichtfreiraum umfassen.
- **FR-003**: Der Signal-Auswahlrahmen MUSS vertikal Signalsymbol und Gleislinie gemeinsam einschließen und oben sowie unten ausreichenden Freiraum besitzen.
- **FR-004**: Die dem Bezeichnungstext zugewandte senkrechte Linie eines Signalrahmens MUSS mit kleinem Abstand zwischen Signalfuß und Bezeichnungstext verlaufen.
- **FR-005**: Der Rahmen DARF Signalfuß, Signalsymbol, Blindzieldreieck oder Bezeichnungstext weder berühren noch überzeichnen.
- **FR-006**: Beim Signal MUSS der Abstand zwischen Gleislinie und paralleler Rahmenlinie mindestens so groß sein wie der Abstand zwischen Signalfuß und namenseitiger Rahmenlinie.
- **FR-007**: Der Rahmen MUSS seine relative Beziehung zum Symbol nach Rotation, Spiegelung und Zoom beibehalten und bei Berührung die Gleislinie überzeichnen, sodass seine Rahmenlinien sichtbar oben liegen.
- **FR-008**: Auswahlzustand, K1/M100, Verarbeiten-Button, allgemeine Markierungen, Farbe und ungefüllter Rechteckstil MÜSSEN unverändert bleiben.
- **FR-009**: Automatisierte CAD-/Geometrieprüfungen MÜSSEN die engen horizontalen Grenzen, das Einschließen der Gleislinie und die beiden Vergleichsabstände bei Signal und Blindziel abdecken; soweit die endgültige Lesbarkeit nicht automatisch bewertbar ist, MUSS eine wiederholbare manuelle visuelle Prüfung dokumentiert werden.

### Key Entities *(include if feature involves data)*

- **Auswahlrahmen**: Ungefüllter rechteckiger Sichtmarker eines ausgewählten Signals oder Blindziels.
- **Signalsymbol**: Sichtbarer, transformierter Signalaufbau einschließlich Fuß und relevanten Schirmteilen.
- **Blindzieldreieck**: Sichtbares Dreieck des Blindziels.
- **Bezeichnungstext**: Vorhandene Elementbezeichnung, deren Nähe zur namenseitigen Rahmenkante bewertet wird.
- **Optischer Freiraum**: Kleiner gleichmäßiger Abstand zwischen Rahmen und Symbol sowie größerer vertikaler Abstand beim Signal.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften Signalansichten liegt jede horizontale Rahmenkante höchstens im vorgesehenen kleinen Freiraum außerhalb des Signalsymbols, nicht an den Grenzen der Elementzelle, und die Gleislinie liegt innerhalb des Rahmens.
- **SC-002**: In 100 % der geprüften Blindzielansichten liegt der Rahmen eng um das Dreieck, erstreckt sich nicht über die gesamte Elementbreite und schließt die Gleislinie ein.
- **SC-003**: In manueller Prüfung wird der Rahmen in allen vier Rotationen, beiden Spiegelungszuständen und mindestens drei Zoomstufen weder abgeschnitten noch als Berührung beziehungsweise Überzeichnung von Symbol und Text wahrgenommen.
- **SC-004**: Für jedes geprüfte horizontale Signal verläuft die namenseitige senkrechte Rahmenlinie vollständig im Zwischenraum zwischen Signalfuß und Bezeichnungstext und der Gleislinienabstand ist mindestens ebenso groß wie dieser Fußabstand.
- **SC-005**: Alle bestehenden Auswahl-, M100-, K1- und allgemeinen Markierungsregressionen bleiben nach der Geometrieänderung bestanden.

## Assumptions

- „Ein paar Pixel“ bedeutet einen kleinen optischen Freiraum in der verwendeten Lupendarstellung; eine fachlich bedeutsame feste Einheit wird damit nicht eingeführt.
- Die bestehende, transformierbare Auswahlrahmenfarbe und Linienart bleiben unverändert.
- Die Geometrie kann getrennt für Signal und Blindziel festgelegt werden, weil deren Symbolausdehnung verschieden ist.
- Der Rahmen bleibt vom Zustand der Signallichter unabhängig; er umschließt die vollständige symbolische Breite und Höhe, nicht nur aktuell leuchtende Teilflächen.
- Manuelle visuelle Prüfung ist erforderlich, weil reine Primitive-Maße allein die gewünschte Abstandslesbarkeit nicht vollständig belegen.
