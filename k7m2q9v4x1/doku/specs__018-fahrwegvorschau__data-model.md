# Datenmodell: Fahrwegvorschau

Bezug: [Spezifikation](spec.md), [Plan](plan.md),
[Eingabevertrag](contracts/fahrwegvorschau.md). Ausschließlich flüchtige
projektinterne Werttypen; keine Ergänzung der Structs für persistierte Daten.

## ElementGeometryDescriptor

| Attribut | Inhalt |
| --- | --- |
| elementId | Bestehende stabile Element-ID innerhalb des geöffneten Projekts. |
| type | Bestehende ElementTypId 1–5, keine Erkennung über Namen. |
| subType | Bestehende UnterElementArt innerhalb zulässiger Projektierung. |
| rasterPosition | Lupe1X/Lupe1Y; keine Änderung durch Vorschau. |
| rotation, mirror | Bestehende effektive Elementorientierung. |
| visible | Aktuelle grafische Sichtbarkeit des Elements. |
| geometryRevision | Interne Änderungsversion für Cache-Invalidierung. |

Der Adapter liefert Wertkopien; keine Setter oder Referenzen auf mutable
Weiche/Signal/EstwElement. Eine neue Elementinstanz oder ein Projektwechsel
verwirft alte Deskriptoren und alle zugehörigen Vorschauverbindungen.

## ElementPreviewState

| Attribut | Inhalt |
| --- | --- |
| elementId | Schlüssel zum Geometriedeskriptor. |
| active | Gewünschter elementbezogener Vorschaumodus. |
| selection | Gespeicherte Anschlussreferenz: Weiche AB/AC; Signal A/B/AB; Gleis/Blindziel/Auflöseelement Whole. Leer nur vor der ersten gültigen Auswahl oder nach vollständigem Clear. |

Gewünschte Sichtbarkeit (`active`) und gespeicherte Anschlussreferenz (`selection`)
sind getrennt. Eine leere Auswahl **in der Eingabe** ist ausschließlich ein
Deaktivierungsauftrag: `active=false`, unabhängig vom mitgelieferten Aktivitätswert;
die letzte gültige nichtleere `selection` bleibt unverändert gespeichert. Ohne
vorherige Auswahl bleibt die Referenz leer. Eine gültige nichtleere Auswahl ersetzt
die Referenz; nur mit ausdrücklich gesetztem `active=true` wird sie sichtbar.
Reaktivieren benötigt erneut eine nichtleere gültige Auswahl, keine automatische
Reaktivierung aufgrund gespeicherter Anschlüsse. Keine Ergänzung fehlender Stränge.
Jede aktive Auswahl ist für ihren Typ gültig und kommt je Element-ID einmal vor.
`Whole` bezeichnet den ganzen vorhandenen Gleisverlauf und keine neue
fachliche Strangart. Die Darstellung der Prellbockenden folgt der Spezifikation.

## PreviewEndpoint und PreviewConnection

Ein Ende enthält `elementId`, die vom Aufrufer ausdrücklich erklärte
Strangbezeichnung A/B/C sowie einen `endKey` (`first`/`last`) des ausgewählten
statischen Linienzuges. Der Endschlüssel bezeichnet eine bereits vorhandene
Geometrie, keine frei vorgebbare Bildschirmkoordinate. Bei Weichen/Signalen
stimmt der Schlüssel mit der belegten Stranggeometrie überein. Bei ganzen
Gleiselementen wird keine bisher undokumentierte Zuordnung A=links/B=rechts
behauptet: der Schlüssel macht das gemeinte Ende ausdrücklich eindeutig.

Die technische Endidentität ist `(elementId, endKey)`; die Strangbezeichnung ist
Validierungsmetadatum und darf dieselbe geometrische Seite nicht unter einem
zweiten Label zu einem weiteren Endpunkt machen.

Eine Verbindung paart zwei solcher Enden unterschiedlicher Elemente. Es wird
weder aus der Position noch aus Fahrstraßenzugehörigkeit ein Partner ergänzt.
Die Paarung ist ungerichtet; kanonische Sortierung der Endschlüssel liefert
Identität und idempotente Behandlung derselben umgekehrten Paarung.

