# Datenmodell: K10/M112 – Belegungszustand

**Datum**: 2026-12-14 | [Spezifikation](spec.md) | [Entscheidungen](research.md)

## Element und gemeinsame Belegung

| Attribut | Typ / Bedeutung | Invariante |
| --- | --- | --- |
| `Element.id` (Element-ID) | Bestehendes `int`, ungleich null | Identifiziert ein tatsächlich vorhandenes Element der aktiven Simulation; Typ unabhängig. |
| `Element.typ` (Elementtyp) | Bestehende `ElementTypId` | Gleis, Weiche, Signal, Blindziel oder Auflöseelement; keine neue Klasse für Katalogtyp Test. |
| `Element.besetzt` | Bestehendes `bool` in `EstwElement` | Einziger gemeinsam ausgewerteter Elementzustand; `false` = frei, `true` = besetzt. |
| `EstwElementInitData.onBesetztChanged` | Optionales `std::function<void(bool)>` in `EstwElementInitData` | Nach Übernahme genau einmal je tatsächlicher Änderung aufrufen; ohne Callback unveränderte Modellfunktion. |

Die qualifizierten Feldnamen sind die kanonischen Verweisnamen für die Aufgabenliste.
`Element` bezeichnet hier das simulierte Element, keine neuen Stammdatenfelder.

Alle fünf Laufzeittypen erben die gemeinsame Belegung. Keine neuen Attribute in `structs.h`, Projektierungsdaten, CSV, MariaDB oder mrdb. Signalhälften und einzelne Gleismelder sind nicht separat adressierbar; bestehende Strang-/Melderstruktur bleibt erhalten (FR-002/003, BEST-003/005).

## Zustandsübergänge

| Vorher | Anforderung / Ursache | Nachher | M112-Änderungsmeldung |
| --- | --- | --- | --- |
| frei | K10/1, interner Setter oder lokale Besetztbedienung | besetzt | Genau einmal `value=1`. |
| besetzt | K10/0, interne/lokale Freimeldung oder Reset | frei | Genau einmal `value=0`. |
| frei | K10/0, interne Freimeldung oder Reset | frei | Keine. |
| besetzt | K10/1 oder interne Besetztmeldung | besetzt | Keine. |
| beliebig | Formal ungültiges oder retained Kommando | unverändert | Keine. |
| beliebig | Gültiges K10 mit unbekanntem Ziel | unverändert | Keine; M999/1 mit `command_action=10`. |

`setBesetzt` übernimmt zuerst den Istzustand und löst dann den optionalen Callback aus. Basisreset benutzt denselben Vergleichspfad; abgeleitete Reset-Ketten dürfen keine zweite Belegungsbenachrichtigung erzeugen. Konstruktion eines freien Elements ist kein Zustandsübergang und erzeugt keine initiale M112 (FR-004/005).

## K10-Kommando und Übergabe

Bestehende Entität `mqttdetail::ElementCommand` erhält keine neuen Felder:

| Feld | Inhalt / Prüfung |
| --- | --- |
| `ElementCommand.id` | Ganzzahl ungleich null; identisch zum kanonischen dezimalen Topicsegment. Bestehender Wertebereich bleibt erhalten. |
| `ElementCommand.action` | Intern `ElementCommandAction::Besetzt`; auf dem Draht ausdrücklich `10`, keine Enum-Ordnungszahl. |
| `ElementCommand.value` | Im allgemeinen Typ optional, für K10 zwingend genau Ganzzahl `0` oder `1`. |
| `ElementCommand.generation` | Bestehende interne Sitzungs-/Resetgeneration; nicht Teil der JSON-Nutzlast. |

Netzwerkthread: Format/Topic/QoS/Retain prüfen, Eingang-DUP behandeln, Ziel gegen `allElementIds` prüfen und einen Wertdatensatz in die begrenzte Queue aufnehmen. Er erhält keine Elementzeiger. Unbekannte ID folgt dem bestehenden M999-Pfad.

