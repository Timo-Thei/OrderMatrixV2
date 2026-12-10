# @csb/ui/data – Tabellen und Listen

Präfix der Anforderungs-IDs: **FW-UI-DAT**. Übergeordnet: [04-ui.md](./04-ui.md).

## 1. Komponenten

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-responsive-table` | M | Tabelle (`mat-table`) mit Spaltendefinitionen (`CsbColumn`: Schlüssel, Label, Format, Ausrichtung, sortierbar, `hideOn`-Breakpoint, Zell-Template). Auf Smartphone Kartenansicht über ein Karten-Template oder automatisch aus den Spalten (`csb-label-value`). Integrierte Zustände (Laden, Leer, Fehler) aus `@csb/ui/feedback`. | W-5, Specs 5.1 |
| `csb-sticky-grid` | S | Horizontal scrollbarer Tabellencontainer mit fixierter erster Spalte und fixiertem Kopf (Basis z. B. für Matrizen); nur Layout, keine Fachlogik. Zellen-Navigation per Pfeiltasten (Roving Tabindex) optional. | RS-4, M-2 |
| `csb-virtual-list` | S | Wrapper um CDK Virtual Scroll für große Listen mit Item-Template. | K-5, Specs 7 Performance |
| `csb-list` | M | Liste (`mat-list`) mit Item-Template, Auswahl (einfach/mehrfach), Leerzustand. | P-1 |
| `csb-paginator` | M | Paginierung (`mat-paginator`) mit übersetzten Texten; auf Smartphone kompakt (nur Vor/Zurück und Seite). Client- oder serverseitig. | K-5 |
| `csb-filter-bar` | S | Filterleiste mit Slots für Formularfelder, „Filter zurücksetzen“, Anzahl aktiver Filter; auf Smartphone als einklappbares Panel bzw. Bottom-Sheet. | Specs 12.7 |
| `CsbTableDataSource<T>` | M | Datenquelle mit Sortierung, Filter und Paginierung auf Signals; kompatibel mit `mat-table`. | – |

## 2. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-DAT-D01 | M | Kein horizontales Scrollen der Seite; breite Tabellen scrollen nur im eigenen Container. | RS-1 |
| FW-UI-DAT-D02 | M | Tabellen sind semantisch (`table`/`th scope`); sortierbare Spalten melden Sortierrichtung (`aria-sort`). | Specs 7 |
| FW-UI-DAT-D03 | M | Mindestens 500 Zeilen flüssig scroll- und bedienbar (virtuelles Scrollen oder Paginierung, `trackBy` Pflicht). | Specs 7 Performance |
| FW-UI-DAT-D04 | M | Druck: Container ohne Scrollbegrenzung, Kopfzeile wiederholt (zusammen mit `@csb/print`). | D-D05, FW-PRN-D06 |
| FW-UI-DAT-D05 | S | Spaltenauswahl (ein-/ausblenden) und Persistenz der Tabelleneinstellungen über `StorageService` (optional, Key je Tabelle). | – |

## 3. Tests und Abnahme

- Harnesses `CsbResponsiveTableHarness` (Tabelle und Kartenmodus), `CsbPaginatorHarness`; Tests für Sortierung, Kartenansicht je Breakpoint, Zustände, Performance-Messung mit 500 Zeilen in der Showcase-App.
