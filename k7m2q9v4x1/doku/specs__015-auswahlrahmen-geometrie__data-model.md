# Datenmodell: Auswahlrahmen-Geometrie

Bezug: [spec.md](spec.md), [research.md](research.md), [Darstellungsvertrag](contracts/selection-frame-geometry.md). Die Daten sind rein visuell und flüchtig; keine persistente Modell- oder Datenbankänderung.

## Auswahlrahmen

Der bestehende Fahrstraßenauswahlzustand wird nicht verändert. Der Rahmen besitzt zusätzlich ein typbezogenes Geometrieprofil.

| Feld | Typ / Bedeutung | Regel |
| --- | --- | --- |
| `elementType` | Signal oder Blindziel | Bestimmt das anzuwendende Geometrieprofil. |
| `left` | lokale horizontale Koordinate | Symbolkante links minus optischer Freiraum. |
| `top` | lokale vertikale Koordinate | Oberhalb der Gleislinie mit optischem Freiraum; beim Signal zusätzliches Luftmaß. |
| `width` | positive lokale Breite | Statische Symbolbreite plus beidseitiger kleiner Freiraum. |
| `height` | positive lokale Höhe | Statische Symbolhöhe plus vertikaler oberer/unterer Freiraum. |
| `color` | vorläufig Magenta | Unverändert aus bestehender Auswahldarstellung. |
| `filled` | false | Unverändert ungefüllter Rahmen. |
| `lineWidth` | bestehende Linienbreite | Keine Änderung durch Feature 015. |

## Signal-Rahmenprofil

| Beziehung | Kanonische Vorgabe |
| --- | --- |
| horizontale Symbolebene | Vollständige statische Signalbreite einschließlich Fuß/Schirmkonstruktion |
| horizontale Ränder | Nur kleiner beidseitiger Freiraum |
| vertikale Ränder | Gleislinie eingeschlossen; oberer und unterer Freiraum sichtbar |
| namenseitige Linie | Im freien Zwischenraum zwischen Signalfuß und Bezeichnungstext |
| Gleislinienabstand | Mindestens so groß wie der Abstand zwischen Signalfuß und namenseitiger Rahmenlinie |
| Signalbegriff | Keine geometrische Änderung bei HSV/VSV/ZS1/SS |

Der Namensbezug ist seitenabhängig: Rotation und Spiegelung bestimmen, welche lokale Seite der namenseitigen Darstellung entspricht. Der Rahmen bleibt auf dem vorhandenen Elementknoten.

## Blindziel-Rahmenprofil

| Beziehung | Kanonische Vorgabe |
| --- | --- |
| horizontale Symbolebene | Dreieckbreite einschließlich sichtbarer breiter Dreieckseite |
| horizontale Ränder | Nur kleiner beidseitiger Freiraum |
| vertikale Ränder | Gleislinie und Dreieck plus kleiner vertikaler Freiraum |
| Signalfuß-/Namensregel | Nicht anwendbar |

Die Gleislinie ist Bestandteil des vertikalen Rahmenbereichs, nicht der horizontalen Breitenermittlung. Vom Dreieck getrennte Zielmelder bleiben außerhalb der horizontalen Symbolgrenzen.

## Zustandsregeln

- Auswahlan/Aus ändern ausschließlich die Sichtbarkeit des Rahmens, nicht dessen Maße.
- Rotation, Spiegelung und Zoom verändern den gesamten Elementknoten, nicht nur den Rahmen.
- Signal-/Blindzielstatusänderungen dürfen das Geometrieprofil nicht dynamisch verändern.
- Allgemeine Markierung und Rollmarkierung bleiben unabhängig vom Rechteckprofil.
- K1/M100 lesen ausschließlich `selected` beziehungsweise Istzustand; Geometriemaße sind dort nicht vorhanden und nicht relevant.
- Der Auswahlrahmen wird nach den typbezogenen Gleis-/Symbolprimitiven erzeugt, damit er bei Überschneidungen zuletzt und sichtbar darüber gezeichnet wird.

## Validierungsregeln

- `width > 0`, `height > 0`.
- `left + width` bleibt innerhalb der Elementzelle.
- Beim Signal ist `50 - top` mindestens so groß wie die horizontale Lücke zwischen Signalfuß und namenseitiger Rahmenkante.
- Horizontale Grenzlinien schneiden weder Symbol noch Text.
- Rahmengrenzen liegen nur im optischen Freiraum außerhalb der statischen Symbolgrenzen.
- Keine Überzeichnung von Signalfuß, Schirmen, Dreieck oder Namen.

## Lebenszyklus

1. Typbezogenes Profil beim Initialisieren des LupeElements setzen.
2. Auswahlzustand steuert Sichtbarkeit.
3. Rotation/Spiegelung/Zoom transformieren Rahmen und Symbol gemeinsam.
4. Elementersetzung erhält das typbezogene Profil des neuen Elements.
5. Schließen/Neuaufbau entfernt die Primitive mit der vorhandenen CAD-Lebensdauer.
