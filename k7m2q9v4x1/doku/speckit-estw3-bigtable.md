/speckit-specify Stelle in estw3 die dauerhafte Speicherung der MariaDB-Verbindungsdaten vom lokalen Key-Value-Store auf den zentralen BigTable-Dienst um. Die Verbindungsdaten werden ausschließlich über das Setup von estw3 verwaltet. Unterstützt werden Anlegen und Bearbeiten, ausdrücklich kein Löschen. Erstelle eine deutschsprachige Feature-Spezifikation mit priorisierten, unabhängig prüfbaren Benutzerfällen, nummerierten Anforderungen, Grenzfällen und messbaren Abnahmekriterien. Berücksichtige AGENTS.md, die Projektvorlagen und die dort verlangte Trennung zwischen Bestandserhaltung, Feature-Anforderungen und Abnahme. Dieser Schritt dient nur der Spezifikation. Keine Produktivdaten lesen, übertragen oder ändern.

# Ziel und Abgrenzung

Als Anwender möchte ich MariaDB-Verbindungsdaten einmal im Setup von estw3 anlegen oder bearbeiten und anschließend von estw3 sowie allen anderen abhängigen Datenkonsumenten aus einer gemeinsamen BigTable-Quelle beziehen können.

Die aktive Verbindung bleibt eine lokale Einstellung von estw3. Die gemeinsamen Verbindungsdaten liegen in BigTable; die lokale estw3-Konfiguration enthält künftig nur die aktive Profil-ID und die übrigen lokalen Einstellungen. Änderungen an einem Profil wirken dadurch nach dessen erneuter Auflösung auf alle abhängigen Konsumenten. Ein Wechsel der aktiven Profil-ID in einer estw3-Instanz wirkt nicht auf andere Installationen oder Konsumenten.

## Verbindliche Annahmen

- Es gibt keine eigenständige Verwaltungsanwendung für Verbindungsdaten. Die neue Spezifikation darf weder eine solche Komponente noch einen Aufrufer oder eine Referenzanwendung voraussetzen.
- `Connections` in BigTable ist die einzige dauerhafte Quelle der MariaDB-Verbindungsdaten. estw3 ist die Verwaltungsoberfläche für diese Datensätze.
- Das Setup bietet in der Verbindungsverwaltung **Neu** und **Bearbeiten**. Es gibt keine Löschfunktion, keine Löschbestätigung und keinen Löschvorgang gegen BigTable. Bestehende Datensätze bleiben erhalten.
- Abhängige Datenkonsumenten können die zentralen Verbindungsdaten über denselben eindeutigen Vertrag lesen. Sie dürfen keine unabhängige dauerhafte Kopie als fachlich maßgebliche Quelle erzeugen.
- Der Wechsel betrifft sämtliche MariaDB-Profile einschließlich Passwörtern. DataSource, CSV-Pfad, MQTT, Startzähler und Lupenansicht bleiben lokal. Die eigentlichen Stellwerksdaten, MariaDB-Tabellen, CSV-Daten und mrdb-Daten werden nicht migriert.
- Außerhalb von estw3 liegende Datenkonsumenten und der BigTable-Server werden durch dieses Feature nicht geändert. Ihre Nutzung der gemeinsamen Datenbank und des gemeinsamen Dokumentformats ist dennoch verbindlich zu berücksichtigen.
- Die bestehende, direkte Ausführung von BigTable-Schreibzugriffen im Produktivsystem ist während Spezifikation und Test nicht erlaubt.

## Nachvollziehbare Projektquellen

Alle Pfade sind relativ zu `csharp/CPP/estw/estw3`.

