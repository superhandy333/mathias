# Quickstart: MQTT-Ablehnungen prüfen

**Datum**: 2026-12-13 | [Vertrag](contracts/mqtt-m999.md) | [Datenmodell](data-model.md)

## Voraussetzungen

Windows mit vorhandenem CMake-/Ninja-/Clang-Setup und Win32-/Winsock-Abhängigkeiten; konfiguriertes Buildverzeichnis `build` mit `ESTW_BUILD_TESTS=ON`. Befehle im Projektverzeichnis ausführen. Die bestehenden MQTT-Regressionen verwenden temporäre lokale Ports und brauchen keinen externen Broker. Für die spätere Panelabnahme eine Simulation mit bekannten Signal-, Weichen- und Gleis-IDs sowie eine sicher unbekannte Nichtnull-ID bereitstellen.

## Build und automatisierte Laufzeittests nach Implementierung

```powershell
Set-Location 'D:\csharp\CPP\estw\estw3'
cmake --build build --target estw3 estw_mqtt_tests estw_mqtt_marking_tests
ctest --test-dir build -R '^(mqtt|mqtt_markierung)$' --output-on-failure
```

Erwartung: Build erfolgreich, beide CTests bestanden. Der Agent führt diese Prüfungen nach Implementierung aus und dokumentiert Ergebnis und verbleibende Lücken. Bei fehlendem Buildverzeichnis zuerst das vorhandene Projekt-Setup gemäß dessen Toolchain verwenden; keinen Compiler in `CMakeLists.txt` festlegen. Diese Planung ergänzt Tests in den vorhandenen Zielen und benötigt kein neues Testprogramm.

## Automatisierte Abnahmeszenarien

Die Implementierung ergänzt diese Fälle in `tests/mqtt_tests.cpp` und nutzt den bestehenden Raw-MQTT-Testclient. Der heutige unbekannte-ID-Fall mit `expectClosed()` wird gezielt ersetzt; Typfehler- und andere Negativtests bleiben erhalten.

| Fall | Durchführung | Erwartung / Anforderung |
| --- | --- | --- |
| Unbekannt, QoS 1 | Für K1–K8/K13 je korrektes Topic/JSON mit unbekannter ID und bekannter Paket-ID senden; Antworttopic vorher abonnieren. | Exaktes PUBACK mit derselben ID, genau eine passende M999, kein ausführbares Elementereignis. FR-001/002/004–007. |
| Unbekannt, QoS 0 | Dieselbe Matrix ohne Paket-ID senden. | Kein PUBACK, genau eine M999. PINGREQ liefert PINGRESP. FR-003. |
| Nutzlastkorrelation | M999 als JSON auswerten, ID/Action/Fehlerwert/`command_action` prüfen. K13 ausdrücklich einbeziehen; auch gültige negative Nichtnull-ID prüfen. | Genau vier Ganzzahlfelder und passendes Topic, keine Enum-Ordnungszahl. BEST-001/002/005. |
| Folgekommunikation | Nach unbekannter ID über dieselbe Verbindung PING, SUBSCRIBE und ein gültiges Kommando für vorhandene ID senden. | Verbindung bleibt nutzbar; nur das bekannte Folgekommando erscheint ausführbar in der Queue. FR-001/004. |
| Eingangs-DUP | Unbekannte ID mit QoS 1 senden und PUBACK abwarten; identisches DUP mit gleicher Paket-ID senden. | Erneutes PUBACK, keine zweite Antwort, Diagnose oder Wirkung. FR-008. |
| Paket-ID wiederverwenden | Nach obigem Fall neues Nicht-DUP mit gleicher Paket-ID senden. | Neues PUBACK und genau eine weitere fachliche Antwort. BEST-003. |
| Sender ist Abonnent | Sender selbst Antworttopic abonnieren lassen. | PUBACK und M999 korrekt unterscheiden; keine fragile Annahme zur Reihenfolge unabhängiger Clientverbindungen. |
| Bestehende Negativfälle | Ungültiges JSON, doppelte/fremde Felder, falsche Werte/Topic-ID, retained, nicht freigegebene Action, Übergröße, fehlende Freigabe, bekannte typfalsche ID senden. | Bisherige Abweisung, keine M999/1, keine Wirkung. FR-009/BEST-006. |
| M999 als Eingabe | Gültig aussehende M999 auf Antworttopic und auf Elementtopic veröffentlichen. | Keine Ausführung und keine Antwortschleife. FR-007. |
| ID-Overloads | Ein-/Zwei-Mengen-Freigaben und vollständige Vier-Mengen-Freigabe verwenden. | Bekannte IDs werden nicht wegen leerer `allElementIds` als global unbekannt eingestuft. BEST-005. |
| Late Subscribe | Antwort vollständig konsumieren/ACKen, neuen Abonnenten auf deren Topic verbinden. | Kein Retain und keine alte Antwort. FR-010. |
| Periodische Wiederholung | Bereits bestätigte M999 mindestens elf Sekunden beobachten. | Keine neue Veröffentlichung; bestehende Zustandswiederholungen bleiben unberührt. FR-010. |
| Ausgangs-QoS-1-DUP | M999 absichtlich nicht bestätigen. | Bestehende Wiederholung mit gleicher Ausgangspaket-ID und DUP; danach PUBACK stoppt Wiederholung. BEST-003. |
| Queue voll | Internen Aufnahmehelfer ohne Worker mit 4096 Einträgen füllen; weiteren Datensatz aufnehmen. | 4096 bleiben erhalten, neuer verworfen, Antwortüberlauf diagnostiziert. Kein unbeschränkter Speicher. FR-010. |
| Annahme trotz Aufnahmefehler | Den gemeinsamen internen Antwortaufnahmeweg mit deterministisch voller Queue bzw. injiziertem Aufnahmefehler prüfen. | QoS-1-Merkung/PUBACK bleiben bestehen, kein `client.dead` wegen Antwortfehler; DUP startet keinen zweiten Versuch. FR-002/008/010. |
| Diagnosequeue voll | Diagnosequeue ebenfalls füllen und Antwortüberlauf auslösen. | Separater saturierender Antwortüberlaufzähler liefert danach erkennbare aggregierte Diagnose. FR-010. |
| Reset/Stop | Antwort vor Workerübergabe einreihen, Generation wechseln oder Empfang stoppen. Drain gegen Generationwechsel deterministisch koordinieren. | Kein alter Eintrag wird nach der Grenze neu an Clientpuffer übergeben; Queue und Überlauf gelöscht. FR-010/BEST-004. |
| Neustart | Broker mit wartenden Antworten beenden, neu starten und abonnieren. | Keine Antworten/Kommandos aus vorheriger Sitzung. BEST-004/005. |

