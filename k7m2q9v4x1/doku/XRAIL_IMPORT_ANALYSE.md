# Übernahme von Xrail Projekten nach ESTW

Stand: 20. November 2026

**Die Projekte lassen sich grundsätzlich in die ESTW-Datenstruktur übernehmen. Dafür ist ein Konverter mit fachlicher Nachbearbeitung erforderlich.** Projekte, Elemente, Fahrstraßen und ihre Zuordnungen sind weitgehend kompatibel. Eine unveränderte Tabellenkopie scheitert an abweichenden Spalten, Prellbocktypen, fehlenden Pflichtangaben und bereits belegten IDs. Eine vollständige Übernahme einschließlich frei gezeichneter Gleisbilder und Hardwareanbindungen ist mit dem heutigen ESTW-Kernmodell nicht verlustfrei möglich.

Der sinnvollste Einstieg ist **ESTW Hannenhausen** mit 20 Elementen und 4 Zugstraßen. Bei diesen Fahrstraßen wurden keine der unten beschriebenen Struktur- oder Sollstellungsfehler gefunden. Signalarten, Darstellung, Zulassungsflags und ein durch die Prellbockumwandlung entstehender Namenskonflikt müssen auch dort vor einer Nutzung bearbeitet werden.

## Umfang und Prüfgrundlage

Untersucht wurden die vollständigen Bestände der acht Xrail-Tabellen sowie die sechs Kerntabellen der vorhandenen ESTW-Datenbank. Die Datenbanken liegen auf demselben Host, aber auf unterschiedlichen Ports:

| Datenbestand | Datenbank | Port | Serverversion |
| --- | --- | --- | --- |
| Quelle | xrail | 3306 | MariaDB 10.11.14 |
| Ziel | estw | 3300 | MariaDB 11.3.2 |

Beide direkten Untersuchungsverbindungen liefen mit `@@session.tx_read_only = 1` in einer Transaktion mit konsistentem Snapshot. Es wurden ausschließlich Daten und Metadaten gelesen. Die Transaktionen wurden anschließend mit Rollback beendet und die Verbindungen geschlossen. Es gab keinen Import, keine Datenkorrektur und keine Schemaänderung. Die beiden Datenbanken bilden jeweils einen eigenen Snapshot; ein gemeinsamer atomarer Snapshot über beide Server besteht nicht.

Die Vergleichsregeln stammen aus [structs.h](../structs.h), [sql.h](../sql.h), [validate.cpp](../validate.cpp), [fahrstrassenregeln.h](../fahrstrassenregeln.h), [estw/fs.cpp](../estw/fs.cpp) und der [Projektierungsdokumentation](datenstrukturen.md). Die Datenprüfungen wurden auf den vollständig eingelesenen Beständen ausgeführt. Ein importierter Bestand wurde nicht mit der Anwendung simuliert; die zentrale C++-Prüfroutine wurde nicht ausgeführt. Es fand kein Build statt.

Zur Bedeutung der Xrail-Grafikfelder wurden zusätzlich die vorhandenen lokalen Xrail-Quellen unter `D:/csharp/XRail/XRail2020/XRailLupe/` gelesen. Diese erklären das Speicherformat; ihre Übereinstimmung mit einer aktuell eingesetzten Xrail-Programmversion ist keine Voraussetzung der reinen Datenzählungen.

## Projekte und Datenumfang

Xrail enthält **10 Projekte, 273 Elemente, 138 Fahrstraßen und 1.499 Fahrstrassenelemente**. Hinzu kommen 6 Elementtypen, 7 Fahrstrassenelementtypen, 2 Fahrstrassentypen und 9 Anschalttypen.

