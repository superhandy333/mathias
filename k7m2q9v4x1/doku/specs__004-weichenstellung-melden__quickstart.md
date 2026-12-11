# Prüfanleitung: Weichenstellung mit Action 6

Stand: 2026-12-07. Implementierung und Regressionen sind ergänzt; der Agenten-Build und alle vier vorgesehenen automatisierten Laufzeittests sind erfolgreich. Die manuelle UI-Abnahme bleibt offen. Vertrag: [mqtt-weichenstellung.md](contracts/mqtt-weichenstellung.md); Zustandsfolgen: [data-model.md](data-model.md).

## Voraussetzungen

- Windows-Entwicklungsumgebung des Projekts und implementiertes Feature 004.
- Der Agent erstellt einen aktuellen Build einschließlich Tests (`ESTW_BUILD_TESTS=ON`) mit der bestehenden Konfiguration und führt die automatisierten Laufzeittests aus; seit Benutzerfreigabe vom 2026-12-07 ist dies ausdrücklich erlaubt.
- Gültiges Projekt mit mindestens zwei Weichen, mindestens einer zulässigen Fahrstraße mit Weichenanforderung und einem Signal. Eine Weiche ohne feste Umstellsperre; für Reset zusätzlich eine PSSR-Weiche hilfreich.
- Ein bereits vorhandener MQTT-3.1.1-Testclient, der Topics und JSON sowie optional RETAIN, DUP und Paket-ID anzeigen und QoS-1-Nachrichten bestätigen kann. Serveradresse gemäß vorhandenem Setup; kein zweiter Broker auf Port 1883.

## Gezielte automatisierte Regressionen durch den Agenten

Nach dem aktuellen Build vom Repositoryroot aus:

```powershell
ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure
```

Bei anderem Buildverzeichnis entsprechend ersetzen. Nur frisch gebaute Tests verwenden. Die vorhandene `mqtt`-Regression ist um folgende Fälle ergänzt; die Ausführung der vier vorgesehenen CTest-Prüfreihen ist erfolgreich:

| Bereich | Erwartung | Anforderungen |
| --- | --- | --- |
| Getter und Callback | Exakte Werte; Konstruktion ohne Meldung; beide Motorfolgen einschließlich Zwischen-0 | FR-001, FR-002; BEST-001, BEST-002 |
| Nachgeholte Schritte | Ein `work()` mit mehreren fälligen Schritten meldet `0` und Endlage in Reihenfolge | FR-001, FR-003 |
| Auffahren und Reset | Änderung einmal, unverändert keine Ausgabe; direktes Endlage-Reset ohne erfundene 0 | FR-003 |
| Negative Fälle | Gesperrte/abgewiesene Anforderungen und Änderungen anderer Zustände erzeugen keine Action 6 | FR-003, FR-004; BEST-003 |
| Topic und zwei Weichen | Richtige ID, getrennte Werte, keine Signal-Topicverwechslung | FR-002, FR-005; BEST-006 |
| Retain und Neustart | Neuer Client nach Live-Empfang erhält letzten Wert; neuer Broker enthält keinen alten Wert | FR-005; BEST-004 |
| Wiederholung | Mehr als zehn Sekunden keine neue Weichenmeldung bei unverändertem Zustand, parallel Signalwiederholung; QoS 1 vollständig bestätigen | FR-007; BEST-005 |
| QoS 1 | Nicht bestätigte Nachricht separat mit gleicher Paket-ID und DUP; keine Verwechslung mit neuer fachlicher Meldung | FR-006; BEST-005 |
| Aufnahmefehler | Queuegrenze deterministisch ohne laufenden Worker; kein Teil-/Retainupdate; Fehler im Adapter beendet weder Bewegung noch nachfolgende Schritte | FR-006 |

Tests müssen über die interne Implementierung oder vorhandene Testhelfer ansetzen, ohne neue öffentliche Testschalter. Echte Modellpfade und Brokerintegration sind erforderlich; reine JSON-Vergleiche reichen nicht. Bei Realzeitfällen begrenzte Fristen und vorhandene 100–200-ms-Motorintervalle berücksichtigen. Keine unbeschränkten Warteschleifen; bestehenden MQTT-Testtimeout bei nötiger Anpassung begründen.

