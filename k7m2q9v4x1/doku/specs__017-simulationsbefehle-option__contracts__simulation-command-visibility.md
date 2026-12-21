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

- Alle Elemente: `Reset` (ID 9)
- Weiche: `Besetzt` (ID 13), `Vs++` (ID 14), `Vs--` (ID 15), `Auffahren` (ID 16), `BEAB None` (ID 17), `BEAB Rangier` (ID 18), `BEAB Zug` (ID 19), `BEAC None` (ID 20), `BEAC Rangier` (ID 21), `BEAC Zug` (ID 22)
- Signal: `HSV -3 Kennlicht` (ID 13), `HSV -2 freies RS` (ID 14), `HSV -1 RS mit Fahrstr` (ID 15), `HSV 0` (ID 16), `HSV 100` (ID 17), `BEAA None` (ID 21), `BEAA Rangier` (ID 22), `BEAA Zug` (ID 23), `BEAB None` (ID 24), `BEAB Rangier` (ID 25), `BEAB Zug` (ID 26), `BEAF` (ID 27), `FUEM None` (ID 28), `FUEM Rangier` (ID 29), `FUEM Zug_B` (ID 30), `FUEM Zug_R` (ID 31), `ZIF None` (ID 32), `ZIF Rangier` (ID 33), `ZIF Zug` (ID 34)
- Blindziel: `ZIF None` (ID 14), `ZIF Rangier` (ID 15), `ZIF Zug` (ID 16)
- Auflöseelement: `AUF true` (ID 14), `AUF false` (ID 15)

### Option an

Das Elementmenü zeigt BB und die für diesen Elementtyp erlaubten SB-Einträge gemäß der aktualisierten Katalogtabelle vom 2026-12-21. Die Reihenfolge wird nicht neu sortiert.

## Trennlinien

- Eine Trennlinie bleibt nur zwischen zwei verbliebenen sichtbaren Menügruppen.
- Führende, doppelte oder abschließende Trennlinien werden nicht als leere Gruppen ausgegeben.
- Entfernte SB-Blöcke erzeugen keine zusätzlichen sichtbaren Trenner.

## Unveränderte Bereiche

- Beschriftungen, CommandIDs und `ExecuteCommand`-Verhalten.
- Bestehende Sichtbarkeit von `WUE` nur bei Simulationskennzeichnung.
- Reguläre BB-Befehle wie `HaGT`, `SS`, Weichenbedienung sowie `VSV`, `ZS1` und die Gleis-BEA-Einträge.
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
