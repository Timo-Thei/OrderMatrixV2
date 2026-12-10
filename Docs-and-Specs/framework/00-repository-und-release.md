# Framework – Repository, Build, Versionierung und Release

Präfix der Anforderungs-IDs: **FW-REL**. Übersicht und Paketliste: [README.md](./README.md).

## 1. Zweck

Dieses Dokument legt fest, wie das Framework `@csb/*` entwickelt, gebaut, versioniert, veröffentlicht und in Anwendungen (z. B. OrderMatrix) eingebunden wird.

## 2. Repository

| Thema | Festlegung |
|-------|------------|
| Ablage | Eigenes Git-Repository (Arbeitstitel `csb-framework`), getrennt vom Anwendungs-Repository |
| Workspace | Angular-CLI-Workspace (`ng new csb-framework --no-create-application`) mit einem Library-Projekt je Paket (`ng generate library`) |
| Build | `ng-packagr` über den Library-Builder der Angular CLI 22, Ausgabe im Angular Package Format (APF) |
| Paketverwaltung | npm mit `package-lock.json`; Node-Version per `.nvmrc` und `engines` festgelegt (LTS-Version, die Angular 22 unterstützt) |
| Demo/Showcase | Zusätzliche, nicht veröffentlichte Anwendung `projects/showcase` zum manuellen Testen aller Komponenten (Desktop, Tablet, Smartphone) |

### 2.1 Ordnerstruktur

```text
csb-framework/
├─ angular.json
├─ package.json                  # Workspace-Root, private: true
├─ tsconfig.json                 # paths auf dist/* (Build) bzw. Quellen (Showcase)
├─ .changeset/                   # Änderungsnotizen je Paket (siehe 4.3)
├─ projects/
│  ├─ core/                      # @csb/core
│  │  ├─ ng-package.json
│  │  ├─ package.json            # name, version, peerDependencies
│  │  ├─ README.md
│  │  ├─ CHANGELOG.md
│  │  └─ src/
│  │     ├─ public-api.ts        # einzige öffentliche Schnittstelle
│  │     └─ lib/…
│  ├─ auth/                      # @csb/auth
│  ├─ i18n/                      # @csb/i18n
│  ├─ ui/                        # @csb/ui (inkl. styles/*.css als Assets)
│  │  ├─ src/                    # Haupteinstiegspunkt @csb/ui (Theme, Provider, Services)
│  │  ├─ actions/  forms/  display/  feedback/  overlay/
│  │  ├─ layout/  navigation/  data/  files/  session/
│  │  └─ testing/                # je Ordner eigene ng-package.json (Secondary Entry Point)
│  ├─ notifications/             # @csb/notifications
│  ├─ pwa/                       # @csb/pwa
│  ├─ print/                     # @csb/print
│  ├─ testing/                   # @csb/testing
│  ├─ eslint-config/             # @csb/eslint-config (reines npm-Paket, kein ng-packagr)
│  ├─ tsconfig/                  # @csb/tsconfig (reines npm-Paket)
│  └─ showcase/                  # Demo-App, nicht veröffentlicht
└─ tools/                        # Build- und Release-Skripte
```

