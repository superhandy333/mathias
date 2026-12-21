# Implementation Plan: Fahrwegvorschau im Simulationsmodus

**Branch**: `018-fahrwegvorschau` | **Date**: 2026-12-20 | **Spec**: [spec.md](spec.md)

**Input**: Geklärte Spezifikation aus `specs/018-fahrwegvorschau/spec.md`.

## Summary

Ein projektinterner Vorschaucontroller verwaltet pro Element die ausdrücklich
gewählten Stränge und explizite Anschlusszuordnungen. Ein reiner Geometriekern
bildet daraus elementübergreifende Achslinien und zwei seitliche Konturen.
Ein GDI+-Renderer zeichnet diese mit Gleitkommakoordinaten, bevor die bestehende
Element- und Namensdarstellung gezeichnet wird. Das Betriebsmodell wird nur über
unveränderliche Geometriedeskriptoren identifiziert; es erhält keine Schreibaufrufe.

Die drei Klärungen sind verbindlich: Weiche ausschließlich A+B/A+C, sonstige
Gleiselemente vollständig mit offenen Prellbockenden, Nachbarn ausschließlich
über vorgegebene Paarungen und auch an Knicken durchgehend. Auswahl-/Suchablauf,
MQTT-Auslöser und fachliche Farbe gehören nicht zum Entwurf.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesene aktuelle Quellen: [Katalog](../../.agents/index.md),
[Stränge und Gleismelder](../../.agents/estw.md#stränge-und-gleismelder),
[Weichenstränge](../../.agents/weiche.md#stränge),
[Stellung](../../.agents/weiche.md#stellung),
[Verschluss](../../.agents/weiche.md#verschluss-einer-weiche),
[Signalarten](../../.agents/signale.md#signalarten-nach-unterelementart),
[Simulation und Auswahl](../../.agents/lupeform.md#fahrstraßenauswahl),
[Namen](../../.agents/lupeform.md#position-der-namensbeschriftungen),
[Projektierungen](../../.agents/datenstrukturen.md#mögliche-projektierungen),
[Validierung](../../.agents/rules_isvalid_estwdata.md#in-element),
[Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) und
[Ausschnitte](../../.agents/LUPENAUSSCHNITTE.md).
Die [allgemeine Fahrstraßenlogik](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung)
und die Status-1-Regeln für [Rangier](../../.agents/rangierstrasse.md#status-1--beanspruchungen-anfordern)
und [Zug](../../.agents/zugstrasse.md#status-1--beanspruchungen-anfordern) bleiben
Betriebsvorgaben und werden nicht als Vorschauermittlung wiederverwendet.
[Feature 015](../015-auswahlrahmen-geometrie/spec.md#functional-requirements)
bleibt für vorhandene Auswahlrahmen maßgeblich.

Alle genannten Originalquellen sind aktuelle Sollvorgaben. Der untersuchte Code
ist Iststand, keine Ersatzspezifikation. Entscheidungen und Alternativen stehen
in [research.md](research.md) sowie im
[technischen Entwurfsbericht](../../.agents/FAHRWEGVORSCHAU_ENTWURF.md).
Historische Prüfberichte wurden nicht zu neuen Sollvorgaben erklärt.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001/002/011, BEST-005 | Separater flüchtiger Controller, atomare Updates, UI-Thread; keine Änderung von structs.h, KVS oder Datenquellen. | Zustandsübergänge, Ablehnung ohne Teiländerung, Reset/Schließen/neue Instanz, Validierungsregression. |
| FR-003/004/005/006, BEST-001 | Typspezifische lokale Achsen aus statischer Geometrie, beide Weichenwege ohne Abfrage der Stellung. | Alle 38 zulässigen Projektierungen, Signal A/B/A+B, Weiche A+B/A+C und Negativkombinationen. |
| FR-007/008 | Explizite Endpaarungen, gemeinsame Modellkoordinaten, durchgehender Offsetlinienzug; float Renderer statt int-CAD-Linien. | Schräge Nachbarübergänge, Drehung/Mirror, Zoom 0,1/0,5/1/2/10, Mindestspalt und Kontinuität. |
| FR-009/013, BEST-002/004 | Keine Schreibreferenz auf Estw, keine Anforderung/Beanspruchung/Meldung aus Controller oder Painter. | Zustands-Snapshots und MQTT-Beobachtung; laufende echte Betriebsereignisse weiter anzeigen. |
| FR-010, BEST-003 | Reihenfolge Gitter → Vorschau → bestehende Elemente/Melder/Markierungen → Namen. | Bild-/Funktionsregression ohne Vorschau und kombinierte Überlagerungsmatrix; bestehende Auswahltests. |
| FR-012 | Farbe als austauschbarer technischer Stilparameter, keine verbindliche Farbe oder neues UI. | Geometrie unabhängig von konkretem Farbwert testen; endgültige Farbkontrastabnahme bleibt separat. |
| BEST-003/005 | Entkoppelte CAD-Wurzeln leiten Redraw weiter; SVG-Export enthält alle bisherigen Ebenen in bisheriger Reihenfolge. | Keine fehlenden Symbole/Namen im SVG; Ansichtwechsel und geänderte CAD-Primitive lösen Redraw aus. |

Leere Auswahl deaktiviert ohne Verlust der letzten gültigen Anschlussreferenz;
die Paarungsprüfung verwendet den normalisierten Kandidaten.

## Technical Context

**Language/Version**: C++20, vorhandenes Clang-/Windows-SDK-Setup; CMake ab 3.28.

**Primary Dependencies**: Bestehendes GDI+, Win32Form, CadForm/CadNode und STL.
Keine neue Bibliothek; CAD-Werkzeuge außerhalb des Workspaces bleiben unverändert.

**Storage**: Nur Lebensdauer des geöffneten LupeForm; keine Persistenz, Migration,
Datenbankverbindung oder neue Telegramme.

**Testing**: Neue CTests `fahrwegvorschau_geometrie`, `fahrwegvorschau_rendering`
und `fahrwegvorschau_integration`; bestehende `weiche_melder`, `aufloese_melder`,
`mqtt_markierung`, `ausschnitt_modell`, `validation`, `rangierstrassen`, `zugstrassen`
und `mqtt`. Geplante Testziele und Befehle in [quickstart.md](quickstart.md).

**Target Platform**: Windows-Desktop mit aktuellem Projekt-Toolchain-Setup.

**Project Type**: Bestehende native Desktopanwendung; additive projektinterne Komponenten.

**Performance Goals**: Geometrieaufbau linear in gewählten Segmenten und expliziten
Verbindungen O(S+J); kein Paarvergleich aller Projektelemente, keine Fahrwegsuche.
Geometrie nur bei relevanter Eingabe-, Sichtbarkeits-, Transformations- oder
Ansichtänderung neu bilden. Keine neue fachliche Zeit-/Mengenzusage erfinden.

**Constraints**: Mindestens ein sichtbarer Bildschirmpixel Spalt, Vorschaulinie
nominal schmaler als Gleislinie über Zoom 0,1 bis 10; Rasterspaltmessung nach
dem festen 96-DPI-Deckungsverfahren in quickstart.md; keine Betriebsänderung; keine
fachlich verbindliche Farbe. Referenzkoordinaten double, Zeichenpfade float.

**Scale/Scope**: Ein aktives Projektfenster; beliebig viele ausdrücklich vorgegebene
Elementvorschauen bis zur Zahl der geladenen Elemente; höchstens eine aktive
Verbindung je geometrischem Ende. Mehrere getrennte Linienzüge sind zulässig.

## Constitution Check

*GATE: Vor Phase 0 und nach Phase 1 geprüft.*

| Prinzip | Vor Recherche | Nach Entwurf | Begründung |
| --- | --- | --- | --- |
| I – Verbindliche Quellen | PASS | PASS | Originalquellen gelesen, nicht umgeschrieben; neue Anschlusszuordnung aus bestätigter Klärung, keine Topologie aus Code erfunden. |
| II – Begrenzte Änderung | PASS | PASS | BEST-001 bis BEST-005 abgedeckt. Keine Implementierung im Planungsauftrag; keine fremden Arbeitsänderungen überschrieben. |
| III – C++20/RAII | PASS | PASS | Neue Werttypen, Rule of Zero, std::unique_ptr für Controller, eng begrenzter std::shared_ptr/weak_ptr-Szenenlebenszyklus wegen gespeichertem Callback. |
| IV – Architektur/Datenverträge | PASS | PASS | Betriebsmodell und bestehende Datenschemata bleiben unverändert; nur additive projektinterne Vorschau-Eingabe. Keine Änderung externer Bibliotheken oder bestehender öffentlicher Methoden. |
| V – Verifikation | PASS | PASS | Builds und Laufzeittests für spätere Umsetzung eingeplant; manuelle Sichtabnahme getrennt. Jetzt ausschließlich Dokumentprüfung. |

Keine ungeklärten fachlichen Entscheidungen und keine Gate-Verletzung. Die
geplante additive Vorschau-Eingabe ist Teil der beauftragten Aktivierbarkeit;
vorhandene Schnittstellen werden nicht umgedeutet. Mögliche technische
Grenzfälle der Paarvalidierung sind im Vertrag explizit festgelegt.

## Project Structure

### Documentation (this feature)

```text
specs/018-fahrwegvorschau/
  spec.md
  plan.md
  research.md
  data-model.md
  contracts/fahrwegvorschau.md
  quickstart.md
  checklists/requirements.md
.agents/FAHRWEGVORSCHAU_ENTWURF.md
```

Die [Aufgabenliste](tasks.md) wurde durch `$speckit-tasks` aus diesem Entwurf abgeleitet;
Die Umsetzung ist erfolgt; aktuellen Erledigungs- und Abnahmestand siehe Aufgabenliste und Prüfanleitung. Ergänzende Testhilfe:
`tests/fahrwegvorschau_test_support.h` für gemeinsame GDI+/UI/In-Memory-Fixtures.

### Source Code (repository root)

Die folgenden Dateien bilden die implementierte Modulstruktur:

```text
lupe/fahrwegvorschau.h/.cpp           Werttypen, Validierung, Controller
lupe/fahrwegvorschaugeometrie.h/.cpp  Achsen, Transformation, Verkettung, Offset
lupe/fahrwegvorschaurenderer.h/.cpp   GDI+-Pfad und Szenenzeichnung
lupeform.h/.cpp                      Eingabeadapter, Ebenen, Lifecycle, Export
CMakeLists.txt                      additive Quellen und Testziele
tests/fahrwegvorschau_geometry_tests.cpp
tests/fahrwegvorschau_rendering_tests.cpp
tests/fahrwegvorschau_integration_tests.cpp
```

**Structure Decision**: Controller, Geometrie und Zeichnung werden getrennt,
damit dieselbe Implementierung sowohl im LupeForm als auch in der Testgalerie
geprüft wird. Keine Zustandsfelder in EstwElement/Weiche/Signal; Metadatenadapter
liest Typ, Unterart, Position, Orientierung und aktuelle grafische Sichtbarkeit.
Die bestehende LupeElement-API wird nicht für Tests geöffnet.

## Phase 0 – Recherche abgeschlossen

Entscheidungen R1 bis R8 aus [research.md](research.md): explizite Eingaben,
präzise Geometrie, gemeinsame Pfade, Zoommaße in Pixeln, Szenenbesitz innerhalb
des Projekts, sichere Callbacks, unveränderte Betriebs-/Exportpfade und
Integrationstests ohne neuen Produktionsauslöser.

## Phase 1 – Entwurf abgeschlossen

- [Datenmodell](data-model.md): flüchtige Zustände, Endidentität, atomare Validierung.
- [Darstellungs- und Eingabevertrag](contracts/fahrwegvorschau.md): Aktivieren,
  Ersetzen, Ende, Anschlüsse, Fehler und beobachtbares Verhalten.
- [Prüfanleitung](quickstart.md): isolierter Build, neue und bestehende CTests,
  Galerie mit programmatisch vorgegebenen Eingaben und manuelle Sichtabnahme.

Die ursprüngliche Planung endete hier. Umsetzung am 2026-12-21 nach diesem Plan;
der [Prüfstand](quickstart.md) dokumentiert Builds, Laufzeittests, die rasterbedingt
auf 5 Pixel erhöhte technische Lücke und die gesonderte Sichtabnahme.

## Complexity Tracking

Keine Constitution-Verletzung. Die gesonderte Gleitkommazeichnung ist wegen
Zoom und Elementübergängen erforderlich. Zwei nicht an `zero` angehängte CAD-Wurzeln
sind nötig, um vorhandene Vordergrundelemente genau einmal nach der Vorschau
zu zeichnen; Events, Export und Callback-Lebensdauer sind ausdrücklich mitgeplant.

## Implementierungsabgleich 2026-12-21

Die geplanten drei Module, additive LupeForm-Eingabe, getrennten CAD-Wurzeln,
SVG-Zusammenführung, schwachen Callbacks und drei Testziele sind umgesetzt.
Die Constitution wurde am Code erneut geprüft: wertbasierte Modellgrenze,
C++20/RAII, UI-Thread-Besitz, lineare Montage expliziter Ketten und unveränderte
Betriebs-/Persistenzpfade. Der Rasterspalt erforderte einen technischen Abstand
von 5 statt ursprünglich 2 Pixeln; die Abnahmeschwelle blieb unverändert.
Vollständiger Build und elf CTests bestanden; nach letzten Korrekturen die drei
Vorschautests erneut bestanden. Die vollständige manuelle Sichtabnahme T038
bleibt nach dokumentierter Teilsichtprüfung offen; siehe [Prüfprotokoll](quickstart.md).
