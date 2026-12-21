# Prüfanleitung: Alternative Fahrstraße

Bezug: [Spezifikation](spec.md), [Datenmodell](data-model.md), [UI-Vertrag](contracts/alternative-fahrstrasse.md).

## Voraussetzungen

Windows mit interaktiver Win32-Sitzung, bestehendes C++20-/CMake-/Ninja-/Clang-Setup und MariaDB-C++-Connector wie im Projekt. Die Integration benötigt die Connector-DLL und Loopback-Port 1883. CTest verwendet dafür bereits `RUN_SERIAL` und `RESOURCE_LOCK mqtt1883`; externe Prozesse werden dadurch nicht gesperrt. Ist der Port durch eine andere Anwendung belegt, den Konflikt als Umgebungsblocker melden und keinen fremden Prozess beenden.

Die folgenden Befehle wurden für den finalen Feature-020-Prüfstand am 2026-12-21
ausgeführt.

## Konfiguration und Build

Separates Verzeichnis vermeidet die vom laufenden Programm möglicherweise belegte Anwendung im Hauptbuild. Die gezeigten Toolpfade entsprechen dem untersuchten vorhandenen Cache; bei abweichender Installation mit dem vorhandenen lokalen Toolchain-Setup ersetzen. Compiler wird nur beim Konfigurieren angegeben, nicht in CMakeLists festgelegt.

```powershell
cmake -S D:/csharp/CPP/estw/estw3 -B D:/csharp/CPP/estw/estw3/build/feature020 -G Ninja -DESTW_BUILD_TESTS=ON "-DCMAKE_CXX_COMPILER=C:/Program Files/LLVM/bin/clang++.exe" "-DCMAKE_RC_COMPILER=C:/Program Files/LLVM/bin/llvm-rc.exe" "-DCMAKE_MAKE_PROGRAM=D:/Programme/Ninja/ninja.exe"
cmake --build D:/csharp/CPP/estw/estw3/build/feature020 --parallel 2 --target estw3 estw_fahrstrassenauswahl_tests estw_fahrwegvorschau_integration_tests estw_fahrwegvorschau_geometry_tests estw_fahrwegvorschau_rendering_tests estw_mqtt_marking_tests estw_weiche_melder_tests estw_rangierstrassen_tests estw_zugstrassen_tests
ctest --test-dir D:/csharp/CPP/estw/estw3/build/feature020 --output-on-failure -R '^(fahrstrassenauswahl|fahrwegvorschau_integration|fahrwegvorschau_geometrie|fahrwegvorschau_rendering|mqtt_markierung|weiche_melder|rangierstrassen|zugstrassen)$'
```

Erwartet: Anwendungsbuild und alle acht ausgewählten CTests erfolgreich. Die bekannte MariaDB-Importwarnung zu `DllMain` ist separat zu protokollieren, falls sie weiterhin erscheint. Ein fehlgeschlagener/übersprungener Integrationstest ist keine bestandene Prüfung.

## Automatisierte Abgleichprüfung

Im bestehenden `fahrstrassenauswahl`-Test nach Erweiterung:

| Fall | Erwartetes Ergebnis |
| --- | --- |
| A Standard, Alternative B, wiederholter Abgleich desselben Paars | B bleibt ausgewählt; Standard bleibt A. |
| Kein Standard, A erster Datensatz, Alternative B | B bleibt auch nach Abgleich erhalten. |
| A → B → C, auch bei umgekehrter Endpunktreihenfolge | C bleibt aktuell; genau ein Häkchen. |
| Gleicher Kandidat erneut gewählt / unverändertes K1 / ignorierter dritter Klick | Keine neue Vorwahl und keine Zustandsänderung. |
| Andere Kombination nach Abwahl / vollständigem Clear | Neue reguläre Vorwahl; alte Alternative wird nicht übernommen. |
| Auswahl-ID verschwindet bei gleichem vollständigem Paar, andere Kandidaten bleiben | `nullopt`, kein Ersatzkandidat; Aufrufer setzt zurück. |
| Auswahl-ID und sämtliche Kandidaten verschwinden bei gleichem vollständigem Paar | Ebenfalls `nullopt`, nicht `Empty`; Aufrufer setzt zurück. |
| Neue vollständige Auswahl ohne passende Fahrstraße | `Empty` nach bestehender Erstwahlregel. |
| Einzeltreffer / keine Treffer / mehrere Standards | Bestehende Regeln unverändert. |

