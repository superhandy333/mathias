# Datenmodell: WUE-/WUS-Kontextmenü

Stand: 2026-12-12. Phase-1-Entwurf zu [spec.md](spec.md).

## Laufzeitentitäten

| Entität | Feld / Bestandteil | Typ / Herkunft | Validierung |
| --- | --- | --- | --- |
| `LupeWeiche` | Elementname | vorhandener `std::string` aus `LupeElement` | Nicht leer angenommen; erscheint unverändert in Diagnose |
| `LupeWeiche` | Simulationsbedienung | neues `bool` in Initialisierungsdaten | `true` nur für aktive Simulation |
| `LupeWeiche` | Diagnose-Callback | optionaler `std::function<void(std::string const &)>` | Nur im Simulationsmodus gebunden; darf einmal pro Abweisung aufgerufen werden |
| `LupeWeiche` | WUE-Befehl | neue konstante Command-ID | Im Menü ausschließlich bei Simulationsbedienung sichtbar |
| `Weiche` | `umstellsperre` | vorhandenes `bool` | `false` Ziel WUE; `true` Ziel WUS |
| M105 | vorhandener Zustandswechsel-Callback | `std::function<void(bool)>` | Nur bei tatsächlichem Übergang, nicht bei lokaler Abweisung |

## Menümodell

| Modus | WUS | WUE | Diagnose |
| --- | --- | --- | --- |
| Simulation | Ziel `gesperrt` | Ziel `entsperrt`, sichtbar direkt nach WUS | Exakte lokale Abweisung über Callback |
| Edit / Fahrstraßenedit | bisheriges Toggle | nicht sichtbar | keine neue Diagnose |

Die Position `WUE` liegt direkt zwischen `WUS` und `AWU`; die Reihenfolge aller
anderen bestehenden Einträge bleibt gleich.

## Befehlsübergänge

| Vorher | Befehl | Fachprüfung | Nachher | Ausgabe |
| --- | --- | --- | --- | --- |
| entsperrt | WUE | Ziel bereits erreicht | entsperrt | `<Elementname>,WUE,abgewiesen` |
| gesperrt, Motor aus | WUE | Modell erlaubt Änderung | entsperrt | keine Abweisung; M105 `0` |
| gesperrt, Motor läuft | WUE | Modell lehnt Änderung ab | gesperrt | `<Elementname>,WUE,abgewiesen`; keine M105 |
| gesperrt | WUS | Ziel bereits erreicht | gesperrt | `<Elementname>,WUS,abgewiesen` |
| entsperrt, Bedingungen erfüllt | WUS | Modell erlaubt Änderung | gesperrt | keine Abweisung; M105 `1` |
| entsperrt, Bedingungen nicht erfüllt | WUS | Modell lehnt Änderung ab | entsperrt | `<Elementname>,WUS,abgewiesen`; keine M105 |

## Invarianten

- Abweisung und Zustandsänderung schließen sich für einen lokalen WUE-/WUS-Befehl
  aus.
- Eine Abweisung erzeugt genau einen Diagnoseaufruf.
- Erfolgreiche Befehle erzeugen keinen Abweisungstext.
- Diagnoseausgaben enthalten exakt Kommata ohne zusätzliche Leerzeichen.
- Die bestehende K5-Idempotenz und MQTT-Diagnose bleiben unverändert.
- Außerhalb der Simulation wird kein WUE-Befehl erzeugt.
