# Recherche: Fahrstraßen-Editor für Edit und Löschen vereinfachen

## Ziel

Die bestehende Bedingungs-, Auswahl- und Markierungslogik so gezielt anpassen,
dass „Edit“ und „Löschen“ die beauftragte vereinfachte Oberfläche zeigen, ohne
„Neu“, Datenmodell oder Persistenz zu verändern.

## Entscheidungen

### 1. Sichtbarkeit im Werkzeugfenster zentral bestimmen

**Decision**: Die Sichtbarkeit von Typauswahl, Sollstellung und Eigenschaftsliste
wird ausschließlich aus ausgewählter Fahrstraße, Bearbeitungsart und vorhandener
Elementzuordnung abgeleitet.

**Rationale**: Die vorhandene zentrale Zustandsaktualisierung in `ToolForm`
setzt bereits die Controls. Eine zusätzliche, getrennte Sichtbarkeitssteuerung
in den Aufrufern würde zu widersprüchlichen Übergangszuständen führen.

**Alternatives considered**:
- Controls nur bei Mausereignissen direkt ein-/ausblenden: verworfen, weil
  Fahrstraßen-, Modus- und Speichervorgänge dieselben Ereignisse erneut
  synchronisieren müssten.
- Bedienelemente entfernen und neu anlegen: verworfen, weil bestehende
  Kontrollidentitäten, Tests und gespeicherte Positionslogik dadurch unnötig
  betroffen wären.

### 2. Typzustand intern erhalten, aber in Edit/Löschen nicht hervorheben

**Decision**: Der vorhandene Rollenzustand wird nicht als neue Datenänderung
gelöscht. In „Edit“ und „Löschen“ wird er bei der Berechnung der Lupe-Markierung
nicht berücksichtigt; nur „Neu“ darf daraus einen gefüllten Kreis ableiten.

**Rationale**: Die Eigenschaftsauswahl setzt aktuell die zugehörige Rolle im
Arbeitsmodell. Ein Umbau dieser Modelllogik ist für die sichtbare Anforderung
nicht nötig. Das Unterdrücken der Hervorhebung schützt zugleich „Neu“ vor einer
unbeabsichtigten Änderung der vorhandenen Auswahl beim Zurückwechseln.

**Alternatives considered**:
- Rolle beim Eintritt in Edit/Löschen löschen: verworfen, weil damit der
  bestehende Zustand für „Neu“ verändert werden könnte.
- `selectedMember` und Rolle im Datenmodell voneinander trennen: verworfen,
  weil dies über den UI-spezifischen Auftrag hinausgeht.

### 3. Kreisstil für jedes zugeordnete Element auf Umriss festlegen

**Decision**: In „Edit“ und „Löschen“ wird die vorhandene Unterscheidung
`zugeordnet / nicht zugeordnet` verwendet. Zugeordnet erzeugt unabhängig vom
Elementtyp stets `Outline`, nicht zugeordnet stets `None`.

**Rationale**: Die vorhandenen Stile decken den Auftrag vollständig ab. Eine
neue Grafikform oder Farbregel ist nicht erforderlich.

**Alternatives considered**:
- Den ausgewählten Typ nur zurücksetzen und den bestehenden Stil berechnen:
  verworfen, weil ein zufälliger oder intern wiederhergestellter Typzustand
  dennoch Füllungen erzeugen könnte.
- Eine neue Markierungsart einführen: verworfen, weil `Outline` bereits die
  fachlich gewünschte dünne Kreislinie darstellt.

### 4. Bestehende Auswahl- und Löschmechanik beibehalten

**Decision**: Klickauswahl und Löschung bleiben im vorhandenen `LupeForm`-Pfad
über stabile Zuordnungsbeziehungen. Nur Darstellungsaktualisierung nach dem
Löschvorgang wird mit dem neuen Stil betrachtet.

**Rationale**: Die vorhandenen Abläufe erfüllen die Daten- und Validierungsregeln
bereits; der Auftrag verändert allein Darstellung und Bedienbarkeit.

**Alternatives considered**:
- Separater neuer Löschmodus in der Lupendarstellung: verworfen, da ohne
  fachlichen Mehrwert und mit erhöhtem Konflikt-/Fehlerrisiko.

### 5. Verifikation auf vorhandenen CTest-Pfad ausrichten

**Decision**: `tests/fahrstrassen_tests.cpp` bleibt der primäre
Regressionsträger und wird über den bestehenden `mrdb_fahrstrassen`-CTest-Pfad
ausgeführt. Ein separater Test wird nur nötig, wenn die reine Markierungslogik
nicht sinnvoll im vorhandenen Ziel erreichbar ist.

**Rationale**: Der Test kompiliert bereits Werkzeugfenster und Fahrstraßenmodell
und deckt Auswahl, Properties, Rollenfilter und Löschung ab.

**Alternatives considered**:
- Nur manuelle Abnahme: verworfen, weil vorhandene Control- und Modellprüfungen
  die überwiegenden Regeln automatisiert prüfen können.
- Vollständige CTest-Suite für diesen kleinen Scope: als Endabsicherung möglich,
  aber nicht als primärer selektiver Prüfpfad.

## Findings aus dem Ist-Zustand

- `ToolForm::updateFahrstrassenControlState()` zeigt Typauswahl derzeit bei
  jeder ausgewählten Fahrstraße; dies ist die zentrale Stelle für FR-004 und
  FR-005.
- Das PropertyGrid wird schon modusabhängig nur bei „Edit“ und vorhandener
  Elementselektion angezeigt; dieses Verhalten ist für FR-002 beizubehalten.
- `LupeForm::refreshLupePresentation()` liefert aktuell die Rolle unabhängig von
  der Bearbeitungsart an die Markierungsstilfunktion; diese Abhängigkeit muss
  für Edit/Löschen entfallen.
- Fahrstraßen- und Moduswechsel setzen die Elementselektion bereits zurück.
- `FahrstrassenElementEditMode::Neu` braucht weiterhin die Typauswahl, um eine
  gültige neue Zuordnung anzulegen.

## Ergebnis

Alle fachlichen Unklarheiten sind aufgelöst. Der Entwurf benötigt weder neue
Persistenz noch neue öffentliche Schnittstellen, Datenfelder oder externe
Integrationen. Er bleibt innerhalb der Constitution.