## Produktions-LupeForm-Sequenz

Nach Erweiterung des bestehenden Integrationstests echte LupeForm und deren vorhandenen Friend-Zugang verwenden. Die zulässigen Projektfixtures benötigen eindeutige IDs/Bezeichnungen, vollständige Pflichtrollen, gültige Sollstellungen und typgerechte Programmfallfreigaben. Der vorhandene Ablehnungsfall ohne diese Freigaben reicht für den Nachweis der korrekten Route nicht aus.

1. A als Standard oder ersten Datensatz vorwählen, B wählen, denselben Auswahlabgleich wie nach Menüende tatsächlich ausführen.
2. Nach weiteren unveränderten Abgleichen aktuelle ID, Kandidatenhäkchen, Vorschau und Farbe auf B prüfen. Leeres Popup über denselben nachgelagerten Abgleich nachbilden.
3. Echten `button_verarbeiten_click` ausführen. Über die reale ESTW-Fahrstraße nachweisen: nur B eingeschaltet, A bleibt aus; Auswahl/Vorschau danach leer. Für A → B → C muss ausschließlich C eingeschaltet sein.
4. Negative Variante: A zulässig, B wegen einer B-spezifischen Bedingung abgewiesen. Bestehende Diagnose muss B betreffen; A bleibt aus. Nicht bloß den leeren Zustand nach Verarbeiten prüfen.
5. Beide Typwechsel und einen Wechsel gleichen Typs prüfen; gemeinsamen Weichenkörper mit AB/AC-Sollwechsel sowie nur vorher/nur nachher verwendete Abschnitte abdecken. Die aktive Vorschau muss exakt dem neuen Verlauf entsprechen.
6. Vor/nach reiner Alternativwahl die tatsächlichen Betriebswerte vergleichen, einschließlich Weichen-/Signalstellung, Belegung, Beanspruchung, Verschluss und Sperre. Ein Vergleich nur der Anzahl beobachteter Werte belegt keine Zustandsneutralität. Zusätzlich den folgenden Pfadnachweis durchführen: Auch vollständig unveränderte Werte schließen eine erfolglos ausgeführte Zulassungsprüfung nicht aus.
7. Endpunktabwahl lokal/K1, Abbrechen, bestätigten und abgelehnten Reset, Verlassen/Schließen sowie erneutes Auswählen prüfen. Editor-Markierungen und bestehende M100-Übergänge bleiben wie im Bestand.

Friend-Zugriff auf Auswahl und anschließenden Produktionsabgleich ersetzt keine echte Popup-Sichtabnahme. Er darf keine zweite Nachbildung des Auswahl- oder Einschaltalgorithmus enthalten.

## Nachweis ohne Vorabzulassung

Für FR-009 und SC-005 ist neben den Laufzeittests ein expliziter statischer Produktionspfadnachweis erforderlich. Dieser wird bei der späteren Implementierung in diesem Prüfprotokoll mit tatsächlichen Datei-/Funktions-/Zeilenfundstellen eingetragen und bei T029 gegen den finalen Stand geprüft.

1. Die tatsächlichen Eintrittspunkte für erstmalige Auswahl, den dynamischen Fahrstraßenbefehl im Popup, erneute Wahl desselben Eintrags, Menüende, idempotentes K1 und ignorierten dritten Klick aufführen.
2. Ihre transitiven Aufrufpfade durch Auswahlabgleich, Vorschau, Neuzeichnen und beteiligte Rückrufe verfolgen. Insbesondere `refreshSimulationRouteChoice`, `synchronizeSimulationSelection`, `applySimulationSelectionChanges` und `applySimulationRouteChoice` sowie die neue Abgleichfunktion prüfen; indirekte und virtuelle Aufrufe nachvollziehen. Eine Funktionsnamensuche allein ist kein Nachweis.
3. Für jeden dieser reinen Auswahlpfade dokumentieren, dass weder die zentrale Fahrstraßenanforderung noch deren betriebliche Struktur-/Zulassungsprüfung erreichbar ist. Tatsächliche Betriebsanforderungen separat dem Einstieg Verarbeiten zuordnen. Reguläre Kontextbefehle und unabhängige Simulationsereignisse sind andere Auslöser und nicht der Alternativwahl zuzurechnen.
4. Den bestehenden Übergang vom Verarbeiten-Handler zur ausgewählten ID und zum unveränderten Zulassungsmechanismus mit Fundstellen angeben. Unaufgelöste Rückrufe oder indirekte Aufrufe als offene Prüflücke melden; SC-005 insoweit nicht als nachgewiesen markieren.

