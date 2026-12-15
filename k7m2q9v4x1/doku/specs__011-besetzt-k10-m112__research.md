# Research: K10/M112 – Belegungsänderungen

**Datum**: 2026-12-14 | **Status**: Entwurfsentscheidungen umgesetzt und automatisiert geprüft

Die fachlichen Quellen und Abweichungen stehen in [spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich). Diese Untersuchung ergänzt den Plan und ersetzt keine Originalquelle. Zwei lesende Research-Aufträge untersuchten MQTT sowie Belegungsmodell und Regressionen. Alle offenen technischen Fragen sind nachfolgend aufgelöst; externe Bibliotheken oder neue Protokolle werden nicht eingeführt.

## 1. Gemeinsamen Belegungszustand beobachten

**Decision**: `EstwElementInitData` in `estw/element.h` am Ende um einen optionalen `onBesetztChanged`-Callback vom Typ `std::function<void(bool)>` ergänzen. `setBesetzt` vergleicht den bisherigen Zustand mit dem übernommenen Zustand und benachrichtigt genau einmal bei Änderung. Basis-Reset setzt die Belegung über denselben Änderungspfad frei. Signaturen vorhandener Setter und Getter bleiben erhalten.

**Rationale**: `EstwElement::setBesetzt` und `EstwElement::reset` in `estw/element.cpp` sind die einzigen gefundenen Schreibstellen. Gleis, Weiche und Signal erben diesen Zustand, Blindziel und Auflöseelement über Gleis. Ihre Reset-Ketten rufen den Basisreset. Das deckt K10, interne Setter und Reset ohne zusätzliche Zustandskopie ab. Ein leerer Callback erhält bisherige Modellnutzung. Die additive projektinterne Init-Erweiterung ist auf die beauftragte Änderungsmeldung begrenzt; keine exportierte Schnittstelle oder Fremdbibliothek wird geändert.

**Alternatives considered**: Polling im Lupe-Timer übersieht frei → besetzt → frei innerhalb eines Takts. Meldung ausschließlich nach K10 verfehlt interne Änderungen. Fünf eigene Setter/Callbacks würden denselben Zustand mehrfach abbilden. Eine private Umgestaltung des bisher geschützten Feldes ist für diese Änderung nicht erforderlich; bei Umsetzung Schreibstellen nochmals suchen.

## 2. Callback in allen fünf Produktionspfaden verdrahten

**Decision**: Das vorhandene `initMqttElement` in `LupeForm::createLupeElementFromData` verbindet den neuen Callback im Simulationsmodus mit `mqttdetail::makeElementStateCallback`, `besetztReportAction=112` und `MqttBroker::publish`. Boolean wird zu Ganzzahl `0/1`. Vorhandene Fehlerdiagnose über `showSimulationMessage` weiterverwenden. Keine initiale M112 bei Erzeugung eines unveränderten freien Elements senden.

**Rationale**: Alle fünf Laufzeitelementtypen durchlaufen diesen gemeinsamen Initialisierer. Bestehende M106-Verdrahtung liefert das Muster. `LupeElement` (BES-Menükommando 3) und `LupeWeiche` (BES-Menükommando 13) verwenden bereits `setBesetzt`. Der gemeinsame Versandadapter fängt Serialisierungs-/Publish-Ausnahmen ab und ermöglicht Tests desselben Fehlerpfads. Die bestehenden Anfangsausgaben anderer Actions bleiben bestehen.

**Alternatives considered**: Fünf kopierte Verdrahtungen erhöhen die Gefahr, Blindziel/Auflöseelement zu vergessen. Ein neuer Broker-/Belegungsdienst oder neuer boolescher MQTT-Modellzustand ist unnötig.

## 3. K10 durch alle Empfangsstufen führen

**Decision**: In `mqttmarking.h/cpp` `besetztAction=10` und `ElementCommandAction::Besetzt` ergänzen; Topic-Whitelist, notwendiger Parameter, strikte Ganzzahl-/0/1-Prüfung und Action-Abbildung erweitern. Ein projektinterner `applyBesetztCommand(EstwElement &, int) -> bool` in denselben Dateien prüft den Wert und ruft `setBesetzt(value == 1)`. Er gibt für gültige Werte auch bei Nulländerung Erfolg zurück. Lupe-Dispatcher und Tests verwenden denselben Helfer.

