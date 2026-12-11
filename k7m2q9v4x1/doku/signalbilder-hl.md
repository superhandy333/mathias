# HL-Signalbilder

Automatisch erzeugt aus [hl-signal.md](../hl-signal.md) mit
[generate_hl.py](generate_hl.py). Prüfung: [verify_hl.py](verify_hl.py).

Die **20 Gruppen** decken **228 Kombinationen** vollständig ab:
HSV 4–16 mit VSV 0–16 sowie die sieben VSV-unabhängigen HSV-Werte -3 bis 3.
Bereichsgrenzen sind einschließlich gemeint. `—` bedeutet VSV ohne Bedeutung.

Positive Werte sind Geschwindigkeiten in Zehnern von km/h: 6 = 60 km/h,
10 = 100 km/h, 16 = 160 km/h = vmax im Projekt. Die Projektbereiche sind
HSV `0..3` (Halt), `4..5`, `6..9`, `10..15`, `16` und VSV `0..3`, `4..9`, `10..15`, `16`.
Die Zuordnung der Zwischenwerte zu den Hl-Klassen ist in der Quelle als
Projektregel dokumentiert; sie definiert keine zusätzlichen DB-Signalbegriffe.

HSV -3 bedeutet Kennlicht, -2 Rangiersignal ohne Rot, -1 Rangiersignal mit Rot
und 0..3 Halt. **Die weißen Lampen bleiben gemäß Aufgabenklärung ausgespart.**
Die Bilder für -3, -2 und -1 sind deshalb ausdrücklich Teildarstellungen und
zeigen die weißen Kenn- bzw. Rangierlichter nicht. Ein dunkles Teilbild bedeutet
bei diesen Codes nicht, dass das vollständige Signal dunkel wäre.

Die vier farbigen Lampen sind immer sichtbar: `gelb1` oben links, `grün` oben
rechts, `rot` mittig, `gelb2` unten links. Unter dem Signalschirm sind die
Lichtstreifen angeordnet: oben Gelb (60-km/h-Klasse), darunter Grün
(100-km/h-Klasse). Beide ergänzen das untere gelbe Licht und leuchten
dauerhaft, nie gleichzeitig. Für HSV 16 bleiben unteres Gelb und beide Streifen aus.

Alle SVGs verwenden dieselbe ViewBox `0 0 60 216`, Lampenradius 8 und einen
schwarzen Rand mit Breite 1,5. Der eigentliche Schirm hat das Format 60 × 180
(1:3); darunter folgen die Lichtstreifen. Die weiße Zeichenfläche sorgt für
sichtbare schwarze Umrisse auch auf dunklen Markdown-Seiten. Die Maße sind
schematisch und in der Quelle dokumentiert.

- `0`: ungefüllter schwarzer Kreis bzw. Rechteckumriss.
- `1`: vollständig farbige Innenfläche mit sichtbarem schwarzem Rand.
- `2`: rechte Innenhälfte farbig, linke ungefüllt, schwarzer Rand (statische Blinkdarstellung).

Die gruppierten SVGs liegen unter `svg/gruppiert/`, die aktualisierten
Einzelgrafiken unter `svg/`. Jede Tabellenzeile hat ihre eigene SVG-Datei.

| HSV | VSV | Signalbild |
|---|---|---|
| -3 | — | ![HL-Signal HSV -3, VSV — (Kennlicht)](svg/gruppiert/hl-hsv-minus3-vsv-ohne.svg) |
| -2 | — | ![HL-Signal HSV -2, VSV — (Rangiersignal ohne Rot)](svg/gruppiert/hl-hsv-minus2-vsv-ohne.svg) |
| -1 | — | ![HL-Signal HSV -1, VSV — (Rangiersignal mit Rot)](svg/gruppiert/hl-hsv-minus1-vsv-ohne.svg) |
| 0..3 | — | ![HL-Signal HSV 0..3, VSV — (Halt / Hp 0)](svg/gruppiert/hl-hsv-00-bis-03-vsv-ohne.svg) |
| 4..5 | 0..3 | ![HL-Signal HSV 4..5, VSV 0..3](svg/gruppiert/hl-hsv-04-bis-05-vsv-00-bis-03.svg) |
| 4..5 | 4..9 | ![HL-Signal HSV 4..5, VSV 4..9](svg/gruppiert/hl-hsv-04-bis-05-vsv-04-bis-09.svg) |
| 4..5 | 10..15 | ![HL-Signal HSV 4..5, VSV 10..15](svg/gruppiert/hl-hsv-04-bis-05-vsv-10-bis-15.svg) |
| 4..5 | 16 | ![HL-Signal HSV 4..5, VSV 16](svg/gruppiert/hl-hsv-04-bis-05-vsv-16.svg) |
| 6..9 | 0..3 | ![HL-Signal HSV 6..9, VSV 0..3](svg/gruppiert/hl-hsv-06-bis-09-vsv-00-bis-03.svg) |
| 6..9 | 4..9 | ![HL-Signal HSV 6..9, VSV 4..9](svg/gruppiert/hl-hsv-06-bis-09-vsv-04-bis-09.svg) |
| 6..9 | 10..15 | ![HL-Signal HSV 6..9, VSV 10..15](svg/gruppiert/hl-hsv-06-bis-09-vsv-10-bis-15.svg) |
| 6..9 | 16 | ![HL-Signal HSV 6..9, VSV 16](svg/gruppiert/hl-hsv-06-bis-09-vsv-16.svg) |
| 10..15 | 0..3 | ![HL-Signal HSV 10..15, VSV 0..3](svg/gruppiert/hl-hsv-10-bis-15-vsv-00-bis-03.svg) |
| 10..15 | 4..9 | ![HL-Signal HSV 10..15, VSV 4..9](svg/gruppiert/hl-hsv-10-bis-15-vsv-04-bis-09.svg) |
| 10..15 | 10..15 | ![HL-Signal HSV 10..15, VSV 10..15](svg/gruppiert/hl-hsv-10-bis-15-vsv-10-bis-15.svg) |
| 10..15 | 16 | ![HL-Signal HSV 10..15, VSV 16](svg/gruppiert/hl-hsv-10-bis-15-vsv-16.svg) |
| 16 | 0..3 | ![HL-Signal HSV 16, VSV 0..3](svg/gruppiert/hl-hsv-16-vsv-00-bis-03.svg) |
| 16 | 4..9 | ![HL-Signal HSV 16, VSV 4..9](svg/gruppiert/hl-hsv-16-vsv-04-bis-09.svg) |
| 16 | 10..15 | ![HL-Signal HSV 16, VSV 10..15](svg/gruppiert/hl-hsv-16-vsv-10-bis-15.svg) |
| 16 | 16 | ![HL-Signal HSV 16, VSV 16](svg/gruppiert/hl-hsv-16-vsv-16.svg) |