Erforderliche Protokollspalten: Auswahlereignis, Eintrittsstelle, verfolgte Funktionen/Rückrufe mit Fundstellen, Ergebnis zur Erreichbarkeit von Anforderung/Zulassung, verbleibende Prüflücke. Die Dokumentation des Prüfschemas ist noch kein erfolgreicher Pfadnachweis; dieser bezieht sich auf die spätere Implementierung.

## Manuelle Sicht- und Bedienabnahme

Testprojekt mit mindestens drei unterschiedlichen Bezeichnungen und gemeinsamen Endpunkten verwenden: A Standard (Zug), B Alternative (Rangier), C weitere Alternative. Mindestens zwei Wege sollen sich in Abschnitten und an einer gemeinsam verwendeten Weiche unterscheiden. Zusätzlich Kombinationen ohne Standard sowie mit nur einer Fahrstraße vorhalten. Bei tatsächlicher Aktivierung die bestehenden Auflöse-/Resetabläufe verwenden, bevor erneut getestet wird.

1. Endpunkte auch in umgekehrter Klickreihenfolge wählen. Startkontextmenü zeigt alle Bezeichnungen, genau ein Häkchen und den unabhängigen Standardhinweis; Ziel und fremde Signale zeigen diese Gruppe nicht.
2. B im echten Popup wählen, Menü schließen, erneut öffnen und ohne Auswahl schließen. B bleibt angehakt und vorangezeigt, A bleibt nur als Standard markiert.
3. Wechsel A → B → C: alte Wegteile verschwinden, gemeinsame Weiche zeigt den neuen Sollast; Zug grün, Rangier blau, beide Rahmen jeweils gleichartig. Auch B → B darf keine Zusatzkonturen erzeugen.
4. Mit `Simulationsbefehle` an und aus wiederholen. Alternativen bleiben in beiden Fällen verfügbar; vorhandene Signal-BB/SB folgen weiterhin dem Katalog.
5. Verarbeiten fordert die zuletzt sichtbare Fahrstraße an. Positive und negative Zulassung prüfen; keine automatische Ersatzfahrstraße.
6. Einzeltreffer unverändert voranzeigen/verarbeiten. Endpunkt abwählen, abbrechen, Reset bestätigen beziehungsweise ablehnen und Projekt/Simulation verlassen. Kein alter Alternativzustand nach erneuter Auswahl; einzelne verbleibende Markierung weiß.

## Ergebnisprotokoll

Bei Implementierung Datum, Buildverzeichnis, ausgeführte Befehle, Zahl und Ergebnis der CTests sowie gegebenenfalls Umgebungsblocker eintragen. Manuelle Fälle separat als bestanden/offen dokumentieren, mit Bezug zur Nutzerbestätigung. Historische Abnahmen von Feature 019/017 sind keine Abnahme von Feature 020.

Stand 2026-12-21 (Planung): Quellen-/Quelltextanalyse und Dokumentprüfung ausgeführt. Implementierung, Build, neue Laufzeitregressionen und manuelle Sichtabnahme für Feature 020 stehen noch aus.


## Implementierungsprüfstand 2026-12-21

T001: Der vorbestehende Arbeitsstand umfasst unter anderem Feature-017-Menüänderungen
und Feature-019-Vorschau-/Teständerungen. Diese werden erhalten. Git-Ignore-Regeln
für C++-Buildprodukte sind vorhanden; keine zusätzliche Projektinitialisierung.

T002: Separater Build `build/feature020` mit den oben dokumentierten Toolpfaden
konfiguriert. Baseline-Build der Auswahl- und Produktionsintegration erfolgreich;
CTests `fahrstrassenauswahl` und `fahrwegvorschau_integration`: 2/2 bestanden
(14,76 Sekunden). Bekannte MariaDB-DllMain-Importwarnung beim Linken.
Die Baseline verwendet die vor dem Regressionstest kompilierten Produktions-/Testobjekte.

## Abschließender Implementierungsprüfstand 2026-12-21

