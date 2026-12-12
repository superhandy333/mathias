# Technische Untersuchung: Weichenkommando K2 empfangen

Stand: 2026-12-12. Phase-0-Untersuchung für [spec.md](spec.md); fachliche Quellen bleiben die dort verlinkten Originaldokumente. Codebefunde beschreiben den Iststand und lösen technische Entwurfsfragen.

## 1. Vorhandenen Kommandoeingang erweitern

**Decision**: Den K1-Empfang im Broker als gemeinsamen Element-Kommandoeingang verwenden. K1 und K2 erhalten separate fachliche Parser-/Validierungsregeln, aber dieselbe Begrenzung, generationsgebundene Übergabe, QoS-1-Duplikaterkennung, Diagnose und Retain-Ablehnung. Die innere Ereignisdarstellung wird typisiert um den Actionstyp erweitert.

**Rationale**: `mqttbroker.cpp` besitzt bereits die komplette sichere Transportgrenze: PUBLISH-Flags, Paket-ID, Ziel-ID-Menge, maximale Ereignisanzahl, Overflowerkennung und UI-Abholung. Eine zweite Queue oder ein zweiter Brokerpfad würde Lebensdauer, Reset und Duplikatregeln verdoppeln. K1 bleibt durch seine Typ-/Wertprüfung abgrenzbar.

**Alternatives considered**: Ein getrennter K2-Parser mit eigener Queue wäre isoliert, hätte aber zusätzliche Generation, Reset, Diagnose- und Überlastungspfade. Ein generisches `publish`-Empfangen ohne Actionfilter würde unzulässige Actions und Meldungen freigeben.

## 2. Gültige Typ- und Projektmengen gemeinsam freigeben

**Decision**: Beim Initialisieren einer aktiven Simulation meldet `LupeForm` dem Broker getrennte ID-Mengen für K1 und K2. K1 bleibt auf Signale/Blindziele, K2 ausschließlich auf Weichen begrenzt. Vor und nach der Freigabe sowie nach Reset wird die bestehende Generation gewechselt beziehungsweise abgeprüft.

**Rationale**: Der Broker darf keine Modellzeiger besitzen und muss trotzdem beim Empfangen eine unbekannte oder unzulässige ID erkennen. Separate Mengen vermeiden, dass eine ID eines Signals versehentlich als Weichenkommando und eine Weichen-ID als Markierungskommando akzeptiert wird.

**Alternatives considered**: Nur eine Gesamtmenge prüft die Aktion zu spät und verlangt stärkeres Vertrauen in die UI. Eine Suche im Modell durch den Netzwerkthread verletzt die Threadgrenze.

## 3. WU anhand der bei Verarbeitung gültigen Iststellung bestimmen

**Decision**: Im Simulationsthread wird ein K2-Wert zuerst in eine `WeicheStellung` überführt. `-1` verlangt `Links`, `1` verlangt `Rechts`; bei `0` wird `getStellung()` gelesen und auf das Gegenteil abgebildet. `Links → Rechts`, `Rechts → Links`, `None → Rechts`. Anschließend wird `requestStellung()` genau einmal aufgerufen.

**Rationale**: Die vorhandene `WU()`-Methode wechselt bei laufendem Motor die Motorlauf-Richtung, statt den vom Auftrag definierten Parametermodus aus `stellung=0` eindeutig festzulegen. `requestStellung()` erzwingt gerichtete Sollstellung und verwendet bereits Verschluss, Besetzt-, Umstellsperre-, PSSL-, PSSR- und Auffahrregeln.

**Alternatives considered**: Direktes Aufrufen von `WU()` verletzt die Definition von `value=0` bei Stellung `0` und während eines Motorlaufs. Eine neue öffentliche Weichenmethode ist unnötig; die bestehende gerichtete Methode ist dafür ausreichend.

## 4. M101 aus dem bestehenden Änderungscallback erzeugen

**Decision**: `mqttweichenadapter.h` und `WeicheInitData::onStellungChanged` unverändert als Benachrichtigungsmodell verwenden. Die bestehende interne Actionkonstante wird von `6` auf `101` gesetzt; der zugehörige Topicfilter für Ausschluss aus der Fünf-Sekunden-Wiederholung wird auf kanonische `/101`-Topics umgestellt.

