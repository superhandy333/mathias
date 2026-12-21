# estw3 – Projektdokumentation

Die Dokumentation enthält die fachlichen Vorgaben für estw3 sowie die
Beschreibungen der Bedienung, Fahrstraßenlogik und Datenhaltung.
Unterstützte Datenquellen sind lokale CSV-Dateien, MariaDB und mrdb.

## Spec-Kit-Feature: Belegungszustand K10/M112

- [Spezifikation: Belegung aller Elemente setzen und tatsächliche Änderungen melden](../specs/011-besetzt-k10-m112/spec.md)
- [Implementierungsplan und Constitution-Prüfung](../specs/011-besetzt-k10-m112/plan.md)
- [Aufgabenliste mit Story-Abhängigkeiten und Anforderungszuordnung](../specs/011-besetzt-k10-m112/tasks.md)
- [Technische Untersuchung der Belegungs- und MQTT-Pfade](../specs/011-besetzt-k10-m112/research.md)
- [Datenmodell und Zustandsübergänge](../specs/011-besetzt-k10-m112/data-model.md)
- [MQTT-Vertrag für K10/M112](../specs/011-besetzt-k10-m112/contracts/mqtt-k10-m112.md)
- [Prüfanleitung mit bestandenem Build, sieben bestandenen CTests und offener manueller Abnahme](../specs/011-besetzt-k10-m112/quickstart.md)
- [Qualitätscheckliste der Spezifikation](../specs/011-besetzt-k10-m112/checklists/requirements.md)
- [Fachlicher Telegrammvertrag für K10 und M112](telegramme.md#belegungszustand-k10-und-m112)

Stand 2026-12-14: K10 und M112 sind implementiert und automatisiert geprüft.
M112 umfasst auch interne Frei-/Besetztänderungen, lokale Bedienung und Reset.
Der separate Anwendungsbuild und sieben CTests sind bestanden. Die externe/UI-Abnahme
bleibt offen; siehe [Prüfstand](../specs/011-besetzt-k10-m112/quickstart.md#abschließender-prüfstand-2026-12-14).

## Spec-Kit-Feature: MQTT-Kommandos fachlich ablehnen

- [Spezifikation: PUBACK und M999 bei unbekannter Element-ID](../specs/010-mqtt-fachablehnung/spec.md)
- [Implementierungsplan und Constitution-Prüfung](../specs/010-mqtt-fachablehnung/plan.md)
- [Aufgabenliste mit Story-Abhängigkeiten und Anforderungszuordnung](../specs/010-mqtt-fachablehnung/tasks.md)
- [Technische Untersuchung und Entwurfsentscheidungen](../specs/010-mqtt-fachablehnung/research.md)
- [Datenmodell, Queue und Sitzungsgrenzen](../specs/010-mqtt-fachablehnung/data-model.md)
- [MQTT-Vertrag für M999](../specs/010-mqtt-fachablehnung/contracts/mqtt-m999.md)
- [Prüfanleitung, erfolgreicher separater Build und zwei bestandene CTests; externe Abnahme offen](../specs/010-mqtt-fachablehnung/quickstart.md)
- [Qualitätscheckliste der Spezifikation](../specs/010-mqtt-fachablehnung/checklists/requirements.md)

Stand 2026-12-13: Feature 010 ist implementiert und automatisiert geprüft.
Die Originalquellen bleiben unverändert; M999 ergänzt sie gemäß der geklärten
Feature-Spezifikation. Die externe Panel-/UI-Abnahme bleibt offen.

## Spec-Kit-Feature: Fahrwegvorschau im Simulationsmodus

- [Spezifikation 018: Vorschauzustand, Stränge, Zeichenalgorithmus und Abnahmekriterien](../specs/018-fahrwegvorschau/spec.md)
- [Qualitätscheckliste der geklärten Spezifikation](../specs/018-fahrwegvorschau/checklists/requirements.md)
- [Implementierungsplan mit Constitution-Prüfung](../specs/018-fahrwegvorschau/plan.md)
- [Aufgabenliste mit Story-Abhängigkeiten und Feld-/Anforderungszuordnung](../specs/018-fahrwegvorschau/tasks.md)
- [Rechercheentscheidungen](../specs/018-fahrwegvorschau/research.md)
- [Technischer Entwurfsbericht: Geometrie, Zeichenreihenfolge und Lifecycle](FAHRWEGVORSCHAU_ENTWURF.md)
- [Flüchtiges Datenmodell](../specs/018-fahrwegvorschau/data-model.md)
- [Eingabe- und Darstellungsvertrag](../specs/018-fahrwegvorschau/contracts/fahrwegvorschau.md)
- [Prüfanleitung mit ausgeführten Builds, CTests und gesonderter Sichtabnahme](../specs/018-fahrwegvorschau/quickstart.md)
Die Analyseempfehlungen A1/A2 sind übernommen: gespeicherte Anschlussreferenz
bei Deaktivierung und getrennte nominale Breiten-/Rasterspalt-/Sichtprüfung.

Stand 2026-12-21: implementiert. Weichen ausschließlich A+B
oder A+C; Gleis, Blindziel und Auflöseelement mit ganzem Verlauf, Prellbock mit
offenen Enden am Querstrich. Explizit vorgegebene Nachbaranschlüsse werden auch
an schrägen Übergängen durchgehend verbunden. Keine verbindliche Vorschaufarbe,
projektinterne Eingabe ohne neuen Bedienauslöser. Controller, Geometrie, Renderer,
Lebenszyklus und Galerie sind umgesetzt. Tatsächliche automatisierte Prüfergebnisse
und der gesonderte Stand der Sichtabnahme stehen in der Prüfanleitung; die
[Aufgabenliste](../specs/018-fahrwegvorschau/tasks.md) führt offene Abnahmen weiter.

## Spec-Kit-Feature: Fahrstraßenauswahl und Alternativvorschau

- [Spezifikation 019: konkrete Fahrstraßenauswahl, Alternativen, Standardkennzeichnung und Verarbeitung](../specs/019-fahrstrassenauswahl-vorschau/spec.md)
- [Qualitätscheckliste der Spezifikation](../specs/019-fahrstrassenauswahl-vorschau/checklists/requirements.md)

Stand 2026-12-21: Feature 019 ist fachlich spezifiziert und bereit zur Planung.
Es verwendet die Vorschaugeometrie von Feature 018, ergänzt die konkrete
Auswahl einer Fahrstraße, bestimmt Standard und Alternativen deterministisch und
legt Grün für Zug- sowie Blau für Rangierstraßen fest. Die dauerhafte
Standardkennzeichnung umfasst den Fahrstraßeneditor sowie Local CSV, MariaDB und
mrdb; Auswahl und Vorschau bleiben flüchtig und werden nach Verarbeitung sowie bei
Modus- oder Projektwechsel vollständig zurückgesetzt.

Stand 2026-12-21: Controller, Vorschauadapter, Alternativmenü, Editorsteuerung,
Persistenz für Local CSV/MariaDB/mrdb, ID-basierte Verarbeitung und gemeinsames
Rücksetzen sind implementiert. Builds und automatisierte Prüfstände stehen in der
[Prüfanleitung](../specs/019-fahrstrassenauswahl-vorschau/quickstart.md); reale
MariaDB- und vollständige optische Abnahme bleiben separat auszuweisen.

## Spec-Kit-Feature: Alternative Fahrstraße auswählen

- [Spezifikation 020: Alternativwahl am Startsignal, Vorschauwechsel und Verarbeitung der letzten Wahl](../specs/020-alternative-fahrstrasse/spec.md)
- [Qualitätscheckliste](../specs/020-alternative-fahrstrasse/checklists/requirements.md)

- [Implementierungsplan mit Constitution-Prüfung](../specs/020-alternative-fahrstrasse/plan.md)
- [Aufgabenliste mit Story-Abhängigkeiten und Anforderungs-/Feldzuordnung](../specs/020-alternative-fahrstrasse/tasks.md)
- [Recherche und technische Entscheidungen](../specs/020-alternative-fahrstrasse/research.md)
- [Flüchtiges Datenmodell und Zustandsübergänge](../specs/020-alternative-fahrstrasse/data-model.md)
- [UI- und Zustandsvertrag](../specs/020-alternative-fahrstrasse/contracts/alternative-fahrstrasse.md)
- [Prüfanleitung für spätere Builds, Laufzeitregressionen und manuelle Sichtabnahme](../specs/020-alternative-fahrstrasse/quickstart.md)

Stand 2026-12-21: implementiert und automatisiert verifiziert. Der erhaltende
Auswahlabgleich, Produktionsverarbeitung, Vorschau, Lebenszyklus und K1/M100 sind
abgesichert; acht fokussierte CTests und der Anwendungsbuild bestehen.
Das Feature präzisiert die bestehende Alternativwahl aus Feature 019, insbesondere
den Erhalt der manuellen Wahl über Menüende und Verarbeitung hinweg. Zug bleibt
grün, Rangier blau. Geplant sind ein zentraler erhaltender Auswahlabgleich und
Regressionen mit echter LupeForm, die die tatsächlich angeforderte Route prüfen.
Die rein manuelle Popup-/Sichtabnahme bleibt offen. Detaillierte Ergebnisse und
Prüfgrenzen stehen in der
[Prüfanleitung](../specs/020-alternative-fahrstrasse/quickstart.md).
Die Analyseempfehlungen U1/E1 sind übernommen: eindeutige Rückgabefälle bei
entfallener konkreter Wahl und zusätzlicher Produktionspfadnachweis gegen
Vorabzulassung neben den Betriebswerttests.

## Überblick und Bedienung

- [Fachlicher Überblick](estw.md)
- [Hauptfenster](mainform.md)
- [Bedienung der Lupe](lupeform.md)
- [Element-Kontextmenüs: Menükatalog mit verbindlicher BB/SB-Qualifikation](kontextmenues.md#menükatalog)
- [Feature 014: Spezifikation des Menükatalogs](../specs/014-element-kontextmenues/spec.md)
- [Feature 014: Qualitätscheckliste](../specs/014-element-kontextmenues/checklists/requirements.md)
- [Position der Signal- und Blindzielnamen](lupeform.md#position-der-namensbeschriftungen)
- [Lupenausschnitte je Projekt](LUPENAUSSCHNITTE.md)
- [Datensatzdetails und Projektbearbeitung](DETAILBEARBEITUNG.md)
- [Editmodus](editmodus.md)
- [Fahrstraßeneditor](fahrstrasseneditmodus.md)

## Fahrstraßen und Stellwerkselemente

- [Allgemeine Fahrstraßenlogik](fahrstrasse.md)
- [Rangierstraßen](rangierstrasse.md)
- [Zugstraßen](zugstrasse.md)
- [Signale](signale.md)
- [HL-Signalbilder](signalbilder-hl.md)
- [Weichen](weiche.md)
- [Verschluss- und Umstellmelder](weiche.md#verschluss-und-umstellmelder)

## Daten und Anbindungen

- [Datenstrukturen](datenstrukturen.md)
- [Validierungsregeln](rules_isvalid_estwdata.md)
- [Lademechanismus](lademechanismus_daten.md)
- [mrdb als Datenquelle](MRDB.md)
- [MariaDB-Verbindungen: Auswahl, Verwaltung und Detailfenster](MARIADB_VERBINDUNGEN.md)
- [Feature 012: zentrale MariaDB-Verbindungsdaten in BigTable](../specs/012-mariadb-bigtable/spec.md)
- [MQTT-Ausgabe an SignalPanel](MQTT.md)
- [Maßgebliches Telegrammformat für den MQTT-Versand](telegramme.md)

## Implementierungs- und Untersuchungsberichte

Die Berichte beschreiben den jeweils angegebenen Prüfstand. Für die aktuellen
fachlichen Vorgaben gelten die oben verlinkten Spezifikationen.

- [Rangierstraßen: Implementierung](RANGIERSTRASSEN_IMPLEMENTIERUNG.md)
- [Zugstraßen: erster Untersuchungsbericht](zugstrasse_bericht.md)
- [Zugstraßen: Machbarkeitsanalyse](zugstrasse_bericht2.md)
- [Mehrere MariaDB-Verbindungen: Analyse](MARIADB_VERBINDUNGEN_ANALYSE.md)
- [Übernahme von Xrail-Projekten: Analyse](XRAIL_IMPORT_ANALYSE.md)

## Entwicklungsaufträge

- [Sammlung bisheriger Prompts](prompts.md)

## Spec-Kit-Entwurf: Telegrammformat ablösen

Die folgenden Feature-Artefakte konkretisieren die Umsetzung; maßgebliche
fachliche Quelle bleibt [telegramme.md](telegramme.md).

- [Feature-Spezifikation und Klärung](../specs/002-telegrammformat-abloesen/spec.md)
- [Implementierungsplan](../specs/002-telegrammformat-abloesen/plan.md)
- [Aufgabenliste](../specs/002-telegrammformat-abloesen/tasks.md)
- [Technische Untersuchung und Entwurfsentscheidungen](../specs/002-telegrammformat-abloesen/research.md)
- [Datenmodell des Versandentwurfs](../specs/002-telegrammformat-abloesen/data-model.md)
- [MQTT-Schnittstellenvertrag](../specs/002-telegrammformat-abloesen/contracts/mqtt-signaltelegramme.md)
- [Prüfanleitung](../specs/002-telegrammformat-abloesen/quickstart.md)
- [Qualitätscheckliste der Spezifikation](../specs/002-telegrammformat-abloesen/checklists/requirements.md)

## Spec-Kit-Feature: Elementmarkierungen per MQTT

- [Spezifikation: Action 1 als Kommando, Action 2 als Meldung](../specs/003-element-markierungen/spec.md)
- [Implementierungsplan für Elementmarkierungen](../specs/003-element-markierungen/plan.md)
- [Technische Untersuchung und Entscheidungen](../specs/003-element-markierungen/research.md)
- [Datenmodell für Empfang und Markierung](../specs/003-element-markierungen/data-model.md)
- [MQTT-Vertrag für Kommandos und Meldungen](../specs/003-element-markierungen/contracts/mqtt-markierungen.md)
- [Prüfanleitung für Elementmarkierungen](../specs/003-element-markierungen/quickstart.md)
- [Qualitätscheckliste und geklärte Entscheidungen](../specs/003-element-markierungen/checklists/requirements.md)

## Spec-Kit-Feature: Fahrstraßenauswahlmarkierung

- [Spezifikation: K1/M100 als gemeinsame Fahrstraßenauswahl](../specs/013-fahrstrassenauswahl-markierung/spec.md)
- [Implementierungsplan](../specs/013-fahrstrassenauswahl-markierung/plan.md)
- [Aufgabenliste](../specs/013-fahrstrassenauswahl-markierung/tasks.md)
- [Technische Untersuchung](../specs/013-fahrstrassenauswahl-markierung/research.md)
- [Datenmodell](../specs/013-fahrstrassenauswahl-markierung/data-model.md)
- [MQTT-Vertrag für K1/M100](../specs/013-fahrstrassenauswahl-markierung/contracts/mqtt-k1-m100.md)
- [Prüfanleitung](../specs/013-fahrstrassenauswahl-markierung/quickstart.md)

## Spec-Kit-Feature: Auswahlrahmen-Geometrie

- [Spezifikation: enger Signal-/Blindziel-Auswahlrahmen](../specs/015-auswahlrahmen-geometrie/spec.md)
- [Implementierungsplan](../specs/015-auswahlrahmen-geometrie/plan.md)
- [Aufgabenliste](../specs/015-auswahlrahmen-geometrie/tasks.md)
- [Technische Untersuchung](../specs/015-auswahlrahmen-geometrie/research.md)
- [Datenmodell](../specs/015-auswahlrahmen-geometrie/data-model.md)
- [Darstellungsvertrag](../specs/015-auswahlrahmen-geometrie/contracts/selection-frame-geometry.md)
- [Prüfanleitung](../specs/015-auswahlrahmen-geometrie/quickstart.md)

## Spec-Kit-Feature: Fahrstraßentyp anzeigen

- [Spezifikation](../specs/016-fahrstrassentyp-anzeigen/spec.md)
- [Implementierungsplan](../specs/016-fahrstrassentyp-anzeigen/plan.md)
- [Aufgabenliste](../specs/016-fahrstrassentyp-anzeigen/tasks.md)
- [Technische Untersuchung](../specs/016-fahrstrassentyp-anzeigen/research.md)
- [Datenmodell](../specs/016-fahrstrassentyp-anzeigen/data-model.md)
- [UI-Vertrag](../specs/016-fahrstrassentyp-anzeigen/contracts/route-list-row.md)
- [Prüfanleitung](../specs/016-fahrstrassentyp-anzeigen/quickstart.md)

## Spec-Kit-Feature: Sichtbarkeit von Simulationsbefehlen

Stand 2026-12-21: Die aktualisierte BB/SB-Tabelle des
[Menükatalogs](kontextmenues.md#menükatalog) ist in Feature 017 übernommen.
Sie enthält 35 explizite SB-Einträge einschließlich der neu qualifizierten
Signal-, Blindziel- und Auflösebefehle. Mit Haken erscheinen BB und SB,
ohne Haken ausschließlich BB; bestehende Elementtypbedingungen bleiben erhalten.

- [Spezifikation](../specs/017-simulationsbefehle-option/spec.md)
- [Implementierungsplan](../specs/017-simulationsbefehle-option/plan.md)
- [Aufgabenliste](../specs/017-simulationsbefehle-option/tasks.md)
- [Technische Untersuchung](../specs/017-simulationsbefehle-option/research.md)
- [Datenmodell](../specs/017-simulationsbefehle-option/data-model.md)
- [UI-Vertrag](../specs/017-simulationsbefehle-option/contracts/simulation-command-visibility.md)
- [Prüfanleitung](../specs/017-simulationsbefehle-option/quickstart.md)

## Spec-Kit-Feature: Weichenstellung mit Action 6 melden

- [Spezifikation für tatsächliche Stellungsänderungen einschließlich Prüfung der vorhandenen Methode getStellung()](../specs/004-weichenstellung-melden/spec.md)
- [Implementierungsplan für Weichenstellungsmeldungen](../specs/004-weichenstellung-melden/plan.md)
- [Aufgabenliste mit Abhängigkeiten und Anforderungszuordnung](../specs/004-weichenstellung-melden/tasks.md)
- [Entwurfsentscheidungen, Änderungspfade und gemeinsam testbarer Versandadapter](../specs/004-weichenstellung-melden/research.md)
- [Datenmodell und Zustandsübergänge](../specs/004-weichenstellung-melden/data-model.md)
- [MQTT-Vertrag für Action 6](../specs/004-weichenstellung-melden/contracts/mqtt-weichenstellung.md)
- [Prüfanleitung, erfolgreicher Build und vier bestandene Laufzeittests; manuelle Abnahme offen](../specs/004-weichenstellung-melden/quickstart.md)
- [Qualitätscheckliste der Spezifikation](../specs/004-weichenstellung-melden/checklists/requirements.md)

Maßgebliche Originalquellen sind [Weichen](weiche.md#stellung) und
[Telegramme](telegramme.md#aktionen); die neue Spezifikation konkretisiert den
Änderungsversand und seine Grenzen.

## Spec-Kit-Feature: Weichenkommando K2 und Meldung M101

- [Spezifikation für K2-Umstellparameter, anonyme Empfangsfreigabe und M101](../specs/005-weichen-k2-empfangen/spec.md)
- [Implementierungsplan für K2 und M101](../specs/005-weichen-k2-empfangen/plan.md)
- [Aufgabenliste mit Story- und BEST-Zuordnung](../specs/005-weichen-k2-empfangen/tasks.md)
- [Technische Untersuchung und Entwurfsentscheidungen](../specs/005-weichen-k2-empfangen/research.md)
- [Datenmodell und Zustandsübergänge](../specs/005-weichen-k2-empfangen/data-model.md)
- [MQTT-Vertrag für K2 und M101](../specs/005-weichen-k2-empfangen/contracts/mqtt-weichenkommandos.md)
- [Prüfanleitung und nachzutragender Prüfstand](../specs/005-weichen-k2-empfangen/quickstart.md)
- [Qualitätscheckliste der Spezifikation](../specs/005-weichen-k2-empfangen/checklists/requirements.md)

## Spec-Kit-Feature: K3/K4 und Meldung M102

- [Spezifikation für K3/AUFF, K4/AWU und M102](../specs/006-weichen-k3-auffahren/spec.md)
- [Implementierungsplan](../specs/006-weichen-k3-auffahren/plan.md)
- [Aufgabenliste mit Story- und BEST-Zuordnung](../specs/006-weichen-k3-auffahren/tasks.md)
- [Technische Untersuchung](../specs/006-weichen-k3-auffahren/research.md)
- [Datenmodell](../specs/006-weichen-k3-auffahren/data-model.md)
- [MQTT-Vertrag](../specs/006-weichen-k3-auffahren/contracts/mqtt-k3-k4-m102.md)
- [Prüfanleitung](../specs/006-weichen-k3-auffahren/quickstart.md)
- [Qualitätscheckliste](../specs/006-weichen-k3-auffahren/checklists/requirements.md)

## Spec-Kit-Feature: K5/WUE/WUS, AWU und Meldung M105

- [Spezifikation für gerichtete Sperrziele und AWU-Sicherheitsbedingungen](../specs/007-umstellsperre-awu/spec.md)
- [Implementierungsplan](../specs/007-umstellsperre-awu/plan.md)
- [Aufgabenliste mit Story- und BEST-Zuordnung](../specs/007-umstellsperre-awu/tasks.md)
- [Technische Untersuchung](../specs/007-umstellsperre-awu/research.md)
- [Datenmodell](../specs/007-umstellsperre-awu/data-model.md)
- [MQTT-Vertrag für K5 und M105](../specs/007-umstellsperre-awu/contracts/mqtt-k5-m105.md)
- [Prüfanleitung mit automatisiertem Prüfstand und offener manueller Abnahme](../specs/007-umstellsperre-awu/quickstart.md)
- [Qualitätscheckliste](../specs/007-umstellsperre-awu/checklists/requirements.md)

## Spec-Kit-Feature: WUE im Weichen-Kontextmenü

- [Spezifikation für WUE unter WUS und exakte lokale Abweisungen](../specs/008-wue-kontextmenue/spec.md)
- [Implementierungsplan](../specs/008-wue-kontextmenue/plan.md)
- [Aufgabenliste](../specs/008-wue-kontextmenue/tasks.md)
- [Technische Untersuchung](../specs/008-wue-kontextmenue/research.md)
- [Datenmodell](../specs/008-wue-kontextmenue/data-model.md)
- [Menüvertrag für WUE/WUS](../specs/008-wue-kontextmenue/contracts/wue-wus-menu.md)
- [Prüfanleitung](../specs/008-wue-kontextmenue/quickstart.md)
- [Qualitätscheckliste](../specs/008-wue-kontextmenue/checklists/requirements.md)
