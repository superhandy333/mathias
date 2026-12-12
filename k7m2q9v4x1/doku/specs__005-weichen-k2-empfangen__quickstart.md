# Quickstart und Prüfanleitung: K2/M101

Stand: 2026-12-12. Phase-1-Prüfentwurf; nach Implementierung durch den Agenten ausführen und Ergebnisse mit Datum nachtragen.

## Voraussetzungen

- Bestehender CMake-/Ninja-Build unter `build/` mit aktivem `ESTW_BUILD_TESTS=ON`.
- Windows-Umgebung mit eingebettetem MQTT-Broker.
- Ein MQTT-Prüfclient, der Topic, Nutzlast, QoS 0/1, DUP und Retain kontrolliert setzen kann.
- Ein geladenes Simulationsprojekt mit mindestens zwei Weichen in unterschiedlichen Startstellungen.
- Fachvertrag: [K2 und M101](contracts/mqtt-weichenkommandos.md).

## Automatisierte Implementierungsprüfung

Aus dem Projektverzeichnis:

```powershell
cmake --build build
ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure
```

Erwartet:

- Hauptprogramm baut erfolgreich.
- K2-Parser akzeptiert exakt `-1`, `0`, `1`.
- Falsche IDs, Actions, Topics, Typen, Felder und retained Kommandos werden abgewiesen.
- WU bildet alle drei Ausgangsstellungen korrekt ab und nutzt die vorhandenen Schutzregeln.
- M101 verwendet Action/Topic 101, Retain und korrekte Reihenfolge.
- QoS-1-DUP erzeugt keine doppelte Kommandoverarbeitung.
- Action 6 wird für Weichen nicht mehr erzeugt.
- Bestehende K1-, Signal-, Weichenmelder- und Fahrstraßenfälle bleiben grün.

## Ausgangsprüfung vor der Implementierung

Stand 2026-12-12:

- `cmake --build build`: erfolgreich, `ninja: no work to do`.
- `ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure`: 4/4 Tests bestanden (`mqtt`, `weiche_melder`, `rangierstrassen`, `zugstrassen`).
- Git-Prüfung: Buildartefakte unter `build/` werden durch die Repository-Root-Regel `.gitignore:29` ausgeschlossen.

## Prüffall 1: Gerichtete K2-Kommandos

1. Simulation starten; anonymen Client auf Broker verbinden.
2. Weiche in gegensätzliche Endlage bringen.
3. K2 auf `estw3/elemente/<id>/2` mit `value=-1` senden.
4. Wiederholen mit `value=1`.

Erwartung: Die Weiche wird jeweils zur entsprechenden Endlage geführt. M101 meldet beim Verlassen der Endlage `0` und beim Erreichen die neue Endlage. Noch vor einem K2-Kommando gibt die Transportbestätigung keine erreichte Stellung vor.

## Prüffall 2: WU mit allen Ausgangsstellungen

Jeweils `{"id":<id>,"action":2,"value":0}` senden:

| Iststellung bei Verarbeitung | Erwartetes Ziel |
| --- | --- |
| links (`-1`) | rechts |
| rechts (`1`) | links |
| keine Endlage (`0`) | rechts |

Bei gesperrter, besetzter, verschlossener oder aufgefahrener Weiche bleibt die Iststellung unverändert und eine Simulationsdiagnose benennt die fachliche Abweisung.

## Prüffall 3: M101 beobachten und erneut abonnieren

1. `estw3/elemente/+/101` abonnieren.
2. Weiche über beide Endlagen umstellen.
3. Empfangsfolge mit dem tatsächlichen Zustand vergleichen.
4. Zweiten Client nach Abschluss abonnieren.
5. Mindestens fünf Sekunden warten.

Erwartung: Erste und zweite Änderung erscheinen genau einmal als M101; zweiter Client erhält die letzte Stellung mit Retain. Danach erscheint keine periodische Weichenstellungsmeldung. M100- und Signalwiederholungen bleiben vorhanden.

