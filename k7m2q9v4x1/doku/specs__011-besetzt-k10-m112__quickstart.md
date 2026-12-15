# Quickstart: K10/M112 prüfen

**Datum**: 2026-12-14 | [Vertrag](contracts/mqtt-k10-m112.md) | [Datenmodell](data-model.md)

## Voraussetzungen

Windows mit vorhandener Clang-/Ninja-/RC-Toolchain und den Projektabhängigkeiten. Die drei unten angegebenen Tooldateien wurden bei der Planung lesend als vorhanden geprüft. Kein externer Broker nötig: automatisierte MQTT-Fälle verwenden temporäre lokale Ports. Für sichtbare Abnahme ein Projekt mit bekannten IDs für Gleis, Weiche, Signal, Blindziel und Auflöseelement sowie eine sicher unbekannte Nichtnull-ID verwenden. Der Port der Simulation muss frei sein; vorhandene Bindung im Setup beachten.

Die folgenden Build-/Testbefehle dienen der Wiederholung der Agentenprüfung. K10/M112 sind umgesetzt; die tatsächlich ausgeführten Ergebnisse stehen im abschließenden Prüfstand unten. Eine externe/UI-Abnahme ist damit nicht automatisch erklärt.

## Separater Build und automatisierte Laufzeittests

```powershell
Set-Location 'D:\csharp\CPP\estw\estw3'
cmake -S . -B build/feature011 -G Ninja `
  '-DCMAKE_MAKE_PROGRAM=D:/Programme/Ninja/ninja.exe' `
  '-DCMAKE_CXX_COMPILER=C:/Program Files/LLVM/bin/clang++.exe' `
  '-DCMAKE_RC_COMPILER=C:/Program Files/LLVM/bin/llvm-rc.exe' `
  '-DCMAKE_CXX_FLAGS_DEBUG=-O0' -DESTW_BUILD_TESTS=ON
cmake --build build/feature011 --parallel 4 --target `
  estw3 estw_mqtt_tests estw_mqtt_marking_tests estw_weiche_melder_tests `
  estw_aufloese_melder_tests estw_rangierstrassen_tests estw_zugstrassen_tests `
  estw_validation_tests
ctest --test-dir build/feature011 `
  -R '^(mqtt|mqtt_markierung|weiche_melder|aufloese_melder|rangierstrassen|zugstrassen|validation)$' `
  --output-on-failure
