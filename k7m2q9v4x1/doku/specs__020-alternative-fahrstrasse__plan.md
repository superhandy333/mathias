# Implementation Plan: Alternative Fahrstraße im Simulationsmodus

**Branch**: `master` | **Date**: 2026-12-21 | **Spec**: [spec.md](spec.md)

**Input**: `specs/020-alternative-fahrstrasse/spec.md`

Das Setup meldet `BRANCH=020-alternative-fahrstrasse` als Featurebezeichner. Der tatsächliche Git-Branch bleibt `master`; `.specify/feature.json` bestimmt das Featureverzeichnis. Kein Branch- oder anderer Extension-Hook konfiguriert.

## Summary

Die bereits vorhandene Alternativauswahl verliert ihre konkrete Fahrstraßen-ID durch erneute Standard-/Erstwahl im Auswahlabgleich. Der Entwurf ergänzt einen gemeinsamen erhaltenden Abgleich im bestehenden Auswahlmodul und bindet ihn in `LupeForm::refreshSimulationRouteChoice` ein. Menüende, idempotente Markierungsereignisse und Verarbeiten behalten dadurch bei unverändert gültigem Paar dieselbe Wahl. Bestehende dynamische Menüs, Vorschau, Typfarben, Zulassungs-/Einschaltlogik und Rücksetzpfade werden weiterverwendet. Reine Zustandstests und Integration mit echter LupeForm müssen die tatsächlich angeforderte Route nachweisen.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesen: [AGENTS.md](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md), [LupeForm-Auswahl](../../.agents/lupeform.md#fahrstraßenauswahl), [Fahrstraßenlogik](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung), [Rangierzulassung](../../.agents/rangierstrasse.md#1-zulassungsprüfung), [Zugzulassung](../../.agents/zugstrasse.md#zulassungsprüfung), [Datenstrukturen](../../.agents/datenstrukturen.md#fahrstrassen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen), [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) und [Menükatalog](../../.agents/kontextmenues.md#menükatalog). Diese Quellen sind aktuelle fachliche Vorgaben. Die Ergänzungen von [019](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements) sowie Geometrie aus [018](../018-fahrwegvorschau/spec.md#functional-requirements), BB/SB aus [017](../017-simulationsbefehle-option/spec.md#functional-requirements) und lokale/K1-Auswahl aus [013](../013-fahrstrassenauswahl-markierung/spec.md#functional-requirements) bleiben maßgeblich. Code ist Istbefund, historische Prüfstände sind kein Nachweis der neuen vollständigen Sequenz.

Die Konflikte aus spec.md sind geprüft: spätere 019-Regeln zu Typfarben, konkreter Auswahl und Rücksetzen nach dem Verarbeitungsversuch gelten weiter. Keine neue fachliche Abweichung und keine offene Entscheidung. Originalquellen werden nicht bereinigt; die verpflichtende Dokumentationsübersicht wird um die Entwurfsartefakte ergänzt.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, FR-012; BEST-001, BEST-002, BEST-006 | Erstwahlresolver und Stammdaten unverändert; gemeinsame Matching-Regeln für Erstwahl und erhaltenden Abgleich. | Einzeltreffer, kein Treffer, Standard/ohne Standard, Konflikt, neue Paare und Clear-Neuwahl in Zustandstests. |
| FR-004, FR-007; BEST-001, BEST-002 | Neue projektinterne `reconcileSimulationRouteChoice` erhält aktuelle gültige ID am selben ungeordneten Paar. Fehlende konkrete ID bei gleichem Paar liefert `nullopt`, auch bei leerer Kandidatenmenge; `Empty` ist der neuen Auswahl ohne Treffer vorbehalten. Der Konfliktvorrang bleibt erhalten. | A→B→Abgleich→B, A→B→C, umgekehrte Reihenfolge, leere K1-Änderung, dritter Klick, entfallene ID. |
| FR-002, FR-003, FR-013; BEST-005, BEST-006 | Vorhandenes Menümodell und Popupaufbau bleiben; Häkchen aus aktueller ID, Standardhinweis unabhängig, statischer SB-Filter unverändert. | Menümatrix/Gruppe und beide Hakenstellungen; echte Popupbedienung gesondert manuell. |
| FR-005, FR-006, FR-009; BEST-003, BEST-004 | Bestehende vollständige Vorschauanwendung bei tatsächlichem Wechsel; Grün/Blau aus 019, keine Geometrieänderung. | Integration: aktive Stränge einschließlich gemeinsamer Weiche AB/AC, Wegreste, beide Typwechsel, vollständiger Betriebszustandsvergleich plus expliziter transitiver Pfadnachweis gegen Vorabzulassung nach der Prüfanleitung. |
| FR-008–FR-010; BEST-004, BEST-007 | Verarbeiten verwendet nach erhaltendem Abgleich nur aktuelle ID; vorhandene ESTW-ID-Anforderung, Diagnose und Clear weiterverwenden. | Produktionsbutton mit zulässigem B und inaktivem A; negatives B bei zulässigem A, B-spezifische Diagnose; nur zuletzt C nach A→B→C. |
| FR-010–FR-013; BEST-001, BEST-006, BEST-007 | Bestehende Clear-Pfade, K1/M100 und Editor-Unabhängigkeit erhalten; keine zusätzliche Persistenz. | Endpunktabwahl, Abbrechen, Reset bestätigen/ablehnen, Verlassen/Schließen, neue Auswahl und Markierungsregressionen. |

## Technical Context

**Language/Version**: C++20, bestehendes target-basiertes CMake ab 3.28; vorhandener Clang-/Ninja-/llvm-rc-Build.

**Primary Dependencies**: Bestehende Win32Form/CadForm, GDI+, Feature-018-Vorschau, Auswahlmodul, ToolForm und ESTW-Fahrstraßenmechanik. MariaDB-Connector und Loopback-MQTT sind vorhandene Integrationsabhängigkeiten, keine neuen Bibliotheken.

**Storage**: Ausschließlich flüchtige bestehende Auswahlwerte. Kein neues Projektfeld, KVS-Schlüssel, Schema oder CSV-Format; Standardkennzeichnung bleibt unverändert.

**Testing**: Bestehende CTests `fahrstrassenauswahl`, `fahrwegvorschau_integration`, `fahrwegvorschau_geometrie`, `fahrwegvorschau_rendering`, `mqtt_markierung`, `weiche_melder`, `rangierstrassen`, `zugstrassen`. Integration verwendet vorhandenen Friend-Zugang und echte Produktions-LupeForm. Native Popups manuell abnehmen.

**Target Platform**: Windows-Desktop mit Win32 und GDI+.

**Project Type**: Bestehende C++-Desktopanwendung.

**Performance Goals**: Kein neuer Timer, keine zusätzliche I/O- oder Netzwerkoperation beim Auswahlabgleich. Arbeit bleibt auf vorhandene Kandidatensuche und lineare ID-Prüfung begrenzt; unveränderte Wahl löst keinen notwendigen Neuaufbau des Renderers aus. Keine unbegründete neue Zeitvorgabe.

**Constraints**: Keine Vorabzulassung, keine Ersatzroute, keine Änderung öffentlicher LupeForm-APIs; bestehende Fehlermeldungspfade und Ressourcenverwaltung weiterverwenden. Neue Helfer sind projektintern. Compilerwahl nur im Buildaufruf. `/cpp/tools` bleibt unverändert.

**Scale/Scope**: Ein bestehendes Auswahlmodul plus LupeForm-Abgleich und zwei bestehende Testdateien; bestehendes CMake-Ziel reicht aus. Keine neue UI, kein neues persistiertes Modell und keine Neuentwicklung von Feature 019.

## Constitution Check

*Vor Phase 0 geprüft; nach Phase 1 anhand des vorliegenden Entwurfs erneut bewertet.*

| Prinzip | Vor Phase 0 | Nach Phase 1 |
| --- | --- | --- |
| I – verbindliche Quellen | PASS: relevante Originalabschnitte und Folgefeatures gelesen, Widersprüche aus spec.md übernommen. | PASS: aktuelle Farben, Vorwahl und Zulassung referenziert; Codebefund und historische Tests klar getrennt. |
| II – Bestandserhaltung | PASS: FR-001–FR-013 und BEST-001–BEST-007 auf Änderung/Verifikation eingegrenzt. | PASS: Korrektur des zentralen Abgleichs; vorhandene Menüs, Renderer und Ablauf bleiben, keine öffentliche Formular-API. |
| III – C++20/RAII | PASS: bestehende Wertobjekte, span/optional/vector genügen. | PASS: reine projektinterne Funktion und Test-Friend; keine neue manuelle Ressourcenverwaltung. |
| IV – Architektur/Datenverträge | PASS: Datenstrukturen, Validierung und Laden berücksichtigt. | PASS: unveränderte Persistenz und MQTT; ID-basierte Anforderung bleibt einziger Betriebsübergang. |
| V – Verifikation | PASS: Agenten-Builds/Laufzeittests für Implementierung vorgesehen. | PASS: ausführbare Prüfanleitung und reale LupeForm-Sequenz; manuelle Popupabnahme separat, Planung meldet keine Laufzeiterfolge. |

Keine Gate-Verletzung, keine ungeklärten technischen oder fachlichen Entscheidungen.

## Project Structure

### Documentation (this feature)

```text
specs/020-alternative-fahrstrasse/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── contracts/alternative-fahrstrasse.md
├── quickstart.md
├── checklists/requirements.md
└── tasks.md
```

Die nachfolgende Aufgabenableitung ist in [tasks.md](tasks.md) dokumentiert.
Stand 2026-12-21: Alle automatisierbaren Umsetzungs-, Build- und Prüfaufgaben sind
abgeschlossen; ausschließlich die manuelle Popup-/Sichtabnahme bleibt offen.

### Source Code (repository root)

```text
simulationroutechoice.h/.cpp                # interner erhaltender Abgleich
lupeform.cpp                               # zentrale Nutzung im vorhandenen Refresh
lupeform.h                                 # vorhandener Friend, keine neue öffentliche API
simulationroutepreview.cpp                  # vorhandener Adapter, erhalten/verifizieren
estw/estw.cpp und estw/fs.cpp                # bestehende ID-Anforderung/Zulassung, erhalten
lupe/fahrwegvorschau*.cpp                    # bestehende Vorschau, erhalten/verifizieren
tests/fahrstrassenauswahl_tests.cpp          # Abgleich- und Menüzustände
tests/fahrwegvorschau_integration_tests.cpp   # Produktionsabgleich und tatsächliche Route
CMakeLists.txt                             # vorhandene Testziele weiterverwenden
```

**Structure Decision**: Keine neue Komponente oder Bibliothek. Der reine Abgleich wird im bestehenden Modul gemeinsam mit Erstwahl und Menümodell testbar gehalten. LupeForm bleibt Besitzer der flüchtigen Wahl und verwendet unveränderte Produktionsmechanismen für Zeichnung, Betrieb und Clear.

## Phase 0: Rechercheergebnis

[research.md](research.md) dokumentiert Ursache, Abgleichvertrag, Behandlung ungültiger konkreter IDs, Weiterverwendung der Darstellung, Produktionsanforderung, vorhandene Testlücken und Umgebung. Alle Entscheidungen sind aufgelöst; die Analyseempfehlungen U1 (eindeutige Rückgabefälle) und E1 (expliziter Nachweis ohne Vorabzulassung) sind in den Entwurf und die Aufgaben übernommen. Die Untersuchung umfasst eine unabhängige nur lesende Gegenprüfung der Aufrufkette und Teststrategie.

## Phase 1: Entwurf

[data-model.md](data-model.md) beschreibt bestehende Felder, neues reines Abgleichergebnis und Übergänge ohne neues Manuell-Flag. [UI-Vertrag](contracts/alternative-fahrstrasse.md) bindet Menüende, Auswahlabgleich und Verarbeiten an dieselbe konkrete ID. [quickstart.md](quickstart.md) dokumentiert den erfolgreichen finalen Build, acht
bestandene fokussierte CTests, positive/negative Produktionsfixtures sowie die
separat verbleibende manuelle Sichtabnahme.

Der Plan endet nach diesem Entwurf. Keine Anwendungs- oder Testcodeänderung, kein Build und kein Laufzeittest in der Planungsphase. Dokumentlinks und Vollständigkeit werden vor Abschluss geprüft. Die Aufgabenableitung liegt inzwischen in [tasks.md](tasks.md) vor. Vor Implementierung können die Artefakte mit `$speckit-analyze` auf Konsistenz geprüft werden.

## Complexity Tracking

Keine Constitution-Verletzung. Eine zusätzliche projektinterne Funktion mit optionalem Ergebnis genügt; kein Manuell-Flag, neuer Enum-Zustand, Testframework oder Persistenzmodell erforderlich.
