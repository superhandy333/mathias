# Research: Fahrwegvorschau

Stand 2026-12-20; Entwurfsrecherche, keine implementierte oder vermessene Funktion.
Die detaillierten Codebefunde stehen im gemäß Projektvorgabe unter `.agents`
abgelegten [technischen Entwurfsbericht](../../.agents/FAHRWEGVORSCHAU_ENTWURF.md).
Maßgeblich bleiben [spec.md](spec.md) und die dort verlinkten Originalquellen.

| Entscheidung | Begründung | Verworfene Alternative |
| --- | --- | --- |
| R1: Eigener Vorschaucontroller mit expliziten Endpaarungen. | Erhält Betriebszustände und setzt die geklärte Nachbarvorgabe um. | Beanspruchungsflags oder automatische Nachbarsuche. |
| R2: Statische Achsen als double-Werte, pro Element effektiv transformiert. | Unsichtbarer Weichenast und schräge Linien bleiben darstellbar. | Sichtbare CadLines als einzige Geometriequelle. |
| R3: Zugeordnete Achsen zuerst zu Pfaden verketten, dann Offsetkonturen bilden. | Beide Konturen sind auch an Zellgrenzen und Richtungswechseln verbunden. | Jeder Ast separat mit Endkappen. |
| R4: Pixelbasierte dünne Breite und Mindestspalt, Rückrechnung durch Zoom. | Bei Zoom 0,1 darf die Kontur nicht in der Gleislinie verschwinden. | Feste ganzzahlige CAD-Breite. |
| R5: Projektinterner Renderer über vorhandenen Zeichen-Callback; CAD-Vordergrund separat genau einmal zeichnen. | Callback liegt nach zero; externe Bibliothek darf nicht geändert werden. | Neuer CadNode-Subclass (final), Änderung der tools-Bibliothek, ungefiltertes spätes Overlay. |
| R6: Callback hält nur weak_ptr auf Szenenkontext; Redraw über bestehendes zero-Event. | setGraphicPaint addiert Listener ohne Entfernen; sauberer Lebenszyklus nötig. | Callback mehrfach registrieren oder leeren Callback zum vermeintlichen Abmelden setzen. |
| R7: SVG-Export führt bisherige Ebenen explizit zusammen. | Getrennter Szenenbesitz darf bestehenden Export nicht verkürzen. | Nur zero exportieren und dadurch Elemente verlieren. |
| R8: Produktionskomponenten werden von automatisierten Tests und einer Galerie mit expliziten Eingaben aufgerufen. | Ende-zu-Ende-Nachweis ohne beauftragten neuen UI-/MQTT-Auslöser. | Test-only-Zeichenalgorithmus oder unaufgeforderter Produktionsmenüpunkt. |

## Aufgelöste technische Fragen

Alle technischen Fragen des Plans sind entschieden. Kein ungeklärter fachlicher
Marker verbleibt. Konkrete Aufteilung der Implementierungsaufgaben ist Phase 2.
Farbe bleibt absichtlich ein austauschbarer technischer Parameter; die spätere
fachliche Farbentscheidung ist keine Blockade der Geometrieplanung.

## Rechercheverfahren

Lokale Quellen- und Codeprüfung sowie delegierte lesende Untersuchung von
CadForm/CadNode, Callback-Reihenfolge, Event-Weiterleitung und Export. Keine
Bibliotheksaktualisierung und keine externe Best-Practice-Annahme erforderlich.
Keine Builds oder Funktionstests im Planungsauftrag ausgeführt.