**Rationale**: Das Weichenmodell erkennt bereits `0` beim Verlassen einer Endlage, die zweite Endlage sowie Auffahren und Reset. Der Callback wird im Simulationsthread ausgelöst und liefert die tatsächliche Stellung. Der vorhandene Adapter fängt Veröffentlichungsfehler und verhindert, dass eine fehlerhafte Meldung die Weichenmutation zurückrollt.

**Alternatives considered**: K2 erzeugt selbst eine Zielmeldung, würde aber Sollstellung statt Iststellung melden. Polling im UI könnte Zwischenstände verlieren. Ein paralleler Action-6-Versand widerspricht der aktuellen Telegrammtabelle.

## 5. Action 101 beibehalten, Retain ohne Wiederholung

**Decision**: M101 wird auf `estw3/elemente/<id>/101` veröffentlicht und mit dem vorhandenen Retain-Mechanismus gespeichert. Neue Abonnenten erhalten den letzten Zustand; die periodische Fünf-Sekunden-Schleife überspringt ausschließlich kanonische M101-Topics. Signal- und M100-Wiederholungen bleiben unverändert.

**Rationale**: Die Spezifikation fordert Retain und keine periodische Weichenwiederholung. Der bestehende Wiederholungsfilter kann nur seinen Action-Suffix austauschen. Andere Topics dürfen nicht versehentlich aus der Wiederholung verschwinden.

**Alternatives considered**: Alle `estw3/elemente`-Topics zu überspringen würde M100 verändern. Retain abzuschalten verletzte SC-005. Eine eigene Broker-Queue für M101 wäre redundant.

## 6. Ablehnungs- und Ausführungsdiagnosen trennen

**Decision**: Parser-, Zieltyp- und Queuefehler werden als Brokerereignisse in der vorhandenen Diagnosequeue geliefert. Ein formal gültiges K2, dessen Weichenprüfung `false` liefert, wird in `LupeForm` mit der Element-ID und dem Grund „Umstellung fachlich abgewiesen“ diagnostiziert. `requestStellung()` liefert bei bereits erreichtem Ziel ohne Motorlauf `true`, ohne Mutation und ohne zusätzliche M101.

**Rationale**: Transportaufnahme ist nicht gleichbedeutend mit fachlicher Ausführung. Die Spezifikation fordert diese Trennung. Das Modell protokolliert seine bestehenden Umstellregeln nicht als strukturiertes Ergebnis; daher bleibt die UI-Meldung bewusst knapp und ergänzt den vorhandenen Modellzustand.

**Alternatives considered**: QoS-1 erst nach fachlicher Ausführung bestätigen würde den Broker blockieren oder Modellzugriff im Netzwerkthread erfordern. Die Ablehnung im Broker zu vermuten wäre vor dem Lesen des aktuellen Weichenzustands unvollständig.

## 7. Gemeinsame Verifikation

**Decision**: Bestehende `mqtt_tests` um Parser-, Broker- und echtes Weichenmodell erweitern. Die WU-Zielableitung erhält eine kleine, direkt testbare projektinterne Funktion oder wird an einer realen Weiche über den gemeinsamen Ereignisverarbeiter geprüft; Produktions- und Testpfad dürfen nicht getrennt implementiert werden. Haupt-Build und relevante CTest-Regressionen führt der Agent aus.

**Rationale**: Parser-Tests allein belegen nicht, dass WU bei Stellung `0` rechts fordert; Brokertests allein belegen nicht die Motor-/Schutzregeln. Der vorhandene Testtarget enthält bereits Broker, Weiche und MQTT-Adapter.

**Alternatives considered**: Nur manuelle Bedienung ist für QoS, Retain und Übergangsreihenfolge zu schwach. Ein neues `lupeform`-Testtarget wäre deutlich breiter und schwerer als der vorhandene MQTT-/Modelltest.

## Ergebnis

Alle fachlichen und technischen Unbekannten sind gelöst. Kein zusätzlicher Paket-, Build- oder Architekturentscheid ist erforderlich. Phase 1 darf mit einer gemeinsamen Kommandoübergabe und M101-Migration fortfahren.
