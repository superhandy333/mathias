# Untersuchung und Entwurfsentscheidungen: Fahrstraßenauswahlmarkierung

Stand 2026-12-20. Bezug: [spec.md](spec.md), [plan.md](plan.md). Die Untersuchung beschreibt den bestehenden Iststand und den beauftragten Sollentwurf; sie ersetzt keine Originalquelle.

## 1. Gemeinsamer Auswahlzustand

**Decision**: `SimulationSelection` bleibt die maßgebliche Menge der für eine Fahrstraße ausgewählten Element-IDs. Sie erhält gerichtete Operationen zum Setzen/Entfernen eines Zielzustands und liefert die tatsächlichen Übergänge. K1 und lokaler Klick verwenden diese Operationen; die UI aktualisiert nur die dazugehörigen Darstellungsrahmen und M100.

**Rationale**: Die lokale Auswahl ist bereits auf höchstens zwei Signale/Blindziele begrenzt und steuert den Verarbeiten-Button. Ein erneutes paralleles `mqttMarked`-Bool würde denselben Zustand doppelt speichern und zu widersprüchlichen Mengen führen. Die bisherige Toggle-Logik eignet sich nicht für das gerichtete K1 `0/1`.

**Alternatives considered**: K1 direkt auf `toggleSimulationSelection` abbilden ist bei `value=0/1` unbrauchbar, weil Entfernen eines gewünschten Zustands wieder setzen kann. Separate IDs in LupeElement und `SimulationSelection` würden eine dauerhafte Synchronisation erfordern und würden die Begrenzung duplizieren.

## 2. Tatsächliche Übergänge und M100

**Decision**: Eine Auswahländerung wird als Menge von IDs mit Übergang `false→true` oder `true→false` beschrieben. M100 wird pro tatsächlichem Übergang veröffentlicht. Beim bisherigen Drittauswahl-Verhalten werden die zwei entfernten IDs als `0` und die neue ID als `1` gemeldet; die Reihenfolge ist deterministisch und entspricht der angewandten Auswahloperation.

**Rationale**: M100 beschreibt den tatsächlichen Zustand pro Element. Eine neue Auswahl mit Ersetzen verändert mehr als ein Element. Nur das Endbild als Abonnentenzustand zu speichern, ohne Zwischenzustände zu melden, kann M100-Consumer mit alten Einszuständen zurücklassen.

**Alternatives considered**: Das dritte Element nur ergänzen und eine Abweisung auslösen widerspricht der vorhandenen lokalen Auswahlregel. Nur die neue ID melden ignoriert entfernte Marker. Ein Sammeltelegramm wird vom vorhandenen K1/M100-Vertrag nicht unterstützt.

## 3. Allgemeine Markierung bleibt unabhängig

**Decision**: `LupeElement::marked`/`SetMarked` und der vorhandene Kreis bleiben die allgemeine Markierung. `SimulationSelection` plus ein separater Rahmen bilden die Fahrstraßenauswahl. `demarkLupeElemente()` darf die Auswahlrahmen nicht implizit als „allgemeine Markierung“ löschen. Kontextmenüs, Editmodus und Fahrstraßen-Edit setzen ausschließlich den allgemeinen Zustand beziehungsweise ihre Rollendarstellung.

**Rationale**: Der Auftrag verlangt zwei gleichzeitig mögliche, getrennt aufhebbare Markierungen. Der Istcode verwendet den allgemeinen Kreis derzeit auch für die Simulation, daher muss diese eine Kopplung gezielt aufgelöst werden.

**Alternatives considered**: Zwei Bools logisch über ODER in einem Kreis abbilden verhindert die getrennte visuelle und Meldungssemantik. `marked` vollständig durch die Auswahlmenge ersetzen würde die Edit- und Rollendervorgänge beschädigen.

## 4. Darstellung des Fahrstraßenauswahlrahmens

