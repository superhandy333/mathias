# Projektanweisungen

## Allgemeine Regeln

Es gelten die allgemeinen Regeln für C++-Projekte, die in der Datei `/cpp/AGENTS.md` beschrieben sind. Beachte diese Datei. Du hast lesenden Zugriff auf diese Datei. Änderungen an dieser Datei sind nicht erlaubt.

Folgende Dateien bzw. Verzeichnisse sind außerhalb des Workspaces, dürfen aber gelesen werden. Veränderung sind nur nach ausdrücklicher Genehmigung erlaubt:

- `/cpp/tools/` (enthält Tools, die für die Entwicklung hilfreich sind)

Nach einer Implementierung sind Builds und Laufzeittests durch den Agenten erlaubt und sollen passend zur Änderung durchgeführt werden. Tatsächlich ausgeführte Prüfungen und verbleibende manuelle Abnahmen sind getrennt zu dokumentieren. Frühere Buildverbote oder ausschließliche Benutzerzuweisungen in älteren Feature-Artefakten und historischen Berichten sind seit dem Benutzerauftrag vom 2026-12-07 überholt.

Benutze für MessageBox-Ausgaben die Funktion `showMessage` aus der Klasse Win32Form, falls verfügbar. Ansonsten benutze die Funktion `MessageBox` aus der Windows-API.

Das Dokumentationsfeature für Element-Kontextmenüs steht in
[Spezifikation 014](specs/014-element-kontextmenues/spec.md) mit
[Qualitätscheckliste](specs/014-element-kontextmenues/checklists/requirements.md).
Die dortige BB/SB-Qualifikation wird im Simulationsfenster durch Feature 017
für die Sichtbarkeit ausgewertet.

Die Fahrwegvorschau im Simulationsmodus steht in
[Spezifikation 018](specs/018-fahrwegvorschau/spec.md) mit
[Qualitätscheckliste](specs/018-fahrwegvorschau/checklists/requirements.md).
Zum Entwurf gehören [Implementierungsplan](specs/018-fahrwegvorschau/plan.md),
[Aufgabenliste](specs/018-fahrwegvorschau/tasks.md),
[Recherche](specs/018-fahrwegvorschau/research.md),
[Datenmodell](specs/018-fahrwegvorschau/data-model.md),
[Eingabe-/Darstellungsvertrag](specs/018-fahrwegvorschau/contracts/fahrwegvorschau.md)
und [Prüfanleitung](specs/018-fahrwegvorschau/quickstart.md).
Die Analyseempfehlungen A1/A2 sind übernommen: gespeicherte Anschlussreferenz
bei Deaktivierung und getrennte nominale Breiten-/Rasterspalt-/Sichtprüfung.
Er umfasst Darstellungszustand und Zeichenalgorithmus. Stand 2026-12-20 sind die
fachlichen Fragen geklärt: Weichen ausschließlich A+B oder A+C; andere Gleiselemente
mit ganzem Verlauf und offenen Prellbockenden am Querstrich. Explizit vorgegebene
Nachbaranschlüsse werden auch an schrägen Übergängen durchgehend verbunden.
Stand 2026-12-21: Controller, Geometrie, Renderer und projektinterne LupeForm-Eingabe
sind implementiert; automatisierte Prüfstände und verbleibende Sichtabnahme stehen
in der Prüfanleitung. Keine verbindliche Farbe und kein neuer Bedienauslöser.

Die Erweiterung der Fahrstraßenauswahl im Simulationsmodus steht in
[Spezifikation 019](specs/019-fahrstrassenauswahl-vorschau/spec.md) mit
[Qualitätscheckliste](specs/019-fahrstrassenauswahl-vorschau/checklists/requirements.md).
Sie verbindet die bestehenden Auswahlmarkierungen mit konkreter Fahrstraßenauswahl,
Alternativen, fahrwegbezogener Vorschau, dauerhafter Standardkennzeichnung und
vollständigem Rücksetzen. Feature 019 baut auf der Geometrie und dem Renderer von
Feature 018 auf und legt Grün für Zug- sowie Blau für Rangierstraßen fest.
Stand 2026-12-21 ist Feature 019 implementiert; Prüfungsergebnisse und offene
externe bzw. optische Abnahmen stehen in der Prüfanleitung.