| ID | Projekt | Elemente | Rangierstraßen | Zugstraßen | Zuordnungen | Fahrstraßen mit Strukturfehlern |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Testhausen | 7 | 0 | 2 | 0 | 2 |
| 2 | SVG | 2 | 0 | 0 | 0 | 0 |
| 3 | Musterdorf | 36 | 12 | 7 | 106 | 6 |
| 4 | ESTW Hannenhausen | 20 | 0 | 4 | 22 | 0 |
| 5 | Relaisstadt | 16 | 0 | 0 | 0 | 0 |
| 15 | Prüfstadt | 69 | 19 | 0 | 230 | 17 |
| 55 | ESTW Perleberg | 14 | 6 | 0 | 18 | 0 |
| 62 | ESTW Chemnitz | 105 | 38 | 45 | 1.123 | 1 |
| 95 | ESTW Holzlager | 0 | 0 | 0 | 0 | 0 |
| 99 | Prüfdorf | 4 | 1 | 4 | 0 | 5 |
| Gesamt | | 273 | 76 | 62 | 1.499 | 31 |

Die letzte Spalte erfasst die fahrstraßenbezogenen Strukturregeln. Fehlende oder nach der Typumwandlung kollidierende Elementnamen, Positionskonflikte, Zulassungsflags und Rangierstarts mit Sollstellung 0 kommen gesondert hinzu. Insbesondere bedeutet der Wert 0 bei Perleberg keine Betriebsfähigkeit.

Im Zielbestand sind bereits 12 Projekte, 300 Elemente, 38 Fahrstraßen und 41 Zuordnungen vorhanden. Die Zielkataloge enthalten 6 Elementtypen und alle 8 heutigen Fahrstrassenelementtypen.

## Zuordnung der Datenfelder

| Xrail | ESTW | Behandlung |
| --- | --- | --- |
| projekte.id, bezeichnung, beschreibung | gleichnamige Projektfelder | Texte übernehmen, Projekt-ID neu zuordnen. |
| elemente.elementtyp_id | elemente.typ_id | IDs 1 bis 5 entsprechen fachlich den Zieltypen; Typ 6 umwandeln. |
| Elementtyp 6 Prellbock | typ_id 1 und unterelementart 3 | Alle 18 Prellböcke als besondere Gleise übernehmen. |
| fehlende unterelementart | elemente.unterelementart | Aus Geometrie und Signalart bestimmen; kein pauschaler Wert für alle Elemente. |
| elemente.x1, y1 | elemente.lupe1x, lupe1y | Freie Zeichenkoordinaten in eine geeignete Rasteranordnung überführen. |
| elemente.rotation | elemente.rotation | Semantik und Geometrie abgleichen; ein Quellwert 4 ist im Ziel unzulässig. |
| keine direkte mirror-Spalte | elemente.mirror | Bei Bedarf aus der Form und Orientierung ableiten. |
| elemente.negation | kein gleichnamiges Kernfeld | Keine belegte Gleichsetzung mit grafischer Spiegelung. |
| PR, PZ, PRS, PRZ, PZS, PZZ, PSSL, PSSR | gleichnamige Programmfälle | Zeichenwerte ausdrücklich in boolesche Werte beziehungsweise J/N übertragen. |
| elemente.PFZS | elemente.PZSP | Fachliche Zuordnung der Zielsperre bestätigen; aktuell sind alle PFZS-Werte N. |
| fahrstrassen.fahrstrassentyp_id | fahrstrassen.typ_id | 1 bleibt Rangierstraße, 2 bleibt Zugstraße. |
| fahrstrassenelemente | gleichnamige Zuordnungstabelle | Rollen und Sollstellungen weitgehend übernehmen; sämtliche Fremdschlüssel remappen. |
| fahrstrassenelementtypen 1 bis 7 | Rollen 1 bis 7 | Fachliche Bedeutungen stimmen überein; Zielrolle 8 im Zielkatalog erhalten. |

Die Längen der gemeinsamen Textfelder passen zusammen: Bezeichnungen maximal 50, Beschreibungen maximal 254 Zeichen. Die gemeinsamen Tabellen verwenden in beiden untersuchten Datenbanken `latin1_swedish_ci`. Für die vorhandenen Texte ergibt sich daraus kein grundsätzlicher Zeichensatzkonflikt.