## Prüffall 4: Ungültige und fremde Eingänge

Nacheinander prüfen:

- fehlendes oder nicht ganzzahliges `value`;
- `value=2`;
- falsche oder fremde Action;
- Topic-ID ungleich Nutzlast-ID;
- unbekannte ID oder Gleis-/Signal-ID;
- M101 als eingehendes Telegramm;
- K2 mit Retain-Flag;
- wiederverwendetes QoS-1-DUP;
- weiteres K2 vor Freigabe oder nach Reset;
- volle Kommando-FIFO.

Erwartung: Keine unzulässige Weichenänderung, nachvollziehbare Diagnose und unveränderte M101-Historie. Ein neues, nicht als DUP markiertes QoS-1-K2 bleibt zulässig.

## Prüffall 5: Lebensdauer

1. K2 senden und Simulation schließen, bevor das Kommando wirkt.
2. Simulation neu öffnen und auf `estw3/elemente/+/101` abonnieren.
3. Keine neue K2-Anforderung senden.

Erwartung: Das alte Kommando wirkt nicht nach; alte M101-Retainwerte sind nicht vorhanden. Beim ersten späteren Stellungswechsel erscheint ausschließlich die neue M101.

## Manuelle UI-/Netzwerkabnahme

Automatisierte Tests ersetzen folgende manuelle Abnahmen nicht:

1. In der geöffneten Simulation K2 durch echten externen MQTT-Client mit LAN-Verbindung senden.
2. Sichtbare Stellung, Umlaufmelder, Motorlauf, Verschluss und Umstellsperre gegen M101 prüfen.
3. Brokerbindung, Portkonflikt und Schließen/Wiederöffnen mit M101-Retain beobachten.
4. Sicherstellen, dass lokale Auswahl und M100-Markierungen durch K2 unverändert bleiben.

## Ergebnisdokumentation

Nach der Implementierung hier ergänzen:

- Datum und Buildkonfiguration;
- tatsächlich ausgeführte Build-/CTest-Befehle und Ergebnisse;
- bestandene automatisierte Einzelprüfungen;
- verbleibende manuelle Abnahmen;
- bekannte, nicht bestandene oder übersprungene Prüfungen ohne Erfolgsbehauptung.

## Implementierungs- und Prüfstand 2026-12-12

Automatisch ausgeführte Prüfungen:

- `cmake --build build --target estw_mqtt_tests`: erfolgreich.
- Isolierter vollständiger Ninja-Build mit derselben Clang-/Debug-Konfiguration: erfolgreich; 169/169 Buildschritte beim Erstlauf, danach inkrementell erfolgreich.
- `ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure`: 4/4 bestanden (`mqtt`, `weiche_melder`, `rangierstrassen`, `zugstrassen`).
- MQTT-Sonderfälle: K2-Parser, WUL/WUR/WU einschließlich laufendem Motor, Action 101, Retain ohne Fünf-Sekunden-Wiederholung, M100-/Signalwiederholung, QoS-1-DUP, Retain-Ablehnung, M101 als unzulässiger Eingang, 4096-er Queuegrenze und Brokerneustart bestanden.

Buildhinweis:

- Der reguläre `cmake --build build` konnte wegen der bereits laufenden fremden `build/estw3.exe` (PID 19748) nicht erneut auf `estw3.exe` linken. Die vollständige Kompilierung und Linkprüfung wurden deshalb in einem isolierten Buildverzeichnis erfolgreich wiederholt; der laufende Prozess wurde nicht beendet.

Verbleibende manuelle Abnahmen:

1. Externer MQTT-Client über LAN.
2. Sichtbare Stellung, Umlaufmelder, Motorlauf, Verschluss und Umstellsperre gegen M101.
3. Brokerbindung, Portkonflikt und Schließen/Wiederöffnen mit M101-Retain.
4. Unveränderte lokale Auswahl und M100-Markierung bei K2.
