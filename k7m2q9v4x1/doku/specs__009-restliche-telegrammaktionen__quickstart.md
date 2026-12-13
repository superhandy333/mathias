# Quickstart: Verbleibende Telegrammaktionen prüfen

## Ziel

Diese Anleitung prüft Parser, fachliche Modellwirkung, MQTT-Retain, Action-Nummern
und die Simulationsthread-Grenze für K6–K8/K13 sowie die fehlenden Meldungen.

## Voraussetzungen

- Konfigurierter bestehender CMake-Build im Verzeichnis `build`
- Windows mit den vorhandenen Win32-/Winsock-Abhängigkeiten
- Lokaler Port für die automatisierten Brokerprüfungen
- Für manuelle Abnahme: laufende Simulation mit mindestens Gleis, Weiche und Signal

## Automatische Prüfung

### Ausgangsstand vor der Implementierung

Am 2026-12-13 wurden die CTest-Ziele `mqtt`, `mqtt_markierung`, `weiche_melder`,
`rangierstrassen` und `zugstrassen` ausgeführt. Alle fünf Tests bestanden; die
Gesamtlaufzeit betrug 94,01 Sekunden.

Die Quelleinsicht von `CMakeLists.txt` bestätigte, dass `estw_mqtt_tests` die
benötigten Dateien `mqttbroker.cpp`, `mqttmarking.cpp`, `mqtttelegram.cpp`,
`estw/signal.cpp`, `estw/element.cpp`, `estw/weiche.cpp` und
`tests/mqtt_tests.cpp` enthält.

### 1. MQTT-Testziel bauen

```powershell
cmake --build build --target estw3 estw_mqtt_tests estw_mqtt_marking_tests
```

Erwartung: Build endet ohne Compiler- oder Linkerfehler.

### 2. Fokussierte Laufzeittests

```powershell
ctest --test-dir build -R '^(mqtt|mqtt_markierung|weiche_melder)$' --output-on-failure
```

Erwartung:

- alle gültigen K6/K7/K8/K13-Verträge werden angenommen
- falsche Parameter, Typen, Topics, Actions und Retain werden abgewiesen
- K5/M105 bleiben unverändert grün
- M103/M104/M106/M109/M110/M111 entstehen nur bei tatsächlichen Änderungen
- M107/M108 verwenden die neuen Actions
- Late Subscribe liefert den letzten Istwert
- die neuen Meldungen werden nach elf Sekunden nicht periodisch wiederholt
- Restart verwirft alte Meldungen und Kommandofreigaben

### 3. Angrenzende Modellregressionen

```powershell
ctest --test-dir build -R '^(rangierstrassen|zugstrassen)$' --output-on-failure
```

Erwartung: Befahrbarkeits- und Signalprüfungen verhalten sich unverändert.

## Prüfszenarien gegen den MQTT-Vertrag

### K6/M106

1. K6 mit Wert `1` an ein Gleis senden.
2. M106 mit Wert `1` und identischer ID beobachten.
3. K6 erneut mit Wert `1` senden; keine zusätzliche M106 beobachten.
4. K6 mit Wert `0`; M106 `0` beobachten.
5. Schritte an Signal, Weiche und Auflöseelement wiederholen.

### K7/M110

1. Signal in Halt bringen.
2. K7 `1`; Signalsperre und M110 `1`.
3. K7 `0`; M110 `0`.
4. Signalsperre bei nicht zulässigem Signalzustand anfordern; keine Änderung.

### K8/M111 und K13/M107/M108/M111

1. Voraussetzungen für Ersatzsignal erfüllen.
2. Parameterloses K8 senden; M111 `1`.
3. K8 wiederholen; keine zweite M111.
4. Parameterloses K13 senden; HSV `0`, VSV `0`, Ersatzsignal aus.
5. Nur die tatsächlich geänderten M107, M108 und M111 dürfen erscheinen.

### M103 und M104

1. Weiche in Gegenlage umstellen.
2. M103 `-1` oder `1` beim Motorstart beobachten.
3. M103 `0` beim Erreichen der Endlage beobachten.
4. Verschluss zweimal aufbauen: nur M104 `1` beim Übergang `0 -> 1`.
5. Einen Verschluss lösen: keine M104.
6. Letzten Verschluss lösen: M104 `0`.
7. Eine laufende Weiche auffahren: M103 `0`; keine fortgesetzte Motorbewegung.

### M109

1. Positive Fahrtanforderung bewirkt bestehende Wiederholungssperre; M109 `1`.
2. Wiederholungsfreigabe der vorhandenen Fahrstraßenlogik auslösen; M109 `0`.
3. Unveränderten Zustand wiederholt setzen; keine weitere M109.

## Manuelle Panelabnahme

1. Einen Panelclient auf `estw3/elemente/+/103`, `/104`, `/106`, `/109`, `/110`
   und `/111` abonnieren lassen.
2. Simulation öffnen und Initialwerte prüfen.
3. Client trennen, erneut abonnieren und sicherstellen, dass nur der letzte Wert je
   Topic retained geliefert wird.
4. Alle oben genannten Zustände einmal ändern.
5. Mindestens elf Sekunden ohne Änderung warten: M100 sowie M107/M108 dürfen sich
   weiter wiederholen; die neuen Elementmeldungen nicht.
6. Simulation schließen und neu öffnen: alte Kommandos oder Retainwerte dürfen
   nicht übernommen werden.

## Verifizierungsgrenze

Automatisierte Tests belegen Parser, Queue, Broker, Modellcallbacks, Topics und
Retain. Die sichtbare gleichzeitige Bedienung mit einem echten externen Panel
bleibt eine separate manuelle Abnahme und darf nicht als automatisiert bestanden
gemeldet werden.

## Implementierungs- und Prüfstand 2026-12-13

### Automatisch ausgeführt

```powershell
cmake --build build --target estw3 estw_mqtt_tests estw_mqtt_marking_tests
ctest --test-dir build -R '^(mqtt|mqtt_markierung|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure
```

Der Build war erfolgreich. Alle fünf betroffenen CTests bestanden:

- `weiche_melder`: bestanden
- `mqtt`: bestanden
- `mqtt_markierung`: bestanden
- `rangierstrassen`: bestanden
- `zugstrassen`: bestanden

Gesamtlaufzeit des abschließenden Laufs: 98,38 Sekunden, 0 Fehler.

### Noch manuell abzunehmen

Die Bedienung mit einem echten externen Panel, die gleichzeitige Beobachtung der
Topics und die visuelle Simulation aller Zustände bleiben offene manuelle Abnahme.
Sie wird durch die oben beschriebenen automatisierten Tests nicht als bestanden
gemeldet.