**Die ENUM-Reihenfolge ist unterschiedlich:** Xrail speichert die Programmfälle als `ENUM('J','N')`, ESTW als `ENUM('N','J')`. Eine Übernahme über numerische ENUM-Indizes würde die Bedeutung vertauschen. Ein Konverter muss die Zeichenwerte auswerten und explizit schreiben.

Der bestehende ESTW-Lader erwartet die Spalten aus `sql.h`. Ein bloßes Umschalten der ESTW-Verbindung auf Xrail ist daher kein Importweg.

## Intakte Beziehungen und erforderliche neue IDs

Die geprüften Projekt-, Elementtyp-, Fahrstraßen- und Rollenreferenzen des Xrail-Kernbestands sind auflösbar. Es gibt keine verwaisten Elemente oder Fahrstraßen und keine Zuordnung mit fehlendem Element oder fehlender Fahrstraße. Alle 1.499 Zuordnungen bleiben innerhalb desselben Projekts. Die Kombination aus Fahrstraße und Element ist stets eindeutig. Auch die Fahrstraßennamen sind innerhalb ihres Projekts eindeutig.

Die vergebenen IDs kollidieren jedoch mit dem Zielbestand:

| Tabelle | Bereits im Ziel belegte Quell-IDs |
| --- | ---: |
| projekte | 6 |
| elemente | 81 |
| fahrstrassen | 21 |
| fahrstrassenelemente | 34 |

Die Projekt-IDs 1, 2, 3, 4, 5 und 99 bezeichnen im Ziel andere Projekte. Beispielsweise ist Quellprojekt 3 Musterdorf, Zielprojekt 3 dagegen Chemnitz Hbf. Eine Zusammenführung anhand gleicher IDs wäre fachlich falsch. Bei den vorhandenen Projektnamen wurde keine Namensüberschneidung zwischen Quelle und Ziel festgestellt.

Für einen Import werden getrennte Zuordnungstabellen `alte Projekt-ID → neue Projekt-ID`, `alte Element-ID → neue Element-ID` und `alte Fahrstraßen-ID → neue Fahrstraßen-ID` benötigt. Die Zuordnungsdatensätze erhalten ebenfalls neue IDs. Die vorhandenen Zielkataloge bleiben maßgeblich; ihre Bezeichnungen dürfen nicht durch die Xrail-Kürzel G, W, S und ähnliche Werte ersetzt werden.

## Pflichtangaben und Darstellung

### Fehlende Namen und doppelte Positionen

Zehn Elemente haben eine NULL-Bezeichnung. Das Ziel verlangt einen nicht leeren Namen:

| Projekt | Betroffene Element-IDs |
| --- | --- |
| SVG | 322, 323 |
| ESTW Perleberg | 273, 274, 275, 276, 277, 278 |
| Prüfdorf | 198, 324 |

Die sechs unbenannten Perleberger Gleise müssen jeweils unterschiedliche Namen innerhalb ihres Elementtyps erhalten. Ein gemeinsamer Ersatzname wäre wegen des Zielschlüssels aus Projekt, Typ und Bezeichnung unzulässig.

**Durch die Umwandlung von Prellböcken in Gleise entstehen zusätzlich sechs Namenskonflikte.** In Xrail dürfen ein Gleis und ein Prellbock denselben Namen tragen, weil sie unterschiedliche Elementtypen haben. In ESTW gehören beide zum Typ Gleis; die Unterelementart ist kein Bestandteil des eindeutigen Namensschlüssels.

| Projekt | Name | Element-IDs des Gleises und Prellbocks |
| --- | --- | --- |
| Prüfstadt | 15G80 | 18, 70 |
| Prüfstadt | 15G32 | 31, 68 |
| Prüfstadt | 15G33 | 32, 69 |
| Prüfstadt | 15G31 | 47, 67 |
| Prüfstadt | 16G21 | 135, 126 |
| ESTW Hannenhausen | 91G02 | 33, 200 |