- `.agents/index.md` und `.agents/estw.md` beschreiben die unterstützten Datenquellen und den Setup-/Ladepfad.
- `.agents/MARIADB_VERBINDUNGEN.md`, `configform.cpp`, `mariaconnectionforms.cpp`, `configsettings.h/.cpp` und die zugehörigen Tests definieren die bestehende Bedienung, Arbeitskopie und Validierung. Bestehendes Löschverhalten wird ausdrücklich durch die neue Anforderung „kein Löschen“ ersetzt.
- `.agents/lademechanismus_daten.md` bleibt für verzögertes Laden und die zentrale Auflösung der aktiven MariaDB-Verbindung maßgeblich.
- `main.cpp`, `loadConfig()` und `saveConfig()` zeigen die bisherige lokale Ablage. `../../tools/kvs.h` und die lokalen Konfigurationsschlüssel sind Eingabequellen für die einmalige Übernahme, keine zukünftige dauerhafte Quelle der Verbindungsdaten.
- `../../module/main.cpp`, Abschnitt `SOURCE_BT`, und die vorhandenen BigTable-Nutzer zeigen den HTTP-Formularzugriff. Für Verbindungsdaten sind ausschließlich die Aktionen zum Laden und Schreiben zulässig.
- Die Projektvorlagen unter `.specify/templates/overrides/` und die Vorgaben in `AGENTS.md` sind für die spätere `/speckit-specify`-Erzeugung maßgeblich.

# P1 – Vorhandene Verbindungen zentral laden, auswählen und verwenden

FR-01 Bei aktivem DataSource `MariaDB` muss estw3 das lokal gewählte Profil aus BigTable `Connections` auflösen. Beim Öffnen der Verbindungsverwaltung und vor der erstmaligen Verwendung nach einem Programmstart muss der aktuelle gemeinsame Bestand geladen werden. Bei CSV und mrdb müssen Programmstart, lokale Einstellungen und Datenzugriff auch ohne Netzwerk oder BigTable-Schlüssel funktionieren.

FR-02 Die geladenen Profile sind nach Namen ohne Beachtung der Großschreibung zu sortieren. Die Setup-Combobox bestimmt die aktive lokale Profil-ID. Zeilenmarkierung und Bearbeiten ändern die Auswahl nicht. Das Hauptfenster zeigt weiterhin Namen, Host und Port der aktiven Verbindung. Nach erfolgreichem Setup-Speichern wird der geladene Stellwerksdatenbestand wie bisher verworfen und erst bei Bedarf neu geladen.

FR-03 Ein erfolgreich geladener leerer Bestand ist zulässig. Fehlt die lokal gewählte ID, darf keine andere Verbindung automatisch gewählt werden. Die Auswahl ist als fehlend zu kennzeichnen und führt für eine Korrektur zum Setup. MariaDB darf ohne gültige Auswahl gespeichert werden; vor einem Datenzugriff ohne gültiges Profil ist verständlich auf das Setup zu verweisen. Beim Anlegen des ersten Profils in einer leeren Liste wird dieses Profil lokal vorausgewählt.

FR-04 Änderungen am zentralen Bestand sind spätestens beim erneuten Laden der Verbindungsverwaltung erkennbar. Aktualisieren darf offene Eingaben nicht ohne Rückfrage überschreiben. Wird eine geänderte aktive ID während einer laufenden Sitzung erkannt, muss deren erneute Verwendung bestätigt oder ausdrücklich aktualisiert werden.

# P1 – Verbindungen im Setup neu anlegen und bearbeiten

FR-05 Der bestehende Weg `Setup → MariaDB → Verbindungen verwalten` bleibt erhalten. Die Liste bietet nur **Neu**, **Bearbeiten**, **OK** und **Abbrechen**; ein Löschbefehl darf weder im Kontextmenü noch an anderer Stelle angeboten werden. **Bearbeiten** wird über das Kontextmenü oder einen Doppelklick geöffnet. **Neu** startet mit Port 3306 und leerem Profil.

FR-06 Das Detailfenster behält maskiertes Passwort, Namensfeld, Host, Port, Datenbank, Benutzer, freiwilliges **Testen**, **Speichern** und **Abbrechen** bei. Testen verwendet die aktuellen Eingaben, verändert aber weder Liste noch Auswahl noch BigTable. Detail-Speichern ändert ausschließlich die Arbeitskopie; erst **Speichern im Setup** überträgt neue oder geänderte Profile nach bestätigtem Differenzvergleich.

FR-07 Umbenennen erhält die stabile ID. Neue Profile erhalten einmalig eine eindeutige GUID. Eine Bearbeitung darf die ID nicht verändern. Es gibt weder eine Umwandlung von „Bearbeiten“ in „Neu“ noch eine automatische Neuanlage, nur weil eine ID extern geändert oder entfernt wurde.

