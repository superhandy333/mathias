# MQTT-Ausgabe an SignalPanel

Beim Öffnen einer Simulation startet estw3 einen eingebetteten MQTT-Server auf
TCP-Port `1883`, ohne TLS und Anmeldung. Die Vorgabe ist eine Bindung an alle
lokalen IPv4-Adressen (`0.0.0.0`), einschließlich Loopback. Beim Schließen der
Simulation enden Netzwerkthread und Verbindungen; gespeicherte Zustände werden
verworfen. Edit und FS-Edit starten keinen Server und senden keine Zustände.
Ist der Port bereits belegt, meldet das LupeForm den Fehler; die Simulation läuft
ohne MQTT weiter. Nach Freigabe des Ports die Simulation erneut öffnen.

## Netzwerkbindung und LAN-Betrieb

Im **Setup** wird die MQTT-Bindung unabhängig von der DataSource eingestellt.
Sie gilt rechnerbezogen für alle Projekte und wird mit den übrigen Einstellungen
im vorhandenen Key-Value-Store gespeichert. Änderungen gelten ab dem nächsten
Öffnen einer Simulation.

| Einstellung | Bindung | Verhalten |
| --- | --- | --- |
| Alle IPv4-Adressen (Vorgabe) | `0.0.0.0:1883` | Ethernet, WLAN, Loopback sowie gegebenenfalls VPN- und virtuelle Schnittstellen |
| Nur dieser Rechner | `127.0.0.1:1883` | Ausschließlich lokale IPv4-Clients |
| Bestimmte lokale IPv4-Adresse | Ausgewählte Adresse, Port `1883` | Nur diese Adresse; andere Adressen desselben Adapters sind nicht eingeschlossen |

Die Auswahlliste enthält die IPv4-Adressen aktuell aktiver lokaler Adapter.
Sie wird beim Öffnen des Setup-Dialogs neu ermittelt. Eine gespeicherte, inzwischen
fehlende Adresse bleibt sichtbar und wird beim Speichern abgewiesen. Wird sie
erst später ungültig, startet der Broker nicht; die Simulation meldet den Fehler
und läuft ohne MQTT weiter. Es erfolgt kein Ausweichen auf alle Adressen.
Nach DHCP-Adresswechseln muss eine gezielte Adressbindung gegebenenfalls im Setup
angepasst werden. Ungültige oder nicht lesbare gespeicherte Bindungseinstellungen
werden mit Diagnose auf Loopback eingeschränkt.

SignalPanel erhält in seinen Optionen als MQTT-Serveradresse die tatsächliche
LAN-IPv4-Adresse des estw3-Rechners (z. B. `192.168.1.20`) oder einen zu dessen
IPv4-Adresse auflösbaren Hostnamen. `0.0.0.0` ist keine Client-Zieladresse.
`localhost` funktioniert nur, wenn Panel und estw3 auf demselben Rechner laufen
und der Broker Loopback einschließt. Bei gezielter Bindung an eine LAN-Adresse
muss auch ein lokales Panel diese Adresse verwenden. Port `1883`, TLS deaktiviert
und keine Zugangsdaten bleiben unverändert.

Eine Wildcard-Bindung begrenzt Gegenstellen nicht auf das gewünschte LAN.
Für den Anlagenbetrieb sollte eine eingehende Windows-Firewallregel auf die
estw3-Programmdatei, TCP-Port `1883`, das private Netzwerkprofil und das konkrete
Anlagensubnetz oder einzelne Panel-IP-Adressen begrenzt werden. Vorhandene breitere
Freigaben müssen dabei ebenfalls geprüft werden. estw3 verändert die Firewall
nicht automatisch. Bei mehreren getrennten Netzen bietet die gezielte Bindung
eine zusätzliche Einschränkung; sie ersetzt keine Prüfung der Gegenstellen.

Der Listener unterstützt IPv4. IPv6 und Dual Stack sind nicht implementiert.
Die exklusive Portbelegung (`SO_EXCLUSIVEADDRUSE`) bleibt erhalten. Bei Bindung
an alle IPv4-Adressen kann kein weiterer Broker denselben IPv4-Port auf einer
anderen lokalen Adresse übernehmen.