Für jeweils eines dieser beiden Objekte ist ein unterscheidbarer Name nötig, beispielsweise ein abgestimmter Zusatz am Prellbocknamen. Die logische Zuordnung der Fahrstraßen bleibt dabei über die Element-ID erhalten.

In Perleberg liegen außerdem acht Elemente, IDs **279 bis 286**, auf derselben Quellposition **100/100**. ESTW erlaubt nur ein Element je Rasterfeld. Diese Objekte brauchen eine neue Anordnung. Eine eindeutige Skalierung oder Verschiebung aller Koordinaten beseitigt diesen Konflikt nicht.

### Freie Geometrie und Raster

Xrail speichert mehrere Zeichenpunkte pro Objekt. In den gelesenen Viewer-Quellen stehen `x1/y1` für die Objektposition, `x2/y2` und `x3/y3` für Anschlusspunkte und `x5/y5` für den Text. Bei Weichen beschreibt `x4/y4` den dritten Anschluss; weitere Punkte betreffen die Weichendarstellung. Diese Elementfelder sind somit keine acht austauschbaren Lupenansichten. Die ebenfalls vorhandenen Projektfelder für Position und Zoom sind gesonderte Ansichtseinstellungen.

ESTW beschreibt ein Objekt dagegen durch ein Rasterfeld, einen festen Symboltyp, Rotation und Spiegelung. Alle 273 Quellpositionen liegen zwar auf einem 20er-Raster, die frei veränderlichen Anschlusspunkte und Gleislängen passen dadurch aber noch nicht zu den festen ESTW-Symbolen.

Bei 53 Gleisen mit vorhandenen Anschlusskoordinaten liegen 49 Anschluss-Punktfolgen auf einer Geraden und 4 bilden einen Knick. Bei 2 weiteren Gleisen fehlen Anschlusskoordinaten. Die geraden Abschnitte haben unterschiedliche Längen; auch die geknickten Formen besitzen unterschiedliche Abstände. Eine Division aller Positionen durch 20 genügt deshalb nicht für ein zusammenhängendes Zielgleisbild.

Ein auffälliger Datensatz ist **Element 32, 15G33, Projekt Prüfstadt**, mit `rotation = 4`. ESTW akzeptiert nur 0 bis 3. Ein automatisches Modulo 4 wäre ohne Abgleich mit den gespeicherten Zeichenpunkten keine gesicherte Korrektur.

Für den ersten Import sollte das Gleisbild im ESTW-Raster neu angeordnet werden, während die logischen Elementidentitäten erhalten bleiben. Würde man lange Quellgleise stattdessen in mehrere ESTW-Elemente zerlegen, müssten auch Fahrstraßenzuordnungen und Belegungslogik angepasst werden. Das wäre eine weitergehende Modelländerung.

### Signalarten

Xrail enthält 61 Signale, aber kein direkt entsprechendes Feld für die heutigen Unterelementarten Hauptsignal und Rangiersignal. Die Anschalttypen lösen das im vorliegenden Bestand nicht: Alle Signale haben dort 0 oder NULL. Elementnamen allein reichen für eine verlässliche Typentscheidung nicht aus.

26 unterschiedliche Signale sind Start einer Zugstraße. Diese Verwendung liefert einen fachlichen Anhaltspunkt für die erforderliche Hauptsignalfunktion. Für die übrigen Signale ist die Zuordnung gesondert zu prüfen. Ein pauschaler Import aller 61 Signale als Hauptsignal könnte Rangiersignale falsch darstellen.

## Fachliche Hindernisse bei Fahrstraßen

### Fehlende Zulassungsflags

In Xrail sind PR, PRS, PRZ, PZS, PZZ, PSSL, PSSR und PFZS überall N. Nur ein einziges Gleis hat PZ gleich J: Element 320 Baustein in Testhausen. Dieses Element wird von keiner Fahrstraße verwendet.

