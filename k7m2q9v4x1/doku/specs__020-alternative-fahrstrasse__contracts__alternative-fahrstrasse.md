# UI- und Zustandsvertrag: Alternative Fahrstraße

Bezug: [Spezifikation](../spec.md), [Datenmodell](../data-model.md), [Recherche](../research.md).

## Grenzen

Projektinterner Vertrag zwischen vorhandener Auswahl, dynamischem Signal-Kontextmenü, Vorschau und Verarbeiten. Keine neue Netzwerk-, MQTT- oder öffentliche LupeForm-Schnittstelle. K1/M100 und BB/SB bleiben unverändert.

## Vorwahl und Abgleich

1. Neue vollständige Auswahl verwendet den bestehenden Erstwahlresolver: ein Treffer, sonst genau ein Standard, sonst erster Datensatz; mehrere Standards sperren.
2. Für dasselbe ungeordnete Endpunktpaar mit gültiger aktueller Route wird diese ID erhalten. Kandidaten werden nötigenfalls geprüft, aber keine neue Standard-/Erstwahl vorgenommen.
3. Wird genau diese ID für dasselbe Paar ungültig, liefert der interne Abgleich `nullopt`, auch wenn sämtliche Kandidaten entfallen sind. `Empty` gilt ausschließlich für eine neue vollständige Auswahl ohne Treffer. Der Aufrufer hebt die Auswahl auf; ein Rückfall auf den Erstwahlresolver ist verboten.
4. Ein Standardkonflikt bleibt ein gesperrter regulärer Zustand. Die vollständige Fallpriorität aus dem [Datenmodell](../data-model.md#abgleichergebnis) ist verbindlich. Neue oder unvollständige Paare folgen den bestehenden Regeln.
5. Menüende, `synchronizeSimulationSelection`, leere Markierungsänderungen und der Einstieg in Verarbeiten verwenden diese Semantik gemeinsam. Kein Aufrufer darf eine bereits gültige Wahl eigenständig ersetzen.

## Kontextmenü

Die zusätzliche Gruppe erscheint ausschließlich im Simulationsmodus am fachlichen Startsignal einer konkreten Auswahl mit mindestens zwei Kandidaten. Sie ist durch eine Trennlinie von den regulären Befehlen getrennt und unabhängig vom Schalter `Simulationsbefehle`.

Pro Kandidat in bestehender Reihenfolge:

| Eigenschaft | Vertrag |
| --- | --- |
| Text | Vollständige bestehende Bezeichnung, bei Standard zusätzlich ` (Standard)`. |
| Häkchen | Genau dann gesetzt, wenn Kandidaten-ID gleich aktueller Route-ID. |
| Befehl | Kurzlebige Popup-Command-ID wird zur konkreten Route-ID aufgelöst. |
| Lebensdauer | Zuordnung wird beim Öffnen neu erzeugt und nach Schließen verworfen. |

Die Route-ID, nicht Text oder Listenindex, entscheidet die Verarbeitung. Eine Menüauswahl übernimmt nur einen Kandidaten der aktuellen Auswahl; eine ungültige Zuordnung darf keine andere Route auslösen. Abbruch des Popups ohne Befehl ist wirkungsgleich zur unveränderten Auswahl.

## Alternative übernehmen und darstellen

Auswahl von B ersetzt A ohne Endpunktabwahl. Nach erfolgreicher Anwendung gehören aktuelle ID, Start-/Zielrollen, Häkchen, Vorschauband und beide Rahmenfarben vollständig zu B. Konturen nur von A werden entfernt; gemeinsame Elemente erhalten ihre neuen Strangauswahlen. Kein Mischzustand aus alter Farbe und neuem Weg bleibt sichtbar.

Die vorhandene transaktionale Vorschauvalidierung wird wiederverwendet: Eine fehlerhafte neue Zuordnung darf keine teilweise neue Vorschau als erfolgreich gewählte B ausweisen. Bestehende Fehler- und Clear-Pfade bleiben maßgeblich; Fehler sind kein Anlass, eine andere Fahrstraße einzuschalten. Kein eigener neuer Wiederherstellungsablauf in diesem Feature.

Bei unverändert gültiger Route kann der Abgleich ohne erneute Zeichenzustandsanwendung enden. Bei tatsächlichem Wechsel wird der bestehende vollständige Vorschau-/Cache-/Farbpfad angewendet. Zug bleibt grün, Rangier blau; die aktuelle tatsächliche Weichenlage beeinflusst die projektierte Vorschau nicht.

## Verarbeiten

- Eingang: vollständig gültige Auswahl und konkrete aktuelle ID nach erhaltendem Abgleich.
- Aufruf: vorhandene ID-Überladung `Estw::requestFahrstrasseWithResult(routeId)`.
- Keine Verwendung der Endpunkt-Überladung zur Neuauswahl, keine Vorabzulassung und keine Ersatzroute bei Ablehnung.
- Bestehende Struktur-/Zulassungsprüfung und typabhängiger Einschaltablauf laufen unverändert genau für diese ID.
- Bezeichnung und gegebenenfalls Ablehnungsdiagnose erscheinen über den bestehenden Commandline-Pfad.
- Nach positiver und negativer Bearbeitung wird der bestehende gemeinsame Clear-Pfad ausgeführt. Er entfernt die Auswahloberfläche, nicht den Betriebszustand einer erfolgreich angeforderten Route.

## Aufheben und Lebensdauer

Endpunktabwahl entfernt konkrete Route, Vorschau und dynamische Menügruppe, deaktiviert Verarbeiten und lässt höchstens den verbleibenden weißen Rahmen bestehen. Abbrechen, bestätigter Reset, Schließen und Projekt-/Moduswechsel entfernen den gesamten temporären Zustand. Tatsächliche Markierungsübergänge verwenden unverändert M100. Ein abgelehnter Resetdialog verändert nichts.

Ein erneutes vollständiges Auswählen nach Clear beginnt wieder mit der regulären Vorwahl; die vorherige Alternative ist keine gespeicherte Präferenz. Allgemeine Editor-Markierungen bleiben unabhängig.

## Konformitätsnachweise

- Reine Zustandstests: gleiche/neue Paare, Standard/ohne Standard, ungültige konkrete ID mit verbleibenden Kandidaten und ohne jeden Kandidaten, Konflikt und idempotente Ereignisse.
- Integration: Auswahl → Alternative → echter Auswahlabgleich → Verarbeiten; nachweisen, welche reale ESTW-Fahrstraße eingeschaltet oder abgewiesen wurde.
- Null Zulassungsversuche vor Verarbeiten: ergänzend zum Betriebswertvergleich einen dokumentierten transitiven Produktionspfadnachweis gemäß [Prüfanleitung](../quickstart.md#nachweis-ohne-vorabzulassung) erbringen. Eine negativ endende Prüfung kann Betriebswerte unverändert lassen.
- Manuell: tatsächlicher Popupauswahlpfad, erneutes Öffnen, Häkchen, Typfarben, Wegreste und SB-Sichtstellungen.

Ausführbare Prüfschritte und die Trennung von Agentenprüfungen und Sichtabnahme stehen in der [Prüfanleitung](../quickstart.md).
