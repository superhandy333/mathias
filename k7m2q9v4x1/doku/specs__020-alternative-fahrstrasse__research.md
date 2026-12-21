# Recherche: Alternative Fahrstraße erhalten

Bezug: [Spezifikation](spec.md), [Plan](plan.md).

## Quellen und Untersuchungsumfang

Am 2026-12-21 wurden die in der [Spezifikation](spec.md#verwendete-quellen) genannten Originalabschnitte, Feature 019/018/017/013, Datenstrukturen, Validierung und Laden sowie die betroffenen Produktions- und Testpfade gelesen. Die gezielte technische Untersuchung wurde durch einen nur lesend arbeitenden Rechercheagenten gegengeprüft. Keine Anwendungscodeänderung und kein Build-/Laufzeittest in dieser Planungsphase.

## R1 – Ursache des Verlusts der Alternative

**Decision**: Den Auswahlabgleich zentral korrigieren. `resolveSimulationRouteChoice` bleibt der Erstwahlresolver; ein projektinterner Abgleich verwendet eine noch gültige konkrete Wahl weiter.

**Rationale**: `LupeForm::refreshSimulationRouteChoice()` ermittelt bisher immer erneut die Standard-/Erstwahl. Aufrufer sind der Abgleich nach `ShowContextMenu`, `button_verarbeiten_click` und `applySimulationSelectionChanges`, auch bei leerer Änderungsliste. Damit können Menüende, idempotentes K1 oder ignorierter dritter Klick eine Alternative überschreiben. `selectSimulationRoute` und die grundsätzliche Vorschauumschaltung sind bereits vorhanden.

**Alternatives considered**: Nur den Abgleich vor Verarbeiten entfernen würde den Menüende- und K1-Fehler erhalten. Sämtliche Auswahlabgleiche entfernen würde das Erkennen ungültiger Endpunkte schwächen. Gespeicherte ID später erneut aus dem Standard ermitteln widerspricht FR-007/FR-008.

## R2 – Abgleichvertrag und Gültigkeit

**Decision**: Ergänzen einer projektinternen reinen Funktion `reconcileSimulationRouteChoice(selectedElementIds, routes, previousChoice)` mit Rückgabe `std::optional<SimulationRouteChoice>`. Ein Wert enthält einen regulären vorhandenen Auswahlzustand; `nullopt` bedeutet ausschließlich: Die konkrete Wahl desselben Endpunktpaars ist ungültig geworden und darf nicht durch eine Erstwahl ersetzt werden. Die LupeForm verwirft dann die Auswahl über den bestehenden Clear-Pfad. Keine neue persistierte Entität, kein zusätzliches Manuell-Flag. Präzisierung U1: Bei unverändertem Paar hat die ungültig gewordene konkrete Wahl auch ohne verbleibende Kandidaten `nullopt` als Ergebnis. `Empty` ist der neuen vollständigen Auswahl ohne Treffer vorbehalten; der Standardkonflikt behält den im Datenmodell festgelegten Vorrang.

**Rationale**: Für denselben ungeordneten Satz von zwei Endpunkt-IDs ist eine vorhandene gültige ID maßgeblich. Eine gültige automatisch erzeugte Wahl darf ebenso erhalten bleiben. Start/Ziel des Ergebniszustands stammen aus genau diesem Kandidaten. Neue/aufgehobene Auswahl, fehlende ID und Standardkonflikt müssen unterschieden werden. Bei unverändertem Paar und weiter vorhandener konkreter Wahl werden nur Kandidaten und Gültigkeit geprüft; eine Standard-/Erstwahl wird nicht ausgeführt. Kandidatenermittlung soll intern zwischen Erstwahl und Abgleich geteilt werden, ohne die bestehende Matching-Reihenfolge oder Richtungsregeln zu ändern.

**Alternatives considered**: Ein zusätzlicher Enum-Wert würde jeden bestehenden Switch-/Zustandsverbraucher erweitern. Ein boolesches Manuell-Flag verdoppelt ableitbaren Zustand. Ein einzelner bevorzugter ID-Parameter ohne Bezug zum vorherigen Paar könnte eine alte Wahl über Abwahl und neue Auswahl hinweg wiederherstellen. `nullopt` darf nicht als Aufforderung zu einer Ersatzwahl behandelt werden.

## R3 – Bestehende Vorschau, Menü und Farben

**Decision**: `simulationRouteMenuItems`, `selectSimulationRoute`, `createSimulationRoutePreview` und den Vorschau-/Farbpfad der LupeForm weiterverwenden. Vorhandenes Verhalten nur ändern, wenn die neuen Sequenzprüfungen eine konkrete Abweichung belegen.

**Rationale**: Die Menügruppe wird bereits unabhängig vom statischen SB-Filter am fachlichen Start eingefügt, mit Bezeichnung, Häkchen und Standardzusatz. `applySimulationRouteChoice` setzt die neue komplette Projektierung, deaktiviert zuvor aktive, nicht mehr benötigte Elemente und setzt auch bei gemeinsamen Elementen neue Strangauswahlen. Grün/Blau stammen aus 019 FR-015; numerische Farben werden nicht neu definiert. Ein unveränderter gültiger Zustand benötigt keine unnötige Vorschau-Neuanwendung.

**Alternatives considered**: Neuaufbau des Renderers, Umklassifizierung statischer Befehle oder neue Stammdaten erweitern den Auftrag ohne Nutzen. Vergleich nur der Element-ID-Menge wäre bei A+B/A+C-Wechsel falsch; Vergleich muss ausgewählte Route und Vorschauverlauf berücksichtigen.

## R4 – Verarbeitung und Zulassung

**Decision**: Nach gültigem Abgleich unverändert die ausgewählte ID an `Estw::requestFahrstrasseWithResult(routeId)` übergeben. Weder Endpunkt-Überladung noch ein Zulassungstest zur Auswahl der Alternative verwenden. Ergebnis und Clear-Pfad bleiben erhalten.

**Rationale**: Die ID-Überladung führt bereits zu `Fs::requestActivationWithResult()` mit bestehender Strukturprüfung, einmaliger Zulassung und Zustandsfortsetzung. Der Fehler liegt vor dieser Übergabe. Bei Ablehnung von B darf A auch dann nicht angefordert werden, wenn A zulässig wäre.

**Alternatives considered**: Ein separater Einschaltmechanismus oder Vorabzulassung in der Oberfläche würde Betriebsregeln duplizieren und kann deren Reihenfolge verändern.

## R5 – Wirksame Regression statt ausschließlich Clear-Prüfung

**Decision**: Reine Abgleichfälle in `tests/fahrstrassenauswahl_tests.cpp`, vollständige Produktions-LupeForm-Sequenzen im bestehenden `tests/fahrwegvorschau_integration_tests.cpp`. Den vorhandenen Friend `LupeFormPreviewTestAccess` ausschließlich im Test um Abgleich-/Modellbeobachtungen ergänzen. Keine öffentliche LupeForm-Test-API.

**Rationale**: `routeSelectionIntegration` prüft bereits alternative Vorschau und Clear nach Verarbeitung, jedoch nicht die tatsächlich angeforderte Route. Die bisherige Fixture verwendet fehlende Programmfallfreigaben und belegt damit nur Ablehnung. Neue valide Fixtures benötigen alle Pflichtrollen, passende Elementtypen und Programmfälle sowie konsistente Fahrwege. Positive Fälle müssen nach dem echten Buttonhandler nur die letzte gewählte Route eingeschaltet finden. Negative Fälle müssen B-spezifische Diagnose und inaktive zulässige Alternative A belegen. Dazu den bestehenden Friend um Zugriff auf den tatsächlichen Abgleich und auf die vorhandenen ESTW-Fahrstraßen/Commandline erweitern; Beobachtung statt separatem Fake-Einschaltmechanismus.

**Alternatives considered**: Nur Helpertests würden die ursprüngliche Aufrufkette nicht erfassen. Nur prüfen, dass nach Verarbeitung alles leer ist, kann trotz Anforderung der falschen Route grün bleiben. Native Popupautomatisierung als einzige Prüfung ist im vorhandenen Setup unzuverlässig.

## R6 – Laufzeitumgebung und Sichtprüfung

**Decision**: Vorhandene CMake-/CTest-Ziele und den bestehenden Friend-Test wiederverwenden. Echte Popupbedienung und visuelle Ergebnisse separat manuell abnehmen. Laufzeitprüfungen erfolgen erst bei Implementierung.

**Rationale**: `fahrwegvorschau_integration` bindet echte Produktionsquellen ohne `main.cpp` ein und benötigt Win32, GDI+, MariaDB-Connector-DLL sowie MQTT-Loopback Port 1883. CTest führt es bereits seriell mit Ressourcensperre `mqtt1883` und Timeout 120 aus. Ein fremder Broker wird nicht beendet; ein Portkonflikt ist ein Umgebungsblocker. Friend-Sequenztests belegen den Abgleich, aber nicht `TrackPopupMenu` oder die sichtbare Menüposition.

**Alternatives considered**: Neues Testziel oder Framework sind nicht nötig. Historische Prüfstände von 019 dürfen die neue Regression nicht ersetzen.

## R7 – Expliziter Nachweis ohne Vorabzulassung (E1)

**Decision**: Den vollständigen Betriebswertvergleich durch einen dokumentierten transitiven Produktionspfadnachweis in `quickstart.md` ergänzen. T012 erstellt diesen Nachweis für Auswahl, Alternativwechsel und unveränderte Abgleiche; T029 prüft ihn gegen den finalen Code. Dafür werden keine öffentliche Test-API und keine Zähler in der Betriebslogik eingeführt.

**Rationale**: Ein erfolgloser Zulassungsaufruf kann ohne Betriebszustandsänderung enden. Unveränderte Werte beweisen deshalb allein nicht die Forderung aus FR-009/SC-005. Der zusätzliche Nachweis muss tatsächliche Aufrufpfade einschließlich indirekter/virtueller Aufrufe berücksichtigen und ihre Fundstellen benennen; eine reine Textsuche nach Funktionsnamen genügt nicht. Vor Verarbeiten darf kein solcher Pfad zur zentralen Anforderung oder Zulassungsprüfung führen. Unabhängige Betriebsereignisse und reguläre Kontextbefehle werden als getrennte Auslöser ausgewiesen.

**Alternatives considered**: Laufzeitzähler in ESTW/Fs oder eine neue öffentliche Testinstrumentierung würden den Änderungsumfang vergrößern. Nur Betriebswerte zu vergleichen oder einen pauschalen Satz „keine Vorabzulassung“ zu protokollieren schließt die Nachweislücke nicht. Kann ein Aufrufpfad nicht aufgelöst werden, bleibt dieser Nachweis offen.

## Ergebnis

Alle technischen Entscheidungen sind getroffen. Keine offenen Klärungspunkte, keine neuen externen Abhängigkeiten, keine Migrationen. Die bestehenden Quellenkonflikte werden wie in der Spezifikation durch die ausdrücklichen Regeln von Feature 019 eingeordnet.