Die Adapterfehlerprüfung verwendet denselben produktiven Header `mqttweichenadapter.h`, den LupeForm bindet. Am echten Weichenmodell eine kontrollierte Veröffentlichungsfunktion für einen ausgewählten Übergang eine Ausnahme werfen lassen. Genau einen Diagnoseaufruf mit dem Fehlertext, Rückkehr ohne erneutes Werfen des Veröffentlichungsfehlers, beibehaltene Iststellung und erfolgreiche Veröffentlichung eines späteren Übergangs nachweisen. Queuegrenzprüfung separat ausführen. Kein Nachbau der Fehlerbehandlung im Test und keine Einbindung des gesamten LupeForm in das MQTT-Testtarget; dessen Bindung an `publish()` und `showSimulationMessage()` zusätzlich statisch prüfen.

## Manuelle Ende-zu-Ende-Abnahme

1. Simulation öffnen; `estw3/elemente/+/6` und `estw3/signale/+/+` abonnieren. Vor einer Weichenänderung darf keine Action 6 erscheinen. Signalanfangswerte müssen weiterhin erscheinen. Erwartung: FR-004, FR-007; BEST-004, BEST-005.
2. Eine frei umstellbare Weiche links nach rechts und zurück bedienen. Jeweils genau zwei neue fachliche Meldungen prüfen: `0,1` und `0,-1`. Motorstart allein meldet noch nichts; Zwischenbewegungen erzeugen keine weiteren Nullen. Topic und Nutzlast-ID vergleichen. Erwartung: FR-001 bis FR-003; BEST-001, BEST-002.
3. Dieselbe Art Wechsel über eine zulässige Fahrstraßenanforderung auslösen. Vorhandene Schutz-/Zulassungsregeln müssen unverändert gelten. Nicht erfüllbare Anforderung erzeugt keine Stellungsänderungsmeldung. Erwartung: FR-003, FR-004; BEST-003.
4. Über vorhandene Bedienung Auffahren aus Endlage und erneutes Auffahren in Zwischenstellung prüfen. Einmal `0`, danach keine neue Meldung. Reset aus abweichender Stellung und nochmals ohne Stellungsänderung ausführen. Erster Reset meldet Zielwert, zweiter nichts. Reset-PSSR und direkter Endlagenwechsel sind zusätzlich im Modelltest abzudecken, falls die UI sie nicht erreichbar macht. Erwartung: FR-003.
5. Nur eine von zwei Weichen umstellen. Zweite Weiche darf keine Änderungsmeldung erhalten. Nach Live-Empfang einen zweiten Client abonnieren lassen: letzter Wert der ersten Weiche mit RETAIN. Nach Änderungen beider Weichen beide gespeicherten Werte prüfen. Erwartung: FR-002, FR-005; BEST-006.
6. Alle QoS-1-Nachrichten bestätigen und bei unveränderter Weiche mindestens elf Sekunden beobachten. Null weitere Action-6-Ausgaben; Signale müssen weiterhin im bestehenden Fünf-Sekunden-Takt erscheinen. DUP-Verhalten separat durch den automatisierten Test prüfen. Erwartung: FR-007; BEST-005.
7. Simulation schließen und erneut öffnen. Keine alten Action-6-Werte beim Neuabonnement. Edit und FS-Edit öffnen und Stellungsanzeigen verändern: kein MQTT-Weichenversand. Gespiegelte/gedrehte Darstellung darf die Werte nicht vertauschen. Erwartung: FR-004, FR-005; BEST-002, BEST-004.
8. Vorhandenen Portkonfliktfall kontrolliert herstellen, Simulation öffnen und Diagnose prüfen. Weichen müssen ohne Broker weiterarbeiten. Queuefehler durch internen automatisierten Grenztest statt unkontrollierter Nachrichtenflut abdecken. Erwartung: FR-006; BEST-004.

## Statische Prüfung und Ergebnisprotokoll

Agent darf Dokumentlinks, Platzhalter und `git diff --check` prüfen. Zusätzlich bei Implementierung sämtliche Zungenmutationen, Callbackstellen, Threadgrenzen und den engen Wiederholungsfilter lesen. Datenquellen/Validierung müssen unverändert bleiben (BEST-006).

Der Benutzer protokolliert Buildstand, ausgeführte Tests, Testergebnisse und manuelle Szenarien getrennt. SC-001 bis SC-005 sind erfüllt, wenn die jeweils zugehörigen obigen Stellungsfolgen, Null-Ausgaben, Retain- und Bestandsschutzfälle vollständig bestanden sind. Nicht ausgeführte Fälle bleiben als offen markiert. Kein Testerfolg wird allein aus diesem Plan abgeleitet.

## Implementierungs- und Prüfstand 2026-12-07

