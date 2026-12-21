# Form LupeForm

Das LupeForm kann in verschiedenen Modi geöffnet werden:

- Simulation
- Edit
- Fahrstasse

## Simulation

Im Simulationsmodus wird die "normale" ESTW-Logik ausgeführt.

Beim Öffnen startet der eingebettete MQTT-Broker mit der rechnerbezogenen Bindung
aus dem Setup (Vorgabe: alle lokalen IPv4-Adressen, TCP-Port 1883). Die tatsächliche
Bindung wird als Simulationsmeldung ausgegeben. Eine fehlende ausgewählte Adresse
oder ein Portkonflikt wird gemeldet; die Simulation läuft ohne MQTT weiter, ohne
die Bindung auf alle Adressen zu erweitern. MQTT ist weiterhin eine Ausgabe für
lesende Panels; eingehende PUBLISH-Nachrichten werden abgewiesen. Einzelheiten
stehen in [MQTT.md](MQTT.md).

Beim Schließen des Lupefensters über die Schließen-Schaltfläche (X) wird im Simulationsmodus zuerst eine Ja/Nein-Sicherheitsabfrage angezeigt. Sie weist darauf hin, dass beim Beenden alle derzeitigen Zustandsdaten verloren gehen. „Nein“ ist vorausgewählt. Nur „Ja“ bestätigt das Schließen; andernfalls bleibt die Simulation geöffnet. Während der Abfrage ist das ToolForm nicht bedienbar.

Das LupeForm startet bei jedem Öffnen im Simulationsmodus maximiert. Das separate ToolForm liegt am unteren Rand des Monitor-Arbeitsbereichs, auf dem das LupeForm dargestellt wird. Es hat beim Öffnen dieselbe sichtbare Fensterbreite wie das LupeForm und ein Fünftel seiner Fensterhöhe. Bei Größen- oder Positionsänderungen des LupeForm werden Größe und Position des ToolForm entsprechend angepasst. Das ToolForm bleibt manuell in der Größe veränderbar; seine Buttons bleiben dabei unverändert 100 × 25 Pixel groß und sind mit 10 Pixel Abstand am rechten Rand untereinander angeordnet.

Links neben den Aktionsbuttons enthält das Werkzeugfenster ausschließlich im Simulationsmodus eine `Win32Form::CommandLine`. Sie nutzt die verfügbare Breite und Höhe mit Abstand zum Fensterrand und zu den Buttons und wird bei Größenänderungen angepasst. Simulationsmeldungen werden dort als Historienzeilen ausgegeben. Die Historie behält entsprechend der Komponente nur die sichtbare Zeilenanzahl; ältere Zeilen entfallen. Reset löscht die Historie nicht. Das Eingabefeld ist vorhanden; eine Auswertung eingegebener Befehle ist noch nicht implementiert.

### Lupenausschnitte

Ausschließlich in der Simulation rufen F1 bis F8 die acht projektbezogenen
Ausschnitte auf; Shift+F1 bis Shift+F8 speichern Position und Zoom dauerhaft.
ToolForm bietet F1–F8-Buttons, die mit Shift+Klick auch speichern. Die Tastenkürzel
gelten mit Fokus in beiden Fenstern einschließlich ihrer Kindcontrols. Bei
deaktivierter Simulation oder in anderen Modi greifen sie nicht. Kleine ToolForms
blenden die Ausschnittbuttons bei Platzmangel aus; die Tastatur bleibt nutzbar.
Details stehen in [LUPENAUSSCHNITTE.md](LUPENAUSSCHNITTE.md).

### Fahrstraßenauswahl

Mit der linken Maustaste können im Simulationsmodus ausschließlich **Signale** und **Blindziele** für eine Fahrstraße markiert werden. K1 und M100 beziehen sich auf genau dieselbe Fahrstraßenauswahlmarkierung. Die beiden markierten Elemente bilden gemeinsam die Start-/Zielkombination; ihre Auswahlreihenfolge ist ohne Bedeutung. Ein Signal kann Start oder Ziel sein, ein Blindziel nur Ziel. Die Auswahl enthält höchstens zwei Elemente.