**Rationale**: `parseElementCommand` ist bereits der strikte gemeinsame Parser. Der Helfer verhindert einen im Test nachgebauten Dispatcher und braucht keinen neuen öffentlichen Broker-Testschalter. `LupeForm::processMqttMarkingEvents` behandelt Besetzt vor dem Weichen-Fallback, sucht typunabhängig über `estw.getEstwElementById` und aktualisiert nach erfolgreicher Anwendung mit `lupeWork`. Vorhandene Modus-, Pausen-, Reentranz- und Generationprüfungen bleiben wirksam.

**Alternatives considered**: Ein separater Parser oder ein direkter Netzwerkzugriff auf Elemente verletzt die bestehende Threadgrenze. Ein Routing über `Weiche` würde vier Typen ausschließen. Eine vollständige Dispatcher-Neustrukturierung ist nicht erforderlich.

## 4. ID-Freigabe und M999 vollständig erweitern

**Decision**: `MqttBroker::Impl::handlePublish` verwendet für K10 dieselbe `allElementIds`-Menge wie K6. Bestehende Freigabe-Overloads und deren Vereinigung zur Erkennung unbekannter IDs erhalten. In `mqtttelegram.cpp` sowohl `commandActionNumber` als auch die bisher auf 1..8/13 begrenzte Prüfung in `serializeRejection` um 10 ergänzen. M999 bleibt im vorhandenen `ResponseQueue`-Pfad.

**Rationale**: Parserfreigabe allein genügt nicht: Ohne Mapping und Serializerfreigabe wäre `command_action=10` nicht sendbar. Die Trennung von Transportannahme und fachlicher Ablehnung aus Feature 010 ist bereits implementiert und wird nur für die neue Action geöffnet. QoS 0/1, PUBACK, bestätigte Eingang-DUPs, Diagnoseüberlauf und Antwortgeneration bleiben unverändert.

**Alternatives considered**: Neue unbekannte-ID-Antworten oder Zurückweisen auf Transportebene widersprächen BEST-006. M999 als normales retained `publish` wäre falsch.

## 5. Retain ohne periodischen Versand

**Decision**: M112 verwendet die vorhandene FIFO-Ausgangsqueue mit maximal 4096 Einträgen. Den historisch benannten `isWeichenStateTopic`-Filter in `mqtttelegram.cpp` um das kanonische Elementtopic `/112` ergänzen. Der Name bleibt in dieser begrenzten Änderung erhalten.

**Rationale**: `MqttBroker::publish` reiht ein; der Worker liefert alle Nachrichten in Reihenfolge und setzt `retained[topic]` auf den letzten Wert. Die Fünf-Sekunden-Schleife lässt ausschließlich Topics dieses Filters aus. Ohne Ergänzung würde M112 unzulässig periodisch wiederholt. `tests/mqtt_tests.cpp::weicheContract` behauptet bisher ausdrücklich, `/112` sei kein solcher Zustand; diese alte negative Assertion wird ersetzt, keine übrigen Kanonizitätsprüfungen entfernt.

**Alternatives considered**: Coalescing pro Element würde Zwischenwechsel verlieren. Eine eigene Belegungsqueue, periodische Publikation oder unbeschränkte Pufferung sind nicht erforderlich beziehungsweise unzulässig. Bestehende MQTT-QoS-1-DUP-Ausgaben sind Transportwiederholungen, keine neue Zustandsänderung.

## 6. Reset und Sitzungsende unterscheiden

**Decision**: Die bestehende Reihenfolge im bestätigten `button_reset_click` erhalten: Empfang pausieren, `resetMarkingCommands`/Generationwechsel, Auswahl-/Markierungsreset, `estwReset`, Pause aufheben. Das Freisetzen eines zuvor besetzten Elements erzeugt dabei M112. Keine pauschale Unterdrückung des neuen Callbacks bei `markingPaused` einführen. Simulationsende stoppt Empfang und zerstört Broker und Laufzeitobjekte entsprechend bestehendem Lebenszyklus.

