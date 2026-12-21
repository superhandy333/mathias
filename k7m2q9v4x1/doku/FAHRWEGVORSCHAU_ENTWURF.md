# Fahrwegvorschau – technischer Entwurfsbericht

Entwurf vom 2026-12-20; implementiert am 2026-12-21 zu
[Feature 018](../specs/018-fahrwegvorschau/spec.md). Der ausgeführte Laufzeitprüfstand
steht in der [Prüfanleitung](../specs/018-fahrwegvorschau/quickstart.md).
Die ursprünglichen fachlichen Regeln bleiben in ihren
Originaldokumenten; dieser Bericht konkretisiert ausschließlich den geklärten Auftrag.

## R1 – Flüchtiger Zustand und explizite Verbindungen

**Entscheidung:** Ein eigener Controller hält Elementvorschauen und vorgegebene
Endpaarungen. Änderungen werden als atomare Aktualisierung validiert, dann
übernommen. Leere Auswahl-Eingabe deaktiviert, erhält jedoch die letzte gültige
Auswahl als Anschlussreferenz. Erst diesen Kandidaten normalisieren, danach
mitgelieferte Paarungen validieren; Clear verwirft auch die Referenz.
Kein Controllerzugriff auf betriebliche Setter. Metadatenadapter
liefert Wertkopien aus dem Projekt und der Darstellung.

**Begründung:** K1/M100-Auswahl, Beanspruchung und Vorschau sind unabhängig.
[LupeForm](../lupeform.cpp) besitzt bereits SimulationSelection und MQTT-Pfade;
diese dürfen nicht als Vorschauspeicher dienen. OQ-003 fordert ausdrücklich
vorgegebene Nachbaranschlüsse und keine automatische Suche.

**Alternativen:** Flags im EstwElement (unerwünschte Modellkopplung), Herleitung aus
Fahrstraßenrollen (überschreitet Auftrag), Nachbarsuche nach Rasterposition (nicht autorisiert).

Anschlusszuordnung bezeichnet zwei explizite geometrische Enden. Bei Weichen und
Signalen sind fachliche Stränge im Bestand geometrisch zuordenbar. Für das
A-/B-Label an ganzen Gleiselementen fehlt eine ausdrückliche Zuordnung zu linker
oder rechter lokaler Seite. Deshalb wird zusätzlich zum erklärten Strang ein
geometrischer Endschlüssel verwendet: `first` oder `last` des statischen
Linienzugs. Dieser ist eine technische Referenz, keine neue fachliche
A-/B-Richtung. Es wird keine undokumentierte Zuordnung A=links/B=rechts erfunden.

## R2 – Statische Geometrie und exakte Transformation

