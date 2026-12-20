# Vertrag: Fahrwegvorschau-Eingabe und Darstellung

Stand 2026-12-20; geplanter projektinterner Vertrag, noch nicht implementiert.
Bezug: [Anforderungen](../spec.md#functional-requirements),
[Datenmodell](../data-model.md), [Entwurfsbericht](../../../.agents/FAHRWEGVORSCHAU_ENTWURF.md).
Kein neuer externer Dienst, kein Telegramm und keine Menü-/Maussteuerung.

## Eingabeadapter

LupeForm erhält eine additive projektinterne Eingabe für `PreviewUpdate` sowie
`clearPreview`. Namen sind Entwurfsnamen, keine Änderung bestehender Signaturen.
Die Anwendung erhält damit den beauftragten aktivierbaren Darstellungsteil;
ein späterer Aufrufer ermittelt die Auswahl und Anschlüsse außerhalb dieses Features.

Ein Update enthält:

1. Teilmenge der zu ersetzenden Elementvorschauzustände mit stabiler Element-ID.
2. Vollständigen gewünschten Satz ausdrücklich gepaarter Nachbaranschlüsse.
3. Keine Projektierungsänderung, Fahrstraßen-ID, Sollstellung oder Betriebsflags.

Für ein unabhängig dargestelltes Element genügt Zustand plus leere Anschlussliste.
Für eine Änderung innerhalb eines verbundenen Wegs werden die weiterhin gewollten
Anschlusszuordnungen mitgeliefert. Nicht genannte Elementzustände bleiben bestehen.
Gleiches Update ist idempotent. `clearPreview` ist ohne fachliche Nebenwirkung
wiederholbar und leert Zustand, Anschlüsse und abgeleitete Geometrie.

Alle Eingaben werden im UI-Thread bearbeitet. In Edit und Fahrstraßen-Edit liefert
der Adapter `NotSimulation`, verändert nichts und zeichnet keine Vorschau.

## Zulässige Auswahlen

| Elementtyp | Auswahl | Sichtbarer Verlauf |
| --- | --- | --- |
| Weiche | AB oder AC | Spitze A und rechter B bzw. linker C; je ein durchgehender Weg, unabhängig von Lage/Motor. |
| Haupt-/Rangiersignal | A, B oder AB | Gewählte Halbabschnitte; AB ohne Abschluss in der Mitte. |
| Gleis Unterart 1 | Whole | Durchgehende Gerade. |
| Gleis Unterart 2 | Whole | Vollständiger geknickter Verlauf. |
| Gleis Unterart 3 | Whole | Längslinie bis zum Querstrich; beide Konturen dort offen, kein Querstrich-Nachzeichnen. |
| Blindziel / Auflöseelement | Whole | Ganzes Gleis, nicht das Zusatzsymbol. |
| Alle | Inaktiv / leere Auswahl | Keine Vorschau. |

Andere Kombinationen werden abgewiesen, nicht normalisiert. Ungültige Anforderung
ändert den letzten gültigen Vorschauzustand nicht. Leere Auswahl ist dagegen ein
gültiger Auftrag zum Beenden: `active=false`; die letzte gültige nichtleere
Auswahl bleibt als Anschlussreferenz erhalten. Ohne Historie bleibt die Referenz
leer. Explizites Reaktivieren verlangt wieder eine nichtleere gültige Auswahl.
`clearPreview` entfernt auch die gespeicherten Referenzen.

## Anschlussvertrag

Jede Paarung enthält für beide Seiten Element-ID, ausdrücklich deklarierte
Strangbezeichnung und den geometrischen Endschlüssel `first` oder `last` des
gewählten Linienzuges. Der Endschlüssel ist keine neue fachliche Richtungsregel.
Bei ganzen Gleiselementen keine undokumentierte feste A-/B-Seitenzuordnung
ableiten; der Aufrufer benennt das gewünschte geometrische Ende ausdrücklich.
Bei Weiche und Signal müssen Schlüssel und belegte Stranggeometrie übereinstimmen.

Geometrische Prüfung nach effektiver Elementtransformation:

- IDs/Stränge/Enden existieren und gehören zur gespeicherten gültigen Auswahl
  des normalisierten Kandidaten, auch wenn die aktuelle Roh-Eingabe leer ist;
  ohne gespeicherte Auswahl ist eine Paarung ungültig. Beide Enden liegen bis
  auf 1e-6 Modelleinheiten auf demselben Anschlussort.
- Keine Verbindung über ein Prellbock-Abschlussende oder zu einer nicht gewählten Signalhälfte.
- Jeder geometrische Endpunkt `(elementId, endKey)` hat höchstens einen Partner;
  eine andere deklarierte Strangbezeichnung erzeugt keine zweite Endidentität.
  Dieselbe Paarung und ihre Umkehrung
  sind dieselbe Verbindung; duplizierte identische Paarungen werden einmal verarbeitet.
- Mehrere unabhängige Pfade sind erlaubt. Explizit geschlossene Ketten werden
  endlich verarbeitet, ohne neue Verbindungen zu suchen.
- Widersprüchliche Paarungen, Rückfaltungen ohne geometrisch regulären Anschluss
  oder doppelte Elementänderungen liefern Ablehnung ohne Teilübernahme.

Validierung erfolgt vollständig vor Übernahme. Auch bei ungültiger Paarung darf
kein bereits gültiger Elementzustand teilweise verändert werden. Werden
Elementauswahlen gewechselt, müssen unpassende Paarungen im selben Update entfernt
oder ersetzt werden. Paarungen an momentan inaktiven/ausgeblendeten Bereichen
können gespeichert bleiben, zeichnen aber keine Verbindung. Bei leerer Auswahl-
Eingabe bleibt ihre letzte gültige Anschlussreferenz erhalten. Paarungen müssen
weiterhin im vollständigen gewünschten Satz mitgeliefert werden; eine leere
Anschlussliste entfernt sie ausdrücklich. Erst normalisieren, dann alle Paarungen
validieren und atomar übernehmen.

Fehlende Paarung bedeutet offene, unabhängige Enden. Räumliche Nähe oder
Fahrstraßenzugehörigkeit erzeugen niemals einen Ersatzpartner.

## Beobachtbare Darstellung

- Zwei dünne seitliche Konturen, positive freie Lücke zur Gleisaußenkante;
  keine Füllung, Gleisumfärbung oder Quer-Endkappe.
- Für jede gültige aktive Paarung beide Konturen durchgehend verbinden, auch
  bei schrägen Ästen und Richtungswechseln. Keine Lücke oder unverbundener Überstand.
- Effektive Elementtransformation vor der Konturmontage einmal anwenden;
  Ansichttransform genau einmal beim Zeichnen. Keine doppelte Spiegelung/Zoomskalierung.
- Auf freien Segmenten mindestens ein Pixel sichtbarer freier Spalt; die
  nominale Vorschaustrichbreite ist kleiner als die nominale Gleisstrichbreite über Zoom
  0,1 bis 10; keine feste fachliche Farbe. Rastermessung und Sichtprüfung nach
  [Referenzmessverfahren](../quickstart.md#referenzmessverfahren-für-linienbreite-und-pixelspalt).
- Reihenfolge: Gitter, Vorschau, bisherige Elemente/Symbole/Melder/Markierungen,
  zuletzt bisherige Namen. Vorhandener Vordergrund darf Vorschau lokal überdecken;
  damit bleiben dessen Zustandsaussage und Bedienbarkeit erhalten.
- Ausschnitt-/Zoomwechsel zeichnet aus demselben aktuellen Zustand neu.
- Ein-/Ausblenden, Beenden oder Auswahlaustausch entfernt nicht mehr gültige
  Nachbarstücke beim nächsten Neuzeichnen; keine alten Konturreste.

## Lebensdauer und Fehler

Ergebniswerte gemäß [Datenmodell](../data-model.md#previewupdate-und-controller),
keine Messagebox für Validierungsfehler und keine neuen MQTT-Meldungen.
Geometrisch entartete Kandidaten werden ebenfalls als `RejectedConnection`
oder `RejectedSelection` vor Commit abgewiesen; keine Betriebsänderung.

Bestätigter Reset und bestätigtes Schließen löschen Vorschau; abgebrochene
Sicherheitsabfrage erhält sie. Neue Simulation startet leer. Ausblenden eines
Elements bewahrt den gewünschten Zustand, unterdrückt aber Verbindungsteile.
Konturmontage und Rendern dürfen keine betriebliche Arbeit anfordern und keinen
früheren Betriebsschnappschuss wiederherstellen.

## Beispiele zur Abnahme

- Signal ID 10 mit A, dann B: A verschwindet, B erscheint, Auswahlrahmen unverändert.
- Weiche ID 20 mit AB bei tatsächlicher Lage links: rechter Vorschauast ohne Umstellen.
- Gültige Weiche AB → ungültige Auswahl B: Ablehnung, AB bleibt gültiger letzter Zustand.
- Zwei ausdrücklich gepaarte schräge Enden: zwei verbundene Konturen bei jedem Prüfzoom.
- Derselbe Aufbau ohne Paarung: keine automatisch ergänzte Verbindung.
- Verbundenes Element mit leerer Auswahl deaktivieren und dieselbe Paarungsliste
  mitliefern: Update wird angenommen, letzte gültige Anschlussreferenz und Paarung
  bleiben gespeichert; Linien/Verbindungsstücke verschwinden. Danach mit derselben
  nichtleeren Auswahl reaktivieren: Verbindung wieder sichtbar. Nach clearPreview
  ist die alte Paarung ohne neue Auswahl ungültig.
- Verbundenes Element ausblenden: sein Vorschauabschnitt und Verbindungsstücke
  verschwinden; das andere Element behält seine eigenständige Vorschau.

## Nicht Bestandteil

Kein Erzeuger der Anschlusszuordnungen, keine Fahrstraßensuche, keine Auswahl-
oder Zulassungsmechanik, kein Produktionsauslöser und keine Persistenz.
Der bestehende SVG-Export behält seinen bisherigen Inhalt; die neue flüchtige
Bildschirmvorschau erhält keinen zusätzlichen Exportvertrag.