Die Fahrstraßenauswahlmarkierung wird optisch als ungefüllter Rechteckrahmen
dargestellt. Beim Signal ist seine horizontale Ausdehnung eng auf das
Signalsymbol mit kleinem beidseitigem Freiraum begrenzt; oben und unten erhält
das Symbol deutlichere Luft. Die namenseitige senkrechte Rahmenlinie verläuft
mit kleinem Abstand zwischen Signalfuß und Bezeichnungstext. Beim Blindziel
umfasst der Rahmen eng das Dreieck mit kleinem Freiraum. Horizontal bleibt er
auf Symbolbreite begrenzt, vertikal schließt er jeweils die Gleislinie mit ein.
Beim Signal ist der Abstand der Gleislinie zur parallelen Rahmenlinie mindestens
so groß wie der Abstand zwischen Signalfuß und namenseitiger Rahmenlinie. Der
Rahmen wird über Gleislinie und Symbolen gezeichnet, damit seine Linien an
Kreuzungen sichtbar bleiben. Er folgt Rotation, Spiegelung und Zoom. Seine
vorläufige Farbe ist Magenta und fachlich noch nicht endgültig festgelegt.

Diese Markierung ist getrennt von der allgemeinen Elementmarkierung. Kreis- und
Rollendarstellungen im Edit- beziehungsweise Fahrstraßen-Editmodus bleiben
unverändert; das Entfernen einer Markierungsart verändert die andere nicht.

- Ein Klick auf ein bereits markiertes Element wählt es ab. Die relative Reihenfolge der verbleibenden Auswahl bleibt erhalten.
- Ein Klick auf ein weiteres Signal oder Blindziel ergänzt eine Auswahl mit weniger als zwei Elementen.
- Sind bereits zwei Elemente markiert, wird der Klick auf ein drittes zulässiges Element ignoriert; bestehende Markierungen, Vorschau und Auswahl bleiben unverändert.
- Ein Linksklick auf ein Gleis, eine Weiche oder einen sonstigen nicht zulässigen Elementtyp verändert die bestehende Auswahl nicht.

Das `ToolForm` enthält nur im Simulationsmodus den Button **„Verarbeiten“**. Er ist
erst verfügbar, wenn aus zwei Markierungen eine konkrete gültige Fahrstraße
ermittelt wurde. Ein einzelnes Element, keine passende Fahrstraße oder mehrere
Standardfahrstraßen aktivieren ihn nicht. Beim Verlassen oder Zurücksetzen des
Simulationsmodus und nach einer angenommenen oder abgewiesenen Fahrstraßenanforderung
werden Auswahl, Vorschau und Buttonzustand zurückgesetzt.

Sobald zwei Elemente markiert sind, werden die passenden Zug- und Rangierstraßen
unabhängig von der Markierungsreihenfolge ermittelt. Genau eine Standardfahrstraße
wird bevorzugt; ohne Standard wird die erste passende Fahrstraße in bestehender
Datenreihenfolge gewählt. Mehrere Standardfahrstraßen sind ein Datenfehler und
sperren die Verarbeitung. Der Rahmen des einzelnen noch unvollständig ausgewählten
Elements ist weiß; eine konkrete Zugstraße wird grün, eine Rangierstraße blau
dargestellt.

Die ausgewählte Fahrstraße wird als Vorschauband angezeigt. Die vorhandene
Vorschaugeometrie aus Feature 018 bleibt maßgeblich; die Fahrstraße liefert nur
Start A, Ziel B, Signal-Fahrwegelemente A+B, Weichen A+B/A+C nach Sollstellung
sowie ganze Gleis-/Blindziel-/Auflöseelementverläufe. Das in der verbindlichen
Fahrstraßenrolle `Aufloese` zugeordnete Auflöseelement bleibt unabhängig von
einer zusätzlichen Fahrwegzuordnung Teil des Vorschaubands und darf es nicht
unterbrechen. Der Vorschau- und Auswahlwechsel verändert keine
betrieblichen Zustände.

Bei mehreren passenden Fahrstraßen enthält das Kontextmenü des ermittelten
Startelements zusätzlich deren Bezeichner. Die aktuell ausgewählte Fahrstraße ist
angehakt; eine Standardfahrstraße trägt den Zusatz „Standard“. Ein Wechsel ersetzt
den gesamten bisherigen Vorschauband und gegebenenfalls die Typfarbe, ohne die
beiden Elementmarkierungen oder die gespeicherte Standardkennzeichnung zu ändern.

