# Framework `@csb` – Übersicht

Dieses Verzeichnis spezifiziert ein **fachneutrales Frontend-Framework** für Angular 22. Es wird in einem **eigenen Repository** entwickelt und **paketweise über npm** (privat auf npmjs.org, Scope `@csb`) in Anwendungen wie OrderMatrix eingebunden. Es enthält allgemeine Komponenten sowie Basis-Module und -Services. Die übergeordneten technischen Vorgaben stehen in [Specs.md](../Specs.md) (Abschnitt 1 und 3) und gelten auch für das Framework.

## 1. Ziele und Abgrenzung

**Ziele**

- Querschnittsfunktionen (Konfiguration, HTTP, Auth, i18n, Meldungen, Layout, PWA, Druck) einmal bauen, testen und in mehreren Apps nutzen.
- Einheitliches Aussehen und Verhalten (Material-Theme in reinem CSS, Responsive-Verhalten, Barrierefreiheit).
- Pakete einzeln installier- und versionierbar, damit Apps nur das einbinden, was sie brauchen.

**Im Framework**

- Fachneutrale Services, Guards, Interceptors, Komponenten, Styles und Test-Hilfen.
- Erweiterungspunkte (Tokens, Adapter, Konfigurationsfunktionen), über die Apps ihre Fachlichkeit einhängen.

**Nicht im Framework** (bleibt in der App)

- Fachliche Modelle und API-Clients (z. B. Ordermatrix, Warenkorb, Archiv, Mail).
- App-spezifische Konfigurationsschlüssel und deren Adapter (z. B. `settings.json`-Flags wie `showClaims`).
- Fachliche Seiten (Login-Maske, Startseite, Matrix) – diese nutzen jedoch Framework-Bausteine.

## 2. Pakete

| Paket | Dokument | Präfix | Inhalt (Kurzfassung) |
|-------|----------|--------|----------------------|
| – | [00-repository-und-release.md](./00-repository-und-release.md) | FW-REL | Repository, Build mit ng-packagr, SemVer, Veröffentlichung auf npmjs.org, Einbindung |
| `@csb/core` | [01-core.md](./01-core.md) | FW-CORE | Laufzeitkonfiguration mit Quellen/Adaptern/Schema, HTTP-Interceptors, ErrorHandler, Storage, Session-Cleanup, Feature-Flags, Wartungsmodus, Unsaved-Changes-Guard |
| `@csb/auth` | [02-auth.md](./02-auth.md) | FW-AUTH | `AuthProvider` mit Legacy- und OIDC-Verfahren, `AuthStore`, Guard, Interceptor, Sitzungsuhr, Passwort-Validatoren |
| `@csb/i18n` | [03-i18n.md](./03-i18n.md) | FW-I18N | JSON-Übersetzungen, Sprachwechsel ohne Neuladen, Startsprache, Locale-Pipes |
| `@csb/notifications` | [05-notifications.md](./05-notifications.md) | FW-NOTI | Snackbar-Meldungen mit Warteschlange, HTTP-Fehler-Meldungen, Benachrichtigungszentrale |
| `@csb/ui` | [04-ui.md](./04-ui.md) und Sub-Modul-Dokumente `04-ui-*.md` | FW-UI, FW-UI-&lt;Sub&gt; | CSS-Theme mit Branding zur Laufzeit, **Standardisierung von Angular Material** (zentrale Defaults, `csb-*`-Wrapper, Token-Styling) und Sub-Module: [actions](./04-ui-actions.md), [forms](./04-ui-forms.md) (Eingabe), [display](./04-ui-display.md) (Ausgabe), [feedback](./04-ui-feedback.md), [overlay](./04-ui-overlay.md), [layout/navigation/session](./04-ui-layout.md), [data](./04-ui-data.md), [files](./04-ui-files.md) |
| `@csb/pwa` | [06-pwa.md](./06-pwa.md) | FW-PWA | Update- und Install-Hinweis, Offline-Seite, Service-Worker- und Manifest-Vorlagen |
| `@csb/print` | [07-print.md](./07-print.md) | FW-PRN | Druck-Stylesheet, Druckkopf, `PrintService` |
| `@csb/testing` | [08-testing.md](./08-testing.md) | FW-TST | Fakes, Stubs und Harnesses für App-Tests |
| `@csb/eslint-config`, `@csb/tsconfig` | [09-tooling.md](./09-tooling.md) | FW-TOOL | Gemeinsame Lint-, Style- und TypeScript-Regeln |

