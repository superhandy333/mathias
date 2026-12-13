# Implementation Plan: Verbleibende Telegrammaktionen umsetzen

**Branch**: `009-restliche-telegrammaktionen` | **Date**: 2026-12-13 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/009-restliche-telegrammaktionen/spec.md`

## Summary

Der vorhandene MQTT-Kommandoempfang wird von K1–K5 um K6, K7, K8 und K13 erweitert.
K5 bleibt unverändert. K6 bis K13 verwenden dieselbe begrenzte Broker-Queue und
werden erst im Simulationsthread auf das vorhandene Laufzeitmodell angewandt.
Fehlende Istmeldungen M103, M104, M106, M109, M110 und M111 entstehen direkt an
den tatsächlichen Zustandsübergängen. M107/M108 werden von den alten Actions 20/21
auf die verbindlichen Tabellennummern 107/108 umgestellt. Gemeinsame Adapter bauen
Telegramm und Topic; das Broker-Retainverzeichnis bleibt für neue Abonnenten
erhalten, ohne die Zustandsmeldungen periodisch zu wiederholen.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Maßgebliche Grundlage sind die in [spec.md](./spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich)
ausgewählten Abschnitte von `.agents/telegramme.md`, `.agents/MQTT.md`,
`.agents/weiche.md`, `.agents/signale.md` sowie Datenstrukturen, Validierung und Laden.
Originaldateien unter `.agents/` bleiben unverändert.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001; BEST-003 | `mqttmarking` behält den vorhandenen K5-Parser und `mqttweichenadapter` unverändert als Referenzpfad. | Bestehende K5-/M105-Regressionen und neue Sammeltests müssen weiter bestehen. |
| FR-002–FR-006; BEST-004, BEST-008, BEST-009 | `ElementCommandAction` wird um Befahrbarkeitssperre, Signalsperre, Ersatzsignal und HaGT ergänzt. Der Broker erhält getrennte erlaubte ID-Mengen für alle Elemente, Weichen und Signale. | Parsermatrix, fremde Typen, unbekannte IDs, Retain, QoS-1-Duplikate und Queuegrenze. |
| FR-003–FR-005; BEST-007 | `LupeForm` wendet K7/K8/K13 auf vorhandene `Signal`-Objekte und K6 auf `EstwElement` an; die Methoden des Modells entscheiden über fachliche Annahme oder Ablehnung. | Modelltests für gerichtete Sperren, vorhandene Signalguards, K8-Konditionen und K13-Halt. |
| FR-007–FR-009; BEST-006 | `Weiche`, `EstwElement` und `Signal` melden tatsächliche Änderungen über optionale Initialisierungs-Callbacks. M104 leitet sich aus `verschluss == 0` statt aus jedem Zählerinkrement ab. | Callbackzählung bei Start/Stopp, Richtungswechsel, mehrfachen Verschlüssen, Reset und idempotenten Zielen. |
| FR-009–FR-012; BEST-001, BEST-002 | Allgemeine Meldungen verwenden `serializeTelegram` und `elementTopic`; HSV/VSV bleiben in `signalTopic`. Actions 107/108 ersetzen 20/21. Neue Zustandsmeldungen werden retain-fähig, aber nicht periodisch wiederholt. | JSON-/Topic-Verträge, Anfangszustände, Änderungsfolgen, Late Subscribe und elf Sekunden Wiederholungsabgrenzung. |
| FR-013–FR-015; BEST-005 | Queue, Generation, Größenlimits, Retain-Ablehnung, Clienttrennung und Sitzungsreset bleiben im Broker zentral. | Transporttests für alle neuen Actions, Queuevoll, Restart und Meldung als Eingabe. |

## Technical Context

**Language/Version**: C++20  
**Primary Dependencies**: Win32, Winsock, bestehender eingebetteter MQTT-3.1.1-Broker, nlohmann-json im Projekt  
**Storage**: Keine neue Persistenz; Laufzeit-Retainzustände im Broker bis zum Simulationsende  
**Testing**: CTest mit `estw_mqtt_tests`; vorhandene Modell- und UI-nahe MQTT-Tests  
**Target Platform**: Windows-Desktopanwendung `estw3`  
**Project Type**: Bestehendes Win32-Simulationsprogramm mit eingebettetem MQTT-Server  
**Performance Goals**: Keine zusätzliche Simulationsblockade; bestehende maximale Queue von 4096 Kommandos und 64 Ereignisse pro UI-Tick bleibt erhalten  
**Constraints**: Broker-Netzthread greift nicht auf Simulationsobjekte zu; keine persistenten Sessions oder retained Kommandos; externe öffentliche C++-Schnittstellen nicht brechen  
**Scale/Scope**: Aktive Elemente eines geöffneten Projekts; neue Actions 6, 7, 8, 13 sowie Meldungen 103, 104, 106, 107, 108, 109, 110, 111

## Constitution Check

*GATE: Bestanden vor Phase 0; nach Phase 1 erneut geprüft.*

- [x] **I. Verbindliche Quellen**: Sämtliche betroffenen Originalabschnitte und die bestehende Abweichung 20/21 zu 107/108 sind dokumentiert.
- [x] **II. Bestandserhaltung**: BEST-001 bis BEST-009 bleiben explizit erhalten; vorhandenes K1–K5-Verhalten wird nicht neu implementiert.
- [x] **III. C++20**: Änderungen bleiben projektintern und folgen C++20, RAII, `std::function`, Trailing-Return-Types und bestehender Namenskonvention.
- [x] **IV. Architektur und Datenverträge**: Keine Datenspeicherung oder Ladeänderung; bestehender MQTT- und Simulationsgrenzlauf bleibt erhalten.
- [x] **V. Verifikation**: Der Plan umfasst fokussierten Build, `mqtt`-CTest, angrenzende Weichen-/Signalprüfungen und eine ausdrücklich getrennte manuelle Panelabnahme.

**Gate-Ergebnis vor Phase 0**: Keine Verletzung und keine offenen Klärungen.

## Project Structure

### Documentation (this feature)

```text
specs/009-restliche-telegrammaktionen/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── mqtt-restliche-aktionen.md
└── tasks.md                         # erst durch $speckit-tasks
```

### Source Code (repository root)

```text
.
├── mqttmarking.cpp/.h               # Kommandonummern, Parser, Eventtypen
├── mqtttelegram.cpp/.h              # Action-Konstanten, JSON und Topics
├── mqttbroker.cpp/.h                # erlaubte IDs, Intake, Retain/Wiederholung
├── mqttweichenadapter.h             # vorhandener M101/M102/M105-Meldeadapter
├── mqttsignalqueue.h                # atomare HSV/VSV-Aufnahme
├── lupeform.cpp/.h                  # Erzeugung, Initialmeldungen, UI-Thread-Ausführung
├── estw/
│   ├── element.cpp/.h               # M106 und allgemeine Befahrbarkeitssperre
│   ├── weiche.cpp/.h                # M103/M104 und Motor-/Verschlussänderungen
│   └── signal.cpp/.h                # K7/K8/K13-Folgen, M109/M110/M111
└── tests/
    └── mqtt_tests.cpp               # Parser-, Transport-, Modell- und Retain-Regressionen