Die Antwortqueue-/Fehler-/Lebenszyklusfälle verwenden denselben privaten Helfer wie der Broker. Kein Socketfluten und keine öffentlichen Testschalter. Die Prüfung muss auch zeigen, dass der Produktionspfad diesen Helfer verwendet und Fehler nicht bis zur Client-Abbruchbehandlung durchreichen. Threadgrenzen werden anhand der bestehenden Aufrufer und der Mutex-geschützten letzten Übergabe geprüft.

## Manuelle externe Abnahme nach erfolgreichem Build

1. Simulation öffnen; einen echten MQTT-Client mit dem konfigurierten Listener verbinden, `estw3/antworten/+/999` abonnieren.
2. Formal gültiges K2 für die unbekannte ID mit QoS 1 und RETAIN=0 senden. PUBACK mit passender Paket-ID und M999 gemäß Vertrag prüfen.
3. Auf derselben Verbindung PING oder ein vorhandenes Kommando senden. Verbindung muss offen bleiben; keine Simulationselemente dürfen durch das unbekannte Ziel verändert worden sein.
4. Fall mit QoS 0 wiederholen: kein PUBACK, eigene M999. Mehrere unbekannte IDs nacheinander senden.
5. M999 bestätigen und mindestens elf Sekunden beobachten; anschließend neu abonnieren. Keine periodische oder retained Antwort darf erscheinen.
6. Diagnose im ToolForm prüfen. Simulation schließen und erneut öffnen; keine alten Antworten oder Kommandos übernehmen.

Die Prüfung eines externen Clients und der sichtbaren Simulation bleibt eine gesonderte manuelle Abnahme, bis sie tatsächlich ausgeführt und dokumentiert ist.

## Tatsächlich ausgeführte Prüfungen dieses Planungslaufs

Am 2026-12-13: Setup-Skript ausgeführt, Quellcode und Originalvorgaben untersucht; Dokumentationslinks, Anforderungszuordnung und Änderungsformat geprüft. Dies sind Dokumentationsprüfungen, keine Feature-Laufzeitabnahme. Es wurde in diesem Planungslauf kein Implementierungscode geändert und kein Build oder CTest ausgeführt. Obige neue Testfälle sind geplant und noch nicht implementiert. Frühere bestandene Feature-009-Tests sind kein Nachweis für M999.


## Implementierung 2026-12-13: Setup und US1

Die vorhandenen CMake-Ziele und Clang/Ninja-Konfiguration sind verwendbar. Git-Ignore-Regeln für Build, bin, obj, Logs, DLL und Umgebungsdateien sind vorhanden; `out/` wurde lokal ergänzt. Keine neue Toolchain oder Bibliothek.

