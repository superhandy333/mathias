# Prüfanleitung: Fahrwegvorschau

Stand 2026-12-21: **implementiert**. Die folgenden Befehle und Szenarien definieren
die Prüfführung. Tatsächlich ausgeführte Nachweise, Fehlerkorrekturen und die
gesonderte Sichtabnahme stehen im abschließenden Prüfstand unten.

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

Historischer Planungsstand vom 2026-12-20: Quellen-/Codeprüfung sowie Struktur-, Link- und
Anforderungsabdeckungsprüfung der Entwurfsdokumente. Keine Builds oder
Laufzeittests der Funktion ausgeführt; keine UI-Abnahme behauptet.
Für die Umsetzung sind Agenten-Build, die genannten CTests und die manuelle
Sichtabnahme auszuführen und getrennt als bestanden/fehlgeschlagen/offen zu
protokollieren. Die fachliche Farbentscheidung bleibt separat.

## Implementierungsbeginn 2026-12-21 (T001)

Sauberer Git-Arbeitsstand vor Beginn. Baseline: CadForm zeichnet zero vor seinem
zusätzlichen Paint-Callback; elementLayer und nameLayer waren Kinder von zero.
SVG exportiert zero einschließlich beider Ebenen; die bisherige interne Reihenfolge
bleibt beim expliziten Zusammenführen erhalten. Normale Gleisbreite: 8 Modelleinh.
Signal A liegt lokal rechts, B links; ohne Mirror ist Weichen-B abzweigend.
Keine Änderung an externen Werkzeugen oder persistierten Structs vorgesehen.

Ausgeführte Baseline: `ctest --test-dir build -R '^(weiche_melder|aufloese_melder|mqtt_markierung|ausschnitt_modell|validation|rangierstrassen|zugstrassen|mqtt)$' --output-on-failure`:
8/8 bestanden, 121,07 s. Isolierter Build `build/feature018` mit den oben genannten
Compiler-/Ninja-/RC-Parametern konfiguriert. Erstes US1-Testgerüst nach Behebung
des Windows-Makrokonflikts `near` kompiliert und erwartungsgemäß wegen fehlender
Controller-/Geometriesymbole beim Linken gescheitert. Dies ist der dokumentierte
Rotstand vor der Implementierung, noch kein bestandener Featuretest.

### US1-Prüfcheckpoint (T017/T018)

Anwendung und alle drei neuen Testziele erfolgreich gebaut. US1-Geometrie und
Bitmaptest bestanden. Der erste Integrationslauf scheiterte beim Abbau seiner
Bitmap-Fixture (GDI+ war durch das frühere Schließen des CadForm bereits beendet).
Die Test-Fixture hält jetzt eine eigene GDI+-RAII-Sitzung über die gesamte
Bitmap-Lebensdauer. Danach der reale Integrationslauf bestanden: Eingabe/Paint,
SVG, einmalige Vordergrundzeichnung, Redraw, MQTT-Neutralität und unabhängige
Belegungsänderung, bestätigte/abgebrochene Reset-/Schließabfragen, Modusgrenzen.
Dies ist ausschließlich US1; Weichen und explizite Verbindungen folgen.
Die Integration nutzt Projekt-ID 0 und deaktivierte Ansichtsspeicherung; sie
schreibt keine KVS-Werte und benötigt ausschließlich den eigenen Loopback-Broker.

### US2-Prüfcheckpoint (T019–T024)

Neue Weichen-Vertragstests vor Implementierung ausgeführt: erwartete Ablehnung
bei `switch selected path`. Nach statischer AB-/AC-Geometrie und typbezogener
Validierung: Anwendungs-/Testbuild erfolgreich; alle drei Vorschau-CTests und
`weiche_melder` bestanden (4/4, 15,89 s). Acht Orientierungen und unzulässige
Kombinationen geprüft; echte unabhängige Motorfahrt durch fehlende Endlage bis
zur Gegenlage sowie Verschlusszustand ohne Vorschau-Betriebsänderung geprüft.
US3-Anschluss- und vollständige Zoomprüfung noch nicht Bestandteil dieses Stands.

### US3-Prüfcheckpoint (T025–T036)

Erste Anschluss-Vertragstests vor Implementierung bei `explicit neighbor`
erwartungsgemäß fehlgeschlagen. Nach atomarer Endprüfung/Kanonisierung und
linearer Montage expliziter offener/geschlossener Ketten: 3/3 neue CTests
bestanden (16,41 s); Galerie mit `--gallery-smoke` erfolgreich aufgebaut und
kontrolliert geschlossen. Die vollständige Bestandsregression folgt separat.