FR-08 Abbrechen vor dem ersten erfolgreichen BigTable-Schreibversuch verwirft die Arbeitskopie nach Rückfrage und lässt den zentralen Bestand unverändert. Eine reine Änderung der lokal aktiven Auswahl erzeugt keinen Profil-Schreibzugriff. Schließen der Verwaltung nach erfolgreichem Detail-Speichern übernimmt lediglich die Arbeitskopie in das offene Setup.

# P1 – Zentraler BigTable-Vertrag

FR-09 Für die Datenbank `Connections` wird der bestehende BigTable-HTTPS-Dienst unter `https://www.rentsch-online.net/bigtable/bt_action.php` verwendet. Endpunkt und Sicherheitsschlüssel werden über `ESTW_BIGTABLE_URL` und `ESTW_BIGTABLE_SECURITY_KEY` konfiguriert. Der Schlüssel wird nicht dauerhaft in der Konfiguration gespeichert. Fehlt er, erhält der Anwender vor dem Senden einen verständlichen Hinweis.

FR-10 BigTable-Kommunikation verwendet HTTPS mit Zertifikatsprüfung, ein Zeitlimit von 15 Sekunden je Anfrage, UTF-8-Formulardaten mit `application/x-www-form-urlencoded` und die Felder `sr`, `a` und `db=Connections`. Sonderzeichen einschließlich Plus, Prozent, Gleichheitszeichen und kaufmännischem Und werden verlustfrei übertragen. Längere Anfragen blockieren die Oberfläche nicht, und doppelte Speichervorgänge werden verhindert.

| Vorgang | `a` | Weitere Formularfelder |
| --- | --- | --- |
| Liste laden | `12` | `keymask=%` |
| Anlegen oder aktualisieren | `21` | `key=GUID`, `value=JSON-Text`, `timestamp=0` |

FR-11 estw3 darf gegen `Connections` nur Laden und Speichern über die oben aufgeführten Aktionen ausführen. Es darf keinen Löschendpunkt, keine Löschaktion und kein überschreibendes Leeren der Datenbank verwenden. Eine fehlende Funktion zum Löschen ist Teil des Fachvertrags und kein Migrationstempo oder optionaler Komfort.

FR-12 Erfolg setzt einen erfolgreichen HTTP-Status, gültiges Antwort-JSON, die angeforderte Action und `Error = 0` voraus. Bei Aktion 12 muss `Content` ein Array aus Objekten mit `Key` und `Value` sein; `Value` ist ein JSON-String. GUIDs müssen eindeutig, ungleich der Null-GUID und identisch mit der Dokument-ID sein. Die Standardform `D` umfasst 36 Zeichen mit Bindestrichen. Beschädigte Dokumente, unbekannte Versionen oder widersprüchliche Kennungen machen den Bestand fehlerhaft und sperren Schreibzugriffe für die aktuelle Sitzung.

FR-13 Pro Verbindung wird genau ein Dokument gespeichert. Keine Sammelkonfiguration, aktive Auswahl oder Steuerdaten dürfen in `Connections` liegen:

```json
{"schemaVersion":1,"id":"561cb8b4-9f75-4af3-8646-bb013e5eb7df","name":"Demo","host":"db.example.invalid","port":3306,"database":"demo","user":"demo","password":"NurTestdaten"}
```

FR-14 Name, Host, Datenbank, Benutzer und Passwort dürfen weder leer sein noch nur aus Leerraum bestehen. Passwörter werden unverändert übernommen. Namen sind nach Entfernen äußerer Leerzeichen ohne Beachtung der Großschreibung eindeutig. Der Port wird als JSON-Ganzzahl von 1 bis 65535 gespeichert. Für Verbindungstest und aktive Verwendung bleibt die bisherige estw3-Regel 1024 bis 49151 bestehen. Andere formal gültige Ports bleiben sichtbar und bearbeitbar und blockieren nicht die Nutzung anderer Profile. Der Unterschied ist im Dialog verständlich zu erläutern.

FR-15 Passwörter und Sicherheitsschlüssel dürfen in Listen, Fehlermeldungen, Konsolen- und Testausgaben oder Protokollen nicht erscheinen. Es werden weder rohe Anfragen noch rohe Antworten oder Ausnahmen mit Zugangsdaten ausgegeben. Da das gemeinsame Dokumentformat den Passwortwert lesbar enthält, müssen Zugriffsbeschränkung und Geheimnisschutz der BigTable-Ablage in der Spezifikation und Einrichtungsanleitung deutlich benannt werden. Neue Zugangsdaten erhalten keine dauerhafte lokale Vollkopie.