TDD US1: `cmake --build build --target estw_mqtt_tests` war erfolgreich. Der anschließende direkte Lauf `build/estw_mqtt_tests.exe` mit dem neuen unbekannte-ID-Test scheiterte vor der Implementierung mit `recv/timeout` (Exit 1): Der alte Broker schloss die Verbindung statt PINGRESP/PUBACK zu liefern.

US1 nach Implementierung: Build von `estw_mqtt_tests` erfolgreich; `ctest --test-dir build -R '^mqtt$' --output-on-failure` bestanden (1/1, 81,22 s Testlauf, 81,29 s gesamt).

TDD US2 (T009–T011): Testmatrix, Serializer-/Queuevertrag und Ereignis-/DUP-Prüfungen vor Implementierung ergänzt. `cmake --build build --target estw_mqtt_tests` scheiterte erwartungsgemäß am fehlenden `mqttresponsequeue.h` (Exit 1).

US2 nach Implementierung: `cmake --build build --target estw_mqtt_tests` erfolgreich; `ctest --test-dir build -R '^mqtt$' --output-on-failure` bestanden (1/1, 97,44 s Testlauf, 97,51 s gesamt). Neue M999-Matrix einschließlich K13, negative IDs, Mehrfachabonnenten/Filter, QoS 0/1, DUP, fehlendes Abonnement, Late Subscribe und elf Sekunden ohne Wiederholung sind enthalten.

TDD US3 (T017–T020): Negativ-/Typ-/Overloadmatrix, deterministische Aufnahmefehler und volle Antwort-/Diagnosequeue sowie mit Latches koordinierte Reset-/Drain-Fälle vor Umsetzung ergänzt. Der Build scheiterte erwartungsgemäß an noch fehlenden Helfern `acceptUnknownCommand`, `acknowledgeDuplicate`, `appendResponseOverflow`, `ResponseQueue.overflow` und `invalidate` (Exit 1).


US3 nach Implementierung: `cmake --build build --target estw_mqtt_tests` erfolgreich; `ctest --test-dir build -R '^mqtt$' --output-on-failure` bestanden (1/1, 98,26 s Testlauf, 98,30 s gesamt). Der Lauf enthält deterministische Queue-/Aufnahme-/Verarbeitungsfehler, gleichzeitige Diagnosequeue-Überlast mit getrenntem saturierendem Antwortzähler, mit Latches koordinierte Reset-/Drain-Fälle, echte Broker-Stop-/Restartprüfung und die Negativ-/Typ-/Overloadmatrix.

Die abschließende Durchsicht ergänzt zusätzlich Prüfaussagen zur bereits gesetzten Annahmemerkung/eingereihten PUBACK vor fehlbarer Aufnahme und zur Rücknahme einer injizierten Teilaufnahme mit `std::bad_alloc`. Diese werden im folgenden Gesamtprüflauf mit ausgeführt.


### Abschlussbuild bei laufender Anwendung

Der erste Gesamtbuild mit `cmake --build build --target estw3 estw_mqtt_tests estw_mqtt_marking_tests` kompilierte die geänderten Quellen, scheiterte aber beim Linken von `build/estw3.exe` mit `permission denied`. Die Datei gehört zum bereits laufenden Prozess estw3 (PID 5148). Die laufende Anwendung wurde nicht beendet. Der Testlauf hinter diesem fehlgeschlagenen Gesamtbuild wurde nicht gestartet.

Die Verifikation wird deshalb in einem separaten, vom vorhandenen Build unabhängigen Unterverzeichnis `build/feature010` mit derselben vorhandenen Clang-/Ninja-/RC-Toolchain ausgeführt. Es wird keine Compilerfestlegung in `CMakeLists.txt` ergänzt und kein bestehender Buildcache umkonfiguriert.

```powershell
cmake -S . -B build/feature010 -G Ninja `
  '-DCMAKE_MAKE_PROGRAM=D:/Programme/Ninja/ninja.exe' `
  '-DCMAKE_CXX_COMPILER=C:/Program Files/LLVM/bin/clang++.exe' `
  '-DCMAKE_RC_COMPILER=C:/Program Files/LLVM/bin/llvm-rc.exe' `
  '-DCMAKE_CXX_FLAGS_DEBUG=-O0' -DESTW_BUILD_TESTS=ON
cmake --build build/feature010 --target estw3 estw_mqtt_tests estw_mqtt_marking_tests --parallel 4
ctest --test-dir build/feature010 -R '^(mqtt|mqtt_markierung)$' --output-on-failure
```

Die erste Konfiguration dieses separaten Verzeichnisses war erfolgreich; der folgende Ergebnisabschnitt dokumentiert den abschließenden Build-/Teststand.


## Abschließender Prüfstand 2026-12-13

### Tatsächlich automatisch ausgeführt

