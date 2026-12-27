# Unabhängiges Code-Review – DataViewerNew

Datum: 27.12.2026  
Geprüfter Git-Stand: `5be8b55b` (Arbeitsverzeichnis zu Beginn sauber)

## Auftrag und Vorgehen

Bewertet wurde die vorhandene Implementierung, insbesondere WinForms-Lebenszyklen, asynchrone Aufrufe, Fehlerbehandlung, Tabellenfilter, Nachladen und Datenbankressourcen. Speckit-Spezifikationen und die Verzeichnisse `specs` und `.specify` wurden nicht als Bewertungsgrundlage verwendet. Bestehende Projektdateien wurden nicht geändert. Diese Berichtsdatei ist die einzige Ergänzung im Projekt.

Die Prüfung kombinierte statische Codeanalyse mit einem separaten Testprogramm im temporären Verzeichnis. Dieses kompilierte die aktuellen C#-Quelldateien aus `src` außerhalb des Projekts; für MySqlConnector wurde die bereits vorhandene DLL referenziert. Die Prüfungen verwendeten synthetische Verbindungsdaten und kontrollierte Testimplementierungen. Es gab keine Verbindung zu produktiven Datenbanken oder BigTable-Diensten. Die vorhandene Testsuite wurde auszugsweise auf ihre Abdeckung untersucht, aber nicht vollständig ausgeführt. Die isolierte Kompilierung ersetzt keinen vollständigen Solution-Build.

**Ergebnis:** Sechs konkrete Fehler wurden durch isolierte Ausführung bestätigt. Hinzu kommt ein aus dem Code ableitbares Skalierungsproblem. Zwei Befunde haben hohe Priorität, weil sie den UI-Thread beziehungsweise unbehandelte Ausnahmen betreffen.

**Zu den gemeldeten Null-Referenzen:** Eine konkrete `NullReferenceException` wurde in den durchgeführten Prüfungen nicht reproduziert. Die Konstruktion von `TableContentForm` und `OptionsForm` war im isolierten Test erfolgreich. Ohne Stacktrace lässt sich die genaue Ursache der beobachteten Abstürze nicht seriös behaupten. Die folgenden Befunde sind unabhängig davon nachweisbare Fehler; insbesondere R1 und R2 sind für die weitere Absturzdiagnose relevant.

## Übersicht

P1 = vorrangig beheben: Threadingfehler oder unbehandelte Ausnahme im UI-Aufrufpfad.  
P2 = beheben: Funktionsverlust, Ressourcenproblem oder erhebliche Beeinträchtigung bei größeren Datenmengen.

| ID | Priorität | Befund | Nachweis |
| --- | --- | --- | --- |
| R1 | P1 | Asynchroner Programmeinstieg verliert den STA-Thread | Isoliert bestätigt |
| R2 | P1 | Fehler beim Cursor-Schließen unterbrechen Refresh und entweichen in UI-Ereignisse | Isoliert bestätigt |
| R3 | P2 | Ein verspätet geöffneter Cursor kann nach Fensterschluss dauerhaft zurückbleiben | Isoliert mit kontrolliert verzögerter Operation bestätigt |
| R4 | P2 | Gesamtzahl und gefilterte Anzahl werden im Nachladezustand vertauscht | Isoliert bestätigt |
| R5 | P2 | Schon das Bearbeiten eines Filters verliert den Nachladezustand | Isoliert bestätigt |
| R6 | P2 | Ein zweiter Nachladefehler löscht die Wiederholungsmöglichkeit | Isoliert bestätigt |
| R7 | P2 | Jeder Nachladeblock baut sämtliche Grid-Zeilen neu auf | Statisch belegt; keine Lastmessung |

## R1 – Der Programmeinstieg verliert nach dem ersten asynchronen Laden den STA-Thread

**Fundstellen:** `src/DataViewerNew.App/Program.cs`, Zeilen 9–27; `src/DataViewerNew.Infrastructure/LocalSettings/JsonProgramOptionsStore.cs`, Methode `LoadAsync`.

`Main` ist mit `[STAThread]` markiert, wartet jedoch vor dem Erzeugen des Hauptfensters auf `optionsStore.LoadAsync()`. Zu diesem Zeitpunkt existiert noch kein WinForms-Synchronisationskontext. Sobald der Lesevorgang tatsächlich asynchron abgeschlossen wird, kann die Fortsetzung auf einem Threadpool-Thread laufen. Das Attribut stellt für diese Fortsetzung keinen STA-Thread her.