# P1 – Bestehende lokale Installationen übernehmen

FR-16 Eine neue lokale Konfigurationsversion ohne Profile und ohne Zugangsdaten wird eingeführt. Beim Lesen gilt die Reihenfolge: neue lokale Version, bisheriger Gesamtsatz `estw3_config_v1`, anschließend die bisherigen Einzelschlüssel `estw3_maria_host`, `estw3_maria_port`, `estw3_maria_database`, `estw3_maria_user` und `estw3_maria_password`. Bestehende Regeln für DataSource, CSV und MQTT bleiben erhalten. Beschädigte Versionen dürfen nicht still durch ältere Formate ersetzt werden.

FR-17 Vor der ersten Übertragung lokaler Profile zeigt estw3 eine Vorschau mit Ziel, Namen und Konflikten. Es erfolgt kein automatischer Upload beim Start. Abbrechen lässt den Altbestand unverändert. Eine ausstehende Migration darf unabhängig von der aktuell gewählten DataSource aufgeschoben werden, während lokale Einstellungen weiterhin gespeichert werden können.

FR-18 Gültige freie GUIDs werden erzeugt. Bisherige technische IDs wie `connection-1` werden eindeutig auf eine GUID abgebildet und die lokale aktive Auswahl wird mitgeführt. Ein bestehendes, inhaltlich gleiches Dokument wird wiederverwendet; identische Inhalte unter anderer ID werden in der Vorschau zugeordnet. Namens- oder ID-Konflikte, ungültige Pflichtfelder oder inkompatible Ports erfordern eine ausdrückliche Entscheidung über Zuordnung, Korrektur oder Zurückstellen. Keine fremden Profile werden überschrieben. Wiederholungen erkennen bereits importierte Verbindungen und erzeugen keine Duplikate.

FR-19 Die Migration gilt erst nach erfolgreicher Übertragung, Rücklesen, Prüfung und lokaler Speicherung der Zuordnung als abgeschlossen. Danach werden alte lokale Profile auch dann nicht erneut importiert, wenn `Connections` später leer oder ein Profil nicht erreichbar ist. Lokale Altbestände dürfen nur nach gesonderter Zustimmung bereinigt werden. Weder die gesamte KVS-Tabelle noch fremde Schlüssel werden verändert.

# P1 – Fehler, Konflikte und Wiederholung

FR-20 Netzwerkfehler, fehlende Berechtigung, ungültige Antwort und ein erfolgreich geladener leerer Bestand sind klar zu unterscheiden. Es gibt die Möglichkeiten „Erneut versuchen“, „Abbrechen“ und „lokale Datenquelle verwenden“. Es erfolgt keine Ersatzverbindung und keine stillschweigende Rückkehr zu früheren lokalen Zugangsdaten. Bei unerreichbarem BigTable-Dienst werden lokale, nicht verbindungsbezogene Änderungen nicht als zentrale Profiländerung ausgegeben.

FR-21 Vor dem Schreiben wird der betroffene Bestand erneut geladen. Neue und geänderte IDs sowie Namenskonflikte werden mit dem Ausgangsstand verglichen. Extern geänderte Profile werden nicht ungefragt überschrieben. Unbeteiligte externe Ergänzungen bleiben erhalten. Da der BigTable-Vertrag keine atomare Versionsprüfung garantiert, ist das verbleibende Zeitfenster zwischen Prüfung und Schreiben als bekannte Grenze zu dokumentieren.

FR-22 Alle Änderungen werden vor dem ersten Schreibzugriff validiert. Mehrere Schreibvorgänge erfolgen nur nach bestätigten Reihenfolgen. Bei einem Fehler wird die Folge gestoppt. Nach unklarem Ausgang, etwa Timeout nach einem POST, wird der tatsächliche Bestand erneut gelesen. Bestätigte, offene und unklare Vorgänge werden getrennt dargestellt, und die Arbeitskopie bleibt erhalten. Wiederholungen schreiben nur noch offene oder unklare Änderungen mit denselben IDs. Nach Teilerfolg darf das Schließen bereits bestätigte Serveränderungen nicht als rückgängig dargestellt.

