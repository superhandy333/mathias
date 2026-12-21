# Specification Quality Checklist: Alternative Fahrstraße im Simulationsmodus auswählen

**Purpose**: Vollständigkeit und Qualität der Spezifikation vor der Planung prüfen.
**Created**: 2026-12-21
**Feature**: [spec.md](../spec.md)

## Content Quality

- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

## Requirement Completeness

- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous
- [x] Success criteria are measurable
- [x] Success criteria are technology-agnostic (no implementation details)
- [x] All acceptance scenarios are defined
- [x] Edge cases are identified
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

## Feature Readiness

- [x] All functional requirements have clear acceptance criteria
- [x] User scenarios cover primary flows
- [x] Feature meets measurable outcomes defined in Success Criteria
- [x] No implementation details leak into specification

## Notes

- Validierung am 2026-12-21: alle 16 Kriterien erfüllt, keine offenen fachlichen Entscheidungen.
- Quellenstatus und BEST-001 bis BEST-007 unterscheiden Bestandsvorgaben, ältere Aussagen und statisch untersuchten Code. Quelltextbefunde beschreiben die Abweichung, schreiben aber keine Implementierungstechnik vor.
- Menübezeichnung, Häkchen und Standardzusatz folgen dem bestehenden Vertrag von Feature 019. Projektspezifisch eindeutige Bezeichnungen sind durch die Bestandsvalidierung vorgegeben.
- Farben sind durch Feature 019 FR-015 festgelegt: Grün für Zug, Blau für Rangier. Das Offenlassen in Feature 018 ist dadurch fachlich ergänzt; keine Farbwerte erfunden.
- FR-001–FR-004 und FR-013: US1 sowie US4 Szenarien 1/5; Menüort, Vollständigkeit, Vorwahl und beide SB-Sichtstellungen.
- FR-005/FR-006: US2; neue Wege, gemeinsame Abschnitte, wechselnde Weichensollstellung und beide Typwechsel.
- FR-007/FR-008: US1 Szenarien 2/3, US2 Szenario 5, US3 Szenarien 1–3; Erhalt der Alternative einschließlich Menüende und Verarbeiten sowie mehrfachem Wechsel.
- FR-009: US2 Szenario 5 und US3 Szenario 4; keine Zulassung oder Betriebsänderung durch Vorschau.
- FR-010/FR-011: US3 Szenario 5 und US4 Szenarien 2–4; Rücksetzen nach positiver/negativer Verarbeitung, Abwahl und Lebenszykluswechsel.
- FR-012: US1 Szenario 2 und US4 Szenarien 1/4/5; unveränderte Standarddaten und Einzeltreffer-/Fehlerfälle.
- SC-001 bis SC-007 sind als vollständig überprüfbare Mengen-, Identitäts- und Zustandskriterien formuliert. Es wurde kein unbegründetes Zeitlimit ergänzt.
- Die bestehende Codeabweichung beim erneuten Vorauswählen wird ausdrücklich dokumentiert. Vorhandene Teilimplementierungen werden nicht pauschal als neue Implementierungsaufgaben ausgegeben.
- Keine Anwendungscodeänderung, kein Build und kein Laufzeittest in diesem Spezifikationsauftrag. Verifikation der späteren Umsetzung bleibt erforderlich.

## Präzisierungen nach Analyse 2026-12-21

- U1 übernommen: Die Fallpriorität im Datenmodell trennt neue Auswahl ohne Treffer (`Empty`) von ungültig gewordener konkreter Wahl desselben Paars (`nullopt`), ausdrücklich auch ohne übrige Kandidaten. T005 und T017 verlangen beide Verlustfälle.
- E1 übernommen: T012 und T029 verlangen zusätzlich zum Betriebswertvergleich einen mit Codefundstellen belegten transitiven Pfadnachweis gegen Vorabzulassung. Prüfschema und Umgang mit nicht auflösbaren Aufrufen stehen in der Prüfanleitung.
- Dies sind Präzisierungen der Entwurfs- und Verifikationsverträge; FR-009/SC-005 und die fachlichen Auswahlregeln bleiben unverändert. Kein Anwendungs- oder Testcode geändert; alle 29 Umsetzungsaufgaben bleiben offen.
