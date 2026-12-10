# @csb/ui/actions – Aktionen

Präfix der Anforderungs-IDs: **FW-UI-ACT**. Übergeordnet: [04-ui.md](./04-ui.md).

## 1. Zweck

Einheitliche Buttons und Aktionsleisten. Varianten, Größen, Ladezustand und das Verhalten auf Smartphones (Overflow-Menü) sind zentral festgelegt.

## 2. Komponenten

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-button` | M | Button auf Basis der Material-Buttons. `variant`: `primary` (filled), `secondary` (outlined), `tertiary` (text), `danger`; `icon` (vor/nach Text), `loading` (Spinner, deaktiviert, `aria-busy`), `type` (`button` Default, `submit`), Router-Link (`routerLink`) oder `href` mit sicheren Defaults für externe Ziele. | D-D07 |
| `csb-icon-button` | M | Icon-Button mit **Pflicht**-`ariaLabel` und optionalem Tooltip; Touch-Ziel 44 px. | RS-3 |
| `csb-fab` | K | Floating Action Button (normal/extended), auf Smartphone über der Bottom-Navigation und Safe Area. | RS-8 |
| `csb-button-group` | S | Gruppierung zusammengehöriger Buttons mit einheitlichem Abstand und Umbruch. | – |
| `csb-action-bar` | M | Aktionen als Konfiguration (`CsbAction`: `id`, Label, Icon, `variant`, `disabled`, `visible`, `priority`) oder Slots. Auf Smartphone/schmalem Platz wandern Aktionen mit niedriger Priorität automatisch in ein Overflow-Menü (`more_vert`). | D-D07, M-5 |
| `csb-copy-button` | K | Kopiert einen Wert (CDK Clipboard) und bestätigt per Meldung. | – |

## 3. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-ACT-D01 | M | Pro Bereich höchstens eine `primary`-Aktion (Showcase-Richtlinie; Dev-Warnung in `csb-action-bar`). | – |
| FW-UI-ACT-D02 | M | `loading` verhindert Mehrfachauslösung; der Button behält seine Breite (kein Layoutsprung). | M-5 |
| FW-UI-ACT-D03 | M | `danger`-Aktionen können eine Bestätigung verlangen (`confirm`-Input), die über `ConfirmDialogService` läuft. | B-2 |
| FW-UI-ACT-D04 | M | Keine Funktion ist nur per Hover erreichbar; Tooltips sind Ergänzung, nie einzige Beschriftung. | RS-3 |
| FW-UI-ACT-D05 | M | Externe Links (`href` mit fremder Origin) erhalten `target="_blank"` und `rel="noopener noreferrer"`, sofern nicht anders angegeben. | N-D05 |

## 4. Tests und Abnahme

- Harnesses `CsbButtonHarness`, `CsbActionBarHarness` (inkl. Overflow-Inhalt); Tests für Varianten, Ladezustand, Overflow je Breakpoint, Pflicht-`ariaLabel`.
