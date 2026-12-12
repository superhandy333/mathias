# Technische Untersuchung: K3, K4 und M102

Stand: 2026-12-12. Phase-0-Untersuchung für [spec.md](spec.md); Codebefunde beschreiben den Iststand.

## 1. Parameterlose Kommandos im gemeinsamen Parser

**Decision**: `ElementCommand.value` wird optional. Der Parser verlangt für K1/K2 weiterhin exakt drei Felder mit numerischem Wert; K3/K4 verlangen genau zwei Felder `id` und `action` und lehnen jedes vorhandene `value` ab. Die Action wird als typisierte Enum erweitert.

**Rationale**: Die Aktionstabelle unterscheidet parameterbehaftete und parameterlose Kommandos. Ein Pflicht-`value` mit künstlichem Platzhalter würde `K3 {"id":...,"action":3}` nicht widerspruchsfrei abbilden. Eine optionale interne Repräsentation bewahrt K1/K2 und verhindert stillschweigende Defaults.

**Alternatives considered**: Zwei getrennte Parser und Queues würden mehr Lebensdauer- und Overflowsichtbarkeit erzeugen. `0` als Ersatzparameter würde K3/K4 fachlich falsch akzeptieren.

## 2. K3 und K4 im Simulationsthread ausführen

**Decision**: Broker und Parser ordnen K3/K4 derselben Weichen-ID-Menge wie K2 zu. `LupeForm` löst K3 durch vorhandenes `Auffahren()` und K4 durch vorhandenes `AWU()` am über `Estw` aufgelösten Weichenobjekt aus. Keine K3/K4-Modellreferenz an den Netzwerkthread.

**Rationale**: Die lokalen Methoden sind die kanonische Fachlogik. K3/AUFF hat absichtlich keine zusätzlichen Guards; K4/AWU enthält die vorhandenen Guards und startet anschließend WU. Eine Neuimplementierung in der UI würde Verhalten verdoppeln oder abweichen.

**Alternatives considered**: K4 in `requestStellung()` zu übersetzen verliert die AWU-Vorbedingungen und die Reihenfolge „Auffahrzustand lösen, WU starten“. Eigene Broker-Flagprüfung wäre eine zweite Fachlogik.

## 3. K4-Ausführung diagnostizieren

**Decision**: Vor K4 wird `Is_Aufgefahren()` gelesen. Nach `AWU()` gilt K4 fachlich angenommen, wenn der Zustand von `true` auf `false` wechselte. Nur wenn er `true` blieb, wird eine AWU-Ablehnung diagnostiziert. Eine durch anschließende WU-Regeln ausbleibende Bewegung ist eine bestehende Folge, nicht die Rücknahme von M102 `0`.

**Rationale**: `AWU()` gibt derzeit `void` zurück. Eine öffentliche Signaturänderung ist nicht beauftragt und nicht nötig. Die Auffahrzustandsdifferenz ist die fachlich relevante Aussage.

**Alternatives considered**: `AWU()` auf `bool` ändern würde öffentliche Aufrufer und Tests berühren. Eine Vorabduplikation aller AWU-Guards in `LupeForm` würde divergieren.

## 4. M102 an der Zustandsänderung erzeugen

**Decision**: `WeicheInitData` erhält einen optionalen `onAufgefahrenChanged`-Callback. `Auffahren()`, `AWU()` und `reset()` vergleichen den Auffahrzustand vor/nach der Mutation und benachrichtigen nur bei Unterschied. `mqttweichenadapter.h` erhält einen generischen booleschen Zustandsadapter für Action 102.

**Rationale**: M102 muss auch lokale Bedienung, AWU und Reset melden. Ein Versand direkt aus K3 würde die Stellungs-/Auffahrfolge falsch an den Kommandoempfang koppeln. Der vorhandene M101-Callback ist ein etabliertes, thread-sicheres Muster.

**Alternatives considered**: UI-Polling kann Übergänge zwischen Timerzyklen verlieren. K3/K4-Verarbeitung selbst veröffentlichen würde lokale Zustandsänderungen nicht melden. Persistenter Auffahrzustand wäre doppelte Wahrheit.

## 5. AWU-Reihenfolge und M101/M102

**Decision**: Beim wirksamen AWU wird `aufgefahren=false` gesetzt und M102 `0` erzeugt; anschließend startet der vorhandene WU-Ablauf. Beim späteren Erreichen einer Endlage wird wie bisher M101 mit der tatsächlichen Stellung erzeugt. Kein kombiniertes Telegramm und keine künstliche Zwischenmeldung zusätzlich.

**Rationale**: Die Meldungen beschreiben unabhängige Zustände und werden am jeweiligen tatsächlichen Übergang erzeugt. Die Reihenfolge wird durch die Modelloperation bestimmt.

**Alternatives considered**: M102 erst nach Motorstart oder Endlage zu senden würde die tatsächliche Aufhebung verzögern. Eine kombinierte Nutzlast widerspricht dem Aktionenschema.

## 6. Retain und Wiederholung

**Decision**: M102 verwendet das bestehende Element-Topic `estw3/elemente/<id>/102` und die vorhandene Retain-Map. Der Wiederholungsfilter überspringt kanonische M101- und M102-Topics; M100 und Signal-Topics behalten ihre Fünf-Sekunden-Wiederholung.

**Rationale**: Spec fordert letzten Zustand für Neuanmeldungen ohne periodische Wiederholung. Nur die beiden Weichenzustandsmeldungen dürfen aus der bestehenden periodischen Retain-Wiederholung entfernt werden.

**Alternatives considered**: Alle Elementtopics auszuschließen würde M100 verändern. M102 ohne Retain würde SC-005 verletzen.

## Ergebnis

Alle Unbekannten sind durch Quell- und Codeprüfung aufgelöst. Keine neue Technologie, Datenmigration oder öffentliche API ist erforderlich.
