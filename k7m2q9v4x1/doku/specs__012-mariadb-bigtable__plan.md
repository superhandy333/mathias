# Implementation Plan: Zentrale MariaDB-Verbindungsdaten

**Branch**: `012-mariadb-bigtable` | **Date**: 2026-12-17 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/012-mariadb-bigtable/spec.md`

## Summary

MariaDB-Verbindungsprofile werden aus `estw3_config_v1` herausgelöst und als einzelne, versionierte Dokumente in der gemeinsamen BigTable-Datenbank `Connections` verwaltet. `estw3` bleibt die Verwaltungsoberfläche, bietet ausschließlich Neu und Bearbeiten und speichert lokal nur die aktive Profil-ID sowie übrige lokale Einstellungen. Ein injizierbarer BigTable-Repositoryadapter übernimmt Laden, Validierung, Konfliktabgleich, Schreiben und sichere Fehlerabbildung; die vorhandenen Setup-Formulare arbeiten weiterhin mit einer Arbeitskopie. Bestehende lokale Profile werden erst nach ausdrücklicher Vorschau migriert. Ein vorhandenes Löschmenü und bisherige Profilschreibpfade werden entfernt.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Maßgeblich sind [Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md) sowie die in der Spezifikation ausgewählten Quellen. Historische Berichte dienen nur als Kontext.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
|----------------------------|---------------------------------------------|-----------------------|
| FR-001, FR-003, BEST-001 | `activeMariaProfile()` wird auf einen zentral geladenen Profillaufzeitbestand angewendet; die lokale `activeId` bleibt installationsbezogen. | Repository- und Auswahltests mit zwei lokalen Konfigurationen sowie alle sechs Connectorpfade. |
| FR-002, FR-018, BEST-002 | DataSource, CSV, MQTT, Startzähler und Ansichten bleiben lokal. Die Konfigurationsserialisierung enthält keine Profile oder Zugangsdaten mehr. | Konfigurationsroundtrip und Regressionen ohne BigTable-Schlüssel für CSV/mrdb. |
| FR-004, FR-005, BEST-004, BEST-005 | `MainForm` und Datenzugriffe erhalten weiterhin eine verständliche Nichtauswahl und keine implizite Ersatzwahl. | UI- und Connector-Negativtests. |
| FR-006, FR-009 | Kontextmenü und `MariaConnectionListForm::remove()` werden entfernt; Repository und UI bieten keinen Löschpfad. | Test des Menüaufbaus, Quellprüfung und Fake-Transport mit Schreibanfragen ausschließlich zum Anlegen/Aktualisieren. |
| FR-007, FR-008, FR-021, FR-022 | Profilparser und Validierung prüfen GUID, eindeutigen Namen, Pflichtfelder und Portbereich; Fehler und Ausgaben werden secretsicher. | Parsermatrix, Unicode-/Formular-Roundtrips und Diagnose-Leaktests. |
| FR-010 bis FR-014 | Bestehender Setup-Abschluss bleibt der Commit-Punkt. Ein separater Migrationsdienst liest Altformate, erzeugt Vorschau und hält einen lokalen Abschlussmarker. | Zwei Altformate, Wiederholung, Abbruch, Teilerfolg und Neustarttests. |
| FR-015, FR-016, FR-019, FR-020 | Vor Schreiben wird der aktuelle Bestand geladen und verglichen. Vorgänge haben bestätigten/offenen/unklaren Status; unklare Antworten werden rückgelesen. | Fake-Transport-Szenarien für Konflikt, Timeout, zweiten Schreibfehler und Rücklesen. |
| FR-017, BEST-003, FR-023 | Verbindungsdaten werden nur beim Bedarf beziehungsweise beim Öffnen der Verwaltung geladen; erfolgreicher Setup-Abschluss leert weiterhin den Stellwerksdaten-Cache. | Main-/Setup-Regression und Laufzeittests. |
| BEST-006 | `MariaConnectionEditForm` behält Arbeitskopie, maskiertes Passwort, Testen und Abbruchverhalten; der Speicherschnittpunkt bleibt `ConfigForm`. | Bestehende UI-Tests angepasst und erweitert. |

## Technical Context

**Language/Version**: C++20  
**Primary Dependencies**: Vorhandene Win32-Formulare, nlohmann JSON, Windows WinHTTP, MariaDB C++ Connector  
**Storage**: BigTable `Connections` für Profile; lokaler KVS nur für aktive Profil-ID, lokale Einstellungen und Migrationsmarker  
**Testing**: Eigenständige C++-Testprogramme und CTest; injizierbarer Fake-Transport für zentrale Vorgänge; vorhandene Win32-Automation  
**Target Platform**: Windows-Desktop, x64  
**Project Type**: Bestehende monolithische Win32-Desktopanwendung  
**Performance Goals**: Laden und Speichern kleiner Profilbestände; UI bleibt während Netzanforderungen bedienbar; keine unnötigen Schreibvorgänge  
**Constraints**: Keine Produktivdaten/-schlüssel in Tests; HTTPS mit Zertifikatsprüfung; 15 Sekunden je Anfrage; keine Löschoperation; keine Änderungen außerhalb des expliziten Arbeitsbereichs  
**Scale/Scope**: Typischerweise wenige bis wenige Dutzend Profile; genau eine lokale aktive Auswahl je Installation; eine zentrale gemeinsame Profilquelle

## Constitution Check

*GATE: Muss vor Phase 0 und nach Phase 1 bestehen.*

- **I. Fachliche Quellen**: Bestanden. Relevante Projektquellen und Abweichungen sind in Spezifikation und Tabelle dokumentiert; `.agents/` bleibt unverändert.
- **II. Bestandserhaltung**: Bestanden. `BEST-001` bis `BEST-006` werden verifiziert. Nur die beauftragten Änderungen an Löschung und Persistenz sind vorgesehen.
- **III. Modernes C++20**: Bestanden. Neue Komponenten verwenden C++20, RAII, Rule of Zero soweit möglich, `std::unique_ptr`, `right const`, trailing return types und keine manuellen Ressourcen.
- **IV. Architektur und Verträge**: Bestanden. Setup, verzögertes Laden, zentrale aktive Auflösung, CSV/mrdb und Win32-Meldungen bleiben erhalten; öffentliche Schnittstellen werden nur aus direktem Featurebedarf erweitert.
- **V. Verifikation**: Bestanden. Geplant sind neue isolierte CTest-Ziele, Anpassung vorhandener UI/Connector-Regressionen, vollständiger Anwendungsbuild und getrennte manuelle Testdienst-Abnahme.
- **Werkzeuggrenze**: Dateien unter `../../tools/` werden nur genutzt und nicht geändert. Der projektspezifische WinHTTP-Transport führt URL-Kodierung und secretsichere Fehlerabbildung ohne externe Pfadabhängigkeit durch.

**Gate vor Phase 0**: PASS

## Project Structure

### Documentation (this feature)

```text
specs/012-mariadb-bigtable/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── bigtable-connections.md
├── checklists/
│   └── requirements.md
└── tasks.md                    # erst durch /speckit-tasks
```

### Source Code (repository root)

```text
CPP/estw/estw3/
├── configsettings.h/.cpp       # lokale v2-Konfiguration, Migrations- und Profilvalidierung
├── connectionrepository.h/.cpp # fachliche zentrale Auflösung, Diff, Konflikt- und Vorgangsstatus
├── bigtableconnectionclient.h/.cpp
│                              # Endpoint/Umgebungswerte, Formularvertrag, Antwortprüfung, secretsichere Fehler
├── configform.h/.cpp           # Laden beim Verwalten, Commit- und Migrationsintegration
├── mariaconnectionforms.h/.cpp # ausschließlich Neu/Bearbeiten, asynchrone Arbeit sichtbar
├── main.cpp                    # Repository/Config-Zusammenführung, lokaler Speichercallback
├── structs.h                   # lokale Auswahl vs. zentraler Laufzeitbestand klar getrennt
├── CMakeLists.txt              # HTTP-Komponente, libcurl und neue Tests
└── tests/
    ├── connectionrepository_tests.cpp
    ├── bigtableconnectionclient_tests.cpp
    ├── configsettings_tests.cpp
    ├── configform_tests.cpp
    └── configconnection_tests.cpp
