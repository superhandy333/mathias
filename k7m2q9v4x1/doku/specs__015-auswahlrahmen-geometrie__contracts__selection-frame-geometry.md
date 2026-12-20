# Darstellungsvertrag: Auswahlrahmen-Geometrie

Bezug: [spec.md](../spec.md), [data-model.md](../data-model.md). Der Vertrag beschreibt beobachtbare UI-Geometrie, nicht eine externe Netzwerk-API.

## Gemeinsam

- Typ der Markierung: ungefülltes Rechteck.
- Farbe und Linienbreite: aus der bestehenden Fahrstraßenauswahlmarkierung übernommen.
- Sichtbarkeit: genau dann, wenn das Element fahrstraßenausgewählt ist.
- Transform: dasselbe Elementkoordinatensystem wie Symbol, Rotation, Spiegelung und Zoom.
- Zeichnen: nach Gleis- und Symbolprimitiven, sodass die Rahmenlinien bei einer Überschneidung oben sichtbar bleiben.

## Signal

- Horizontale Breite entspricht der vollständigen statischen Signalsymbolbreite einschließlich Signalfuß und Schirmelementen plus kleinem Freiraum.
- Der Rahmen endet nicht an den Grenzen der 100er Elementzelle, umfasst aber die Gleislinie im symbolnahen horizontalen Abschnitt.
- Die obere und untere Kante besitzen sichtbar mehr Abstand zum Signalsymbol als einen bloßen Kontaktabstand.
- Die namenseitige senkrechte Kante liegt zwischen Signalfuß und Bezeichnungstext, ohne eines davon zu berühren.
- Der Abstand zwischen Gleislinie und paralleler Rahmenlinie ist mindestens so groß wie der Abstand zwischen Signalfuß und namenseitiger Rahmenlinie.
- Die Maße bleiben bei wechselnden Signalbildern stabil.

## Blindziel

- Horizontale Breite entspricht Dreieckbreite plus kleinem Freiraum.
- Gleislinie, ZIF außerhalb des Dreiecks und übrige Elementausdehnung sind nicht Bestandteil der horizontalen Rahmenbreite.
- Vertikale Grenzen umfassen Gleislinie und Dreieck mit kleinem Freiraum.
- Keine Signalfuß-/Name-Zwischenraumregel anwenden.

## Bestandsverhalten

- K1/M100, Auswahlgrenze, Verarbeiten-Button und Zustandsmeldungen bleiben unverändert.
- Allgemeiner Markierungskreis und Fahrstraßen-Editor-Rollenkreis bleiben sichtbar und unabhängig.
- Der Rahmen darf weder Name noch Symbol übermalen; Reihenfolge und CAD-Knoten bleiben kompatibel.

## Prüfwerte

Automatisch prüfbar:

- Signal- und Blindzielrahmen haben unterschiedliche Maße.
- Kein Rahmen überschreitet die Elementzelle.
- Horizontale Breite ist kleiner als die gesamte Elementbreite.
- Namen, Symbol und Rahmen besitzen disjunkte geometrische Bereiche entsprechend Testprofil.
- Sichtbarkeit allein ändert Geometriemaße nicht.
- Die Signalabstände erfüllen die Mindestrelation Gleislinie↔Rahmen ≥ Signalfuß↔Rahmen.

Manuell zu prüfen:

- optische Lesbarkeit des freien Zwischenraums,
- vier Rotationen und beide Spiegelungszustände,
- mindestens drei Zoomstufen,
- langer Elementname,
- SVG-Export.
