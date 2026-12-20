# Prüfanleitung: Fahrwegvorschau

Stand 2026-12-20: **Planung**, Funktion und neue Testziele sind noch nicht implementiert.
Die folgenden Befehle und Szenarien sind die verbindlich geplante Prüfführung
nach Umsetzung, keine bereits erfolgreich ausgeführten Nachweise.

Bezug: [Spezifikation und Abnahmematrix](spec.md#abnahmematrix-und-zuordnung),
[Datenmodell](data-model.md), [Vertrag](contracts/fahrwegvorschau.md).

## Voraussetzungen

- Windows, vorhandenes C++20-/Clang-/Ninja-/Windows-SDK-Setup und CMake ab 3.28.
- Bestehender MariaDB-C++-Connector für den Anwendungslink, keine laufende Datenbank
  für die neuen rein speicherbasierten Vorschautests erforderlich.
- Projektroot `D:/csharp/CPP/estw/estw3`; separater Buildpfad `build/feature018`,
  damit ein laufendes `build/estw3.exe` nicht überschrieben werden muss.
- Integrationstest verwendet echte LupeForm-Simulation mit Loopback-Broker.
  Loopback-Port 1883 muss frei sein; kein fremder Prozess wird automatisch beendet.
  Falsche Brokerbindung oder unbemerkter Startfehler darf nicht als bestandene
  MQTT-Neutralitätsprüfung gewertet werden.
- Temporäres Testprojekt und isolierter KVS-Testkontext; bestehende Nutzerdaten,
  gespeicherte Ansichten und Sichtbarkeitsoptionen nicht überschreiben. Fixture
  muss seine Ressourcen und gespeicherten Testwerte per RAII beseitigen.

## Isolierter Build nach Implementierung

Die Toolpfade entsprechen dem aktuell gelesenen lokalen CMakeCache. Falls sich
Installationspfade ändern, denselben vorhandenen Projekt-Toolchain verwenden;
keinen Compiler in CMakeLists.txt festlegen.

```powershell
Set-Location D:/csharp/CPP/estw/estw3
cmake -S . -B build/feature018 -G Ninja '-DCMAKE_MAKE_PROGRAM=D:/Programme/Ninja/ninja.exe' '-DCMAKE_CXX_COMPILER=C:/Program Files/LLVM/bin/clang++.exe' '-DCMAKE_RC_COMPILER=C:/Program Files/LLVM/bin/llvm-rc.exe' -DESTW_BUILD_TESTS=ON
cmake --build build/feature018 --target estw3 estw_fahrwegvorschau_geometry_tests estw_fahrwegvorschau_rendering_tests estw_fahrwegvorschau_integration_tests estw_weiche_melder_tests estw_aufloese_melder_tests estw_mqtt_marking_tests estw_ausschnitt_model_tests estw_validation_tests estw_rangierstrassen_tests estw_zugstrassen_tests estw_mqtt_tests --parallel 2
```

Neue Quellen werden target-basiert ergänzt. Geometrie-/Renderingtests sollen
isolierte CMake-Ziele erhalten; Integration verwendet die notwendigen bestehenden
Anwendungsquellen ohne `main.cpp` und ohne zweite Anwendungs-Entryfunktion.

## Automatisierte Laufzeittests

```powershell
ctest --test-dir build/feature018 -R '^fahrwegvorschau_(geometrie|rendering|integration)$' --output-on-failure
ctest --test-dir build/feature018 -R '^(weiche_melder|aufloese_melder|mqtt_markierung|ausschnitt_modell|validation|rangierstrassen|zugstrassen|mqtt)$' --output-on-failure
```

Integrationstest seriell mit Ressourcensperre für MQTT-Port 1883 registrieren;
keine parallele zweite Simulation. Vorgesehenes Timeout 120 Sekunden.
Geometrie/Rendering jeweils Timeout 30 Sekunden, keine künstlichen Wartezeiten
anstelle einer kontrollierten Win32-Ereignisverarbeitung.

| Test | Erwarteter Nachweis |
| --- | --- |
| fahrwegvorschau_geometrie | Alle 38 Projektierungen; AB/AC, Signalhälften, Ganzgleise/Prellbock; Matrix gegen reale CAD-Transformation; numerische Abstände; Nachbarknicke und Umkehrung der Paarungsreihenfolge; ganze/geschlossene Ketten; entartete Eingaben; kein automatischer Partner. |
| fahrwegvorschau_rendering | Produktionsrenderer auf GDI+-Bitmap: zwei dünne Konturen, Pixelspalt über fünf Zoomwerte, durchgehende schräge Verbindungen, keine Doppeltransformierung, keine Reste nach Ende, Vordergrundlesbarkeit und technische Testfarbe austauschbar; nominale Breiten und Rasterspalt nach dem Referenzmessverfahren getrennt nachweisen. |
| fahrwegvorschau_integration | Produktionsadapter → Controller → echter Paint-Pfad; atomare Ablehnung; Reset/Schließen/Ausblendung; beide nichtsimulierenden Modi; Betriebs-/MQTT-Neutralität und laufende echte Zustandsänderungen; Redraw nach Änderung getrennter CAD-Wurzeln; unveränderter SVG-Inhalt. |

Fixture erstellt ein FullProjekt mit fünf Typen im Speicher und gibt Stränge
sowie Paarungen programmatisch explizit vor. Für Betriebsneutralität zunächst
kontrollierte Zustandssnapshots ohne unabhängige Ereignisse vergleichen,
anschließend echte Motor-/Betriebsänderungen auslösen und sicherstellen, dass
Vorschauende deren aktuelle Darstellung nicht zurücksetzt. Bereits erwartete
normale Meldungen nicht fälschlich als Vorschauwirkung zählen.

Bei unverändertem Vorschauzustand muss Motorlauf die Konturen nicht verändern.
Bei echter nichtleerer Auswahländerung ungültige Anschlusszuordnungen im selben
Update entfernen/ersetzen. A1 gesondert prüfen: verbundene Vorschau mit leerer
Auswahl-Eingabe und unverändert erneut mitgelieferter vollständiger Paarungsliste
deaktivieren; Update ist gültig, letzte gültige Auswahl/Paarung bleiben gespeichert,
aber Linien und Verbindungsstücke verschwinden. Dasselbe Update wiederholen
(Unchanged), mit expliziter nichtleerer Auswahl reaktivieren und Verbindung wieder
anzeigen. Anschließend Clear und denselben Paarungsversuch ohne neue Auswahl
prüfen (RejectedConnection, keine Teiländerung). Ein neues Element ohne Auswahl-
Historie besitzt ebenfalls keine gültige Anschlussreferenz. Eine leere Anschluss-
liste entfernt unabhängig davon sämtliche Paarungen. Fehlerfälle müssen den letzten
gültigen Snapshot behalten.

## Referenzmessverfahren für Linienbreite und Pixelspalt

A2 wird durch drei getrennte Nachweise abgenommen; ein Pixelbelegungszähler
ersetzt keinen dieser Nachweise.

1. **Nominale Strichbreiten:** Die tatsächlich an den Produktionsrenderer
   übergebenen Penbreiten nach effektiver Ansichttransformation vergleichen:
   `0 < wV_px < wG_px` bei jedem Prüfzoom. Beispielsweise sind bei Zoom 0,1
   Breiten von 0,4 und 0,8 Pixeln zulässig. Dass Antialiasing bei beiden Linien
   dieselben Pixelspalten berührt, ist kein Breitenfehler und kein Breitenbeweis.
2. **Gerasterter Freiraum:** Das unten definierte Deckungsverfahren für beide
   Konturseiten anwenden. Mindestens 1,0 physischer Pixel freier Spalt muss
   nachgewiesen sein; der nominale Offset allein reicht nicht aus.
3. **Manuelle Sichtprüfung:** Das unvergrößert auf Pixelmaßstab dargestellte
   Komposit zusätzlich auf zwei erkennbare Konturen und optischen Abstand prüfen.
   Dies wird unabhängig von den automatischen Messergebnissen protokolliert.
   Endgültige fachliche Farbkontrastabnahme bleibt weiterhin separat.

### Feste Rasterbedingungen

- Referenzbitmap `PixelFormat32bppPARGB`, Auflösung 96×96 DPI, GDI+-Seiteneinheit
  `UnitPixel`; ein Bitmap-Pixel ist eine physische Messbildeinheit. Kein zusätzlicher
  Windows-DPI-/DIP-Faktor und keine nachträgliche Skalierung des Messbildes.
- `SmoothingModeAntiAlias`, `PixelOffsetModeDefault` und
  `CompositingModeSourceOver` ausdrücklich setzen und im Ergebnis festhalten.
  Produktiver Renderer und Test müssen diese Einstellungen im Messaufruf teilen.
- Den gleichen Geometrie-/Zeichenpfad einmal in das sichtbare Komposit und
  getrennt in drei transparente Messmasken zeichnen: Gleis, linke Kontur,
  rechte Kontur. Jede Maske enthält genau die jeweilige Linienklasse mit voller
  Strichdeckkraft. Deren Alpha erfasst ausschließlich Rasterdeckung, unabhängig
  von der fachlichen Farbe; keine kopierte Test-Geometrie implementieren.
- Das Komposit verwendet für die geometrische Referenz einen dokumentierten
  opaken technischen Hintergrund und unterscheidbare technische Linienfarben.
  Konkrete Testfarben sind reproduzierbare Fixturewerte, keine fachliche Festlegung.
  Zusätzlich mit einem zweiten technischen Farbsatz prüfen, dass numerische
  Abstands-/Breitenergebnisse identisch bleiben.
- Zoom 0,1 / 0,5 / 1 / 2 / 10 und zulässige Orientierungen verwenden. Für die
  horizontalen und diagonalen Referenzabschnitte bei Zoom 0,1 zusätzlich alle
  Kombinationen von X-/Y-Subpixelversatz 0 / 0,25 / 0,5 / 0,75 Pixel prüfen.
  Ein einzelner zufällig günstiger Rasterversatz genügt nicht.

### Deckungsprofil und Auswertung

Die Deckung einer Maskenzelle ist `alpha/255`. Eine Stelle gilt als freier
Hintergrund bei Deckung höchstens `1/255`; der Schwellwert gilt für alle Masken
identisch und wird nicht nach Farbe oder Zoom angepasst.

An freien geraden/schrägen Abschnitten ein Profil senkrecht zur Gleisachse
ziehen, außerhalb von Symbolüberlagerungen, Endkappen und inneren Knoten.
Mindestens Segmentmitte sowie weitere freie Positionen beiderseits prüfen;
Positionen und ausgeschlossene Überlagerungsbereiche im Fehlerfall ausgeben.
Ist ein Abschnitt bei einem Zoom zu kurz für einen freien Messbereich, ihn
nicht als gemessen bestanden melden: geometrischen Breiten-/Abstandsnachweis
und manuelle Sichtprüfung für diesen Fall getrennt ausweisen und die Raster-
Spaltmessung an einem gleich orientierten längeren Referenzabschnitt ergänzen.

Die Maskendeckung entlang des Profils aus den Pixelmitten bilinear interpolieren,
mit Schrittweite höchstens 1/16 Pixel abtasten. Für jede Seite die zusammenhängende
freie Strecke zwischen der äußeren Gleisdeckung und der inneren Konturdeckung
bestimmen, auf der **beide** betreffenden Masken unter/auf dem Schwellwert liegen.
Mindestens 17 aufeinanderfolgende freie Messpunkte im Abstand 1/16 Pixel weisen
konservativ mindestens 1,0 Pixel Länge nach. Die linke und rechte Kontur dürfen
nicht gemittelt werden; beide Seiten müssen jeweils bestehen.

Nachbarknoten werden gesondert auf Kontinuität geprüft und nicht als freie
Segmente in die Spaltmessung einbezogen. Die dort benötigte Verbindung darf
keine sichtbaren Lücken oder unverbundenen Überstände besitzen.

Pro Fehler Zoom, Orientierung, Versatz, nominale Breiten, Messprofil,
Schwellwert und drei Masken plus Komposit ausgeben. Technischen Stilparameter
für den Abstand gegebenenfalls vergrößern, wenn der initiale geometrische Spalt
von 2 Pixeln rasterbedingt den geforderten freien Pixel nicht liefert;
Messschwelle und Mindestspalt dürfen dafür nicht gelockert werden.

## Manuelle Sichtabnahme über Testgalerie

Keinen neuen Bedienablauf in estw3 voraussetzen. Das geplante Integrationstest-
programm bietet außerhalb der Produktoberfläche eine reproduzierbare Galerie:

```powershell
./build/feature018/estw_fahrwegvorschau_integration_tests.exe --gallery
```

Die Galerie nutzt denselben LupeForm-Adapter und denselben Renderer wie die
Anwendung, keine eigene Vorschauimplementierung. Ihre testbezogenen Steuerelemente
schalten vorgegebene Varianten, Zustand, Orientierung und Zoom. Ohne `--gallery`
endet der Test automatisch; mit Galerie endet er nach Schließen des Testfensters.

1. Alle zulässigen Projektierungen nacheinander bei Zoom 0,1 / 0,5 / 1 / 2 / 10
   darstellen. Ausschnittverschiebung und das bestehende F-Tastenverhalten prüfen.
2. Weiche AB und AC bei tatsächlicher Lage rechts, links und keiner Endlage sowie
   während Motorlauf: gewählter Vorschauweg bleibt erhalten, Melder arbeiten normal.
3. Beide Signalunterarten mit A/B/AB: korrekte Hälfte bzw. durchgehende Mittelpassage.
4. Geknicktes Gleis ohne isolierte Segmentkappen. Prellbock: beide Konturen enden
   offen am Querstrich; keine Querabschlusslinie oder Verlängerung.
5. Explizit verbundene Nachbarn mit Geraden und schrägen Richtungswechseln unter
   Rotation/Mirror: Konturen durchgehend, keine Risse oder losen Überstände.
6. Paarung entfernen, Teilnehmer ausblenden/ändern/beenden: keine Ersatzverbindung
   und keine verwaisten Verbindungsstücke; übrige Vorschau bleibt korrekt.
7. Sichtbare Namen/IDs, Auswahlrahmen, Rollen-/allgemeine Markierungen, Belegung,
   Beanspruchung, Signal-/ZIF-/FÜM- und Weichenmelder kombinieren. Die Vorschau
   liegt unter deren bestehender Darstellung und ändert deren Zustände nicht.
8. Reset/Schließen zunächst abbrechen (Vorschau bleibt), dann bestätigen
   (Vorschau verworfen). Neue Simulation, Edit und FS-Edit ohne Vorschau.
9. SVG ohne aktive Vorschau vor/nach Ebenentrennung vergleichen: Gitter,
   Elemente, Symbole und Namen bleiben vorhanden und geordnet. Kein Auftrag,
   historische SVG-Transformationsunterschiede nebenbei zu beheben.

Für jede Sichtprüfung Zoom/Variante und Ergebnis protokollieren; problematische
Bildbereiche dokumentieren. Endgültige fachliche Farbkontrastabnahme bleibt bis
zur späteren Farbspezifikation offen. Das hindert die geometrische Sichtabnahme
mit austauschbarer technischer Farbe nicht.

## Tatsächlich ausgeführte Prüfungen und offene Abnahmen

In dieser Planungsphase: Quellen-/Codeprüfung sowie Struktur-, Link- und
Anforderungsabdeckungsprüfung der Entwurfsdokumente. Keine Builds oder
Laufzeittests der Funktion ausgeführt; keine UI-Abnahme behauptet.
Nach Implementierung sind Agenten-Build, die genannten CTests und die manuelle
Sichtabnahme auszuführen und getrennt als bestanden/fehlgeschlagen/offen zu
protokollieren. Die fachliche Farbentscheidung bleibt separat.
