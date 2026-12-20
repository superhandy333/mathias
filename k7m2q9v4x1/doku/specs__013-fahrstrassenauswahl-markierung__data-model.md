# Datenmodell: Fahrstraßenauswahlmarkierung

Bezug: [spec.md](spec.md), [research.md](research.md), [Vertragsentwurf](contracts/mqtt-k1-m100.md). Nur flüchtige Laufzeitdaten; Projekt-, Element- und Fahrstraßenschemata bleiben unverändert.

## Markierungsarten

| Eigenschaft | Allgemeine Elementmarkierung | Fahrstraßenauswahlmarkierung |
| --- | --- | --- |
| Fachlicher Zweck | Editauswahl, Verschieben, Rollenzuordnung oder Kontextbearbeitung | Auswahl eines Start-/Zielelements für eine Fahrstraße |
| Zulässige Elemente | Entsprechend dem jeweiligen Modus, grundsätzlich mehrere Elementtypen | Nur Signal oder Blindziel |
| Bestehende Darstellung | Ausgefüllter/ungefüllter Markierungskreis bzw. Editor-Rollenkreis | Eigener ungefüllter Rechteckrahmen |
| K1/M100 | Kein Einfluss und keine Meldung | Ausschließlich dieser Zustand wird gesetzt/entfernt und gemeldet |
| Löschgrenze | Nur durch den jeweiligen allgemeinen/editorischen Pfad | Abwählen, neues drittes Element, Abbrechen, Verarbeiten, Reset oder K1=0 |

Die beiden Arten dürfen gleichzeitig am selben Signal aktiv sein. Ihre Aufhebung ist separat.

## SimulationSelection

Der vorhandene geordnete Auswahlcontainer wird zum fachlichen Master für die Fahrstraßenauswahl.

| Feld / Sicht | Typ | Regeln |
| --- | --- | --- |
| `ids` | geordneter Container von Element-IDs | Höchstens zwei eindeutige IDs; Einfügereihenfolge dient nur der Bedienung, Start/Ziel wird projektbezogen ermittelt. |
| Elementtyp | Signal oder Blindziel | Andere `ElementTypId` werden bei Anwendung und Übergang ausgeschlossen. |
| `contains(id)` | bool | Ob das Element aktuell Teil der Fahrstraßenauswahl ist. |
| `ready()` | bool | Genau dann `true`, wenn zwei verschiedene Elemente ausgewählt sind. |

### Gerichtete Zustandsoperation

Eine projektinterne Operation erhält `id`, Elementtyp und Zielzustand. Sie liefert eine deterministische Liste tatsächlicher Übergänge.

| Zielzustand | Ausgang | Ergebnis / Übergänge |
| --- | --- | --- |
| `false` | ID nicht enthalten | Keine Änderung, leere Übergangsliste |
| `false` | ID enthalten | ID wird entfernt, Übergang `true→false` |
| `true` | ID bereits enthalten | Keine Änderung, leere Übergangsliste |
| `true` | Weniger als zwei IDs | ID wird angefügt, Übergang `false→true` |
| `true` | Zwei IDs und neues drittes Element | Beide bisherige IDs werden entfernt; neue ID wird angefügt; genau drei Übergänge in vorbestimmter Reihenfolge |
| beliebig | Typ weder Signal noch Blindziel | Keine Änderung; fachlich unzulässiger K1 wird außerhalb der Auswahloperation beantwortet |

`clear()` entfernt alle tatsächlich enthaltenen IDs und liefert Übergänge `1` je entfernter ID. Damit können Abbrechen, Verarbeiten und Reset M100 für jeden Istwechsel auslösen.

## Fahrstraßenauswahlmarkierung

Darstellungszustand eines Signals oder Blindziels.

| Feld | Typ | Regel |
| --- | --- | --- |
| `elementId` | `int` | Vorhandene stabile ID der aktiven Simulation. |
| `selectedForFahrstrasse` | `bool` | Aus `SimulationSelection::contains(id)` abgeleitet; nicht selbständig dauerhaft speichern. |
| `frameVisible` | bool | Sichtbar genau bei `selectedForFahrstrasse`; keine Wirkung auf allgemeinen Markerkreis. |

