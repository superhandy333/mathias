# Prüfanleitung: Telegrammformat ablösen

Die Implementierung des [Plans](plan.md) liegt im Quellcode vor. Build und Laufzeittests stehen zum 2026-12-06 noch aus. Build, CMake-Konfiguration und davon abhängige Testläufe führt ausschließlich der Benutzer aus.

## Voraussetzungen

- Windows-Entwicklungsumgebung des Projekts mit vorhandenen C++20-/CMake- und MariaDB-Connector-Abhängigkeiten.
- Feature implementiert; Anwendung und Target `estw_mqtt_tests` vom Benutzer im bestehenden Buildverzeichnis neu gebaut; `ESTW_BUILD_TESTS=ON`.
- Für die automatische MQTT-Regression werden freie temporäre Loopback-Ports verwendet. Ein laufender Broker auf 1883 ist dafür nicht erforderlich.
- Für die manuelle Abnahme eine Simulation mit mindestens zwei Signalen und bekannten IDs; für den produktiven Simulationsbroker Port 1883 freihalten.
- Optional ein bereits verfügbares MQTT-Abonnementwerkzeug oder ein an das neue Format angepasstes Panel. Keine zusätzliche Installation ist Teil dieser Planung.

Vertragsdetails stehen in [contracts/mqtt-signaltelegramme.md](contracts/mqtt-signaltelegramme.md), Zustandsübergänge in [data-model.md](data-model.md). Die Fachquelle bleibt [telegramme.md](../../.agents/telegramme.md).

## Automatische Regression durch den Benutzer

Vom Repositorywurzelverzeichnis nach dem eigenen Build:

```powershell
ctest --test-dir build -R '^mqtt$' --output-on-failure
```

Falls das bestehende Setup ein anderes Buildverzeichnis oder eine Mehrkonfigurationsumgebung nutzt, Verzeichnis beziehungsweise vorhandene CTest-Konfiguration entsprechend übernehmen. Ein erfolgreicher Lauf meldet die bestandene Prüfreihe `mqtt`. Alte, vor Implementierung erzeugte Testprogramme sind kein Nachweis des neuen Vertrags.

| Prüfgruppe | Erwartetes Ergebnis | Bezug |
| --- | --- | --- |
| Zahlen-/JSON-Vertrag | Nur `id`, `action`, optionales `value`; 0 bleibt vorhanden, negative Ganzzahl bleibt unverändert; ohne Parameter fehlt das Feld. | FR-001, FR-002, FR-005 |
| Anfangszustand | Bei erstem Aufruf auch für 0/0 genau zwei Action-Nachrichten. | FR-003, FR-004 |
| Änderungsfilter | Nur HSV geändert: nur /20; nur VSV geändert: nur /21; beide geändert: je einmal; unverändert: keine Änderungsausgabe. | FR-003, FR-004; BEST-002 |
| Signalintegration | Bestehende Signalpfade einschließlich HaGT/reset bleiben fachlich gleich und erzeugen endgültige, tatsächliche Zustände. | BEST-002 |
| Topic-/Filtervertrag | Topicsegmente stimmen mit Nutzlast überein; `/+/+`, `/123/+` und exakte Action-Topics funktionieren; alter Ein-Ebenen-Filter empfängt keine neuen Signalzustände. | FR-006 |
| Retain/Wiederverbindung | Zwei Signale ergeben vier gespeicherte Nachrichten; nach einseitiger Änderung werden aktueller eigener und unveränderter anderer Wert unabhängig nachgeliefert. | FR-007; BEST-003 |
| Wiederholung/QoS | Beide Werte je Signal werden weiter alle fünf Sekunden wiederholt; eigenständige PUBACKs und DUP-Paket-IDs bleiben korrekt. | FR-007; BEST-003 |
| Queuefehler | Aufnahme einer Ausgabegruppe gelingt vollständig oder schlägt ohne verbleibende Teilgruppe/Cachefortschritt fehl. | FR-004, FR-007; BEST-003 |
| Bestehender Brokerbetrieb | Bindungsarten, mehrere lokale Clients, Portkonflikt, Fragmentierung, Keepalive, Unsubscribe und Neustart weiter korrekt; fremdes PUBLISH weiterhin abgewiesen. | BEST-001, BEST-003, BEST-004 |

