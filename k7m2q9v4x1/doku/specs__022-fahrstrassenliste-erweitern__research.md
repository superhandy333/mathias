# Research: Fahrstraßenliste mit Start, Ziel und Standard

## 1. Gemeinsamer Listenaufbau

**Decision**: Die vorhandene Konvertierung `convert_fahrstrassen_to_listviewdata` bleibt die einzige Quelle für Header und Zeilenzellen. Der projektspezifische Aufruf filtert nur nach dem gemeinsamen Aufbau.

**Rationale**: `main.cpp` ruft für global und projektbezogen dieselbe `showDatensatzListForm`-Funktion auf. `datensatzdetails.cpp` erzeugt in beiden Fällen dieselbe Fahrstraßenliste und entfernt bei Projektkontext lediglich fremde Zeilen. Eine zweite Implementierung wäre widersprüchlich und würde Tests sowie spätere Aktualisierungen verdoppeln.

**Alternatives considered**: Separater projektspezifischer Dialog; abgelehnt, weil Istzustand und Spezifikation ausdrücklich einen gemeinsamen Aufbau zeigen. Direkte Änderung in `main.cpp`; abgelehnt, weil dort keine fachlichen Zellen erzeugt werden.

## 2. Herkunft der Start- und Zielnamen

**Decision**: Für jede Fahrstraße ausschließlich die flachen `Fahrstrassenelemente` mit passender `FahrstrasseId` und Rollen-ID `2` beziehungsweise `3` auswerten. Danach die `ElementId` in der vorhandenen Elementliste genau einmal auflösen und deren Bezeichnung anzeigen.

**Rationale**: Rollen-ID und Datenbeziehung sind durch Datenmodell und Validierung verbindlich. Die Reihenfolge der Zuordnungen ist keine fachliche Bedeutung.

**Alternatives considered**: Erste gefundene Zuordnung unabhängig von Rollen; abgelehnt, weil Fahrweg- oder weitere Rollen zuerst auftreten können. Suche über Simulationslaufzeitobjekte; abgelehnt, weil die Datensatzliste auch unvollständige und ungültige Projektstände anzeigen muss.

## 3. Fehlerhafte Projektierung

**Decision**: Die betreffende Zelle bleibt leer, wenn null oder mehrere Start-/Zielzuordnungen vorliegen oder die referenzierte Element-ID nicht genau einem Element zugeordnet werden kann.

**Rationale**: Dies entspricht der vom Benutzer geklärten Darstellung und vermeidet eine willkürliche Auswahl oder erfundene Fehlermeldung in einer reinen Anzeigeliste.

**Alternatives considered**: Kennzeichnung `nicht eindeutig`; verworfen, weil nicht beauftragt. Element-ID als Ersatz anzeigen; verworfen, weil dies leicht wie ein gültiger Name gelesen würde. Erste Zuordnung anzeigen; verworfen, weil damit fehlerhafte Daten eindeutig erscheinen würden.

## 4. Standarddarstellung

**Decision**: Die bereits vorhandene Spalte wird beibehalten, direkt nach `Ziel` positioniert und erhält bei `true` genau `x`, sonst eine leere Zeichenkette.

**Rationale**: Der Auftrag verlangt ausdrücklich, die vorhandene Spalte nicht erneut anzulegen. Der aktuelle Iststand `J`/`N` weicht von der gewünschten Darstellung ab.

**Alternatives considered**: `Ja`/`Nein`; verworfen, weil die akzeptierte Darstellung exakt `x` beziehungsweise leer ist. `TRUE`/`FALSE`; verworfen aus demselben Grund.

## 5. Entfernung der Beschreibung

**Decision**: Header und Zellwert `Beschreibung` werden nur aus der Fahrstraßenliste entfernt. Das Feld bleibt in `Fahrstrasse`, Detailgrid, Editor, Persistenz und Validierung unverändert.

**Rationale**: Die Änderung betrifft ausschließlich die Übersicht. Der Benutzer fordert ausdrücklich die weitere Verfügbarkeit in der Detailansicht.

**Alternatives considered**: Beschreibung aus dem Datenmodell entfernen; verworfen, weil fachlich und technisch ausdrücklich ausgeschlossen. Beschreibung als Tooltip darstellen; nicht beauftragt und nicht Teil der Akzeptanzkriterien.

## 6. Breite und Lesbarkeit

**Decision**: Start- und Zielspalten erhalten sinnvolle feste Startbreiten; die Report-Liste bleibt horizontal bedienbar und Spaltenbreiten bleiben anpassbar. Die Entfernung der 350-Pixel-Beschreibung schafft zunächst Platz, ersetzt aber keine manuelle Abnahme langer Namen.

**Rationale**: Die Win32-Report-Liste besitzt bereits Header und feste Spaltenbreiten; bei Überschreitung des Clientbereichs wird der horizontale ListView-Bereich genutzt. Eine starre Anpassung an typische Namen kann lange Namen dennoch abschneiden, daher bleibt nutzerseitige Breitenanpassung Teil des Vertrags.

**Alternatives considered**: Dialog verbreitern; verworfen, weil die Anforderung alle Fenstergrößen und Spalten erreichen können betrifft und reine Breitenvergrößerung begrenzt bleibt. Texte kürzen; verworfen, weil vollständige Elementnamen gefordert sind.

## 7. Verifikation

**Decision**: Fokussierte Regressionen werden in `tests/detail_tests.cpp` ergänzt. Sie prüfen Header, Zellwerte, Blindziel, Mehrdeutigkeit, ungültige Referenzen, globale/projektbezogene Listen und Detailbeschreibung. Ein späterer Anwendungsbuild und `mrdb_datensatz` werden ausgeführt; horizontale Erreichbarkeit und reale Lesbarkeit bleiben manuelle UI-Abnahme.

**Rationale**: Die vorhandene Testdatei prüft bereits sowohl Datenprojektion als auch Detail- und native ListView-Verhalten.

**Alternatives considered**: Nur manuelle Prüfung; verworfen, weil Header, Werte und RowID deterministisch automatisierbar sind. Neue separate Testanwendung; verworfen, solange der vorhandene Test alle betroffenen Pfade abdeckt.