Damit können sowohl `new MainForm(...)` als auch `Application.Run(mainForm)` auf einem MTA-Thread ausgeführt werden. WinForms-Funktionen mit OLE-/STA-Anforderungen können dann Ausnahmen auslösen. Dass ein Fenster zunächst angezeigt wird, beweist deshalb keinen korrekten Start. Abhängig vom synchronen oder asynchronen Abschluss des Optionslesens kann sich das Verhalten unterscheiden.

**Nachweis:** In einem separaten `[STAThread]`-Einstieg wurde ohne Synchronisationskontext dieselbe `JsonProgramOptionsStore.LoadAsync()`-Implementierung mit einer lokalen JSON-Datei aufgerufen:

```text
Before options await: STA, context=null
After options await: MTA, context=null
```

**Empfehlung:** Den Einstieg bis einschließlich `Application.Run` auf einem ausdrücklich kontrollierten STA-Thread halten. Beispielsweise Optionen vor dem UI-Start synchron laden oder den asynchronen Ladevorgang erst innerhalb der laufenden WinForms-Nachrichtenschleife ausführen. Ein zusätzliches `[STAThread]` an Hilfsmethoden löst das Problem nicht.

**Gezielte Absicherung:** Den echten Produktionseinstieg mit vorhandener Optionsdatei und garantiert verzögertem Laden prüfen. Die bestehenden Prozesstests erzeugen selbst einen STA-Thread und rufen dort `Application.Run` auf (`tests/DataViewerNew.Tests/Process/ProcessTestHost.cs`, Zeilen 19–61). Sie durchlaufen den problematischen Options-`await` aus `Program.Main` nicht.

## R2 – Eine Ausnahme beim Cursor-Schließen lässt den Refresh unvollständig und entweicht in den UI-Aufrufpfad

**Fundstellen:** `src/DataViewerNew.Core/TableContent/TableContentPresenter.cs`, Zeilen 115–140; `src/DataViewerNew.App/TableContentForm.cs`, Refresh-Click-Handler und `ApplyFiltersAsync`; `src/DataViewerNew.Infrastructure/MariaDb/MariaDbTableContentReader.cs`, Zeilen 367–379.

`ApplyAsync` legt zuerst einen neuen Auftrag ab und veröffentlicht den Zustand `Loading`. Danach wartet es auf `CloseContinuationAsync`. Erst nach diesem Warten wird `EnsurePumpStarted()` aufgerufen.

Wirft das Schließen des bisherigen Cursors eine Ausnahme und ist die bisherige Pumpe bereits beendet, wird die neue Pumpe nicht gestartet. Der Presenter bleibt im Ladezustand, obwohl die neue Leseoperation gar nicht begonnen hat. Zusätzlich wird die Ausnahme bis zum asynchronen UI-Ereignishandler weitergereicht, der sie nicht abfängt. Auch im echten Reader wird `lease.Cursor.DisposeAsync()` ohne Umwandlung in einen kontrollierten Fehler ausgeführt.

**Nachweis:** Nach einer abgeschlossenen ersten Abfrage wurde das Cursor-Schließen kontrolliert mit einer `IOException` beendet:

```text
Refresh close failure: IOException
After refresh close failure: state=Loading, readerCalls=1
```

Der zweite Leseaufruf blieb aus. Der Nachweis betrifft die fehlende Fehlerabsicherung; ein konkreter produktiver MySQL-Dispose-Fehler wurde ohne Datenbank nicht erzwungen.

**Auswirkung:** Unbehandelte UI-Ausnahme, gegebenenfalls Programmabbruch entsprechend der WinForms-Fehlerbehandlung, sowie eine Ansicht, die in einem unvollständigen Ladezustand stehen bleibt.

**Empfehlung:** Das Schließen des alten Cursors als fehlertoleranten Ressourcenabschluss behandeln. Für den neuen Auftrag muss auch im Fehlerfall ein definierter Abschluss oder ein garantierter Pumpenstart erfolgen. Fehler an der Grenze zu `async void`-UI-Ereignissen kontrolliert behandeln und diagnostisch protokollieren.

**Gezielte Absicherung:** Refresh nach einer erfolgreichen Abfrage; Cursor-Schließen schlägt fehl. Prüfen, dass weder eine unbehandelte Ausnahme noch ein dauerhaft wartender Ladeauftrag zurückbleibt.