**Rationale**: Die Pause sperrt Kommandobearbeitung, nicht echte Reset-Änderungsmeldungen. `resetMarkingCommands` invalidiert Kommandos/M999, löscht aber nicht automatisch generische Zustandsqueue oder Retain. Innerhalb derselben Simulation darf eine vor Reset eingereihte Belegungsmeldung vor der neuen Freimeldung ausgeliefert werden. Beim Schließen gibt es keine Übernahme in die nächste Sitzung. Bereits an Clientpuffer übergebene Pakete werden nicht zurückgerufen.

**Alternatives considered**: Den ganzen Broker bei Reset neu starten würde bestehende Sitzungs- und Retainregeln ändern. Ausgangstelegramme bei Reset nur für M112 nachträglich zu löschen könnte bestätigte Änderungen verschlucken.

## 7. Prüfaufbau und Build

**Decision**: `tests/mqtt_tests.cpp` um K10-Vertrag/Transport/M999 und echte Modell-zu-Broker-Fälle ergänzen. Für die fünf Typen im bestehenden `estw_mqtt_tests`-Ziel zusätzlich `estw/gleis.cpp`, `estw/blind.cpp`, `estw/aufloese.cpp` linken. Bestehende Zug-/Rangierstraßen- sowie Melderregressionen verwenden. K10-Verlust/Wiederkehr der Belegung an vorhandener Zugstraßenfixture über denselben Anwendungspfad prüfen; benötigte `mqttmarking.cpp`-/`mqtttelegram.cpp`-Quellen für dieses Ziel nur ergänzen, soweit diese Tests den Helfer verwenden.

**Rationale**: Die MQTT-Tests verwenden bereits Raw-MQTT-Clients, temporäre lokale Ports, Adapter-Fehlerinjektion und deterministische Queuegrenzprüfungen. Kein neuer Testprozess oder externer Broker ist erforderlich. Vorhandene Belegungsregressionen in `tests/zugstrassen_tests.cpp` prüfen Belegung verschiedener Rollen und Überwachungsverlust. `CMakeLists.txt` setzt das MQTT-Timeout derzeit auf 120 s; zusätzliche Wartefenster möglichst mit vorhandenen elfsekündigen Beobachtungen teilen und erst bei begründetem Zeitbedarf das Zieltimeout anpassen.

**Alternatives considered**: Nur Serializertests belegen weder fünf Typen noch Produktionstransport. Nur manuelle UI-Prüfung wäre für Nulländerung, Reihenfolge und Überlauf unzureichend. Keine pauschale Änderung der gesamten Testsuite.

Separater Buildpfad `build/feature011` vermeidet eine möglicherweise belegte `build/estw3.exe`. Die vorhandenen Clang-/Ninja-/RC-Dateien wurden lesend als vorhanden geprüft; Befehle und Abnahme stehen in [quickstart.md](quickstart.md). In diesem Planungslauf wurden kein Build und keine Laufzeittests ausgeführt. Historische Feature-010-Prüfungen belegen ausschließlich deren damaligen Stand.


## Umsetzungsabgleich 2026-12-14

Die oben beschriebenen Untersuchungsbefunde beziehen sich auf den Stand vor Umsetzung. Callback/Reset, gemeinsame Lupe-Initialisierung, Parser/Anwendung, ID-Routing, M999-Wiremapping und der M112-Nichtperiodikfilter sind nun ergänzt. Die Fünf-Typen-, lokalen BES-/Reset-, MQTT-, Fehler- und Fahrstraßenregressionen bestehen; [Prüfstand](quickstart.md#abschließender-prüfstand-2026-12-14). Kein neuer Broker, keine Persistenzmigration, keine Änderung der fachlichen Fahrstraßenlogik. Das gemeinsame Elf-Sekunden-Fenster wurde für den M112-Nichtperiodiknachweis genutzt; das Zieltimeout blieb unverändert. Die Ausnahme eines beendeten Publishers wird am gemeinsamen Versandadapter injiziert, ohne Zugriff auf zerstörte Objekte. Die externe/UI-Abnahme ist offen.