Invarianten:

- Enden gehören zu geladenen Elementen und zur gespeicherten gültigen `selection`
  des normalisierten Kandidaten; nicht zur gegebenenfalls leeren Roh-Eingabe.
  Ohne gespeicherte Referenz kann keine Paarung für dieses Element angenommen werden.
- Jedes Ende besitzt höchstens einen Partner; dieselbe Paarung wird nur einmal gespeichert.
- Transformierte Achsendpunkte stimmen bis auf 1e-6 Modelleinheiten überein;
  keine Überbrückung einer echten Lücke. Numerische Toleranz ist keine neue Anschlussregel.
- Keine Verbindung über ein Prellbock-Abschlussende. Die zuführende Seite darf
  ausdrücklich mit einem Nachbarn verbunden sein.
- Keine Zuordnung zu einer nicht gewählten Signalhälfte oder einem nicht gewählten Weichenast.
- Die Zuordnung darf bei Inaktivität/Ausblendung bestehen bleiben, wird dann aber
  nicht gezeichnet. Bei leerer Auswahl-Eingabe bleiben Paarungen anhand der letzten
  gültigen Referenz prüfbar, sofern sie im vollständigen gewünschten Paarungssatz
  erneut mitgeliefert werden. Endgültiges Entfernen eines Elements entfernt seine Paarungen.
- Wird die Auswahl eines verbundenen Elements geändert, müssen nicht mehr passende
  Paarungen im selben atomaren Update entfernt/ersetzt werden; sonst Ablehnung ohne Teiländerung.

## PreviewUpdate und Controller

Ein Update enthält geänderte Elementzustände und den vollständigen gewünschten
Satz Anschlusszuordnungen. Nicht genannte Elementzustände bleiben erhalten;
eine leere Anschlussliste entfernt alle bisherigen Verbindungen. `clear`
löscht sämtliche Zustände einschließlich gespeicherter Anschlussreferenzen und
Verbindungen des Fensters. Eine leere Anschlussliste entfernt weiterhin sämtliche
Paarungen; Deaktivieren stellt diese nicht automatisch wieder her.

Zuerst Eingabe-Aktivität und gespeicherte Auswahl nach den obigen Regeln
normalisieren, dann den vollständigen Kandidaten samt gewünschter Paarungsliste
validieren; erst danach übernehmen.
Unbekannte IDs, doppelte Element-IDs, ungültige Auswahl und widersprüchliche
Paarungen lassen den letzten gültigen Snapshot unverändert. Ergebniswert
`Applied`, `Unchanged`, `RejectedInvalidElement`, `RejectedSelection`,
`RejectedConnection` oder `NotSimulation`; optional betroffene ID, keine
betriebliche Fehlermeldung oder neue Messagebox.

Alle Operationen und Paint-Snapshots gehören zum Win32-UI-Thread. Async Producer
sind nicht Bestandteil des Features. Das Modell liefert keine automatische
Vorschau für Fahrstraßen, K1/M100 oder MQTT-Kommandos.

## RenderGeometry und RenderStyle

`AxisPath`: geordnete double-Punkte in gemeinsamen Modellkoordinaten, bekannte
Enden, Teilnehmer-IDs, gegebenenfalls geschlossene Kette.
`PreviewContours`: zwei offene oder bei geschlossener Achse geschlossene
Konturen, abgeleitete Ausdehnung und Snapshot-/Ansichtsrevision.
Konturen sind Cache-Ergebnis, nicht fachlicher Zustand.

Sichtbare Topologie entsteht aus aktiven und sichtbaren Teilbereichen plus
vorgegebenen Paarungen. Fällt ein Teilnehmer weg, entstehen offene Restketten;
kein Verbinden mit einem Ersatzpartner. Zusammenhängende Pfade werden mit
Visited-Edges aufgebaut, ohne Suche nach neuen Verbindungen.