## R3 – Ein verspäteter initialer Cursor kann nach Fensterschluss verwaisen

**Fundstellen:** `src/DataViewerNew.Infrastructure/MariaDb/MariaDbTableContentReader.cs`, Zeilen 193–256, insbesondere 229–232; `src/DataViewerNew.Core/TableContent/TableContentPresenter.cs`, Zeilen 199–242 und 325–330.

Der Reader registriert einen nicht ausgeschöpften Cursor in `_cursors`, bevor der Presenter die zugehörige `RowsAvailable`-Meldung übernommen hat. Erst durch diese Meldung erfährt der Presenter die Cursor-ID.

Schließt das Fenster während des initialen Ladens, kennt `Close()` diese ID noch nicht. Kommt anschließend ein bereits fertig werdender beziehungsweise verzögert abgeschlossener Lesevorgang zurück, kann der Reader den Cursor weiterhin registrieren. Der Presenter verwirft die verspätete Meldung zwar korrekt, schließt den darin enthaltenen Cursor aber nicht. Die lokalen Referenzen im Reader wurden bereits auf `null` gesetzt, sodass auch dessen `finally` die Ressource nicht mehr freigibt.

**Nachweis:** Der echte `MariaDbTableContentReader` wurde mit einer kontrollierten Session verwendet. Der erste Cursorblock wurde verzögert und erst nach `presenter.Close()` freigegeben. Die Testoperation bildete ausdrücklich einen Abschluss trotz zwischenzeitlicher Cancellation ab:

```text
Close during initial batch: retained cursors=1, cursor disposed=False
```

Dies bestätigt den fehlenden Ressourcenabschluss in dieser Ablaufreihenfolge. Wie häufig sie mit einem echten Server auftritt, wurde nicht gemessen.

**Auswirkung:** Der prozessweit gemeinsam verwendete Reader kann Cursor und zugehörige Verbindungen über die Fensterlebensdauer hinaus halten. Wiederholte Vorgänge können den Verbindungspool belasten und spätere Ladevorgänge scheitern lassen.

**Empfehlung:** Die Übergabe des Cursors an den Presenter ausdrücklich absichern. Nicht übernommene Cursor müssen beim Abbruch oder Verwerfen einer Generation geschlossen werden. Zusätzlich sollte der Reader einen vollständigen Ressourcenabschluss für seine registrierten Cursor anbieten. Ein einzelner Cancellation-Check reduziert das Zeitfenster, ersetzt aber keine eindeutige Besitzübergabe.

**Gezielte Absicherung:** Fenster schließen oder Generation wechseln, während die erste Cursorantwort noch aussteht; nach einem verspäteten Abschluss müssen Registry und Sessionressourcen freigegeben sein.

## R4 – Gesamtzahl und gefilterte Anzahl sind im Nachladezustand vertauscht

**Fundstellen:** `src/DataViewerNew.Core/TableContent/TableContentPresenter.cs`, Zeilen 450–459; `src/DataViewerNew.Core/TableContent/ContentLoadState.cs`, Konstruktor und `HasMore`.

Der Konstruktor von `ContentLoadState` erwartet nach den Zeilen zuerst `filtered`, dann `total`. `PublishSnapshotWithCounts` übergibt dagegen `total`, dann `filtered`.

Der sichtbare Snapshot enthält dadurch korrekte Zähler, während `snapshot.Load` dieselben Zähler vertauscht enthält. Die Entscheidung über weitere Datensätze verwendet `Load.Filtered` und damit in diesem Pfad die falsche Anzahl.

**Nachweis:** Eine initiale Antwort mit Gesamtzahl 200, gefilterter Anzahl 150 und offenem Cursor ergab:

```text
Counts: snapshot filtered=150, load filtered=200, snapshot total=200, load total=150
```

**Auswirkung:** Nachladeaktionen orientieren sich an der Gesamtzahl statt am Filterergebnis. Bei unterschiedlichen Verfügbarkeitszuständen der beiden Zähler können Aktionen auch fälschlich freigegeben oder gesperrt werden. Weil Zeilen und Zähler parallel geladen werden, hängt der abschließende Zustand zusätzlich von ihrer Ankunftsreihenfolge ab.

**Empfehlung:** Diese Übergaben mit benannten Argumenten ausführen und die Gleichheit zwischen Snapshot-Zählern und Nachladezählern als Invariante absichern.