Die Implementierung verwendet die projektinterne Funktion
`reconcileSimulationRouteChoice` in `simulationroutechoice.cpp` und bindet sie zentral
über `LupeForm::refreshSimulationRouteChoice` in `lupeform.cpp` ein. Die bestätigte
Schließen-Simulation ruft nun unmittelbar denselben vollständigen Clear-Pfad auf.
Keine Persistenz-, Schema- oder öffentliche LupeForm-Schnittstelle wurde ergänzt.

Ausgeführt:

```powershell
cmake --build D:/csharp/CPP/estw/estw3/build/feature020 --parallel 2 --target estw3 estw_fahrstrassenauswahl_tests estw_fahrwegvorschau_integration_tests estw_fahrwegvorschau_geometry_tests estw_fahrwegvorschau_rendering_tests estw_mqtt_marking_tests estw_weiche_melder_tests estw_rangierstrassen_tests estw_zugstrassen_tests
ctest --test-dir D:/csharp/CPP/estw/estw3/build/feature020 --output-on-failure -R '^(fahrstrassenauswahl|fahrwegvorschau_integration|fahrwegvorschau_geometrie|fahrwegvorschau_rendering|mqtt_markierung|weiche_melder|rangierstrassen|zugstrassen)$'
```

Ergebnis:

- Anwendungsbuild und alle neun aufgeführten Test-/Anwendungsziele erfolgreich.
- Acht von acht CTests bestanden (`63,64 s`).
- Bekannte MariaDB-Importwarnung: `skipping imported DllMain symbol`.
- Port 1883 war frei; keine fremden Prozesse wurden beendet.
- Automatisiert geprüft: Erhalt von B/C über wiederholten Abgleich und Menüende,
  umgekehrtes Paar, ignorierter dritter Klick, `nullopt` bei entfallener Wahl,
  Standardkonflikt, neuer Vorwahl nach Clear, vollständige AB/AC-/Farbwechsel,
  positive und B-spezifisch negative Verarbeitung, ungültige Auswahl-ID,
  Abbrechen, Reset ja/nein, bestätigtes Schließen sowie K1/M100 und unabhängige
  Editor-Markierung.

## Nachgewiesene Produktionspfade ohne Vorabzulassung

| Auswahlereignis | Tatsächlicher Pfad | Zulassungs-/Anforderungspfad erreichbar? |
| --- | --- | --- |
| Erste oder geänderte lokale Auswahl | `lupeform.cpp:1381 applySimulationSelectionChanges` → `refreshSimulationRouteChoice` → `reconcileSimulationRouteChoice` (`simulationroutechoice.cpp:71`) → `applySimulationRouteChoice` (`lupeform.cpp:1425`) | Nein; Vorschauadapter, Neuzeichnen und Buttonstatus only. |
| Menüauswahl einer Route | `lupeform.cpp:2110 ShowContextMenu` → `selectSimulationRoute` → `applySimulationRouteChoice` | Nein; die Auswahl wendet nur den Vorschau-/Farbpfad an. |
| Menü ohne Befehl, idempotentes K1, ignorierter dritter Klick, Synchronisierung | `lupeform.cpp:1495 synchronizeSimulationSelection` → `refreshSimulationRouteChoice` → erhaltender Abgleich | Nein; unveränderte gültige ID wird erhalten. |
| Verarbeiten | `lupeform.cpp:1319 button_verarbeiten_click` → `synchronizeSimulationSelection` → `Estw::requestFahrstrasseWithResult(routeId)` (`estw/estw.cpp:131`) → `Fs::requestActivationWithResult()` (`fs.cpp:311`) | Ja, ausschließlich hier und nur nach dem Button-Einstieg. |

Die Betriebswertvergleiche der Integration prüfen zusätzlich Belegung, Befahrbarkeit,
Beanspruchungen, Verschlüsse, Signal-/Weichenzustände und Flankenschutz vor/nach der
reinen Auswahl. Im finalen Pfad sind keine nicht aufgelösten Rückrufe oder indirekten
Zulassungsabkürzungen verblieben.

## Manuelle Abnahme

Die automatisierten Tests ersetzen die native `TrackPopupMenu`-Bedienung und die
optische Kontrolle nicht. T027 bleibt offen: Popupposition/Häkchen,
Standardzusatz, sichtbare Konturübergänge, beide SB-Sichtstellungen und reale
Bedienfolge sind am gestarteten TEST3-Projekt beziehungsweise einem gleichwertigen
Testprojekt durch Benutzerprüfung abzunehmen.
