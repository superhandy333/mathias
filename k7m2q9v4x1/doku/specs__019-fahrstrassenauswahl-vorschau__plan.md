# Implementation Plan: Fahrstraßenauswahl und Alternativvorschau

**Branch**: `master` (Setup-Plan meldete `019-fahrstrassenauswahl-vorschau`) | **Date**: 2026-12-21 | **Spec**: [spec.md](spec.md)

**Input**: Fachlich geklärte Spezifikation aus `specs/019-fahrstrassenauswahl-vorschau/spec.md`.

## Summary

Feature 019 ergänzt den vorhandenen Markierungszustand um einen reinen
Fahrstraßenauswahlcontroller. Dieser ermittelt nach der zweiten Markierung die
passenden Fahrstraßen, löst Standardkonflikte und die Reihenfolgeregel auf und
hält eine konkrete, verarbeitbare Fahrstraßen-ID. Ein Adapter überführt deren
Fahrstrassenelemente und Sollstellungen in die bestehende Vorschau-Eingabe von
Feature 018. Typfarbe und Auswahlrahmen werden gemeinsam mit der konkreten
Auswahl aktualisiert.

Die Fahrstraße erhält ein persistiertes `Standard`-Feld. Der Fahrstraßeneditor
stellt es bearbeitbar dar; Local CSV, MariaDB und mrdb unterstützen Lesen,
Schreiben und Legacywerte `false`. `Verarbeiten` fordert künftig die konkrete
Fahrstraßen-ID an, statt Start- und Zielelement erneut aufzulösen. Nach jedem
Bearbeitungs- oder Abbruchpfad wird der temporäre Auswahl- und Vorschauzustand
vollständig gelöscht.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Maßgeblich sind der [Dokumentationskatalog](../../.agents/index.md), die
[Projektanweisungen](../../AGENTS.md), die [Constitution](../../.specify/memory/constitution.md)
sowie die in [spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich)
aufgeführten Originalabschnitte. Besonders betroffen sind
[Datenstrukturen](../../.agents/datenstrukturen.md#fahrstrassen),
[Validierung](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen),
[Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten),
[Fahrstraßen-Editmodus](../../.agents/fahrstrasseneditmodus.md#toolform),
[allgemeine Fahrstraßenlogik](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung)
und [LupeForm-Auswahl](../../.agents/lupeform.md#fahrstraßenauswahl).

Feature 018 bleibt der maßgebliche Zeichen- und Zustandsvertrag. Feature 013
bleibt für K1/M100 und Markierungsunabhängigkeit maßgeblich, ausgenommen die in
Feature 019 ausdrücklich geänderte Behandlung des dritten Klicks und die
vorbereitende Mehrdeutigkeitsauflösung.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001 bis FR-008, BEST-001 bis BEST-003 | Reiner Controller legt dritter Klick als ignorieren fest, ermittelt passende Routen über stabile Start-/Zielrollen und wählt deterministisch Standard bzw. erste Datenreihenfolge. Konflikt wird als fehlerhafter Zustand ohne konkrete Route gehalten. | Übergangstests für 0/1/2 Markierungen, Reihenfolge, Blindziel, keine/eine/mehrere Treffer, Zug/Rangier gemeinsam und doppelte Standards. |
| FR-009 bis FR-012, BEST-004/005 | `Fahrstrasse::Standard` wird boolesch persistiert. CSV akzeptiert 5/6 Felder; mrdb und MariaDB erkennen Legacytabellen und setzen fehlende Werte auf `false`. Schemaerweiterungen erfolgen additiv; Schreibfehler werden nicht verschluckt. | Validierungs-, CSV-Roundtrip-, mrdb-Schema-/Roundtrip- und MariaDB-Adaptertests; echte MariaDB-Rundtrip-Prüfung manuell dokumentiert. |
| FR-010/011 | Editor liefert Standard als bearbeitbares Fahrstraßenattribut. Zentrale Validierung gruppiert nach Projekt und Start-/Zielelement und meldet alle beteiligten Routen. | Editor- und Validierungstests; keine/nein/eine Mehrfachkennzeichnung je Richtung. |
| FR-013 bis FR-015, BEST-009 | Adapter bildet Start A, Ziel B, Ganzgleis/Blindziel/Auflöseelement `Whole` und Weiche `A+B`/`A+C` aus Sollstellung ab. Die verbindliche Rolle `Aufloese` wird unabhängig von einer zusätzlichen Fahrwegrolle dargestellt. Feature-018-Controller, Geometrie und Renderer bleiben unverändert; nur Renderstil und konkrete Eingabe werden gesetzt. | Adaptertests, reale Auflöserolle, bestehende drei Vorschau-CTests, Grün/Blau-Farbwechsel und Iststellungsneutralität. |
| FR-016/017, BEST-007 | Dynamische Menügruppe wird ausschließlich am ermittelten Start erzeugt. Fahrstraßen-ID dient als Kommandozuordnung; ausgewählter Eintrag ist angehakt, Standardtext gekennzeichnet. | Menüaufbau- und Auswahltests für eine/mehrere Routen, wechselnde Typen und Fremdelement-Menüs. |
| FR-018 bis FR-021, BEST-006 | Vorschauzustand bleibt lesend. Neue ID-basierte ESTW-Anforderung ergänzt, pair-basierte Alt-API bleibt kompatibel. Verarbeitung übergibt genau die gespeicherte ID und bereinigt danach unabhängig vom Ergebnis. | Exakte ID-Übergabe, nicht ausgewählte Route bleibt unberührt, positive/negative Zulassung und Rücksetzen. |
| FR-022/023 | Ein gemeinsamer Clear-Pfad löscht Markierungen, konkrete Route, Vorschau, Menüzuordnung, Rahmenfarben und Buttonzustand. Aufheben einer von zwei Markierungen berechnet den verbleibenden weißen Zustand. | Abwahl, K1, Reset, Abbrechen, Verarbeiten, Modus-/Projekt-/Fensterwechsel. |
| FR-024/025, BEST-008/009 | Bestehende allgemeine Markierungen, Feature-018-Renderer, MQTT/K1/M100, BB/SB-Katalog und Betriebsmodell bleiben getrennt. | Bestehende Regressionen plus neue Auswahl-, Persistenz- und Integrationsprüfungen. |

## Technical Context

**Language/Version**: C++20 mit vorhandener CMake-/Clang-/Windows-Toolchain.

**Primary Dependencies**: Vorhandene STL, Win32Form, CadForm/CadNode, GDI+,
MariaDB-Connector-C++ und mrdb. Keine neue externe Bibliothek.

**Storage**: `Fahrstrasse.Standard` dauerhaft in Local CSV, MariaDB und mrdb.
Auswahl, konkrete Route, Alternativmenü und Vorschau ausschließlich flüchtig in
der Lebensdauer des Simulationsfensters.

**Testing**: CTest/Ninja. Neue reine Auswahl-/Adaptertests als eigenes Ziel;
Erweiterung der vorhandenen `validation`, `mrdb`, `fahrwegvorschau_*`,
`rangierstrassen`, `zugstrassen`, `mqtt_markierung` und UI-Fahrstraßentests.

**Target Platform**: Windows-Desktop mit GDI+ und Win32-Kontextmenüs.

**Project Type**: Bestehende native Desktopanwendung.

**Performance Goals**: Passenden Fahrstraßenbestand linear zur Anzahl der
Projektfahrstraßen plus deren Rollenzuordnungen ermitteln. Vorschauadapter linear
zu den Mitgliedern der gewählten Route. Keine zyklische oder mausbewegungsabhängige
Ermittlung; Neuberechnung nur bei tatsächlicher Auswahländerung.

**Constraints**: Keine Zulassungsprüfung oder Betriebsänderung vor
`Verarbeiten`; keine Persistenz temporärer Auswahl. Feature-018-Vorschau erhält
weiterhin explizite Anschlusszuordnungen. Mangels persistierter Topologiereihenfolge
werden keine neuen Nachbarpaarungen aus Fahrstraßenzugehörigkeit oder
Rasterposition erfunden; der Adapter übergibt einen leeren Paarungssatz und stellt
die projektionsbezogenen Elemente separat dar.

**Scale/Scope**: Ein aktives Projekt-/Simulationsfenster. Mehrere Fahrstraßen je
Start-Ziel-Kombination, begrenzt durch den Projektbestand. Höchstens eine
konkrete Route in Verarbeitung.

## Constitution Check

*GATE: Vor Phase 0 und nach Phase 1 geprüft.*

| Prinzip | Vor Recherche | Nach Entwurf | Begründung |
| --- | --- | --- | --- |
| I – Verbindliche Quellen | PASS | PASS | Originalquellen und Vorgängerspezifikationen gelesen; Abweichungen aus spec.md in die Planung übernommen. |
| II – Begrenzte Änderung | PASS | PASS | Bestehende Vorschaugeometrie, Betriebslogik und Markierungen bleiben getrennt. Die ID-Anforderung ergänzt bestehende Paar-Auflösung. |
| III – C++20/RAII | PASS | PASS | Werttypen, Rule of Zero, bestehender Besitzlebenszyklus; keine Ressourcentypen oder manuellen Speicherfreigaben neu erfunden. |
| IV – Architektur/Datenverträge | PASS | PASS | `structs.h` als Master ergänzt; Local CSV, MariaDB und mrdb einschließlich Legacyformat geplant. Bestehende öffentliche APIs bleiben erhalten; neue ID-API ist ausdrücklich gefordert. |
| V – Verifikation | PASS | PASS | Automatisierte Builds/CTests und getrennte optische sowie echte MariaDB-Abnahme geplant. |

Keine fachliche Klärung und keine unbegründete Gate-Verletzung. Ein manueller
Topologieabgleich bleibt ausdrücklich außerhalb dieses Features, weil Feature 018
keine automatische Nachbarsuche zulässt und das Datenmodell keine geordnete
Anschlussrelation enthält.

## Project Structure

### Documentation (this feature)

```text
specs/019-fahrstrassenauswahl-vorschau/
  spec.md
  plan.md
  research.md
  data-model.md
  quickstart.md
  contracts/fahrstrassenauswahl.md
  checklists/requirements.md
  tasks.md                         # später durch $speckit-tasks
```

### Source Code (repository root)

```text
structs.h                              Fahrstrassen-Standardfeld
simulationselection.h                  Begrenzung der Markierungen
simulationroutechoice.h/.cpp           Reine Routenfindung und Auswahl
simulationroutepreview.h/.cpp          Adapter Route -> PreviewUpdate
lupeform.h/.cpp                         Auswahl, Menü, Vorschau, Lifecycle, Verarbeitung
lupe/lupeelement.h/.cpp                 dynamische Auswahlrahmenfarbe
lupe/fahrwegvorschaurenderer.h/.cpp     typabhängiger Renderstil im vorhandenen Renderer
fahrstrasseneditor.h/.cpp               Standardänderung im Arbeitsbestand
fahrstrassenform.h/.cpp                 Editor-Dialogfeld
fahrstrassenpersistence.cpp             Änderungsvergleich/Validierung
validate.cpp                            Standardkonflikt je Start-Ziel-Kombination
aktionen.cpp / sql.h                    MariaDB- und CSV-Lesen/Schreiben
mrdbstore.cpp                           Legacyspalte, Upgrade, Roundtrip
estw/estw.h/.cpp                        Verarbeitung einer konkreten Fahrstraßen-ID
CMakeLists.txt                          neue/erweiterte Testquellen
tests/fahrstrassenauswahl_tests.cpp     Auswahl, Adapter, Menümodell
tests/fahrstrassen_tests.cpp            Editor/UI
tests/validate_tests.cpp                Standardkonflikte
tests/mrdb_tests.cpp                    Legacy-/Rundtrip- und CSV-Persistenz
tests/fahrwegvorschau_integration_tests.cpp
```

**Structure Decision**: Auswahlauflösung, Route-zu-Vorschau-Adapter und UI bleiben
separate reine bzw. additive Komponenten. Dadurch sind die deterministischen
Regeln ohne Win32-Fenster prüfbar und Feature 018 bleibt unabhängig. Persistenz
und Validierung werden an den vorhandenen zentralen Pfaden ergänzt, nicht in der UI
dupliziert.

## Complexity Tracking

Keine Constitution-Verletzung. Die Local-CSV-Schreibfähigkeit für den
Fahrstraßeneditor ist eine beauftragte Kompatibilitätsanforderung, nicht eine
erneute allgemeine Freigabe zum Editieren von Elementdaten. Deshalb wird eine
eigenständige, nur für Fahrstraßen genutzte Schreibfähigkeitsprüfung geplant;
`supportsElementWriting` bleibt für Element- und Projektdaten unverändert.
