# Vertrag: Gemeinsame BigTable-Verbindungsdaten

## Geltungsbereich

Dieser Vertrag beschreibt die Interaktion von estw3 mit der gemeinsamen Datenbank `Connections`. Er definiert ausschließlich Lesen und Upsert. Eine Löschoperation ist nicht Teil des Vertrags.

## Konfiguration

| Wert | Vorgabe | Quelle |
|------|---------|--------|
| Endpunkt | `https://www.rentsch-online.net/bigtable/bt_action.php` | `ESTW_BIGTABLE_URL`, andernfalls Vorgabe |
| Sicherheitsschlüssel | Kein Vorgabewert | Ausschließlich `ESTW_BIGTABLE_SECURITY_KEY` |
| Zeitlimit | 15 Sekunden je Anfrage | Anwendung |
| Datenbank | `Connections` | Fest |

Der Endpunkt muss HTTPS verwenden. Zertifikate werden geprüft. Fehlender oder leerer Sicherheitsschlüssel verhindert die Anfrage.

## Gemeinsame Formularregeln

- `POST`
- `Content-Type: application/x-www-form-urlencoded`
- Formularwerte in UTF-8 und einzeln URL-codiert
- Felder `sr`, `a`, `db=Connections`
- Keine rohen Anfragen oder Antworten in Protokollen

## Verbindungen laden

| Feld | Wert |
|------|------|
| `a` | `12` |
| `db` | `Connections` |
| `keymask` | `%` |

Erwartete Antwort:

```json
{
  "Action": 12,
  "Error": 0,
  "Content": [
    {
      "Key": "561cb8b4-9f75-4af3-8646-bb013e5eb7df",
      "Value": "{\"schemaVersion\":1,\"id\":\"561cb8b4-9f75-4af3-8646-bb013e5eb7df\",\"name\":\"Demo\",\"host\":\"db.example.invalid\",\"port\":3306,\"database\":\"demo\",\"user\":\"demo\",\"password\":\"NurTestdaten\"}"
    }
  ]
}
```

Ein leeres `Content`-Array ist ein erfolgreicher leerer Bestand.

## Profil anlegen oder aktualisieren

| Feld | Wert |
|------|------|
| `a` | `21` |
| `db` | `Connections` |
| `key` | Profil-GUID |
| `value` | JSON-Text des Profildokuments |
| `timestamp` | `0` |

Beispiel-`value`:

```json
{"schemaVersion":1,"id":"561cb8b4-9f75-4af3-8646-bb013e5eb7df","name":"Demo","host":"db.example.invalid","port":3306,"database":"demo","user":"demo","password":"NurTestdaten"}
```

Eine vorhandene ID wird nur nach bestätigter, konfliktfreier Änderung aktualisiert. Vor dem Upsert wird der aktuelle Bestand geladen.

## Antwortprüfung

Ein Vorgang gilt nur bei allen folgenden Bedingungen als bestätigt:

1. HTTP-Status ist erfolgreich.
2. Antwort ist gültiges JSON.
3. `Action` entspricht der angeforderten Aktion.
4. `Error` ist `0`.
5. Bei Laden ist `Content` ein Array gültiger `Key`/`Value`-Objekte.
6. Bei Laden entspricht jeder `Key` exakt einer gültigen, eindeutigen, nicht-null-GUID und der Dokument-ID.
7. Profildokumente entsprechen Schema, Pflichtfeldern, Portbereich und Namenseindeutigkeit.

## Fehlerabbildung

Benutzeroberfläche und Protokolle verwenden abstrahierte Kategorien:

- zentraler Dienst nicht erreichbar,
- Berechtigung oder Konfiguration ungültig,
- Antwort nicht auswertbar,
- gemeinsamer Bestand beschädigt,
- externer Konflikt,
- Schreibausgang unklar.

Rohantworten, Rohfehler, Formulare, Sicherheitsschlüssel und Passwörter werden nicht ausgegeben.

## Unklare Antworten und Wiederholung

Nach einem Timeout oder Transportfehler nach dem Senden muss derselbe Schlüssel erneut gelesen werden. Ist das Dokument identisch mit dem beabsichtigten Ziel, gilt der Vorgang als bestätigt; andernfalls bleibt er offen oder wird als Konflikt behandelt. Wiederholungen verwenden dieselbe GUID.

## Verbindliche Löschgrenze

- Keine Aktion zum Löschen wird gesendet.
- Kein gesamter Datenbankwert wird zum Entfernen geschrieben.
- Kein fehlendes Profil im Arbeitsbestand erzeugt ein Löschereignis.
- Migration und Konfliktbereinigung dürfen keine vorhandenen Datensätze entfernen.