## 3. Anforderungen an Build und Qualität

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-REL-D01 | M | Jedes Paket hat genau eine öffentliche Schnittstelle (`public-api.ts`). Interne Dateien werden nicht exportiert; Deep-Imports (`@csb/core/src/...`) sind per ESLint-Regel verboten. | Specs 7 Wartbarkeit |
| FW-REL-D02 | M | Pakete werden in Abhängigkeitsreihenfolge gebaut (`core` → `i18n` → `notifications` → `auth` → `ui` → `pwa`, `print` → `testing`; siehe Abhängigkeitsgraph im [README](./README.md#3-abhängigkeiten)). Ein Skript `npm run build:all` erzwingt die Reihenfolge. | – |
| FW-REL-D03 | M | Alle Pakete sind **tree-shakeable** (`sideEffects: false`, ausgenommen CSS-Dateien). Sie nutzen ausschließlich Standalone-Komponenten, Signals und funktionale Guards/Interceptors und bieten `provideCsb…()`-Funktionen statt NgModules an. | Specs 3.1, 7 Bundle |
| FW-REL-D04 | M | **Ausschließlich CSS:** Keine `.scss`-, `.sass`- oder `.less`-Dateien im Repository; ein CI-Schritt prüft dies. Globale Styles werden als CSS-Assets über `ng-package.json` (`assets`) ausgeliefert. | Specs 3.3, 9 Nr. 6 |
| FW-REL-D05 | M | Keine Abhängigkeit zu jQuery, Bootstrap oder font-awesome. Drittbibliotheken nur, wenn im jeweiligen Paketdokument genannt; sie werden mit Begründung als `peerDependencies` oder `dependencies` geführt. | Specs 3.3 |
| FW-REL-D06 | M | Linting mit ESLint (`@csb/eslint-config` auf Basis von angular-eslint) und strikter TypeScript-Konfiguration (`strict`, `strictTemplates`). Der Build bricht bei Lint-Fehlern ab. | Specs 3.5 |
| FW-REL-D07 | M | Unit-Tests je Paket. Der Test-Runner richtet sich nach der Entscheidung in Specs.md Abschnitt 10, Frage 3, und ist für Framework und Apps einheitlich. Mindestabdeckung (Zeilen) 80 % für `core`, `auth`, `i18n` und `notifications`. | Specs 3.5 |
| FW-REL-D08 | S | Die Stabilität der öffentlichen API wird mit einem API-Report überwacht (z. B. `@microsoft/api-extractor` auf den `.d.ts`-Dateien). Änderungen am Report sind im Review sichtbar und erfordern die passende SemVer-Stufe. | Specs 7 Wartbarkeit |
| FW-REL-D09 | M | Barrierefreiheit: Komponenten aus `@csb/ui`, `@csb/notifications` und `@csb/pwa` werden in der Showcase-App automatisiert geprüft (z. B. axe); Ziel WCAG 2.1 AA. | Specs 7 |
| FW-REL-D10 | M | Keine Secrets im Repository. Die `.npmrc` im Repository enthält nur die Registry-Zuordnung; das Token kommt aus einer CI-Variable. | Specs 3.2, 7 |
| FW-REL-D11 | S | Jedes Paket enthält ein `README.md` mit Installation, Provider-Beispiel und Konfigurationsoptionen. Die Showcase-App dient als lebende Dokumentation. | – |

## 4. Versionierung

### 4.1 Grundsätze

| ID | Prio | Anforderung |
|----|------|-------------|
| FW-REL-D20 | M | Jedes Paket wird **unabhängig** nach Semantic Versioning (`MAJOR.MINOR.PATCH`) versioniert. |
| FW-REL-D21 | M | Angular, Angular Material und CDK sind `peerDependencies` (z. B. `"@angular/core": "^22.0.0"`). Ein Wechsel der Angular-Major-Version ist für **alle** Angular-abhängigen Pakete ein Major-Release. |
| FW-REL-D22 | M | Abhängigkeiten zwischen `@csb`-Paketen werden als `peerDependencies` mit Caret-Bereich angegeben (`"@csb/core": "^1.2.0"`), damit eine App genau eine Instanz je Paket hat. |
| FW-REL-D23 | M | Breaking Changes erfordern ein Major-Release und einen Migrationshinweis im `CHANGELOG.md`. Als Breaking Change gelten entfernte oder umbenannte Exporte, geänderte Signaturen, geänderte Default-Werte sowie geänderte Namen von CSS-Custom-Properties oder CSS-Klassen. |
| FW-REL-D24 | S | Veraltete APIs werden mindestens eine Minor-Version vor dem Entfernen mit `@deprecated` (JSDoc) markiert. |
| FW-REL-D25 | K | Vorabversionen über npm-Dist-Tags (`next`, `rc`), z. B. `1.3.0-rc.1`. |

### 4.2 Kompatibilitätsmatrix

Jedes Paket-README führt eine Tabelle „Paketversion ↔ Angular-Version“. Start: `1.x` ↔ Angular 22.

### 4.3 Änderungsnotizen

Änderungen werden mit **Changesets** (`@changesets/cli`) erfasst. Jeder Pull Request mit Auswirkung auf ein Paket enthält eine Changeset-Datei (Paket, SemVer-Stufe, Text). Beim Release erzeugt Changesets die Versionen und das `CHANGELOG.md` je Paket.

## 5. Veröffentlichung (npmjs.org, privat)

| ID | Prio | Anforderung |
|----|------|-------------|
| FW-REL-D30 | M | Registry ist **npmjs.org** mit der Organisation `csb`. Alle Pakete sind privat (`"publishConfig": { "access": "restricted" }`). |
| FW-REL-D31 | M | Veröffentlicht wird ausschließlich aus der CI-Pipeline des Hauptzweigs, nie manuell von Entwicklerrechnern. |
| FW-REL-D32 | M | Veröffentlicht wird der Build-Ordner (`dist/<paket>`), nicht der Quellordner. Das Skript prüft, ob die Version bereits in der Registry existiert, und überspringt unveränderte Pakete. |
| FW-REL-D33 | M | Das npm-Token ist ein **Granular Access Token** mit Schreibrecht nur auf `@csb/*` und wird als geheime CI-Variable (`NPM_TOKEN`) gespeichert. Konsumierende Pipelines erhalten nur Lese-Tokens. |
| FW-REL-D34 | S | Jede Veröffentlichung erzeugt einen Git-Tag je Paket (z. B. `@csb/core@1.2.0`) und einen Release-Eintrag. |
| FW-REL-D35 | K | npm-Provenance (`npm publish --provenance`), sofern die gewählte CI dies unterstützt. |

`.npmrc` im Framework- und im App-Repository (Token nur als Variable):

```ini
@csb:registry=https://registry.npmjs.org/
//registry.npmjs.org/:_authToken=${NPM_TOKEN}
```

### 5.1 Ablauf der Pipeline

1. **Pull Request:** `npm ci` → Lint → CSS-only-Prüfung → Unit-Tests → `build:all` → API-Report-Vergleich → Prüfung, ob ein Changeset vorhanden ist.
2. **Merge in den Hauptzweig:** Changesets erzeugt einen Pull Request „Version Packages“.
3. **Merge des Version-PR:** `build:all` → `npm publish` je geändertem Paket aus `dist/` → Git-Tags.

## 6. Einbindung in eine Anwendung

```bash
npm install @csb/core @csb/i18n @csb/notifications @csb/auth @csb/ui @csb/pwa @csb/print
npm install -D @csb/testing @csb/eslint-config @csb/tsconfig
```

```ts
// app.config.ts (Beispiel, Namen verbindlich gemäß Paketdokumenten)
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding()),
    provideCsbCore({
      config: { sources: [newFormatSource, legacySettingsSource], schema: appConfigSchema },
      apiUrl: environment.apiUrl,
    }),
    provideCsbI18n({ fallbackLanguage: 'de_DE', languages: () => enabledLanguages() }),
    provideCsbNotifications(),
    provideCsbAuth({ mode: () => inject(ConfigService).config().auth.mode, legacy: legacyAuthOptions, oidc: oidcOptions }),
    provideCsbUi({ navigation: NAVIGATION }),
    provideCsbPwa({ enabled: !isDevMode() }),
  ],
};
```

Globale Styles in `angular.json` der App:

```json
"styles": [
  "node_modules/@csb/ui/styles/theme.css",
  "node_modules/@csb/print/styles/print.css",
  "src/styles.css"
]
```

| ID | Prio | Anforderung |
|----|------|-------------|
| FW-REL-D40 | M | Jedes Paket ist einzeln installierbar (bis auf die in seinen `peerDependencies` genannten `@csb`-Pakete). Nicht installierte optionale Pakete dürfen keine Laufzeitfehler auslösen. |
| FW-REL-D41 | M | Fachlogik und fachliche Konfiguration liegen in der App, z. B. OrderMatrix-Flags, `settings.json`-Adapter und API-Modelle. Sie werden über die Erweiterungspunkte der Pakete eingehängt. |
| FW-REL-D42 | S | Lokale Entwicklung gegen eine unveröffentlichte Framework-Version über `npm pack` und Installation des Tarballs oder `npm link`; dokumentiert im Framework-README. |
| FW-REL-D43 | S | Renovate oder Dependabot im App-Repository für `@csb/*`-Updates (gruppiert). |

## 7. Offene Fragen

1. CI-System des Framework-Repositorys: Azure Pipelines (wie die App) oder GitHub Actions?
2. Name des Repositorys und Zugriffsrechte (wer darf veröffentlichen, wer darf lesen)?
3. Private Pakete erfordern einen kostenpflichtigen Organisationsplan auf npmjs.org. Ist er vorhanden, und ist der Organisationsname `csb` verfügbar?
4. Test-Runner (Specs.md Abschnitt 10, Frage 3): Die Entscheidung gilt verbindlich auch für das Framework.