Die MQTT-Einstellungen werden zusammen mit dem übrigen Setup im KVS-Gesamtsatz
`estw3_config_v1` gespeichert (`mqttMode`, `mqttAddress`), siehe
[MariaDB-Verbindungen](MARIADB_VERBINDUNGEN.md#speicherung-und-migration).
Die bisherigen Schlüssel `estw3_mqtt_listen_mode` (`all`, `loopback`, `address`)
und `estw3_mqtt_local_address` werden bei der Migration übernommen.
Fehlt die Einstellung in einer Altinstallation, gilt `all`. Die vorhandene
einparametrige C++-Brokerkonstruktion bleibt für bestehende Aufrufer auf Loopback;
die Anwendung übergibt die konfigurierte Bindeadresse ausdrücklich.

## Telegrammvertrag

Für das Verschicken von Telegrammen ist
[telegramme.md](telegramme.md#datenaustauschformat) maßgeblich. Das dort definierte
Format mit `id`, `action` und optionalem `value` ersetzt die bisherige Nutzlast
mit `element_id`, `hsv` und `vsv`; HSV und VSV werden über Action `20` und `21`
einzeln übertragen. Die folgende Tabelle beschreibt den bisherigen Vertrag
als Referenz für die Umstellung. Die alte Nutzlast und die gemeinsame
Übertragung des Wertepaars sind keine aktuellen Sollvorgaben mehr.
Die Netzwerk- und Betriebsregeln dieses Dokuments gelten weiterhin, soweit sie
nicht ausdrücklich durch die neue Versandvorgabe ersetzt werden.

Die neue Topicstruktur lautet `estw3/signale/<id>/<action>` gemäß
[telegramme.md: Topics und gespeicherte Signalzustände](telegramme.md#topics-und-gespeicherte-signalzustände).
HSV und VSV bleiben auf ihren Action-Topics `20` und `21` unabhängig mit Retain
gespeichert. Der Filter für alle Signalzustände lautet `estw3/signale/+/+`.
Das bisherige gemeinsame Signal-Topic wird ebenfalls abgelöst.

Der Quellcode ist auf den neuen Vertrag umgestellt; Build und Laufzeitabnahme
stehen zum 2026-12-06 noch aus. Die Anfangsausgabe enthält beide Werte, danach
erzeugt nur ein tatsächlich geänderter Wert eine eigene Änderungsausgabe.
Zusammengehörige Änderungen werden vollständig in die bestehende Queue
aufgenommen oder bei fehlender Kapazität vollständig abgewiesen. Dies ist
keine Zusicherung einer atomaren MQTT-Zustellung des Wertepaars.

Der bisherige Vertrag entspricht `D:/csharp/ESTW/SignalPanel/.agents/mqtt.md` und
`.agents/allgemein.md` im selben SignalPanel-Projekt:

| Eigenschaft | Wert |
| --- | --- |
| Protokoll | MQTT 3.1.1, Clean Session |
| Topic | `estw3/signale/<element_id>` |
| Beispiel | `estw3/signale/123` |
| UTF-8-Nutzlast | `{"element_id":123,"hsv":6,"vsv":10}` |
| Zustandswerte | Element-ID, tatsächliche HSV und VSV als JSON-Ganzzahlen |
| Versand | Anfangszustand und jede tatsächliche HSV-/VSV-Änderung |
| Wiederholung | Alle fünf Sekunden, auch ohne Änderung |
| Zustellung | QoS 1 bei QoS-1-Abonnement, Retain pro Element |

Ein lokales SignalPanel kann bei Bindung an alle Adressen oder Loopback seine
mitgelieferte Konfiguration mit `mqttEnabled: true`,
`mqtt.host: localhost`, `mqtt.port: 1883`, `mqtt.useTls: false` und
`mqtt.signalTopicFilter: estw3/signale/+/+` verwenden. Der Demo-Broker muss beendet
sein. Panelprojektierung und estw3 müssen dieselben Element-IDs verwenden.

`Signal` meldet Änderungen über einen optionalen Callback in `SignalInitData`.
Die bestehenden Signalprüfungen bleiben maßgeblich. Wiederholtes Setzen gleicher
Werte und abgewiesene Anforderungen ohne Istzustandsänderung erzeugen keine
Änderungsnachricht. Gemeinsame Rücknahmen von HSV/VSV in Halt und Reset melden
im bisherigen Format das vollständige Wertepaar einmal. Im neuen Format müssen
beide tatsächlichen Werte über ihre jeweiligen Actions übermittelt werden.
Der UI-Thread stellt nur Telegramme in eine
geschützte Queue; Socket-I/O, Bestätigungen und Wiederholungen laufen im
Netzwerkthread. Dieser liest keine Simulationsobjekte.

Der Server dient als Zustandsquelle für lesende Panels. Er unterstützt CONNECT,
SUBSCRIBE/UNSUBSCRIBE einschließlich `+` und `#`, QoS 0/1, PUBACK, PINGREQ und
DISCONNECT. Nicht bestätigte QoS-1-Ausgaben werden nach fünf Sekunden mit gleicher
Paket-ID und DUP wiederholt. Neu abonnierte Topics liefern ihren letzten
gespeicherten Zustand mit RETAIN; laufende Zustellungen haben RETAIN=0.
QoS-2-Abonnements werden auf QoS 1 heruntergestuft. Fremde PUBLISH-Nachrichten,
Will, Anmeldung, persistente Sessions und MQTT 5 sind nicht implementiert;
entsprechende Verbindungen/Anforderungen werden abgelehnt. Der Server benötigt
keine zusätzliche Laufzeitbibliothek; er nutzt Winsock und die Windows-IP-Helper-API.

## Vorbereitung des späteren Telegrammempfangs

Der Auftrag [Elementmarkierungen per MQTT](../specs/003-element-markierungen/spec.md)
spezifiziert K1 als eingehendes Kommando und M100 als ausgehende Meldung. Durch
[Fahrstraßenauswahlmarkierung](../specs/013-fahrstrassenauswahl-markierung/spec.md)
gelten beide künftig ausschließlich für dieselbe Fahrstraßenauswahl, die auch
lokal im Simulationsmodus bedient wird. Zulässig bleiben nur Signale und
Blindziele. Die vollständige PUBLISH-Ablehnung ist dafür gezielt erweitert:
K1 wird empfangen, M100 nur gesendet.

**Beschlossene Ausnahme für Action 1:** Alle bisher anonym verbundenen Clients
dürfen gültige Markierungskommandos auf `estw3/elemente/<id>/1` senden, ohne
Anmeldung oder zusätzliche Clientfreigabe. Ausschließlich für diesen Empfangsfall
entfällt die nachfolgende Forderung nach Authentifizierung und gesonderter
Sendeberechtigung. Sie bleibt für weitere zukünftige Empfangsaktionen bestehen.
Typ-/Größen-/Projektprüfung, begrenzte Übergabe an die Simulation und Behandlung
von Duplikaten gelten weiterhin. Andere eingehende Actions und retained
Kommandos werden nicht ausgeführt.

K1 und die lokale Fahrstraßenauswahl verändern denselben Zustand. M100 meldet
ausschließlich dessen tatsächlichen Wert als `0` oder `1` auf
`estw3/elemente/<id>/100`; eine Negation ist nicht vorgesehen. Allgemeine
Elementmarkierungen aus Edit-/Fahrstraßen-Edit bleiben davon unabhängig.
Ausgewählte Signale und Blindziele werden mit einem eigenständigen
Rechteckrahmen dargestellt; dessen Farbe ist vorläufig Magenta.

Ein K1 für eine vorhandene ID eines unzulässigen Elementtyps wird nicht als
Verbindungsfehler behandelt. Es erhält M999 mit `value=2` und
`command_action=1`; unbekannte IDs behalten M999 `value=1`. In beiden Fällen
bleiben alle Element- und Markierungszustände unverändert.

Andere eingehende Actions und fremde PUBLISH-Nachrichten werden weiterhin
abgewiesen. Die Bindung ist in `MqttSettings` von der Broker-Protokollverarbeitung
getrennt.

Für K1 sind folgende Punkte umgesetzt; die oben ausdrücklich beschlossene
Berechtigungsausnahme gilt ausschließlich dafür:

- Authentifizierung und Berechtigungen pro Topic und Aktion; lesende Panels von
  sendeberechtigten Clients unterscheiden. Die Bindeadresse ist keine Berechtigung.
- Empfang im Netzwerkthread, Übergabe über eine begrenzte, synchronisierte Queue
  und Verarbeitung im Simulationsthread. Keine direkten Zugriffe des
  Netzwerkthreads auf Simulationsobjekte.
- Feste Topic- und Nutzlastverträge mit Größen-, Typ-, Werte- und Projektprüfung;
  Bedienbefehle durch die vorhandenen fachlichen Zulässigkeitsprüfungen führen.
- Behandlung doppelter und veralteter Telegramme, insbesondere bei QoS 1 und nach
  Wiederverbindung. Retained Bedienbefehle dürfen nicht unbesehen ausgeführt werden.
- Rückmeldungen über Annahme oder Ablehnung und definierte Behandlung einer vollen
  Empfangsqueue; Zugangsschutz und gegebenenfalls TLS passend zum Einsatznetz.

Topics, Parameter und die Ausnahme für anonyme Clients sind im Feature
festgelegt. Die übrigen zukünftigen Empfangstopics, Befehle, Berechtigungen und
Fristen benötigen einen gesonderten Auftrag. Abgesehen von K1 bleibt der
aktuelle Broker auf lesende Clients in einem entsprechend begrenzten Netz
ausgelegt.

## Grenzen und Prüfung

Es gelten Grenzen von 63 Clients (bei üblichem Winsock-`FD_SETSIZE=64`), 128
Filtern und 1024 unbestätigten Nachrichten pro Client, 1 MiB pro Ein-/Ausgabepuffer
und 4096 ausstehenden Anwendungstelegrammen. Zu langsame oder fehlerhafte Clients
werden getrennt; nach Wiederverbindung sind die letzten Zustände erneut abrufbar.

Die CTest-Regression `mqtt` (`estw_mqtt_tests`) verwendet einen temporären lokalen
Port. Sie prüft Signaländerungspfade, JSON, fragmentierten CONNECT, Topicfilter,
Retain mehrerer Elemente, QoS-1-IDs und DUP, PUBACK, Keepalive, Unsubscribe,
periodische Aktualisierung, Portkonflikte und Wiederstart. Build und Testlauf werden gemäß Projektvorgabe nach einer Implementierung durch den Agenten ausgeführt und dokumentiert:

```powershell
ctest --test-dir build -R '^mqtt$' --output-on-failure
```

Ergänzt sind Vertragsfälle für optionale und numerische Parameter, getrennte
Action-Topics mit Einzeländerungen und vier Retain-Werten für zwei Signale,
selektive Abonnements und QoS 0 sowie deterministische Prüfungen der Queuegrenze
und der Rücknahme nach fehlgeschlagener Paaraufnahme. Die Tests verwenden
denselben internen Aufnahmehelfer wie der Broker; ein laufender Worker ist
für die Queue-Grenzfälle nicht erforderlich. Diese Ergänzungen sind noch nicht
ausgeführt.

Zusätzliche Regressionen prüfen die Bindungsarten, ungültige Adressen und den
gleichzeitigen Empfang über zwei lokale Loopback-Adressen bei Wildcard-Bindung.
Die gezielte Bindung darf die andere Loopback-Adresse nicht annehmen. Diese
Prüfung benötigt kein LAN und ersetzt keinen Test von einem zweiten Rechner.

Manuelle Abnahme nach dem Build:

1. Im Setup alle drei Bindungsarten speichern und nach erneutem Öffnen prüfen.
2. Bei „Alle IPv4-Adressen“ lokale und entfernte Panels gleichzeitig verbinden;
   Retain, Änderungen und Wiederholung beobachten. Bei Ethernet und WLAN beide
   tatsächlich erreichbaren Serveradressen prüfen.
3. Bei „Nur dieser Rechner“ muss der lokale Zugriff funktionieren und der
   LAN-Zugriff scheitern. Bei gezielter LAN-Adresse diese erfolgreich und andere
   lokale Adressen einschließlich `127.0.0.1` erfolglos prüfen.
4. Bei gezielter Adresse den Adapter deaktivieren oder die Adresse ändern und die
   Simulation neu öffnen: klare Fehlermeldung, kein Wildcard-Listener. Danach die
   Einstellung korrigieren und erneut öffnen.
5. Portkonflikt, Schließen/Wiederöffnen der Simulation und Wiederverbindung der
   Panels prüfen. Zugriffe außerhalb des freigegebenen Netzes müssen an der
   Firewall scheitern.

Protokollreferenz: [MQTT 3.1.1 (OASIS)](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html).
