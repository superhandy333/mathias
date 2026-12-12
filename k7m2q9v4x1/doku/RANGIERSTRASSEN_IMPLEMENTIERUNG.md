# Rangierstraßen im Simulationsmodus

Prüfstand: 9. Oktober 2026. Fachliche Quellen sind
[lupeform.md](lupeform.md) und [rangierstrasse.md](rangierstrasse.md).

## Abgleich und Umsetzung

| Bereich | Vorher | Jetzt |
|---|---|---|
| Bedienung | Auswahl mit höchstens zwei Signalen/Blindzielen und Auflösemelder bereits vorhanden | Auswahlregeln als gemeinsam getestetes Modell; Verarbeiten nur bei zwei Markierungen; Abweisung behält Auswahl |
| Ermittlung | Start/Ziel bereits unabhängig von der Reihenfolge gesucht | Genau eine passende Projektion erforderlich; unvollständige oder widersprüchliche Referenzen werden zentral abgewiesen |
| Aktivzustand | Eigenständiges `an` neben einem unvollständigen Status | Ausschließlich aus Status > 0 abgeleitet |
| Zulassung | Nur wenige Bedingungen; vorhandener Ziel-ZIF wurde fälschlich geprüft; Anforderung konnte trotzdem Erfolg melden | Alle 13 Rangierbedingungen, einmalig vor Status 1; Ziel-ZIF ohne Einfluss; negative ZP verändert die Sicherungszustände nicht |
| Beanspruchungen | Keine vollständigen Statusaktionen; an Weichen fehlte Strang A | Fahrweg, Start-A, Zielsignal-B, Gegenrichtungssignal-A/B, Weiche-A und Sollstrang B/rechts oder C/links |
| Weichen | Manueller Wechselbefehl und Hintergrundtimer | Gezielte Sollanforderung; tatsächliche Lage wird abgewartet; Laufzeit- und projektierte Sperren werden berücksichtigt |
| Verschluss | Gemeinsamer Zähler vorhanden, aber keine Fahrstraßenbeiträge | Genau ein Beitrag je Weiche und Einstellung; Auflösung nimmt nur diesen Beitrag zurück |
| Signal/ZIF | Zustandsfolge fehlte; Ziel-Wrapper verwarf den übergebenen ZIF-Wert | Projektierte Rangierfahrt -1/-2 und Ziel-ZIF bei Eintritt in Status 4 |
| Überwachung | Keine Statusüberwachung | Verlust der Beanspruchung, Weichenlage oder des Verschlusses: Halt, Ziel-ZIF zurücknehmen und 4 → 3; Wiederkehr: 3 → 4 mit Ziel-ZIF ohne erneute ZP oder erneuten Verschluss |
| Auflösung | Schaltete sofort aus, ohne tatsächliches Halt abzuwarten | Halt anfordern und Ziel-ZIF zurücknehmen; tatsächliches Halt beobachten, dann eigene Verschlüsse und Beanspruchungen entfernen, zuletzt Status 0 |
| Anzeige | Simulation, Weichenmotor und Darstellung liefen auf getrennten Threads | Gemeinsamer Fenstertimer; mechanischer Schritt vor Darstellung; unmittelbare Aktualisierung nach Bedienaktionen |
| Testbedienung | Button „An“ griff fest auf Fahrstraße 100 zu | Bedienung ausschließlich über die projektierte Start-/Zielkombination |

Die Rangierstraße hat gemäß Spezifikation keine Flanken-, Vorweg-, Unterwegs-
oder Transportelementsrollen. Solche Projektionen werden abgewiesen. Eine
Zugstraßenmechanik wurde nicht ergänzt. Die PZSP-Prüfung fragt den aktiven
Zugstraßenstatus und die projektierte Flankenrolle ab; bloße Projektierung und
ein manuell gesetztes Signal-Flankenflag sind kein Ersatz für einen aktiven Zugstraßenstatus.

## Zustandsübergänge

- 0 → 1: Struktur und einmalige ZP positiv; Beanspruchungen anfordern.
- 1 → 2: Beanspruchungen tatsächlich vorhanden; Weichenstellung anfordern.
- 2 → 3: Beanspruchungen vorhanden und alle Weichen tatsächlich in Sollstellung; gemeinsamen Verschlusszähler je Weiche einmal erhöhen.
- 3 → 4: Diese Voraussetzungen bestehen weiterhin und alle Weichen sind verschlossen; projektierte Fahrtstellung und Ziel-ZIF setzen.
- 4 → 3: Status-4-Voraussetzung entfällt; Startsignal Halt anfordern, Ziel-ZIF zurücknehmen, Verschlüsse und Beanspruchungen erhalten.
- 3 → 4: Voraussetzungen wieder vorhanden; Fahrtstellung und Ziel-ZIF erneut setzen, Verschlusszähler unverändert.
- Auflösung in jeder aktiven Rangierphase: Halt anfordern und Ziel-ZIF zurücknehmen → tatsächliches Halt abwarten → eigene Verschlussbeiträge entfernen → eigene Beanspruchungen entfernen → Status 0.