```

**Structure Decision**: Das vorhandene Einzelprojekt wird beibehalten. Fachlogik, BigTable-Transport und Win32-Bedienung werden getrennt, damit Vertrags- und Wiederanlauftests ohne produktiven Dienst oder UI-Nachrichtenpumpe ausführbar sind. Keine neue Bibliothek und kein neuer ausführbarer Verbindungsmanager werden eingeführt.

## Phase 0 Ergebnis

Alle Entwurfsfragen wurden in [research.md](./research.md) als Entscheidungen festgehalten. Es verbleiben keine `NEEDS CLARIFICATION`.

## Phase 1 Ergebnis

- [Datenmodell](./data-model.md) beschreibt persistente lokale Daten, zentrale Profildokumente und Laufzeitzustände.
- [BigTable-Verbindungsvertrag](./contracts/bigtable-connections.md) definiert Lade-/Schreibvorgänge, Antwortprüfung und die ausdrückliche Löschgrenze.
- [Prüfanleitung](./quickstart.md) beschreibt isolierte, ausführbare End-to-End-Prüfungen und die manuell verbleibende Abnahme.

## Constitution Check nach Entwurf

- Fachliche Quellen und `BEST-*`-Regeln sind auf Entwurfsentscheidungen und Prüfungen zurückverfolgt.
- Die Trennung von lokalem Zustand, zentralem Bestand und temporärer Arbeitskopie vermeidet lokale Geheimnisduplikate.
- Keine Änderungen an gemeinsamen Werkzeugen oder externen Konsumenten sind erforderlich.
- Transport, Konfliktfälle und Migration sind mit injizierbaren Schnittstellen automatisierbar.
- Der Plan erzeugt keine Löschoperation und keinen Fallback auf lokale Zugangsdaten.

**Gate nach Phase 1**: PASS

## Complexity Tracking

Keine Constitution-Verletzung erforderlich.
