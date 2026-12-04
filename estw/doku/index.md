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
