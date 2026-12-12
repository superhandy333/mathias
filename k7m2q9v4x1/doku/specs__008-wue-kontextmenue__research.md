# Research: WUE im Weichen-Kontextmenü

Stand: 2026-12-12.

## Entscheidung: WUE nur im Simulationsmodus anbieten

**Decision**: `LupeWeicheInitData` kennzeichnet, ob die konkrete `LupeWeiche`
Simulationselement ist. Nur dann wird WUE in die Menü-Liste aufgenommen.

**Rationale**: FR-001 und FR-006 begrenzen WUE auf die Simulation. Das bestehende
Menümodell kennt den Modus nicht intrinsisch, daher muss diese Eigenschaft aus
`LupeForm` an die Weichenansicht übergeben werden.

**Alternatives considered**:

- WUE immer in das Weichenmenü aufnehmen: verworfen, weil dies Nicht-Simulationsmodi
  verändert.
- `LupeWeiche` global mit `LupeForm` koppeln: verworfen, weil eine kleine
  Initialisierungsoption die vorhandene UI-Schichtung wahrt.

## Entscheidung: Gerichtete lokale WUE-/WUS-Befehle

**Decision**: Im Simulationsmodus entspricht WUS dem Ziel `gesperrt=true`, WUE dem
Ziel `gesperrt=false`. Ein bereits erreichter Zielzustand wird vor dem Modellaufruf
als Abweisung behandelt. Bei abweichendem Ziel wird
`Weiche::setUmstellsperre(bool)` verwendet.

**Rationale**: Der vorhandene bool-Rückgabewert beschreibt fachliche Zulässigkeit,
aber bereits `true` bei idempotentem Zielzustand. Die Spezifikation 008 verlangt für
den lokalen Menüpfad dagegen eine Abweisung bei erneutem WUE/WUS. Deshalb muss die
lokale Schicht Zielzustand und Änderungsbedürfnis unterscheiden.

**Alternatives considered**:

- WUS weiter als Toggle verwenden: verworfen, da bereits gesetzte Sperre dann
  fälschlich entfernt wird.
- Modellsemantik `setUmstellsperre()` global ändern: verworfen, weil MQTT/K5 die
  idempotente Zielzustandssemantik aus Feature 007 behalten soll.

## Entscheidung: Diagnose durch optionale Callback-Funktion

**Decision**: Die Weichenansicht erhält einen optionalen Diagnose-Callback. Bei
lokaler Abweisung erzeugt `LupeWeiche` den exakten Text aus dem vorhandenen
Elementnamen und dem Befehl. `LupeForm` bindet den Callback im Simulationsmodus an
`showSimulationMessage()`.

**Rationale**: Dadurch bleibt die Fachlogik der Menüausführung direkt testbar, ohne
`LupeWeiche` mit einer konkreten Formularinstanz oder Win32-Ausgabe zu koppeln.
Der Callback entspricht außerdem der projektierten Separation von Modell und UI.

**Alternatives considered**:

- Ausgabe über `std::cout`: verworfen, nicht der gewünschte Simulationsmeldeweg.
- `LupeWeiche` direkt auf `LupeForm` verweisen lassen: verworfen, zyklische starke
  Kopplung und erschwerte Tests.
- Rückgabewert von `ExecuteCommand()`: verworfen, bestehende virtuelle Signatur und
  Aufrufer müssten unnötig geändert werden.

## Entscheidung: Bestehendes WUS außerhalb der Simulation erhalten

**Decision**: Wenn keine Simulationskonfiguration aktiv ist, bleibt WUS mit dem
bisherigen Toggle-Verhalten aktiv. WUE wird nicht angezeigt.

**Rationale**: FR-006 und BEST-002 schützen Nicht-Simulationsmodi vor zusätzlicher
oder geänderter Bedienung.

**Alternatives considered**:

- Gerichtete WUS-Semantik in allen Modi: verworfen, beauftragt ist nur die
  Simulationsbedienung; Bestandsschutz hat Vorrang.

## Entscheidung: M105 allein aus dem Modellübergang

**Decision**: Die lokale Menüschicht erzeugt niemals selbst M105. Nur eine
tatsächlich erfolgreiche Modelländerung löst den vorhandenen
`onUmstellsperreChanged`-Callback aus. Bereits erfüllte Ziele und fachliche
Abweisungen bleiben vor einer Modelländerung stehen.

**Rationale**: Dies wahrt Feature 007 und FR-009, verhindert synthetische Meldungen
und ermöglicht einen direkten Test über den vorhandenen Callback.

**Alternatives considered**:

- M105 aus `LupeWeiche` versenden: verworfen, dupliziert Modellverhalten und
  koppelt UI an MQTT.