**Gezielte Absicherung:** Unterschiedliche Zähler, beispielsweise Gesamtzahl 1.000 und Filterergebnis 150, mit verschiedenen Ankunftsreihenfolgen sowie separat fehlgeschlagenen Zählerabfragen testen. Tests mit gleichen Zählerwerten erkennen den Fehler nicht.

## R5 – Eine Filtereingabe löscht die Cursorinformationen des angezeigten Ergebnisses

**Fundstellen:** `src/DataViewerNew.Core/TableContent/TableContentPresenter.cs`, Zeilen 60–77 und 599–611; `src/DataViewerNew.Core/TableContent/ContentSnapshot.cs`, Erzeugung des Standard-`Load`-Zustands.

`SetDraft` ruft `PublishCurrentState` auf. Diese Methode erzeugt einen neuen Snapshot, übernimmt den vorhandenen `Load`-Zustand jedoch nicht. Der automatisch erzeugte Ersatz kennt weder `ContinuationId` noch `RetryAfterId` und bildet auch ein laufendes Nachladen nicht zuverlässig ab.

Dadurch verliert bereits die Bearbeitung eines noch nicht angewendeten Filters die Möglichkeit, das bisher angezeigte Ergebnis weiterzuladen. Derselbe Pfad wird auch bei einer fehlgeschlagenen Filtervalidierung benutzt.

**Nachweis:** Nach einer erfolgreichen Abfrage mit offenem Cursor wurde nur `SetDraft(0, "x")` aufgerufen:

```text
Before SetDraft: continuation=c1, canMore=True
After SetDraft: continuation=null, canMore=False
```

**Auswirkung:** „Weitere“ und „Alle“ werden nach einer bloßen Filtereingabe deaktiviert. Selbst das Zurücksetzen des Eingabetextes stellt die verlorene Cursorinformation im Snapshot nicht wieder her; ein erneuter Refresh ist erforderlich.

**Empfehlung:** Beim Publizieren reiner Entwurfs- und Validierungsänderungen den bestehenden Nachladezustand erhalten. Änderungen an Filterentwürfen und Änderungen am tatsächlich geladenen Ergebnis sollten unterschiedliche Zustandsübergänge haben.

**Gezielte Absicherung:** Entwurf ändern, zurücksetzen und ungültigen Zahlenfilter eingeben, jeweils bei offenem Cursor und während eines laufenden Nachladevorgangs.

## R6 – Der zweite Nachladefehler löscht die Wiederholungs-ID

**Fundstelle:** `src/DataViewerNew.Core/TableContent/TableContentPresenter.cs`, Zeilen 517–546, insbesondere `_retryAfterId = _continuationId`.

Beim ersten Nachladefehler kopiert `PublishContinuationFailed` die aktuelle Cursor-ID nach `_retryAfterId` und setzt `_continuationId` auf `null`. Schlägt anschließend auch der Wiederholungsversuch fehl, wird dieselbe Zuweisung erneut ausgeführt. Da `_continuationId` bereits `null` ist, wird jetzt die noch benötigte Wiederholungs-ID gelöscht.

**Nachweis:** Zwei aufeinanderfolgende `DataUnavailable`-Antworten nach einer erfolgreichen Anfangsabfrage:

```text
First continuation failure: retry=c4, canMore=True
Second continuation failure: retry=null, canMore=False
```

**Auswirkung:** Nach einem zweiten vorübergehenden Verbindungs- oder Timeoutfehler kann der Benutzer das Nachladen nicht erneut versuchen. Die bereits geladenen Zeilen bleiben sichtbar, die Ansicht bietet aber keine weitere Fortsetzung an.

**Empfehlung:** Bei einem fehlgeschlagenen Wiederholungsversuch die vorhandene Wiederholungsidentität erhalten. Sie erst bei erfolgreicher Fortsetzung, bewusstem Refresh oder endgültigem Schließen verwerfen.

**Gezielte Absicherung:** Mindestens zwei Fehler hintereinander und danach eine erfolgreiche Wiederholung testen. Der vorhandene Test `MoreAppendsBatchAndRetryDoesNotDuplicateAcceptedRows` prüft einen Fehler mit anschließend erfolgreicher Wiederholung; dieser zusätzliche Fehlerpfad fehlt dort.

