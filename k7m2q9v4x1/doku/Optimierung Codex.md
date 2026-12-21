# Codex sparsamer mit estw3 nutzen

**Untersuchungsstand: 21.12.2026, Europe/Berlin.** Dieser Bericht beruht auf einer rein lesenden Untersuchung des Projekts, ausgewählter lokaler Codex-Protokolle dieses Projekts und aktueller offizieller Dokumentation. Einzige neu geschriebene Datei ist dieser Bericht. Projektregeln, Konfiguration, Spec-Kit-Artefakte und laufende Sitzungen wurden nicht verändert. Die vorhandenen Änderungen an `.agents/kontextmenues.md` und das neue Featureverzeichnis `specs/021-fahrstrassenedit-bedienung/` wurden nicht bearbeitet.

## 1. Wichtigste Ergebnisse

**Der Eindruck eines sehr schnellen Verbrauchs ist durch lokale Limit-Snapshots gestützt.** Am 21.12.2026 steigt der in einem estw3-Hauptprotokoll gemeldete Verbrauch desselben 300-Minuten-Fensters von **34 auf 99 Prozent in 14 Minuten 58 Sekunden**. Das beweist weder einen Abrechnungsfehler noch einen Verbrauch von 99 Prozent allein durch diese Aufgabe: Bereits zu Beginn dieses Ausschnitts waren 34 Prozent verbraucht, und der Snapshot beschreibt das gemeinsame Kontingent.

Die wahrscheinlich wichtigsten Ursachen sind, nach Stärke der örtlichen Evidenz:

1. **Sehr großer Kontext bei vielen aufeinanderfolgenden Modellschritten.** Ein protokollierter estw3-Lauf enthält 113 Werkzeugaufrufe und Eingaben bis zu rund 278.000 Tokens je Modellantwort. Ein weiterer erreicht rund 336.000 Eingabetokens. Ein kurzer Benutzerauftrag kann dadurch viel Modellarbeit auslösen.
2. **Große Werkzeugausgaben und wiederholtes Lesen.** In den beiden untersuchten Hauptläufen sind zusammenhängend erhebliche Mengen an Toolausgaben gespeichert. Auch in diesem Chat wurden Skills und große Dokumentblöcke mehrfach vollständig ausgegeben. Ein Teil der Ausgaben wurde vom Werkzeug bereits als abgeschnitten gekennzeichnet: viel Ausgabe, aber trotzdem mögliche Nachlesearbeit.
3. **Spec-Kit-Aufwand bei kleinen Änderungen.** Das ursprüngliche Weichenstellungsfeature 004 hat heute acht Markdown-Artefakte mit zusammen 85.050 Zeichen. Sein vollständiger Workflow erzeugt Kontext, Entwurfsentscheidungen, Rückverfolgbarkeit und Prüfaufgaben zusätzlich zur Codeänderung. Bei einem neuen MQTT-Vertrag ist das teilweise sinnvoll; für eine reine Beschriftungs- oder lokale Fehlerkorrektur wäre derselbe Umfang meist unverhältnismäßig.
4. **Großer dauerhaft relevanter Regel- und Dokumentationsrahmen.** AGENTS.md umfasst 19.108 Zeichen, der Dokumentationskatalog weitere 18.159 und die Constitution 9.587. Sie sind nicht allein für den Verbrauch verantwortlich, bilden aber wiederkehrenden Kontext.
5. **Weitere Tasks und Unteragenten können beitragen.** Für estw3 sind mehrere Haupt- und Unteragentenprotokolle vorhanden. Dass sie existieren, ist belegt; welcher Anteil des Kontingents ihnen zuzurechnen ist, lässt sich daraus nicht zuverlässig bestimmen.

**Nicht belegt ist, dass ein übermäßig teures Modell oder sehr hohes Reasoning dein Standardproblem verursacht.** Die untersuchten lokalen Einstellungen und Stichproben zeigen `gpt-6.1-sol` mit `medium`. Die tatsächliche Auswahl anderer Oberflächen und einzelner späterer Aufgaben ist damit nicht vollständig bekannt.

Die wirksamste erste Änderung der Arbeitsweise ist deshalb: **ein klar abgegrenztes Ergebnis pro Chat, gezielte Dateiausschnitte statt großer Vollausgaben und vollständiges Spec Kit nur bei entsprechendem fachlichem Bedarf.** Qualitätssichernde Fachregeln, sinnvolle Builds und Regressionen bleiben erhalten.

## 2. Was wurde tatsächlich untersucht?

### Projektinventar

Die folgende Zählung verwendet `rg --files --hidden` und schließt insbesondere `.git/`, `build/`, `artifacts/`, `.cache/` und `.codex/` aus. Git-Ignore-Regeln gelten weiterhin. Text wurde als UTF-8 gelesen. Gezählt sind Dateien, Zeilen und Zeichen, **keine geschätzten Tokens**. Größen auf der Festplatte sagen nicht, dass alle diese Inhalte automatisch an das Modell gehen.

| Bereich | Dateien | Zeilen | Zeichen |
| --- | ---: | ---: | ---: |
| C/C++-Quell- und Headerdateien außerhalb `tests/`, einschließlich Hilfs-/Versuchscode | 112 | 19.106 | 758.963 |
| C/C++-Testdateien unter `tests/` | 23 | 10.783 | 550.676 |
| Markdown unter `.agents/`, ohne Skills; einschließlich Katalog, Berichten und Prompt-Sammlung | 30 | 5.210 | 438.332 |
| Markdown in `specs/` | 150 | 17.284 | 1.394.471 |
| Lokale Spec-Kit-Skills | 9 | 2.380 | 134.531 |
| Standard- und Projektvorlagen unter `.specify/templates/` | 8 | 1.178 | 44.112 |