**Decision**: Den vorhandenen separaten `PCadRect`-Marker in `LupeElement` fachlich als Fahrstraßenauswahlrahmen benennen. Für Signal und Blindziel eine gemeinsame, innerhalb des 100×100-Elementfelds liegende Geometrie verwenden, die den horizontalen Gleisbereich und das Symbol einschließt. Vorläufiges Kontrastattribut wird zentral als `LupeColorRouteSelection = Magenta` festgelegt; linewidth bleibt über den vorhandenen CAD-Mechanismus fest.

**Rationale**: Der Marker liegt im transformierten `cadNode` und übernimmt dadurch Rotation, Spiegelung und Ansichtsskalierung. Die Gleislinien beider zulässigen Elementtypen verlaufen auf derselben horizontalen Achse, während das Signal-/Blindzielsymbol darüber beziehungsweise daneben liegt. Ein gemeinsamer Rahmen ist einfacher zu testen und später nur über eine Farbkonstante änderbar.

**Alternatives considered**: Zwei getrennte Rahmenobjekte in `LupeSignal` und `LupeBlind` erhöhen Sonderfälle ohne zusätzlichen Fachwert. Eine Bildschirmkoordinatenlinie außerhalb des CAD-Nodes würde bei Rotation/Zoom und SVG-Export uneinheitlich. Eine Bitmap widerspricht der bestehenden CAD-Architektur.

## 5. K1-Dispatch und Elementtypen

**Decision**: Der Broker erhält weiterhin eine Menge der markierbaren IDs sowie eine Menge aller bekannten aktiven IDs. K1 an nicht markierbarer bekannter ID wird sofort als fachliche Ablehnung behandelt und nicht als ausführbares Ereignis in die UI-Queue gestellt. Signale und Blindziele bleiben ausführbare K1-Ziele.

**Rationale**: Die Typklassifikation ist Broker und UI gemeinsam bekannt; das K1-Ereignis darf jedoch keinen UI-Teil zur bloßen Typablehnung benötigen. Die bestehende Architektur trennt damit Netzwerkannahme von Simulationsobjekten und verhindert Nebenwirkungen an allen anderen Elementtypen.

**Alternatives considered**: Das falsche K1 in die UI geben und dort ablehnen verzögert die Antwort und belastet den Simulationspfad. Den Client wegen falschen Typs trennen widerspricht der vorhandenen M999-Fachablehnung für formale Telegramme.

## 6. M999 für vorhandenen falschen Typ

**Decision**: `CommandRejection` erhält statt eines statischen Fehlerwerts 1 ein zusätzliches `value`-Feld. Vorhandene unbekannte-ID-Erzeugung setzt `value=1`; K1 an einem bekannten, aber nicht markierbaren Elementtyp setzt `value=2`, `commandAction=1`. Die Antwort bleibt action 999, Topic `estw3/antworten/<id>/999`, nicht retained.

**Rationale**: Das bestehende M999-Format enthält bereits eine maschinenlesbare `value`-Bedeutung. `value=2` trennt diese fachliche Ablehnung ohne neue Action, zusätzliche Topicfamilie oder Freitext aus einer Diagnose. Der bestehende Serializer muss die beiden Werte validieren; andere Kommandofehler werden dadurch nicht pauschal in M999 umklassifiziert.

**Alternatives considered**: Einen eigenen zulässigen neuen Text in der Simulationsdiagnose ohne M999 auszugeben verhindert maschinenlesbare Antwort. Eine neue M998/M997 würde den Aktionsraum unnötig erweitern. Die vorhandene feste 1 zu verwenden macht beide Fehlergründe ununterscheidbar.

## 7. Auswahländerung aus K1

**Decision**: Beim Verarbeiten von K1 wird zunächst der Zielzustand geprüft. `value=0` entfernt eine vorhandene Auswahl; `value=0` bei nicht ausgewähltem Element ist wirkungslos. `value=1` bei vorhandener Auswahl ist wirkungslos; bei neuer Auswahl gelten die vorhandene Zwei-Element-Grenze und Drittauswahlregel. Danach werden Rahmen, Verarbeiten-Button, M100 und Simulationsdarstellung aus derselben Übergangsliste aktualisiert.