Stil: technische Farbe, dünne Pixelbreite und freier Pixelspalt. Initiale
technische Werte und Zoomformeln stehen in [Recherche R4](../../.agents/FAHRWEGVORSCHAU_ENTWURF.md#r4--dünne-linien-und-freier-abstand-bei-jedem-zoom).
Farbauswahl ist austauschbar und fachlich nicht festgelegt. Keine Stilwerte im
KVS oder Projekt speichern.

## Lebenszyklus und Zustandsübergänge

| Ereignis | Zustand und Darstellung |
| --- | --- |
| Fenster neu / Simulation beginnt | Leer, keine Vorschau. |
| Gültiges Update | Atomare Übernahme, relevante Caches ungültig, vollständiges Neuzeichnen. |
| Gleiches Update | `Unchanged`, kein zusätzliches Objekt/kein zusätzlicher Callback. |
| Ungültiges Update | Ablehnung; Zustände, Verbindungen und Betriebsmodell unverändert. |
| Beenden eines Elements / leere Auswahl-Eingabe | active=false; letzte gültige selection bleibt Anschlussreferenz. Mitgelieferte gültige Paarungen bleiben gespeichert, aber Verbindungsteile unsichtbar; Nachbarzustände erhalten. |
| Grafisches Ausblenden | Vorschau und Verbindungen unsichtbar, gewünschter Zustand erhalten. |
| Wieder einblenden | Aktuelle gültige Vorschau und Verbindungen wieder sichtbar. |
| Änderung von Zoom/Viewpoint | Konturen/Stil für aktuelle Ansicht berechnen, kein Betriebszustand geändert. |
| Bestätigter Reset | Gesamten Vorschauzustand und Caches löschen. Abgebrochene Abfrage ändert nichts. |
| Bestätigtes Schließen / Verlassen / Destruktion | Clear und Szenenkontext deaktivieren, gespeicherter weak-Callback wird wirkungslos. |
| Edit/FS-Edit | Keine Vorschau; Änderungseingabe liefert NotSimulation. Bestehende Szene weiter zeichnen. |

## Abhängigkeit und Besitz

LupeForm besitzt Controller exklusiv und einen Renderer-Szenenkontext gezielt
als shared_ptr; der von CadForm dauerhaft gespeicherte Callback hält nur weak_ptr.
Szenenkontext hält separate CAD-Wurzeln und unveränderliche Renderdaten.
CAD-Wurzel-Redraws leiten über weak_ptr zu zero weiter; keine zyklischen Besitzer.
Graphics/Pen/Path und Graphics-Zustand werden durch RAII auf den Paint-Aufruf begrenzt.

## Eindeutige Feldreferenzen für die Aufgabenableitung

Die folgenden Bezeichner benennen die bereits oben beschriebenen Felder und
Randbedingungen eindeutig. Sie ergänzen keine fachliche Anforderung und schreiben
keine öffentliche C++-Signatur vor. Diese Tabelle ist die auflösbare Referenz
für `Entity.field`-Zitate in tasks.md; maßgeblich sind jeweils auch die genannten
Entity-Abschnitte und ihre Invarianten.

| Entity.field | Kanonische Definition und Einschränkung |
| --- | --- |
| `ElementGeometryDescriptor.elementId` | Bestehende stabile ID im geöffneten Projekt; siehe ElementGeometryDescriptor. |
| `ElementGeometryDescriptor.type` | Bestehende ElementTypId 1–5, keine Namenserkennung; siehe ElementGeometryDescriptor. |
| `ElementGeometryDescriptor.subType` | Bestehende zulässige UnterElementArt; siehe ElementGeometryDescriptor. |
| `ElementGeometryDescriptor.rasterPosition` | Bestehende Lupe1X/Lupe1Y unverändert übernehmen; siehe ElementGeometryDescriptor. |
| `ElementGeometryDescriptor.rotation` | Bestehende effektive Rotation; siehe ElementGeometryDescriptor. |
| `ElementGeometryDescriptor.mirror` | Bestehende effektive Spiegelung; siehe ElementGeometryDescriptor. |
| `ElementGeometryDescriptor.visible` | Aktuelle grafische Sichtbarkeit, nicht gewünschte Vorschauaktivität; siehe ElementGeometryDescriptor. |
| `ElementGeometryDescriptor.geometryRevision` | Interne Änderungsversion zur Cache-Invalidierung; siehe ElementGeometryDescriptor. |
| `ElementPreviewState.elementId` | Eindeutiger Schlüssel zum geladenen Geometriedeskriptor; siehe ElementPreviewState. |
| `ElementPreviewState.active` | Gewünschter flüchtiger Vorschaumodus; leere Auswahl-Eingabe setzt false, ohne gespeicherte Referenz zu löschen; siehe ElementPreviewState. |
| `ElementPreviewState.selection` | Typspezifische gespeicherte Anschlussreferenz; leere Eingabe erhält letzte gültige Referenz, initial/Clear leer; siehe ElementPreviewState. |
| `PreviewEndpoint.elementId` | ID eines geladenen beteiligten Elements; siehe PreviewEndpoint und PreviewConnection. |
| `PreviewEndpoint.strand` | Ausdrücklich erklärtes A/B/C-Metadatum; kein zusätzlicher Identitätsschlüssel; siehe PreviewEndpoint und PreviewConnection. |
| `PreviewEndpoint.endKey` | first/last des gewählten statischen Linienzuges; Teil der geometrischen Endidentität; siehe PreviewEndpoint und PreviewConnection. |
| `PreviewConnection.first` | Erstes explizit vorgegebenes Anschlussende; alle Anschlussinvarianten gelten; siehe PreviewEndpoint und PreviewConnection. |
| `PreviewConnection.second` | Zweites Ende eines anderen Elements; ungerichtete Paarung, Toleranz und Partner-Eindeutigkeit gemäß Anschlussinvarianten; siehe PreviewEndpoint und PreviewConnection. |
| `PreviewUpdate.changes` | Zu ersetzende Elementzustände; nicht genannte bleiben bestehen, doppelte IDs ungültig; siehe PreviewUpdate und Controller. |
| `PreviewUpdate.connections` | Vollständiger gewünschter Paarungssatz; leere Liste entfernt alte Verbindungen; siehe PreviewUpdate und Controller. |
| `PreviewResult.code` | Applied/Unchanged/RejectedInvalidElement/RejectedSelection/RejectedConnection/NotSimulation; siehe PreviewUpdate und Controller. |
| `PreviewResult.elementId` | Optionale betroffene ID im Ergebnis, keine neue betriebliche Meldung; siehe PreviewUpdate und Controller. |
| `AxisPath.points` | Geordnete double-Punkte in gemeinsamen Modellkoordinaten; siehe RenderGeometry und RenderStyle. |
| `AxisPath.ends` | Bekannte Enden des gewählten Verlaufs; siehe RenderGeometry und RenderStyle. |
| `AxisPath.participants` | Beteiligte Element-IDs, aktive und sichtbare Teilbereiche; siehe RenderGeometry und RenderStyle. |
| `AxisPath.closed` | Kennzeichnung einer ausdrücklich geschlossenen Kette; siehe RenderGeometry und RenderStyle. |
| `PreviewContours.left` | Eine der beiden abgeleiteten seitlichen Konturen; offen oder entsprechend Achse geschlossen; siehe RenderGeometry und RenderStyle. |
| `PreviewContours.right` | Andere seitliche Kontur mit gleichem Status und gemeinsamen Anschlussparametern; siehe RenderGeometry und RenderStyle. |
| `PreviewContours.bounds` | Abgeleitete Ausdehnung einschließlich Überständen und Verbindungen; siehe RenderGeometry und RenderStyle. |
| `PreviewContours.snapshotRevision` | Version des zugrunde liegenden vollständig übernommenen Zustands; siehe RenderGeometry und RenderStyle. |
| `PreviewContours.viewRevision` | Ansichtsversion für den abgeleiteten Cache; siehe RenderGeometry und RenderStyle. |
| `RenderStyle.color` | Austauschbare technische Farbe ohne fachliche Festlegung oder Persistenz; siehe RenderGeometry und RenderStyle. |
| `RenderStyle.lineWidthPx` | Dünne Breite in Bildschirmkoordinaten gemäß Recherche R4; siehe RenderGeometry und RenderStyle. |
| `RenderStyle.gapPx` | Freier Pixelspalt gemäß Recherche R4 und Mindestspalt der Spezifikation; siehe RenderGeometry und RenderStyle. |
