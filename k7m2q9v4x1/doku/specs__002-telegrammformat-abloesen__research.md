# Technische Untersuchung: Telegrammformat ablösen

Stand: 2026-12-06. Read-only-Prüfung des aktuellen Repositorys; kein Build und kein Testlauf. Entscheidungen konkretisieren [spec.md](spec.md); maßgebliche Fachquelle bleibt [telegramme.md](../../.agents/telegramme.md). Diese Untersuchung ist keine zusätzliche fachliche Sollquelle.

## 1. Bestehende Integration erhalten

**Decision**: `SignalInitData::onGeschwindigkeitChanged`, `Signal::notifyGeschwindigkeitChanged`, `LupeForm::addElement` und die Signatur `MqttBroker::publishSignal(int,int,int)` erhalten. Der Broker zerlegt das übergebene Wertepaar in die Actions 20 und 21.

**Rationale**: `estw/signal.cpp` meldet nur tatsächliche Änderungen und bei gemeinsamer Halt-/Resetänderung ein endgültiges Wertepaar. `lupeform.cpp` ruft nach Erstellung jedes Signals den Callback auch für die Anfangswerte auf. Keine neue Signal-, UI- oder Fahrstraßenlogik erforderlich. Fehler gelangen bereits über `showSimulationMessage` zur Oberfläche.

**Alternatives considered**: Callback mit Änderungsmaske oder optionalen Einzelwerten verändert bestehende Schnittstellen; UI-lokaler Versandcache verteilt die Protokollverantwortung. Beides ist für die beauftragte Formatumstellung unnötig.

## 2. Formatbildung als internes Modul

**Decision**: Kleines projektinternes Modul `mqtttelegram.h/.cpp` mit Wertmodell für `id`, `action`, `std::optional<int> value`, einer JSON-Serialisierung und der Signal-Topicbildung vorsehen. Actions 20/21 als benannte Konstanten festhalten. Keine neue externe Bibliothek oder öffentliche Brokerfunktion.

**Rationale**: Alle zu serialisierenden Werte sind Ganzzahlen. Feste Feldnamen und `std::to_string` reichen für eindeutige JSON-Nutzlasten; `has_value()` unterscheidet 0 von fehlendem Wert. Die gemeinsame Formatfunktion ermöglicht eine gezielte Vertragsprüfung ohne neue Netzwerkbefehle. Der Funktionsumfang bleibt auf Schreiben beschränkt; kein JSON-Parser wird für die Anwendung benötigt.

**Alternatives considered**: Direkte Stringverkettung an mehreren Sendeorten fördert abweichende Feldnamen; eine zusätzliche JSON-Laufzeitbibliothek ist für diesen festen Zahlenvertrag unnötig. Alle 29 Aktionen als neue ausführbare Funktionen einzubauen überschreitet den Umfang.

## 3. Änderungsfilter und sichere Queueaufnahme

**Decision**: Brokerintern den letzten erfolgreich eingereihten HSV-/VSV-Zustand je Element unter dem vorhandenen Mutex verwalten. Erstaufruf erzeugt zwei Nachrichten, Folgeaufrufe nur geänderte Felder. Für eine Ausgabegruppe alle Nachrichten vorbereiten und unter einem Lock vollständig aufnehmen oder vollständig ablehnen; Cache erst mit erfolgreicher Aufnahme fortschreiben.

**Rationale**: Der Callback liefert beide Werte auch bei einseitiger Änderung. Der Vergleich verhindert eine zusätzliche Ausgabe unveränderter Felder. Zwei unabhängige `publish`-Aufrufe könnten an der bestehenden 4096-Nachrichten-Grenze nur teilweise aufgenommen werden. Kapazitätsprüfung vor Aufnahme und Rücknahme einer unvollständigen Aufnahme bei Ausnahmen verhindern einen falschen Vergleichsstand. Cache und Queue bleiben producerseitig synchronisiert; keine Simulationsobjekte im Netzwerkthread.

**Alternatives considered**: Immer beide Felder bei jedem Callback senden ist vermeidbare Verdoppelung einseitiger Änderungen. Filterung anhand von Netzwerk-Retain-Daten würde Producer und Netzwerkzustand vermischen. Eine automatische Erhöhung der Queuegrenze ist nicht beauftragt.

Die gemeinsame Queueaufnahme ist keine atomare MQTT-Zustellung und kein neues Zuverlässigkeitsversprechen bei Ressourcenerschöpfung. Bestehende Fehlerweitergabe bleibt erhalten. Bei abgewiesener Aufnahme wird kein neuer Zustand als angenommen markiert; der nächste erfolgreiche Aufruf vergleicht weiter mit dem letzten angenommenen Zustand. Die periodische Wiederholung kann nur tatsächlich angenommene, im Netzwerkthread gespeicherte Werte wiederholen; sie repariert keinen abgewiesenen neuen Wert.

## 4. Retain und Wiederholung pro Action-Topic

