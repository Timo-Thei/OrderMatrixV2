# @csb/eslint-config und @csb/tsconfig – Tooling

Präfix der Anforderungs-IDs: **FW-TOOL**. Übersicht: [README.md](./README.md).

## 1. Zweck

Gemeinsame Lint- und TypeScript-Basiskonfiguration für das Framework und alle Apps, damit Regeln (z. B. „nur CSS“, keine Deep-Imports) überall gleich gelten. Beide Pakete sind reine npm-Pakete ohne Angular-Build und werden als `devDependency` installiert.

## 2. @csb/eslint-config

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-TOOL-D01 | M | Flat-Config (`eslint.config.js`) auf Basis von `angular-eslint` und `typescript-eslint`; Export `csb.configs.app` und `csb.configs.library`. | Specs 3.5 |
| FW-TOOL-D02 | M | Regeln: keine Deep-Imports aus `@csb/*` (nur `public-api`), kein `bypassSecurityTrust*` ohne Kommentar-Begründung, kein `innerHTML`-Binding außer über `SafeHtmlPipe`, keine Imports von `jquery`, `bootstrap`, `font-awesome`. | FW-REL-D01, Specs 7 Sicherheit |
| FW-TOOL-D03 | M | Angular-Regeln: Standalone erzwingen, `OnPush` empfohlen, Template-Accessibility-Regeln (`@angular-eslint/template/accessibility`) aktiv. | Specs 3.1, Specs 7 |
| FW-TOOL-D04 | M | Ein mitgeliefertes Skript `csb-check-styles` schlägt fehl, wenn `.scss`, `.sass` oder `.less` im Projekt liegen oder `angular.json` `scss` als Style-Sprache konfiguriert. | Specs 9 Nr. 6 |
| FW-TOOL-D05 | S | Stylelint-Basiskonfiguration für CSS (Custom-Property-Präfix `--csb-` im Framework, keine `!important` außer im Druck-CSS). Selektoren auf interne Material-Klassen (`.mat-mdc-*`, `.mdc-*`) sind verboten; Anpassungen nur über Design-Tokens (FW-UI-D11). | Specs 3.3 |
| FW-TOOL-D06 | M | ESLint-Regel `@csb/prefer-csb-components` (Templates): Direkte Verwendung von Material-Komponenten, für die ein `csb-*`-Wrapper existiert (Zuordnung in [04-ui.md](./04-ui.md#53-zuordnung-material--csb-komponente)), erzeugt eine Warnung. Ausnahmen per Kommentar mit Begründung. Die Regel gilt nur in `csb.configs.app`, nicht im Framework selbst. | FW-UI-D25 |

## 3. @csb/tsconfig

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-TOOL-D10 | M | `tsconfig.base.json` mit `strict`, `noImplicitOverride`, `noPropertyAccessFromIndexSignature`, `exactOptionalPropertyTypes` (optional), Ziel und Module passend zu Angular 22. | Specs 7 Wartbarkeit |
| FW-TOOL-D11 | M | `angularCompilerOptions`: `strictTemplates`, `strictInjectionParameters`, `strictInputAccessModifiers`. | – |
| FW-TOOL-D12 | S | Varianten `tsconfig.app.json`, `tsconfig.lib.json`, `tsconfig.spec.json` zum Erweitern per `extends`. | – |

## 4. Versionierung

Neue Lint-Fehler durch geänderte Regeln gelten als Breaking Change (Major), neue Warnungen als Minor (FW-REL-D23).
