# HR-Agent

HR-Agent is a German-language HR automation prototype by [Leon Setkewitz](https://github.com/LeonSet). It combines a React chat interface with the SAP Cloud Application Programming Model (CAP) for SAP BTP. It can check parental leave and part-time requests, extract fields from documents, and simulate submissions to SAP HCM.

## Teilzeit beantragen

Eine Mitarbeiterin möchte ihre Arbeitszeit auf 30 Wochenstunden reduzieren. Fehlt im Antrag der gewünschte Beginn, meldet der HCM-Service, welche Angabe sie nachreichen muss. Bei einer simulierten Einreichung speichert er den Antrag in der lokalen Datenbank. Der Prototyp schreibt keine Daten in ein produktives SAP-HCM-System.

## Lokal ausprobieren

Verwende eine aktuelle Version von Node.js 22 oder 24, npm und die [SAP CDS CLI](https://cap.cloud.sap/docs/tools/cds-cli). Falls `cds` fehlt, kannst du die CLI mit `npm install --global @sap/cds-dk@9` installieren.

Starte im Projektverzeichnis das Backend. Der Startbefehl richtet die lokale SQLite-Datenbank ein und startet den CAP-Server auf Port 4004.

```bash
npm ci
npm run install:app
npm run dev
```

Starte in einem zweiten Terminal im selben Verzeichnis das Frontend.

```bash
npm run dev:app
```

Öffne [localhost:5173](http://localhost:5173) und schreibe **„Wie kann ich Teilzeit beantragen?“** Auch ohne API-Schlüssel erhältst du eine regelbasierte Antwort. Unter [localhost:4004/health](http://localhost:4004/health) kannst du prüfen, ob das Backend läuft.

## Optionale Integrationen

Verwende für die Demo ausschließlich fiktive Daten und Beispieldokumente. Je nach Konfiguration können Nachrichten und Dokumentinhalte an externe Dienste gesendet werden. Setze Zugangsdaten nur in der Backend-Umgebung und halte sie aus der Versionsverwaltung heraus.

| Funktion | Konfiguration | Ohne Zugangsdaten |
| --- | --- | --- |
| Chat mit Werkzeugen für Wissenssuche, Dokumentanalyse und HR-Anträge | `OPENAI_API_KEY`, optional `OPENAI_MODEL` | Regelbasierte Antworten ohne Werkzeugaufrufe |
| Dokumentenextraktion über vw-doc-ai | `VW_DOCAI_URL`, `VW_DOCAI_XSUAA_URL`, `VW_DOCAI_CLIENT_ID`, `VW_DOCAI_CLIENT_SECRET`, optional `VW_DOCAI_CLIENT_APP_ID` | Simulierte Extraktion mit Beispieldaten |

## Architektur und Quellcode

- [React und TypeScript](app/src/) bilden die Chatoberfläche. Vite leitet lokale Anfragen unter `/api` an den CAP-Server weiter.
- [ChatService](srv/chat-service.js) speichert Gespräche und ruft bei konfiguriertem Sprachmodell [Werkzeuge](srv/lib/agent-tools.js) auf.
- [Dokumentenupload](server.js) legt zuerst einen Vorgang an. Nach Bestätigung des Dokumenttyps startet die Extraktion mit dem passenden [Schema](srv/lib/document-schemas.js). Der [DocumentService](srv/document-service.js) liefert Status und Prüfergebnisse.
- [HCMService](srv/hcm-service.js) prüft Anträge auf Elternzeit, Teilzeit und Rückkehr in Vollzeit. Alle Einreichungen sind simuliert.
- [CDS-Datenmodell](db/schema.cds) und [Serviceschnittstellen](srv/services.cds) definieren die Daten und Aktionen des Backends.

## Entwicklungsstand

Die Anbindung eines Sprachmodells und die Dokumentenextraktion sind optional verfügbar. Die Anbindung an ein produktives SAP-HCM-System und die durchgängige Bearbeitung echter Personalvorgänge stehen noch aus.
