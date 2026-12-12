# Datenmodell: Umstellsperre, K5, M105 und AWU

Stand: 2026-12-12. Phase-1-Entwurf zu [spec.md](spec.md).

## Laufzeitentitäten

| Entität | Feld / Bestandteil | Typ / Herkunft | Validierung |
| --- | --- | --- | --- |
| Weiche | `elementId` | vorhandenes `int` | Vorhandene Weiche der aktiven Simulation |
| Weiche | `umstellsperre` | vorhandenes `bool` | `false` entsperrt, `true` gesperrt |
| Weiche | `aufgefahren` | vorhandenes `bool` | WUE darf bei `true`; AWU nur bei `true` |
| Weiche | `besetzt` | vorhandenes `bool` | AWU nur bei `false` |
| Weiche | Motor-/Verschlusszustand | vorhandene Felder | AWU nur Motor aus und Verschluss `0` |
| K5-Kommando | `id`, `action`, `value` | JSON-Ganzzahlen | `action=5`; `value` genau `0` oder `1` |
| M105-Meldung | `id`, `action`, `value` | vorhandenes Telegramm | `action=105`; `value` immer `0` oder `1` |

## Zustandsübergänge

| Vorher | Ereignis | Vorbedingungen | Nachher | Meldung |
| --- | --- | --- | --- | --- |
| gesperrt | WUE/K5 value 0 | Motor aus; Stellung/Auffahrzustand unmaßgeblich | entsperrt | M105 `0` |
| gesperrt | WUE/K5 value 0 | Motor läuft | gesperrt | Abweisung; keine M105 |
| entsperrt | WUE | beliebig | entsperrt | keine |
| entsperrt | WUS/K5 value 1 | vorhandene WUS-Setzbedingungen erfüllt | gesperrt | M105 `1` |
| gesperrt | WUS/K5 value 1 | Ziel bereits erreicht | gesperrt | keine |
| aufgefahren + gesperrt | AWU | beliebiger Besetzt-/Motor-/Verschlussstatus | Auffahrzustand bleibt; AWU abgewiesen | keine |
| aufgefahren + entsperrt | AWU | unbesetzt, Motor aus, Verschluss `0` | nicht aufgefahren, WU nach rechts beginnt | M102 `0`, später M101 `1` |
| aufgefahren + entsperrt | AWU bei Besetzt | besetzt `true` | unverändert | Diagnose |
| gesperrt | Reset | Reset ausgeführt und Zustand wechselt | entsperrt | M105 `0` |
| beliebige Auffahr-/Motorlage | Auffahren | Auffahrbefehl wirksam | aufgefahren, Stellung `0`, Motor aus | M102 `1`; M101 `0` nur bei tatsächlichem Stellungswechsel |

WUE ändert ausschließlich `umstellsperre`. K5/M105 werden nicht mit Auffahr- oder Stellungszustand kombiniert. `Auffahren()` beendet einen laufenden Motor unmittelbar, setzt/behält Stellung `0` und verhindert weitere Motorschritte im Auffahrzustand.

## Brokerzustand

- **K5**: Gemeinsame Elementkommando-Queue, Action 5, optionaler Wert ist für K5 zwingend `0/1`.
- **Weichen-ID-Menge**: K2–K5 verwenden dieselbe Menge vorhandener Weichen.
- **M105-Retain**: Letzte `action=105`-Nutzlast je Weichen-ID.
- **Wiederholungsfilter**: M101, M102 und M105 werden nicht periodisch wiederholt; M100 und Signale bleiben.

## Persistenz und Threading

Sperrzustand bleibt Laufzeitfeld in `Weiche`. K5 wird im Simulationsthread verarbeitet; M105-Callback läuft nach der Mutation im selben Thread und übergibt nur Topic/Nutzlast an den Broker. Keine Modellreferenz oder neue Persistenz.