Die gezielte Spezifikation zur Auswahl einer alternativen Fahrstraße im
Simulationsmodus steht in
[Spezifikation 020](specs/020-alternative-fahrstrasse/spec.md) mit
[Qualitätscheckliste](specs/020-alternative-fahrstrasse/checklists/requirements.md).
Sie präzisiert Feature 019: Die letzte manuelle Wahl bleibt über Menüende,
unveränderte Auswahlabgleiche und Verarbeiten erhalten. Bestehende Farben,
Vorwahl-, Zulassungs- und Rücksetzregeln bleiben maßgeblich. Stand 2026-12-21: implementiert und automatisiert verifiziert. Anwendungsbuild
und acht fokussierte CTests sind bestanden; die native Popup-/Sichtabnahme bleibt
offen. Siehe [Aufgabenliste](specs/020-alternative-fahrstrasse/tasks.md) und
[Prüfanleitung](specs/020-alternative-fahrstrasse/quickstart.md).
Zum Entwurf gehören [Implementierungsplan](specs/020-alternative-fahrstrasse/plan.md),
[Recherche](specs/020-alternative-fahrstrasse/research.md),
[Datenmodell](specs/020-alternative-fahrstrasse/data-model.md),
[UI-Vertrag](specs/020-alternative-fahrstrasse/contracts/alternative-fahrstrasse.md)
und [Prüfanleitung](specs/020-alternative-fahrstrasse/quickstart.md).
Die Analyseempfehlungen U1/E1 sind übernommen: `nullopt` bei entfallener
konkreter Wahl desselben Paars auch ohne Kandidaten; zusätzlicher transitiver
Produktionspfadnachweis gegen Vorabzulassung, getrennt vom Betriebswertvergleich.

## Zusätzliche Dokumente

Für das Projekt gelten zusätzliche Regeln und Vorgaben aus den hier aufgeführten Dateien:

- .agents/mainform.md
- .agents/lupeform.md
- [.agents/kontextmenues.md](.agents/kontextmenues.md) – Element-Kontextmenükatalog mit verbindlicher BB/SB-Qualifikation
- .agents/editmodus.md
- .agents/fahrstrasseneditmodus.md
- .agents/rangierstrasse.md
- .agents/zugstrasse.md
- .agents/fahrstrasse.md
- .agents/estw.md
- .agents/signale.md
- .agents/weiche.md
- .agents/rules_isvalid_estwdata.md
- .agents/lademechanismus_daten.md
- .agents/datenstrukturen.md
- .agents/DETAILBEARBEITUNG.md
- .agents/LUPENAUSSCHNITTE.md
- .agents/MQTT.md
- .agents/telegramme.md
- .agents/MRDB.md
- .agents/MARIADB_VERBINDUNGEN.md
- .agents/signalbilder-hl.md
- [.agents/FAHRWEGVORSCHAU_ENTWURF.md](.agents/FAHRWEGVORSCHAU_ENTWURF.md) – technischer Entwurf zu Feature 018 mit Implementierungsstand vom 2026-12-21; Prüfprotokoll in der verlinkten Prüfanleitung

Das Feature für die eigenständige Fahrstraßenauswahlmarkierung ist in
[Spezifikation 013](specs/013-fahrstrassenauswahl-markierung/spec.md) beschrieben.
K1/M100 steuern denselben Signal-/Blindziel-Auswahlzustand wie die lokale
Simulationsbedienung; allgemeine Editor-Markierungen bleiben unabhängig.

Die Geometriekorrektur des Auswahlrahmens ist in
[Spezifikation 015](specs/015-auswahlrahmen-geometrie/spec.md) beschrieben:
Signal- und Blindzielrahmen liegen eng am Symbol; beim Signal verläuft die
namenseitige Kante zwischen Fuß und Bezeichnungstext.

