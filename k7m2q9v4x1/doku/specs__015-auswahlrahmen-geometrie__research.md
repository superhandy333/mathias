# Untersuchung und Entwurfsentscheidungen: Auswahlrahmen-Geometrie

Bezug: [spec.md](spec.md), [plan.md](plan.md). Der Code wird als Iststand untersucht; fachliche Vorgaben stammen aus Feature 013 und `.agents/lupeform.md`.

## 1. Gemeinsamer Rahmen versus typbezogene Profile

**Decision**: Den vorhandenen `PCadRect`-Marker und seine Zustandsmethoden behalten, aber zwei Geometrieprofile festlegen: Signal und Blindziel. Die Profile werden bei der typbezogenen Initialisierung gesetzt.

**Rationale**: Das Signal und das Blindzieldreieck besitzen unterschiedliche Positionen und Breiten. Ein gemeinsames 100×50-Rechteck verursacht den aktuellen Fehler. Neue vollständige Zeichnungsimplementierungen wären unnötig.

**Alternatives considered**: Ein einzelnes kleines Rechteck für beide Typen führt bei einer Typart zu ungünstigen Rändern. Ein eigener Rahmen pro Signalbild würde die Stabilität bei wechselnden HSV-Bildern verletzen.

## 2. Signal-Ausdehnung

**Decision**: Die horizontale Signalgrenze aus der vollständigen statischen Symbolkonstruktion bestimmen: nicht aus aktuell sichtbaren Lichtern, sondern aus der umgebenden Symbolgeometrie einschließlich Fuß und Schirmen. Links und rechts nur den kleinen optischen Freiraum hinzufügen.

**Rationale**: Der Signalzustand verändert Sichtbarkeit und Farbe von Teilflächen. Der Rahmen darf bei einem HSV-Wechsel nicht springen. Die statische Konstruktion liegt im vorhandenen skalierten Signalunterknoten.

**Alternatives considered**: Nur aktuell sichtbare Primitive umschließen würde bei Signalbildänderungen dynamische Rahmenmaße erzeugen und wäre visuell unruhig.

## 3. Namenseitige Senkrechte beim Signal

**Decision**: Die senkrechte Linie auf der Beschriftungsseite in den vorhandenen Zwischenraum zwischen Signalfuß und Namensanker setzen. Der Abstand zu beiden wird als kleiner optischer Freiraum definiert. Rotation und Spiegelung bleiben durch den vorhandenen Elementknoten wirksam; keine zweite Bildschirmkoordinatenberechnung einführen.

**Rationale**: Die Namensposition liegt bereits auf einer definierten Seite relativ zum Signal. Eine Rahmenkante im Zwischenraum erfüllt die Benutzerforderung, ohne Text oder Fuß zu verschieben.

**Alternatives considered**: Den Namen verschieben würde die dokumentierte Beschriftungsregel ändern. Die Linie außerhalb des Namens zu setzen würde den Rahmen wieder unnötig breit machen.

## 4. Vertikaler Signalabstand

**Decision**: Ober- und Unterkante des Signalrahmens symmetrischer oder visuell gleichwertig weiter vom statischen Symbol absetzen als die bisherige 50-Einheiten-Kachel. Die Oberkante bleibt jedoch so hoch, dass die Gleislinie innerhalb des Rahmens liegt; keine Anbindung an die Elementfeldränder.

**Rationale**: Der Auftrag fordert sichtbar mehr Luft. Das Symbol hat eine definierte statische Höhe; die gemeinsame 100×50-Geometrie ist weder symbolbezogen noch typgerecht.

**Alternatives considered**: Exakt am sichtbaren Symbol anliegende Kanten wirken optisch hart und erfüllen die Forderung nach Abstand nicht.

Die visuelle Abnahme präzisierte zusätzlich: Der Abstand der parallelen
Rahmenkante zur Gleislinie muss mindestens dem Abstand der namenseitigen
Rahmenkante zum Signalfuß entsprechen. Deshalb wird der obere Signalrand so
gewählt, dass dieser Vergleich statt rein optischer Einschätzung numerisch
prüfbar ist.

## 5. Blindzielgeometrie

**Decision**: Das Blindzielprofil aus Dreieck und dessen kleinem Freiraum ableiten. Die Gleislinie bleibt innerhalb der vertikalen Rahmenhöhe, gehört aber nicht zur horizontalen Breitenbestimmung. Der kleine ZIF-Melder außerhalb des Dreiecks ist nicht Teil des Rahmens.

**Rationale**: Die Spezifikation begrenzt die horizontale Breite auf Dreieck plus Freiraum, verlangt aber zugleich die eingeschlossene Gleislinie. Zustandsmelder sollen nicht zu einer Rahmenverbreiterung führen.

**Alternatives considered**: Den bisherigen gemeinsamen Rahmen nur horizontal zuschneiden würde die Beschriftungs- und Symbolbeziehungen nicht sauber abbilden.

## 6. Transformation

**Decision**: Rahmengeometrie ausschließlich in lokalen Elementkoordinaten setzen. Rotations-, Spiegelungs- und Zoomwirkung übernimmt der vorhandene `cadNode`.

**Rationale**: Der aktuelle Marker liegt bereits im richtigen Transformationsknoten. Eine eigene Berechnung in Bildschirmkoordinaten wäre anfälliger und würde SVG-/Zoomverhalten aufspalten.

**Alternatives considered**: Rahmen nach Ansichtstransformation in Overlay-Koordinaten zeichnen würde Hitbox, SVG und Spiegelung separat behandeln müssen.

## 7. Prüfung

**Decision**: `tests/mqtt_marking_tests.cpp` erweitert prüfen: Signal- und Blindzielrahmen haben unterschiedliche Maße, bleiben innerhalb der Elementzelle, liegen eng um die statische Symbolausdehnung und verändern keine Markierungszustände. Die reine CAD-Prüfung wird durch manuelle Dreh-/Spiegel-/Zoom-/SVG-Abnahme ergänzt.

**Rationale**: Primitive-Maße sind automatisierbar; die Aussage „zwischen Fuß und Text“ ist bei den vorhandenen Testmöglichkeiten teilweise visuell.

**Alternatives considered**: Nur manuelle Prüfung wäre unzureichend für regressionssichere Breiten. Screenshot-Goldens oder Pixelabgleich sind im vorhandenen Testaufbau nicht etabliert.

## Ergebnis

Keine offenen technischen Klärungen. Umsetzung bleibt auf Geometrieparameter und deren Tests beschränkt; Auswahl-, MQTT- und allgemeine Markierungslogik bleiben unverändert.