## 3. Abhängigkeiten

Pfeile zeigen „hängt ab von“. Alle Angular-Pakete und `@csb`-Pakete sind `peerDependencies` (siehe [FW-REL-D21/D22](./00-repository-und-release.md#41-grundsätze)). Zyklen sind nicht zulässig. Die Sub-Module von `@csb/ui` und ihre Abhängigkeiten untereinander stehen in [04-ui.md](./04-ui.md#3-sub-module).

```mermaid
graph LR
  i18n["@csb/i18n"] --> core["@csb/core"]
  notifications["@csb/notifications"] --> core
  notifications --> i18n
  auth["@csb/auth"] --> core
  auth --> notifications
  ui["@csb/ui"] --> core
  ui --> i18n
  ui -. "@csb/ui/session (optional)" .-> auth
  pwa["@csb/pwa"] --> core
  pwa --> i18n
  pwa --> notifications
  pwa --> ui
  print["@csb/print"] --> i18n
  print --> ui
  testing["@csb/testing"] --> core
  testing -.-> auth
  testing -.-> ui
```

## 4. Konventionen

- **Anforderungs-IDs** `FW-<Kürzel>-Dnn` (z. B. `FW-CORE-D01`). Sie verfeinern IDs aus [Specs.md](../Specs.md) und den [Modulspezifikationen](../module/README.md); die Spalte „Bezug“ verweist darauf.
- **Priorität:** M = Muss, S = Soll, K = Kann (wie in Specs.md).
- **Namensregeln:** Provider `provideCsb<Paket>()`, Komponenten-Selektoren `csb-…`, Direktiven `csb…`, CSS-Custom-Properties `--csb-…`.
- **Aufbau je Paketdokument:** Zweck, Abhängigkeiten, öffentliche API, Anforderungen, Tests und Abnahme, offene Fragen.
- Die genannten API-Namen sind verbindliche Vorschläge; Änderungen werden in diesem Verzeichnis nachgezogen.

## 5. Zuordnung der Anforderungen

Welche Anforderung aus Specs.md bzw. den Modulen durch welches Paket abgedeckt wird. Fachliche Anteile bleiben in der App.

| Anforderung (Specs.md / Modul) | Framework-Paket | Anteil in der App |
|--------------------------------|-----------------|-------------------|
| 3.1 Architektur: Interceptor, Guards, Lazy Loading | `core`, `auth` | Routen, fachliche Guards |
| 3.2 Konfiguration, E-1, E-5, E-6 (E-D01–E-D06, E-D08) | `core` (Loader, Schema, Fehlerseite, Feature-Flags) | Konfigurationsmodell, `settings.json`-Adapter, Flag-Liste |
| 3.3 Styling (nur CSS), E-2 Branding (E-D07) | `ui` (Theme, `ThemeService`, Token-Styling), `tooling` | Farbwerte, Logo |
| 3.3 und 9 Nr. 7: Angular Material für alle Standardkomponenten | `ui` (zentrale Material-Defaults, `csb-*`-Wrapper, Lint-Regel `@csb/prefer-csb-components`) | Fachseiten aus `csb-*`-Komponenten |
| 3.4 Internationalisierung, E-3 (E-D10–E-D13) | `i18n`, `ui` (`csb-language-menu`) | Übersetzungsdateien, freigeschaltete Sprachen |
| 3.5 Qualität und Tests | `testing`, `tooling` | Fachliche Tests |
| A-2 bis A-4, A-8 bis A-13 (A-D04–A-D07, A-D10–A-D12, A-D17, A-D20–A-D33) | `auth`, `core` | Login-Maske, Endpunkt-Mapping, Fehlertexte, Mandantenliste |
| A-1, A-5, A-6 Login- und Passwortformulare (A-D01, A-D02, A-D08) | `ui/forms` (`csb-form`, `csb-text-field`, `csb-password-field`, `csb-select`), `auth` (Validatoren) | Seiten, Endpunkte |
| N-1, N-3 bis N-5, N-7, N-8 (N-D01, N-D04–N-D07, N-D14–N-D16) | `ui` (Shell, Navigation, Footer) | Navigationsliste, Badges, Footer-Text |
| N-2 Infotext (N-D08) | `ui` (`csb-info-dialog`, `SafeHtmlPipe`) | Endpunkt |
| N-6 Adresswahl (N-D09, N-D11) | `ui/overlay` (`csb-select-dialog`), `ui/forms` (`csb-autocomplete`), `core` (Unsaved Changes) | Adress-Store, Endpunkte |
| N-9 Wartungsmodus (N-D13, A-D12) | `core` (`AppStatusService`, Guard), `ui` (`csb-status-page`) | Prüffunktion `pagestatus` |
| M-2, M-3, M-6, RS-4 (Matrix-Eingabe, Wochenwahl, ungespeicherte Änderungen) | `ui/forms` (`csbNumericInput`, `csb-number-field`, `csb-week-field`), `ui/data` (`csb-sticky-grid`), `core` (Guard) | Matrixlogik, Berechnungen |
| K-1, K-2, K-5 (Breadcrumb, Suche, große Listen) | `ui/navigation` (`csb-breadcrumb`), `ui/forms` (`csb-search-field`), `ui/data` (`csb-virtual-list`, `csb-paginator`) | Katalogdaten |
| W-1, W-4, W-5 (Beträge, Kartenansicht Smartphone) | `ui/data` (`csb-responsive-table`), `ui/display` (`csb-amount`, `csb-quantity`), `ui/feedback` (`csb-alert`) | Spalten, Karten-Template, Grenzwerte |
| R-3, R-4, P-3, I-1 (Dokumente, Anhänge, externe Links) | `ui/files` (`FileService`, `csb-file-list`, `csb-document-viewer`) | Endpunkte, Dateinamen |
| T-1 bis T-3 (T-D01–T-D08, T-D10–T-D12) | `notifications`, `core` (Fehler-Mapping) | App-spezifische Fehlercodes, Mail-Hinweis (T-D09) |
| D-1 (D-D01–D-D10) | `print` | Druckinhalte, Kontextzeilen |
| Abschnitt 5 Responsive (RS-1 bis RS-10) | `ui` | Layout der Fachseiten |
| Abschnitt 6 PWA (PWA-1 bis PWA-13) | `pwa`, `core` (Session-Cleanup) | Icons, Branding-Werte, Deployment |
| Abschnitt 7 Logging, Sicherheit, Bundle | `core`, `tooling`, FW-REL | Reporter-Endpunkt |

## 6. Offene Fragen (übergreifend)

1. CI-System, Repository-Name und npm-Organisation: siehe [00-repository-und-release.md](./00-repository-und-release.md#7-offene-fragen).
2. Test-Runner, Chart-Bibliothek, Token-Speicherung und Branding sind in [Specs.md](../Specs.md) Abschnitt 10 offen und beeinflussen `testing`, `ui`, `auth`. Ein Paket `@csb/charts` wird erst nach der Entscheidung zur Chart-Bibliothek spezifiziert.
3. Soll das Framework von Beginn an für weitere Apps außer OrderMatrix freigegeben werden (Auswirkung auf Dokumentation und Support)?