Der vollständige separate CMake-Build von `estw3`, `estw_mqtt_tests` und `estw_mqtt_marking_tests` mit den oben dokumentierten Befehlen war erfolgreich (77 Buildschritte). Die Programmdatei dieses verifizierten Standes liegt unter `build/feature010/estw3.exe`. Der vorhandene MariaDB-Import meldete beim Linken seine Warnung zum übersprungenen importierten `DllMain`; der Linkvorgang endete erfolgreich.

Der abschließende Lauf `ctest --test-dir build/feature010 -R '^(mqtt|mqtt_markierung)$' --output-on-failure` bestand vollständig:

| CTest | Ergebnis | Laufzeit |
| --- | --- | --- |
| `mqtt` | bestanden | 98,06 s |
| `mqtt_markierung` | bestanden | 0,05 s |

Gesamtlaufzeit: 98,18 s, 2/2 Tests bestanden, keine Fehler. Dieser Lauf enthält auch die abschließend ergänzten Prüfaussagen zur PUBACK-Reihenfolge und atomaren Rücknahme nach fehlgeschlagener Teilaufnahme.

### Abgedeckte Anforderungen und Bestand

| Anforderung / Bestand | Konkreter Nachweis |
| --- | --- |
| FR-001–004, BEST-003/005 | `markingTransport` und `rejectionTransport`: exakte eingehende PUBACK-ID, kein ACK bei QoS 0, PING/SUBSCRIBE und gültiges Folgekommando auf derselben Verbindung, Diagnose ohne ausführbares Ereignis. |
| FR-005–007, BEST-001/002 | `rejectionContract` und `rejectionTransport`: Vier-Feld-JSON, ID-Grenzwerte/negative IDs, sämtliche Actions einschließlich K13, Topicfilter und mehrere Abonnenten; `rejectionNegativeCases` schließt M999 als Kommando aus. |
| FR-008, BEST-003 | `rejectionTransport` und `rejectionLimits`: Eingang-DUP nur erneut PUBACK, ohne zweite Antwort/Diagnose oder Retry; Nicht-DUP mit gleicher Paket-ID ist neues Ereignis. `rejectionEvents` prüft die eigenständige Ausgangs-QoS-1-Wiederholung. |
| FR-009, BEST-006 | `rejectionNegativeCases` und vorhandene Parser-/Transportregressionen: ungültig, retained, nicht freigegeben, übergroß und bekanntes typfalsches Ziel bleiben wirkungslos abgewiesen, ohne M999-Schleife. |
| FR-010, BEST-004 | `rejectionContract`, `rejectionLimits`, `rejectionLifecycle` und `rejectionEvents`: Queuegrenze, Aufnahme-/Verarbeitungsfehler, volle Diagnosequeue, saturierender separater Überlaufzähler, geordnete Invalidierung und Ausgabe, Stop/Restart, kein Retain oder periodischer Versand. |
| Bestehende Modell-/UI-Wirkung | Kein ausführbares Ereignis für unbekannte Ziele; bestehende `mqtt_markierung`-Regression bestanden. Öffentliche Broker-API, `structs.h`, LupeForm, Parser, Zustandsqueue und `CMakeLists.txt` unverändert. |

Die Queue-/Fehlerinjektionstests verwenden denselben internen Aufnahme-, DUP-, Overflow- und Invalidierungspfad wie `mqttbroker.cpp`. Die Reset-/Drain-Reihenfolgen sind mit Latches und gemeinsamem Mutex deterministisch koordiniert; live werden außerdem Stop, Generationwechsel und Brokerneustart geprüft. Ein bereits vor Reset an Clientpuffer übergebenes MQTT-Paket wird nicht zurückgenommen. Das tatsächliche Simulationsende zerstört den Broker samt Clientpuffern und Inflight.

### Dokumentations- und Quellenprüfung

Quellen, Threadgrenze, begrenzte Änderung und C++20-/RAII-Regeln wurden geprüft. Der Netzwerkthread liest weiterhin nur ID-Snapshots und greift nicht auf Simulationsobjekte zu. Die letzte Antwortprüfung und Clientpufferaufnahme erfolgen unter demselben Mutex wie Reset/Stop, Socket-I/O außerhalb. Keine Persistenz- oder Ladeformatänderungen und keine öffentlichen Testschalter. Relative Dokumentationsziele, Markdown-Codeblöcke, Aufgabenformat und `git diff --check` wurden geprüft; die Spezifikationscheckliste blieb unverändert. Vor-/Nach-Hooks entfallen, weil `.specify/extensions.yml` nicht existiert.

### Verbleibende manuelle Abnahme

Die oben beschriebene externe Panel-/Clientabnahme und sichtbare Prüfung der laufenden Simulation sind weiterhin offen. Sie wurden durch diesen Lauf nicht als bestanden erklärt. Die bereits laufende Anwendung verwendet weiterhin ihre ursprüngliche Programmdatei; der neue verifizierte Stand liegt separat unter `build/feature010/estw3.exe`.