Dynamische Zustände werden ausschließlich in Laufzeitobjekten gehalten.

## Ziel-ZIF

Der Ziel-ZIF wird beim Überwachungsrückfall 4 → 3 und bei Beginn der
Auflösung zurückgenommen. Beim erneuten Erreichen von Status 4 wird er
wieder gesetzt. Das erstmalige Erreichen von Status 3 während der Einstellung
nimmt einen zuvor vorhandenen ZIF nicht zurück. Verschlüsse und Beanspruchungen
bleiben beim Rückfall bestehen und werden bei der Auflösung erst nach
tatsächlichem Halt entfernt. Diese Regeln gelten für Signal- und Blindziele.

## Geänderte Dateien

- `structs.h`: benannte Fahrstraßentyp- und Rollen-IDs.
- `estw/fs.h`, `estw/fs.cpp`: Zulassung, Statusautomat, Sicherungsbeiträge, Überwachung, Auflösung und Ziel-Wrapper.
- `estw/estw.h`, `estw/estw.cpp`: zentraler Aufbau aus Projektionen und Abfrage aktiver Zugflanken.
- `estw/gleis.h`, `estw/gleis.cpp`: Zugriff auf PR.
- `estw/weiche.h`, `estw/weiche.cpp`: Strang A, gezieltes Stellen, zyklischer Motorlauf und vollständiger Reset.
- `estw/signal.h`, `estw/signal.cpp`: Rangierfahrt aus zentraler Mechanik und Berücksichtigung von Flankenbeanspruchung.
- `lupeform.h`, `lupeform.cpp`, `toolform.cpp`, `lupe/lupeweiche.cpp`: Bedienung, Aktualisierung und Weichenanzeige.
- `simulationselection.h`, `windowtimer.h`: Auswahlmodell und RAII-Fenstertimer.
- `tests/rangierstrassen_tests.cpp`, `tests/aufloese_melder_tests.cpp`, `tests/fahrstrassen_tests.cpp`, `CMakeLists.txt`: automatisierte Prüfungen.
- Dieses Prüfprotokoll.
- `.agents/rangierstrasse.md`: Ziel-ZIF bei Überwachungsrückfall und Auflösung.

## Build und Prüfungen

Der Build wurde auf ausdrückliche Anforderung dieser Aufgabe mit dem vorhandenen
Clang-/Ninja-Setup und `ESTW_BUILD_TESTS=ON` ausgeführt und bestand.
Die bestehende MariaDB-Linkerwarnung zum importierten DllMain bleibt bestehen.

Alle sechs CTest-Prüfreihen bestanden: Datenvalidierung, MRDB-Integration,
Fahrstraßenpersistenz, Datensatzdetails, Auflösemelder und Rangierstraßenmechanik
(44,42 Sekunden). Nach den letzten Änderungen an Mechanik und
Bedienaktualisierung bestand der Build erneut; Auflösemelder und
Rangierstraßenmechanik wurden erneut geprüft und bestanden (3,64 Sekunden).

Nach Ergänzung der ZIF-Rücknahme bestand der Build erneut. Die beiden betroffenen
CTest-Prüfreihen Auflösemelder und Rangierstraßenmechanik bestanden (2,87 Sekunden).
Die zusätzlichen Fälle prüfen Signal- und Blindziele: erstmaliger Status 3,
Rückfall 4 → 3, Wiederkehr nach Status 4 und Auflösung mit verzögerter Haltstellung.

Abgedeckt sind Signal- und Blindziele, beliebige Auswahlreihenfolge, ungültige
und mehrdeutige Kombinationen, alle wesentlichen ZP-Bedingungen, passende
und widersprechende Sperrlagen, verzögerter Weichenlauf, Beanspruchungen aller
Fahrwegelementtypen, mehrfacher Überwachungsverlust und Wiederkehr ohne
zusätzlichen Verschluss, verzögertes tatsächliches Halt, frühe Auflösung in
Zwischenphasen, gemeinsame Auflöseelemente, Erhalt fremder Stränge und
Verschlussbeiträge sowie Reset einer aktiven Straße. Der aktive Zugflankenfall
wird als Laufzeitabfrage simuliert, ohne eine Zugstraßenmechanik zu implementieren.

Die bestehenden Editor-, PropertyGrid- und Persistenzprüfungen bestanden.
Zusätzlich sind Auswahlregeln, Verarbeiten und der Timerlauf im Fensterthread
automatisiert geprüft. Eine vollständige manuelle Bedienprüfung des Lupenfensters
mit realen Projektdaten wurde nicht durchgeführt.