Es existieren **21 Featureverzeichnisse**. Die CMakeLists.txt enthält 24 `add_test(NAME …)`-Deklarationen; das ist keine Aussage darüber, welche Tests derzeit aktiviert, gebaut oder ausgeführt sind.

Besonders große Einzeldateien:

- `lupeform.cpp`: 2.215 Zeilen, 94.468 Zeichen.
- `aktionen.cpp`: 1.660 Zeilen, 76.388 Zeichen.
- `tests/mqtt_tests.cpp`: 2.533 Zeilen, 136.957 Zeichen.

Damit ist estw3 kein riesiges Repository nach Quellcodeumfang, aber ein Projekt mit mehreren eng verbundenen Themen: native UI, Fahrstraßen- und Schutzlogik, Simulation, MQTT sowie CSV/MariaDB/mrdb. Eine kleine sichtbare Änderung kann deshalb mehrere fachliche Pfade betreffen. Der Umfang allein rechtfertigt jedoch nicht, für jede Aufgabe alle Dokumente oder die gesamte MQTT-Testdatei zu lesen.

### Anweisungen und Spec Kit

| Datei/Bereich | Gemessener Umfang | Bedeutung |
| --- | ---: | --- |
| Projekt-AGENTS.md | 309 Zeilen / 19.108 Zeichen | Regeln und umfangreicher Featurekatalog |
| `/cpp/AGENTS.md` | 31 Zeilen / 1.161 Zeichen | Gemeinsame C++-Regeln |
| Globale `C:/Users/rents/.codex/AGENTS.md` | leer | Hier keine zusätzliche Textlast |
| `.agents/index.md` | 284 Zeilen / 18.159 Zeichen | Einstieg und wiederholte Verweise auf Feature-Artefakte |
| `.specify/memory/constitution.md` | 156 Zeilen / 9.587 Zeichen | Verbindliche Prinzipien und Prüfgates für Spec-Kit-Arbeit |
| `speckit-specify/SKILL.md` | 19.010 Zeichen | Vollständiger Spezifikationsworkflow |
| `speckit-clarify/SKILL.md` | 19.676 Zeichen | Klärungsworkflow |
| `speckit-analyze/SKILL.md` | 15.234 Zeichen | Konsistenzanalyse |
| `speckit-implement/SKILL.md` | 13.076 Zeichen | Implementierungsworkflow |

Die Projektregeln verlangen vor Spec-Kit-Schritten relevante Originalquellen einschließlich betroffener Querschnittsthemen. Das ist eine nachvollziehbare fachliche Absicherung, kann aber über mehrere Phasen dieselben Leseaufträge erzeugen. Der Plan-Skill enthält außerdem ausdrücklich einen Forschungsagenten-Schritt. Diese Automatisierung ist ein möglicher Multiplikator, wenn derselbe Ablauf für kleine Änderungen verwendet wird.

`.specify/extensions.yml` ist nicht vorhanden. Für zusätzliche Ausführung durch dort registrierte Hooks gibt es daher keinen Befund. `.specify/feature.json` zeigt aktuell auf Feature 021; die historische Arbeit in diesem Chat an Feature 004 ist nicht das aktuelle Standardfeature.

Wichtige Unterscheidung beim Laden:

- AGENTS-Anweisungen werden nach offizieller Beschreibung beim Start eines Codex-Laufs entlang der geltenden Hierarchie zusammengestellt. Welche Texte diese Oberfläche zusätzlich als Nachrichten einfügt, kann davon abweichen. Hier ist die umfangreiche AGENTS.md auch ausdrücklich als Benutzernachricht sichtbar. [Quelle: AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- Ein Link in AGENTS.md bedeutet nicht automatisch, dass der gesamte Inhalt aller verlinkten Dateien geladen wurde. Die Leseanweisung oder ein aktivierter Workflow kann das anschließende Nachladen verlangen.
- Skills nutzen laut offizieller Dokumentation schrittweises Laden: zunächst ein Katalog, bei Auswahl die vollständige SKILL.md. Vorhandene Skills sind daher nicht gleichbedeutend mit vollständig aktivem Skilltext. In diesem Chat wurden mehrere vollständige Skilltexte zusätzlich mit den Benutzeraufrufen übermittelt und anschließend erneut vom Dateisystem gelesen. [Quelle: Skills](https://learn.chatgpt.com/docs/build-skills)
- Verwendete Vorlagen und deren JSON-Ausgabe können weiteren Kontext erzeugen. Es ist nicht erforderlich, eine bereits verstandene Vorlage nach jedem Arbeitsschritt erneut vollständig auszugeben.

**Die Regelgröße ist ein eigener Befund, aber kein Beweis, dass sie das gesamte Kontingent auffrisst.** Ich kann die interne Zusammenstellung und Gewichtung jeder Modellanfrage dieser Oberfläche nicht vollständig rekonstruieren.

## 3. Was die lokalen Nutzungsprotokolle belegen

### Datenzugriff und Grenzen

Unter `C:/Users/rents/.codex/sessions/` liegen 29 JSONL-Dateien. Nach Prüfung des Arbeitsverzeichnisses in der jeweiligen Sitzungsmetadatenzeile passen **zwölf** zu estw3: sieben Haupt- und fünf Unteragentenprotokolle. Nur die passenden Projektprotokolle wurden inhaltlich für diese Untersuchung ausgewertet. Für andere Arbeitsverzeichnisse wurde die Untersuchung nach der Metadatenprüfung beendet.

Ausgewertet wurden insbesondere `session_meta`, `turn_context`, `token_usage_record`, `event_msg/token_count`, Task-Endzustände sowie Umfang und Typ von Werkzeugausgaben. Nicht gelesen wurden `auth.json`, Zugangstoken oder fremde Konten. Aus der lokalen Konfiguration wurden nur für diese Frage relevante, ausdrücklich ausgewählte Modell-/Reasoning-/Dienststufenfelder und die Anzahl der MCP-Server entnommen.

Es handelt sich um lokale Clientdaten, **nicht um eine vollständige Abrechnung oder Live-Abfrage deines Kontos**. `used_percent` ist ein gespeicherter Kontingent-Snapshot. Seine Aktualisierungsverzögerung, Rundung und genaue serverseitige Berechnung sind nicht aus diesen Dateien ersichtlich.

### Nachgewiesene schnelle Anstiege

Die folgenden Paare stammen jeweils aus **einem Hauptprotokoll**, haben innerhalb des Paares denselben `resets_at`-Wert und betreffen `limit_id=codex` mit `window_minutes=300`. Angegeben sind verbrauchte Prozente; alle Uhrzeiten sind lokale Dezemberzeit in Berlin, UTC+1.

| Datum und Zeitspanne | Dauer | Verbrauch vorher → nachher | Zunahme |
| --- | ---: | ---: | ---: |
| 21.12., 07:33:48–07:48:46 | 14:58 min | 34 % → 99 % | 65 Prozentpunkte |
| 20.12., 23:32:09–23:46:56 | 14:47 min | 10 % → 70 % | 60 Prozentpunkte |
| 21.12., 16:19:51–16:34:46 | 14:55 min | 21 % → 71 % | 50 Prozentpunkte |
| 07.12., 17:13:47–17:28:10 | 14:23 min | 36 % → 85 % | 49 Prozentpunkte |

Diese Zeitabschnitte wurden gezielt als starke Anstiege innerhalb von höchstens 15 Minuten gesucht. Sie sind **keine durchschnittliche Verbrauchsrate**. Aus ihnen folgt auch nicht, dass ein vollständig frisches Kontingent regelmäßig in 15 Minuten aufgebraucht wird. Sie bestätigen aber, dass die Anzeige in deiner Umgebung innerhalb dieser Zeit sehr weit fortschreiten kann.

Die alleinige Ursache lässt sich nicht einer einzelnen Sitzung zuschreiben: ein gemeinsames Konto kann gleichzeitig andere Tasks oder Oberflächen versorgen. Die Paarbildung innerhalb derselben Datei vermeidet lediglich, verschiedene Protokolle unkontrolliert zusammenzurechnen.

### Modellarbeit hinter wenigen sichtbaren Aufgaben

Zwei abgeschlossene estw3-Hauptprotokolle vom 21.12. liefern besonders klare Größenordnungen:

| Messung | Sitzung ab 07:24 Uhr | Sitzung ab 15:00 Uhr |
| --- | ---: | ---: |
| Protokollierte Haupt-Taskstarts | 2 | 10 |
| `exec`-Werkzeugaufrufe | 113 | 61 |
| Gespeicherte Toolausgaben, Zeichen | 3.429.275 | 863.124 |
| Größte einzelne gespeicherte Toolausgabe, Zeichen | 576.352 | 43.429 |
| Eingabetokens einer einzelnen protokollierten Modellantwort: Minimum–Maximum | 26.342–277.933 | 27.595–335.987 |
| Kumulierte Eingabetokens im protokollierten Hauptthread | 21.284.568 | 14.060.175 |
| Davon als Cache-Eingabe protokolliert | 21.013.087 | 13.721.344 |

Interpretationsgrenzen dieser Tabelle:

- Ein Haupt-Taskstart ist ein lokales Protokollereignis, keine garantierte Einheit der Tarifabrechnung.
- Die kumulierten Eingabetokens zählen die bei aufeinanderfolgenden Antworten erneut verarbeiteten Eingaben. Sie sind **nicht** so viele unterschiedliche Tokens in deinen Projektdateien und passen deshalb nicht zur Größe eines einzelnen Kontextfensters.
- Die Cache-Zahlen sind Teil der Eingabetokens. **Nicht addieren.** Aus ihnen lässt sich ohne die tatsächliche Abrechnungslogik weder ein Preis noch ein Prozentsatz des Fünf-Stunden-Limits berechnen.
- Werkzeugausgaben sind hier die gespeicherten Ausgabefelder einschließlich möglicher Hüllen. Ihr Zeichenumfang ist nicht identisch mit tatsächlich abrechnungswirksamem Modellkontext.
- Die Hauptthreads werden nicht mit den Unteragenten summiert. Unteragentenprotokolle enthalten übernommene Historie; selbst Zeitstempel allein reichen nicht, um diese Übernahme zuverlässig von eigener Arbeit zu trennen.

Ein besonders anschaulicher Einzelwert der Sitzung ab 15:00 Uhr: Die letzte protokollierte Antwort hatte **335.987 Eingabetokens**, davon **335.297 Cache-Eingabetokens**, und **1.259 Ausgabetokens**. Das belegt einen großen wiederverwendeten Kontext, trotz vergleichsweise kleiner neuer Antwort. Es belegt keine fehlende Cache-Wirkung und kein einfaches Verhältnis „ein Token = eine Kontingenteinheit“.

Für die beiden untersuchten Hauptläufe wurden keine expliziten Compaction-Marker gefunden. Häufige Kontextkomprimierung ist deshalb **keine hier nachgewiesene Ursache**. Die Protokollabdeckung erlaubt allerdings nicht den allgemeinen Schluss, dass diese Oberfläche nie Kontext zusammenfasst.

### Modell, Einstellungen und weitere Sitzungen

Die ausgewertete globale Konfiguration nennt `model=gpt-6.1-sol`, `model_reasoning_effort=medium` und `service_tier=priority`; außerdem sind zwei MCP-Server konfiguriert. Eine projektlokale `.codex/config.toml` fehlt. Die untersuchten neueren Turn-Kontexte nennen ebenfalls `gpt-6.1-sol`/`medium`.

**Aus `priority` allein leite ich keine gesicherte UI-Speed-Auswahl oder einen konkreten Limitmultiplikator ab.** Die tatsächlich gewählte Geschwindigkeit und mögliche Overrides müssen im jeweiligen Composer beziehungsweise Status geprüft werden. Der aktuelle Modellkatalog und die in einer bestimmten Sitzung tatsächlich verwendete Auswahl sind unterschiedliche Informationen.

Mehrere lokale Codex-/ChatGPT-Prozesse laufen. Das belegt keine entsprechend große Zahl gleichzeitig rechnender Aufgaben: Eine Desktop-Anwendung besteht aus mehreren Prozessen. Im für diese Untersuchung sichtbaren Agentenbaum war nur der Hauptagent dieser Analyse aktiv. Die ausgewerteten vorherigen Haupttasks und Unteragenten haben Abschlussereignisse. Eine vollständige Live-Übersicht über alle lokalen Clients, Cloudtasks, Automationen und andere Geräte habe ich nicht.

Die fünf estw3-Unteragentenprotokolle sowie tatsächliche frühere Spawn-Aufrufe belegen, dass Delegation verwendet wurde. Bereits im sichtbaren Verlauf dieses Chats wurde für die Planung von Feature 004 ein Forschungsagent gestartet. Ob dessen zusätzlicher Verbrauch durch Zeit- oder Qualitätsgewinn gerechtfertigt war, ist damit nicht quantifiziert. Für diese Analyse wurde kein neuer Unteragent gestartet.

## 4. Was das Fünf-Stunden-Limit bedeutet

### Kein Anspruch auf fünf Stunden ununterbrochene Arbeit

Die fünf Stunden bezeichnen ein Kontingentfenster, kein zugesagtes Zeitguthaben mit fünf Stunden Modellarbeit. Aktuelle offizielle Dokumentation nennt Modell, Reasoning, Geschwindigkeit, Werkzeuge, Kontext und Ausführungsumgebung als Verbrauchsfaktoren. Lokale und Cloudarbeit können dasselbe Kontingent beanspruchen. API-Key-Sitzungen werden separat abgerechnet. [Quelle: Nutzung mit ChatGPT-Tarif](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)

Die Dokumentation bestätigt mittlerweile eine Messung in Tokens. Sie bestätigt **kein universelles, einfaches, ungewichtetes Festbudget von N Tokens je Fünf-Stunden-Fenster** für alle Modelle und Aufgaben. Daher wären sowohl „Tokens spielen keine Rolle“ als auch „es sind immer genau X Tokens“ unzutreffende Schlussfolgerungen. [Quelle: gemeinsame Nutzungslimits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)

Die Preisseite unterscheidet Eingabe, Cache-Eingabe und Ausgabe; ihre Creditraten sind keine direkte Umrechnungsformel für dein Inklusivlimit. Sie nennt für GPT-6.1 Sol ausdrücklich keinen Long-Context-Aufschlag auf Abonnementnutzung. Ich unterstelle deshalb keinen zusätzlichen Schwellenaufschlag allein aufgrund der beobachteten großen Eingaben. Großer Kontext und viele Modellschritte bleiben dennoch relevante Verbrauchsfaktoren. [Quelle: Pricing](https://learn.chatgpt.com/docs/pricing)

### Gemeinsames Kontingent verschiedener Oberflächen

Die offizielle Dokumentation beschreibt seit Dezember gemeinsame Kontingente für ChatGPT und Codex, abhängig von Tarif und Einführung. Höheres Reasoning, Voice und Bilder können ebenfalls beitragen; reine Instant-Textchats werden ausgenommen. Plus und Business Standard haben laut aktueller Tabelle Fünf-Stunden- und Wochenlimits, Pro und Business Premium dort nur Wochenlimits. Die untersuchten lokalen Snapshots nennen `plan_type=plus`; den heutigen Vertrags-/Rolloutstatus habe ich nicht im Kontodashboard geprüft. [Quelle: gemeinsame Nutzungslimits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)

Ein neuer Chat oder Wechsel zwischen IDE, App und CLI füllt das Kontingent nicht auf. Ein neues Fenster kann bei gemeinsamem Account auf bereits verbrauchte Nutzung treffen. Ein Fünf-Stunden-Reset stellt nicht automatisch das Wochenkontingent wieder her. Den konkreten Limittyp und Resetzeitpunkt zeigt die Nutzungsanzeige; im CLI gibt es `/status`. [Quelle: Nutzung mit ChatGPT-Tarif](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)

### Verbraucht ein untätig offener Chat?

Für eine Gebühr allein durch ein offenes, tatsächlich untätiges Fenster gibt es in den untersuchten Quellen und Daten keinen Nachweis. Nach dem dokumentierten tokenbasierten Mechanismus verursacht bloßes Offenhalten keine Modellantworten. Eine kontrollierte Leerlaufmessung mit Live-Kontoanzeige wurde hier nicht durchgeführt; dies ist deshalb keine vermessene Garantie für sämtliche Hintergrundfunktionen.

Zu unterscheiden sind:

- **Fertig, nur offen:** kein laufender Task; kein belegter Modellverbrauch allein durch Offenhalten.
- **UI ohne neue Ausgabe, Task aber aktiv:** kann weiter analysieren, Toolergebnisse verarbeiten oder auf Unteragenten warten.
- **Goal, Automation oder Hintergrundaufgabe:** kann neue Arbeit starten, obwohl du nichts tippst. Ein vorhandener offener Chat ist dann nicht die eigentliche Ursache. Die offizielle Goals-Beschreibung erlaubt weitere Turns eines aktiven Goals an passenden Leerlaufgrenzen. [Quelle: Goals](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)
- **Lokal laufender Compiler/Test:** die reine CPU-Laufzeit ist keine nachgewiesene Minutenabrechnung des Codex-Inklusivlimits. Weitere Modellschritte, große Logs, Polling, Interpretation und Reparaturen können dagegen Verbrauch erzeugen. Cloudumgebungen können andere Kostenregeln haben; lokale Testsekunden sind nicht eins zu eins Codex-Tokens.

## 5. Feststellungen gegenüber offenen Möglichkeiten

| Aussage | Bewertung |
| --- | --- |
| Die Limitanzeige steigt bei dir in kurzen Zeiträumen stark. | **Belegt:** konkrete Zeit-/Prozentpaare aus Projektprotokollen. |
| Deine Anfragen können sehr großen Kontext mitführen. | **Belegt:** einzelne Antwortrecords mit etwa 278.000 beziehungsweise 336.000 Eingabetokens. |
| Viele Toolschritte und große Ausgaben kommen tatsächlich vor. | **Belegt:** lokale Aufruf-/Ausgabezählung und sichtbarer Chatverlauf. |
| Vollständiges Spec Kit erzeugt zusätzliche Dokument- und Prüfarbeit. | **Belegt:** Skills, Projekt-Overrides und Feature-Artefakte. Der nötige Anteil hängt von der Änderung ab. |
| Alle vorhandenen Spezifikationen werden immer automatisch geladen. | **Nicht belegt und nicht vorauszusetzen:** Speicherbestand, Links und tatsächlicher Anfragenkontext sind verschieden. |
| Ein sehr hohes Reasoning-Level ist deine Hauptursache. | **Nicht belegt:** lokale Stichprobe zeigt `medium`. |
| Caching funktioniert bei dir nicht. | **Durch die betrachteten Records nicht gestützt:** sehr hoher gemeldeter Cacheanteil; tatsächlicher Kontingentvorteil unbekannt. |
| Andere aktive Oberflächen oder Shared Usage erklären einen Teil. | **Plausibel, nicht vollständig überprüfbar:** offizielle Kontingentteilung; kein vollständiger Accountverlauf verfügbar. |
| Viele offene Fenster verbrauchen jeweils dauerhaft. | **Nicht nachgewiesen:** Prozesszahl und offene Chats sind kein Aktivitätsnachweis. |
| Wiederholte Compaction erklärt die Spitzen. | **Hier nicht nachgewiesen:** keine entsprechenden Marker in den zwei Hauptstichproben. |
| Ein Produktfehler oder falsche Abrechnung liegt vor. | **Nicht entscheidbar:** lokale Daten geben keine vollständige Abrechnung oder serverseitige Formel wieder. |

## 6. Priorisierte Arbeitsweise für estw3

Die Reihenfolge ist eine Einschätzung des erwarteten Nutzens, **keine gemessene Einsparquote**.

### Priorität 1: Eingelesenen Kontext und Toolausgaben begrenzen

**Direkt durch die Projekt-/Protokollbefunde begründet.** Zuerst nach Symbolen und betroffenen Dateien suchen; danach passende Funktionen und Dokumentabschnitte lesen. Nicht zu Beginn `lupeform.cpp`, `aktionen.cpp` oder `tests/mqtt_tests.cpp` vollständig ausgeben. Mehrere unabhängige Suchen bündeln, aber deren Ausgaben knapp halten. Ein einzelner großer Shellaufruf mit zehn Volltextdateien spart keine entsprechenden Eingabetokens.

Für Routineaufgaben als Arbeitsregel angeben: erst Trefferliste und gezielte Ausschnitte; bei Bedarf erweitern. Toolausgaben beispielsweise auf einige Dutzend relevante Treffer oder einen Funktionsbereich begrenzen. Das ist ein praktischer Startwert, keine technische Grenze. Fehlerdiagnosen und Buildlogs zuerst auf relevante Fehlerstellen reduzieren. Bei Erfolg reichen Target, Exitstatus und Testzusammenfassung.

Im selben Kontext bereits gelesene stabile Skills und Vorgaben nicht reflexartig erneut vollständig ausgeben. Unbedingt geltende Regeln weiterhin beachten; nach Änderungen oder Chatwechseln benötigte Informationen erneut prüfen.

### Priorität 2: Spec Kit nach Änderungsart einsetzen

**Direkt am lokalen Workflow begründet.** Vorhandene Anweisungen dürfen nicht durch einen Sparprompt außer Kraft gesetzt werden. Du kannst aber für eine kleine Aufgabe ausdrücklich eine direkte Umsetzung anfordern, ohne einen neuen vollständigen Spec-Kit-Prozess zu starten. Verbindliche fachliche Quellen bleiben maßgeblich.

| Art der Änderung | Angemessener Ablauf |
| --- | --- |
| Textkorrektur, offensichtlicher lokaler Darstellungsfehler, eng begrenzter Bug mit eindeutigem Soll | Direkte Untersuchung → Korrektur → passender Build/Test → kurzer Abschluss; normalerweise kein neues Featureverzeichnis |
| Ergänzung zu einem bestehenden Feature mit bereits vollständiger Spezifikation | Relevante bestehende Anforderungen und betroffene Aufgaben gezielt weiterführen; kein doppeltes Feature nur wegen einer neuen Unterhaltung |
| Unklare fachliche Änderung an Fahrstraße, Schutzregel oder Bedienzustand | Erst konkrete Entscheidung klären und dokumentieren; danach verhältnismäßig planen |
| Neue MQTT-Action, veränderter externer Vertrag, neue Zustandsmaschine oder Datenmigration | Spec Kit mit Quellen, Akzeptanzkriterien, Vertrag, Plan, Aufgaben und passender Konsistenzprüfung |

Das ursprüngliche Feature 004 hat zwar einen kurzen Benutzerauftrag, betrifft aber Modellzustand, Queue, Retain, Protokoll und Tests. Es ist daher kein gutes Argument dafür, jede kleine Codeänderung ohne Planung zu machen. Seine fachliche Stellungsmeldung wurde inzwischen durch Feature 005/M101 abgelöst; für aktuelle Änderungen sind die neuesten Fachquellen maßgeblich.

### Priorität 3: Einen Chat pro zusammenhängendem Ergebnis verwenden

**Durch große protokollierte Eingaben begründet; konkreter Spareffekt nicht gemessen.** Neue fachlich unabhängige Aufgaben in einen neuen Chat legen, besonders nach sehr vielen Toolausgaben. Nicht mitten in einer schwierigen Fehlersuche wechseln, wenn dadurch der gesamte Untersuchungsweg erneut erarbeitet werden müsste.

Ein neuer Chat setzt das Nutzungslimit nicht zurück. Er kann Kontext verkleinern, hat aber zunächst weniger Verlauf und möglicherweise einen anderen Cacheeffekt. Deshalb keine pauschale Regel „immer alle zehn Nachrichten neu starten“.

Die offizielle Anleitung empfiehlt eine Unterhaltung je zusammenhängendem Ergebnis. `/compact` und `/fork` sind CLI-Funktionen; ein Fork bewahrt den bisherigen Verlauf und ist deshalb kein verlässlicher Kontext-Neustart. Verfügbarkeit in deiner konkreten Oberfläche vor Verwendung prüfen. [Quelle: Best Practices](https://learn.chatgpt.com/guides/best-practices)

### Priorität 4: Unteragenten gezielt begrenzen

**Lokal nachgewiesene Verwendung; Einsparung durch Verzicht nicht vermessen.** Kleine Korrekturen und eng begrenzte Analysen standardmäßig mit einem Agenten bearbeiten. Bei größeren Aufgaben nur unabhängig abgrenzbare Teilfragen delegieren, mit wenigen relevanten Quellen und kurzer Ergebnisvorgabe. Vollständige Verlaufskopien und doppelte Repositoryuntersuchungen können den zusätzlichen Agenten teuer machen.

Die lokale Plan-Skill-Version fordert Forschungsagenten an. Wer dauerhaft einen leichteren Planungsablauf möchte, müsste die Workflowvorgaben in einem eigenen, ausdrücklich autorisierten Folgeauftrag anpassen. Dieser Bericht ändert keine Skills. Vorhandene notwendige Gegenprüfung nicht allein wegen der Zahl der Agenten entfernen.

### Priorität 5: Modell, Reasoning und Geschwindigkeit passend wählen

**Allgemeine Empfehlung mit lokaler Ausgangslage:** Dein beobachteter Standard ist bereits Sol/Medium. Zuerst Kontext und Ablauf verbessern; ein Modellwechsel allein beseitigt große Volltextschleifen nicht.

- Einfache, klar prüfbare Änderungen können mit einem kleineren verfügbaren Modell erprobt werden; für fachlich riskante Änderungen an Schutz-/Fahrstraßenlogik oder schwierige Fehlerdiagnosen ein stärkeres Modell verwenden.
- Reasoning nur erhöhen, wenn die Aufgabe davon profitiert. Ein zu schwaches Modell kann durch Fehlversuche insgesamt mehr Aufwand erzeugen.
- Standardgeschwindigkeit als sparsamen Ausgangspunkt wählen, sofern dein Composer sie anbietet. Fast/Ultrafast können laut offizieller Dokumentation mehr Kontingent verwenden; Verfügbarkeit und Bedingungen sind modell-/tarifabhängig. Deine tatsächliche Speed-Stufe ist hier nicht gesichert. [Quelle: Geschwindigkeit](https://learn.chatgpt.com/docs/agent-configuration/speed)

Keine konkrete Modellalternative wird hier als auf deinem Account garantiert verfügbar vorausgesetzt. Für eine belastbare Entscheidung kleine vergleichbare Aufgaben mit konstantem Umfang und gleicher Geschwindigkeitsstufe vergleichen, nicht nur Antwortgeschwindigkeit oder Promptanzahl.

### Priorität 6: Regeln langfristig kürzen, Qualitätsschlüssel erhalten

**Durch das gemessene Inventar begründet; möglicher Umbau ist ein separater Auftrag.** AGENTS.md enthält einen langen Featurekatalog, während `.agents/index.md` bereits ein Katalog ist. Ein schlankerer Regelkern mit eindeutiger Quellenhierarchie und thematischen Einstiegspunkten könnte wiederkehrenden Kontext reduzieren. Fachliche Vorgaben, Quellenstatus und Schutzregeln dürfen dabei nicht verloren gehen.

Nicht pauschal alle `.agents`-Dokumente löschen oder aus dem Zugriff nehmen. Historische Berichte klar als solche behandeln und nur bei relevanter Fragestellung nachladen. Das bereits bestehende Verbot, gemeinsame Tools oder die übergeordnete AGENTS.md eigenmächtig zu ändern, bleibt verbindlich.

Die offizielle Preisseite nennt präzise Prompts, begrenztes Quellenmaterial, kompaktere AGENTS.md und weniger unnötigen MCP-Kontext als Ansatzpunkte. Bei dir sind zwei MCP-Server konfiguriert; die konkrete Einsparung durch Abschalten ist unbekannt. Kein pauschales Entfernen benötigter Werkzeuge und keine Änderung im Rahmen dieser Analyse. [Quelle: Nutzung optimieren](https://learn.chatgpt.com/docs/pricing)

### Priorität 7: Builds und Tests gezielt durchführen

**Allgemeine Empfehlung, an die Projektregeln angepasst.** Einen passenden Build und die relevanten Regressionen nach der Implementierung ausführen. Nach erfolgreicher Prüfung nur bei neuem Code, Fehlern oder ungelösten Risiken wiederholen oder erweitern. Den vollständigen Ablauf nicht nach jeder Dokumentkorrektur neu starten.

Aus diesem Chat ist ein bereits erfolgreicher Build mit vier fokussierten Tests für den damaligen Stand bekannt. Das ist ein historischer Prüfstand, kein aktueller Test des inzwischen erweiterten Projekts. Für diese Analyse wurden keine Builds oder Tests gestartet. Lange lokale Testdauer allein ist kein Beweis für hohen Modellverbrauch; ungezieltes Polling und große Logs sind vermeidbare zusätzliche Interaktionen.

## 7. Entscheidungshilfe: Chat fortsetzen, neu beginnen oder direkt korrigieren?

| Situation | Entscheidung | Benötigte Übergabe |
| --- | --- | --- |
| Noch derselbe Fehler, neue Testergebnisse oder eine konkrete Rückfrage | Chat fortsetzen | Nur neue Befunde und geänderte Randbedingungen |
| Neue unabhängige Aufgabe, vorherige Änderung abgeschlossen | Neuer Chat | Ziel, relevante aktuelle Dateien/Feature, Arbeitsstand und Abnahmeziel |
| Neuer Spec-Kit-Schritt nach sehr umfangreicher Recherche, Artefakte sind aktuell | Neuer Chat kann sinnvoll sein | Explizites Featureverzeichnis und relevante Entwurfsdateien; `.specify/feature.json` vorher gegenprüfen |
| Langer Verlauf, aber wichtige nicht dokumentierte Entscheidung | Zuerst knappe Übergabe sichern, dann entscheiden | Fachentscheidung mit Quelle, offene Punkte, betroffene Dateien; kein kompletter Chatdump |
| Reine lokale Korrektur mit eindeutigem Soll | Direkte Umsetzung ohne neuen vollständigen Spec-Kit-Ablauf | Exakter Fehler, begrenzter Änderungsbereich, passende Prüfung |
| Protokoll-/Datenvertragsänderung oder fachlich ungeklärte Schutzlogik | Bestehendes Feature weiterführen oder Spec Kit verwenden | Verbindliche Quelle, gewünschte Abweichung, Akzeptanzfälle |

Ein neuer Chat übernimmt vorhandene Repositorydateien und geltende Projektanweisungen nach der jeweiligen Oberfläche, aber nicht verlässlich alle früheren Suchergebnisse, nur im Chat getroffenen Entscheidungen, temporären Testbefunde oder offenen Fragen. Ungespeicherte Editoreingaben und Einstellungen des Composer ebenfalls nicht als automatisch übertragen voraussetzen.

**Kurze Übergabevorlage:**

> Projekt estw3, Aufgabe: [ein Ergebnis]. Relevantes Feature: `specs/…`.
> Aktueller Arbeitsstand: [Dateien/Änderungen; vorhandene fremde Änderungen beachten].
> Verbindliche Entscheidung: [ein bis drei Punkte mit Quelle].
> Bereits geprüft: [Befehl und Ergebnis für welchen Stand].
> Offen: [konkreter Rest]. Lies zuerst nur die genannten Stellen und erweitere bei Bedarf.

## 8. Beispiele sparsamer Prompts

Die Dateinamen dienen als konkrete Einstiegspunkte; die Fehlerbeschreibung muss jeweils ergänzt werden. „Kein Spec Kit“ meint keinen neu gestarteten Gesamtworkflow, nicht das Ignorieren verbindlicher Bestandsregeln.

### Kleine Korrektur

> Korrigiere ausschließlich den folgenden Beschriftungsfehler in `toolform.cpp`: [Isttext → Solltext]. Keine neue Funktion und kein neues Spec-Kit-Feature. Beachte AGENTS.md, lies zuerst die betroffene Stelle und direkte Aufrufer; keine vollständigen Dateidumps. Führe die zur Änderung passende Prüfung aus. Melde Änderung und Ergebnis in höchstens fünf Sätzen.

### Begrenzte Analyse

> Untersuche nur, warum [reproduzierbares Verhalten] bei [konkretem Ablauf] auftritt. Einstieg: `lupeform.cpp`, Symbol [Name], und [einschlägiger Fachabschnitt]. Arbeite zunächst mit Symbolsuche und gezielten Ausschnitten. Keine Änderungen und keine Unteragenten. Liefere höchstens drei belegte Ursachen mit Dateistellen und den kleinsten sinnvollen nächsten Prüfschritt. Weitere Bereiche nur öffnen, wenn eine konkrete Abhängigkeit dorthin führt.

### Größere Funktion

> Erweitere estw3 um [Funktion]. Verbindliches Soll: [Fachquelle oder konkrete gewünschte Änderung]. Bestehendes Feature: `specs/…`; keine doppelte Neuspezifikation. Nutze den erforderlichen Spec-Kit-Schritt und halte Artefakte auf das fachlich nötige Maß begrenzt. Trenne neue Anforderungen von Bestandsschutz. Delegiere nur unabhängige Teilfragen mit klar begrenzten Quellen. Nach Umsetzung: gezielter Anwendungsbuild, relevante Regressionen und kurze Liste offener manueller Prüfungen. Keine zusätzliche Generalüberarbeitung.

Für einen ausdrücklich aufgerufenen Skill gelten weiterhin dessen Workflowregeln. Wenn diese selbst den unnötigen Aufwand erzeugen, muss ein vereinfachter Workflow gesondert vereinbart werden; ein widersprüchlicher Zusatzsatz garantiert keine Einsparung.

## 9. Was du für eine genauere Zuordnung selbst nachsehen kannst

Für ein bis zwei typische Fälle reichen folgende Angaben; Zugangstoken, API-Keys und komplette private Chatarchive sind nicht erforderlich:

1. Tarif und Oberfläche; ob die Nutzungsanzeige ein gemeinsames ChatGPT-/Codex-Kontingent beschreibt.
2. Exakter Limittext: Fünf-Stunden-, Wochen-, Modell-/Featurelimit oder fehlende Credits; dazu Resetzeit.
3. Verbleibende Prozentanzeige unmittelbar vor und nach einer abgegrenzten Aufgabe, jeweils mit lokaler Uhrzeit. War das Fenster tatsächlich frisch?
4. Modell, Reasoning und Speed aus dem Composer beziehungsweise `/status`, nicht nur die globale Konfiguration.
5. Welche weiteren Codex-, Cloud-, Review-, ChatGPT-, Voice-, Bild- oder Workspace-Aufgaben im selben Zeitraum aktiv waren. Ein offener Tab allein zählt hier nicht als aktive Aufgabe.
6. Ob ein aktives Goal oder eine Automation Aufgaben fortsetzen konnte. Ich habe deren vollständigen accountweiten Zustand nicht abgefragt.
7. Wie groß der Chat ungefähr war, welche Spec-Kit-Phasen liefen und ob Unteragenten verwendet wurden.
8. Für eine sparsame Vergleichsmessung: ähnliche kleine Aufgaben einmal direkt in einem neuen Chat und einmal im bisherigen Workflow bearbeiten, gleiche Modell-/Reasoning-/Speed-Einstellungen, Prozentstände und tatsächliche Qualität notieren. Gleiche Änderung nicht versehentlich zweimal am Arbeitsstand ausführen.

Falls die Nutzung trotz dieser Eingrenzung unerklärlich bleibt, kann eine Supportanfrage mit Zeitfenster, Limittyp, Modell und wenigen betroffenen Sitzungsreferenzen sinnvoll sein. Die Protokolle belegen schnellen Anstieg, aber keine Kontofehlberechnung. Lokale Tokensummen sollten dabei als Diagnosewerte, nicht als behauptete offizielle Rechnung bezeichnet werden.

## 10. Reproduzierbarkeit und Quellen

### Lokale Belege

- Projektinventar und relevante Inhalte aus `AGENTS.md`, `.agents/index.md`, `.agents/skills/`, `.specify/memory/constitution.md`, `.specify/templates/`, `specs/` und `CMakeLists.txt`.
- Nur ausgewählte, unkritische Felder aus `C:/Users/rents/.codex/config.toml`; keine Zugangsdaten.
- Projektpassende Sitzungsprotokolle unter `C:/Users/rents/.codex/sessions/2026/`, insbesondere Dateien mit den Datums-/Startnamenspräfixen `rollout-2026-12-21T07-24-50`, `rollout-2026-12-21T15-00-29`, `rollout-2026-12-20T11-23-51` und der bestehende Chat `rollout-2026-12-07T16-54-47`.
- Für Limitpaare: `event_msg` → `token_count` → `rate_limits`, gefiltert auf `codex`/300 Minuten und unveränderten Resetwert. Für Tokens: `token_usage_record.usage` und die kumulierten Threadwerte, nicht aufsummierte kumulierte Snapshots.
- Größen-/Verbrauchsangaben dieses Berichts sind ein untersuchter Stand. Laufende neue Arbeit, einschließlich dieser Analyse, kann weitere Protokolleinträge und Nutzung erzeugen. Die Untersuchung selbst ist nicht kontingentfrei.

### Offizielle Webquellen, abgerufen am 21.12.2026

1. [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan).
2. [Understanding ChatGPT and Codex shared usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits).
3. [Pricing: Limits, Token-/Creditraten und Kontextfaktoren](https://learn.chatgpt.com/docs/pricing).
4. [Fast and Ultrafast modes](https://learn.chatgpt.com/docs/agent-configuration/speed).
5. [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).
6. [Build skills: schrittweises Laden](https://learn.chatgpt.com/docs/build-skills).
7. [Best practices: Kontext und zusammenhängende Chats](https://learn.chatgpt.com/guides/best-practices).
8. [Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex).

Die bisherigen `developers.openai.com/codex/…`-Dokumentationslinks leiteten beim Abruf teilweise auf `learn.chatgpt.com` um. Verwendet wurden offizielle Seiten, keine Forenberichte als Beweis für deine individuelle Situation. Preise, Modellangebot und Shared-Usage-Rollout können sich ändern; deshalb gehört die tatsächliche Nutzungsanzeige zu einer späteren Vergleichsmessung.
