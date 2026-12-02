# n8n-Workflows · Automation Modul

Alle Beispiel-Workflows aus dem Automation-Modul der KI-Manager-Ausbildung, sortiert nach Kurstag. Jede Datei ist ein vollständiger n8n-Workflow zum Importieren.

## So importierst du einen Workflow

1. Öffne die gewünschte `.json`-Datei hier auf GitHub und lade sie herunter (Button **Download raw file** oben rechts in der Dateiansicht).
2. In n8n einen neuen, leeren Workflow anlegen.
3. Menü oben rechts (**⋮**) → **Import from File…** → die heruntergeladene Datei wählen.
4. Speichern. Fertig.

Schneller geht es ohne Download:

1. Die `.json`-Datei auf GitHub öffnen und oben rechts in der Dateiansicht auf das Kopier-Symbol neben **Raw** klicken (**Copy raw file**).
2. In n8n einen leeren Workflow öffnen und einmal in die Arbeitsfläche klicken.
3. Mit `Cmd+V` (Mac) bzw. `Strg+V` (Windows) einfügen.
4. Danach in den betroffenen Nodes die Credentials auswählen und speichern.

**Import from URL** gibt es nicht mehr: Laut [n8n-Doku](https://docs.n8n.io/workflows/export-import/) wurde die Option mit n8n 3.0 entfernt.

## Was ist drin?

| Ordner | Inhalt |
| --- | --- |
| Tag 01 | Mini-Übung: dein erster Workflow (Manual Trigger + Edit Fields) |
| [Tag 02](Tag%2002/README.md) | Die 5 „Nodes in Aktion“-Beispiele, aktuelle Logik-Demos (IF, Switch, Merge, Aggregate; Split Out als Zusatzmaterial), Webhook, HTTP, SMTP, Tagesgruß-Mail, JSON-Body und Nachmittagsübung |
| Tag 03 | Demo NASA-API ohne und mit Schlüssel, NASA-APOD-Übung (eigener Schlüssel als Query-Auth-Credential), Extra: Wetterbericht als HTML-Seite (Open-Meteo, ohne Key); ältere Beispiele, nicht mehr auf den Folien: API-Keys-Demo mit OpenWeather (3 Varianten), Datenquellen (OpenWeather, RSS, Google Sheets) |
| Tag 04 | Erster Chat mit der AI-Agent-Node (Chat Trigger, AI Agent, OpenAI Chat Model), E-Mail-Klassifizierung mit KI (Basis + Ausbau mit Switch-Routing) |
| Tag 05 | Zielbild der Claude-in-Chrome-Demo, Recherche-Agent (AI Agent Node + Tools) |
| Tag 06 | Multi-Agent-Content-Team (19 Nodes, Korrektur-Schleife + Human-in-the-Loop), Feedback-Formular |
| Tag 07 | Memory-Demos: Kurzzeit (Session) vs. Langzeit (persistente Data Table) |
| Tag 09 | Live-Demo: QS-Agent mit Werkzeug „SOP holen“, Prüfer und Freigabe per Send and Wait (Übungs-API, Pharma-Meldung 05) |
| [Praxistag 01](Praxistag%2001/README.md) | Musterlösung: sechs Anfragen, doppelte IDs entfernen, nach Thema verteilen und Ergebnisse prüfen |
| [Praxistag 02](Praxistag%2002/README.md) | Musterlösung: Reisekosten-Agent im Chat, holt Wechselkurse per HTTP Request (URL vom Modell) und rechnet mit dem Calculator |
| [Praxistag 03](Praxistag%2003/README.md) | Musterlösung: Ein Agent schreibt Kundenantworten, ein zweiter prüft sie gegen ein Faktenblatt (Structured Output Parser), IF verteilt auf versandbereit oder Mensch prüft |

## Hinweise

- **Credentials:** Die Workflows referenzieren die Zugänge des Kurs-Servers (z. B. „KIMA OpenAi account", „SerpAPI"). In einer eigenen n8n-Instanz musst du nach dem Import eigene Credentials anlegen und in den betroffenen Nodes auswählen. Die Dateien enthalten **keine** API-Keys oder Passwörter.
- **Send-Email-Nodes:** Wähle nach dem Import dein eigenes SMTP-Credential sowie einen erlaubten Absender und dein eigenes Testpostfach. Die aktuellen Tag-2-Mailübungen enthalten keine Credential-Referenz; ältere Beispiele können noch auf einen Kurs-Zugang verweisen.
- Die NASA-Demo und die NASA-Übung brauchen einen eigenen kostenlosen Schlüssel von [api.nasa.gov](https://api.nasa.gov) (Vorname, Nachname, E-Mail), hinterlegt als Query-Auth-Credential mit dem Namen `api_key`. Der öffentliche `DEMO_KEY` reicht im Kurs nicht: Er gilt je IP-Adresse, und alle Aufrufe kommen vom Kurs-Server.
- Die KI-Workflows (Tag 4–7) sind auf `gpt-6-luna` eingestellt; jedes andere Chat-Modell funktioniert genauso.
- **Platzhalter:** `deine@mail.de` (Mail-Empfänger), `DEIN_OPENWEATHER_KEY` (API-Keys-Demo Tag 3) und `DEINE_GOOGLE_SHEET_ID` (Sheets-Workflows Tag 2) ersetzt du nach dem Import durch eigene Werte. Einen kostenlosen OpenWeather-Key gibt es auf [openweathermap.org](https://openweathermap.org/api).
- Der Langzeit-Memory-Workflow (Tag 7) referenziert eine n8n **Data Table** namens `kundennotizen` — lege sie in deiner Instanz an (Spalten `kunde`, `notiz`) und wähle sie in den beiden Data-Table-Tools neu aus.