Damit würden alle **129 vollständig mit Start, Ziel und Auflösung zugeordneten Fahrstraßen** bereits an den für ihre Start- und Zielelemente erforderlichen Programmfällen scheitern. Bei den übrigen 9 Fahrstraßen fehlen Zuordnungen beziehungsweise Pflichtrollen. Keine der 138 Fahrstraßen kann daher durch eine unveränderte fachliche Übernahme als betriebsbereit gelten.

Aus den vorhandenen Verwendungen ergeben sich folgende Kandidaten für eine spätere Ergänzung:

| Programmfall | Unterschiedliche Elemente mit entsprechender Verwendung | Davon derzeit nicht freigegeben |
| --- | ---: | ---: |
| PR | 42 | 42 |
| PZ | 19 | 19 |
| PRS | 41 | 41 |
| PRZ | 43 | 43 |
| PZS | 26 | 26 |
| PZZ | 31 | 31 |

Die Zahlen zählen Elemente je Programmfall; dasselbe Element kann in mehreren Zeilen vorkommen. Die Ableitung bezieht alle vorhandenen Fahrstraßen ein, auch fehlerhafte. Sie ersetzt keine fachliche Entscheidung über die Zulässigkeit. Programmfälle dürfen nicht pauschal an jedem Element eingeschaltet werden.

### Strukturfehler in 31 Fahrstraßen

**22 Rangierstraßen enthalten Rollen, die ESTW bei Rangierstraßen nicht zulässt.** Betroffen sind 17 Fahrstraßen in Prüfstadt, 4 in Musterdorf und 1 in Chemnitz. Ihre zusätzlichen Rollen umfassen insgesamt 36 Flankenschutzelemente, 8 Vorwegelemente und 5 Unterwegselemente.

Betroffene Fahrstraßen-IDs:

- Prüfstadt: 1 bis 13 sowie 16 bis 19.
- Musterdorf: 25, 195, 199, 200.
- ESTW Chemnitz: 144, Bezeichnung 62N4-62ZR41.

Diese Rollen dürfen nicht kommentarlos entfernt werden. Es ist zu entscheiden, ob die Quellprojektierung berichtigt werden soll oder ob das Ziel diese fachlichen Fälle künftig unterstützen müsste.

**8 Fahrstraßen haben überhaupt keine Zuordnungen:** Testhausen 99 und 190, Musterdorf 191 sowie Prüfdorf 218 bis 222. **Fahrstraße 194 in Musterdorf** besitzt lediglich vier Fahrwegelemente; Start, Ziel und Auflösung fehlen.

Die übrigen **107 Fahrstraßen haben keine der hier gefundenen fahrstraßenbezogenen Strukturfehler**. Alle vorhandenen Einzelzuordnungen passen nach Umwandlung der Prellböcke zu den erlaubten Elementtypen ihrer Rolle. Auch die geprüften allgemeinen Sollstellungsbereiche und die besonderen Signal-Sollstellungen der Zugstraßen passen. Die folgenden Betriebsbedingungen sind davon unabhängig.

### Unzulässige Rangierstarts und mehrdeutige Auswahl

**26 Rangierstraßen haben am Startsignal die Sollstellung 0.** Für die Rangierfahrt fordert `Fs::zulassungspruefung()` dagegen -1 oder -2. Betroffen sind sämtliche 19 Rangierstraßen in Prüfstadt, alle 6 in Perleberg und Fahrstraße 22 in Musterdorf. Die Wahl zwischen -1 und -2 muss zur vorgesehenen Signalart und Fahrtstellung passen.

Strukturfehler und Rangierstartfehler überschneiden sich. Insgesamt haben **40 unterschiedliche Fahrstraßen** mindestens eines dieser beiden Probleme. Die fehlenden Programmfälle betreffen darüber hinaus auch die sonst unauffälligen Fahrstraßen.

In Perleberg besitzen zudem alle sechs Fahrstraßen **183 bis 188** dieselbe Start-/Zielkombination, Elemente **279 und 280**. Die ESTW-Bedienung wählt bei einer mehrdeutigen Start-/Zielkombination keine beliebige Fahrstraße aus. Unterschiedliche Fahrstraßennamen lösen diese Mehrdeutigkeit nicht.

