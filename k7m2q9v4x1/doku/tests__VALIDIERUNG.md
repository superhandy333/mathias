# Abdeckung der Datenvalidierung

Abgleich vom 28. Oktober 2026 zwischen
[rules_isvalid_estwdata.md](../.agents/rules_isvalid_estwdata.md), der dort
referenzierten Zuordnungstabelle in
[datenstrukturen.md](../.agents/datenstrukturen.md#zulässige-zuordnungen-zu-elementtypen)
und [validate_tests.cpp](validate_tests.cpp) (CTest: `estw_data_validation`).

## Vorhandene und ergänzte Prüfungen

| Regelbereich | Bisher | Ergänzung |
| --- | --- | --- |
| Rückgabewert und Fehlerkonvention | Einzelne Programmfall-/Zuordnungsfehler | Leerer und vollständiger gültiger Bestand; Rückgabewert passend zum Fehlerzähler; Fehler statt Warnungen; Typ und ID in jeder erzeugten Meldung; mehrere gleichzeitige Fehler |
| IDs aller sechs Tabellen | Nur indirekte Prüfungen | Null-ID und doppelte ID pro Tabelle |
| Bezeichnung und Beschreibung | Nicht systematisch | Für alle fünf Datensatzarten mit Textfeldern: leer, Leerzeichen, Tabulator, Zeilenumbruch, gemischte Whitespaces, normaler Text, Text mit Rand-Whitespace, Umlaute und mehrzeiliger Text |
| Eindeutige Katalognamen und Projektnamen | Nicht systematisch | Doppelte Bezeichnung für Projekte, Elementtypen und Fahrstrassenelementtypen |
| Referenzen | Fehlende Element-/Typreferenz bei Spezialregeln | Jede dokumentierte Fremdschlüsselbeziehung mit `0` und nicht vorhandener ID; abweichende Projektzugehörigkeit; keine Struktur-/Sollstellungsfolgefehler bei nicht auflösbaren Elementen oder Elementtypen |
| Rotation, UnterElementArt, Fahrstrassentyp | Nicht systematisch | Alle zulässigen Werte, benachbarte unzulässige Werte und Extremwerte von `int` |
| Elementname und Rasterposition | Nicht systematisch | Konflikte und erlaubte Unterschiede in jedem Bestandteil der zusammengesetzten Schlüssel; gleiche Namen und Positionen in verschiedenen Projekten |
| Fahrstrassenname | Nicht systematisch | Gleicher Name im selben Projekt auch bei anderem Fahrstrassentyp unzulässig; Wiederverwendung in anderem Projekt zulässig |
| Neun Programmfälle und Weichensperren | Alle sechs bekannten Typen, Sperrenkombinationen, Referenzfehler | Jeder Programmfall am Prellbock und an einem weiteren vorhandenen Katalogtyp |
| Doppelte Fahrstrassenelemente | Gleiche/andere Rolle, Wiederverwendung in anderer Fahrstrasse, fehlende Referenzen, Überführung der Arbeitsdaten | Flache Tabelle bleibt bei vorhandenen verschachtelten Arbeits-/Anzeigekopien maßgeblich |
| Sollstellung | Signalrollen und Unterwegssignale | Gleis, Weiche, Signal, Blindziel und Auflöseelement als Fahrweg/Transport; Signale zusätzlich als Start/Ziel; Werte von -4 bis 17 und beide `int`-Extremwerte; keine Folgefehler bei fehlender Element-/Typreferenz |
| Pflichtrollen beider Fahrstrassentypen | Nur gültige Ausgangsdaten | Start, Ziel und Auflösung jeweils mit 0, 1 und 2 Zuordnungen; vollständig leere und zusätzlich angelegte leere Fahrstrassen |
| Zulässige Rolle/Elementtyp-Kombinationen | Nicht systematisch | Beide Fahrstrassentypen × acht Rollen × sieben Elementtypen (fünf fachliche Typen, Test, weiterer Katalogtyp); Erwartungstabelle aus der Dokumentation |
| Optionale Rollen | Nicht systematisch | 0, 1, 2 und 3 Fahrwegelemente; für Zugstrassen außerdem Flanke, Vorweg, Unterwegs und Transport; höchstens ein Vorwegelement |
| Elementvalidierung | Programmfallmatrix | Ungültige Fahrstrassen werden ausgeblendet; Elementfehler bleiben erhalten |

Die neuen Datenfälle werden auch nach einem Fehlschlag weiter ausgewertet.
Die bestehenden drei Regressionsgruppen bleiben erhalten und werden jeweils
unabhängig ausgeführt. Die Ausgabe benennt bei Fehlschlägen den konkreten
Datenfall und die tatsächlich erzeugten Diagnosen.

## Beim Quellcodeabgleich gefundene Implementierungslücken

`validate.cpp` prüft die Elementtypen für Start, Ziel, Auflösung, Flanke,
Vorweg und Unterwegs. Für **Fahrwegelemente** und
**Flankenschutztransportelemente** fehlt dagegen die dokumentierte
Beschränkung auf Gleis, Weiche, Signal, Blindziel und Auflöseelement.

Die neue Rollenmatrix erwartet deshalb die Ablehnung von `ElementTypId=99`
und dem zusätzlich angelegten Katalogtyp `123`:

- Rangierstrasse: Rolle 1 (Fahrweg).
- Zugstrasse: Rolle 1 (Fahrweg) und Rolle 8 (Transport).

Das sind sechs Datenfälle, die nach dem aktuellen Implementierungsstand
voraussichtlich fehlschlagen. Sie sind reguläre Tests der Spezifikation und
werden nicht als erwarteter Erfolg oder übersprungener Test behandelt.
Die Validierungsimplementierung wurde bei dieser Testergänzung nicht geändert.

Zusätzlich erwartet `checkSollStellungValidation` in
`tests/fahrstrassen_tests.cpp` bisher ausdrücklich die Zulassung eines
Testelements als Fahrwegelement. Diese bestehende Erwartung widerspricht der
aktuellen Zuordnungstabelle; sie wurde außerhalb des hier bearbeiteten
Validierungstests nicht verändert.

## Prüfstand

Kein Build und keine Ausführung der geänderten C++-Tests gemäß Projektvorgabe.
Die Abdeckung beschreibt Testfälle im Quellcode, keine gemessene Code-Coverage.
Die unveränderte Laufzeitmechanik der Fahrstrassen und Persistenz/UI sind nicht
Gegenstand dieses Validierungstests.