FR-23 Die lokal aktive Profil-ID wird erst nach erfolgreichem zentralem Abgleich dauerhaft übernommen. Scheitert nur die lokale Speicherung, muss diese gezielt wiederholt werden können. Eine nicht vorhandene oder unklare aktive ID darf nicht weiterverwendet werden. Nach einem Neustart wird sie wie in FR-03 behandelt.

# Abnahme und Nachweise

Die Spezifikation muss daraus konkrete Gegeben-Wenn-Dann-Szenarien ableiten. Automatisierte Tests verwenden ausschließlich isolierte Beispieldaten, einen simulierten HTTPS-Dienst und einen temporären lokalen Speicher. Sie dürfen weder echte Schlüssel noch produktive `Connections`-Daten lesen oder verändern.

1. Drei Beispieldokumente werden aus `Connections` geladen. Eines wird in estw3 umbenannt, eines neu angelegt. Nach Neustart stimmen IDs und Felder mit der simulierten zentralen Quelle überein. Das unveränderte Profil erhält keinen Schreibzugriff.
2. Zwei lokale estw3-Konfigurationen wählen unterschiedliche IDs aus demselben zentralen Bestand. Der Auswahlwechsel in einer Konfiguration verändert die andere nicht. Eine Umbenennung erhält beide Zuordnungen; jeder Konsument löst weiterhin die eigene aktive ID auf.
3. Detail-Speichern, Testen, Abbrechen des Setups, Umbenennen in der Arbeitskopie und bloßer Wechsel der aktiven Auswahl erzeugen keine Aktion 21, solange das Setup nicht bestätigt wird. Bestätigtes Setup-Speichern erzeugt genau die notwendigen neuen oder geänderten Action-21-Aufträge. Es gibt weder einen Löschbefehl noch einen Löschaufruf.
4. Die Übernahme aus beiden Altformaten, wiederholte Übernahme, Abbruch, Namenskollision, ungültiges Pflichtfeld, inkompatibler Port und verlorene Netzwerkantwort werden geprüft. Es entstehen weder unbeabsichtigtes Überschreiben noch Duplikate; nach abgeschlossener Migration wird kein lokaler Altbestand erneut importiert.
5. Ports 1, 1023, 1024, 49151, 49152, 65535 sowie ungültige Werte werden geprüft. Umlaute, Formularsonderzeichen und ein Passwort mit Rand-Leerzeichen überstehen einen vollständigen Schreib-Lese-Zyklus unverändert.
6. Fehlender Schlüssel, Timeout, HTTP-Fehler, falsche Action, `Error` ungleich 0, defektes JSON, falsche Schema-Version, doppelte oder abweichende IDs führen zu keinem Schreibzugriff. Ein tatsächlich leeres Array bleibt zulässig.
7. Externe Änderung vor dem Speichern, Fehler beim zweiten Schreibzugriff, lokaler Speicherfehler nach zentralem Erfolg und unklare Antwort sind reproduzierbar. Wiederholung erreicht genau den beabsichtigten Endzustand mit denselben GUIDs.
8. CSV und mrdb starten sowie arbeiten ohne BigTable-Zugriff. Startzähler, Lupenansicht, MQTT und verzögertes Datenladen bleiben funktionsfähig. Neue lokale Konfiguration und sämtliche Diagnoseausgaben enthalten weder Testpasswort noch Sicherheitsschlüssel.
9. In Verbindungsverwaltung, Kontextmenü, Tastaturbedienung, Dokumentation und simuliertem Netzverkehr gibt es keine Möglichkeit, ein Verbindungsprofil aus `Connections` zu löschen oder den zentralen Bestand zu leeren.

# P2 – Dokumentation und manuelle Abnahme

Bei der späteren Implementierung sind `.agents/MARIADB_VERBINDUNGEN.md` und die Einrichtungsanleitung zu aktualisieren. Zu dokumentieren sind Umgebungsvariablen, gemeinsames BigTable-Dokumentformat, Migration, verbleibende lokale Altbestände, zentrale Zugriffsrechte, Wiederanlauf und das ausdrücklich fehlende Löschen. Ausgeführte Builds und automatisierte Tests sind getrennt von offenen manuellen Prüfungen zu dokumentieren. Die manuelle Abnahme muss den Ablauf gegen einen isolierten BigTable-Testdienst sowie den Lesezugriff eines abhängigen Testkonsumenten abdecken.