```

**Structure Decision**: Das bestehende Projekt bleibt unverändert auf einer Ebene.
Keine zusätzliche Bibliothek oder Servicegrenze wird eingeführt. Änderungen werden
am vorhandenen Parser-, Broker-, Modell- und UI-Integrationspfad ergänzt.

## Design Detail

### Kommandoannahme

1. `mqttmarking.h/.cpp` wird zum allgemeinen Elementkommandovertrag: konstante
   Actions und Enumwerte für 6, 7, 8 und 13, mit denselben Größen- und
   Integerprüfungen wie bisher.
2. Das Topic muss Action 6/7/8/13 als kanonische Dezimalzahl enthalten. K6/K7
   verlangen genau `id`, `action`, `value` mit `0` oder `1`; K8/K13 verlangen
   genau `id` und `action`.
3. `MqttBroker::enableElementCommands` erhält neben Markierungs- und
   Weichen-ID-Mengen eine allgemeine Element-ID-Menge und eine Signal-ID-Menge.
   Der Broker wählt anhand der Action die passende Menge. Die API bleibt
   kompatibel über Überladung oder projektinternen Ersatz, sofern keine externen
   Aufrufer betroffen sind.
4. `LupeForm` verarbeitet Kommandoereignisse ausschließlich nach erfolgreicher
   Generationsprüfung. K6 lädt `PEstwElement`, K7/K8/K13 ausschließlich `PSignal`.
   K6 setzt einen gerichteten booleschen Zielwert, statt lokal zu toggeln.

### Fachliche Ausführung

- K7 ruft die vorhandene `Signal::SetFSS`-Prüfung mit dem Zielwert auf. Der
  Meldungspfad meldet nur, wenn sich `FSS` tatsächlich ändert.
- K8 ruft die vorhandene Ersatzsignal-Logik mit `true` auf, nicht mit Toggle.
  `SetZS1` wird intern idempotent und behält alle bestehenden Guards.
- K13 ruft `HaGT` auf. `HaGT` meldet die tatsächlich geänderten HSV-, VSV- und
  Ersatzsignalwerte; unabhängige Sperren bleiben erhalten.
- K6 ruft `setBefahrbarkeitssperre` auf; die Methode wird idempotent und meldet nur
  echte Änderungen.

### Zustandsbenachrichtigungen

- `EstwElementInitData` erhält einen optionalen Callback für Befahrbarkeitssperre.
  Alle abgeleiteten Initialdaten erben ihn. Konstruktor, `reset` und Setter
  melden ausschließlich Übergänge.
- `WeicheInitData` erhält separate optionale Callbacks für Motorlauf und
  booleschen Verschluss. Eine private Motor-Zuweisungsroutine meldet vor/nach
  `None`, `Linkslauf`, `Rechtslauf`; alle Start-, Stopp-, Richtungswechsel-,
  Auffahr- und Resetpfade verwenden sie. Der Verschluss-Callback wird nur beim
  Übergang `0 ↔ >0` ausgelöst.
- `SignalInitData` erhält Callbacks für Wiederholungssperre, Signalsperre und
  Ersatzsignal. Ihre Setter, Fahrtanforderungen, HaGT und Reset werden an den
  tatsächlichen vorher/nachher Wert gekoppelt.
- `LupeForm` bindet diese Callbacks beim Anlegen des Laufzeitmodells an einen
  gemeinsamen Meldungshilfsvertrag und stößt Initialmeldungen mit den aktuellen
  Werten an. Fehlgeschlagener Versand wird diagnostiziert, rollt den Modellzustand
  aber nicht zurück.

### Retain und Wiederholung

Der Broker klassifiziert die neuen Zustands-Topics als Ereignismeldungen mit
Retain und ohne Fünf-Sekunden-Wiederholung. M100 bleibt gemäß Bestand regelmäßig
wiederholt; M107/M108 werden weiterhin regelmäßig wiederholt. Initiale und spätere
Elementmeldungen bleiben in derselben Retain-Map, werden aber beim Simulationsende
mit dem Broker verworfen.

## Phase 0: Research

Alle offenen Punkte wurden durch die vorhandenen Quellen und die Bestandscodeanalyse
gelöst; Details und Alternativen stehen in [research.md](./research.md).

## Phase 1: Design

- Zustände, Beziehungen und Übergänge: [data-model.md](./data-model.md)
- MQTT-Nachrichtenvertrag: [contracts/mqtt-restliche-aktionen.md](./contracts/mqtt-restliche-aktionen.md)
- End-to-End-Prüfung: [quickstart.md](./quickstart.md)

**Constitution Check nach Phase 1**: Bestanden. Der Entwurf führt keine neue
Persistenz, öffentliche Schnittstelle oder Broker-Thread-Kopplung ein; alle
Bestandsregeln sind durch Datenmodell, Vertrag und Prüfplan abgedeckt.

## Verification Strategy

1. Fokussierter Build:

   ```powershell
   cmake --build build --target estw3 estw_mqtt_tests estw_mqtt_marking_tests
   ```

2. Laufzeittests:

   ```powershell
   ctest --test-dir build -R '^(mqtt|mqtt_markierung|weiche_melder)$' --output-on-failure
   ```

3. Angrenzende Signal-/Fahrstraßenregressionen nur bei geänderten Modellmethoden:

   ```powershell
   ctest --test-dir build -R '^(rangierstrassen|zugstrassen)$' --output-on-failure
   ```

4. Manuell bleiben: echte externe Panelabnahme der Topics, Late Subscribe und
   fehlende periodische Wiederholung der neuen Zustandsmeldungen; exakt in
   [quickstart.md](./quickstart.md) beschrieben.

## Complexity Tracking

Keine Constitution-Verletzung. Daher ist keine Komplexitätsrechtfertigung erforderlich.
