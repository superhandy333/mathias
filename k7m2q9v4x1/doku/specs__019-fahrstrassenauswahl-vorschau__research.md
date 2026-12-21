# Phase 0 Research: Fahrstraßenauswahl und Alternativvorschau

## R1 – Auswahlzustand und konkrete Fahrstraße trennen

**Decision**: `SimulationSelection` bleibt allein für die höchstens zwei
Element-IDs und M100-Änderungen zuständig. Ein neuer reiner Auswahlcontroller
hält passende Routen, konkrete Route, Start-/Ziel-ID, Konflikt und Menümodell.

**Rationale**: K1/M100 und allgemeine Markierungsunabhängigkeit aus Feature 013
bleiben stabil. Die Route ist davon abhängig, aber kein Ersatz für die
Markierungsmenge. Dadurch können Abwahl und M100 geprüft werden, ohne Win32,
Renderer oder Betriebsmodell zu verwenden.

**Alternatives considered**:
- Route und Markierungen vollständig in `SimulationSelection` mischen: verworfen,
  weil Datenauflösung und K1-Übergänge unnötig gekoppelt würden.
- Route direkt in `LupeForm` halten: verworfen, weil Kernregeln dann nur über
  UI-Tests und private Freunde prüfbar wären.

## R2 – Dritter markierbarer Klick ignorieren

**Decision**: Ist die Auswahl vollständig und das neue zulässige Element nicht
bereits enthalten, liefert `SimulationSelection::setSelected(..., true)` keine
Änderung. Das ist die einzige gezielte Abweichung gegenüber Feature 013.

**Rationale**: Die Vorschau und Alternativauswahl dürfen durch einen
versehentlichen dritten Klick nicht verloren gehen. Wiederholtes Setzen bleibt
idempotent und erzeugt kein M100.

**Alternatives considered**: Meldung anzeigen oder alte Auswahl ersetzen. Beides
widerspricht der Spezifikation beziehungsweise der verlangten stillen Ignorierung.

## R3 – Standardauflösung

**Decision**: Passende Fahrstraßen werden in vorhandener Vektorreihenfolge
gesammelt. Bei null Treffern wird die Elementauswahl gelöscht; bei einem Treffer
wird er gewählt; bei mehreren wird genau ein `Standard` gewählt, ansonsten der
erste. Mehr als ein `Standard` erzeugt einen Konfliktzustand und keine Route.

**Rationale**: Die Regel ist vollständig deterministisch, typübergreifend und
ändert keine persistierte Kennzeichnung. Die Datenreihenfolge wird nicht als
impliziter Standard gespeichert.

**Alternatives considered**: Sortierung nach ID oder Bezeichnung: verworfen, weil
die Spezifikation ausdrücklich die vorhandene Datenreihenfolge verwendet.

## R4 – Verarbeitung über konkrete Fahrstraßen-ID

**Decision**: `Estw` erhält eine ID-basierte Anforderungsfunktion. Sie löst die
Fahrstraße über `getFahrstrasseById()` auf und ruft deren bestehende
`requestActivationWithResult()`-Prüfung auf. Die pair-basierte Methode bleibt für
Bestand und andere Aufrufer erhalten.

**Rationale**: Damit kann die Oberfläche exakt die vorgestellte Route verarbeiten,
ohne Standard- oder Mehrdeutigkeitsregeln erneut auszuführen. Zulassungsprüfung,
Diagnose und Betriebsablauf bleiben zentral in `Fs`.

**Alternatives considered**: Temporäres Paar-Mapping in `LupeForm` oder erneute
Auswahl in `Estw`: verworfen, weil das die konkrete Auswahl umgehen könnte.

## R5 – Adapter in die Vorschau von Feature 018

**Decision**: Ein reiner Adapter liest die konkrete `Fahrstrasse`, ihre
`Fahrstrassenelemente` und `Element`-Metadaten. Er erzeugt Elementzustände:

- Startrolle an Signal: `A`
- Zielrolle an Signal: `B`
- Fahrwegelement Signal, Unterwegselement Signal: `A+B`
- Gleis, Blindziel, Auflöseelement als Fahrwegelement sowie Auflöserolle: `Whole`
- Fahrweg-Weiche: `A+B` bei Sollstellung rechts, `A+C` bei links
- Vorweg, Flankenschutz und Transport: keine Vorschau

**Rationale**: Die Abbildung entspricht Rollen, projektierter Sollstellung und der
vorhandenen Strangsemantik. Betriebszustände werden nicht gelesen oder verändert.
Das Auflöseelement ist in jeder gültigen Fahrstraße verpflichtend und gehört zum
vorgezeichneten Fahrweg; seine projektierte Rolle `Aufloese` ist deshalb vom
seltenen zusätzlichen Auftreten als `Fahrwegelement` unabhängig zu behandeln.

**Alternatives considered**: Zusätzliche Zustandslogik für Vorweg/Flanke oder
Iststellung: verworfen, weil diese Elemente nicht Teil des eigentlichen Fahrwegs
sind beziehungsweise die Vorschau vom Istzustand unabhängig bleiben muss.

## R6 – Anschlusszuordnungen

**Decision**: Der Adapter übergibt `PreviewUpdate.connections` leer.

**Rationale**: Feature 018 legt verbindlich fest, dass Verbindungen ausdrücklich
vorgegeben und nicht aus Rasterposition oder Fahrstraßenzugehörigkeit gesucht
werden. Das aktuelle Datenmodell enthält weder Reihenfolge noch Nachbaranschlüsse.
Eine neue persistierte Topologie wäre eine fachliche Datenmodellerweiterung, die
nicht beauftragt wurde.

**Alternatives considered**:
- Geometrische Nachbarsuche über Rasterposition: verworfen, direkt durch
  Feature 018 ausgeschlossen.