Die Fahrstraßentyp-Anzeige im Dialog „Fahrstrassen“ ist in
[Spezifikation 016](specs/016-fahrstrassentyp-anzeigen/spec.md) beschrieben.
Die reine Anzeigespalte `Typ` steht zwischen `FS-ID` und `Bezeichnung` und
zeigt `Rangier` beziehungsweise `Zug`.

Die Sichtbarkeitsoption für Simulationsbefehle ist in
[Spezifikation 017](specs/017-simulationsbefehle-option/spec.md) beschrieben.
Im Menü `Ansicht` steuert `Simulationsbefehle` projektbezogen, ob die im
Katalog mit `SB` markierten Kontextmenübefehle angezeigt werden. Der
Standardwert ist deaktiviert. Stand 2026-12-21 ist die aktualisierte
Katalogzuordnung mit 35 expliziten SB-Einträgen in Feature 017 übernommen:
Mit Haken sind BB und SB sichtbar, ohne Haken ausschließlich BB;
bestehende Elementtypbedingungen bleiben erhalten.

Weitere Dokumente, Implementierungs- und Untersuchungsberichte (mit dem jeweils
im Dokument angegebenen historischen Prüfstand):

- .agents/RANGIERSTRASSEN_IMPLEMENTIERUNG.md
- .agents/zugstrasse_bericht.md
- .agents/zugstrasse_bericht2.md
- .agents/MARIADB_VERBINDUNGEN_ANALYSE.md
- .agents/XRAIL_IMPORT_ANALYSE.md

Die Dokumentationsübersicht steht in [.agents/index.md](.agents/index.md).
Die Sammlung bisheriger Entwicklungsaufträge steht in
[.agents/prompts.md](.agents/prompts.md).

Der Spec-Kit-Entwurf zur Ablösung des Telegrammformats umfasst
[Spezifikation](specs/002-telegrammformat-abloesen/spec.md),
[Implementierungsplan](specs/002-telegrammformat-abloesen/plan.md),
[Aufgabenliste](specs/002-telegrammformat-abloesen/tasks.md),
[technische Untersuchung](specs/002-telegrammformat-abloesen/research.md),
[Datenmodell](specs/002-telegrammformat-abloesen/data-model.md),
[MQTT-Schnittstellenvertrag](specs/002-telegrammformat-abloesen/contracts/mqtt-signaltelegramme.md),
[Prüfanleitung](specs/002-telegrammformat-abloesen/quickstart.md) und
[Qualitätscheckliste](specs/002-telegrammformat-abloesen/checklists/requirements.md).
Diese Feature-Artefakte konkretisieren die Umsetzung; maßgebliche fachliche
Originalquelle bleibt `.agents/telegramme.md`.

Das nachfolgende Feature für Elementmarkierungen per MQTT ist in
[Spezifikation 003](specs/003-element-markierungen/spec.md) und der zugehörigen
[Qualitätscheckliste](specs/003-element-markierungen/checklists/requirements.md)
beschrieben. Es konkretisiert Action 1 als Kommando und Action 2 als Meldung;
die fachlichen Entscheidungen sind in der Spezifikation festgehalten.

Zum Entwurf von Feature 003 gehören außerdem
[Implementierungsplan](specs/003-element-markierungen/plan.md),
[technische Untersuchung](specs/003-element-markierungen/research.md),
[Datenmodell](specs/003-element-markierungen/data-model.md),
[MQTT-Vertrag](specs/003-element-markierungen/contracts/mqtt-markierungen.md) und
[Prüfanleitung](specs/003-element-markierungen/quickstart.md).

Das Feature zur Meldung tatsächlicher Weichenstellungsänderungen mit Action 6
ist in [Spezifikation 004](specs/004-weichenstellung-melden/spec.md) und der
[Qualitätscheckliste](specs/004-weichenstellung-melden/checklists/requirements.md)
beschrieben. Fachliche Originalquellen bleiben `.agents/weiche.md` und
`.agents/telegramme.md`.

