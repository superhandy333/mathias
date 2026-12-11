# Prüfanleitung: Elementmarkierungen per MQTT

Diese Anleitung gilt nach Implementierung von [plan.md](plan.md). Während der Planung wurden kein Empfangscode und keine neuen Tests implementiert oder ausgeführt. CMake-Konfiguration, Build und Laufzeittests führt gemäß Projektvorgabe ausschließlich der Benutzer aus.

## Voraussetzungen

- Vorhandene Windows-/C++20-/CMake-Umgebung einschließlich bisheriger Anwendungsabhängigkeiten; `ESTW_BUILD_TESTS=ON`.
- Anwendung, bestehendes `estw_mqtt_tests` und geplanter neuer Target `estw_mqtt_marking_tests` nach Implementierung vom Benutzer neu gebaut.
- Für automatische Brokerfälle freie temporäre Loopback-Ports; kein laufender Broker auf 1883 nötig.
- Für die manuelle Abnahme eine Simulation mit mindestens je einem Gleis, einer Weiche, einem Signal, einem Blindziel und einem Auflöseelement mit bekannten IDs.
- Zwei vorhandene MQTT-Clients oder entsprechend angepasstes Testwerkzeug: ein Kommandosender und ein Zustandsabonnent. Keine neue Installation oder Änderung eines externen Projekts gehört zu dieser Planung.

[Vertrag](contracts/mqtt-markierungen.md) und [Datenmodell](data-model.md) enthalten die exakten Grenzen und Abläufe. Der vorhandene Demo-Broker darf den Simulationsport nicht belegen.

## Automatische Prüfungen durch den Benutzer

Nach eigenem Build von der Repositorywurzel:

```powershell
ctest --test-dir build -R '^(mqtt|mqtt_markierung)$' --output-on-failure
ctest --test-dir build -R '^mrdb_fahrstrassen$' --output-on-failure
```

Das zweite Kommando prüft die vorhandene lokale Auswahl-/Fahrstraßenregression im bestehenden Target. Bestehende Voraussetzungen dieser Prüfreihe beibehalten; nicht ungefragt eine externe Datenquelle verändern. Bei anderem Buildverzeichnis oder Mehrkonfigurationssetup die vorhandenen Projektparameter verwenden.

| Prüfgruppe | Erwartetes Ergebnis | Anforderungen |
| --- | --- | --- |
| JSON-/Topicvertrag | Richtige ID/Action und 0/1 akzeptiert; fehlende, doppelte, zusätzliche, verschachtelte oder falsch typisierte Felder und überschrittene Grenzen abgewiesen. | FR-001, FR-002, FR-007, FR-008 |
| Aufnahme und Threadtrennung | Anonymer Client kann gültige Kommandos aufnehmen lassen; ohne UI-Abholung keine Elementänderung. | FR-003, FR-009; BEST-003 |
| Initialisierung | Vor Freigabe kein Empfang; danach sind ausschließlich IDs von Signalen und Blindzielen registriert und haben je einen Anfangszustand 0. | FR-001, FR-006, FR-011 |
| Unabhängige Marker | Signal und Blindziel, alle vier Auswahl-/MQTT-Kombinationen sowie Rotation/Spiegelung; lokales Abwählen lässt MQTT-Marker bestehen und umgekehrt. | FR-004; BEST-004 |
| Meldungen | Setzen/Entfernen meldet tatsächlichen Zustand genau einmal im Normalbetrieb; unverändertes Kommando und reine lokale Auswahl erzeugen keine Änderungsausgabe. | FR-005 |
| Retain und Wiederholung | Neuer Abonnent erhält alle letzten Action-2-Werte; Fünf-Sekunden-Zyklus wiederholt sie und bestehende Signalwerte unverändert. | FR-006; BEST-001 |
| QoS und Duplikate | QoS 0/1, PUBACK erst nach Aufnahme; DUP nach einem Gegenkommando und nach Reset ohne erneute Anwendung; neue DUP=0-Nachricht darf ID wiederverwenden. | FR-008 |
| Ablehnungen/Überlauf | Retained Kommando, andere Action, unbekannte ID und volle FIFO bewirken keine Änderung und keine positive Annahmebestätigung; begrenzte Diagnose wird sichtbar. | FR-008, FR-010 |
| Generation und Schließen | Alte wartende Batches nach Reset ungültig; alte Verbindung nach Ende geschlossen; neue Simulation ohne frühere Ereignisse/Markierungen. | FR-011; BEST-002 |
| Ausgabe-Rückstau | Fehlgeschlagene Aufnahme diagnostiziert; nach Freigabe letzter aktueller Zustand erneut angeboten, nach Reset kein altes 1 erneut angeboten. | FR-005, FR-006, FR-010 |
| Bestehender Umfang | Signalversand, lokale Auswahl und übrige Bedienung erhalten; kein neues Schema oder Loader-/Validatorverhalten. | BEST-001 bis BEST-005 |

