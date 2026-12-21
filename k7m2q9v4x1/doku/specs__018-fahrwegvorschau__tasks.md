# Tasks: Fahrwegvorschau im Simulationsmodus

**Input**: Entwurfsdokumente aus `specs/018-fahrwegvorschau/`.

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md),
[data-model.md](data-model.md), [Vertrag](contracts/fahrwegvorschau.md),
[Prüfanleitung](quickstart.md), [technischer Entwurf](../../.agents/FAHRWEGVORSCHAU_ENTWURF.md).

**Stand**: 2026-12-21, Branch `018-fahrwegvorschau`. Implementierung und
automatisierte Verifikation ausgeführt; tatsächliche Ergebnisse siehe
[Prüfprotokoll](quickstart.md). Offene Sichtabnahme bleibt gesondert markiert.

**Tests**: Die Spezifikation verlangt Geometrie-, Zustands-, Orientierungs- und
Zoomnachweise; der Plan konkretisiert sie als automatisierte Tests und getrennte
manuelle Sichtabnahme. Testaufgaben sind deshalb enthalten. In jeder Story zuerst
neue Prüfungen schreiben und deren erwartetes Scheitern nachweisen, anschließend
Implementierung vervollständigen. Prüffehler durch fehlende Funktion von
Werkzeug-/Buildfehlern unterscheiden.