Zum Entwurf von Feature 004 gehören der
[Implementierungsplan](specs/004-weichenstellung-melden/plan.md), die
[Aufgabenliste](specs/004-weichenstellung-melden/tasks.md), die
[Entwurfsentscheidungen](specs/004-weichenstellung-melden/research.md), das
[Datenmodell](specs/004-weichenstellung-melden/data-model.md), der
[MQTT-Vertrag](specs/004-weichenstellung-melden/contracts/mqtt-weichenstellung.md)
und die [Prüfanleitung](specs/004-weichenstellung-melden/quickstart.md).

Der Entwurf von Feature 004 legt einen von LupeForm und MQTT-Tests gemeinsam
verwendeten projektinternen Versandadapter fest; die Fehlerbehandlung wird an
derselben Implementierung geprüft. Das Feature-Verzeichnis ist unabhängig vom
tatsächlichen Git-Branch `master`.

Stand 2026-12-07: Feature 004 ist im Code und in den Regressionen ergänzt.
Der [Prüfstand](specs/004-weichenstellung-melden/quickstart.md#implementierungs--und-prüfstand-2026-12-07)
dokumentiert den erfolgreichen Agenten-Build und vier bestandene automatisierte Laufzeittests. T019 ist erledigt; T020 bleibt als manuelle UI-Abnahme offen.

Das Feature für den Empfang von Weichenkommandos K2 und die Meldung der
tatsächlichen Stellung als M101 ist in
[Spezifikation 005](specs/005-weichen-k2-empfangen/spec.md) beschrieben. Dazu
gehören [Implementierungsplan](specs/005-weichen-k2-empfangen/plan.md),
[Aufgabenliste](specs/005-weichen-k2-empfangen/tasks.md),
[technische Untersuchung](specs/005-weichen-k2-empfangen/research.md),
[Datenmodell](specs/005-weichen-k2-empfangen/data-model.md),
[MQTT-Vertrag](specs/005-weichen-k2-empfangen/contracts/mqtt-weichenkommandos.md)
und [Prüfanleitung](specs/005-weichen-k2-empfangen/quickstart.md). M101 ersetzt
den früheren Action-6-Entwurf für Weichenstellungsmeldungen; Fachquellen bleiben
`.agents/weiche.md` und `.agents/telegramme.md`.

Das Feature für K3/AUFF, K4/AWU und die Meldung des Auffahrzustands als M102 ist
in [Spezifikation 006](specs/006-weichen-k3-auffahren/spec.md) beschrieben. Dazu
gehören [Implementierungsplan](specs/006-weichen-k3-auffahren/plan.md),
[Aufgabenliste](specs/006-weichen-k3-auffahren/tasks.md),
[technische Untersuchung](specs/006-weichen-k3-auffahren/research.md),
[Datenmodell](specs/006-weichen-k3-auffahren/data-model.md),
[MQTT-Vertrag](specs/006-weichen-k3-auffahren/contracts/mqtt-k3-k4-m102.md)
und [Prüfanleitung](specs/006-weichen-k3-auffahren/quickstart.md).
M102 meldet ausschließlich tatsächliche Änderungen des Auffahrzustands.

Das Feature für gerichtetes K5/WUE/WUS, AWU-Sicherheitsbedingungen und die
Meldung des Umstellsperrzustands als M105 ist in
[Spezifikation 007](specs/007-umstellsperre-awu/spec.md) beschrieben. Dazu
gehören [Implementierungsplan](specs/007-umstellsperre-awu/plan.md),
[Aufgabenliste](specs/007-umstellsperre-awu/tasks.md),
[technische Untersuchung](specs/007-umstellsperre-awu/research.md),
[Datenmodell](specs/007-umstellsperre-awu/data-model.md),
[MQTT-Vertrag](specs/007-umstellsperre-awu/contracts/mqtt-k5-m105.md) und
[Prüfanleitung](specs/007-umstellsperre-awu/quickstart.md). M105 meldet
ausschließlich tatsächliche Änderungen der Umstellsperre; AWU führt nach
WUE in die Endlage rechts.

Das Feature für den lokalen Weichenbefehl WUE im Kontextmenü ist in
[Spezifikation 008](specs/008-wue-kontextmenue/spec.md) beschrieben. Dazu
gehören [Implementierungsplan](specs/008-wue-kontextmenue/plan.md),
[Aufgabenliste](specs/008-wue-kontextmenue/tasks.md),
[technische Untersuchung](specs/008-wue-kontextmenue/research.md),
[Datenmodell](specs/008-wue-kontextmenue/data-model.md),
[Menüvertrag](specs/008-wue-kontextmenue/contracts/wue-wus-menu.md) und
[Prüfanleitung](specs/008-wue-kontextmenue/quickstart.md). WUE steht unter WUS;
lokale WUE/WUS-Abweisungen verwenden den jeweiligen exakten Elementtext.

## Einbindung der Bestandsspezifikationen in Spec Kit

Das Feature für K10 „Besetzt“ und M112 „Besetzt“ für alle Elemente ist in
[Spezifikation 011](specs/011-besetzt-k10-m112/spec.md) und der
[Qualitätscheckliste](specs/011-besetzt-k10-m112/checklists/requirements.md)
beschrieben. Fachliche Originalquelle ist
[telegramme.md](.agents/telegramme.md#belegungszustand-k10-und-m112), die gemäß
ausdrücklichem Benutzerauftrag vom 2026-12-14 um diese Actions ergänzt wurde.
K10 setzt die Belegung im Simulationsmodus; M112 meldet tatsächliche Änderungen
auch durch interne Frei-/Besetztmeldung, lokale Bedienung und Reset.
Stand 2026-12-14: implementiert. Der separate Anwendungsbuild in `build/feature011`
und sieben CTests sind bestanden; die externe/UI-Abnahme T028 bleibt offen.
Einzelheiten stehen im [Prüfstand](specs/011-besetzt-k10-m112/quickstart.md#abschließender-prüfstand-2026-12-14).

Zum Entwurf von Feature 011 gehören außerdem
[Implementierungsplan](specs/011-besetzt-k10-m112/plan.md),
[Aufgabenliste](specs/011-besetzt-k10-m112/tasks.md),
[technische Untersuchung](specs/011-besetzt-k10-m112/research.md),
[Datenmodell](specs/011-besetzt-k10-m112/data-model.md),
[MQTT-Vertrag](specs/011-besetzt-k10-m112/contracts/mqtt-k10-m112.md) und
[Prüfanleitung](specs/011-besetzt-k10-m112/quickstart.md).
Der Entwurf verwendet einen gemeinsamen Belegungsänderungs-Callback und die
bestehenden MQTT-Queues; der dokumentierte Build-/Laufzeitprüfstand gilt für die Umsetzung.

Das Feature zur transportseitigen Annahme formal gültiger Kommandos mit
unbekannter Element-ID und separater fachlicher Antwort M999 ist in
[Spezifikation 010](specs/010-mqtt-fachablehnung/spec.md) beschrieben. Dazu gehören
[Implementierungsplan](specs/010-mqtt-fachablehnung/plan.md),
[Aufgabenliste](specs/010-mqtt-fachablehnung/tasks.md),
[technische Untersuchung](specs/010-mqtt-fachablehnung/research.md),
[Datenmodell](specs/010-mqtt-fachablehnung/data-model.md),
[MQTT-Vertrag für M999](specs/010-mqtt-fachablehnung/contracts/mqtt-m999.md),
[Prüfanleitung](specs/010-mqtt-fachablehnung/quickstart.md) und
[Qualitätscheckliste](specs/010-mqtt-fachablehnung/checklists/requirements.md).
M999 ist eine nicht retained gespeicherte Ereignismeldung mit `value=1` und
`command_action`. Stand 2026-12-13: Feature 010 ist implementiert. Der vollständige
Agenten-Build in `build/feature010` sowie die CTests `mqtt` und `mqtt_markierung`
sind bestanden; die externe Panel-/UI-Abnahme bleibt offen. Der separate Buildpfad
vermeidet die vom laufenden Programm belegte `build/estw3.exe`; Einzelheiten stehen
im [Prüfstand](specs/010-mqtt-fachablehnung/quickstart.md#abschließender-prüfstand-2026-12-13).

Die fachlichen Originaldokumente unter `.agents/` bleiben bei der Einbindung in
Spec Kit unverändert. Sie werden referenziert und weder verschoben noch durch
Kopien in `specs/` ersetzt. Einstieg und fachlicher Dokumentationskatalog ist
[.agents/index.md](.agents/index.md); die oben aufgeführten Spezifikationen
bleiben die verbindlichen Quellen für das bestehende Verhalten.

Für die Spec-Kit-Arbeit gelten folgende Regeln:

- Vor Spezifikation, Klärung, Planung, Aufgabenableitung, Analyse, Implementierung
  und Konvergenzprüfung die für das Feature relevanten Originaldokumente lesen.
  Die Auswahl beginnt beim Dokumentationskatalog und umfasst auch betroffene
  Querschnittsthemen wie Datenstrukturen, Validierung und Laden.
- In jeder neuen `specs/<feature>/spec.md` die verwendeten Dokumente mit Links auf
  konkrete Abschnitte, ihrem Quellenstatus und den betroffenen Anforderungen
  angeben. Relative Links müssen vom erzeugten Feature-Verzeichnis aus stimmen;
  bei `specs/<feature>/` beispielsweise `../../.agents/fahrstrasse.md`.
- Bestehende Regeln, die erhalten bleiben müssen, mit Kennungen `BEST-001` usw.
  und prüfbaren Akzeptanzkriterien festhalten. Neue oder geänderte Anforderungen
  separat als Feature-Anforderungen beschreiben. Beabsichtigte Abweichungen vom
  Bestand mit Quelle, Begründung und Bezug zum Benutzerauftrag ausweisen.
- Die Implementierungs- und Untersuchungsberichte oben beschreiben historische
  Prüfstände. Sie sind Kontext, keine aktuellen Sollvorgaben. Auch die
  Prompt-Sammlung ist keine eigenständige aktuelle Spezifikation. Widersprüche
  zwischen Quellen oder zum Code ausdrücklich dokumentieren und fachlich
  ungeklärte Entscheidungen klären; nicht stillschweigend den Code oder einen
  historischen Bericht zur Sollvorgabe erklären.
- `plan.md` muss die Quellen und Bestandserhaltungsregeln berücksichtigen;
  `tasks.md` muss die betroffenen Feature-Anforderungen und `BEST-*`-Regeln auf
  Umsetzung beziehungsweise Verifikation zurückführen. Bereits implementiertes
  Bestandsverhalten wird nicht allein durch seine Referenzierung zur neuen
  Implementierungsaufgabe. Nach der Implementierung passende Builds und Laufzeittests durchführen und deren Ergebnisse dokumentieren.

Die lokalen Vorlagen für diese Einbindung liegen in den von Spec Kit bevorzugten
Projekt-Overrides. Übersicht der angepassten Vorlagen:

- [Feature-Spezifikation](.specify/templates/overrides/spec-template.md)
- [Implementierungsplanung](.specify/templates/overrides/plan-template.md)
- [Aufgabenplanung](.specify/templates/overrides/tasks-template.md)

Die Standardvorlagen unter `.specify/templates/` und die installierten Skills
bleiben unverändert. Bei einem Spec-Kit-Upgrade die Projekt-Overrides mit den
neuen Standardvorlagen abgleichen.

Wenn du zusätzliche Beschreibungsdokumente für die inhaltliche Spezifikation des Projekts erstellst, liste sie hier auf und füge sie in sie in /.agents/ ein. Verfahre ebenso, wenn die Untersuchsungsberichte als md-Datei erstellst. Bei neuen, geänderten oder gelöschten Dokumenten aktualisiere diese Liste entsprechend. Erstelle bzw. aktualisiere zu diesem Zeitpunkten auch eine Übersicht über die vorhandenen Dokumente als Startseite, wo alle Dokumente verlinkt sind.