Die geplanten Erweiterungen lesen und bestätigen alle neuen Nachrichten. Zeitabhängige Negativprüfungen müssen von regulären Wiederholungen und QoS-1-DUP unterschieden werden. Testzeitfenster bündeln, damit der bestehende CTest-Timeout von 45 Sekunden ausreicht. Eine Änderung dieses Timeouts ist nur bei einer konkret gemessenen Notwendigkeit im späteren Implementierungsschritt zu begründen.

## Manuelle Abnahme nach dem Benutzer-Build

1. Simulation öffnen; konfigurierte Brokerbindung und Startmeldung prüfen. `estw3/signale/+/+` abonnieren. Für jedes Signal müssen `/20` und `/21` mit passenden IDs und Actions erscheinen; keine alten Nutzlastfelder und kein gemeinsames altes Topic.
2. Für ein Signal tatsächliche HSV ändern, ohne VSV zu ändern. Vor dem nächsten regulären Wiederholungszyklus erscheint nur die passende Änderung auf `/20`. VSV analog auf `/21` prüfen. Fachlich abgewiesene beziehungsweise unveränderte Anforderungen erzeugen keine zusätzliche Änderungsmeldung.
3. Ein gemeinsames Rücksetzen wirksamer HSV/VSV auslösen. Beide endgültigen Werte müssen je einmal als Änderung eintreffen. Normale Wiederholungen und DUP separat erkennen.
4. Verbindung trennen und mit Clean Session neu abonnieren. Beide zuletzt gespeicherten Werte jedes Signals müssen als Retain-Nachrichten ohne Abwarten des Fünf-Sekunden-Zyklus erscheinen.
5. Selektiv nur `estw3/signale/<id>/20` abonnieren: nur HSV dieses Signals empfangen. `/21` entsprechend für VSV prüfen. Anschließend beide mit `<id>/+` abonnieren und regelmäßige Wiederholung beider Werte beobachten.
6. Simulation schließen und neu öffnen. Der alte Broker beendet seine Verbindungen; der neue liefert die neu initialisierten Zustände. Edit und FS-Edit starten weiterhin keinen Broker und senden keine Zustände.
7. Optional mit zweitem Rechner und konfigurierter LAN-Bindung prüfen. Bestehende Bindungs-/Firewallvorgaben aus [MQTT.md](../../.agents/MQTT.md#netzwerkbindung-und-lan-betrieb) beachten; diese Planung ändert keine Netzwerkfreigabe.

Ein vorhandenes Altformat-SignalPanel muss vor dieser Abnahme entsprechend angepasst sein. Die Anpassung des externen Projekts gehört nicht zu diesem Feature; ein allgemeines MQTT-Werkzeug kann den Versandvertrag unabhängig davon nachweisen.

## Dokumentation und Umfang prüfen

- [Spezifikation](spec.md), [Originalvertrag](../../.agents/telegramme.md) und [MQTT-Beschreibung](../../.agents/MQTT.md#telegrammvertrag) nennen dieselben Actions, Felder und Topics.
- [Dokumentationskatalog](../../.agents/index.md) und [AGENTS.md](../../AGENTS.md) führen zum Fachvertrag und zum Entwurf.
- Änderungen betreffen den geplanten Versandpfad und zugehörige Tests; Signalsetter, öffentliche bestehende Signaturen, Loader, Validatoren und Datenbankschemata bleiben erhalten.
- Keine Umsetzung aller tabellierten Befehle, kein neuer Empfangspfad, keine externe Paneländerung und keine Altformat-Parallelausgabe.

## Prüfergebnisse festhalten

Der Implementierungsabschluss nennt tatsächlich ausgeführte statische Prüfungen getrennt von Benutzer-Build, CTest-Ergebnis und manueller Abnahme. Zum 2026-12-06 sind Dokumentprüfung, Quellen-/Codeuntersuchung, Linkprüfung und Cppcheck ausgeführt; keine Laufzeitabnahme ist als bestanden zu werten. Die Ergebnisse und offenen Benutzeraufgaben sind in [tasks.md](tasks.md#umsetzungsstand-2026-12-06) festgehalten.
