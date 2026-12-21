# UI- und Zustandsvertrag: Fahrstraßen-Editor

## Geltungsbereich

Der Vertrag beschreibt die beobachtbare Bedienung des Werkzeugfensters
„Fahrstrassen-Edit“ und die Kreismarkierungen im Lupenfenster für „Edit“ und
„Löschen“. Er definiert keine neue externe API.

## Eingaben

### Fahrstraßenauswahl

- Genauer Wert: stabile ID einer Fahrstraße aus der aktuellen Liste oder keine
  Auswahl.
- Reaktion: Bei einer geänderten ID werden Elementselektion und Typauswahl
  zurückgesetzt; die Kreisstile werden aus den Zuordnungen der neuen Fahrstraße
  vollständig neu bestimmt.

### Bearbeitungsart

| Wert | Typauswahl | Eigenschaftsliste |
| --- | --- | --- |
| Neu | sichtbar, sofern Fahrstraße gewählt | nicht sichtbar |
| Edit | nicht sichtbar | mit vorhandener Zuordnung sichtbar, sonst leer/ausgeblendet |
| Löschen | nicht sichtbar | nicht sichtbar |

Ohne Fahrstraßenauswahl bleiben diese Controls nicht bedienbar und nicht
sichtbar.

### Lupenklick

| Bearbeitungsart | Ziel | Ergebnis |
| --- | --- | --- |
| Edit | vorhandene Zuordnung der gewählten Fahrstraße | Zuordnung auswählen und Eigenschaften anzeigen |
| Edit | nicht zugeordnetes Element oder leere Fläche | keine Änderung |
| Löschen | vorhandene Zuordnung der gewählten Fahrstraße | Zuordnung entfernen und Markierung aktualisieren |
| Löschen | nicht zugeordnetes Element oder leere Fläche | keine Änderung |
| Neu | zulässiges nicht zugeordnetes Element bei gewähltem Typ | bestehende Anlegefunktion |

## Ausgaben und Darstellung

### Eigenschaftsliste

In „Edit“ enthält eine gültige Auswahl die unveränderliche Darstellung von
Elementname und Fahrstraßen-Elementtyp sowie die bestehende bearbeitbare
Sollstellung. Der Typ der Zuordnung darf durch die ausgeblendete Typauswahl nicht
geändert werden.

### Kreismarkierung

Für jedes dargestellte Element gilt:

1. Keine ausgewählte Fahrstraße: kein Editor-Kreis.
2. Element gehört nicht zur ausgewählten Fahrstraße: kein Editor-Kreis.
3. „Edit“ oder „Löschen“ und Element gehört zur gewählten Fahrstraße:
   dünner, nicht ausgefüllter Kreis.
4. „Neu“: bestehende typabhängige Füllung bleibt unverändert.

Elementtypunterschiede innerhalb der Fahrstraße dürfen in „Edit“ und „Löschen“
keine unterschiedliche Füllung oder sonstige zusätzliche Hervorhebung erzeugen.

## Übergangsregeln

- Edit → Löschen: vorherige Elementselektion und Eigenschaftswerte werden
  entfernt; Typauswahl bleibt ausgeblendet; Kreise bleiben Umrisse.
- Löschen → Edit: Eigenschaftsliste bleibt bis zu einer neuen Elementauswahl
  leer/ausgeblendet; Kreise bleiben Umrisse.
- Fahrstraße A → B: nur B zugeordnete Elemente werden markiert; gemeinsame
  Elemente bleiben genau einmal sichtbar.
- Edit/Löschen → Neu: vorhandene „Neu“-Controls und typbezogene Markierung werden
  wiederhergestellt.
- Keine Bedienart darf die rechteckige Fahrstraßenauswahl oder die Vorschau des
  Simulationsmodus verändern.

## Fehler- und Leerlaufregeln

- Ein nicht gültiger Lupenklick erzeugt keine neue Meldung und keine
  Teiländerung.
- Ungültige Sollstellung folgt den bestehenden Fehler- und Zurücksetzregeln.
- Technische oder fachliche Speicherfehler, Prüfung und Verwerfen sind von diesem
  Vertrag unberührt.
