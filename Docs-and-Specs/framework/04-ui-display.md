# @csb/ui/display – Ausgabe-Komponenten

Präfix der Anforderungs-IDs: **FW-UI-DSP**. Übergeordnet: [04-ui.md](./04-ui.md).

## 1. Zweck

Einheitliche Darstellung von Werten, Zuständen und Inhalten. Formatierung (Datum, Zahl, Währung) erfolgt immer über die Locale aus `@csb/i18n`. Die Komponenten werden auch vom Lesemodus der Eingabe-Komponenten genutzt (FW-UI-FRM-D05).

## 2. Werte

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-value` | M | Anzeige eines Werts mit Leerwert-Darstellung (Default „–“, mit Screenreader-Text „kein Wert“), optionaler Formatierung (`format: 'text' \| 'date' \| 'number' \| 'currency' \| 'percent'`) und Kopieren-Aktion. | – |
| `csb-label-value` | M | Label/Wert-Paar (vertikal oder horizontal); Basis für Lesemodus und Detailansichten. | – |
| `csb-property-list` | M | Eigenschaftsliste (`<dl>`) aus `{ label, value, format? }[]` oder Inhalts-Slots; Desktop zweispaltig, Smartphone einspaltig. | R-1, P-2 |
| `csb-amount` | M | Geldbetrag mit Währung (`currency`), optional Hervorhebung bei Grenzwertverletzung (`tone`), negative Werte erkennbar (Vorzeichen, nicht nur Farbe). | W-1, W-4 |
| `csb-quantity` | M | Menge mit Einheit (`unit`), Dezimalstellen nach Einheit oder Vorgabe. | W-1 |
| `csb-date` | M | Datum/Zeit mit Format-Preset (`short`, `medium`, `long`, `relative`) und `<time datetime>`. | – |
| `csb-truncate` | S | Text mit Begrenzung auf n Zeilen (`line-clamp`), voller Text per „Mehr anzeigen“ bzw. Tooltip und immer für Screenreader verfügbar. | RS-3 |
| `csb-html-content` | M | Darstellung von HTML-Inhalt ausschließlich über den Angular-Sanitizer (`SafeHtmlPipe` ohne `bypassSecurityTrust*`), Links mit `rel="noopener"`, Bilder responsiv. | N-D08, Specs 12.8 |
| `SafeHtmlPipe` | M | Pipe für Fälle außerhalb von `csb-html-content`; gleiche Regeln. | N-D08 |

## 3. Zustände und Kennzeichnungen

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-status-chip` | M | Status mit `tone`, Icon und Text (z. B. ungelesen, gesperrt, letzte Chance). Mapping Status → Tone/Icon/Text als Konfiguration der App (`CsbStatusMap`). | P-1, M-7 |
| `csb-tag-list` | S | Schreibgeschützte Liste von Tags/Chips, umbrechend. | – |
| `csbBadge` | M | Zähler-Badge (`MatBadge`) mit `aria-label` („3 ungelesene“), ausgeblendet bei 0, Obergrenze „99+“. | N-D06 |
| `csb-icon` | M | Icon aus Material Symbols; `decorative` (Default, `aria-hidden`) oder mit `ariaLabel`; Größen über `size`. | Specs 3.3 |
| `csb-highlight` | K | Hervorhebung eines Suchbegriffs in Text (ohne `innerHTML`). | K-2 |

## 4. Container und Kennzahlen

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-card` | M | Karte (`mat-card`) mit Slots `csbCardHeader`, `csbCardMedia`, Inhalt, `csbCardActions`; Variante `clickable` (ganze Karte als Link/Button, korrekt fokussierbar) und `selected`. | N-D07, W-5 |
| `csb-kpi` | S | Kennzahl mit Wert, Label, optional Vergleich/Trend (Pfeil + Text) und Tone. | – |
| `csb-image` | S | Bild mit `loading="lazy"`, festem Seitenverhältnis (kein Layoutsprung), Fallback bei Ladefehler, Pflicht-`alt`. | E-D07 |
| `csb-avatar` | K | Initialen oder Bild für Benutzer/Mandanten. | – |
| `csb-timeline` | K | Chronologische Liste von Ereignissen (z. B. Statusverlauf). | B-2 |

## 5. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-DSP-D01 | M | Alle Formatierungen reagieren auf Sprachwechsel ohne Neuladen. | E-D12 |
| FW-UI-DSP-D02 | M | Leere Werte werden einheitlich über `csb-value` dargestellt, nie als „undefined“, „null“ oder „NaN“. | T-3 |
| FW-UI-DSP-D03 | M | Statusfarben kommen ausschließlich aus Tone-Tokens (`--csb-tone-*`); jede farbliche Kennzeichnung hat zusätzlich Icon oder Text. | Specs 7 |
| FW-UI-DSP-D04 | M | Ausgabe-Komponenten sind druckfähig (keine Hover-only-Inhalte, `csb-truncate` druckt den vollen Text). | D-D01 |

## 6. Tests und Abnahme

- Harnesses (`CsbValueHarness`, `CsbStatusChipHarness` …); Tests für Formatierung je Locale, Leerwerte, Sanitizing (Skripte werden entfernt), Badge-Grenzen, Screenreader-Texte.
