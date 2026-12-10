# @csb/ui/layout, @csb/ui/navigation, @csb/ui/session – Layout, Navigation und Sitzung

Präfixe der Anforderungs-IDs: **FW-UI-LAY**, **FW-UI-NAV**, **FW-UI-SES**. Übergeordnet: [04-ui.md](./04-ui.md).

## 1. Zweck

Rahmen der Anwendung (Shell, Seiten, Abschnitte, Footer), Navigation (Hauptnavigation, Breadcrumb, Tabs, Stepper) und sitzungsbezogene Header-Elemente.

## 2. Layout-Komponenten (`@csb/ui/layout`)

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-shell` | M | `MatToolbar` (Header), `MatSidenav` (Desktop dauerhaft, Tablet einklappbar, Smartphone Drawer), Inhaltsbereich, optionaler Footer und optionale Bottom-Navigation (Smartphone). Header und Footer nur einmal; Slots `csbShellLogo`, `csbShellContext` (z. B. Adresse), `csbShellHeaderActions`, `csbShellFooter`. | N-D01, N-4 |
| `csb-page` | M | Seitenrahmen mit Titel (`h1`), optionalem Untertitel, Breadcrumb-Slot, `csb-action-bar` (auf Smartphone Overflow) und Inhalt; setzt den Dokumenttitel (`Titel – Branding`). | – |
| `csb-section` | M | Inhaltsabschnitt mit Überschrift (Ebene konfigurierbar), Beschreibung, Aktionen; optional einklappbar. | – |
| `csb-grid` | S | Responsives Raster (CSS Grid) mit Spalten je Breakpoint und Abständen aus Tokens. | RS-1 |
| `csb-split-view` | S | Master-Detail: Desktop nebeneinander (Liste + Detail), Tablet einklappbar, Smartphone Detail als eigene Ansicht mit Zurück. | P-4 |
| `csb-accordion`, `csb-expansion-panel` | S | Wrapper um `mat-expansion-panel` mit einheitlichem Kopf (Titel, Beschreibung, Status). | – |
| `csb-nav-tiles` | M | Kachel-Raster (`csb-card`) aus der Navigationskonfiguration für Startseiten. | N-D07 |
| `csb-footer` | M | Footer mit Text-Slot, Links (Impressum/Datenschutz, ausgeblendet bei leer oder `#`), Versionsinfo (`BUILD_INFO` + App-Version). | N-8, N-D14, N-D15 |
| `csb-language-menu` | M | Sprachwahl (`csb-menu`) mit Kürzel und Eigennamen, Flaggen optional; nutzt `LanguageStore`. | N-7, E-D10 |

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-LAY-D01 | M | Auf Smartphone zeigt der Header nur Logo, Kontext-Slot (gekürzt), Badges und Menü-Schaltfläche; weitere Aktionen wandern in das Benutzer-Menü. | N-D16 |
| FW-UI-LAY-D02 | M | Die Shell setzt CSS-Custom-Properties für die Höhe von Header und Bottom-Navigation (`--csb-shell-header-height`, `--csb-shell-bottom-nav-height`), die Snackbars, FAB und fixierte Aktionszeilen nutzen. | T-D10 |
| FW-UI-LAY-D03 | M | Landmarks: `header`, `nav`, `main`, `footer`; Skip-Link „Zum Inhalt springen“. | Specs 7 |
| FW-UI-LAY-D04 | M | Kein `overflow: hidden` auf `body`; Scrollen erfolgt im Dokument, nicht in festen Containern (iOS-tauglich). | RS-6 |

## 3. Navigation-Konfiguration

Navigation wird als Konfigurationsliste beschrieben; daraus erzeugen Shell, Navigationsliste, Bottom-Navigation und Kachel-Raster ihre Darstellung.

```ts
export interface NavItem {
  id: string;
  label: string;                // i18n-Schlüssel
  icon: string;                 // Material Symbol
  route?: string;               // interne Route
  externalUrl?: () => string | null; // externe URL (leer/null → ausgeblendet)
  featureFlag?: string;         // FW-CORE-D40
  visible?: () => boolean;      // zusätzliche Bedingung
  badge?: Signal<number>;       // z. B. Warenkorb, ungelesene Mails
  placement?: ('sidenav' | 'bottom-nav' | 'tiles' | 'user-menu')[];
  children?: NavItem[];
}
```

## 4. Navigation (`@csb/ui/navigation`)

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-nav-list` | M | Navigationsliste (`mat-nav-list`) aus `NavItem[]`, mit Gruppen, Badges, aktivem Zustand. | N-D04 |
| `csb-bottom-nav` | S | Bottom-Navigation für Smartphone (max. 5 Einträge, Rest im Drawer). | N-4 |
| `csb-breadcrumb` | M | Breadcrumb aus Liste (`label`, `link`); auf Smartphone gekürzt mit Zurück-Pfeil. Optional automatisch aus Routen-Daten (`data.breadcrumb`). | K-1 |
| `csb-tabs` | S | Inhalts-Tabs (`mat-tab-group`), auf Smartphone scrollbar; Lazy-Inhalte. | – |
| `csb-tab-nav` | S | Routen-basierte Tabs (`mat-tab-nav-bar`). | – |
| `csb-stepper` | K | Mehrstufiger Ablauf (`mat-stepper`), horizontal auf Desktop, vertikal auf Smartphone. | B-2 |
| `csbBackButton` | S | Zurück-Navigation mit Fallback-Route, falls kein Verlauf vorhanden (Deep-Link/PWA). | PWA-5 |

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-NAV-D01 | M | Aktive Einträge per `routerLinkActive` (mit `aria-current="page"`); externe Links mit `target="_blank"` und `rel="noopener"`. | N-5, N-D05 |
| FW-UI-NAV-D02 | M | Einträge mit `featureFlag` oder `visible() === false` werden nicht gerendert; die Routen sind zusätzlich über `featureFlagGuard` geschützt (App-Aufgabe). | N-D03, N-1 |
| FW-UI-NAV-D03 | M | Badges über `csbBadge` mit `aria-label`. | N-D06 |

## 5. Sitzung (`@csb/ui/session`)

Benötigt `@csb/auth`. Getrennter Einstiegspunkt, damit `@csb/ui` ohne Auth nutzbar bleibt.

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-session-timer` | M | Anzeige der Restzeit aus `SessionTimerService` (`[hh:]mm:ss`), übersetztes Label, Warnfarbe kurz vor Ablauf (plus Text). | A-8, A-D10 |
| `csb-user-menu` | S | Benutzer-Menü (Name, Mandant) mit Slots bzw. `NavItem`s (`placement: 'user-menu'`) für Sprache, Passwort, Einstellungen, Logout. | N-D16 |

## 6. Tests und Abnahme

- Harnesses für Shell (Drawer-Zustand), Navigationsliste, Breadcrumb, Tabs; Tests für Breakpoint-Verhalten, Ausblenden per Flag/`visible`, `aria-current`, Skip-Link, Safe-Area-Variablen.
