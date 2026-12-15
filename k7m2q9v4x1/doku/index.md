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

## Überblick und Bedienung

- [Fachlicher Überblick](estw.md)
- [Hauptfenster](mainform.md)
- [Bedienung der Lupe](lupeform.md)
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