**Organization**: Drei Story-Phasen, gemeinsame Grundlage, abschließende Verifikation.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Gelesene Quellen: [Projektanweisungen](../../AGENTS.md),
[Katalog](../../.agents/index.md), [Stränge](../../.agents/estw.md#stränge-und-gleismelder),
[Weichenstränge](../../.agents/weiche.md#stränge),
[Signalarten](../../.agents/signale.md#signalarten-nach-unterelementart),
[Auswahl/Markierungen](../../.agents/lupeform.md#fahrstraßenauswahl),
[Projektierungen](../../.agents/datenstrukturen.md#mögliche-projektierungen),
[Validierung](../../.agents/rules_isvalid_estwdata.md#in-element),
[Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten),
[Ausschnitte](../../.agents/LUPENAUSSCHNITTE.md) und
[echtes Fahrstraßeneinschalten](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung).
Es gelten die weiteren genauen Quellen aus spec.md/plan.md. Originalquellen bleiben
unverändert; vorhandene Fahrstraßen-/MQTT-Logik wird erhalten und verifiziert,
nicht erneut implementiert. Keine Änderung unter `/cpp/tools/`.

Die ausgeklärten Vorschau-Kombinationen und vorgegebenen Nachbarpaare sind die
fachliche Grundlage. Keine automatische Fahrwegsuche, keine neuen Produkt-
Auslöser, keine Persistenz und keine fachliche Festlegung einer Vorschaufarbe.

| Anforderung / Bestandsregel | Umsetzung | Verifikation / erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 | T009, T013, T015 | T007, T008, T018: nur aktive Simulation; leere/neue Zustände unsichtbar. |
| FR-002 | T003, T009, T013, T022, T028 | T007, T008, T019, T025: atomar, idempotent, keine Ergänzung fehlender Stränge. |
| FR-003 | T011, T012, T021, T030 | T016, T023, T026, T038: zwei dünne Konturen mit freiem Abstand. |
| FR-004 | T021, T022 | T019, T020, T023, T024: AB/AC unabhängig von echter Lage/Motor. |
| FR-005 | T010, T011 | T007, T016, T018: A/B/AB bei beiden Signalarten. |
| FR-006 | T010, T011 | T007, T016, T026, T038: ganze Verläufe und offene Prellbockenden. |
| FR-007 | T028, T029, T030, T032 | T025, T026, T027, T035, T038: nur explizite Anschlüsse, schräge Konturen durchgehend. |
| FR-008 | T004, T005, T012, T029, T031 | T019, T025, T026, T027, T038: 38 Projektierungen und fünf Zoomwerte. |
| FR-009 | T005, T009, T013, T022, T032 | T008, T017, T020, T036, T037: keine Betriebsänderung/Meldung, unabhängiger Betrieb läuft weiter. |
| FR-010 | T014, T032 | T016, T023, T027, T038: bestehender Vordergrund/Markierungen/Namen erhalten. |
| FR-011 | T015, T028, T031, T032 | T008, T025, T027, T035: keine Konturreste; Reset/Schließen verwerfen Zustand. |
| FR-012 | T012, T031 | T026, T038: austauschbare technische Farbe; Geometrie nicht an Farbwert gebunden. |
| FR-013 | T003, T009, T013, T028, T033 | T017, T036, T037: keine Suche, Anforderung oder neuer Produktionsauslöser. |
| BEST-001 | Bestehende Stränge; Vorschaugeometrie T004, T010, T021 | T019, T023, T026, T037: keine Strangvertauschung. |
| BEST-002 | Bestehende Weichen-/Signalmodelle unverändert; T005, T009 | T017, T020, T024, T036, T037: gleiche Betriebszustände. |
| BEST-003 | Bestehende Auswahl/Melder/Ausschnitte; T014, T032 | T016, T023, T027, T037, T038: vollständige Szene und SVG erhalten. |
| BEST-004 | Bestehende Zulassungs-/Beanspruchungslogik unverändert | T017, T020, T036, T037: Vorschau löst keine betriebliche Arbeit aus. |
| BEST-005 | Bestehende Datenquellen/Structs unverändert; T005, T015 | T008, T036, T037: keine neuen persistierten Felder/Projektierungen. |

## Format: `[ID] [P?] [Story] Description`

Alle Aufgaben beginnen mit einer leeren Checkbox und eindeutiger T-ID.
`[P]` bezeichnet ausschließlich die unten benannten, dateigetrennten Testblöcke
nach ihren gemeinsamen Voraussetzungen; es ist keine Aufforderung, andere
abhängige Aufgaben zugleich zu bearbeiten. Story-Labels gelten nur in Phase 3–5.

## Path Conventions

Codepfade beziehen sich auf das Repositoryroot `D:/csharp/CPP/estw/estw3`;
Dokumentlinks hier auf das Feature-Verzeichnis. Neue Dateien sind geplante Ziele.
Explizite `Entity.field`-Zitate verweisen auf die kanonischen Definitionen in
[data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung).

## Phase 1: Setup

Vorhandenes Projekt weiterverwenden; Baseline und isolierte Testinfrastruktur vorbereiten.

- [X] T001 Arbeitsstand und Quellen gemäß `specs/018-fahrwegvorschau/spec.md` und `specs/018-fahrwegvorschau/plan.md` prüfen, ursprüngliche SVG-/Szenenmerkmale und relevante Bestandsregressionen als Baseline in `specs/018-fahrwegvorschau/quickstart.md` festhalten; fremde Änderungen erhalten. [BEST-001 bis BEST-005]
- [X] T002 In `CMakeLists.txt` die drei geplanten Vorschau-Testziele mit C++20, GDI+-Abhängigkeiten und Serialisierung des Integrationstests vorbereiten; dazu minimale ausführbare Testgerüste in `tests/fahrwegvorschau_geometry_tests.cpp`, `tests/fahrwegvorschau_rendering_tests.cpp` und `tests/fahrwegvorschau_integration_tests.cpp` anlegen. Noch keine Anwendungsauslöser ergänzen. [FR-013]

**Checkpoint**: Baseline und Testgerüste vorbereitet.

## Phase 2: Foundational

Gemeinsame Typen, Transformation, lesende Metadaten und Testressourcen. Diese Phase blockiert die Stories.

- [X] T003 Die gemeinsamen Werttyp- und Modulgrenzen in `lupe/fahrwegvorschau.h`, `lupe/fahrwegvorschaugeometrie.h` und `lupe/fahrwegvorschaurenderer.h` nach `specs/018-fahrwegvorschau/data-model.md` deklarieren; projektinterne additive Eingabe ohne Änderung vorhandener Schnittstellen und ohne Betriebsmodell-Schreibreferenzen vorsehen. [FR-002, FR-009, FR-013; BEST-002/004/005]
- [X] T004 Die gemeinsame double-Transformation in `lupe/fahrwegvorschaugeometrie.cpp` entsprechend der effektiven CadNode-Rotation, nachfolgenden Spiegelung und korrigierten Rasterposition implementieren; keine Ansichttransformation doppelt anwenden. Mit der realen CAD-Matrix in `tests/fahrwegvorschau_geometry_tests.cpp` vergleichen. [FR-008; BEST-001]
- [X] T005 Den lesenden Geometriedeskriptor-Adapter in `lupeform.h` und `lupeform.cpp` implementieren, ohne `structs.h`, LupeElement-API oder Betriebszustände umzudeuten. [FR-008/009; BEST-001/002/005] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `ElementGeometryDescriptor.elementId`, `ElementGeometryDescriptor.type`, `ElementGeometryDescriptor.subType`, `ElementGeometryDescriptor.rasterPosition`, `ElementGeometryDescriptor.rotation`, `ElementGeometryDescriptor.mirror`, `ElementGeometryDescriptor.visible`, `ElementGeometryDescriptor.geometryRevision`.
- [X] T006 Gemeinsame In-Memory-Projektfixtures, GDI+-Initialisierung, kontrollierte Win32-Ereignisverarbeitung und isolierte Test-KVS-/Loopback-Ressourcen mit RAII in `tests/fahrwegvorschau_test_support.h` anlegen; keine fremden Prozesse beenden oder Benutzerdaten überschreiben. [FR-009/013; BEST-003/005]

**Checkpoint**: Gemeinsame Grundlage steht; Story-Vertragstests können beginnen.

## Phase 3: User Story 1 – Vorgegebene Stränge vorab erkennen (P1, MVP)

Unabhängiger Test: Signal A/B/AB und ganze Gleise, Blindziele/Auflöseelemente einschließlich Prellbock aktivieren, ändern, beenden; atomare Fehler und Lebenszyklus im echten LupeForm prüfen. Weichen-Erweiterung folgt in US2, verbundene Wege in US3; der MVP ist keine vollständige Featureabnahme.

- [X] T007 [P] [US1] Vertragstests für Aktivität, leere/idempotente Auswahl, Ersetzen, Typfehler, unbekannte/doppelte IDs und atomare Ablehnung in `tests/fahrwegvorschau_geometry_tests.cpp` gemäß `specs/018-fahrwegvorschau/contracts/fahrwegvorschau.md` ergänzen; Signalhälften und Ganzgleis/Prellbock als erste Fälle verwenden. [FR-001/002/005/006/011] Zusätzlich leere Eingabe ohne Historie und Erhalt der letzten gültigen Anschlussreferenz nach Deaktivierung prüfen (A1).
- [X] T008 [P] [US1] Lebenszyklus- und Schnittstellentests in `tests/fahrwegvorschau_integration_tests.cpp` schreiben: echte Eingabe → LupeForm → Paint, unveränderte Betriebs-/Auswahlzustände, neue Instanz, Nichtsimulationsmodi sowie abgebrochene/bestätigte Reset-/Schließabfragen. [FR-001/009/010/011/013; BEST-002/003/004/005]
- [X] T009 [US1] Elementzustandsänderungen, typbezogene Auswahlprüfung, Ergebniswerte und atomaren Kandidaten-Commit in `lupe/fahrwegvorschau.cpp` implementieren; nicht genannte Zustände behalten und keine betriebliche Queue ansprechen. Die spätere geometrische Verbindungsvalidierung wird in T028 vervollständigt. [FR-001/002/009/011/013] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `ElementPreviewState.elementId`, `ElementPreviewState.active`, `ElementPreviewState.selection`, `PreviewUpdate.changes`, `PreviewUpdate.connections`, `PreviewResult.code`, `PreviewResult.elementId`. A1-Normalisierung implementieren: leere Auswahl-Eingabe setzt active=false, erhält letzte gültige selection; Clear entfernt sie. Vor der Paarungsvalidierung normalisieren.
- [X] T010 [US1] Statische Achsen für gerade/geknickte Gleise, Prellbock, beide Signalarten sowie Blindziel/Auflöseelement in `lupe/fahrwegvorschaugeometrie.cpp` erzeugen; vorhandene Gleisverläufe übernehmen, ohne Zusatzsymbole nachzuzeichnen. [FR-005/006; BEST-001/005] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `AxisPath.points`, `AxisPath.ends`.
- [X] T011 [US1] Für einzelne bestätigte Linienzüge beide Offsetkonturen mit normalenbasiertem Abstand und durchgehenden inneren Knicken in `lupe/fahrwegvorschaugeometrie.cpp` implementieren; Signal AB zusammenführen und offene Prellbockenden einhalten. [FR-003/005/006] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `PreviewContours.left`, `PreviewContours.right`, `PreviewContours.bounds`, `PreviewContours.snapshotRevision`, `PreviewContours.viewRevision`.
- [X] T012 [US1] Den gemeinsamen GDI+-Float-Painter in `lupe/fahrwegvorschaurenderer.cpp` implementieren, einschließlich Zoomrückrechnung, dünner Breite und Pixelspalt nach Recherche R4 sowie Graphics-Save/Restore per RAII; keine fachliche Farbe festschreiben. [FR-003/008/012] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `RenderStyle.color`, `RenderStyle.lineWidthPx`, `RenderStyle.gapPx`.
- [X] T013 [US1] Die additive projektinterne Vorschau-Eingabe und Clear-Operation in `lupeform.h` und `lupeform.cpp` an den Controller anschließen und die dafür erforderlichen Produktions-/Testquellen in `CMakeLists.txt` verlinken; UI-Thread, Simulation-Grenze und vollständigen Redraw verwenden. Keine Menü-/Hover-/MQTT-Auslöser hinzufügen. [FR-001/002/009/011/013]
- [X] T014 [US1] In `lupeform.h`, `lupeform.cpp` und `lupe/fahrwegvorschaurenderer.cpp` die getrennten CAD-Wurzeln, einmalige Callback-Registrierung mit weak-Szenenbezug und Redraw-Weiterleitung implementieren; einmalig Gitter → Vorschau → vorhandene Elemente/Markierungen → Namen zeichnen und SVG-Export vollständig erhalten. Keine Änderung unter `/cpp/tools/`. [FR-010; BEST-003/005]
- [X] T015 [US1] Vorschau-Clear, Deaktivierung und Cache-Invalidierung in `lupe/fahrwegvorschau.cpp` sowie den bestätigten Reset-/Schließ-/Destruktionspfaden in `lupeform.cpp` integrieren; abgebrochene Abfragen erhalten den Zustand, Ausblenden bewahrt gewünschte Aktivität. [FR-001/011; BEST-003/005]
- [X] T016 [US1] Produktionsrenderer-Tests in `tests/fahrwegvorschau_rendering_tests.cpp` für Ein-/Ausblenden, zwei dünne Konturen, Signal A/B/AB, Ganzgleise/Prellbock und Szenenzeichnung ohne Doppelrendern ergänzen; SVG-Vollständigkeit und Redraw getrennter CAD-Wurzeln in `tests/fahrwegvorschau_integration_tests.cpp` prüfen. [FR-003/005/006/010/011/012; BEST-003]
- [X] T017 [US1] Neutralitätsfälle in `tests/fahrwegvorschau_integration_tests.cpp` mit echten Zustands-Snapshots und MQTT-Beobachtung vervollständigen; anschließend unabhängige Betriebsänderungen während Vorschau und nach ihrem Ende prüfen. [FR-009/013; BEST-002/004]
- [X] T018 [US1] US1 separat in `build/feature018` bauen, die drei neuen CTests auf US1-Fälle ausführen und Ergebnisse/noch nicht geprüfte US2-/US3-Fälle in `specs/018-fahrwegvorschau/quickstart.md` dokumentieren; kein Vollfeature-Pass behaupten. [SC-001/002/004/005/007]

**Checkpoint**: US1 im beschriebenen Teilumfang unabhängig geprüft.

## Phase 4: User Story 2 – Weichenfahrwege unabhängig von der Lage sehen (P1)

Unabhängiger Test: Weiche AB/AC bei rechts/links/keiner Endlage und Motor an/aus, jeweils unter allen zulässigen Orientierungen; Betriebszustände und Melder unverändert. Kein fertiger Nachbarverbinder nötig.

- [X] T019 [P] [US2] Vertrag-/Geometrietests für Weichen AB/AC, ausgeschlossene Kombinationen, klare Strangzuordnung und alle acht zulässigen Orientierungen in `tests/fahrwegvorschau_geometry_tests.cpp` ergänzen. [FR-004; BEST-001]
- [X] T020 [P] [US2] Integrationstests für entgegengesetzte tatsächliche Lage, keine Endlage, Motorlauf und aktive Sicherungszustände in `tests/fahrwegvorschau_integration_tests.cpp` ergänzen; dieselbe Eingabe-/Zeichenimplementierung aufrufen. [FR-004/009; BEST-002/004]
- [X] T021 [US2] Die vollständigen statischen Weichenachsen einschließlich geometrischer Fortführung über Anzeigelücken in `lupe/fahrwegvorschaugeometrie.cpp` implementieren; B/C entsprechend Mirror zuordnen und tatsächliche Lage/Sichtbarkeit beweglicher Segmente nicht abfragen. [FR-003/004; BEST-001/002]
- [X] T022 [US2] Die Weichenauswahlvalidierung und Metadatenübergabe in `lupe/fahrwegvorschau.cpp` und `lupeform.cpp` mit T021 vervollständigen; keine stillschweigende Ergänzung einzelner Äste oder Bindung an Betriebssetter. [FR-002/004/009; BEST-001/002] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `ElementPreviewState.selection`, `ElementGeometryDescriptor.mirror`.
- [X] T023 [US2] Weichenbilder und unveränderte Konturen trotz Lage-/Motoränderungen in `tests/fahrwegvorschau_rendering_tests.cpp` prüfen; Umlauf-, Umstell- und Verschlussmelder müssen gemäß Bestand weiter funktionieren. [FR-004/010; BEST-002/003]
- [X] T024 [US2] US2 mit den neuen CTests und der bestehenden Regression `weiche_melder` im isolierten Build prüfen und tatsächliche Ergebnisse in `specs/018-fahrwegvorschau/quickstart.md` ergänzen. [SC-003/005/007]

**Checkpoint**: Weichenvorschau separat geprüft; US1-Regressionsstand bleibt erhalten.

## Phase 5: User Story 3 – Ansichtänderungen und Betriebsanzeigen (P2)

Unabhängiger Test: ausdrückliche Nachbarpaare unter Knicken/Diagonalen, alle 38 Projektierungen und fünf Zoomwerte; Abstand, Kontinuität, Überlagerungen und Entfernen von Verbindungsteilen prüfen. Die vorbereitete Grunddarstellung aus US1/US2 bleibt Voraussetzung.

- [X] T025 [P] [US3] Anschluss-Vertragstests für explizite Paarung, geometrische Endidentität, umgekehrte/duplizierte Paarungen, mehrere Ketten, geschlossene Ketten, falsche IDs/Stränge und widersprüchliche Partner in `tests/fahrwegvorschau_geometry_tests.cpp` anlegen. [FR-007/008/011] A1-Fälle ergänzen: unverändert mitgelieferte Paarungen gegen erhaltene Referenz validieren, fehlende Historie und Paarungsversuch nach Clear ablehnen, Nichtleer-Auswahlwechsel weiterhin atomar prüfen.
- [X] T026 [P] [US3] Bitmap-Renderingtests für schräge Nachbarübergänge, Kontinuität, alle 38 Projektierungen und fünf Prüfzoomwerte in `tests/fahrwegvorschau_rendering_tests.cpp` ergänzen; technische Testfarbe austauschen und freien Spalt tatsächlich messen. [FR-003/007/008/012] Das Referenzmessverfahren aus `specs/018-fahrwegvorschau/quickstart.md` umsetzen: 96-DPI-PARGB-Masken, feste Rastermodi/Deckungsschwelle, normale Profile und Subpixelversätze; nominale Penbreiten, freien Rasterspalt und manuelle Sichtprüfung getrennt behandeln (A2).
- [X] T027 [P] [US3] Integrationstests für verbundenes Ausblenden, Auswahlwechsel/Beenden eines Beteiligten, Ansicht-/Ausschnittwechsel und kombinierte Auswahl-/Betriebsanzeigen in `tests/fahrwegvorschau_integration_tests.cpp` ergänzen. [FR-007/008/010/011; BEST-003] Verbundene Leer-Auswahl-Deaktivierung, Wiederholung, explizite Reaktivierung und Clear mit den A1-Erwartungen zusätzlich Ende zu Ende prüfen.
- [X] T028 [US3] Die geometrische Endpaarungsvalidierung und atomare Updateprüfung in `lupe/fahrwegvorschau.cpp` vollständig implementieren; keine Suche nach Ersatzpartnern, keine A=links/B=rechts-Erfindung an Ganzgleisen, geänderte Auswahl und vollständiger Paarungssatz gemeinsam validieren. [FR-002/007/009/013] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `PreviewEndpoint.elementId`, `PreviewEndpoint.strand`, `PreviewEndpoint.endKey`, `PreviewConnection.first`, `PreviewConnection.second`, `PreviewUpdate.connections`. Endpaarungen gegen die gespeicherte Auswahl des normalisierten Kandidaten validieren, auch nach leerer Deaktivierung; ohne gespeicherte Auswahl ablehnen (A1).
- [X] T029 [US3] Explizit gepaarte Achsen in gemeinsamen Modellkoordinaten in `lupe/fahrwegvorschaugeometrie.cpp` zu einheitlich gerichteten offenen/geschlossenen Ketten montieren; Sichtbarkeit/Teilnehmer berücksichtigen und jedes Segment endlich verarbeiten, ohne neue Anschlüsse zu suchen. [FR-007/008] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `AxisPath.points`, `AxisPath.ends`, `AxisPath.participants`, `AxisPath.closed`.
- [X] T030 [US3] Elementübergreifende Offset-Verbindungen und numerische Grenzfälle in `lupe/fahrwegvorschaugeometrie.cpp` nach Recherche R3/R4 vervollständigen; Toleranzen, begrenzte Gehrungen und Rückfaltungsablehnung vor Commit prüfen. Keine Zellrandprojektion und keine getrennten Endkappen an gültigen Verbindungen. [FR-003/007/008]
- [X] T031 [US3] Ansichts-/Snapshot-/Geometrieversionsabhängigen Konturcache und Stilberechnung in `lupe/fahrwegvorschaurenderer.cpp` vervollständigen; korrekte Pixelbreite/-lücke und einmalige Ansichttransformation über alle Zoomwerte gewährleisten. [FR-008/012] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `PreviewContours.snapshotRevision`, `PreviewContours.viewRevision`, `ElementGeometryDescriptor.geometryRevision`, `RenderStyle.lineWidthPx`, `RenderStyle.gapPx`.
- [X] T032 [US3] Aktive/sichtbare Teilnehmer, Nachbarverbindungsstücke und vollständige Invalidierung einschließlich Überständen in `lupeform.cpp` und `lupe/fahrwegvorschau.cpp` integrieren; keine alten Betriebszustände restaurieren und bei Entfernen eines Elements dessen Zuordnungen verwerfen. [FR-007/008/010/011] Quelle: [data-model.md](data-model.md#eindeutige-feldreferenzen-für-die-aufgabenableitung), `ElementGeometryDescriptor.visible`, `AxisPath.participants`, `PreviewContours.bounds`.
- [X] T033 [US3] Den testbezogenen `--gallery`-Modus in `tests/fahrwegvorschau_integration_tests.cpp` mit expliziten Daten und denselben Produktionskomponenten ergänzen; Varianten/Orientierung/Zoom schaltbar, ohne Galerie automatischer Testabschluss. Keine neuen Produktbedienelemente. [FR-013; SC-002/006/007]
- [X] T034 [US3] In `CMakeLists.txt` alle tatsächlichen Produktions-/Testquellen, Anwendungslink und CTest-Timeouts/Ressourcensperren abschließen; neue `tests/fahrwegvorschau_test_support.h` im Testaufbau berücksichtigen und bestehende Targets unverändert weiter bauen. [BEST-003/005]
- [X] T035 [US3] US3 und die Galerieaufrufbarkeit mit dem isolierten Anwendungs-/Testbuild prüfen, die neuen CTests ausführen und Ergebnisse in `specs/018-fahrwegvorschau/quickstart.md` festhalten; automatische Ergebnisse und ausstehende Sichtabnahme getrennt führen. [SC-001/002/006/007]

**Checkpoint**: Alle drei Story-Umfänge implementiert und automatisch geprüft; Sichtabnahme separat offen.

## Phase 6: Polish & Cross-Cutting Concerns

Vollständige Prüfung, gesonderte Sichtabnahme und wahrheitsgemäßer Abschlussbericht. Bestehende Logik nicht neu schreiben.

- [X] T036 Die Umsetzung in `lupe/fahrwegvorschau.cpp`, `lupe/fahrwegvorschaugeometrie.cpp`, `lupe/fahrwegvorschaurenderer.cpp` und `lupeform.cpp` auf C++20/RAII, schwache Callback-Lebensdauer, UI-Thread-Besitz, O(S+J)-Montage und unveränderte Betriebs-/Persistenzpfade prüfen; nötige Korrekturen vor Abschlussprüfung einarbeiten. [FR-009/011/013; BEST-002/004/005]
- [X] T037 Den vollständigen separaten Build sowie alle neuen und in `specs/018-fahrwegvorschau/quickstart.md` genannten acht Bestands-CTests ausführen; Buildbefehle, Ergebnisse und Fehlerbehebungen dort dokumentieren. Unausgeführte oder fehlgeschlagene Prüfungen nicht als bestanden zählen. [FR-001 bis FR-013; BEST-001 bis BEST-005]
- [ ] T038 Die manuelle Sichtabnahme anhand `specs/018-fahrwegvorschau/quickstart.md` und `tests/fahrwegvorschau_integration_tests.cpp --gallery` über sämtliche Varianten durchführen und protokollieren; bei nicht zugänglicher UI diese Aufgabe offen lassen und die konkrete Prüflücke nennen. Endgültige fachliche Farbkontrastabnahme bleibt außerhalb dieses Features. [FR-003/007/008/010/012; SC-002/006/007]
- [X] T039 In `specs/018-fahrwegvorschau/quickstart.md` einen abschließenden Prüfstand mit FR-/BEST-Abdeckung, tatsächlich ausgeführten Builds/Tests, Sichtabnahme und verbleibenden offenen Abnahmen ergänzen; Spezifikations-Qualitätscheckliste nicht als Laufzeittestnachweis verwenden. [BEST-001 bis BEST-005]
- [X] T040 Entwurfs-/Implementierungsstand in `specs/018-fahrwegvorschau/plan.md`, `.agents/FAHRWEGVORSCHAU_ENTWURF.md`, `.agents/index.md` und `AGENTS.md` sachlich aktualisieren; alle Dokumentlinks und Aufgabenmarkierungen in `specs/018-fahrwegvorschau/tasks.md` gegen reale Erledigung prüfen, offene Sichtabnahme nicht abhaken.

**Checkpoint**: Nur tatsächlich bestandene Prüfungen und real erledigte Aufgaben sind als abgeschlossen markiert.

## Dependencies & Execution Order

### Phasen und Story-Abhängigkeiten

```mermaid
flowchart LR
  S[Setup T001–T002] --> F[Grundlage T003–T006]
  F --> U1[US1 T007–T018]
  U1 --> U2[US2 T019–T024]
  U2 --> U3[US3 T025–T035]
  U3 --> A[Abschluss T036–T040]
```

US2 verwendet Controller/Renderer aus US1; US3 verwendet dieselben Komponenten
und die ergänzte Weichengeometrie. Deshalb keine pauschale Behauptung, alle
Stories könnten ohne Abhängigkeit gleichzeitig implementiert werden.
Ihre Prüfszenarien sind getrennt ausführbar, sobald ihre Voraussetzungen stehen.

### Konkrete Voraussetzungen

| Aufgabe(n) | Voraussetzung | Ausführung |
| --- | --- | --- |
| T001 | Keine | Quellen und Baseline. |
| T002 | T001 | Testaufbau. |
| T003 | T002 | Gemeinsame Deklarationen. |
| T004 | T003 | Transformation und Vergleich. |
| T005 | T004 | Deskriptoren/Metadaten. |
| T006 | T005 | Gemeinsame Fixtures. |
| T007, T008 | T006 | Parallel in zwei verschiedenen Testdateien. |
| T009 | T007, T008 | Vertragstests stehen; Controller umsetzen. |
| T010 bis T018 | Jeweils die vorherige Aufgabe | US1 linear integrieren; T018 baut nur den ausdrücklich fertigen Teilumfang. |
| T019, T020 | T018 | Parallel in zwei verschiedenen Testdateien. |
| T021 | T019, T020 | Weichengeometrie ergänzen. |
| T022 bis T024 | Jeweils die vorherige Aufgabe | Weichenintegration und Prüfung. |
| T025, T026, T027 | T024 | Parallel in drei verschiedenen Testdateien. |
| T028 | T025, T026, T027 | Anschlussvertrag umsetzen. |
| T029 bis T037 | Jeweils die vorherige Aufgabe | Gemeinsame Codepfade konfliktfrei nacheinander bearbeiten und automatisch prüfen. |
| T038 | T037 | Sichtabnahme separat ausführen; bei fehlender UI-Zugänglichkeit offen lassen. |
| T039 | T037 und Durchführung oder dokumentierter offener Stand von T038 | Tatsächliche Ergebnisse und verbleibende Abnahme dokumentieren. |
| T040 | T039 | Dokumentations-/Aufgabenstand abschließend abgleichen. |

Die Nummernfolge ist die Standardausführungsreihenfolge. Innerhalb der drei
Testblöcke sind nur die expliziten [P]-Aufgaben parallelisierbar. CMake-,
Controller-, Geometrie- und LupeForm-Änderungen teilen Dateien und werden hier
bewusst nacheinander geplant. Alle neuen Testziele müssen vor dem jeweiligen
Prüfcheckpoint auf die bereits benötigten Quellen verlinkt sein (T002/T013/T034).

### Parallel Example: User Story 1

Nach T006 können T007 (`tests/fahrwegvorschau_geometry_tests.cpp`) und T008
(`tests/fahrwegvorschau_integration_tests.cpp`) gemeinsam bearbeitet werden.
Beide verwenden die fertigen Deklarationen und Fixtures; beide müssen vor T009
abgeschlossen sein. Keine gleichzeitige Bearbeitung der Fixturedatei voraussetzen.

### Parallel Example: User Story 2

Nach T018 können T019 (`tests/fahrwegvorschau_geometry_tests.cpp`) und T020
(`tests/fahrwegvorschau_integration_tests.cpp`) parallel neue Weichenfälle ergänzen.
T021 beginnt erst nach diesem Testblock. T023 liegt später, da seine Rendering-
Fälle die fertige Weichengeometrie voraussetzen.

### Parallel Example: User Story 3

Nach T024 können T025 (Geometrie), T026 (Rendering) und T027 (Integration)
parallel in ihren jeweils eigenen Testdateien arbeiten. Vor T028 werden die
Ergebnisse zusammengeführt. Galerie T033 ändert dieselbe Integrationstestdatei
und wird nicht parallel zu T027 angesetzt.

## Implementation Strategy

### MVP First – User Story 1

T001–T018 liefern eine benutzbare Darstellungskomponente mit expliziter
Testeingabe, Signalhälften und vollständigen Gleisverläufen, Lebenszyklus und
Betriebsneutralität. Der MVP benötigt weder Weichenvorschau noch automatische
Auswahl oder Fahrwegsuche. Nach T018 das abgegrenzte Inkrement prüfen; diese
Zwischenabnahme ersetzt nicht die beauftragte Gesamtfunktion.

### Incremental Delivery

1. Grundlage und US1 implementieren und separat prüfen.
2. US2 ergänzen und Lage-/Motorunabhängigkeit nachweisen; US1 regressionsprüfen.
3. US3 mit expliziten Nachbarzuordnungen und der vollen Ansichts-/Abnahmematrix
   ergänzen; alle bisherigen Fälle regressionsprüfen.
4. Vollständigen Build/Regressionen und Sichtabnahme ausführen, anschließend
   wahrheitsgemäßen Prüfstand dokumentieren. Keine ungeprüfte manuelle Abnahme
   allein wegen bestandener CTests als erledigt markieren.

## Notes und Validierungsstand der Aufgabenliste

- 40 eindeutige offene Aufgaben: Setup 2, Grundlage 4, US1 12, US2 6, US3 11,
  Abschluss 5. Sieben [P]-Aufgaben in drei dateigetrennten Testblöcken.
- Alle 13 FR- und fünf BEST-Regeln sind auf Umsetzung und Verifikation bezogen.
- Alle 32 kanonisch benannten Datenfelder besitzen in einer Implementierungsaufgabe
  ein auflösbares Zitat auf data-model.md und ihren exakten Entity.field-Namen.
- Anwendungs-/Testbuilds und Laufzeittests sind zukünftige Implementierungsaufgaben,
  in diesem Aufgabenableitungsauftrag nicht ausgeführt.
- Keine neue Feature-Spezifikation und keine Implementierung erzeugt. Fachliche
  Farbe bleibt außerhalb des Features; T038 prüft Geometrie/Lesbarkeit mit
  austauschbarem technischem Stil, keine endgültige Farbkontrastfreigabe.