Simulationsthread: Nach Modus-/Pausen-/Generationsprüfung Element über `getEstwElementById` suchen, mit dem gemeinsamen `applyBesetztCommand` defensiv prüfen und setzen. Die boolesche Rückgabe bezeichnet gültige Anwendung, auch bei bereits erreichtem Zustand. Fehlender Wert wird vor Aufruf abgewiesen. Danach laufen vorhandene Modell-/Anzeigeabläufe weiter; der Helfer setzt keine Fahrstraßen- oder Signalzustände direkt.

## M112-Meldung und gespeicherter Zustand

`mqttdetail::Telegram` bleibt unverändert: `id`, `action=112`, erforderliches `value=0/1`. Der Callback übergibt ausschließlich kopierte ID/Werte beziehungsweise serialisierte Strings an `MqttBroker::publish`. Das Modell speichert keinen separaten MQTT-Zustand.

| Kanonisches Feld | Inhalt / Prüfung |
| --- | --- |
| `Telegram.id` | ID des tatsächlich geänderten Elements; identisch zum Meldungstopic. |
| `Telegram.action` | Für diese Meldung die feste Action M112. |
| `Telegram.value` | Für diese Meldung erforderlich; kodiert die tatsächliche Belegung als Ganzzahl frei/besetzt. |

Die bestehende FIFO-Ausgangsqueue erhält jeden erfolgreich aufgenommenen Übergang in Reihenfolge; frei → besetzt → frei ergibt zwei Einträge. Der Broker aktualisiert beim Drain den Retain-Wert pro Topic. Neuer Abonnent erhält ausschließlich den letzten bereits veröffentlichten Wert. Ohne vorherige Änderung existiert für dieses Element noch kein M112-Retainwert. Es gibt keine periodische M112-Wiederholung und keine Zusammenfassung mehrerer Übergänge zu einem letzten Wert vor ihrer Live-Ausgabe.

## Lebensdauer und Fehlergrenzen

| Grenze | Verhalten |
| --- | --- |
| Modell-Reset innerhalb derselben Simulation | Kommandogeneration zuerst invalidieren; danach tatsächliches Freisetzen melden. Retain bleibt in derselben Sitzung bestehen und wird durch die Freimeldung aktualisiert. |
| Bereits eingereihte Zustandsmeldung vor Reset | Darf vor der durch Reset erzeugten Freimeldung ausgeliefert werden; bestehende FIFO bleibt erhalten. |
| Simulationsende / Brokerzerstörung | Empfang stoppen; Elementobjekte, wartende Daten, Retain und Clientzustände nicht in eine neue Sitzung übernehmen. |
| Volle Ausgangsqueue oder Publish-Ausnahme | Keine Zustandsrücknahme; bestehenden Diagnosepfad verwenden. Kein unbeschränkter Retry-Puffer und kein Einreihen aus einem neuen Thread. |
| QoS-1-DUP einer Ausgangsmeldung | Bestehende Wiederholung mit gleicher Paket-ID/DUP bis ACK; keine neue fachliche Zustandsänderung. |

„Genau eine Meldung“ bezeichnet die Erzeugung einer fachlichen Änderungsausgabe bei verfügbarem Aufnahmeweg, keine unbedingte Zustellgarantie bei voller Queue, beendetem Broker oder getrenntem Client. Der Fehlerfall aus FR-010 hat Vorrang vor einer unbegrenzten Pufferung. Bestehende Grenzen: 4096 Kommandos, 4096 Anwendungsausgaben, höchstens 64 Kommandos je Tick; weitere Grenzen siehe [MQTT](../../.agents/MQTT.md#grenzen-und-prüfung).


**Umsetzungsstand 2026-12-14**: Die beschriebenen Felder und Übergänge sind umgesetzt; gemeinsame Basis, Reset-Ketten, FIFO/Retain und Fehlergrenzen sind automatisiert geprüft. Siehe [Prüfstand](quickstart.md#abschließender-prüfstand-2026-12-14); externe/UI-Abnahme offen.