## R7 – Inkrementelles Laden baut für jeden Block das gesamte Grid erneut auf

**Fundstellen:** `src/DataViewerNew.App/TableContentForm.cs`, Zeilen 492–518, insbesondere `Rows.Clear()` und die Schleife über sämtliche Ergebniszeilen; `src/DataViewerNew.Core/TableContent/TableContentPresenter.cs`, Zeile 389.

Jeder erfolgreiche Nachladeblock erzeugt eine neue Gesamtliste aus allen bisherigen und neuen Zeilen. `BindRows` löscht anschließend sämtliche Grid-Zeilen und erzeugt sie aus dieser Gesamtliste erneut. Dieser Aufbau geschieht auf dem UI-Thread. Auch mehrere Zustandsobjekte kopieren die Zeilensammlungen jeweils in neue Arrays.

Bei 100.000 Zeilen und Blöcken zu 100 Zeilen werden über den gesamten Ladevorgang ungefähr 50 Millionen Grid-Zeilen erzeugt, obwohl am Ende nur 100.000 benötigt werden. Die Zahl der Zellzuweisungen steigt zusätzlich mit der Spaltenzahl.

**Auswirkung:** „Alle“ kann bei großen Tabellen lange UI-Blockaden, hohe Allokationslast und erheblichen Speicherbedarf verursachen. Dies ist ein konkreter Skalierungsfehler; ein tatsächlicher Speicherabbruch wurde in diesem Review nicht provoziert.

**Empfehlung:** Beim Fortsetzen ausschließlich die neuen Zeilen anfügen. Für große Datenmengen VirtualMode oder eine geeignete Datenbindung prüfen und unnötige vollständige Kopien reduzieren. Den Aufwand pro Nachladeblock messen.

**Gezielte Absicherung:** Beispielsweise 10.000 und 100.000 Zeilen mit mehreren Spalten laden und Reaktionsfähigkeit, Speicherbedarf sowie erzeugte Grid-Zeilen erfassen. Kleine Tests mit 100–150 Zeilen zeigen diese Größenordnung nicht.

## Diagnosefähigkeit und nächste Schritte

Mehrere allgemeine `catch`-Blöcke verwerfen die eigentliche Ausnahme vollständig, unter anderem in `WinFormsTableContentDialogService.Open` und `TableContentPresenter.RunRequestAsync`. Für die Benutzeroberfläche sind neutrale Fehlermeldungen sinnvoll; ohne zusätzliche technische Diagnose verschwinden jedoch Exception-Typ, Stacktrace und auslösender Aufrufpfad. Das erschwert gerade die Untersuchung der gemeldeten Null-Referenzen.

Für die weitere Fehlersuche sollten technische Fehler mit Exception-Typ, Stacktrace, Zeitpunkt, Aktion und Request-Generation erfasst werden. Verbindungskennwörter, Connection-Strings und sensible Tabelleninhalte gehören nicht in solche Protokolle. Fehlererfassung sollte einen definierten Fehlerzustand unterstützen; sie sollte nicht pauschal jede Ausnahme verschlucken und die Anwendung in unbekanntem Zustand weiterlaufen lassen.

Empfohlene Bearbeitungsreihenfolge:

1. R1 und R2 beheben und den tatsächlichen Produktionseinstieg sowie UI-Fehlerpfade absichern.
2. Mit R3 die Besitzübergabe und Freigabe der Cursor schließen.
3. R4 bis R6 als Zustandsfehler mit gezielten Regressionstests beheben.
4. R7 mit größeren synthetischen Ergebnissen messen und den Grid-Aufbau auf echtes Anhängen umstellen.
5. Den nächsten gemeldeten Null-Referenzfehler mit vollständigem Stacktrace einer konkreten Codezeile zuordnen.

## Einordnung des bestehenden Codes

Positiv sind die weitgehende Trennung von UI, Presenter und Infrastruktur, die Validierung vieler Modellinvarianten, parametrisierte Filterwerte sowie das Verwerfen veralteter Generationen. Deshalb wäre eine pauschale Ergänzung von Nullprüfungen kein hinreichender Lösungsansatz. Die bestätigten Probleme betreffen vor allem Threadzugehörigkeit, Ressourcenbesitz und das konsistente Übertragen bereits vorhandener Zustandsinformationen.

Es wurden keine Korrekturen am bestehenden Code vorgenommen und keine Spezifikationsabweichungen bewertet.
