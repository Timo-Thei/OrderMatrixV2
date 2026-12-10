# @csb/ui/files – Dateien

Präfix der Anforderungs-IDs: **FW-UI-FIL**. Übergeordnet: [04-ui.md](./04-ui.md).

## 1. Komponenten und Services

| Komponente / Service | Prio | Beschreibung | Bezug |
|----------------------|------|--------------|-------|
| `FileService` | M | Download (`Blob` → Datei; Dateiname aus `Content-Disposition` oder Vorgabe; Default-MIME `application/pdf`), Anzeige im neuen Tab, Popup-Blocker-Erkennung mit Hinweis-Link. Auf iOS/Standalone-PWA Fallback auf Download. Objekt-URLs werden wieder freigegeben. | R-3, R-4, P-3, I-1 |
| `csb-file-field` | S | **Eingabe** für Dateien (ControlValueAccessor): Auswahl-Button und Drag & Drop, `accept`, `multiple`, `maxSize`, `maxFiles`; Validierungsfehler über die Registry aus `@csb/ui/forms`. Auf Touch-Geräten Kamera/Dateiauswahl des Systems. | B-2 |
| `csb-file-list` | S | **Ausgabe** einer Dateiliste (Name, Typ-Icon, Größe, Datum) mit Aktionen Öffnen/Herunterladen/Entfernen. | P-3, R-2 |
| `csb-document-viewer` | S | Anzeige von PDF und Bildern im Browser (`<object>`/`<img>`) mit Download-Fallback; auf Smartphone Öffnen im nativen Viewer. | R-3 |
| `csbFileSize` | M | Pipe für Dateigrößen (B, KB, MB) mit Locale. | – |

## 2. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-FIL-D01 | M | Dateinamen werden für Requests URL-kodiert und für die Anzeige bereinigt (keine Pfadbestandteile). | Specs 12.8 |
| FW-UI-FIL-D02 | M | Downloads laufen über `HttpClient` (Auth-Interceptor), nie über Links mit Token in der URL. | Specs 12.9 |
| FW-UI-FIL-D03 | M | Fehler (404, kein Inhalt, Popup blockiert) werden als verständliche Meldung über `@csb/notifications` angezeigt. | T-3 |

## 3. Tests und Abnahme

- Tests für Dateinamen-Ermittlung, MIME-Fallback, Popup-Blocker-Erkennung, Freigabe von Objekt-URLs, Validierung von `csb-file-field`.
