# Quickstart und Prüfanleitung: WUE im Weichen-Kontextmenü

Stand: 2026-12-12. Phase-1-Entwurf zu [spec.md](spec.md).

## Voraussetzungen

- Konfigurierte CMake-Buildstruktur unter `build/`
- Vorhandenes Testprojekt und Projektziel `weiche_melder`
- Eine simulierte Weiche mit bekanntem Elementnamen

## Automatisierte Prüfung

```powershell
cmake --build build
ctest --test-dir build -R '^(weiche_melder|mqtt)$' --output-on-failure
git diff --check
```

## Szenario 1: Menüordnung

1. Eine Weiche im Simulationsmodus für die Menüabfrage vorbereiten.
2. Kontextmenüeinträge abrufen.

Erwartung: Die Reihenfolge `WUS`, `WUE`, `AWU` besteht exakt.

## Szenario 2: Erfolgreiches WUE/WUS

1. Eine entsperrte Weiche in zulässiger Endlage verwenden.
2. WUS ausführen.
3. WUE ausführen.

Erwartung: WUS setzt die Sperre, WUE entfernt sie. Es erscheinen keine
Abweisungstexte; vorhandene M105-Ereignisse folgen ausschließlich den beiden
tatsächlichen Zustandswechseln.

## Szenario 3: Abweisung bei erreichtem Ziel

1. Eine entsperrte Weiche verwenden und WUE ausführen.
2. Die Weiche sperren und WUS erneut ausführen.

Erwartung:

```text
<Elementname>,WUE,abgewiesen
<Elementname>,WUS,abgewiesen
```

Je Befehl wird exakt eine Meldung erzeugt. Der Zustand bleibt unverändert; es
entsteht keine M105.

## Szenario 4: Fachlich nicht zulässige Abweisung

1. WUE an einer Weiche mit laufendem Motor ausführen.
2. WUS an einer Weiche mit unzulässiger Zwischenstellung oder laufendem Motor
   ausführen.

Erwartung: Jeweils der entsprechende exakte Abweisungstext; keine Teiländerung und
keine M105.

## Szenario 5: Bestandsschutz der Modi

1. Eine Weichenansicht ohne Simulationskonfiguration prüfen.
2. Eine Nicht-Weichenansicht prüfen.

Erwartung: WUE ist nicht vorhanden. Das bisherige WUS-Verhalten außerhalb der
Simulation bleibt unverändert; Nicht-Weichen erhalten keine neue Handlung.

## Manuelle UI-Abnahme

- Das geöffnete Win32-Kontextmenü visuell auf die Reihenfolge WUS/WUE/AWU prüfen.
- Abweisungstexte in der Simulation-Commandline prüfen.
- Prüfen, dass der Elementname exakt und ohne zusätzliche Leerzeichen an den
  Kommata ausgegeben wird.
- Prüfen, dass Edit- und Fahrstraßeneditmodus keinen WUE-Menüeintrag erhalten.

## Prüfergebnis

Nach Implementierung automatisierte Build-/Testresultate und verbleibende manuelle
UI-Prüfungen getrennt dokumentieren.

## Implementierungs- und Prüfstand 2026-12-12

### Automatisch ausgeführt

- `cmake --build build`: erfolgreich.
- `ctest --test-dir build -R '^(weiche_melder|mqtt_markierung|mqtt)$' --output-on-failure`:
  3/3 Tests bestanden.
- `git diff --check`: ohne Whitespace-Fehler. Git meldete nur bestehende Hinweise,
  dass einige Arbeitskopiedateien beim nächsten Schreiben von LF auf CRLF wechseln
  können.
- Der Build meldete bei `mariadbcpp.lib` jeweils die vorhandene Warnung zum
  importierten `DllMain`; Link und erzeugte Programme waren erfolgreich.

Die automatisierten Szenarien prüfen Menüreihenfolge, exakte WUE/WUS-Diagnosen,
gerichtete Sperränderungen, Motorlauf-Abweisungen, ausbleibende M105 bei Abweisung,
Nicht-Simulationskompatibilität und Abwesenheit von WUE in Nicht-Weichenmenüs.

### Manuell verbleibend

- Sichtprüfung des geöffneten Win32-Kontextmenüs auf WUS/WUE/AWU.
- Sichtprüfung der Abweisungstexte in der Simulation-Commandline.
- Sichtprüfung des unveränderten Verhaltens in Edit- und Fahrstraßeneditmodus.
