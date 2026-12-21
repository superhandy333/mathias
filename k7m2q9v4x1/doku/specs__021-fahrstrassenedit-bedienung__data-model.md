# Datenmodell: Fahrstraßen-Editor für Edit und Löschen

## Geltungsbereich

Das Feature führt keine persistenten Felder oder Tabellenänderungen ein. Die
folgenden Zustände beschreiben ausschließlich den vorhandenen Arbeitsbestand des
Fahrstraßen-Editors und dessen Darstellung.

## Entitäten

### Fahrstraße

**Bestehende Felder**

- `Id`: stabile technische Kennung
- `ProjektId`: Zugehörigkeit zum geöffneten Projekt
- `Bezeichnung`, `Beschreibung`, `TypId`
- `Fahrstrassenelemente`: aktuelle Arbeitsmenge der Zuordnungen

**Darstellungsbeziehungen**

- Höchstens eine Fahrstraße des Werkzeugfensters ist ausgewählt.
- Ohne Auswahl gibt es keine fahrstraßenbezogene Kreismarkierung.
- Ein Fahrstraßenwechsel ersetzt die markierte Menge vollständig.

### Fahrstraßen-Elementzuordnung

**Bestehende Felder**

- `Id`: stabile Kennung der Zuordnung
- `FahrstrasseId`
- `ElementId`
- `TypId`: Fahrstraßen-Elementtyp
- `SollStellung`

**Regeln**

- Für dieselbe Fahrstraße und dasselbe Element besteht höchstens eine Zuordnung.
- Auswahl und Löschung erfolgen anhand dieser Zuordnung, nicht anhand eines
  angezeigten Elementnamens.
- Bearbeiten der Sollstellung verändert keine Typzuordnung.
- Löschen entfernt nur die Zuordnung.

### Bearbeitungszustand

**Zustandswerte**

- `Neu`
- `Edit`
- `Loeschen`

**Querschnittszustände**

- `selectedRouteId`: ausgewählte Fahrstraße oder leer
- `selectedMemberId`: ausgewählte vorhandene Zuordnung oder leer
- `selectedRoleId`: intern vorhandene Typauswahl oder leer

## Sichtbarkeits- und Verhaltensmodell

| Bearbeitungsart | Fahrstraße | Typauswahl | Eigenschaftsliste | Sollstellungseingabe | Klick auf Lupe |
| --- | --- | --- | --- | --- | --- |
| Ohne Auswahl | nein | aus | aus | aus | keine Zuordnung |
| Neu | ja | sichtbar | aus | sichtbar | neue Zuordnung nach vorhandenen Regeln |
| Edit | ja | aus | sichtbar, sobald eine Zuordnung gewählt ist | über Eigenschaftsliste | vorhandene Zuordnung auswählen |
| Löschen | ja | aus | aus | aus | vorhandene Zuordnung löschen |

## Markierungsmodell

| Zustand | Ergebnis |
| --- | --- |
| Keine Fahrstraße gewählt | `None` |
| Element nicht der gewählten Fahrstraße zugeordnet | `None` |
| „Neu“, Element mit gewähltem Typ zugeordnet | `Filled` |
| „Neu“, Element mit anderem Typ zugeordnet | `Outline` |
| „Edit“, Element zugeordnet | `Outline` |
| „Löschen“, Element zugeordnet | `Outline` |

Der Rollenzustand darf in „Edit“ und „Löschen“ existieren, beeinflusst aber
keinen sichtbaren Markierungsstil. Er darf erst in „Neu“ wieder zur bestehenden
typbezogenen Darstellung beitragen.

## Zustandsübergänge

1. **Fahrstraße wählen**
   - `selectedRouteId` wird gesetzt.
   - `selectedMemberId` und `selectedRoleId` werden zurückgesetzt.
   - Markierungsmenge wird aus der neuen Fahrstraße aufgebaut.
2. **In „Edit“ wechseln**
   - `selectedMemberId` wird geleert.
   - Typauswahl wird ausgeblendet.
   - Eigenschaftsliste ist leer beziehungsweise ausgeblendet.
   - Zugeordnete Elemente werden mit `Outline` markiert.
3. **Zuordnung in „Edit“ anklicken**
   - `selectedMemberId` wird aus der Zuordnung gesetzt.
   - Eigenschaftsliste zeigt Name, Typ und Sollstellung.
   - Markierungsstil bleibt `Outline`.
4. **In „Löschen“ wechseln**
   - `selectedMemberId` wird geleert.
   - Typauswahl und Eigenschaftsliste werden ausgeblendet.
   - Zugeordnete Elemente bleiben `Outline`.
5. **Zuordnung in „Löschen“ anklicken**
   - Nur die Zuordnung wird entfernt.
   - Deren Markierung wird `None`.
6. **Zurück nach „Neu“**
   - `selectedMemberId` bleibt leer.
   - Typauswahl und Sollstellung werden wieder sichtbar.
   - Bestehende typbezogene Füllung wird wieder wirksam.

## Validierung und Persistenz

- Keine neuen Validierungsregeln.
- Sollstellungsvalidierung bleibt unverändert.
- Zulässige Element-/Fahrstraßen-Elementtyp-Kombinationen bleiben unverändert.
- Speichern, Verwerfen, Prüfen und Konfliktbehandlung verwenden die vorhandenen
  Arbeitsdaten ohne zusätzliches Schema.