Die Referenzmessung verlangte eine Anpassung des technischen Abstands:
2 Pixel scheiterten horizontal bei Zoom 0,1; 4 Pixel ergaben diagonal bei
Versatz (0; 0,75) und Zoom 0,1 lediglich 0,875 Pixel freien Rasterspalt.
Mit `gapPx=5.0` bestehen 3.760 Referenz- und 372 Elementabschnittsmessungen
über alle 38 Projektierungen und fünf Zoomwerte, jeweils mit zwei Farben.
Bei Zoom 0,1 werden alle 16 X-/Y-Subpixelkombinationen geprüft. Die nominale
Breite bleibt `min(1.0,4*z)`, die Gleisbreite `8*z`. 96-DPI-PARGB,
AntiAlias/PixelOffsetDefault/SourceOver, bilineare Profile mit 1/16-Pixel-Schritt,
Schwelle 1/255 und mindestens 17 freie Punkte auf jeder Seite gelten unverändert.
Zu kurze Abschnitte werden ausdrücklich durch längere gleichgerichtete
Referenzen ergänzt, nicht als direkt am Element vermessen bezeichnet.

Zusätzliche Reviewkorrekturen: Geometrieversion pro CAD-Neuanlage,
Hash-Lookups für lineare Kettenmontage, echte UI-Thread-Grenze,
schwache Szenen-/Redraw-Callbacks, Entfernen gelöschter Zuordnungen,
Cache nach Snapshot/Zoom/Stil/Geometrie/Sichtbarkeit und volle Invalidierung.
Keine Betriebsmodell-Schreibreferenz im Controller/Geometriekern/Painter,
keine Persistenz- oder Telegrammänderung. Bei extremer Rückfaltung ohne
abstandsgetreuen begrenzten Innenanschluss wird vor Commit abgewiesen.
Die dokumentierten zulässigen Projektierungen benötigen diesen Grenzfall nicht.

## Abschließender Prüfstand 2026-12-21

**Implementierung abgeschlossen, 39 von 40 Aufgaben erledigt. T038 bleibt als
vollständige manuelle Sichtabnahme offen.** Die Qualitätscheckliste wurde nur
gelesen; ihre 16 Häkchen werden nicht als Laufzeitnachweis gezählt.

### Tatsächlich ausgeführte Builds und Laufzeittests

- Isolierte Konfiguration und vollständiger Anwendungs-/Testbuild mit den oben
  dokumentierten CMake-/Clang-/Ninja-Befehlen erfolgreich.
- Abschlusslauf aller drei neuen und acht ausgewählten Bestands-CTests:
  **11/11 bestanden**, 136,86 Sekunden. Protokoll im ignorierten Buildverzeichnis:
  `build/feature018/final-tests.log`, Buildausgabe `final-build.log`.
- Nach der letzten Geometrieabsicherung und der Formatierung Anwendung und alle
  Vorschautestziele erneut gebaut; **3/3 Vorschau-CTests bestanden**, 16,20 Sekunden
  (`formatted-build.log`, `formatted-tests.log`). Der zwischenzeitliche
  Include-Reihenfolgefehler durch die Formatierung wurde korrigiert:
  Windows vor GDI+, Winsock2 vor Windows.
- `estw_fahrwegvorschau_integration_tests.exe --gallery-smoke` erfolgreich;
  außerdem `--gallery` am echten Windows-Fenster geöffnet, bedient und geschlossen.
  Eigene Fenster und eigener Broker sind anschließend beendet. Keine fremden
  Prozesse oder Benutzerdaten verändert.
- `git diff --check` ohne Inhaltsfehler; lokale Dokumentlinks ohne fehlendes Ziel.
  Keine `.specify/extensions.yml` vorhanden, daher keine Vor-/Nach-Hooks registriert.

Der bestehende MariaDB-Connector verursacht beim Linken weiterhin den Hinweis
`skipping imported DllMain symbol`; der Link und die Laufzeittests sind erfolgreich.
Die Rastertests verwenden den tatsächlich implementierten technischen Stil mit
5 Pixeln Abstand, nicht den ursprünglichen Entwurfswert von 2 Pixeln.

