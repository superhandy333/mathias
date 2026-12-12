# Datenmodell: K3, K4 und M102

Stand: 2026-12-12. Phase-1-Entwurf zu [spec.md](spec.md).

## Laufzeitentitäten

| Entität | Feld / Bestandteil | Typ / Herkunft | Validierung |
| --- | --- | --- | --- |
| Weiche | `elementId` | vorhandenes `int` | Bestehende Weichen-ID des aktiven Projekts; keine neue Positivitätsregel |
| Weiche | `aufgefahren` | vorhandenes `bool` | `false` nicht aufgefahren, `true` aufgefahren |
| Weiche | `stellung` | abgeleitetes `WeicheStellung` | `-1/0/1`; aus `getStellung()` |
| Weiche | Motor-/Schutzzustand | vorhandene Felder | Motorlauf, Verschluss, Besetzt und Umstellsperre bestimmen AWU |
| K3-Kommando | `id`, `action` | JSON-Ganzzahlen | `action=3`; kein `value`-Feld |
| K4-Kommando | `id`, `action` | JSON-Ganzzahlen | `action=4`; kein `value`-Feld |
| Elementkommando | `value` | optionales `int` | Pflicht für K1/K2; strikt abwesend für K3/K4 |
| M102-Meldung | `id`, `action`, `value` | vorhandenes Telegramm | `action=102`; `value` immer `0` oder `1` |

## Zustandsübergänge

| Vorher aufgefahren | Ereignis | Vorbedingung | Nachher | Meldungen |
| --- | --- | --- | --- | --- |
| `false` | K3/AUFF | vorhandene Weiche, Simulation | `true` | M102 `1`; bei Stellungswechsel zusätzlich M101 `0` |
| `true` | K3/AUFF | vorhandene Weiche | `true` | keine M102/M101 allein durch Wiederholung |
| `true` | K4/AWU | Motor aus, Verschluss `0`, nicht besetzt, keine Umstellsperre | `false`, anschließend vorhandene WU | M102 `0`; spätere M101 beim Endlagenwechsel |
| `false` | K4/AWU | beliebig | `false` | Abweisung; keine M102 |
| `true` | K4/AWU | Guard verletzt | `true` | Abweisung; keine M102 |
| `true` | Reset | Reset ausgeführt | `false` | M102 `0` bei Wertwechsel; M101 nur bei zusätzlichem Stellungswechsel |
| beliebig | ungültiges/retained/fremdes Kommando | abgewiesen | unverändert | Diagnose, keine M102/M101 |
| beliebig | Simulationsende | Broker endet | kein nächster Laufzustand | gespeicherte M102 und ausstehende K3/K4 entfallen |

M102 wird vor oder unabhängig von der späteren Erreichung einer Endlage am tatsächlichen Auffahrzustandswechsel erzeugt. Reset kann mehrere unabhängige Zustandsmeldungen erzeugen: M102 für Auffahrzustand und M101 nur bei geänderter Stellung.

## Broker- und Sitzungszustand

- **Elementkommando**: Gemeinsame FIFO mit Actiontyp, ID, optionalem Wert, Generation und Diagnose; maximale 4096 Einträge.
- **Weichen-ID-Menge**: Gemeinsame Menge für K2/K3/K4, getrennt von K1-Signal-/Blindziel-IDs.
- **QoS-1-Duplikate**: Paket-ID-Prüfung bleibt pro Verbindung unverändert.
- **M102-Retain**: Letzte serialisierte `action=102`-Nutzlast je Weichen-ID.
- **Wiederholungsfilter**: Kanonische M101- und M102-Topics werden aus Fünf-Sekunden-Wiederholung ausgeschlossen; M100/Signale bleiben wiederholbar.

## Thread- und Besitzgrenzen

Der Broker parst K3/K4 und prüft Topic, ID-Menge, Kapazität und Generation. Modellreferenzen bleiben in `LupeForm`/`Estw`. Der Simulationstimer nimmt begrenzt Kommandos ab und ruft `Auffahren()`/`AWU()` auf. Auffahr- und Stellungscallbacks laufen im Simulationsthread, übergeben nur Topic/Nutzlast an die bestehende Brokerqueue und fangen Veröffentlichungsfehler mit Diagnose ab.

## Persistenz

Keine Änderung an Projektdaten, Datenquellen, `structs.h`, Validierung oder Laden. Auffahrzustand und Motor-/Schutzzustand bleiben Laufzeitdaten.
