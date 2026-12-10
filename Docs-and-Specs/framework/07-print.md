# @csb/print – Druckansichten

Präfix der Anforderungs-IDs: **FW-PRN**. Übersicht: [README.md](./README.md).

## 1. Zweck

`@csb/print` stellt ein globales Druck-Stylesheet, einen Druckkopf und Hilfen zum Auslösen des Browser-Drucks bereit. Welche Inhalte gedruckt werden, bestimmt die App über CSS-Klassen.

## 2. Abhängigkeiten

| Art | Pakete |
|-----|--------|
| peerDependencies | `@angular/core`, `@angular/common`, `@angular/material` (^22) |
| `@csb`-Pakete | `@csb/i18n` (Texte, Datumsformat), `@csb/ui` (Button-Stil, Overflow-Menü) |

## 3. Öffentliche API (Überblick)

| Export | Art | Beschreibung |
|--------|-----|--------------|
| `styles/print.css` | CSS-Asset | Globale `@media print`-Regeln und Utility-Klassen |
| `PrintService` | Service | `print({ scope?, orientation? })`: setzt Klassen am `<body>`, ruft `window.print()`, räumt danach auf (`afterprint`) |
| `csb-print-header` | Komponente | Druckkopf (nur im Druck sichtbar) mit Logo, Titel, Kontextzeilen, Druckdatum |
| `csb-print-button` | Komponente | Druck-Button (`mat-icon-button` mit Icon `print`), Input `disabled` |

## 4. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-PRN-D01 | M | Drucken ausschließlich über `window.print()` und reines CSS (`@media print`); kein `document.write`, keine `innerHTML`-Kopie, kein externes CDN. | D-D01, D-1 |
| FW-PRN-D02 | M | Utility-Klassen `.no-print` und `.print-only`; App-Shell (`csb-shell` Header, Navigation, Footer) und Material-Overlays werden im Druck ausgeblendet. | D-D02 |
| FW-PRN-D03 | M | `@page { size: A4 }`; Querformat über Klasse `print-landscape` bzw. Option `orientation`. | D-D03 |
| FW-PRN-D04 | M | Scope-Druck: `PrintService.print({ scope: 'x' })` blendet alles außer Elementen mit `data-print-scope="x"` aus. | D-D06 |
| FW-PRN-D05 | M | Druckfarben über CSS-Custom-Properties; Hintergrundfarben nur mit `print-color-adjust: exact`, wo per Klasse angefordert (`.print-keep-color`). | D-D09 |
| FW-PRN-D06 | M | Tabellen-Hilfen: Kopfzeilen wiederholen (`thead { display: table-header-group }`), keine Zeilenumbrüche innerhalb einer Zeile, Scroll-Container (`csb-sticky-grid`, `csb-responsive-table`) werden im Druck ohne Begrenzung ausgegeben. | D-D05, M-15 |
| FW-PRN-D07 | S | `csb-print-header` mit Branding und frei belegbaren Kontextzeilen (z. B. Adresse, Zeitraum). | D-D04 |
| FW-PRN-D08 | S | `csb-print-button` auf Smartphone über `@csb/ui` im Overflow-Menü; deaktivierbar (z. B. während Laden oder bei ungespeicherten Änderungen). | D-D07, D-D08 |
| FW-PRN-D09 | K | Kartenansichten (`csb-responsive-table` auf Smartphone) werden einspaltig lesbar gedruckt. | D-D10 |

## 5. Tests und Abnahme

- Unit-Tests: `PrintService` (Klassen setzen und entfernen, Scope, Orientierung).
- Manuelle Prüfung der Druckvorschau in Chrome, Edge, Firefox, Safari über die Showcase-App.
