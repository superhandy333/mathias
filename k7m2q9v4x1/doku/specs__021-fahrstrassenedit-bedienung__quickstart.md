# Prüfanleitung: Fahrstraßen-Editor für Edit und Löschen

## Zweck

Diese Anleitung prüft die Beibehaltung von „Neu“ sowie die neue Bedienoberfläche
und Markierung von „Edit“ und „Löschen“ gegen die
[Spezifikation](spec.md), das [Datenmodell](data-model.md) und den
[UI-Vertrag](contracts/fahrstrassenedit-bedienung.md).

## Voraussetzungen

- Windows-Arbeitsplatz mit vorhandener CMake-Konfiguration unter `build/`
- Mindestens zwei Fahrstraßen desselben Projekts mit:
  - mindestens zwei Zuordnungen in Fahrstraße A,
  - unterschiedlichen Fahrstraßen-Elementtypen,
  - mindestens einem ausschließlich B zugeordneten Element,
  - mindestens einem A und B gemeinsam zugeordneten Element
- Für automatisierte Prüfungen ist keine interaktive Desktop-Sichtabnahme
  erforderlich; diese bleibt als eigener manueller Schritt bestehen.

## Automatisierte Prüfung

### Ausgangsprüfung 2026-12-21

Vor den Änderungen wurde ausgeführt:

```powershell
ctest --test-dir build -R mrdb_fahrstrassen --output-on-failure
```

Ergebnis: `mrdb_fahrstrassen` und
`mrdb_fahrstrassen_standard` bestanden, 2/2 Tests in 41,47 Sekunden.

Aus dem Projektverzeichnis:

```powershell
cmake --build build
ctest --test-dir build -R mrdb_fahrstrassen --output-on-failure
```

Zusätzlich nach der Implementierung:

```powershell
ctest --test-dir build -R "mrdb_fahrstrassen|validation" --output-on-failure
```

Erwartete Ergebnisse:

- Build ohne neue Compilerfehler oder Warnungen.
- `mrdb_fahrstrassen` erfolgreich, einschließlich der neuen Control-, Markierungs-
  und Übergangsprüfungen.
- `validation` erfolgreich; Daten- und Fachvalidierung wurden nicht verändert.

### Implementierungsprüfung 2026-12-21

Ausgeführt:

```powershell
cmake --build build
ctest --test-dir build -R "mrdb_fahrstrassen|validation" --output-on-failure
```

Ergebnis:

- Der vollständige CMake/Ninja-Build war erfolgreich.
- `validation` bestand in 0,48 Sekunden.
- `mrdb_fahrstrassen` bestand in 29,51 Sekunden.
- `mrdb_fahrstrassen_standard` bestand in 11,80 Sekunden.
- Insgesamt 3/3 fokussierte CTests bestanden; die bestehenden
  `importeddllmain`-Linkerhinweise der MariaDB-Bibliothek blieben unverändert
  bestehen.

Die automatisierten GUI-/Modellregressionen prüfen insbesondere:

- unsichtbare Typauswahl in „Edit“ und „Löschen“,
- Eigenschaftsliste nur mit vorhandener Zuordnung,
- Zurücksetzen bei Edit/Löschen-Wechsel,
- rolespezifische Füllung ausschließlich in „Neu“,
- vollständigen Neuaufbau der Markierungen beim Fahrstraßenwechsel,
- unveränderte Neu-, Lösch-, Speicher- und Validierungsabläufe.

## Szenario 1: Wechsel nach Edit

1. Fahrstraße A in der Liste auswählen.
2. Bearbeitungsart „Edit“ aktivieren.
3. Typauswahl prüfen.
4. Zugeordnetes Element anklicken.
5. Eigenschaftsliste prüfen.

**Erwartet**: Typauswahl unsichtbar; Kreise von A dünn und nicht ausgefüllt;
Elementname, Fahrstraßen-Elementtyp und Sollstellung werden angezeigt. Ein
Sollstellungswert kann nach bestehender Validierung geändert werden.

## Szenario 2: Edit → Löschen → Edit

1. In „Edit“ ein Element auswählen.
2. Auf „Löschen“ wechseln.
3. Wieder auf „Edit“ wechseln.

**Erwartet**: In „Löschen“ sind Typauswahl und Eigenschaftsliste unsichtbar und
die frühere Elementselektion ist entfernt. In „Edit“ bleibt die Typauswahl
unsichtbar; die Eigenschaftsliste bleibt bis zur nächsten Elementauswahl
ausgeblendet oder leer. Die Kreise sind in beiden Richtungen unverändert
nicht ausgefüllt.

## Szenario 3: Löschen

1. In „Löschen“ ein der ausgewählten Fahrstraße zugeordnetes Element anklicken.
2. Ein nicht zugeordnetes Element anklicken.

**Erwartet**: Beim ersten Klick verschwindet ausschließlich die Zuordnung und ihr
Kreis. Element und Fahrstraße bleiben vorhanden. Der zweite Klick verändert
nichts.

## Szenario 4: Fahrstraßenwechsel

1. In „Edit“ oder „Löschen“ Fahrstraße A auswählen.
2. Auf Fahrstraße B wechseln.

**Erwartet**: Nur Elemente von B besitzen Kreise. Kreise ausschließlich
A-zugeordneter Elemente verschwinden; gemeinsame Elemente bleiben genau einmal
markiert. Eine frühere Eigenschaftsauswahl ist nicht mehr aktiv.

## Szenario 5: „Neu“ bleibt unverändert

1. Eine Fahrstraße auswählen.
2. „Neu“ wählen.
3. Einen Fahrstraßen-Elementtyp und die Sollstellung setzen.
4. Ein zulässiges, noch nicht zugeordnetes Element anklicken.

**Erwartet**: Typauswahl und Sollstellung sind sichtbar, die Zuordnung wird wie
bisher angelegt und die bestehende typbezogene ausgefüllte Markierung erscheint.

## Szenario 6: Keine Fahrstraße gewählt

1. Fahrstraßenauswahl aufheben oder leere Liste verwenden.
2. Zwischen den Bearbeitungsarten wechseln.

**Erwartet**: Keine fahrstraßenbezogene Kreismarkierung; Typauswahl,
Eigenschaftsliste und Sollstellung sind nicht verfügbar.

## Manuelle Sichtabnahme

Die folgenden Punkte können nicht allein durch vorhandene Logiktests bestätigt
werden:

- Kreise wirken in „Edit“ und „Löschen“ optisch identisch dünn und nicht
  ausgefüllt.
- Beim schnellen Modus- oder Fahrstraßenwechsel tritt kein sichtbarer Zwischen-
  oder Altzustand auf.
- Ausgeblendete Controls hinterlassen kein klickbares oder flackerndes Fenster
  und nutzen den verfügbaren Platz konsistent.
- Wechsel zu „Neu“ und Zurück stellen die bekannte Darstellung vollständig
  wieder her.

**Stand 2026-12-21:** Nicht ausgeführt. Diese Punkte bleiben als manuelle
Abnahme offen und sind nicht als bestanden zu betrachten.

## Abschlussdokumentation

Nach Implementierung in dieser Prüfanleitung ergänzen:

- tatsächlich ausgeführte Build- und CTest-Kommandos mit Ergebnis,
- ausgeführte manuelle Szenarien,
- verbleibende optische oder externe Prüflücken,
- keine als bestanden gemeldete Prüfung, die nicht tatsächlich ausgeführt wurde.
