# Datenmodell: Simulationsbefehle sichtbar steuern

Bezug: [spec.md](spec.md), [research.md](research.md), [UI-Vertrag](contracts/simulation-command-visibility.md). Keine Persistenz- oder Projektmodelländerung außerhalb der vorhandenen View-Optionen.

## Sichtoption Simulationsbefehle

| Feld | Typ / Wert | Regel |
| --- | --- | --- |
| `enabled` | bool | Standard `false`; `true` zeigt zulässige SB-Einträge. |
| `projectId` | int | ID des aktiven Projekts; bestimmt den KVS-Präfix. |
| `storageKey` | string | `estw3_lupe_project_<projectId>_simulation_commands_visible`. |
| `menuId` | stabiler interner Name | Gehört zum bestehenden `Ansicht`-Menü. |

Die Option wird wie vorhandene View-Optionen als KVS-Wert `true`/`false` gespeichert.

## Kontextmenübefehl

Bestehender Menüwert, ergänzt um fachliche Qualifikation.

| Feld | Typ | Regel |
| --- | --- | --- |
| `Caption` | string | Bestehende sichtbare Beschriftung, unverändert. |
| `CommandID` | int | Bestehende Ausführungskennung; unverändert. |
| `qualification` | BB/SB | Default BB; nur verbindliche Katalog-SB erhalten SB. |
| `visible` | abgeleitet | BB immer sichtbar nach Bestandsbedingungen; SB nur bei `enabled=true`. |

CommandIDs sind nicht global eindeutig: ID 13 ist bei Weiche `Besetzt`/SB und bei Signal `HSV -3 Kennlicht`/SB; weitere gleiche IDs bei unterschiedlichen Elementtypen werden nicht zur Klassifikation verwendet. Die Qualifikation wird am Menüelement selbst gesetzt.

## Verbindliche SB-Menge

| Elementtyp | CommandID | Caption |
| --- | --- | --- |
| Alle Elemente | 9 | Reset |
| Weiche | 13 | Besetzt |
| Weiche | 14 | Vs++ |
| Weiche | 15 | Vs-- |
| Weiche | 16 | Auffahren |
| Weiche | 17 | BEAB None |
| Weiche | 18 | BEAB Rangier |
| Weiche | 19 | BEAB Zug |
| Weiche | 20 | BEAC None |
| Weiche | 21 | BEAC Rangier |
| Weiche | 22 | BEAC Zug |
| Signal | 13 | HSV -3 Kennlicht |
| Signal | 14 | HSV -2 freies RS |
| Signal | 15 | HSV -1 RS mit Fahrstr |
| Signal | 16 | HSV 0 |
| Signal | 17 | HSV 100 |
| Signal | 21 | BEAA None |
| Signal | 22 | BEAA Rangier |
| Signal | 23 | BEAA Zug |
| Signal | 24 | BEAB None |
| Signal | 25 | BEAB Rangier |
| Signal | 26 | BEAB Zug |
| Signal | 27 | BEAF |
| Signal | 28 | FUEM None |
| Signal | 29 | FUEM Rangier |
| Signal | 30 | FUEM Zug_B |
| Signal | 31 | FUEM Zug_R |
| Signal | 32 | ZIF None |
| Signal | 33 | ZIF Rangier |
| Signal | 34 | ZIF Zug |
| Blindziel | 14 | ZIF None |
| Blindziel | 15 | ZIF Rangier |
| Blindziel | 16 | ZIF Zug |
| Auflöseelement | 14 | AUF true |
| Auflöseelement | 15 | AUF false |

## Filterergebnis

Abgeleitete Liste für ein konkretes Pop-up:

| Zustand | Ergebnis |
| --- | --- |
| Option false | alle BB-Einträge; alle SB-Einträge entfernt |
| Option true | alle BB- und für den Elementtyp vorhandenen SB-Einträge in Bestandsreihenfolge |

Trennlinien sind keine SB-Einträge. Nach dem Filter werden führende, doppelte und abschließende Separatoren normalisiert, damit kein leeres Menüsegment entsteht.

## Lebenszyklus

1. Menü `Ansicht` erzeugt die Option mit deaktiviertem Initialwert.
2. Beim Laden der projektbezogenen View-Optionen wird der gespeicherte Wert gelesen; fehlt er, gilt `false`.
3. Beim Erzeugen eines Kontextmenüs wird die Elementmenüliste nach `qualification` gefiltert.
4. Beim Umschalten wird der Menüanhakstatus sofort aktualisiert und gespeichert.
5. Beim Schließen wird der aktuelle Wert mit den übrigen View-Optionen gespeichert.
6. Nächstes Öffnen desselben Projekts stellt ihn wieder her.

## Nicht Bestandteile

- keine Änderung an Kontextmenü-`CommandID` oder Ausführung,
- keine Änderung an `EstwElement`-/Signal-/Weichenzuständen,
- kein globaler statt projektbezogener KVS-Wert,
- keine automatische SB-Erkennung über Caption oder Befehlseffekt.