Der CAD-Rahmen liegt im vorhandenen transformierten Elementknoten. Seine Ausdehnung enthält die horizontale Gleislinie sowie Signalsymbol beziehungsweise Blindzieldreieck. Die vorläufige Farbe ist in einer zentralen Konstante gekapselt. Rotation, Spiegelung und Zoom stammen aus dem vorhandenen CAD-/Ansichtsmodell.

## K1-Kommando

| Feld | Typ / Wert | Regel |
| --- | --- | --- |
| `id` | `int` | Kanonische Topic-ID und vorhandene Element-ID der aktiven Simulation. |
| `action` | 1 | Musste Topic und JSON entsprechen. |
| `value` | 0 oder 1 | Gerichteter Zielzustand: 0 entfernen, 1 setzen. |
| `generation` | `std::uint64_t` | Vom Broker bei Aufnahme gesetzt; veraltete Kommandos nach Reset nicht anwenden. |

K1 wird nur für Signal und Blindziel ausgeführt. Ein vorhandenes Element eines anderen Typs wird nicht als Auswahländerung eingereiht.

## M100-Meldung

| Feld | Wert | Regel |
| --- | --- | --- |
| `id` | Element-ID | Tatsächlich betroffener Signal-/Blindzielzustand. |
| `action` | 100 | Bestehende Markierungsmeldung, neu auf Fahrstraßenauswahl bezogen. |
| `value` | 0 oder 1 | Aus tatsächlichem Auswahlzustand nach dem Übergang. |

Initialmeldung je Signal/Blindziel mit dem Anfangswert 0. Danach genau eine Änderungsmeldung je tatsächlichem Auswahlübergang im Normalbetrieb. Gleichbleibender Zielzustand erzeugt keine zusätzliche Meldung. Retain und Fünf-Sekunden-Wiederholung bleiben Brokerverhalten, nicht fachlicher Zustandswechsel.

## Fachliche Ablehnung M999 für K1

| Feld | Wert |
| --- | --- |
| `id` | Ursprüngliche Ziel-ID |
| `action` | 999 |
| `value` | 1 = unbekannte Element-ID; 2 = bekannte ID, aber Elementtyp für K1 unzulässig |
| `command_action` | 1 |
| `generation` | Laufzeitmetadatum; niemals Teil der JSON-Nutzlast |

M999 ist nicht retained, ereignisbezogen und wird nie als Kommando freigegeben. Formale Parser-/Topic-/Retainfehler erzeugen weiterhin keine M999. Bekannte falsche Typen erzeugen genau die Variante `value=2`.

## Zustandsübernahme im Fensterthread

1. Broker liefert bereits syntaktisch geprüftes K1 mit aktueller Generation.
2. UI löst die ID im aktiven Lupenbestand auf und bestätigt für den Markierungspfad Signal/Blindziel.
3. Die gemeinsame gerichtete Auswahloperation berechnet tatsächliche Übergänge.
4. Für jede betroffene ID wird der Auswahlrahmen aus der aktuellen Endmenge sichtbar oder unsichtbar.
5. Verarbeiten-Button wird aus `ready()` aktualisiert.
6. Für jeden echten Übergang wird M100 mit dem aktuellen Endzustand angeboten.
7. Die allgemeine `marked`-/Rollendarstellung wird nicht gelesen oder geändert.

## Lebenszyklus

- **Start**: Auswahl leer; allgemeine Markierung entsprechend des Modus; M100=0 für vorhandene Signale/Blindziele.
- **Lokal/K1 setzen**: Übergänge anwenden, Rahmen und M100 aktualisieren; keine automatische Fahrstraßenanforderung.
- **Lokal/K1 entfernen**: Übergang und M100 aktualisieren; allgemeine Markierung unverändert.
- **Abbrechen/Verarbeiten**: Auswahl vollständig leeren und alle echten 1→0-Übergänge melden; allgemeine Markierung unverändert.
- **Reset**: Auswahl leeren und M100 aktualisieren; Brokergeneration und existierende Retain-/Sitzungsregeln anwenden.
- **Ende**: Auswahl, ausstehende Ereignisse und Markierungs-Retainzustände der Sitzung verwerfen.

## Keine Persistenzänderung

Elementtyp, `ElementTypId`, Projekt-/Fahrstraßenrollen, `SollStellung`, CSV-/MariaDB-/mrdb-Schema und Validierungsregeln bleiben unverändert. Die Markierung ist ein flüchtiger Simulationszustand.
