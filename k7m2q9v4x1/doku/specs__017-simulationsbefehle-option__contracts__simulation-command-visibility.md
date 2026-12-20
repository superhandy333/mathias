# UI-Vertrag: Sichtbarkeit von Simulationsbefehlen

Bezug: [spec.md](../spec.md), [data-model.md](../data-model.md).

## Ansichtseintrag

```text
Menü: Ansicht
Eintrag: Simulationsbefehle
Art: anhakbar
Default: aus
Speicherung: projektbezogen
```

Die Position wird bei den übrigen Sichtoptionen eingeordnet, vor dem Separator zum „Werkzeugfenster anzeigen“.

## SB-Filter

### Option aus

Elementtypmenü enthält alle vorhandenen BB-Befehle und die für BB-Menüstruktur nötigen Trennlinien. Folgende SB-Einträge fehlen:

- Alle Elemente: `Reset`
- Weiche: `Besetzt`, `Vs++`, `Vs--`, `Auffahren`, `BEAB None/Rangier/Zug`, `BEAC None/Rangier/Zug`
- Signal: `HSV -3 Kennlicht`

### Option an

Das Elementmenü entspricht dem Bestandsmenü einschließlich der für diesen Elementtyp erlaubten SB-Einträge. Die Reihenfolge wird nicht neu sortiert.

## Trennlinien

- Eine Trennlinie bleibt nur zwischen zwei verbliebenen sichtbaren Menügruppen.
- Führende, doppelte oder abschließende Trennlinien werden nicht als leere Gruppen ausgegeben.
- Entfernte SB-Blöcke erzeugen keine zusätzlichen sichtbaren Trenner.

## Unveränderte Bereiche

- Beschriftungen, CommandIDs und `ExecuteCommand`-Verhalten.
- Bestehende Sichtbarkeit von `WUE` nur bei Simulationskennzeichnung.
- Reguläre BB-Befehle wie `HaGT`, `SS`, Weichenbedienung und vorhandene Signal-/ZIF-/BEA-Einträge.
- Auswahl, ESTW-Zustände, Fahrstraßen und MQTT.

## Persistenz

```text
Schlüssel: estw3_lupe_project_<Projekt-ID>_simulation_commands_visible
Werte: true oder false
Fehlender Wert: false
```

Der Schlüssel wird beim Umschalten und beim Schließen geschrieben. Beim Öffnen derselben Projekt-Simulation wird er vor Menübenutzung gelesen.

## Prüfwerte

Automatisch prüfbar:

- SB-Matrix exakt wie oben,
- keine fremden Elementtyp-Einträge,
- BB-Menge unverändert,
- Separatornormalisierung,
- Default false,
- projektspezifisch unterschiedliche Werte.

Manuell zu prüfen:

- sofortige Wirkung beim nächsten Popup,
- optische Menüposition,
- reguläre Bedienbarkeit und Trennlinien,
- Wiederherstellung nach Schließen/Wiederöffnen.
