# Phase 0 Research: Verbleibende Telegrammaktionen

## Entscheidung 1: Bestehenden Elementkommando-Empfang erweitern

**Decision**: `mqttmarking` bleibt der zentrale Parser und Eventkanal für K1 bis K13;
der Bereich wird funktional als allgemeiner Elementkommando-Empfang erweitert.

**Rationale**: Queuebegrenzung, Generation, Retain-Ablehnung, QoS-1-Duplikatbehandlung
und Simulationsthread-Übergabe sind bereits geprüft. Ein zweiter Empfänger würde
abweichende Grenzen und Zustandswettläufe erzeugen.

**Alternatives considered**:

- Separater Brokerpfad pro Kommando: zu viel duplizierte Transportlogik.
- Direktes Ausführen im Broker-Netzthread: verletzt die bestehende Threadtrennung.

## Entscheidung 2: ID-Freigaben nach Zieltyp trennen

**Decision**: Der Broker erhält beim Öffnen der Simulation ID-Mengen für alle
Elemente, Weichen und Signale. Actions wählen die passende Menge.

**Rationale**: K6 gilt für alle Elemente, K5 für Weichen und K7/K8/K13 nur für
Signale. Die Zuordnung wird damit schon vor dem UI-Thread belastbar geprüft; trotzdem
erfolgt die fachliche Ausführung erneut am typisierten Modellobjekt.

**Alternatives considered**:

- Nur alle IDs zulassen und Typ später prüfen: erweitert den Ereignispfad für
  typfremde Kommandos und verschiebt Diagnosen unnötig.
- Ein gemeinsames Enum „Elementklasse“ pro ID: zusätzliche Datenstruktur ohne
  funktionalen Mehrwert.

## Entscheidung 3: Zielzustände statt Toggle

**Decision**: K6/K7 und K8 setzen bzw. fordern eindeutige Zielzustände an. Nur die
lokale bestehende UI bleibt gegebenenfalls Toggle-orientiert, indem sie den
gewünschten Zustand vor dem Setter berechnet.

**Rationale**: Action `0/1` ist laut Tabelle gerichtet und idempotent. MQTT darf den
Zustand eines Befehls nicht vom unbekannten Gegenstellen-Timing abhängig machen.

**Alternatives considered**:

- Gemeinsame Negationsoperation: widerspricht der Tabellenbedeutung und erschwert
  Wiederholung und Diagnose.

## Entscheidung 4: Meldungen an tatsächliche Modellübergänge binden

**Decision**: Alle neuen Meldungen entstehen aus optionalen Modell-Callbacks, die nur
bei echtem Zustandswechsel aufgerufen werden.

**Rationale**: Dadurch gelten lokale Bedienung, Fahrstraßenlogik, Reset und MQTT
einheitlich. Ein MQTT-Kommando selbst ist keine Zusicherung, dass der Zustand
tatsächlich erreicht wurde.

**Alternatives considered**:

- Meldung unmittelbar nach Kommandoverarbeitung: erfasst lokale Änderungen und
  fachliche Abweisungen unvollständig.
- Polling im Lupe-Zyklus: erhöht Zyklusarbeit und droht bei schnellen Übergängen
  Zwischenzustände zu verpassen.

## Entscheidung 5: Booleschen Verschlusszustand ableiten

**Decision**: M104 leitet sich ausschließlich aus dem Übergang des gemeinsamen
Zählers zwischen `0` und `>0` ab.

**Rationale**: Die Tabelle meldet `verschlossen/unverschlossen`, nicht die Anzahl
der Beiträge. Positive Zähleränderungen sind daher kein M104-Zustandswechsel.

**Alternatives considered**:

- Bei jeder Zähleränderung melden: erzeugt semantisch falsche Wiederholungen.
- Verschlusszähler als eigenen M-Wert übertragen: widerspricht dem `0/1`-Vertrag.

## Entscheidung 6: M107/M108 auf 107/108 korrigieren

**Decision**: HSV und VSV verwenden künftig ausschließlich Actions 107 und 108.

**Rationale**: `.agents/telegramme.md` ist als maßgebliche Aktionstabelle festgelegt.
20/21 stammen aus einem widersprüchlichen älteren Dokumentations-/Codepfad.

**Alternatives considered**:

- Parallelversand 107/108 und 20/21: verlängert ein nicht kompatibles Übergangsformat
  und widerspricht der eindeutigen Action-Tabelle.
- 20/21 beibehalten: verletzt die aktuelle fachliche Originalquelle.

## Entscheidung 7: Neue Elementmeldungen retain-fähig, aber nicht periodisch

**Decision**: M103, M104, M106, M109, M110 und M111 werden im Retainverzeichnis des
laufenden Brokers gespeichert, jedoch bei der Fünf-Sekunden-Wiederholung
ausgeschlossen. M107/M108 und M100 behalten das bestehende Wiederholungsverhalten.

**Rationale**: Neue Abonnenten benötigen den letzten Istzustand; die Spezifikation
fordert dagegen keine zyklische Wiederholung dieser Zustände.

**Alternatives considered**:

- Alle Zustände wiederholen: erhöht Verkehr und verletzt das abgegrenzte Verhalten.
- Keine Retention: verfehlt Late-Subscribe-Anforderungen.

## Entscheidung 8: Keine persistenten Datenänderungen

**Decision**: Alle neuen Werte bleiben Laufzeitzustände im vorhandenen Simulationsmodell
und im Broker-Retainbestand der geöffneten Simulation.

**Rationale**: Die Telegrammaktionen beschreiben Bedienung und Meldung bestehender
Zustände. Sie erweitern weder das Projektmodell noch Datenquellen oder Validierung.

**Alternatives considered**:

- Persistente Speicherung im Projekt: unbeauftragt und würde Simulationszustand mit
  Projektierungsdaten vermischen.

## Post-Research Constitution Check

Alle Entscheidungen erhalten Threadtrennung, bestehende Datenverträge und die
begrenzte Scope-Änderung. Ungeklärte fachliche Punkte verbleiben nicht.