**Rationale**: K1 ist ein gerichteter Zustand und kein Toggle. Das entspricht dem bestehenden MQTT-Vertrag und verhindert eine doppelte Setzung, die die Auswahl versehentlich entfernt.

**Alternatives considered**: K1 in lokalen Klick übersetzen erzeugt beim `0`-Fall eine nicht vorhandene Negation. Ein K1-Zielzustand ohne Auswahlgrenze könnte mehr als zwei Elemente markieren und das bestehende Benutzerverhalten verändern.

## 8. Lebenszyklus und Reset

**Decision**: Anfangszustände M100=0 bleiben je Signal/Blindziel. Reset leert die Fahrstraßenauswahl, publiziert die dafür notwendigen 1→0-M100-Übergänge und entfernt nur Fahrstraßenauswahlrahmen. Simulationsende verwirft Auswahl und Brokerzustände. Allgemeine Markierungen werden weder von Reset noch von K1/M100 als Fahrstraßenauswahl verändert.

**Rationale**: Reset ist bereits ein Zustandseingriff und muss tatsächliche Auswahlzustände melden. Die Spezifikationsgrenze fordert unabhängiges Aufheben; allgemeine Editorzustände leben in anderen Modi und dürfen nicht aus dem Simulationspfad gelöscht werden.

**Alternatives considered**: Alle Marker mit `demarkLupeElemente` löschen würde die beiden Arten wieder koppeln. Auswahl persistent speichern widerspricht Bestand und bestehendem Simulationsende.

## 9. Tests

**Decision**: Bestehende Testziele erweitern statt neue Testframeworks einzuführen:

- `mqtt` prüft Parser, Broker-ID-Mengen, QoS/PUBACK/DUP, M999 value 1/2 und M100-Retain.
- `mqtt_markierung` prüft unabhängige Zustände, Rechteckgeometrie, Sichtbarkeit, Signal und Blindziel sowie Entfernen nur einer Markierungsart.
- `mrdb_fahrstrassen` beziehungsweise der bestehende Fahrstraßen-Editorpfad prüft weiterhin Kreis-/Rollenzuordnungen.
- `SimulationSelection` wird soweit nötig direkt im Markierungstest verwendet, damit Auswahlgrenze, drittes Element und Übergänge ohne vollständige Win32-UI deterministisch geprüft werden können.

**Rationale**: Die vorhandene Aufteilung zwischen MQTT-, CAD-/Lupe- und Fahrstraßen-Editorregression ist bereits zweckmäßig. Neue globale Testhooks wären unnötig.

**Alternatives considered**: Alle Fälle in `mqtt_tests` aufnehmen würde die CAD-Abhängigkeiten des Brokerziels erhöhen. Nur UI-Test ohne Modelltest lässt K1-/M999-Fehler schwer isolierbar.

## 10. Dokumentation und Verifikation

**Decision**: Die Originaldokumente werden in der Implementierungsphase aktualisiert: `telegramme.md`, `MQTT.md`, `lupeform.md`, `fahrstrasseneditmodus.md`, Dokumentationsübersicht und `AGENTS.md`. Der Prüfstand wird in `quickstart.md` nachgetragen; manuelle visuelle Abnahme bleibt separat.

**Rationale**: K1/M100 bekommen eine neue fachliche Bedeutung, die älteren Texte dürfen nicht weiterhin „unabhängige MQTT-Markierung“ behaupten. Feature 003 bleibt historischer Vorgänger, aber die neue Spezifikation dokumentiert die gewollte Abweichung.

**Alternatives considered**: Nur den neuen Feature-Vertrag dokumentieren würde widersprüchliche Originalquellen hinterlassen. Historische Feature-003-Spezifikation umzuschreiben würde den damaligen Beschluss und die Änderungsherkunft verschleiern.

## Ergebnis

Keine offenen technischen Klärungen. Alle Änderungen nutzen bestehende Auswahl-, CAD-, MQTT- und M999-Pfade. Build/Laufzeitprüfung und die visuelle Abnahme bleiben nach der Planung in der Implementierungsphase auszuführen.