- Mitglieds-ID beziehungsweise Editor-Zuordnungsreihenfolge als Topologie:
  verworfen, weil diese Reihenfolge keine fachliche Anschlussverbindung garantiert.
- Neue Anschlussfelder pro Fahrstraße: verworfen, Scope- und Migrationsumfang
  würden ohne geforderte Projektierungs-UI wachsen.

## R7 – Farbe

**Decision**: `RenderStyle` wird pro aktiver Route mit Grün für Zug und Blau für
Rangier aus dem vorhandenen Farbenvorrat versorgt. Auswahlrahmen erhalten dieselbe
Farbe; ohne konkrete Route bleibt Weiß beziehungsweise der neutrale
unvollständige Auswahlzustand.

**Rationale**: Vorschau und Rahmen müssen atomar dieselbe Fahrstraßenart ausdrücken.
Das erlaubt den reinen Geometriekern weiterhin farbunabhängig zu testen.

**Alternatives considered**: Farbe nur in Vorschau oder eigenen farbigen
Menüeinträgen: verworfen, weil die Spezifikation sowohl Band als auch Rahmen
erfasst.

## R8 – Persistenzformat

**Decision**: `Fahrstrasse` erhält `bool Standard`. Persistenzregeln:

- CSV: 5 oder 6 Felder beim Lesen; fehlendes sechstes Feld beziehungsweise leere
  Datei bleibt nutzbar und wird `false`; Schreiben verwendet immer 6 Felder.
- MariaDB: additive Spalte `standardfahrstrasse` mit Standard `0`. Lesepfad prüft
  die Spaltenfähigkeit und liest bei Legacytabellen `false`. Vor dem ersten
  Standardschreibzugriff wird die Spalte additiv und idempotent angelegt.
- mrdb: alte Tabelle mit fünf Feldern wird gelesen als `false`; die vorhandene
  Journaling-/Backupstruktur erweitert das Schema beim nächsten Schreibzugriff.

**Rationale**: Alle drei Quellen bleiben für Altbestände lesbar, während neue
Werte rundtripfähig sind. Fehler bei erforderlicher Schemaänderung bleiben
sichtbar und werden durch vorhandene technische Fehlerwege behandelt.

**Alternatives considered**: Separate KVS-Kennzeichnung oder bool in einer
Nebentabelle: verworfen, weil Standard eine Fahrstraßeneigenschaft ist und in
allen Quellen gemeinsam gespeichert werden muss.

## R9 – Local CSV schreibbar begrenzen

**Decision**: Eine neue reine `supportsFahrstrassenWriting`-Prüfung erlaubt CSV,
MariaDB und mrdb nur für den Fahrstraßeneditor. Der Local-CSV-Persistenzpfad
schreibt ausschließlich `fahrstrassen.csv` und `fahrstrassenelemente.csv`
atomar mit temporären Ersatzdateien und Rücksicherung. Element- und Projektbearbeitung
bleibt auf bestehenden Quellen beschränkt.

**Rationale**: Die geforderte Standardbearbeitung verlangt, dass der vorhandene
Editor auch mit Local CSV speichern kann. Eine allgemeine Freigabe von
`supportsElementWriting` würde dagegen unbeauftragte Element- und Projektpfade
aktivieren.

**Alternatives considered**: CSV als reine Lesedatei behandeln oder manuellen
Export verlangen: verworfen, weil die Akzeptanzspeicherung über CSV nicht erfüllt
wäre.

## R10 – Validierungsschlüssel

**Decision**: Eine Konfliktgruppe ist `(ProjektId, StartElementId, ZielElementId)`.
Nur vollständige Routen mit je genau einem Start und Ziel nehmen teil. Alle
Routen einer Gruppe mit mehr als einem Standard werden als ungültig markiert.

**Rationale**: Der Schlüssel entspricht der Auswahl aus dem Bedienablauf; Zug-
und Rangierstraße derselben Richtung gehören derselben Gruppe. Ein Konflikt an
einer unvollständigen Route wird weiterhin durch die vorhandene Rollenvalidierung
gemeldet.

**Alternatives considered**: Konflikt nur je Typ oder über Bezeichnung:
verworfen, widerspricht der typübergreifenden Regel und stabilen Identitäten.

## R11 – Kontextmenükommando

**Decision**: Die dynamische Gruppe erhält stabile lokale Kommando-IDs oberhalb
des bestehenden Katalogbereichs. `ShowContextMenu` baut eine temporäre
`Kommando -> Fahrstraßen-ID`-Zuordnung und führt vor Ausführung genau das
Route-Selektionsobjekt aus. Das Menü wird nur am ermittelten Startelement ergänzt.

**Rationale**: Die globale elementtypbezogene `ExecuteCommand`-Logik bleibt
unverändert. Routenauswahl ist fenster- und zustandsbezogen, nicht Teil des
Elementmodells.

**Alternatives considered**: Dynamische Einträge in `LupeElement::GetMenuItemList`
speichern: verworfen, weil das Element keine Kenntnis von Projektwahl,
Alternativen oder Standardkonflikt haben soll.

## R12 – Verifikation

**Decision**: Reine Controller-/Adaptertests werden von Win32-Integration,
Persistenzroundtrips und Feature-018-Geometrie getrennt. Die echte farbliche und
Menüsichtprüfung bleibt als manuelle Windows-Abnahme dokumentiert. MariaDB ohne
verfügbare Testinstanz bleibt eine getrennte manuelle Rundtrip-Abnahme.

**Rationale**: Fehler lassen sich so eindeutig dem Fachzustand, der
Persistenzmigration oder der Darstellung zuordnen; nicht ausgeführte externe
Prüfungen werden nicht als bestanden dargestellt.