**Decision**: Die bestehende `std::map<std::string,std::string> retained` im Netzwerkthread, Filterauswertung und Fünf-Sekunden-Wiederholung weiterverwenden. HSV und VSV erhalten die geklärten Topics `estw3/signale/<id>/20` und `/21`. Der Filter lautet `estw3/signale/+/+`.

**Rationale**: `MqttBroker::Impl::handle` liefert vorhandene Retain-Einträge bei SUBSCRIBE; `run` übernimmt Anwendungstelegramme und wiederholt alle gespeicherten Topics. Durch zwei eindeutige Topics bleiben beide Werte ohne neues Brokerprotokoll gespeichert. Zustand verschwindet mit Brokerende.

**Alternatives considered**: Gemeinsames Topic verdrängt einen Wert. Individuelle Nachlieferung auf demselben Topic braucht neue Anwendungslogik und wurde bei der Klärung zugunsten separater Topics verworfen. Ein Array aus zwei Telegrammen widerspricht dem einzelnen Telegrammobjekt.

## 5. Kapazität und bestehende Schutzgrenzen

**Decision**: Bestehende Grenzen unverändert lassen: 4096 ausstehende Anwendungstelegramme, 1024 unbestätigte QoS-1-Nachrichten pro Client, 1 MiB je Ein-/Ausgabepuffer, 128 Filter und üblicherweise 63 Clients. Ein Feldwert zählt als eine Nachricht.

**Rationale**: N Signale erzeugen 2N Retain-Einträge und 2N Nachrichten je vollständigem Anfangs-/Wiederholungsdurchlauf. Ein vollständig ungepufferter Anfangsburst passt bei leerer Queue für höchstens 2048 Signalpaare; dies ist keine neue zugesicherte Anlagenobergrenze, da der Worker parallel leert. Mehr gespeicherte Werte erhöhen auch die Belastung von QoS-1-Clients; vorhandene Schutzreaktionen bleiben maßgeblich. Keine pauschale Last- oder Skalierungszusage wird erfunden.

**Alternatives considered**: Neue Signalanzahllimits oder pauschale Verdoppelung der Speichergrenzen sind nicht nötig, um den vorhandenen Vertrag umzusetzen. Zu langsame Clients weiterhin nach bestehenden Regeln trennen.

## 6. Vorhandene Regressionen erweitern

**Decision**: Bestehendes Target `estw_mqtt_tests`, CTest-Name `mqtt`, erweitern. `mqtttelegram.cpp` in dieses Target und `estw3` aufnehmen. `signalChanges`, `bindingModes` und `brokerTransport` erhalten beziehungsweise gezielt an neue Topics und Nutzlasten anpassen.

**Rationale**: `tests/mqtt_tests.cpp` enthält bereits einen MQTT-Testclient, temporäre lokale Ports, Signal-Callback-Prüfungen, IPv4-Bindungsarten, Retain, QoS/PUBACK/DUP, Wiederholung, Unsubscribe und Neustart. Mehrere neue Nachrichten müssen vollständig gelesen und bestätigt werden, damit bestehende Protokollprüfungen nicht versehentlich den zweiten Signalwert als DUP oder PING-Antwort interpretieren. Die Regression benötigt keine zusätzliche Testbibliothek und bleibt im vorhandenen 45-Sekunden-Timeout; erforderliche Wartefenster bündeln.

**Alternatives considered**: Eigenes externes Broker-Testsystem wäre eine neue Abhängigkeit. Reine Formattertests würden Retain und Wiederverbindung nicht absichern. Build und Laufzeittests gehören gemäß Projektvorgabe dem Benutzer.

## 7. Quellenabweichung bei VSV

**Decision**: Die bestehende Signalvalidierung unverändert lassen; zulässige Werte laut [signale.md](../../.agents/signale.md#vorsignalgeschwindigkeit) vollständig und unverändert übertragen. Die Formatumstellung führt keine neue Range-Prüfung oder stilles Begrenzen von Zuständen ein.

**Rationale**: `Signal::SetVSV` speichert derzeit einen beliebigen `int`, obwohl die fachliche Quelle 0 bis 16 beschreibt. Dies ist eine vorhandene Abweichung außerhalb der Formatumstellung. Tests des neuen Vertrags verwenden den fachlich zulässigen Bereich; sie behaupten keine bereits vorhandene Zurückweisung beliebiger Werte. Die Serialisierung darf tatsächliche Zahlen nicht unbemerkt verändern.

**Alternatives considered**: Eine Änderung von `SetVSV` könnte Simulationsverhalten beeinflussen und benötigt einen gesonderten fachlichen Änderungsauftrag. Der Istcode wird nicht zur neuen Definition des zulässigen Wertebereichs erklärt.

## Ergebnis

Technische Entscheidungen sind geklärt. Fachliche Topicentscheidung ist bereits in der Spezifikation dokumentiert. Keine offene technische Rückfrage; keine externen Recherchequellen benötigt, da Repositorycode und Projektvorgaben die Entwurfsentscheidungen tragen.
