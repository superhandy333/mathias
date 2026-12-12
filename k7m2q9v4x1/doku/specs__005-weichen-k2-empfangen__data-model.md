# Datenmodell: Weichenkommando K2 und Meldung M101

Stand: 2026-12-12. Phase-1-Entwurf zu [spec.md](spec.md), Entscheidungen in [research.md](research.md).

## Laufzeitentitäten

| Entität | Feld / Bestandteil | Typ / Herkunft | Validierung und Bedeutung |
| --- | --- | --- | --- |
| Weiche | `elementId` | vorhandenes `int` | Bestehende ID einer Weiche des aktiven Projekts; keine neue Positivitätsregel |
| Weiche | `stellung` | abgeleitetes `WeicheStellung` | `Links=-1`, `None=0`, `Rechts=1`; ausschließlich aus `getStellung()` |
| Weiche | Umstellzustand | vorhandene Modellfelder | Motorlauf, Verschluss, Besetzt, Auffahren, Umstellsperre, PSSL/PSSR begrenzen die Anforderung |
| K2-Kommando | `id` | JSON-Ganzzahl | Muss mit Topic-ID übereinstimmen und K2-Weichenmenge des aktiven Projekts enthalten |
| K2-Kommando | `action` | JSON-Ganzzahl | Genau `2` |
| K2-Kommando | `value` | JSON-Ganzzahl | Genau `-1`, `0` oder `1` |
| K2-Kommando | `generation` | vorhandene/laufzeitbezogene Sitzungsnummer | Nur aktuelle Simulation; wird bei Reset/Neustart verworfen oder geändert |
| M101-Meldung | `id`, `action`, `value` | vorhandenes `mqttdetail::Telegram` | `action=101`, Wert zwingend `-1`, `0` oder `1`, Topic aus derselben ID |

## Abgeleitete K2-Zuordnung

| K2-Wert | Ausgangsstellung | Abgeleitetes Ziel |
| --- | --- | --- |
| `-1` | beliebig | `Links` |
| `1` | beliebig | `Rechts` |
| `0` | `Links` | `Rechts` |
| `0` | `Rechts` | `Links` |
| `0` | `None/0` | `Rechts` |

Die Zuordnung erfolgt beim Verarbeiten im Simulationsthread. Die beim Brokerempfang gültige Nachricht speichert keine Sollstellung aus einem möglicherweise späteren Modellzustand.

## Zustandsübergänge

| Ausgang | Ereignis | Fachliches Ergebnis | Diagnose / Meldung |
| --- | --- | --- | --- |
| gültige Weiche, K2 | Zielgerichtete Anforderung zugelassen | Motor und spätere Zungenbewegung folgen dem bestehenden Modell | Keine M101 für bloße Annahme |
| gültige Weiche, K2 | Ziel bereits erreicht, Motor aus | Zustand bleibt unverändert | Anforderung idempotent; keine M101 |
| gültige Weiche, K2 | fachlich gesperrt/aufgefahren/nicht zulässig | Zustand bleibt unverändert | Diagnose, keine M101 |
| unbekannte ID, falscher Typ, falsche Action/Parameter, retained | Aufnahme/Parsing abgewiesen | Keine Modelländerung | Diagnose und bestehende Verbindungsablehnung |
| Endlage | erster tatsächlicher Motorschritt verlässt Endlage | Stellung `0` | Eine M101 mit `value=0` |
| `0` | Zwischenbewegung ohne Erreichen einer Endlage | Stellung bleibt `0` | Keine weitere M101 |
| `0` | Endlage links/rechts erreicht | Stellung `-1` oder `1` | Genau eine passende M101 |
| Endlage | Auffahren | Stellung `0` | Eine M101, sofern Wert gewechselt hat |
| beliebig | Reset | Reset-Endlage | M101 nur bei tatsächlichem Wertwechsel |
| Simulationsende | Broker und Session enden | Ausstehende K2 und gespeicherte M101 entfallen | Keine Übernahme in neue Sitzung |

Mehrere nachgeholte Motorschritte werden je Schritt geprüft; Übergang `0` und erreichte Endlage dürfen nicht zusammengefasst werden.

## Brokerzustand

- **Kommandoevents**: Gemeinsame begrenzte FIFO mit typisiertem K1- oder K2-Kommando, Element-ID, Wert, Generation und optionaler Diagnose. Maximale Größe bleibt 4096.
- **Gültige ID-Mengen**: Je Aktion getrennt; K1 für Signal/Blindziel, K2 für Weiche. Keine persistente Ablage.
- **QoS-1-Duplikate**: Paket-ID pro Verbindung bleibt bestehender Annahmenachweis. Bekanntes DUP wird nicht erneut in die Kommando-FIFO aufgenommen.
- **M101-Retain**: Bestehende Topic-Map speichert das letzte vollständig serialisierte M101-Telegramm je Weichen-ID nach erfolgreicher Verarbeitung.
- **Periodische Wiederholung**: Bestehende Fünf-Sekunden-Wiederholung überspringt nur kanonische M101-Topics. Andere Topics behalten ihr Verhalten.
- **Abbruchkapazität**: Überlastung erzeugt Diagnose/Overflow; sie ändert die Fachobjekte nicht und verspricht keine nachträgliche Ereignishistorie.

## Thread- und Lebensdauergrenzen

Der Netzwerkthread prüft nur MQTT-Vertrag, freigegebene IDs, Queuekapazität und Generation. Modellreferenzen werden nicht an den Broker übergeben. Der Simulationstimer nimmt begrenzt Ereignisse ab, löst Weichenanforderungen aus und ruft die vorhandene Darstellung fort. M101-Callbacks laufen im Simulationsthread, erzeugen serialisierte Topic-/Nutzlastpaare und reichen sie nur in die bestehende Versandqueue.

Timer werden vor Modellabbau beendet; Broker-, Retain-, Client- und pending-Kommandozustand enden mit der Simulation. Reset erhöht die Generation und verwirft alte ausstehende Kommandos.

## Persistenz und Validierung

Keine Änderung an `structs.h`, CSV, MariaDB, mrdb, Projektfeldern oder `isvalid_estwdata`. K2-Adressierung wird anhand vorhandener Element-ID und `ElementTypId::Weiche` beziehungsweise des vorhandenen Laufzeittyps begrenzt. Anzeigename, Rotation, Spiegelung und Editorstellung sind nicht Teil des Kommandovertrags.
