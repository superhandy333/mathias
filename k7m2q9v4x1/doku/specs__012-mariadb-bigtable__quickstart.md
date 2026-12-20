# Prüfanleitung: Zentrale MariaDB-Verbindungsdaten

## Voraussetzungen

- Windows-Arbeitsplatz mit dem vorhandenen CMake/Ninja- und MariaDB-Connector-Setup.
- Keine produktiven Schlüssel oder Verbindungsdaten in der Prüfumgebung.
- Automatisierte Tests verwenden injizierte Beispieldokumente und Fake-Transport.
- Eine manuelle Integrationsabnahme verwendet ausschließlich einen isolierten Testdienst.

## Automatisierter Build

Aus dem Repository-Root:

```powershell
cmake -S CPP/estw/estw3 -B build/feature012-clang -G Ninja -DCMAKE_CXX_COMPILER="C:/Program Files/LLVM/bin/clang++.exe" -DESTW_BUILD_TESTS=ON
cmake --build build/feature012-clang
ctest --test-dir build/feature012-clang --output-on-failure
```

Die konkrete vorhandene CMake-Option heißt `ESTW_BUILD_TESTS`; die endgültige Taskliste ergänzt Testziele für Client, Repository und Migration.

## Implementierungs- und Prüfstand 2026-12-17

- Der vollständige `estw3`-Target wird mit Clang 21.1.8 und Windows-SDK gebaut.
- Vollständiger Build in `D:/csharp/build/feature012-clang`: erfolgreich.
- Vollständiger CTest-Lauf: **17 aktivierte Tests bestanden**, 0 fehlgeschlagen.
- Deaktiviert bleiben die bestehenden Ziele `mrdb` und
  `ausschnitt_mariadb`; sie wurden nicht ausgeführt.
- Feature-spezifisch bestehen `bigtableconnectionclient`, `configsettings`,
  `configsettings_ui` und `configsettings_connection`.
- Die echte manuelle Abnahme gegen einen isolierten BigTable-Testdienst und die
  physische Maus-/Tastaturbedienung sind nicht ausgeführt und bleiben offen.

## Kernprüfung 1: Vertragsparser und sicherer Transport

1. Lade drei synthetische Profildokumente über den Fake-Transport.
2. Prüfe Sortierung, GUID/Key-Identität, Pflichtfelder und Portgrenzen.
3. Erzeuge fehlende Schlüssel, HTTP-Fehler, falsche Action, `Error != 0`, invalides JSON und doppelte IDs.
4. Erwartung: kein Upsert; keine Antwort, kein Schlüssel und kein Passwort erscheint in Diagnosen.

## Kernprüfung 2: Diff und Konflikte

1. Lade Ausgangsbestand mit drei Profilen.
2. Ändere eines, füge eines hinzu und lasse eines unverändert.
3. Speichere über das Repository.
4. Erwartung: genau zwei Upserts, keine Löschanfrage, unverändertes Profil wird nicht geschrieben.
5. Wiederhole mit externer Änderung eines Zielprofils.
6. Erwartung: Konfliktanzeige, keine ungefragte Überschreibung, unbeteiligte Ergänzung bleibt erhalten.

## Kernprüfung 3: Setup und UI

1. Öffne `Setup → MariaDB → Verbindungen verwalten`.
2. Prüfe Neu, Doppelklick, Kontextmenü per Maus/Tastatur und Detailbearbeitung.
3. Erwartung: Kontextmenü enthält ausschließlich Bearbeiten.
4. Speichere nur das Detail, teste und breche das Setup ab.
5. Erwartung: keine zentrale Schreibanforderung.
6. Speichere das Setup bestätigt.
7. Erwartung: nur neue/geänderte Profile werden übertragen; aktive ID bleibt lokal.

## Kernprüfung 4: Migration und Wiederanlauf

1. Erzeuge temporären KVS-Gesamtsatz und temporäre Einzelschlüssel.
2. Öffne die Migrationsvorschau und breche ab.
3. Erwartung: kein Upload, Altbestand unverändert.
4. Bestätige Migration und simuliere danach Timeout beim zweiten Vorgang.
5. Starte den Vorgang erneut.
6. Erwartung: dasselbe Zielprofil wird rückgelesen oder mit derselben GUID wiederholt; keine Duplikate.
7. Nach Abschluss leere den simulierten Zentralbestand und starte neu.
8. Erwartung: keine erneute lokale Migration.

## Kernprüfung 5: Quellenunabhängigkeit und aktive Auswahl

1. Setze DataSource auf CSV beziehungsweise mrdb und entferne zentrale Konfiguration.
2. Starte und nutze die jeweilige Datenquelle.
3. Erwartung: kein zentraler Zugriff erforderlich.
4. Verwende zwei lokale Konfigurationen mit unterschiedlichen aktiven IDs.
5. Erwartung: Auswahlwechsel und Umbenennung verändern nur die jeweiligen Beziehungen, nicht die andere Installation.

## Manuelle isolierte Abnahme

1. Einen isolierten BigTable-Testdienst mit `Connections` und Testschlüssel bereitstellen.
2. Profile über estw3 anlegen und bearbeiten.
3. Einen abhängigen Testkonsumenten über denselben Schlüssel lesen lassen.
4. Kontextmenü, Tastaturbedienung, maskiertes Passwort, Ausfallmeldungen und erneuten Versuch prüfen.
5. Bestätigen, dass keine Bedienung oder Anfrage ein Profil entfernt.

Diese manuelle Abnahme bleibt getrennt vom automatisierten Prüfstand und darf keinen produktiven Dienst verwenden.

## Erwarteter Abschlussnachweis

Der spätere Abschlussbericht muss unterscheiden:

- tatsächlich ausgeführter Build und Ergebnis,
- bestandene/fehlgeschlagene CTest-Ziele,
- ausgeführte manuelle Testdienst-Abnahme,
- verbleibende oder nicht ausführbare manuelle Prüfungen.
