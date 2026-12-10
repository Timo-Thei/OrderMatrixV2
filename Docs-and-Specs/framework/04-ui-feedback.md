# @csb/ui/feedback – Lade-, Leer-, Fehler- und Statuszustände

Präfix der Anforderungs-IDs: **FW-UI-FBK**. Übergeordnet: [04-ui.md](./04-ui.md). Flüchtige Meldungen (Snackbar) liegen in [@csb/notifications](./05-notifications.md).

## 1. Komponenten

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-loading` | M | Ladeanzeige als Balken (`mat-progress-bar`, Variante `bar`) oder Kreis (`mat-progress-spinner`, Variante `spinner`), optional mit Text; Anzeige erst nach kurzer Verzögerung (Default 200 ms), um Flackern zu vermeiden. | Specs 12 allgemein |
| `csb-skeleton` | M | Platzhalter für Listen, Tabellen, Karten und Text (`shape`, `lines`, `rows`); respektiert `prefers-reduced-motion`. | Specs 12 allgemein |
| `csb-progress` | S | Bestimmter Fortschritt (0–100 %) mit Text, z. B. für Uploads. | – |
| `csb-empty-state` | M | Leerzustand mit Icon, Titel, Text und optionaler Aktion. | Specs 12 allgemein |
| `csb-error-state` | M | Fehlerzustand im Inhaltsbereich mit Meldung (aus `CsbHttpError`), Korrelations-ID (einklappbar) und „Erneut versuchen“; Variante `inline` (über bestehendem Inhalt, Liste bleibt sichtbar). | Specs 12.3, T-3 |
| `csb-alert` | M | Dauerhafte Hinweisbox im Inhalt (`tone`: info, success, warning, error) mit Icon, Titel, Text, optionaler Aktion und Schließen-Button. Für Hinweise wie Mindestbestellwert oder Bestellschluss. | Specs 12.5, M-8 |
| `csb-status-page` | M | Ganzseitige Statusseite (Wartung, Offline, 404, keine Berechtigung, Konfigurationsfehler) mit Illustration/Icon, Text und Aktionen. | N-D13, E-D05, PWA-10 |
| `csbLoadingState` | S | Strukturdirektive, die je nach Zustand (`loading`, `error`, `empty`, `ready`) Skeleton, Fehler, Leerzustand oder Inhalt rendert: `*csbLoadingState="state; empty: emptyTpl"`. | – |

## 2. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-FBK-D01 | M | Ladezustände werden per Live-Region angesagt (`aria-busy` am Container, Ansage „Wird geladen“), Fehler mit `role="alert"`. | Specs 7 |
| FW-UI-FBK-D02 | M | Ein einheitlicher Zustandstyp `CsbViewState<T>` (`loading`, `error`, `empty`, `ready`) und Hilfsfunktion `toViewState(observable)` für Signals. | – |
| FW-UI-FBK-D03 | M | `csb-status-page` funktioniert ohne geladene Konfiguration und ohne Netz (keine Abhängigkeit zu HTTP-Diensten, Texte mit eingebautem Fallback). | E-D05, PWA-10 |

## 3. Tests und Abnahme

- Harnesses; Tests für Verzögerung der Ladeanzeige, Zustandswechsel der Direktive, Live-Regionen, `prefers-reduced-motion`.
