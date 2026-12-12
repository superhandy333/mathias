# Bedienvertrag: WUE/WUS im Weichen-Kontextmenü

## Geltungsbereich

Dieser Vertrag gilt nur für Kontextmenühandlungen einer Weiche im
Simulationsmodus. Der MQTT-/K5-Vertrag aus Feature 007 wird nicht geändert.

## Menüvertrag

Die drei relevanten Einträge stehen in dieser Reihenfolge:

```text
WUS
WUE
AWU
```

WUE wird ausschließlich bei Simulationsbedienung angeboten. Nicht-Weichenelemente
besitzen keinen WUE-Eintrag.

## Befehlsvertrag

| Anzeige | Zielzustand | Ausführung |
| --- | --- | --- |
| `WUE` | Umstellsperre `false` | Zustand nur ändern, wenn Ziel noch nicht erreicht und Modelländerung zulässig ist |
| `WUS` | Umstellsperre `true` | Zustand nur ändern, wenn Ziel noch nicht erreicht und Modelländerung zulässig ist |

## Diagnosevertrag

Eine nicht mögliche Bedienung erzeugt genau eine Simulationsmeldung:

```text
<Elementname>,WUE,abgewiesen
<Elementname>,WUS,abgewiesen
```

`<Elementname>` ist der vollständige bestehende Name der bedienten Weiche. Die
Kommata stehen ohne zusätzliche Leerzeichen.

## Zustands- und Meldungsgrenzen

- Bei Abweisung bleiben Sperrzustand, Stellung, Auffahrzustand, Besetztzustand,
  Motorlauf und Verschluss unverändert.
- Eine Abweisung erzeugt keine M105.
- Eine erfolgreiche lokale Sperränderung darf keinen Abweisungstext erzeugen.
- Die M105 entsteht weiterhin ausschließlich durch den vorhandenen Modellwechsel.
- Ein wiederholtes K5 mit bereits erreichtem Ziel bleibt von diesem Vertrag
  unberührt und behält die bestehende K5-Semantik.