```

Jeden Schritt nur nach erfolgreichem Abschluss des vorherigen ausführen. Erwartung: vollständiger Anwendungs- und Testbuild erfolgreich, sieben CTests bestanden. `build/feature011` verhindert, dass eine möglicherweise laufende `build/estw3.exe` überschrieben wird. Kein vorhandener Buildcache wird umkonfiguriert und kein Compiler in `CMakeLists.txt` festgelegt. Bei Laufzeitsystem-/DLL-Problemen das vorhandene Projektsetup verwenden und den konkreten Fehler dokumentieren; keine fremden Tools verändern.

Das bisherige MQTT-Testtimeout ist 120 Sekunden; zusätzliche zeitbasierte Fälle möglichst mit bestehenden Beobachtungsfenstern kombinieren. Reicht das begründet nicht aus, Timeout nur am betroffenen Ziel passend erhöhen und tatsächliche Laufzeit dokumentieren. Ein Timeout ist kein bestandener Test.

## Automatisierte Abnahmematrix

Die neuen Fälle sind in den vorhandenen Testprogrammen ergänzt. Eine im Test nachgebaute K10-Ausführung ist kein Nachweis: Lupe-Dispatcher und Integrationstest verwenden den gemeinsamen projektinternen Anwendungspfad; Modelltests verwenden den Produktionssetter und Versandtests denselben Adapter wie LupeForm.

| Fall | Durchführung | Erwartung / Anforderung |
| --- | --- | --- |
| Fünf Typen | Je ein Gleis, Weiche, Signal, Blindziel und Auflöseelement mit Callback erzeugen; K10/1, zehnmal 1, K10/0 anwenden. | Keine Anfangsmeldung, Belegung korrekt, Meldungsfolge genau 1/0 je ID; sonst keine Änderungsausgabe. FR-002–005, SC-001/003, BEST-003. |
| Interne Änderungen | Ohne Kommandotelegramm `setBesetzt(true/false)` am Modell aufrufen. | Identischer gemeinsamer Zustand und je Übergang genau eine M112. FR-003/004, SC-002. |
| Lokales BES/Reset | Echte Lupe-Objekte mit bestehendem `ExecuteCommand` verwenden: Basis-BES und Weichen-BES sowie lokaler Reset. | Derselbe Callbackpfad; besetzt → frei meldet 0, Reset eines freien Elements meldet nichts. Erweiterung in `mqtt_marking_tests.cpp` beziehungsweise `weiche_melder_tests.cpp`. |
| Schneller Gegenwechsel | Vor nächstem Anzeigezyklus setzen und zurücksetzen; echten Broker abonnieren. | Zwei Live-Meldungen in Reihenfolge 1/0; keine Zusammenfassung auf einen letzten Wert. FR-004. |
| Kein Callback | Elemente mit leeren optionalen Callbacks benutzen und zurücksetzen. | Zustand funktioniert unverändert ohne Ausnahme. BEST-003. |
| Parserwerte | Fehlend, -1, 2, bool, String, Bruchzahl, null, doppelte/fremde Felder und Übergröße testen. | Formale Ablehnung, keine Zustandsänderung/M112/M999 wegen unbekannter ID. FR-007, BEST-002. |
| Topic/Action | ID-/Actionabweichung, nichtkanonische ID, zusätzliche Segmente; M112 als Eingabe. | Keine Ausführung; richtige K10/M112-Zahlen und Topics in Positivfällen. FR-001/006/007. |
| K10-Transport | Anonym QoS 0/1 senden; aus Brokerqueue denselben Anwendungspfad für vorhandene IDs ausführen. | Alle fünf Typen erlaubt, QoS 1 mit PUBACK, QoS 0 ohne; echte M112 aus Modellcallback. |
| Unbekannte ID | K10 mit gültigem 0/1 für unbekannte/fremde ID, jeweils QoS 0/1; M999 abonnieren. | M999/1 mit `command_action=10`, keine M112/Modellwirkung, richtige ACK-Regel, PING und gültiges Folgekommando auf derselben Verbindung. FR-008, BEST-006. |
| Eingang-DUP | Bereits bestätigtes QoS-1-K10 als DUP mit gleicher Paket-ID wiederholen; bekannte und unbekannte ID. | Erneutes PUBACK ohne zweite Ausführung oder zweite M999. Neues Nicht-DUP mit gleicher Paket-ID als neue Anforderung prüfen. |
| Retained Kommando | K10 mit RETAIN=1 senden. | Weder ausgeführt noch gespeichert, bestehende formale Ablehnung. FR-007. |
| Retain/Filter | Nach M112/1 und M112/0 jeweils neu abonnieren; mehrere IDs und Wildcardfilter verwenden. | Live RETAIN=0, Late Subscribe RETAIN=1 mit letztem Wert je ID; vor erster Änderung keine künstliche M112. FR-009. |
| Keine Periodik | Live-M112 bestätigen und mindestens elf Sekunden beobachten. | Keine neue M112-Veröffentlichung; M107/M108 behalten ihre bestehenden Wiederholungen. Die alte negative Assertion für `/112` im Topicfilter gezielt ersetzen. |
| Ausgangs-QoS-1-DUP | Eine M112 nicht bestätigen, dann nach Retry bestätigen. | Bestehende Wiederholung mit gleicher Paket-ID und DUP, danach Ende; keine neue Modelländerung. |
| Queue/Fehler | Produktions-Aufnahmehelfer deterministisch mit 4096 Einträgen füllen; im gemeinsamen Callback-Publish absichtlich Ausnahme auslösen. | Grenze bleibt wirksam, Diagnose entsteht, Belegung bleibt übernommen. Keine neue Retryqueue. FR-010. |
| Resetgeneration | Wartendes K10 durch Generationwechsel invalidieren; danach besetztes Modell zurücksetzen. | Altes Kommando wirkt nicht; tatsächliches Freisetzen erzeugt genau eine M112/0. Alte erfolgreich eingereihte Zustandsausgaben dürfen davor noch ausgeliefert werden. |
| Stop/Neustart | Broker mit wartenden Daten beenden, neu starten und abonnieren. | Keine alten Kommandos oder M112-Retainwerte; keine Modellreferenz im Netzwerkthread. BEST-002. |
| Zugstraßensicherung | In vorhandener überwachter Fixture K10/1 über gemeinsamen Helfer anwenden, zyklisch arbeiten, danach K10/0. | Sichernder Halt/FÜM aus, eigene Sicherungen/ZIF gemäß Bestand erhalten, keine automatische Wiederfreigabe. FR-003, SC-005, BEST-004. |
| Bestandsregression | Vorhandene Rangier-, Weichen-, Auflöse-, Markierungs- und Validierungstests ausführen. | Keine zusätzlichen Rangier-Freiprüfungen oder Änderungen an bestehenden Kommandos/Meldungen, Strukturen und Ladeformaten. BEST-001–005. |

Die Änderungen an Action-Aufzählungen müssen auch `commandPayload`, M999-Serializer-/Transportmatrizen und `commandActionNumber` erfassen. Fehler- und Queuefälle sollen vorhandene interne Aufnahme-/Adapterfunktionen deterministisch prüfen, kein Socketfluten und keine öffentlichen Testschalter.

## Manuelle externe und sichtbare Abnahme

Nach erfolgreichem Build ausschließlich den neu gebauten Stand `build/feature011/estw3.exe` verwenden. Eine bereits laufende alte Anwendung beweist die neue Funktion nicht.

1. Simulation öffnen; einen externen MQTT-Client mit dem konfigurierten Listener verbinden, `estw3/elemente/+/112` und `estw3/antworten/+/999` abonnieren. Für jedes der fünf vorhandenen Elemente K10 gemäß [Vertrag](contracts/mqtt-k10-m112.md) mit 1, erneut 1 und 0 senden. Sichtbare Belegungsanzeige und Meldungsanzahl prüfen.
2. Ohne K10 über vorhandene lokale BES-Bedienung Belegung wechseln; insbesondere das eigene Weichenmenü prüfen. Meldungen müssen denselben Istzustand zeigen.
3. Mindestens ein Element belegen und bestätigten Gesamtreset ausführen. Genau die tatsächlich freigesetzten Elemente melden 0; bereits freie erzeugen keine M112. Lokalen Elementreset ebenfalls prüfen.
4. Neuen Abonnenten verbinden, letzten gemeldeten Zustand prüfen und über elf Sekunden nach ACK beobachten. Keine periodische M112. Ein unverändert neu erzeugtes Element hat noch keine M112-Anfangsmeldung.
5. Ein formal gültiges K10 mit unbekannter ID senden; M999/10 und weitere nutzbare Kommunikation prüfen. Keine sichtbare Elementwirkung.
6. Eine überwachte Zugstraße mit einem frei zu haltenden Element belegen und wieder frei melden. Bestehende sichernde Reaktionen und ausbleibende automatische Wiederfreigabe beobachten.
7. Simulation schließen und neu öffnen; keine alten Daten übernehmen. In Edit und FS-Edit entsteht kein K10-Empfang oder M112-Versand; vorhandene lokale Editorfunktionen bleiben unverändert.

Diese externe/UI-Abnahme ist gesondert offen, bis sie tatsächlich ausgeführt und protokolliert wurde. Automatisierte Modell-/Sockettests ersetzen keine Sichtprüfung der Produktionsverdrahtung in LupeForm.

## Tatsächlich ausgeführte Prüfungen des Planungslaufs

Am 2026-12-14: Setup-Plan ausgeführt; Featurepfad, tatsächlich `master` als Git-Branch, Projekt-/Constitutionregeln, Originalquellen, betroffene Klassen und Aufrufer sowie CMake-Testziele lesend geprüft. Zwei Research-Aufträge lieferten die Modell- und MQTT-Befunde. Die referenzierten Tooldateien sind vorhanden. Die fünf Entwurfsartefakte wurden auf auflösbare relative Links und Abschnittsanker, geschlossene Codeblöcke, fehlende Vorlagenreste, FR-/BEST-Abdeckung und Einträge in beiden Dokumentationskatalogen erfolgreich geprüft. `git diff --check` für die betroffenen Projektdateien war fehlerfrei. Vor und nach dem Planungslauf existiert keine `.specify/extensions.yml`; daher waren keine Vor-/Nach-Hooks auszuführen.

Kein Implementierungscode geändert, kein Build und kein Laufzeittest in diesem Planungslauf ausgeführt. Die obigen neuen Abnahmeszenarien sind geplant, noch nicht implementiert und nicht als bestanden ausgewiesen. Historische Feature-010-Builds/Tests sind kein Nachweis für K10/M112.


## Implementierungsprüfung 2026-12-14

T001–T004: Quellen und Istpfade erneut geprüft, Git-Branch weiterhin master. Checkliste requirements.md: 16/16, unverändert. Geerbte Ignore-Regeln für Build/bin/obj und Windows-Artefakte geprüft, lokale Regeln um statische/shared Bibliotheksartefakte ergänzt. Keine Docker-/Node-/Terraform-/Helm-Konfiguration für dieses C++-Projekt erforderlich. Separates CMake-Setup gemäß obigem Befehl erfolgreich (Exit 0). Fünf-Typen-Modelltests vor Implementierung ergänzt; Build von estw_mqtt_tests scheiterte erwartungsgemäß an fehlendem onBesetztChanged in sämtlichen Inittypen (Exit 1). Nach Callback-Ergänzung Testziel erfolgreich gebaut; Regessionslauf folgt.

T005: Modellcallback ergänzt; erster mqtt-CTest bestanden (98,84 s, Gesamt 98,88 s). Modellregressionen für alle fünf Typen sind enthalten.

T006/T007: Vertrags- und echte Broker-/Modelltests für K10/M112 vor Umsetzung ergänzt. Build scheiterte erwartungsgemäß an fehlendem Enum Besetzt, besetztReportAction und applyBesetztCommand (Exit 1). T008–T011 ergänzen Parser, gemeinsamen Anwendungspfad, explizite Wire-/M999-Abbildung, allElementIds-Routing, Nichtperiodikfilter und simulationsgebundene Lupe-Verdrahtung. Keine künstliche Anfangs-M112.

T012: Vollständiger Build estw3/estw_mqtt_tests erfolgreich (55 Schritte, nur bestehende MariaDB-Import-DllMain-Warnung). mqtt-CTest mit K10-Vertrag und echten Fünf-Typen-Kommandos bestanden (98,41 s; Gesamt 98,42 s). T013–T015 ergänzen interne/Reset- und echte lokale BES-/Reset-Prüfungen.

T013–T017: Reset-Regression vor Korrektur scheiterte mit occupied reset reports free exactly once for each type (Exit 1). Basisreset verwendet jetzt setBesetzt(false); andere Sperren-/Reset-Ketten unverändert. Abhängige Templateaufrufe im neuen Test explizit mit template geschrieben. Produktionsreset geprüft: button_reset_click invalidiert zuerst die Empfangsgeneration, estwReset ruft danach estw.reset auf; der Belegungscallback ist nicht von markingPaused abhängig. Erster lokaler Weichentest meldete SegFault; im neuen Test wurde ein temporärer CAD-Wurzelknoten verwendet. Dessen Lebensdauer wird wie in den Bestandsfixtures auf die gesamte Lupe-Nutzung erweitert; Wiederholungsnachweis folgt.

T018: mqtt (99,55 s), mqtt_markierung (0,10 s) und aufloese_melder (0,14 s) bestanden. Der ursprüngliche Vierertestlauf endete wegen der alten Weichen-Testfixture mit Exit 1. Nach Korrektur der Wurzellebensdauer zeigte die neue Assertion den tatsächlichen Menünamen Besetzt statt BES; die Auswahl verwendet jetzt Caption Besetzt und Kommando-ID 13. Direkter Testlauf erfolgreich, erneuter CTest weiche_melder bestanden (5,80 s; Gesamt 5,81 s). Damit alle vier vorgesehenen Regressionen erfolgreich verifiziert. Keine Produktionsänderung für diesen Testfixturefehler erforderlich.

T019–T023: Strikte K10-Negativmatrix, Erweiterung bestehender M999-/DUP-/Eingangsqueuematrizen, M112-Lebenszyklus und deterministische Adapterfehler ergänzt. Der Nichtperiodiknachweis teilt das vorhandene Elf-Sekunden-Fenster mit den unveränderten Signalwiederholungen. Zusätzlicher M112-QoS-1-Retry beobachtet gleiche Paket-ID und DUP. Die beendeter-Server-Ausnahme wird am gemeinsamen Adapter injiziert, statt ungültig auf einen zerstörten Broker zuzugreifen; derselbe std::exception-Fehlerpfad wird geprüft. Zugstraßenfixture nutzt denselben applyBesetztCommand wie LupeForm. Produktionspfade erneut geprüft: 64 Ereignisse je Tick, 4096er Grenzen, nur ID-Snapshots im Broker, Callback nur in Simulation mit Broker; Reset invalidiert Kommandos vor Modellreset, Destruktor stoppt Empfang und zerstört Broker. Keine neue Modell-/Socket-Threadkopplung oder Persistenzänderung. Build von Anwendung und erweiterten Prüfprogrammen erfolgreich (35 Schritte).

US3-Zwischenlauf: rangierstrassen bestanden (3,27 s), zugstrassen einschließlich K10-Sicherung bestanden (6,86 s). mqtt lief bis zu einer versehentlich um Besetzt ergänzten erwarteten Actionliste eines unveränderten Vier-Kommandotests und meldete remaining command reaches the action-specific command queue (27,45 s, Exit 1). Die Vier-Kommandoliste wurde wieder auf ihre vier tatsächlich gesendeten Kommandos begrenzt; K10 bleibt in den eigenen Tests und M999-Matrizen. T025: Diff-/Quellenprüfung abgeschlossen: keine Änderungen an structs.h, validate.cpp, aktionen.cpp, estw/fs.cpp oder fachlicher Weichenlogik; Setter-Signaturen, Stränge, Melder und Datenquellen unverändert. Neue Produktionszeilen verwenden C++20, optionale std::function und bestehende Ressourcenverwaltung, keine neue Ressource oder öffentliche Broker-API.

Der folgende abschließende Build-/Sieben-CTest-Lauf umfasst zugleich den erforderlichen korrigierten US3-Nachweis (T024) und die Gesamtverifikation (T026); ohne weitere Codeänderung wird derselbe bestandene Lauf nicht unnötig wiederholt.


## Abschließender Prüfstand 2026-12-14

### Tatsächlich automatisch ausgeführt

Der separate vollständige Build aller acht oben angegebenen Anwendungs-/Testziele mit `cmake --build build/feature011 --parallel 4 --target estw3 estw_mqtt_tests estw_mqtt_marking_tests estw_weiche_melder_tests estw_aufloese_melder_tests estw_rangierstrassen_tests estw_zugstrassen_tests estw_validation_tests` war erfolgreich (Exit 0). In den vorherigen Gesamtbuilds wurden sämtliche erforderlichen Objekte und die Anwendung erstellt; der abschließende Build übersetzte nur noch die korrigierte MQTT-Testdatei neu. Die bestehende MariaDB-Importbibliothek meldete beim Anwendungslinken ihre bekannte Warnung zum importierten DllMain; der Link war erfolgreich. Keine Toolchain- oder Timeoutänderung erforderlich.

Der abschließende Lauf `ctest --test-dir build/feature011 -R '^(mqtt|mqtt_markierung|weiche_melder|aufloese_melder|rangierstrassen|zugstrassen|validation)$' --output-on-failure` endete mit Exit 0:

| CTest | Ergebnis | Laufzeit |
| --- | --- | --- |
| weiche_melder | bestanden | 7,81 s |
| mqtt | bestanden | 106,88 s |
| mqtt_markierung | bestanden | 0,03 s |
| validation | bestanden | 0,46 s |
| aufloese_melder | bestanden | 0,04 s |
| rangierstrassen | bestanden | 3,72 s |
| zugstrassen | bestanden | 5,97 s |

Gesamt: **7/7 bestanden, 125,08 Sekunden**. Dieser korrigierte Gesamtstand erfüllt T024 und T026 ohne doppelte Wiederholung unveränderter Tests. Die ausführbare Datei liegt unter `build/feature011/estw3.exe`; eine eventuell zuvor gestartete Anwendung wurde nicht beendet oder durch diesen Build ersetzt.

### Abgedeckte Funktion und Bestand

- `besetztModel`, `besetztContract` und `besetztTransport`: fünf Typen, gemeinsame Istbelegung vor Callback, K10/0 und K10/1, zehn gleiche Setzversuche, keine Anfangs-M112, explizite Wire-Action und echte MQTT-Übergabe über denselben Anwendungspfad wie LupeForm (FR-001–007, SC-001/003, BEST-001/003).
- `besetztInternalChanges`, `mqtt_markierung` und `weiche_melder`: interne Setter, schnelle Gegenwechsel, freie/besetzte Reset-Ketten und echte lokale Besetzt-/Reset-Menüpfade; keine zweite Meldung bei Nulländerung (FR-003–005, SC-002/003).
- `besetztInvalid` und die um K10 erweiterten M999-Matrizen: Pflichtwerte/Typen/Felder/Topic/Übergröße, retained und deaktivierter Empfang, unbekannte IDs mit QoS 0/1, richtige M999/10, Eingang-DUP und neue Nicht-DUP-Anforderung bei wiederverwendeter Paket-ID (FR-006–008/010, SC-004, BEST-002/006).
- `besetztLifecycle` und das geteilte Elf-Sekunden-Fenster von `weicheRetainLifecycle`: Live-Reihenfolge, gespeicherter letzter Wert und Filter mehrerer IDs, keine M112-Periodik nach ACK, getrennte ausgehende QoS-1-DUP-Prüfung, Resetgeneration sowie Stop/Neustart ohne alte Kommandos oder M112-Werte (FR-009/010).
- `besetztAdapterFailures` und erweiterte Eingangsqueue-Matrix: begrenzte Queue, Diagnose bei Publish-Ausnahmen einschließlich injiziertem beendeter-Server-Fehler, kein Zustandsrollback und keine unbeschränkte Wiederholung (FR-010).
- `testK10Belegung`, bestehende Zug-/Rangierstraßen-, Weichen-/Auflösemelder- und Validierungsregressionen: sichernder Halt/FÜM und eigene Beiträge/ZIF bleiben entsprechend Bestand wirksam, Freimeldung führt nicht zur Wiederfreigabe; keine neue Rangierfreiprüfung, keine Daten-/Ladeformatänderung (FR-003, SC-005, BEST-004/005).

Quellpfadprüfung ergänzt die Laufzeittests: `createLupeElementFromData` verbindet den Callback über denselben Initialisierer für alle fünf Typen ausschließlich in Simulation mit Broker. `processMqttMarkingEvents` behält Modus-/Pausen-/Reentranz-/Generationprüfung; der Netzwerkthread liest nur ID-Snapshots und erhält keine Modellzeiger. `button_reset_click` invalidiert zuerst eingehende Kommandos und setzt danach das Modell zurück; der Callback meldet auch während dieser Resetpause. Modellzustand, Stränge, Melder, bestehende Setter-Signaturen und Datenquellenverträge bleiben erhalten. Nur die ausdrücklich beauftragten Telegramm-/Feature-Statusabschnitte wurden in den Originaldokumenten nachgeführt.

### Verbleibende manuelle Abnahme

**T028 bleibt offen**: Die oben beschriebene externe MQTT-/UI-Abnahme der neu gebauten Anwendung einschließlich sichtbarer Anzeige je Typ, echter Gesamtreset-Bestätigung und Edit/FS-Edit wurde nicht ausgeführt. Die automatisierten Tests verwenden echte lokale Brokerclients und echte Lupe-Elementobjekte, ersetzen aber keine vollständige sichtbare Bedienprüfung des Produktionsformulars. Diese Abnahme ist nicht als bestanden ausgewiesen.

### Abschließende Dokumentations- und Hookprüfung

T027/T029: Status in Spezifikation, Plan, Untersuchung, Datenmodell, MQTT-Vertrag, Telegrammquelle und Katalogen aktualisiert. Relative Links/Abschnittsanker sämtlicher Feature-Markdown-Dateien, Codeblockabschlüsse, alle 29 Aufgabenformate/IDs, elf Datenfeldverweise, zehn FR und sechs BEST geprüft. Die Spezifikationscheckliste ist bytegleich geblieben (SHA-256 geprüft), weiterhin 16/16. Git-Branch master und aktiver Featurepfad unverändert; Nachbarprojektdateien nicht bearbeitet. git diff --check war fehlerfrei. .specify/extensions.yml existiert auch nach der Implementierung nicht; keine Vor-/Nach-Hooks auszuführen. 28/29 Aufgaben erledigt; ausschließlich externe/UI-Abnahme T028 bleibt offen.