Zeitabhängige Fälle müssen reguläre Zustandswiederholung von zusätzlichen Änderungen und DUP unterscheiden. Grenz-/Parser-/Queuefälle werden ohne Worker-Rennen geprüft. Für den neuen gezielten GUI-Testtarget einen eigenen passenden Timeout vorsehen; bestehende Timeouts nicht pauschal erhöhen.

## Manuelle Ende-zu-Ende-Abnahme

1. Simulation öffnen; normale Brokerbindung prüfen. Zustandsclient anonym verbinden und `estw3/elemente/+/2` abonnieren. Für jedes vorhandene Signal und Blindziel muss der Anfangszustand 0 erscheinen. Für andere Elementtypen darf keine Action-2-Meldung erscheinen.
2. Mit dem zweiten anonymen Client ohne zusätzliche Freigabe auf `estw3/elemente/<id>/1` die passende Nutzlast `{"id":123,"action":1,"value":1}` senden; 123 durch die tatsächliche Topic-/Element-ID ersetzen. Der unabhängige MQTT-Rahmen erscheint, und der andere Client erhält Action 2 mit value 1.
3. Dasselbe Setzkommando erneut senden: kein zusätzlicher Zustandswechsel. Anschließend value 0 senden: Rahmen verschwindet, Action 2 meldet 0. Für Signal und Blindziel prüfen.
4. Zwei Signale/Blindziele lokal auswählen und Verarbeiten-Button prüfen. Ein zugleich ausgewähltes Element per MQTT markieren und wieder entmarkieren: lokale Auswahl und Button bleiben unverändert. Umgekehrt bei gesetztem MQTT-Marker lokale Auswahl ändern, abbrechen und verarbeiten: MQTT-Rahmen und sein Meldungszustand bleiben erhalten. Beide Marker müssen bei gleichzeitigem Zustand erkennbar sein.
5. Action 1 an Gleis, Weiche und Auflöseelement senden. Die Kommandos müssen abgewiesen werden und dürfen keine MQTT-Markierung oder Action-2-Meldung auslösen. Anschließend die lokale Klickbedienung des Auflöseelements prüfen.
6. Zustandsclient trennen und neu `estw3/elemente/+/2` abonnieren. Letzte tatsächliche MQTT-Werte müssen mit Retain ohne neues Kommando eintreffen. Mindestens einen Fünf-Sekunden-Zyklus beobachten; vorhandene HSV/VSV-Meldungen zusätzlich auf `estw3/signale/+/+` kontrollieren.
7. Falsche ID, Topic-/Nutzlastkonflikt, Action 2 als Eingang, value 2 sowie RETAIN=1 auf einem neuen Kommandoclient prüfen. Kein Markerwechsel; begründete Diagnose in der Simulation. Ein wegen Ablehnung getrennter Client muss vor dem nächsten Versuch neu verbinden.
8. Resetbestätigung öffnen. Während der Dialog offen ist, Kommandos senden: keine Ausführung in der modalen Schleife. Bei „Nein“ ohne Zustandslöschung weiterarbeiten. Anschließend erneut Reset öffnen und bestätigen: vorher angenommene wartende Kommandos dürfen danach keine alten Markierungen herstellen; MQTT-Marker sind entfernt und tatsächliche 1→0-Wechsel gemeldet. Nach der Resetgrenze neu gesendete Kommandos dürfen wieder wirken.
9. Schließbestätigung ebenso mit wartenden Kommandos prüfen. „Nein“ setzt fort; bestätigtes Schließen beendet Annahme, Timer und Verbindungen. Simulation erneut öffnen: keine alten Markierungen oder Kommandos. Edit und FS-Edit bleiben ohne MQTT-Markierungsverarbeitung.

Für einen gezielten QoS-1-DUP-Test einen Testclient mit kontrollierter Paket-ID nutzen: ID 7 mit value 1 anwenden, ID 8 mit value 0 anwenden, ID 7/DUP=1 mit ursprünglichem value 1 wiederholen. Der Zustand muss 0 bleiben; ein neuer Auftrag ID 7/DUP=0 darf danach wieder auf 1 setzen. Diesen Fall nach Reset zusätzlich prüfen. Er ist in der automatischen Prüfreihe vorgesehen und benötigt keine manuelle Manipulation mit einem Standardpanel.

## Dokumentation und Abnahmebericht

Prüfen, dass [telegramme.md](../../.agents/telegramme.md#kommandos-und-meldungen), [MQTT.md](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs), [LupeForm](../../.agents/lupeform.md#fahrstraßenauswahl) und der Featurevertrag nach Implementierung die richtige Trennung und den tatsächlichen Stand beschreiben. Die Ausnahme für anonyme Clients bleibt auf Action 1 begrenzt; keine weitere Action als freigegeben darstellen.

Im späteren Implementierungsabschluss statische Prüfungen, tatsächlich vom Benutzer ausgeführten Build, CTest-Ergebnisse und manuelle Abnahme getrennt nennen. Der Planungsabschluss ist kein Nachweis funktionierenden Empfangs oder bestandener Tests.
