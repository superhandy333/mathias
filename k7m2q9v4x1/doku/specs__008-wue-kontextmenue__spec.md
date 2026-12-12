# Feature Specification: WUE im Weichen-Kontextmenü

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook eingerichtet)

**Created**: 2026-12-12

**Status**: Draft

**Input**: User description: "Das Kontextmenü einer Weiche im Simulationsmodul soll auch den Befehl WUE enthalten (unterhalb von WUS). Wenn WUE nicht möglich ist (zum Beispiel wenn die Weiche nicht gesperrt ist), wird der Befehl mit `<Elementname>,WUE,abgewiesen` abgewiesen. Für WUS gilt dasselbe sinngemäß."

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [LupeForm: Simulation](../../.agents/lupeform.md#simulation) | Aktuelle Bedienvorgabe für die Simulation | FR-001, FR-003; BEST-001, BEST-002 |
| [Weiche: Verschluss- und Umstellmelder](../../.agents/weiche.md#verschluss--und-umstellmelder) | Aktuelle fachliche Darstellungsvorgabe | FR-002; BEST-003 |
| [Feature 007: WUE und AWU](../007-umstellsperre-awu/spec.md#functional-requirements) | Aktuelle Feature-Spezifikation für gerichtetes WUE und Abweisungsbedingungen | FR-002, FR-004; BEST-004 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Das [Simulationsmodul](../../.agents/lupeform.md#simulation) führt die normale ESTW-Logik für die Bedienung aus. | Die neue Aktion ist ausschließlich im Simulationskontext verfügbar und verwendet den bestehenden Weichenzustand. |
| BEST-002 | Das bestehende Weichen-Kontextmenü enthält unter anderem WU, WUS, AWU sowie weitere Weichenbedienungen. | Menübezeichnungen, Funktionen und Reihenfolge bleiben erhalten, ausgenommen die Einfügung von WUE und die ausdrücklich geforderte WUS-Abweisung. |
| BEST-003 | Die [Umstellsperre](../../.agents/weiche.md#verschluss--und-umstellmelder) ist ein eigener Zustand und wird durch den bestehenden Umstellmelder sichtbar gemacht. | WUE verändert allein den Sperrzustand; eine tatsächliche Entsperrung wird in der Darstellung sichtbar. |
| BEST-004 | [Feature 007](../007-umstellsperre-awu/spec.md#functional-requirements) definiert WUE als gerichtetes Entsperren und beschreibt WUS als gerichtetes Sperren. | Die Zustandswirkung und die fachlichen Sperrbedingungen bleiben erhalten; dieses Feature ergänzt nur lokale Menüdiagnosen bei abgewiesenen Befehlen. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 | Der vorhandene Weichen-Kontextmenüpfad bietet WUS, aber keinen separaten WUE-Eintrag. | Direkt unter `WUS` wird ein eigener Eintrag `WUE` ergänzt, damit Bediener die Umstellsperre gerichtet entfernen können. |
| FR-002 bis FR-004 | WUE ist fachlich definiert, aber derzeit über den lokalen Weichen-Menüpfad nicht direkt bedienbar. | Der Eintrag führt WUE mit den bestehenden Bedingungen und Auswirkungen aus; dies ergänzt die Bedienoberfläche. WUS wird ebenfalls als gerichteter lokaler Befehl mit expliziter Abweisung behandelt. |
| FR-007, FR-008 | Wiederholte lokale Zielzustandsbefehle werden in Feature 007 nur allgemein als idempotente Zustandsänderung beschrieben. | Für die lokalen Menübefehle WUE/WUS gilt zusätzlich: Ein nicht ausführbarer Befehl wird ausdrücklich abgewiesen. Das ändert den MQTT-/K5-Vertrag nicht. |

### Widersprüche und offene Entscheidungen

Keine fachlichen Widersprüche oder offenen Entscheidungen festgestellt. `WUE` ist
gerichtetes Entsperren und damit keine weitere Umschaltoperation. Die ausdrücklich
beauftragte Position unter `WUS` ist eindeutig.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - WUE direkt im Weichenmenü auswählen (Priority: P1)

Als Bediener im Simulationsmodul möchte ich WUE direkt im Kontextmenü einer
Weiche unter WUS auswählen, damit ich eine Umstellsperre ohne MQTT-Befehl gerichtet
entfernen kann.

**Why this priority**: Dies liefert die ausdrücklich gewünschte lokale Bedienaktion
und macht den bereits vorhandenen WUE-Fachablauf zugänglich.

**Independent Test**: Das Kontextmenü einer Weiche im Simulationsmodus öffnen, die
Position des Eintrags prüfen und WUE bei einer gesperrten Weiche ausführen.

**Acceptance Scenarios**:

1. **Given** das Kontextmenü einer Weiche wird im Simulationsmodul geöffnet,
   **When** die Bedienbefehle betrachtet werden, **Then** steht `WUE` unmittelbar
   unter `WUS` und vor `AWU`.
2. **Given** eine Weiche ist gesperrt und ihr Motor steht, **When** `WUE` gewählt
   wird, **Then** wird die Umstellsperre entfernt.
3. **Given** eine Weiche ist bereits entsperrt, **When** `WUE` gewählt wird,
   **Then** bleibt die Weiche entsperrt, es entsteht keine Sperrzustandsmeldung
   und die Bedienung gibt genau `<Elementname>,WUE,abgewiesen` aus.
4. **Given** WUE ist wegen laufendem Motor nicht zulässig, **When** `WUE` gewählt
   wird, **Then** bleibt die Umstellsperre unverändert und die Bedienung gibt
   genau `<Elementname>,WUE,abgewiesen` aus.
5. **Given** eine Weiche ist entsperrt und WUS ist fachlich zulässig, **When**
   `WUS` gewählt wird, **Then** wird die Umstellsperre gesetzt.
6. **Given** eine Weiche ist bereits gesperrt oder WUS ist aus einem anderen
   fachlichen Grund nicht zulässig, **When** `WUS` gewählt wird, **Then** bleibt
   der Zustand unverändert und die Bedienung gibt genau
   `<Elementname>,WUS,abgewiesen` aus.

### User Story 2 - Bestehende Weichenbedienung beibehalten (Priority: P2)

Als Bediener möchte ich, dass alle übrigen Weichenbefehle und Modi wie bisher
funktionieren und nur der neue WUE-Eintrag ergänzt wird.

**Why this priority**: Die Änderung soll die Bedienung erweitern, ohne vorhandene
Arbeitsabläufe zu destabilisieren.

**Independent Test**: Kontextmenüs mit und ohne Weichenelement sowie WUS, WU und
AWU in der Simulation und in den übrigen Modi prüfen.

**Acceptance Scenarios**:

1. **Given** eine Weiche zeigt ihr Kontextmenü, **When** ein anderer vorhandener
   Eintrag gewählt wird, **Then** behält dieser seine bisherige Funktion.
2. **Given** das Kontextmenü eines Nicht-Weichenelements wird geöffnet,
   **When** dessen Einträge betrachtet werden, **Then** ist kein `WUE` vorhanden.
3. **Given** ein Nicht-Simulationsmodus ist aktiv, **When** die Weichenbedienung
   betrachtet wird, **Then** ändert dieses Feature die dortigen Menüs oder
   Bedienabläufe nicht.
4. **Given** ein anderer vorhandener Weichenbefehl als WUE/WUS wird ausgeführt,
   **When** sein üblicher Zustandsfall vorliegt, **Then** arbeitet er wie vor
   dieser Änderung.

### Edge Cases

- WUE wird auch bei einer aufgefahrenen oder in Stellung `0` befindlichen Weiche
  angeboten; die fachliche Zulässigkeit richtet sich nach den vorhandenen
  WUE-Regeln.
- Bei laufendem Motor wird das Erscheinen des Menüpunktes nicht unterdrückt; die
  Ausführung bleibt durch die Fachlogik abgewiesen.
- Ein bereits entsperrter Zustand wird durch wiederholtes WUE nicht verändert.
- Ein nicht ausführbarer lokaler WUE- oder WUS-Befehl wird als Abweisung ausgegeben;
  der erreichte oder fachlich unveränderte Zustand bleibt bestehen.
- `<Elementname>` ist der Name der bedienten Weiche. Die Abweisung enthält zwischen
  Elementname, Befehlsname und `abgewiesen` genau Kommas ohne zusätzliche Leerzeichen.
- WUE darf nicht in das Menü eines anderen Elementtyps gelangen.
- Die bestehende Position der Einträge `AWU` und aller nachfolgenden Befehle bleibt
  relativ zu ihren bisherigen Nachbarn erhalten.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Das Kontextmenü einer Weiche im Simulationsmodul MUSS zusätzlich den
  Befehl `WUE` enthalten; `WUE` MUSS unmittelbar unter `WUS` und vor `AWU` stehen.
- **FR-002**: Die Auswahl von `WUE` MUSS die Umstellsperre gerichtet auf entsperrt
  setzen und DARF keine Umschaltung auf gesperrt durchführen.
- **FR-003**: Der neue Befehl DARF die Reihenfolge, Bezeichnung und Funktion der
  übrigen Kontextmenüeinträge außer der ausdrücklich geänderten lokalen
  WUS-Abweisung nicht verändern.
- **FR-004**: Die Ausführung von `WUE` MUSS dieselben fachlichen Zulässigkeits-,
  Abweisungs- und Melderegeln verwenden wie WUE über bestehende Befehlswege;
  insbesondere MUSS laufender Motor eine Änderung verhindern.
- **FR-005**: Nicht-Weichenelemente DÜRFEN keinen `WUE`-Menüeintrag erhalten.
- **FR-006**: Außerhalb des Simulationsmoduls DARF diese Änderung keine zusätzliche
  Bedienhandlung oder Zustandsänderung einführen.
- **FR-007**: Wenn der lokale Befehl `WUE` die Umstellsperre nicht auf entsperrt
  ändern kann, einschließlich eines bereits entsperrten Zustands oder laufendem
  Motor, MUSS die Bedienung den Befehl abweisen und exakt
  `<Elementname>,WUE,abgewiesen` ausgeben. Der Weichenzustand MUSS unverändert bleiben.
- **FR-008**: Wenn der lokale Befehl `WUS` die Umstellsperre nicht auf gesperrt
  ändern kann, einschließlich einer bereits gesetzten Umstellsperre oder einer
  sonstigen fachlichen Ablehnungsbedingung, MUSS die Bedienung den Befehl abweisen
  und exakt `<Elementname>,WUS,abgewiesen` ausgeben. Der Weichenzustand MUSS
  unverändert bleiben.
- **FR-009**: Erfolgreiche lokale WUE-/WUS-Befehle DÜRFEN keinen Abweisungstext
  ausgeben; abgewiesene Befehle DÜRFEN keine M105 erzeugen.

### Key Entities *(include if feature involves data)*

- **Weichen-Kontextmenü**: Bedienauswahl für die angeklickte Weiche, deren Einträge
  in einer festen Reihenfolge angezeigt werden.
- **WUE-Bedienhandlung**: Gerichtete lokale Bedienhandlung zum Entfernen der
  Umstellsperre mit den bestehenden fachlichen Prüfungen.
- **Umstellsperre**: Laufzeitstatus einer Weiche, der durch WUE nur auf entsperrt
  gesetzt wird.
- **Befehlsabweisung**: Sichtbare Bedienausgabe aus `<Elementname>`, dem Befehlsnamen
  `WUE` beziehungsweise `WUS` und dem exakten Statuswort `abgewiesen`.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften Simulationen steht `WUE` bei Weichen exakt
  unmittelbar unter `WUS`.
- **SC-002**: In 100 % der zulässigen geprüften Fälle entfernt eine Auswahl von
  `WUE` eine gesetzte Umstellsperre.
- **SC-003**: In 100 % der geprüften nicht zulässigen Fälle bleibt die
  Umstellsperre nach Auswahl von `WUE` oder `WUS` unverändert und es wird genau
  einmal der jeweils vorgesehene Abweisungstext ausgegeben.
- **SC-004**: Alle vorhandenen Weichen-Kontextmenübefehle außer der neuen Einfügung
  bleiben in 100 % der Regressionen funktionsgleich.
- **SC-005**: In 100 % der geprüften Nicht-Weichenelemente erscheint kein
  `WUE`-Eintrag; außerhalb der Simulation entstehen keine zusätzlichen
  WUE-Bedienhandlungen.
- **SC-006**: Abgewiesene WUE-/WUS-Menübefehle erzeugen in 100 % der geprüften
  Fälle keine M105; erfolgreiche Befehle erzeugen keinen Abweisungstext.

## Assumptions

- Das bestehende Kontextmenü ist ausschließlich der Weichenelementtyp-spezifische
  Bedienpfad; andere Elementtypen bleiben davon getrennt.
- `WUE` und `WUS` werden nicht als Toggle bedient. Wiederholte Auswahl im bereits
  erreichten Zielzustand wird als Abweisung ausgegeben.
- Die exakte Abweisung der lokalen Menübedienung verwendet den Elementnamen als
  anzuzeigenden Kontext; MQTT-/K5-Diagnosen behalten ihre bestehenden Texte.
- Sichtbare WUE-/WUS-Abweisungen werden über den bestehenden Simulationsmeldeweg
  ausgegeben.
- Es entstehen keine neuen persistenten Datenfelder oder Datenquellen.