**Entscheidung:** double-Koordinaten, aus den statischen lokalen Achsen gemäß
[Codeinventar](../specs/018-fahrwegvorschau/spec.md#untersuchter-zeichenbestand).
Weiche A bis zum geometrischen Verzweigungspunkt, anschließend B oder C;
Signalhälften entsprechend den vorhandenen Meldern. Ganze Gleisverläufe bei
Gleis, Blindziel und Auflöseelement; Prellbock endet an seinem Querstrich.

**Begründung:** [LupeWeiche::work](../lupe/lupeweiche.cpp) blendet Lageanzeigesegmente
abhängig vom Betrieb aus. Diese Sichtbarkeit darf die Vorschau nicht beschränken.

[LupeElement](../lupe/lupeelement.cpp) korrigiert die Lage nach Rotation/Mirror.
[CadNode::paint](../../../tools/cadform/cadpoint.cpp) arbeitet mit Translate,
Mirror-Scale, Scale und Rotate mittels GDI+-Prepend. Bei Elementskalierung 1 gilt
lokal: Rotation, dann Spiegelung der gedrehten Y-Koordinate, dann korrigierte
Position. Nicht Spiegelung vor Rotation einsetzen; gerade bei 90°/270° falsch.
Gemeinsame projektinterne Transformationsfunktion für Metadaten und
Vorschaugeometrie vorsehen und gegen die reale CAD-Transformationsmatrix testen.
Keine Änderung an der externen Bibliothek.

**Alternativen:** Aktuell sichtbare CAD-Linien introspektieren (lageabhängig),
pro Element separat gerundete Bildschirmkoordinaten (Nachbarrisse).

## R3 – Elementübergreifende Linienzüge und Offset

**Entscheidung:** Explizite Endpaarungen in gemeinsamen Modellkoordinaten prüfen,
anschließend Achsen verketten und erst dann beide Konturen erzeugen. Ein Ende
hat höchstens einen zugeordneten Partner. Mehrere unverbundene Ketten sind erlaubt;
bereits besuchte Kanten verhindern Endlosschleifen, geschlossene Ketten werden
als geschlossene Achslinien ohne willkürliche offene Endkappe verarbeitet.
Das ist Konturmontage vorgegebener Eingaben, keine Fahrwegsuche.

Einheitstangente t, Normale n=(-ty,tx), Offset d=wG/2+g+wV/2.
Gleichseitige Offsetgeraden am Knick schneiden; kollineare Segmente vereinigen.
Technische Parallelitätstoleranz 1e-9, Anschluss-Abstandstoleranz 1e-6
Modelleinheiten; diese dienen numerischer Gleichheit, nicht dem Überbrücken
projektierter Lücken. Doppelte Paarung ist idempotent, doppelte Element-ID oder
mehrdeutiger Partner wird atomar zurückgewiesen.

Überlange Gehrungen begrenzen: maximal 4*d vom Knoten. Statt eines den Spalt
schließenden geraden Abschrägens einen lokalen kreisförmigen Übergang mit Radius d
auf der betreffenden Seite verwenden, den Abstand zur tatsächlichen Gleishülle
prüfen und den inneren Schnitt passend kürzen. Bei den dokumentierten normalen
Knicken bleibt die Schnittverbindung regulär. Degenerierte Rückfaltung mit
Null-/180°-Wendung liefert ein explizites ungültiges Geometrieergebnis; keine
Ersatznachbarschaft oder betriebliche Zustandsänderung. Dafür einen Negativtest
vorsehen. Diese numerische Behandlung erweitert keine fachliche Kombination.

**Alternativen:** Separate Segmentkappen (Lücken/Überstände), Konturen auf Zellrand
projizieren (verändert Abstand), Partner aus Nähe ermitteln (widerspricht Klärung).

## R4 – Dünne Linien und freier Abstand bei jedem Zoom

**Entscheidung:** GDI+-GraphicsPath und Pen mit float-Werten im projektinternen
Renderer. Technische anfängliche Parameter in Bildschirmkoordinaten:
`wG=8*z`, `wV=min(1.0, wG/2)`, ursprünglich `g=2.0` Pixel.
Die Rastermessung der Implementierung erforderte `g=5.0` Pixel:
2 Pixel scheiterten horizontal, 4 Pixel diagonal bei Zoom 0,1. Messschwelle
und Mindestspalt wurden beibehalten; Details im Prüfprotokoll.
`d=(wG/2+g+wV/2)/z` ist der Modelloffset, Penbreite `wV/z`.
Gleiche Parameter für einen zusammenhängenden Pfad; keine vorzeitige Rasterrundung.

**Begründung:** Bei Zoom 0,1 ist die vorhandene Gleislinie 0,8 Pixel breit;
die Vorschau muss entsprechend schmaler sein (hier 0,4 Pixel). 2 Pixel
geometrischer Freiraum reservieren Platz für Antialiasing; mindestens 1 sichtbarer
Pixel muss in Renderingtests und Sichtabnahme tatsächlich nachgewiesen werden.
Eine mathematische Formel allein ist kein Sichtbarkeitsnachweis. Die
[Prüfanleitung](../specs/018-fahrwegvorschau/quickstart.md#referenzmessverfahren-für-linienbreite-und-pixelspalt)
legt nach A2 feste 96-DPI-PARGB-Masken, Deckungsschwelle und normale Messprofile
fest. Dünnheit meint nominale transformierte Strichbreite; Rasterspalt und manuelle
Sichtprüfung werden getrennt nachgewiesen. Reicht der initiale Stilabstand
rasterbedingt nicht aus, ist er zu erhöhen, statt den Mindestspalt zu lockern.

Farbe ist injizierbarer technischer Stilparameter, ohne hier einen Farbwert oder
Farbname fachlich festzulegen. Für Testbilder ist der konkrete Testfarbwert nur
eine austauschbare Messhilfe. Endgültige Farbkontrastabnahme folgt separat.

**Alternativen:** Ganze CAD-Einheiten für Breite/Koordinaten: zu grob, da
[CadPoint](../../../tools/cadform/cadpoint.h) int-Werte erwartet. Neue Bibliothek
ist unnötig, vorhandenes GDI+ genügt.

## R5 – Zeichnung unter dem bestehenden Vordergrund

**Entscheidung:** `grid` bleibt an `CadForm::zero`. `elementLayer` und `nameLayer`
in LupeForm werden eigenständige `std::make_shared<CadNode>()`-Wurzeln und nicht
mehr als Kinder an zero angehängt. Ein genau einmal registrierter
`setGraphicPaint`-Callback zeichnet Vorschau, dann elementLayer, dann nameLayer.
Ohne aktive Vorschau zeichnet er ausschließlich die bisherigen beiden Ebenen.

**Begründung:** [CadForm](../../../tools/cadform/cadform.cpp) zeichnet zero vor
seinem Callback, und der Callback hat bereits Viewpoint und Zoom. Somit ergibt
sich einmalig Gitter → Vorschau → bestehende Elemente/Melder/Markierungen → Namen.
Die bestehende Reihenfolge innerhalb der Elementknoten bleibt erhalten.
Vorschau nicht nochmals mit Ansichttransform skalieren oder verschieben.

**Alternativen:** Spätes Overlay ohne Vordergrundschutz verdeckt Symbole/Namen;
CadNode ableiten ist wegen final unmöglich; eigene Primitive lassen sich nicht
öffentlich einschleusen; die Szene nach Overlay nochmals zeichnen verursacht
unnötige Doppelzeichnung. Änderung unter tools ist nicht genehmigt und nicht nötig.

## R6 – Callback- und Redraw-Lebensdauer

**Entscheidung:** Renderer-Szenenkontext besitzt die getrennten CAD-Wurzeln,
Renderdaten und den benötigten Fensterbezug. LupeForm hält diesen Kontext
gezielt gemeinsam; gespeicherter Callback erfasst nur weak_ptr, keine rohen
`this`- oder Betriebsmodellreferenzen. Bei Ablauf/Beendigung Kontext deaktivieren;
nach Ablauf kein Zeichnen. Graphics Save/Restore mit RAII absichern.

Pro Wurzel einmal OnRedrawNeeded auf weak_ptr zu zero weiterleiten und dessen
OnRedrawNeeded.Run auslösen. Vorschauupdate denselben vollständigen
Invalidierungspfad verwenden. Kein Austausch von Sichtbarkeit im Paint-Callback.

**Begründung:** setGraphicPaint addiert Listener, es ersetzt keinen. Ein leerer
Callback meldet alte Listener nicht ab. Event<void>::Run in
[tools.h](../../../tools/tools.h) ist öffentlich; zero hat bereits den Listener
für vollständige Client-Invalidierung. Vollständiges Neuzeichnen entfernt auch
seitlich überstehende oder elementübergreifende Konturen. GUI-Thread ist Eigentümer
aller Zustände; Rendern liest einen vollständig übernommenen Snapshot.

**Alternativen:** Callback bei jedem Update registrieren (Mehrfachzeichnen),
Entfernen durch leeren Callback (wirkungslos), raw-this über Formzerstörung
hinaus (Lebensdauerrisiko), Sichtbarkeit im Paint umschalten (Redraw-Schleifen).

## R7 – SVG und Betriebsneutralität

**Entscheidung:** Bestehenden SVG-Export im Projekt auf die explizite Reihenfolge
zero->getSvg(), elementLayer->getSvg(), nameLayer->getSvg() erweitern. Der neue
reine Bildschirm-Painter fügt keine Vorschau in den SVG-Bestand ein.

**Begründung:** [menuSvgExportClick](../lupeform.cpp) exportiert bisher nur zero.
Sonst gingen bei getrennter Zeichnung sämtliche Elemente/Namen verloren.
CadNode::getSvg besitzt bereits eine vom paint-Pfad abweichende Transformations-
zusammensetzung; diesen historischen Befund nicht nebenbei ändern.
Mit abgeschalteter Vorschau müssen bisherige Inhalte/Reihenfolge erhalten bleiben.

Keine Zuordnung zu Fahrstraßenanforderung, Belegungs-, Markierungs- oder
MQTT-Queues. Reset löscht Vorschau erst nach bestätigtem Reset, abgebrochene
Sicherheitsabfrage lässt sie unverändert. Schließen verwirft nach bestätigtem
Schließen; abgewiesenes Schließen erhält die Szene.

**Alternativen:** Wiederherstellen gespeicherter Betriebsfarben (veraltet),
Beanspruchungssetter als Sichtbarkeitssteuerung (fachlich falsch).

## R8 – Nachweis ohne neuen Bedienablauf

**Entscheidung:** Geometrie-/Renderingtests nutzen dieselben Produktionsmodule.
Integrationsfixture erzeugt FullProjekt im Speicher, ruft die neue additive
LupeForm-Eingabe mit expliziten Daten auf und betreibt die Win32-Ereignisschleife.
`--gallery` desselben Integrationstestprogramms zeigt reproduzierbare Varianten;
keine Debug-Menüpunkte, Tastaturbefehle oder Demo-Fahrwegsuche in estw3.

**Begründung:** Die Funktion muss von Eingabe bis Bildschirm nachweisbar sein,
obwohl ein späterer Bedienablauf nicht Teil des Features ist. UI-Kontrast,
Antialiasing und Melderlesbarkeit benötigen eine getrennte manuelle Sichtabnahme.

**Alternativen:** Nur Formeltests ohne LupeForm-Pfad, kopierter Test-Renderer,
Anschluss eines frei erfundenen Hover-/MQTT-Auslösers.

## Prüfstand und Grenzen

Die Aussagen zur Recherche beschreiben den historischen Entwurfsstand.
Stand 2026-12-21 sind die drei Produktionsmodule, die LupeForm-Anbindung,
getrennte CAD-Ebenen, SVG-Zusammenführung und drei neue Testziele implementiert.
Die Galerie verwendet dieselbe Produktionszeichnung. Zustands-/Geometrie-,
Raster- und echte Fenster-/MQTT-Prüfungen sind ausgeführt; Ergebnisse und
verbleibende Sichtabnahme stehen ausschließlich im aktuellen Prüfprotokoll.
Ein überlanger Innenanschluss ohne begrenzte abstandsgetreue Kontur wird
vor Commit als Rückfaltung abgewiesen. Die dokumentierten Projektierungen
benötigen diesen Grenzfall nicht. Farbe und ein späterer Eingabeerzeuger
bleiben außerhalb des Features.
