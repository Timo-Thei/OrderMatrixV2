# @csb/ui/overlay – Dialoge, Bottom-Sheets, Menüs und Tooltips

Präfix der Anforderungs-IDs: **FW-UI-OVL**. Übergeordnet: [04-ui.md](./04-ui.md).

## 1. Komponenten und Services

| Komponente / Service | Prio | Beschreibung | Bezug |
|----------------------|------|--------------|-------|
| `DialogService` | M | `open(component, { data, size })` mit Größen `sm`/`md`/`lg`/`fullscreen`; auf Smartphone immer Vollbild (`openResponsive` als Standard). Ergebnis typisiert (`DialogRef<R>`). | RS-5 |
| `csb-dialog` | M | Einheitlicher Dialograhmen: Titel, Schließen-Button, scrollender Inhalt, Aktionszeile (`csb-action-bar`); auf Smartphone mit fixierter Kopf- und Aktionszeile und Safe Area. | RS-5, RS-8 |
| `ConfirmDialogService` | M | `confirm({ title, message, confirmLabel, cancelLabel, tone })` → `Promise<boolean>`; registriert sich als `CONFIRM_HANDLER` (FW-CORE-D60). Variante mit drei Optionen (z. B. Speichern / Verwerfen / Abbrechen). | M-6, N-D11 |
| `csb-info-dialog` | S | Hinweistext (HTML über `csb-html-content`), Merker „einmal pro Sitzung“ optional (`sessionStorage`-Key). | N-D08 |
| `csb-select-dialog` | S | Auswahl aus langer Liste mit Suchfeld: Desktop als Autocomplete-Panel, Smartphone als Vollbild-Dialog oder Bottom-Sheet. Nutzt `CsbOption`. Als Formularfeld über `csb-select` mit `presentation="dialog"` einsetzbar. | N-D09 |
| `BottomSheetService` | S | Öffnet Bottom-Sheets (`MatBottomSheet`) mit einheitlichem Rahmen (Griff, Titel, Aktionen). | N-D09 |
| `csb-menu` | M | Menü aus Konfiguration (`CsbMenuItem`: Label, Icon, Aktion/Link, `disabled`, Trenner, Untermenü) oder Slots; auf Smartphone optional als Bottom-Sheet (`presentation="auto"`). | N-D16 |
| `csbTooltip` | M | Tooltip mit Framework-Defaults; Pflicht-Fallback: Element hat zusätzlich `aria-label` bzw. sichtbaren Text. | RS-3 |
| `csb-popover` | K | Nicht-modales Overlay (CDK Overlay) für Zusatzinformationen, per Klick/Touch statt Hover. | RS-3 |

## 2. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-OVL-D01 | M | Fokus wird beim Öffnen in den Dialog gesetzt und beim Schließen zurückgegeben; Escape schließt (außer bei `disableClose`). | Specs 7 |
| FW-UI-OVL-D02 | M | Browser-Zurück schließt einen offenen Dialog bzw. ein Bottom-Sheet auf Smartphones, statt die Seite zu verlassen (optional je Dialog, Default an). | RS-1, PWA-5 |
| FW-UI-OVL-D03 | M | Dialoge sind über `aria-labelledby`/`aria-describedby` beschriftet. | Specs 7 |
| FW-UI-OVL-D04 | M | Overlays enthalten keine Fachlogik; Daten über `data` und Ergebnis über `close(result)`. | FW-UI-D33 |

## 3. Tests und Abnahme

- Harnesses `CsbDialogHarness`, `CsbConfirmDialogHarness`, `CsbMenuHarness`; Tests für Vollbild auf Smartphone, Fokus-Rückgabe, Zurück-Taste, `CONFIRM_HANDLER`-Registrierung.
