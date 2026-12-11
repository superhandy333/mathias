# Entwurfsentscheidungen: Weichenstellung melden

Stand: 2026-12-07. Planungsuntersuchung zu [Feature 004](spec.md); kein Build und keine Laufzeitabnahme. Fachliche Quellen sind die in der Spezifikation verlinkten Originaldokumente; Codebefunde beschreiben ausschließlich den aktuellen Iststand.

## 1. Vorhandene Stellungsumrechnung verwenden

**Decision**: `Weiche::getStellung()` unverändert als einzige Umrechnung verwenden. Vor und nach einer Zungenänderung den Rückgabewert vergleichen.

**Rationale**: [weiche.cpp](../../estw/weiche.cpp) bildet bereits `-10 → Rechts/1`, `10 → Links/-1`, sonst `None/0` ab. Dies entspricht [weiche.md, Stellung](../../.agents/weiche.md#stellung). Keine zusätzliche Stellungsvariable und keine Umrechnung im Broker erforderlich.

**Alternatives considered**: Zungenstellung direkt versenden wäre fachlich falsch. Zweite Umrechnung oder gespeicherter Istwert erzeugen unnötige Inkonsistenzrisiken.

## 2. Änderungen an der Quelle erfassen

**Decision**: Optionalen projektinternen `onStellungChanged`-Callback in `WeicheInitData` ergänzen, typisiert mit `WeicheStellung`. Den Enum vor der Init-Struktur belassen. Eine private Vergleichs-/Benachrichtigungshilfe nach jedem einzelnen `motortimer_tick()`, nach vollständigem `Auffahren()` und nach vollständigem `reset()` verwenden. Vorwert jeweils vor Mutation über `getStellung()` erfassen; Callback nur bei ungleichen Werten und nach Abschluss der jeweiligen Zustandsänderung ausführen. Konstruktion bleibt ohne Ausgabe.

**Rationale**: `work()` arbeitet überfällige Motorschritte in einer Schleife ab. Ein Vergleich nur am Ende könnte `-1 → 0 → 1` auf eine Meldung reduzieren. Auffahren und Reset ändern die Zunge unmittelbar. `WU()`, `AWU()` und `requestStellung()` veranlassen den Motor, aber erzeugen allein noch keine neue Stellung. Fachliche Guards bleiben unberührt (FR-001, FR-003; BEST-002, BEST-003).

**Alternatives considered**: UI-Polling verliert Zwischenübergänge und kann Auffahren/Reset übersehen. Netzwerkcode im Modell verletzt die Thread- und Schichtentrennung. Eine universelle Ereignisplattform ist für dieses Feature unnötig.

Die optionale Init-Erweiterung ist die auf den beauftragten Änderungsversand begrenzte Anbindung nach dem vorhandenen `SignalInitData`-Muster. Bestehende öffentliche Methodensignaturen einschließlich `getStellung()` sowie Broker-APIs bleiben unverändert; kein neuer öffentlicher Setter oder Testschalter. Bestehende Aufrufer ohne Callback bleiben gültig.

## 3. Bestehende Veröffentlichung wiederverwenden

**Decision**: Im Weichen-Zweig von [lupeform.cpp](../../lupeform.cpp) nur bei Simulation mit vorhandenem Broker den Callback setzen. Den Callback durch einen gemeinsamen projektinternen Header `mqttweichenadapter.h` erzeugen: Dieser erhält die Element-ID per Wert, eine Veröffentlichungsfunktion für Topic/Nutzlast und eine Diagnosefunktion für den Fehlertext; er liefert einen `std::function<void(WeicheStellung)>`. Im Helfer das vorhandene `serializeTelegram()` und den Element-Topichelfer aus `mqtttelegram.*` verwenden. LupeForm bindet `MqttBroker::publish(topic, payload)` und `showSimulationMessage()`; Tests verwenden dieselbe Adapterimplementierung mit kontrollierten Funktionen. Der Header benötigt keine zusätzliche Übersetzungseinheit oder öffentliche Broker-API.

**Rationale**: Brokeraufnahme ist bereits mutexgeschützt und auf 4096 Nachrichten begrenzt. Die FIFO enthält jeden erfolgreichen Übergang, ohne Zusammenfassung nach Element. Netzwerkthread liest keine Modellobjekte. Feature 003 ist keine Voraussetzung (FR-002, FR-004).

**Alternatives considered**: `publishSignal()` ist an HSV/VSV gebunden und verwendet den falschen Namensraum. Neue öffentliche `publishWeiche()`-API oder generischer Brokerumbau sind unnötig.

## 4. Retain von regelmäßiger Wiederholung trennen

**Decision**: Bestehende Queue- und Retain-Strukturen erhalten. In der Fünf-Sekunden-Schleife des Brokers ausschließlich kanonische Stellungstopics `estw3/elemente/<id>/6` durch einen projektinternen, separat prüfbaren Topic-Prädikathelfer überspringen. Retain-Speicherung, neue Abonnements und QoS-1-DUP-Wiederzustellung bleiben unverändert.

**Rationale**: [mqttbroker.cpp](../../mqttbroker.cpp) wiederholt aktuell alle Retain-Einträge. Einfaches zusätzliches `publish()` würde FR-007 verletzen. Der enge Topicfilter setzt die Ausnahme ohne neue externe API und ohne Änderung bestehender Wiederholungsregeln um. Er muss exakte Segmente prüfen; ähnliche Topics und andere Actions dürfen nicht versehentlich ausgeschlossen werden.

**Alternatives considered**: Retain für Weichen abzuschalten verletzt FR-005. Globale Wiederholung abzuschalten verletzt BEST-005. Wiederholung auf Signal-Topics zu beschränken würde das bisherige Verhalten anderer `publish()`-Aufrufer ändern. Metadaten in allen Queue-/Retain-Einträgen wären möglich, erfordern hier aber breiteren Umbau.

## 5. Fehler und Lebensdauer

**Decision**: Veröffentlichungsfehler im gemeinsamen Adapter `mqttweichenadapter.h` als `std::exception` fangen und den Fehlertext an die übergebene Diagnosefunktion geben; in LupeForm ist dies `showSimulationMessage()` nach bestehendem Signal-Muster. Nach behandeltem Fehler ohne Rollback, Retry oder erneutes Werfen des Veröffentlichungsfehlers zurückkehren. Die Diagnosefunktion muss für diesen Pfad ohne Ausnahme zurückkehren. Kein Nachholen bei unverändertem Zustand. Callback ohne Broker gar nicht setzen. Timer vor Abbau stoppen; Modell-Callbacks dürfen nach Beginn des Abbaus nicht mehr ausgeführt werden. Das vorhandene Eigentumsmodell erhält den Broker länger als die Modellobjekte; die konkrete Reihenfolge bei Implementierung erneut prüfen.

**Rationale**: Vollständige fachliche Mutation muss vor der Meldung abgeschlossen sein. Ein Versandfehler darf weitere nachgeholte Schritte nicht abbrechen. Erfolgreiche Queueaufnahme ist keine garantierte Zustellung. Retain wird erst im Worker aktualisiert; bei sofortigem Abonnement vor Queueverarbeitung kann der neue Zustand als laufende Meldung statt Retain eintreffen. Nach Verarbeitung liefert ein neues Abonnement den letzten Zustand (FR-005, FR-006).

**Alternatives considered**: Unbegrenzte Retryliste oder neuer Ereignisspeicher überschreiten den Umfang. Ein Snapshot als Vergleich zum letzten erfolgreichen Versand würde Ereignisse und Zustandsabgleich vermischen.

Eine ausschließlich im LupeForm definierte Fehlerbehandlung wäre im vorhandenen MQTT-Testtarget nicht direkt prüfbar. Eine im Test nachgebaute Catch-Lambda wird deshalb verworfen: Sie würde die produktive Adapterimplementierung nicht absichern.

## 6. Aussagekräftige Verifikation

**Decision**: `tests/mqtt_tests.cpp` um Weichenmodell-/Vertrags- und Brokerfälle ergänzen; hierfür `estw/weiche.cpp` in das bestehende Testtarget aufnehmen. Deterministische interne Tests für Übergangsvergleich, Wiederholungsfilter und Queuegrenze mit bestehenden Testhelfern; keine öffentlichen Test-APIs. Mindestens ein echter Modell-/Brokerpfad prüft beide Endlagen, Auffahren, Reset und Callbackfehler. Nachgeholte Schritte mit begrenzter Realzeitprüfung über vorhandene 100–200-ms-Intervalle oder einem privaten Testzugang ohne Änderung der produktiven öffentlichen Signaturen prüfen. Testlaufzeit und bestehenden 45-s-Timeout berücksichtigen; bei Bedarf begründet anpassen.

**Rationale**: `weiche_melder` deckt Anzeige-/Schutzregressionen ab; `rangierstrassen` und `zugstrassen` die vorhandenen Anforderungspfade. Neue MQTT-Tests müssen ausdrücklich belegen, dass Signalwiederholung erhalten und Weichenwiederholung unterdrückt wird. Seit Benutzerfreigabe vom 2026-12-07 führt der Agent passende Builds und automatisierte Laufzeittests aus; manuelle Abnahme bleibt gesondert.

Für die Adapterprüfung denselben Header `mqttweichenadapter.h` im Test einbinden und den erzeugten Callback an ein echtes Weichenmodell anschließen. Eine kontrollierte Veröffentlichungsfunktion wirft bei einem ausgewählten Übergang `std::runtime_error`; eine aufzeichnende Diagnosefunktion erfasst genau einen Aufruf mit dem Fehlertext. Prüfen, dass der Callback zurückkehrt, die neue Iststellung bestehen bleibt und ein späterer Übergang wieder veröffentlicht wird. Separat die echte begrenzte Queueaufnahme prüfen. Keine im Test kopierte Adapterlogik und keine Einbindung von `lupeform.cpp` in das MQTT-Testtarget. Die produktive Bindung von Broker und Diagnose zusätzlich statisch prüfen.

**Alternatives considered**: Nur Serialisierungstests würden verlorene Zwischenübergänge und falsche Brokerwiederholungen nicht erkennen. Nur manuelle Abnahme wäre für die zentralen Regressionen unzureichend.

## Ergebnis

Alle technischen Unbekannten durch Quellprüfung aufgelöst. Keine zusätzliche Technologie oder externe Recherche erforderlich. Die Annahmen der Spezifikation zu Topic, Retain und fehlender Anfangsausgabe bleiben bestehen. Keine offenen fachlichen Widersprüche; die bisherige pauschale Brokerwiederholung wird gezielt für die neue Action ausgenommen.
