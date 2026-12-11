# Untersuchung und Entwurfsentscheidungen: Elementmarkierungen

Stand 2026-12-06. Repositoryprüfung ohne Build oder Laufzeittest. [spec.md](spec.md) enthält die fachlichen Entscheidungen; maßgebliche Originalquelle ist [telegramme.md](../../.agents/telegramme.md#kommandos-und-meldungen). Diese Untersuchung ergänzt den Entwurf und ersetzt keine Originalquelle.

## 1. Unabhängiger Markierungszustand

**Decision**: `marked`, `GetMarked` und `SetMarked` in `lupe/lupeelement.h/.cpp` für die vorhandene lokale Auswahl erhalten. Eigenes `bool mqttMarked{false}` und additive Methoden `getMqttMarked`/`setMqttMarked` ergänzen. Der neue Setter meldet, ob sich der Zustand tatsächlich änderte. Keine lokalen Auswahlpfade auf diesen Setter umstellen.

**Rationale**: `toggleSimulationSelection` schreibt sämtliche lokalen Markierungen neu. `demarkLupeElemente`, `clearSimulationSelection` und `LupeElement::ExecuteCommand` entfernen lokale Marker. Ein gemeinsames Bool würde Q1 verletzen. Signal und Blindziel erreichen die gemeinsame `LupeElement::init`, sodass ein gemeinsamer zusätzlicher Zustand genügt.

**Alternatives considered**: Ein gemeinsamer Marker mit logischem ODER verschleiert den gemeldeten Zustand; Kopplung an `SimulationSelection` widerspricht der Benutzerentscheidung. Neue Markierungsfelder in Datenbank oder Estw-Projektdatensätzen sind nicht erforderlich.

## 2. Gleichzeitige Darstellung

**Decision**: Eigenen ungefüllten magentafarbenen Rahmen im Elementfeld vorsehen, getrennt vom vorhandenen zentralen grünen Auswahlkreis. Marker auf einem separaten, passend transformierten Node nach dem Aufbau der elementtypspezifischen Symbole anordnen. Bestehende Primitive dürfen ihn nicht verdecken; Rotation, Spiegelung und Sichtbarkeit des Elements berücksichtigen.

**Rationale**: Der vorhandene grüne Kreis bei (50,50) mit Radius 15 und `routeCircle` würden einen weiteren zentralen Kreis überdecken. Vorhandenes `CadNode::add_rect` und `tools::SystemColor::Magenta` reichen aus. Keine Änderung an externen Werkzeugbibliotheken nötig.

**Alternatives considered**: Neue Bitmap oder Bildgenerierung ist für einen vorhandenen CAD-Marker unnötig. Reine Farbänderung desselben Kreises kann die vier Kombinationen beider unabhängigen Zustände nicht eindeutig darstellen.

## 3. Begrenzter Kommandoempfang

**Decision**: Nur PUBLISH für `estw3/elemente/<id>/1` mit QoS 0 oder 1, RETAIN=0, Action 1 und value 0/1 akzeptieren. Eingaben in einem eigenen internen Modul `mqttmarking.h/.cpp` prüfen. Der Netzwerkthread legt ausschließlich Wertdatensätze in einer mutexgeschützten FIFO ab; die GUI holt diese über eine additive Brokerfunktion ab. Eingangstelegramme weder als Zustandsmeldungen speichern noch an Abonnenten weiterleiten.

**Rationale**: `MqttBroker::Impl::handle` lehnt bislang sämtliche PUBLISH-Nachrichten ab. Ein gezielter neuer Zweig erhält übrige Protokollregeln. Die ausdrücklich genehmigte Ausnahme erlaubt bestehende anonyme Clients für Action 1; keine zusätzliche Anmeldung und keine anderen Befehle freigeben.

**Alternatives considered**: Ein beliebiger PUBLISH-Relay würde Kommandos und Meldungen vermischen. Direkter GUI-Callback aus dem Worker verletzt Threadvorgaben und erschwert sicheres Schließen.

Technische Grenzen des neuen Pfads: höchstens 512 Byte JSON-Nutzlast, höchstens 64 Byte Kommandotopic, 4096 ausstehende Eingangsereignisse einschließlich Diagnosen. Bestehende 1-MiB-Puffer-/Client-/Ausgangslimits bleiben unverändert. Diagnosegründe werden als begrenzte eigene Fehlercodes geführt, ohne beliebige Nutzlasten in Fehlermeldungen zu kopieren. Ist die FIFO voll, wird das Kommando nicht angenommen, der Client getrennt und ein sättigender Überlaufzähler für die nächste UI-Abholung erhöht; dafür keine unbeschränkte zweite Fehlerqueue anlegen.

## 4. JSON- und ID-Prüfung

**Decision**: Bereits im Projekt verwendetes `../../tools/json.hpp` (lokal vorhanden, nlohmann JSON 3.12.0) unverändert wiederverwenden. Genau ein flaches JSON-Objekt mit genau den Feldern `id`, `action`, `value` verlangen. Doppelte/zusätzliche Schlüssel, verschachtelte Werte und nicht ganzzahlige Zahlendarstellungen ablehnen. Parsercallback begrenzt Struktur und erkennt doppelte Schlüssel vor einer stillen Überschreibung. Erst nach geprüften Zahlenbereichen nach `int` konvertieren.

**Rationale**: `configsettings.cpp` benutzt bereits dieselbe Headerbibliothek. Größenbegrenzung vor dem Parser und flache Struktur vermeiden unbegrenzte Arbeit. Bool, String, null und 1.0 sind keine zulässigen JSON-Ganzzahlparameter. Signed/unsigned JSON-Zahlen vor Konvertierung gesondert auf den C++-int-Bereich prüfen; gültige bestehende IDs sind ungleich 0, nicht pauschal nur positiv.

**Alternatives considered**: Reguläre Ausdrücke oder einfache Suchoperationen sind kein geeigneter JSON-Parser. Eine neue Bibliothek oder Änderungen am gemeinsamen JSON-Header sind nicht nötig. Ungeprüftes `.get<int>()` kann übergroße Zahlen falsch übernehmen.

ID im Topic in kanonischer dezimaler Schreibweise gemäß `std::to_string(id)` prüfen; keine führenden Nullen, Pluszeichen oder Wildcards. Topic und Nutzlast müssen übereinstimmen. Nach abgeschlossener Elementinitialisierung wird dem Broker eine unveränderliche Kopie der IDs vorhandener Signale und Blindziele übergeben; vorher bleibt Kommandoannahme gesperrt. Der UI-Thread löst die ID vor Anwendung zusätzlich gegen seine aktuellen Elemente auf.

## 5. Empfangs-QoS und Duplikate

**Decision**: QoS 1 erst nach erfolgreicher Aufnahme bestätigen. PUBACK bestätigt ausschließlich Transportannahme, nicht GUI-Ausführung. Bei syntaktischer/fachlicher Aufnahmeablehnung Diagnose und Verbindungsende ohne positives PUBACK. QoS 2 und RETAIN-Kommandos ablehnen. Pro Clientverbindung akzeptierte eingehende Paket-IDs in einer festen `std::bitset<65536>` merken: DUP=1 mit bereits angenommener ID wird nur erneut bestätigt; DUP=0 ist ein neuer Auftrag und darf die ID wiederverwenden. Paket-ID 0 ist unzulässig. Nach Verbindungsende wird die Historie verworfen; sie bleibt bei Simulationsreset innerhalb derselben Verbindung erhalten.

**Rationale**: Idempotentes Setzen allein verhindert kein Zurückspielen nach einem dazwischenliegenden Gegenkommando. Die feste Bitmenge benötigt 8 KiB je Client und wächst nicht. Ausgangs-QoS verwendet weiterhin die getrennte vorhandene Inflight-Map. Duplikate vor Reset dürfen nach Reset keine alten Markierungen erneut anwenden.

**Alternatives considered**: Unbegrenzte Speicherung ganzer Eingangsnachrichten ist unnötig; ein kurzer LRU-Verlauf würde bei späteren DUP-Nachrichten die zugesagte Erkennung verlieren. Eine neue sitzungsübergreifende Befehls-ID ist nicht beauftragt. Gleiche Paket-ID in neuer Verbindung wird nicht als globaler Wiederholungsnachweis interpretiert.

## 6. UI-Übergabe, Reset und Schließen

**Decision**: Nach vollständiger Initialisierung einen eigenen `WindowTimer` im Simulationsmodus mit 50 ms Intervall einsetzen; pro Tick höchstens 64 Ereignisse entnehmen. Der bestehende 1000-ms-ESTW-Timer und der 125-ms-Weichenanzeigetimer behalten ihre Aufgaben. Der UI-Timer führt ID-Auflösung, Zustandsänderung, Darstellung und Diagnose aus. Reentranz sowie Verarbeitung während Reset-/Schließbestätigungen explizit sperren.

**Rationale**: `WindowTimer` benutzt WM_TIMER auf dem Fensterthread. Modale MessageBox-Schleifen können Timer weiterhin ausführen; deaktivierte Besitzerfenster reichen als Sperre nicht. Der Broker startet derzeit vor `estwInit`, daher darf seine Annahme erst danach freigegeben werden.

Reset erhält eine neue Empfangsgeneration und verwirft davor angenommene, noch nicht ausgeführte Kommandos. Nach der Resetgrenze angenommene Kommandos sind neue Aufträge. Der UI-Batch trägt die Generation und wird vor Anwendung geprüft. Brokerseitige DUP-Historie bleibt bestehen. Reset löscht alle eigenen MQTT-Marker und meldet tatsächliche Änderungen. Bei „Nein“ im Bestätigungsdialog werden keine Generation oder Markierungen verändert.

Beim bestätigten Schließen Annahme sperren, Empfangstimer stoppen, ausstehende Ereignisse verwerfen und Broker ausdrücklich stoppen/joinen, bevor Elemente oder ToolForm zerstört werden. `mqttBroker` würde aufgrund der bisherigen Memberreihenfolge sonst erst nach den Elementen zerstört. Keine Netzwerkcallback-Captures von LupeForm einführen.

**Alternatives considered**: Polling nur alle 1000 ms reagiert unnötig spät; Wiederverwenden des Weichenanimationstimers mischt unabhängige Aufgaben. Brokerneustart bei jedem Reset unterbricht vorhandene Panelverbindungen und ist nicht nötig.

## 7. Meldung und Ressourcenfehler

**Decision**: Bestehende numerische Telegrammserialisierung wiederverwenden und einen eigenen Element-Topichelfer ergänzen. Initial für alle vorhandenen Signale und Blindziele Action 2 mit 0 senden, danach jede wirksame Änderung einmal melden. Lokale Auswahländerungen senden keine Markierungsmeldung. Retain und Wiederholung verwenden die bestehende topicbasierte Workerlogik; unveränderte Kommandos erzeugen keine zusätzliche Änderungsausgabe.

**Rationale**: Eine zusätzliche Signalmodelländerung oder ein eigener Timer für Meldungswiederholung ist nicht nötig. Bei N Elementen und S Signalen entstehen N zusätzliche Retain-Einträge zu den bestehenden 2S Signalwerten.

Scheitert die Ausgabeaufnahme, wird der Fehler diagnostiziert und der aktuelle Zustand der betroffenen vorhandenen ID für erneuten Versand im UI-Thread vorgemerkt. Diese Wiederholungsmenge ist durch die vorhandenen Signale und Blindziele begrenzt. Im Normalbetrieb wird jede Änderung einzeln gesendet; unter Ressourcenerschöpfung wird kein erfolgreicher Versand behauptet, und der letzte tatsächliche Zustand wird nach Freigabe erneut angeboten. Reset entfernt veraltete vorgemerkte Werte und bietet die aktuellen Nullzustände an. Die bestehenden Ausgangslimits werden nicht pauschal erhöht.

**Alternatives considered**: Vollständiges Relais des Eingangskommandos würde einen gewünschten statt tatsächlichen Zustand melden. Ohne vorgemerkten Neuversuch könnten nach einer vollen Ausgangsqueue dauerhaft veraltete Retain-Werte wiederholt werden. Unbegrenzte Speicherung jeder Änderung ist nicht beauftragt.

## 8. Regression und Integration

**Decision**: `tests/mqtt_tests.cpp` für Parser, Empfang, QoS-Duplikate, Überlauf und Meldungen erweitern. Eigenes kleines Target `estw_mqtt_marking_tests` mit CTest-Name `mqtt_markierung` für gemeinsamen Marker/GUI-Übergabe anlegen; dort Signal und Blindziel als Positivfälle und Gleis, Weiche und Auflöseelement als Negativfälle mit den vorhandenen CAD-/WindowTimer-Hilfen prüfen. Bestehende Auswahl-/Verarbeiten-Regressionsfälle in `tests/fahrstrassen_tests.cpp` unverändert mitprüfen. CMake nur targetbezogen ergänzen.

**Rationale**: Die bisherigen MQTT-Tests linken keine Lupen-/CAD-Darstellung, die MRDB-Tests wiederum keine vollständige LupeForm. Ein fokussiertes Target kann Primitive und Fensterthread-Verarbeitung prüfen, ohne die gesamte Datenbank-UI einzubeziehen. `tests/weiche_melder_tests.cpp` zeigt die vorhandene Primitive-Inspektion; `tests/fahrstrassen_tests.cpp` zeigt eine Nachrichtenschleife für WindowTimer.

**Alternatives considered**: Sämtliche GUI-Abhängigkeiten in den bisherigen Netzwerktest aufzunehmen würde die vorhandene Isolation aufheben. Komplette LupeForm-Abnahme bleibt zusätzlich manuell beim Benutzer; ein ausgelagerter produktiver UI-Adapter darf gemeinsame Logik testbar machen, ohne öffentliche Testschalter einzuführen.

## Ergebnis

Alle fachlichen Entscheidungen liegen vor. Technische Entscheidungen sind anhand des vorhandenen Codes getroffen; keine offene Rückfrage und keine neue externe Laufzeitabhängigkeit. Build und sämtliche davon abhängigen Prüfungen bleiben beim Benutzer.
