# estw3 – Projektdokumentation

Die Dokumentation enthält die fachlichen Vorgaben für estw3 sowie die
Beschreibungen der Bedienung, Fahrstraßenlogik und Datenhaltung.
Unterstützte Datenquellen sind lokale CSV-Dateien, MariaDB und mrdb.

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
