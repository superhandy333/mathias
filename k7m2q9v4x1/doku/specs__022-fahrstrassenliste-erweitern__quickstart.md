# Quickstart: Fahrstraßenliste prüfen

## Voraussetzungen

- Konfigurierter `build`-Ordner für die vorhandene C++20/CMake-Anwendung.
- Testprojekt mit:
  - mindestens einer gültigen Fahrstraße mit Startsignal und Zielsignal;
  - mindestens einer gültigen Fahrstraße mit Blindziel;
  - einer Standard- und einer Nicht-Standard-Fahrstraße;
  - einer Fahrstraße mit lesbarer, nicht leerer Beschreibung;
  - Datenfällen ohne Start/Ziel, mit doppelter Rolle und mit nicht auflösbarer Elementreferenz;
  - ausreichend langen Elementnamen.

## Automatisierte Prüfung

### Ausgangsstand

- 2026-12-23 vor der Implementierung: `ctest --test-dir build -R mrdb_datensatz --output-on-failure`
  bestand mit 1/1 Test in 38,64 Sekunden.

### Implementierungsstand

- 2026-12-23: `cmake --build build` erfolgreich; Anwendungsprogramm und Testziele wurden neu gelinkt.
- 2026-12-23: `ctest --test-dir build -R mrdb_datensatz --output-on-failure`
  bestand mit 1/1 Test in 41,43 Sekunden.
- Die Regression deckt Headerfolge, Start/Ziel, Blindziel, Standard `x`/leer,
  fehlende/mehrfache/nicht eindeutige Zuordnungen, Projektfilter, RowID,
  Detailbeschreibung und Anfangsbreiten ab.
- Die Dialogsicht- und Bedienabnahme bleibt separat dokumentiert, bis sie am
  laufenden Fenster manuell ausgeführt wurde.

### Native Sichtabnahme

- 2026-12-23 am gebauten `build/estw3.exe` durchgeführt.
- Globaler Dialog: Header `Start` und `Ziel` sichtbar, `Standard` über horizontale
  Navigation erreichbar, falsche Flagwerte als leere Zellen und gesetzte Werte als
  `x` sichtbar; keine `Beschreibung`-Spalte.
- Projektpfad `TEST2`: dieselbe Spaltenfolge, ausschließlich Zeilen des Projekts 2,
  Start/Ziel mit Elementnamen und leere Standardzellen; `Standard` nach horizontaler
  Navigation erreichbar.
- Doppelklick auf eine Fahrstraße öffnete die Detailansicht; die Eigenschaft
  `Beschreibung` war dort vorhanden.
- Die Spalte `Start` wurde im globalen Dialog nativ von 150 auf etwa 210 Pixel
  verbreitert; die Spaltenwerte und Zeilenbindungen blieben unverändert.
- Nach Abschluss der Breitenanpassung war `Standard` beim normalen Öffnen
  vollständig sichtbar; eine horizontale Bildlaufleiste war nicht vorhanden.
  Projekt 100, Bezeichnung 110 sowie Start/Ziel 100 Pixel ergeben insgesamt
  650 Pixel.
- Bestehende fachliche Datenfehler wurden vor dem globalen Dialog als separater
  Warnungsdialog angezeigt; sie verhinderten die Listenabnahme nicht.

Nach Umsetzung die fokussierte CTest-Prüfung ausführen:

```powershell
cmake --build build
ctest --test-dir build -R mrdb_datensatz --output-on-failure
```

Die implementierungsbegleitenden Regressionen müssen belegen:

1. globale Liste mit exakt acht Spalten in der vertraglichen Reihenfolge;
2. `Standard` genau einmal, `Beschreibung` gar nicht;
3. korrekte Start- und Zielnamen;
4. Blindzielname in `Ziel`;
5. `x` bei `true`, leere Zelle bei `false`;
6. leere Zellen bei null, mehrfachen Rollen und ungültiger Referenz;
7. dieselbe Darstellung nach Projektfilterung;
8. unveränderte stabile `RowID` bei Auswahl und Aktualisierung;
9. Beschreibung weiterhin im Detailmodell;
10. keine Datenmutation bei Listenprojektion.

## Manuelle UI-Abnahme

### Globaler Dialog

1. Hauptfenster öffnen.
2. Dialog `Fahrstrassen` öffnen.
3. Spaltenfolge prüfen:
   `Proj-ID, Projekt, FS-ID, Typ, Bezeichnung, Start, Ziel, Standard`.
4. Prüfen, dass `Beschreibung` nicht angezeigt wird.
5. Startsignal, Zielsignal, Blindziel und Standardmarkierungen gegen die Projektdaten vergleichen.
6. Eine Nicht-Standard-Zeile auf eine vollständig leere Standardzelle prüfen.
7. Einem langen Elementnamen per Spaltenbreite und gegebenenfalls horizontaler Navigation vollständig lesbar machen.

Die Anfangsbreiten sind `Projekt` 100, `Bezeichnung` 110 sowie `Start` und
`Ziel` jeweils 100 Pixel; die Gesamtsumme aller Spalten bleibt unter 700 Pixel,
damit `Standard` bei der normalen Dialogbreite sofort sichtbar ist.

### Aus Projektfenster

1. Ein Projekt öffnen.
2. Den projektspezifischen Dialog `Fahrstrassen` öffnen.
3. Dieselbe Spaltenfolge und dieselben Zellregeln wie im globalen Dialog prüfen.
4. Sicherstellen, dass nur Fahrstraßen des geöffneten Projekts erscheinen.
5. Eine Zeile doppelklicken und die korrekte Fahrstraße öffnen.

### Detailbeschreibung

1. Eine Fahrstraße mit Beschreibung im Dialog öffnen.
2. Prüfen, dass das Detailfenster die vollständige Beschreibung weiterhin zeigt.
3. Mit zulässigen Schreibrechten eine bestehende Änderung anwenden und die Listenaktualisierung beobachten.
4. Sicherstellen, dass Beschreibung, Auswahl, Filter und vorhandene Funktionen unverändert bleiben.

## Erwartetes Ergebnis

- Alle automatisierten Fälle bestehen.
- Der Anwendungsbuild ist erfolgreich.
- Start, Ziel und Standard sind in beiden Dialogvarianten erreichbar und korrekt.
- Horizontales Erreichen und Spaltenbreitenanpassung sind in der sichtbaren Anwendung bestätigt.
- Automatisierte Ergebnisse und manuelle Sichtabnahme werden getrennt dokumentiert.