Beim Verarbeiten wird genau die aktuell ausgewählte Fahrstraßen-ID an den
bestehenden Fahrstraßenmechanismus übergeben; Start-/Zielauflösung und
Standardauswahl werden nicht erneut ausgeführt. Die Bezeichnung der ausgewählten
Fahrstraße wird vor der Anforderung in der Commandline ausgegeben. Eine negative
Zulassungsprüfung führt zur unveränderten Meldung `abgewiesen`. Nach positiver oder
negativer Bearbeitung werden beide Markierungen, die konkrete Fahrstraße, das
Vorschauband, die dynamischen Menüeinträge und der Buttonzustand vollständig
zurückgesetzt. Die Ausgabe ist in `LupeForm::showSimulationMessage()` gekapselt;
hierfür wird keine Messagebox geöffnet.

Die Meldung enthält den von der zentralen Anforderungsprüfung gelieferten Grund. Bei einer elementbezogenen Ursache lautet sie beispielsweise `abgewiesen: S12 (ID 47) – Signalsperre eingelegt`. Auch bei mehreren verursachenden Elementen wird genau eines genannt: das erste in der Prüfreihenfolge. Allgemeine Ursachen werden ohne Element ausgegeben, beispielsweise `abgewiesen: Keine passende Fahrstraße` oder `abgewiesen: Fahrstraße bereits aktiv`. Die Oberfläche wertet die Zulassungsbedingungen hierfür nicht erneut aus; sie verwendet das zurückgegebene Ergebnis gemäß [fahrstrasse.md](fahrstrasse.md#diagnose-bei-abweisung).

Bei genau einer passenden und annehmbaren Fahrstraße werden beide
Fahrstraßenauswahlmarkierungen entfernt, M100 meldet die tatsächlichen
1→0-Übergänge und der Button wird deaktiviert. Anschließend startet die zentrale
Fahrstraßenlogik die Anschaltung mit der einmaligen Zulassungsprüfung; es wird
kein separater Anschaltungsablauf in der Bedienoberfläche geführt.

### Auflöseelemente

Ein Linksklick auf ein **Auflöseelement** markiert es nicht und verändert eine bestehende Start-/Zielauswahl nicht. Stattdessen werden über die zentrale Fahrstraßenlogik alle diesem Element zugeordneten Fahrstraßen betrachtet. Die Auflösung wird nur für diejenigen passenden Fahrstraßen angefordert, deren aktueller Zustand die Auflösung zulässt; ohne passende aktive Fahrstraße bleibt der Klick ohne sichtbare Wirkung.

## Edit

Im Editmodus können Elemente neu hinzugefügt, bearbeitet, verschoben oder gelöscht werden.

Die genauen Vorgaben für diesen Modus sind in der Datei [editmodus.md](editmodus.md) beschrieben. Beachte diese Datei. Du hast lesenden Zugriff auf diese Datei. Änderungen an dieser Datei sind nicht erlaubt.

## Fahrstrasse

Im Fahrstraßenmodus können Elemente als Fahrstrassenelemente Fahrstrassen hinzugefügt, bearbeitet oder gelöscht werden.

Das Form LupeForm hat eine MenuBar.


## Menü Ansicht in LupeForm

In der MenuBar des Forms LupeForm gibt es das Menü Ansicht. Darin sind anhackbare MenuItems, die View-Optionen (true/false) steuern. z.B. Sind die ID's der Elemente in der Lupe-Ansicht sichtbar?

Das Menü soll folgende MenuItems haben:

- Element-ID
- Elementname
- Elementnamen (alle)
- Gitter
- Frame
- Simulationsbefehle (nur im Simulationsmodus)

**Elementname** zeigt ausschließlich die Namen von Signalen, Weichen und Blindzielen an. **Elementnamen (alle)** zeigt die Namen sämtlicher Elementtypen an und hat Vorrang vor der eingeschränkten Anzeige. Sind beide Punkte ausgeschaltet, werden keine Elementnamen angezeigt. Die Regel gilt auch für neu hinzugefügte oder im Editmodus ersetzte Elemente.

**Simulationsbefehle** steht bei den übrigen Sichtoptionen vor dem Separator zum Werkzeugfenster. Der Standardwert ist ausgeschaltet. Ist die Option aktiviert, werden zusätzlich die im [Element-Kontextmenükatalog](kontextmenues.md#menükatalog) mit `SB` gekennzeichneten Einträge angezeigt. Ist sie deaktiviert, fehlen ausschließlich diese Einträge. Reguläre BB-Befehle und typbezogene Bestandsbedingungen bleiben unverändert. Die Änderung gilt beim jeweils nächsten Öffnen eines Kontextmenüs.

## Position der Namensbeschriftungen

Bei horizontalen Signalen (Rotation 0 oder 180 Grad) steht der Elementname
auf Höhe des Signalfußes auf dessen freier Seite. Bei horizontalen Blindzielen
steht er entsprechend neben der breiten Dreiecksseite. Der Platz für die
Zielmelder bleibt frei. Bei Rotation 0 endet der rechtsbündige Name links vom
Symbol, bei Rotation 180 beginnt er linksbündig rechts davon. Eine Spiegelung
verschiebt die Beschriftung zusammen mit dem Symbol auf die andere Gleisseite;
die Schrift bleibt waagerecht und lesbar. Für vertikale Elemente bleibt die
bisherige Namensposition erhalten.

Bei Weichen steht der Name bei allen vier Drehungen und auch bei Spiegelung
stets auf der dem abzweigenden Strang gegenüberliegenden Seite. Die Schrift
bleibt waagerecht. Bei horizontalen Weichen liegt die Textmitte 25 CAD-Einheiten
von der geraden Gleisachse entfernt, entsprechend dem Abstand der Signalnamen.
Bei senkrechten Weichen beginnt beziehungsweise endet der Name 25 CAD-Einheiten
neben der Gleisachse und läuft von ihr weg, damit auch lange Namen auf der freien
Seite bleiben.

Namen dürfen über die Elementgrenzen hinausragen. Alle Elementnamen liegen in
einer gemeinsamen CAD-Ebene oberhalb der Elementgrafiken. Dadurch werden sie
auch bei Zustandsänderungen oder nach dem Hinzufügen beziehungsweise Ersetzen
eines Nachbarelements zuletzt gezeichnet. Diese Reihenfolge gilt ebenfalls für
den SVG-Export. Beim Ausblenden, Löschen oder Ersetzen eines Elements wird seine
Namensebene mit ausgeblendet. Die Ansichtsschalter für Elementnamen gelten
weiterhin. Kollisionen zwischen Namen werden nicht automatisch aufgelöst;
die Auswahl per Mausklick verwendet weiterhin das Elementraster.

## Speicherung der View-Optionen

Die View-Optionen aus Abschnitt `Menü Ansicht in LupeForm` sollen im Key-Value-Store pro Projekt gespeichert werden, so dass bei wiederholtem Öffnen des Projektes (Anzeigen des LupeForm) die View-Optionen wiederhergestellt werden. Die Mechanik des Key-Value-Store ist analog der Verwendung zu den configData zu bauen. Wenn die entsprechenden Key-Werte nicht existieren, sollen die View-Optionen auf Standardwerte gesetzt werden. Die View-Optionen sollen beim Beenden von LupeForm im Key-Value-Store gespeichert werden.

Die eingeschränkte Option **Elementname** verwendet weiterhin den bestehenden Schlüssel `element_name_visible` (Standard: eingeschaltet). **Elementnamen (alle)** wird separat unter `all_element_names_visible` gespeichert (Standard: ausgeschaltet). Beide Schlüssel erhalten wie die übrigen View-Optionen das projektbezogene Präfix.

Die Option **Simulationsbefehle** wird unter
`estw3_lupe_project_<Projekt-ID>_simulation_commands_visible` gespeichert.
Fehlt der Wert, gilt `false`. Der Wert wird beim Umschalten und beim Schließen
des Simulationsfensters geschrieben und beim Öffnen desselben Projekts wiederhergestellt.