## Angaben außerhalb des ESTW Kernmodells

Xrail enthält Hardware- und Anzeigeparameter, die `EstwData` nicht speichert: Geräte, Steller, Anschalttypen, Belegtrückmeldungen, Signalviewer und Servoparameter. Im untersuchten Bestand sind unter anderem 49 Geräteangaben, bei 63 Elementen mindestens ein Steller, 56 Belegtrückmeldungsangaben und 28 Signalviewerangaben ungleich NULL und 0. ServoL und ServoR sind überall NULL beziehungsweise 0.

Die Ziel-Datenbank besitzt zusätzlich Signalpaneltabellen. Sie sind kein automatischer Ersatz für diese Xrail-Felder; eine gesonderte Anzeigeübernahme müsste deren Bedeutung und Referenzen abgleichen. Für den Import in die sechs ESTW-Kerntabellen bleiben Hardwareparameter und individuelle Text-/Symbolpositionen außerhalb des Modells.

Die vollständige Quelle sollte deshalb bei einem späteren Import als unveränderter Export erhalten bleiben. Der Konverter sollte alle nicht übernommenen Angaben je Quellobjekt auflisten. Eine betriebsfähige Hardwareansteuerung lässt sich aus der erfolgreichen Übernahme von Projekten und Fahrstraßen allein nicht ableiten.

## Empfohlener Übernahmeweg

1. **Hannenhausen als Pilot verwenden.** Die überschaubaren 20 Elemente und 4 Zugstraßen enthalten keine der festgestellten Fahrstraßen-Strukturfehler. Dabei lassen sich ID-Zuordnung, ein Prellbock samt Namenskonflikt 91G02, Signalarten, Programmfälle und Rasterdarstellung prüfen.
2. **Einen Konverter mit Vorschau erstellen.** Er liest Xrail, erzeugt den vorgesehenen ESTW-Bestand zunächst außerhalb der produktiven Zieldatenbank und protokolliert jede Typumwandlung, neue ID, fehlende Angabe und fachliche Abweichung.
3. **Fachliche Entscheidungen einarbeiten.** Signalunterarten, Rasteranordnung, Programmfälle, Rangierstartstellungen und der Umgang mit den 22 Rangierstraßen mit zusätzlichen Rollen werden ausdrücklich festgelegt. Leere und unvollständige Fahrstraßen bleiben als solche erkennbar.
4. **Den Zielbestand vollständig prüfen.** Die zentrale Prüfung `isvalid_estwdata` auf den transformierten Daten ausführen; zusätzlich Zulassungsprüfung und eindeutige Start-/Zielauswahl betrachten. Ein bestandener Strukturtest genügt nicht als Simulationstest.
5. **In einer getrennten Testdatenbank erproben.** Hannenhausen laden, Darstellung prüfen sowie alle vier Zugstraßen einschließlich Einstellung und Auflösung durchspielen. Erst nach diesem Nachweis einen produktiven Import vorbereiten.
6. **Weitere Projekte gestaffelt übernehmen.** Chemnitz ist mit 105 Elementen und 83 Fahrstraßen der wertvollste umfangreiche Folgekandidat; seine Fahrstraße 144 benötigt eine fachliche Entscheidung. Musterdorf folgt nach Behandlung der 6 Strukturfehler und des Rangierstarts 22. Prüfstadt und Perleberg benötigen erheblich mehr Nacharbeit. Holzlager enthält derzeit nur den leeren Projektstammsatz.

Der bestehende ESTW-Kern bietet damit eine brauchbare Zielstruktur für die logischen Projektdaten. Der wesentliche Aufwand liegt in der Umstellung des Gleisbilds und der fachlichen Ergänzung der Projektierung. Ein späterer Import sollte vorhandene Zielprojekte erhalten und neue Projekte mit nachvollziehbarer Herkunft anlegen.