- `estw/weiche.*`: optionaler Init-Callback; Vergleich mittels unverändertem `getStellung()` nach jedem Motorschritt, Auffahren und Reset. Konstruktion bleibt ohne Ausgabe; die Mutation wird vor dem Callback abgeschlossen.
- `mqttweichenadapter.h` und `lupeform.cpp`: gemeinsamer produktiver Adapter für UI und Test; nur Simulationsweichen mit verfügbarem Broker erhalten ihn. Veröffentlichungsfehler werden diagnostiziert und unterbrechen weitere Modellschritte nicht, sofern die Diagnosefunktion wie vereinbart ohne Ausnahme zurückkehrt.
- `mqtttelegram.*`, `mqttbroker.cpp`: kanonische Element-Topics; ausschließlich Weichenstellungstopics werden in der periodischen Schleife übersprungen. Retain-/Subscribe-Pfad und QoS-1-DUP bleiben unverändert. `mqttsignalqueue.h::enqueueMessage()` ist der gemeinsam verwendete begrenzte Aufnahmeweg für `publish()` und dessen Grenztest.
- Neue Funktionen in `tests/mqtt_tests.cpp`: `weicheContract`, `weicheChanges`, `weicheIntegration`, `weicheSpecialChanges`, `weicheAdapterFailures`, `weicheRejectedChanges` und `weicheRetainLifecycle`. Sie sind in `main()` eingebunden. Für Motorintervalle wird der bestehende Echtzeitpfad mit begrenzten Fristen verwendet; keine öffentlichen Testsetter. Der MQTT-CTest-Timeout wurde wegen zusätzlicher Motorläufe, elf Sekunden Wiederholungsbeobachtung und zusätzlichem QoS-DUP von 45 auf 120 Sekunden erhöht.
- Statisch geprüft: sämtliche Zungenmutationen abgedeckt, Getter und bestehende Umstellguards erhalten, keine Modellreferenz im Netzwerkthread, keine neue Empfangsfreigabe. Datenquellen, `structs.h`, Validierung, Laden, Signalpfad und Melderlogik wurden nicht verändert. Vorhandene Ignore-Regeln decken Build-/Binärdateien und lokale Umgebungsdateien ab.
- Lebensdauer statisch geprüft: LupeForm stoppt beide UI-Timer im Destruktor; `mqttBroker` ist vor `estw` und `lupeElemente` deklariert und wird nach ihnen zerstört. Kein Weichendestructor sendet. Der Callback wird vor Modellerzeugung eingerichtet, jedoch nicht initial ausgelöst. Die manuelle Betriebsarten-/Schließprüfung bleibt bei Szenario 7, der Portkonflikt bei Szenario 8.
- Dokumentlinks, Feldreferenzen, Aufgabenstatus und `git diff --check` geprüft. Nach Aufhebung des Buildverbots durch den Benutzer wurden Build und automatisierte Laufzeittests ausgeführt (siehe Ergebnis unten). T001–T019 sind erledigt. T020 bleibt die gesonderte manuelle UI-Abnahme; SC-001 bis SC-005 sind hinsichtlich der automatisierten Fälle abgesichert, die vollständige manuelle Abnahme ist noch offen.

## Build- und Laufzeittestergebnis 2026-12-07

Auf ausdrücklichen Benutzerauftrag ist das Buildverbot aufgehoben. Aktueller Build mit bestehendem Clang-/Ninja-Debug-Setup, `ESTW_BUILD_TESTS=ON`:

```powershell
cmake --build build --parallel 4
ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure
```

Build erfolgreich (35 Schritte einschließlich Hauptanwendung und Testtargets). Der MariaDB-Connector meldet beim Linken einen Hinweis zum importierten DllMain-Symbol; kein Buildfehler.

| CTest-Prüfreihe | Ergebnis | Dauer |
| --- | --- | --- |
| weiche_melder | Bestanden | 5,07 s |
| mqtt | Bestanden | 53,11 s |
| rangierstrassen | Bestanden | 3,11 s |
| zugstrassen | Bestanden | 6,51 s |

Gesamt: 4/4 bestanden, keine Fehler, 67,93 Sekunden. Der MQTT-Lauf umfasst die neuen Modell-, Adapter-, Queuegrenz-, Retain-, Wiederverbindungs-, Neustart-, Wiederholungs- und DUP-Fälle. Für diesen Stand waren keine Codekorrekturen nach dem Build erforderlich. Manuelle UI-/Projektabnahme aus T020 weiterhin nicht durchgeführt.