### Automatisierte Anforderungs- und Bestandserhaltungsnachweise

| Anforderungen / Bestand | Ausgeführter Nachweis |
| --- | --- |
| FR-001/002/011 | Zustands-/Anschlussvertrag, atomare Ablehnung, A1-Deaktivierung und explizite Reaktivierung, Clear, Sichtbarkeit, echte bestätigte/abgebrochene Reset-/Schließabfragen, neue Instanz und beide Editmodi. |
| FR-003/005/006/008/012 | Beide Signalarten A/B/AB, vollständige Gleise/Blindziele/Auflöseelemente, offene Prellbockenden; CAD-Matrixvergleich, 38 Projektierungen und fünf Zoomwerte; getrennte nominale Breiten-/Rasterspaltmessung, zwei Farben mit identischen Messergebnissen. |
| FR-004, BEST-001/002 | Weiche AB/AC in acht Orientierungen und ungültige Kombinationen; echte Motorfahrt über fehlende Endlage bis Gegenlage, Verschluss und Betriebs-Snapshots; bestehende Melderregression. |
| FR-007 | Explizite offene/geschlossene Ketten, identische/umgekehrte Paarungen, Endidentität ohne erfundene A-/B-Seite an Ganzgleisen, ungültige Partner/Stränge und Clear ohne Historie; schräge Konturen bei fünf Zoomwerten auf durchgehende Deckung in Viertelpixelschritten geprüft. |
| FR-009/013, BEST-002/004/005 | Echte LupeForm-Eingabe ohne Betriebszustandsänderung, Loopback-MQTT-Beobachtung mit Verarbeitungsbarriere, unabhängige Belegungs-/Motoränderungen bleiben erhalten; keine neuen Telegramme, Betriebssetter, Persistenzfelder oder Produktbedienelemente. |
| FR-010, BEST-003 | Pixelvergleich des Vordergrunds ohne Vorschau gegen einmalige Zeichnung der bisherigen Ebenen; Redraw-Weiterleitung, Vorschau-unabhängiger SVG-Inhalt und schwache Callback-Lebensdauer. Vollständige optische Überlagerungsabnahme bleibt T038. |
| BEST-001 bis BEST-005 | Zusätzlich `weiche_melder`, `aufloese_melder`, `mqtt_markierung`, `ausschnitt_modell`, `validation`, `rangierstrassen`, `zugstrassen`, `mqtt` bestanden. |

### Tatsächlich ausgeführte Sichtprüfung und offene Abnahme T038

Am echten Galeriefenster mit dem Skill `computer-use` geprüft:

| Ansicht / Zoom | Beobachtung |
| --- | --- |
| Alle 38 Projektierungen, Zoom 0,5 | Zwei abgesetzte Konturen; Knicke und offene Prellbockenden erkennbar. Bestehende Signale, Blindzielsymbole und Namen bleiben im Vordergrund. |
| Vorgegebene schräge Nachbarkette, Zoom 1 | Durchgehende Konturen auch am Richtungswechsel; Vorschau folgt dem vorgegebenen Ast unabhängig von der tatsächlich angezeigten Weichenlage. |
| Gerade, Zoom 10 | Dünne Konturen und freier Abstand zum breiten Gleis erkennbar. |
| Übersicht bei Zoom 0,1, mit und ohne Gitter | Vorschau bleibt getrennt erkennbar; das vorhandene Gitter überlagert bei diesem Maßstab die Gesamtszene deutlich. Ohne Gitter sind die kleinen Konturen besser beurteilbar. |
| F1-Ausschnittabruf auf Zoom 1 | Szene und Vorschau korrekt gemeinsam neu gezeichnet; Signal-/Blindzielsymbole und Vorschau bleiben getrennt. |

Dies ist eine **Teilsichtprüfung**, keine vollständige Abnahme der gesamten
Kombinationsmatrix. Offen bleiben insbesondere alle Einzelvarianten bei Zoom 2/10,
Signalhälften und Weiche AC über sämtliche Orientierungen sowie sämtliche
Melder-/Markierungsüberlagerungen und Nachbarkombinationen. T038 wird deshalb
nicht abgehakt. Die Galerie bietet dafür Projektierungs-/Zoom-/Strangwechsel,
Ein-/Ausblenden, Betriebsänderungen, Markierungen, Nachbartrennung und Meldertests.
Die endgültige fachliche Farbkontrastabnahme bleibt außerhalb dieses Features.
