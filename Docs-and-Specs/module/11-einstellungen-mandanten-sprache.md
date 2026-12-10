# Modul Einstellungen, Mandanten und Sprache (E)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 3.2 / 3.4 / 4.12 / 12.11.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Das Modul stellt die Laufzeitkonfiguration (`assets/settings.json`) bereit, mit der ein einziger Build für mehrere Kunden/Mandanten betrieben wird (API-URL, Branding, Mandanten, Feature-Flags, Sprachen). Es umfasst außerdem die Sprachauswahl und das Laden der Übersetzungen sowie die Benutzereinstellungsseite `/settings`. Die bestehende `settings.json` muss unverändert lauffähig bleiben (E-5); eine neue, versionierte Konfiguration darf ergänzt werden.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [settings.service.ts](../../app/core/settings/settings.service.ts#L11) | Service | Lädt `../../assets/settings.json` per HTTP und cacht das Ergebnis im Feld `settings`. |
| [settings.model.ts](../../app/core/settings/settings.model.ts#L3) | Model | `Settings`, `LoginCompanySettings`, `QMSettings`, `Branding`. |
| [languageConfiguration.model.ts](../../app/core/languageConfiguration.model.ts#L1) | Model | Sprach-Flags (`LanguageConfiguration`). |
| [settings.json](../../assets/settings.json#L1) | Konfiguration | Auslieferungsbeispiel mit allen Keys. |
| [app.config.ts](../../app/app.config.ts#L6) | Service | Lädt `env.json` und `config.<env>.json` – **nirgends registriert/verwendet** (toter Code). |
| [env.json](../../env.json#L1), [config.development.json](../../config.development.json#L1) | Konfiguration | Umgebungsdateien für `AppConfig`; nicht in den Build-Assets ([angular-cli.json#L9-L13](../../../angular-cli.json#L9)). |
| [environment.ts](../../environments/environment.ts#L6), [environment.prod.ts](../../environments/environment.prod.ts#L1) | Build-Environment | Nur `production`-Flag. |
| [settings.component.ts](../../app/settings/settings.component.ts#L9) / [.html](../../app/settings/settings.component.html#L1) | Component | Benutzereinstellung „Auswahlbox in der Matrix einschalten“. |
| [settings.module.ts](../../app/settings/settings.module.ts#L7) | NgModule | Deklariert `SettingsComponent`. |
| [language.component.ts](../../app/language/component/language.component.ts#L16) / [.html](../../app/language/component/language.component.html#L1) | Component | Sprachauswahl (Dropdown mit Flaggen). |
| [language.service.ts](../../app/language/services/language.service.ts#L9) | Service | Liefert `settings.language`. |
| [language.model.ts](../../app/language/models/language.model.ts#L1) | Model | `LanguageModel { name, iso, flag }`. |
| [language.module.ts](../../app/language/language.module.ts#L10) | NgModule | ngx-bootstrap-/ngx-dropdown-Einbindung. |
| [translation.service.ts](../../app/translation/translation.service.ts#L7) | Service | Ermittelt Startsprache aus dem Browser, Wrapper um ngx-translate. |
| [translation.module.ts](../../app/translation/translation.module.ts#L8) | NgModule | `TranslateHttpLoader` auf `./assets/i18n/<lang>.json` ([#L32-L34](../../app/translation/translation.module.ts#L32)). |
| [app.component.ts](../../app/app.component.ts#L53) | Component (Teil) | Branding (Titel, Favicon), Timer-Reset-Registrierung. |
| [csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L38) | Service (Teil) | Liest `apiUrl` vor jedem Request. |

### 2.2 Routen und Guards

| Route | Komponente | Guards | Beleg |
|-------|------------|--------|-------|
| `settings` | SettingsComponent | `AuthGuard`, `MaintenanceGuard` | [app-routing.module.ts#L23](../../app/app-routing.module.ts#L23) |

Es gibt keinen Menüpunkt oder Link auf `/settings` (nur per URL erreichbar). Die Sprachauswahl ist keine Route, sondern Teil des Headers ([header.component.html#L103](../../app/header/header.component.html#L103)).

### 2.3 Steuernde Konfiguration (settings.json) – vollständige Key-Tabelle

Legende „Default“: Der Altcode setzt **keine** Defaultwerte. Ein fehlender Key ist `undefined` und wirkt bei booleschen Flags wie `false`. Abweichungen sind vermerkt.

| Key | Typ | Beispielwert ([settings.json](../../assets/settings.json#L1)) | Verhalten bei Fehlen | Wirkung | Ausgewertet in (Beleg) |
|-----|-----|---------------------------|----------------------|---------|-----------------|
| `apiUrl` | string (mit `/` am Ende) | `"http://srvweb3:60009/server/api/"` ([L2](../../assets/settings.json#L2)) | URL beginnt mit `undefined` → alle API-Aufrufe scheitern | Präfix aller API-Requests | [csbhttpclient.service.ts#L41](../../app/core/csbhttpclient.service.ts#L41), [#L52](../../app/core/csbhttpclient.service.ts#L52) |
| `companyName` | string (HTML-Entity erlaubt) | `"&#169; CSB-System"` ([L3](../../assets/settings.json#L3)) | ohne Wirkung | **nicht ausgewertet** (nur `loginCompanies[].companyName` wird verwendet) | – (Modell [settings.model.ts#L5](../../app/core/settings/settings.model.ts#L5)) |
| `loginCompanies` | Array | 2 Einträge ([L4-L13](../../assets/settings.json#L4)) | leere Firmenauswahl; Login nur mit `lastCompany > 0` | Mandantenauswahl im Login | [login.component.ts#L37-L64](../../app/authentication/login/login.component.ts#L37) |
| `loginCompanies[].company` | number | `1`, `2` | – | `companyKey` beim Login, `lastCompany` | [login.component.html#L53](../../app/authentication/login/login.component.html#L53), [login.component.ts#L82](../../app/authentication/login/login.component.ts#L82) |
| `loginCompanies[].companyName` | string | `"CSB"`, `"CSB2"` | – | Anzeigename in der Auswahl | [login.component.html#L53](../../app/authentication/login/login.component.html#L53) |
| `branding` | Objekt | ([L14-L17](../../assets/settings.json#L14)) | Branding wird übersprungen | Titel und Favicon | [app.component.ts#L55-L69](../../app/app.component.ts#L55) |
| `branding.iconUri` | string (URL) | `"./favicon.ico"` | – | `<link rel="icon">` | [app.component.ts#L68](../../app/app.component.ts#L68) |
| `branding.name` | string | `"Ordermatrix"` | – | `document.title` | [app.component.ts#L59](../../app/app.component.ts#L59) |
| `imprintUrl` | string (URL) | `"#"` ([L18](../../assets/settings.json#L18)) | ohne Wirkung | **nicht ausgewertet** | – ([settings.model.ts#L10](../../app/core/settings/settings.model.ts#L10)) |
| `privacyUrl` | string (URL) | `"#"` ([L19](../../assets/settings.json#L19)) | ohne Wirkung | **nicht ausgewertet** | – ([settings.model.ts#L11](../../app/core/settings/settings.model.ts#L11)) |
| `biUrl` | string (URL) | `""` ([L20](../../assets/settings.json#L20)) | **Link wird angezeigt** (`undefined !== ''`) | Menüpunkt „BI“ (externer Link) | [header.component.ts#L50](../../app/header/header.component.ts#L50), [header.component.html#L77-L79](../../app/header/header.component.html#L77) |
| `comKey` | number | `4` ([L21](../../assets/settings.json#L21)) | `undefined` im Request | Kommunikationsschlüssel beim Anlegen einer Reklamation | [claims.service.ts#L163](../../app/claims/shared/claims.service.ts#L163) |
| `qmSettings` | Objekt | ([L22-L29](../../assets/settings.json#L22)) | **Laufzeitfehler** beim Zugriff auf `.costCenter` | QM-Einstellungen für Reklamationen | [claims.service.ts#L92](../../app/claims/shared/claims.service.ts#L92) |
| `qmSettings.costCenter` | number | `29` | – | Kostenstelle für QM-Stichproben-Abfrage | [claims.service.ts#L92](../../app/claims/shared/claims.service.ts#L92), [#L99](../../app/claims/shared/claims.service.ts#L99) |
| `qmSettings.testInstructions` | number[] | `[1, 2, 3]` | ohne Wirkung | **nicht ausgewertet** | – ([settings.model.ts#L47](../../app/core/settings/settings.model.ts#L47)) |
| `showOverHangingRock` | boolean | `true` ([L30](../../assets/settings.json#L30)) | aus | Menü/Kachel „Sonderverkauf“ (`ordermatrix-view/2`) | [header.component.ts#L51](../../app/header/header.component.ts#L51), [home.component.ts#L46](../../app/home/home.component.ts#L46) |
| `showClaims` | boolean | `true` ([L31](../../assets/settings.json#L31)) | aus | Menü/Kachel Reklamationen (und Archiv-Kachel, Bug) | [header.component.ts#L52](../../app/header/header.component.ts#L52), [home.component.ts#L47](../../app/home/home.component.ts#L47) |
| `showMails` | boolean | `true` ([L32](../../assets/settings.json#L32)) | aus | Mail-Button im Header, Mail-Abruf | [header.component.ts#L53](../../app/header/header.component.ts#L53), [header-mail-button.component.ts#L33](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L33) |
| `showReport` | boolean | `true` ([L33](../../assets/settings.json#L33)) | ohne Wirkung | **nicht ausgewertet** (Specs I-1 setzt Wirkung voraus) | – ([settings.model.ts#L17](../../app/core/settings/settings.model.ts#L17)) |
| `reportUrl` | string (URL) | `"http://mz3198srv3:8892/biclient/analysis"` ([L34](../../assets/settings.json#L34)) | Request an `undefined` | Ziel des Analysis-Calls (POST + Hash-Navigation) | [analysis-call.service.ts#L67-L72](../../app/analysis-call/services/analysis-call.service.ts#L67), gelesen in [home.component.ts#L49](../../app/home/home.component.ts#L49) |
| `showLastRow` | boolean | `true` ([L35](../../assets/settings.json#L35)) | aus | Zusatzzeile je Artikel (Marge, Preise, Texte) in der Matrix | [divsmatrix.html#L270](../../app/ordermatrix/matrix/divsmatrix.html#L270), [#L283](../../app/ordermatrix/matrix/divsmatrix.html#L283), [#L369](../../app/ordermatrix/matrix/divsmatrix.html#L369) |
| `editQuantityInBasket` | boolean | `true` ([L36](../../assets/settings.json#L36)) | aus | Mengen im Warenkorb änderbar | [basket.component.html#L36](../../app/ordermatrix/basket/basket.component.html#L36), [#L54](../../app/ordermatrix/basket/basket.component.html#L54), [#L105](../../app/ordermatrix/basket/basket.component.html#L105) |
| `showCompactMatrix` | boolean | `false` ([L37](../../assets/settings.json#L37)) | aus | Kompakte Matrix (`matrix-wolf`) und Endpunkt `getordermatrix2` | [divsmatrix.html#L178](../../app/ordermatrix/matrix/divsmatrix.html#L178), [#L418](../../app/ordermatrix/matrix/divsmatrix.html#L418), [ordermatrix.service.ts#L170](../../app/ordermatrix/shared/ordermatrix.service.ts#L170) |
| `deactivateSessionRequest` | boolean | `true` ([L38](../../assets/settings.json#L38)) | **Polling aktiv** (`!undefined`) | `true` unterdrückt `pagestatus` (Session-Check/Wartung) | [login.component.ts#L41](../../app/authentication/login/login.component.ts#L41), [header.component.ts#L61](../../app/header/header.component.ts#L61), [#L79](../../app/header/header.component.ts#L79) |
| `showPromotionItems` | boolean | `true` ([L39](../../assets/settings.json#L39)) | aus | Menü/Kachel „Werbeartikel“ | [header.component.ts#L54](../../app/header/header.component.ts#L54), [home.component.ts#L50](../../app/home/home.component.ts#L50) |
| `pagedMatrixMaxItems` | number | `10` ([L40](../../assets/settings.json#L40)) | keine Paginierung | Artikel je Seite in der Matrix; `0` = keine Paginierung | [matrix.component.ts#L385](../../app/ordermatrix/matrix/matrix.component.ts#L385), [#L484](../../app/ordermatrix/matrix/matrix.component.ts#L484), [divsmatrix.html#L76](../../app/ordermatrix/matrix/divsmatrix.html#L76), [#L85](../../app/ordermatrix/matrix/divsmatrix.html#L85) |
| `showBasketButton` | boolean | `true` ([L41](../../assets/settings.json#L41)) | aus | Menü „Warenkorb“, Warenkorb-Aktualisierung nach Speichern | [header.component.ts#L55](../../app/header/header.component.ts#L55), [matrix.component.ts#L690](../../app/ordermatrix/matrix/matrix.component.ts#L690) |
| `showTimer` | boolean | `false` ([L42](../../assets/settings.json#L42)) | aus | Restzeit-Anzeige; Voraussetzung für Timer-Reset | [header.component.ts#L57](../../app/header/header.component.ts#L57), [app.component.ts#L74](../../app/app.component.ts#L74) |
| `resetTimerOnActivity` | boolean | `false` ([L43](../../assets/settings.json#L43)) | aus | Ablaufzeit bei Aktivität verlängern (nur mit `showTimer`) | [app.component.ts#L74-L80](../../app/app.component.ts#L74) |
| `hideBreadCrumbsInMatrix` | boolean | `false` ([L44](../../assets/settings.json#L44)) | Breadcrumb sichtbar | Blendet Breadcrumb in der Matrix aus und zeigt stattdessen eine Schaltfläche | [divsmatrix.html#L6](../../app/ordermatrix/matrix/divsmatrix.html#L6), [#L23](../../app/ordermatrix/matrix/divsmatrix.html#L23) |
| `hideBottomMatrixNavigation` | boolean | `true` ([L45](../../assets/settings.json#L45)) | untere Navigation sichtbar | Blendet die untere Matrix-Navigation aus | [divsmatrix.html#L432-L435](../../app/ordermatrix/matrix/divsmatrix.html#L432), [#L498](../../app/ordermatrix/matrix/divsmatrix.html#L498) |
| `showSetDeadlineButton` | boolean | `false` ([L46](../../assets/settings.json#L46)) | aus | Schaltfläche „Bestelltermin setzen“ | [divsmatrix.html#L168](../../app/ordermatrix/matrix/divsmatrix.html#L168) |
| `showMinOrderDate` | boolean | `false` ([L47](../../assets/settings.json#L47)) | aus | Mindestbestelldatum in Katalog und Matrix | [catalogs.component.html#L34](../../app/ordermatrix/catalogs/catalogs.component.html#L34), [divsmatrix.html#L150](../../app/ordermatrix/matrix/divsmatrix.html#L150) |
| `fastSearchIsActive` | boolean | `true` ([L48](../../assets/settings.json#L48)) | aus | Schnellsuche im Katalog | [catalogswithitems.component.ts#L37](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L37) |
| `showItemHostNo` | boolean | `true` ([L49](../../assets/settings.json#L49)) | aus | Host-Artikelnummer unter der Bezeichnung | [divsmatrix.html#L247](../../app/ordermatrix/matrix/divsmatrix.html#L247), [search-matrix.component.html#L34](../../app/ordermatrix/itemsearch/search-matrix.component.html#L34), [matrix-wolf.component.html#L51](../../app/ordermatrix/matrix/matrix-wolf.component.html#L51) |
| `showArchive` | boolean | `true` ([L50](../../assets/settings.json#L50)) | aus | Menü/Kachel „Archiv“ | [header.component.ts#L56](../../app/header/header.component.ts#L56), [home.component.ts#L48](../../app/home/home.component.ts#L48) |
| `showCalendarWeekCombobox` | boolean | `true` ([L51](../../assets/settings.json#L51)) | aus | Kalenderwochen-Dropdown in der Matrix | [divsmatrix.html#L42](../../app/ordermatrix/matrix/divsmatrix.html#L42), [#L453](../../app/ordermatrix/matrix/divsmatrix.html#L453) |
| `saveWithoutShowingNextGroup` | boolean | `true` ([L52](../../assets/settings.json#L52)) | aus | Zusätzliche Aktion „Speichern“ ohne Wechsel zur nächsten Gruppe | [divsmatrix.html#L61](../../app/ordermatrix/matrix/divsmatrix.html#L61), [#L472](../../app/ordermatrix/matrix/divsmatrix.html#L472) |
| `showForgotPassword` | boolean | `true` ([L53](../../assets/settings.json#L53)) | aus (Initialwert `true` wird überschrieben) | Link „Passwort vergessen?“ | [login.component.ts#L38](../../app/authentication/login/login.component.ts#L38) |
| `language` | Objekt (23 boolesche Keys) | ([L54-L78](../../assets/settings.json#L54)) | **Laufzeitfehler** in der Sprachauswahl (`languages.german` auf `undefined`) | Freischaltung der Sprachen | [language.service.ts#L24-L26](../../app/language/services/language.service.ts#L24), [language.component.ts#L79-L151](../../app/language/component/language.component.ts#L79) |

**Sprach-Keys (`language.*`)** – Zuordnung im Altcode:

| Key | settings.json | ISO / i18n-Datei | Flagge | Anzeigename | Beleg Auswertung |
|-----|---------------|------------------|--------|-------------|------------------|
| `german` | `true` ([L57](../../assets/settings.json#L57)) | `de_DE` | `de` | Deutsch | [language.component.ts#L81](../../app/language/component/language.component.ts#L81) |
| `english_us` | `true` ([L59](../../assets/settings.json#L59)) | `en_US` | `us` | English | [#L84](../../app/language/component/language.component.ts#L84) |
| `english_gb` | `true` ([L58](../../assets/settings.json#L58)) | `en_GB` | `en` | English | [#L87](../../app/language/component/language.component.ts#L87) |
| `french` | `true` ([L62](../../assets/settings.json#L62)) | `fr_FR` | `fr` | français | [#L90](../../app/language/component/language.component.ts#L90) |
| `italian` | `true` ([L65](../../assets/settings.json#L65)) | `it_IT` | `it` | italiano | [#L93](../../app/language/component/language.component.ts#L93) |
| `spanish` | `true` ([L60](../../assets/settings.json#L60)) | `es_ES` | `es` | español | [#L96](../../app/language/component/language.component.ts#L96) |
| `russian` | `false` ([L73](../../assets/settings.json#L73)) | `ru_RU` | `ru` | русский | [#L99](../../app/language/component/language.component.ts#L99) |
| `polish` | `false` ([L70](../../assets/settings.json#L70)) | `pl_PL` | `pl` | polski | [#L102](../../app/language/component/language.component.ts#L102) |
| `dutch` | `true` ([L69](../../assets/settings.json#L69)) | `nl_NL` | `nl` | Nederlands | [#L105](../../app/language/component/language.component.ts#L105) |
| `romanian` | `true` ([L72](../../assets/settings.json#L72)) | `ro_RO` | `ro` | româna | [#L108](../../app/language/component/language.component.ts#L108) |
| `portuguese` | `true` ([L71](../../assets/settings.json#L71)) | `pt_PT` | `pt` | português | [#L111](../../app/language/component/language.component.ts#L111) |
| `czech` | `false` ([L56](../../assets/settings.json#L56)) | `cs_CZ` | `cz` | ceština | [#L114](../../app/language/component/language.component.ts#L114) |
| `slovak` | `false` ([L74](../../assets/settings.json#L74)) | `sk_SK` | `sk` | slovencina | [#L117](../../app/language/component/language.component.ts#L117) |
| `croatian` | `false` ([L63](../../assets/settings.json#L63)) | `hr_HR` | `hr` | hrvatski | [#L120](../../app/language/component/language.component.ts#L120) |
| `slovenian` | `false` ([L75](../../assets/settings.json#L75)) | `sl_SI` | `sl` | slovenšcina | [#L123](../../app/language/component/language.component.ts#L123) |
| `macedonian` | `false` ([L68](../../assets/settings.json#L68)) | `mk_MK` | `mk` | македонски јазик | [#L126](../../app/language/component/language.component.ts#L126) |
| `bulgarian` | `false` ([L55](../../assets/settings.json#L55)) | `bg_BG` | `bg` | български | [#L129](../../app/language/component/language.component.ts#L129) |
| `latvian` | `false` ([L67](../../assets/settings.json#L67)) | `lv_LV` | `lv` | latviešu | [#L132](../../app/language/component/language.component.ts#L132) |
| `turkish` | `false` ([L76](../../assets/settings.json#L76)) | `tr_TR` | `tr` | Türkçe | [#L135](../../app/language/component/language.component.ts#L135) |
| `hungarian` | `false` ([L64](../../assets/settings.json#L64)) | `hu_HU` | `hu` | magyar | [#L138](../../app/language/component/language.component.ts#L138) |
| `finnish` | `true` ([L61](../../assets/settings.json#L61)) | `fi_FI` | `fi` | suomi | [#L141](../../app/language/component/language.component.ts#L141) |
| `korean` | `true` ([L66](../../assets/settings.json#L66)) | `ko_KR` | `kr` | Korean | [#L144](../../app/language/component/language.component.ts#L144) |
| `greek` | `true` ([L77](../../assets/settings.json#L77)) | `el_GR` | `gr` | Greek | [#L147](../../app/language/component/language.component.ts#L147) |
| `lithuanian` | – (nur im Modell, [languageConfiguration.model.ts#L15](../../app/core/languageConfiguration.model.ts#L15)) | (`lt_LT.json` vorhanden) | (`lt.png` vorhanden) | – | **nicht ausgewertet** |

Im Beispiel sind 12 Sprachen aktiv. `greek` steht in `settings.json`, fehlt aber im TypeScript-Modell ([languageConfiguration.model.ts](../../app/core/languageConfiguration.model.ts#L1)); `lithuanian` steht im Modell, fehlt aber in `settings.json` und in der Sprachliste.

**Übersetzungsdateien** (`src/assets/i18n/`, 30 Dateien): `bg_BG`, `cs_CZ`, `da_DK`, `de_DE`, `el_GR`, `en_GB`, `en_US`, `es_ES`, `fi_FI`, `fr_FR`, `hr_HR`, `hu_HU`, `it_IT`, `ko_KR`, `lt_LT`, `lv_LV`, `mk_MK`, `nb_NO`, `nl_NL`, `pl_PL`, `pt_PT`, `ro_RO`, `ru_RU`, `sk_SK`, `sl_SI`, `sr_Cyrl_RS`, `sr_Latn_RS`, `sv_SE`, `tr_TR`, `zh_CN`. Davon sind 7 nicht über `language` auswählbar: `da_DK`, `lt_LT`, `nb_NO`, `sr_Cyrl_RS`, `sr_Latn_RS`, `sv_SE`, `zh_CN` (werden nur bei passender Browsersprache automatisch geladen). Specs 3.4 nennt 31 Dateien; im Repository liegen 30.

**Flaggen** (`src/assets/images/flags/*.png`): `bg, cs, cz, de, en, es, fi, fr, gr, hr, hu, it, kr, lt, lv, mk, nl, pl, pt, ro, ru, sk, sl, tr, us`.

**Weitere Konfigurationsdateien:**

| Datei | Inhalt | Verwendung |
|-------|--------|------------|
| [src/env.json](../../env.json#L1) | `{ "env": "development" }` | nur durch toten `AppConfig` ([app.config.ts#L36](../../app/app.config.ts#L36)) |
| [src/config.development.json](../../config.development.json#L1) | `apiUrl` (interner Host), `debugging` | nur durch toten `AppConfig` ([app.config.ts#L46-L50](../../app/app.config.ts#L46)) |
| `src/assets/config.*.json` | nicht vorhanden | – |
| [environment.ts](../../environments/environment.ts#L6) | `production: false` | keine fachliche Konfiguration |

**Benutzerspezifische Einstellungen (localStorage):** `matrix-combobox` (boolean als String) – siehe E-F09.

## 3. Funktionen

### E-F01 Laufzeitkonfiguration laden

- **Auslöser:** erster Aufruf von `SettingsService.getSettings()` (u. a. `AppComponent` [app.component.ts#L54](../../app/app.component.ts#L54), jeder HTTP-Request [csbhttpclient.service.ts#L38](../../app/core/csbhttpclient.service.ts#L38)).
- **Ablauf:**
  1. Ist `settings` gesetzt, wird es synchron per `Observable.of` geliefert ([settings.service.ts#L21-L24](../../app/core/settings/settings.service.ts#L21)).
  2. Sonst `GET ../../assets/settings.json` (relativ zur Seite), Ergebnis ungeprüft in `settings` speichern ([#L8](../../app/core/settings/settings.service.ts#L8), [#L26-L29](../../app/core/settings/settings.service.ts#L26)).
- **API:** statische Datei `assets/settings.json`.
- **Geschäftsregeln:** Keine Validierung, keine Defaultwerte, keine Typkonvertierung. Gleichzeitige Erstaufrufe laden die Datei mehrfach (kein `shareReplay`). Die Datei wird nicht explizit am Cache vorbei geladen. Annahme: Browser-Cache kann nach einem Kunden-Update alte Einstellungen liefern.
- **Fehlerfälle:** Fehlt die Datei oder ist sie ungültiges JSON, schlagen alle abhängigen Streams fehl; es gibt **keine Fehlerseite** (leere/teilweise Oberfläche).
- **Beleg:** [settings.service.ts](../../app/core/settings/settings.service.ts#L11).

### E-F02 API-Basis-URL

- **Auslöser:** jeder API-Request.
- **Ablauf:** `apiUrl + relativer Pfad` ([csbhttpclient.service.ts#L41](../../app/core/csbhttpclient.service.ts#L41), [#L52](../../app/core/csbhttpclient.service.ts#L52)).
- **Geschäftsregeln:** `apiUrl` muss mit `/` enden; die Pfade beginnen ohne `/`.
- **Beleg:** [csbhttpclient.service.ts#L37-L55](../../app/core/csbhttpclient.service.ts#L37).

### E-F03 Branding

- **Auslöser:** Start der Anwendung.
- **Ablauf:** Bei vorhandenem `branding`: `document.title = branding.name`; vorhandenen `<link rel~="icon">` suchen oder anlegen und `href = branding.iconUri` setzen ([app.component.ts#L53-L70](../../app/app.component.ts#L53)).
- **Geschäftsregeln:** Das Logo im Header/Login kommt **nicht** aus der Konfiguration, sondern fest aus `assets/images/company_brand.png` per CSS ([styles.scss#L78-L83](../../styles.scss#L78)). Ein kundenspezifisches Logo erfordert den Austausch dieser Datei.
- **Beleg:** [app.component.ts#L53-L70](../../app/app.component.ts#L53).

### E-F04 Feature-Flags auswerten

- **Auslöser:** Aufbau der jeweiligen Komponente.
- **Ablauf:** Jede Komponente abonniert `getSettings()` und kopiert die benötigten Flags in eigene Felder (z. B. [header.component.ts#L49-L58](../../app/header/header.component.ts#L49), [home.component.ts#L45-L51](../../app/home/home.component.ts#L45)) oder greift im Template direkt auf `settings.<flag>` zu (z. B. [divsmatrix.html#L42](../../app/ordermatrix/matrix/divsmatrix.html#L42)). Teilweise wird synchron auf `settingsService.settings` zugegriffen, das noch `undefined` sein kann ([header.component.ts#L61](../../app/header/header.component.ts#L61), [ordermatrix.service.ts#L170](../../app/ordermatrix/shared/ordermatrix.service.ts#L170)).
- **Geschäftsregeln:** Vollständige Wirkung je Flag siehe Tabelle 2.3. Änderungen an `settings.json` wirken erst nach Neuladen der Seite.
- **Beleg:** siehe Tabelle 2.3.

### E-F05 Mandanten

- **Auslöser:** Login und Reklamationsmodul.
- **Ablauf:** `loginCompanies` bestimmt die Auswahl im Login (Modul A, A-F01). Der gewählte `company`-Wert wird als `companyKey` gesendet und als `lastCompany` gespeichert ([authentication.service.ts#L41](../../app/authentication/shared/authentication.service.ts#L41), [#L66](../../app/authentication/shared/authentication.service.ts#L66)). `comKey` und `qmSettings.costCenter` werden nur im Reklamationsmodul verwendet ([claims.service.ts#L92](../../app/claims/shared/claims.service.ts#L92), [#L163](../../app/claims/shared/claims.service.ts#L163)).
- **Geschäftsregeln:** Annahme: Ein „Mandant“ im Sinne von Specs 12.11 (Kunde mit eigener Konfiguration) entspricht einer eigenen Auslieferung mit eigener `settings.json`; `loginCompanies` sind Lager/Firmen innerhalb einer Auslieferung.
- **Beleg:** [login.component.ts#L36-L64](../../app/authentication/login/login.component.ts#L36).

### E-F06 Sprachauswahl

- **Auslöser:** Header (immer sichtbar) ([header.component.html#L103](../../app/header/header.component.html#L103)).
- **Ablauf:**
  1. Startanzeige: Flaggenkürzel der aktuellen Sprache (`en_US` → `us`, `en_GB` → `en`, sonst die ersten zwei Zeichen) in Großbuchstaben plus Flaggenbild ([language.component.ts#L68-L77](../../app/language/component/language.component.ts#L68), [language.component.html#L2](../../app/language/component/language.component.html#L2)).
  2. `settings.language` laden und für jedes `true`-Flag den Eintrag aus der festen Liste (23 Sprachen) in fester Reihenfolge übernehmen ([language.component.ts#L22-L45](../../app/language/component/language.component.ts#L22), [#L78-L152](../../app/language/component/language.component.ts#L78)).
  3. Dropdown mit Flagge und Name ([language.component.html#L3-L7](../../app/language/component/language.component.html#L3)).
  4. Auswahl: `translate.use(iso)`, danach Event `language_languageChanged` mit ISO-Code (Footer lädt neu) ([language.component.ts#L153-L160](../../app/language/component/language.component.ts#L153)).
- **API:** statisch `assets/i18n/<iso>.json`.
- **Geschäftsregeln:** Die Auswahl wird **nicht** gespeichert; nach Neuladen gilt wieder die Browsersprache. Die Sprache wirkt nicht auf `LOCALE_ID` (fest `de-DE`, [app.module.ts#L71](../../app/app.module.ts#L71)) und damit nicht auf Datums-/Zahlenformate.
- **Fehlerfälle:** Fehlt `language`, entsteht ein Laufzeitfehler ([language.component.ts#L81](../../app/language/component/language.component.ts#L81)).
- **Beleg:** [language.component.ts](../../app/language/component/language.component.ts#L16).

### E-F07 Startsprache aus dem Browser ermitteln

- **Auslöser:** Erzeugung von `TranslationService` und erneut im `AppComponent` ([translation.service.ts#L10-L14](../../app/translation/translation.service.ts#L10), [app.component.ts#L39](../../app/app.component.ts#L39)).
- **Ablauf:** `navigator.language`: bei `en-US`, `en-GB` oder Länge > 2 wird `-` durch `_` ersetzt (z. B. `de-DE` → `de_DE`); sonst `xx` → `xx_XX` (z. B. `de` → `de_DE`). Ergebnis als Default- und aktive Sprache ([translation.service.ts#L16-L28](../../app/translation/translation.service.ts#L16)).
- **Geschäftsregeln:** Nicht in `language` freigeschaltete Sprachen werden trotzdem verwendet, wenn der Browser sie meldet.
- **Fehlerfälle:** Für Browsersprachen ohne Datei (z. B. `en` → `en_EN`, `de-AT` → `de_AT`, `cs` → `cs_CS`) gibt es keinen Fallback, da die Default-Sprache identisch ist; die Oberfläche zeigt dann die i18n-Keys.
- **Beleg:** [translation.service.ts#L16-L28](../../app/translation/translation.service.ts#L16).

### E-F08 Übersetzungen laden und anwenden

- **Auslöser:** Sprachwechsel bzw. Start.
- **Ablauf:** ngx-translate mit `TranslateHttpLoader` auf `./assets/i18n/<lang>.json` ([translation.module.ts#L11-L17](../../app/translation/translation.module.ts#L11), [#L32-L34](../../app/translation/translation.module.ts#L32)); Zugriff in Templates per `translate`-Pipe/-Direktive, im Code per `instant()` ([translation.service.ts#L37-L39](../../app/translation/translation.service.ts#L37)).
- **Geschäftsregeln:** `TranslationModule` stellt `TranslateService`/`TranslateStore` in jedem importierenden Modul neu bereit ([translation.module.ts#L23-L27](../../app/translation/translation.module.ts#L23)); laut Kommentar Grund für die Deaktivierung von Lazy Loading ([app-routing.module.ts#L14-L19](../../app/app-routing.module.ts#L14)).
- **Beleg:** [translation.module.ts](../../app/translation/translation.module.ts#L8).

### E-F09 Benutzereinstellung „Auswahlbox in der Matrix“

- **Auslöser:** Route `/settings` (nur per URL).
- **Ablauf:** Checkbox „Auswahlbox in der Matrix einschalten“ (fest deutsch) liest/schreibt `localStorage['matrix-combobox']` ([settings.component.html#L1-L6](../../app/settings/settings.component.html#L1), [settings.component.ts#L14-L24](../../app/settings/settings.component.ts#L14)). Die Matrix bietet dieselbe Checkbox direkt an und schaltet damit zwischen zwei Eingabevarianten ([matrix.component.ts#L117-L118](../../app/ordermatrix/matrix/matrix.component.ts#L117), [#L806](../../app/ordermatrix/matrix/matrix.component.ts#L806), [divsmatrix.html#L127-L128](../../app/ordermatrix/matrix/divsmatrix.html#L127), [#L293](../../app/ordermatrix/matrix/divsmatrix.html#L293), [#L332](../../app/ordermatrix/matrix/divsmatrix.html#L332)).
- **API:** keine.
- **Geschäftsregeln:** Die Einstellung ist geräte-, nicht benutzerbezogen und wird beim Logout nicht gelöscht. Die Seite zeigt **keine** Konfigurationswerte an (abweichend von Specs E-4).
- **Beleg:** [settings.component.ts](../../app/settings/settings.component.ts#L9).

### E-F10 Umgebungskonfiguration `AppConfig` (toter Code)

- **Auslöser:** keiner – `AppConfig` ist in keinem Modul als Provider registriert und wird nirgends injiziert (nur Definition in [app.config.ts#L6](../../app/app.config.ts#L6)).
- **Ablauf (falls aktiv):** `env.json` lesen, bei `production`/`development` `config.<env>.json` laden ([app.config.ts#L34-L78](../../app/app.config.ts#L34)).
- **Geschäftsregeln:** Wird nicht übernommen; ersetzt durch E-D02/E-D03.
- **Beleg:** [app.config.ts](../../app/app.config.ts#L6).

## 4. Datenmodelle

**Settings** ([settings.model.ts#L3-L38](../../app/core/settings/settings.model.ts#L3)) – Feldliste siehe Tabelle 2.3 (alle 33 Top-Level-Keys des Modells). Unterobjekte:

| Modell | Feld | Typ | Bedeutung |
|--------|------|-----|-----------|
| `LoginCompanySettings` ([#L40](../../app/core/settings/settings.model.ts#L40)) | `company` | number | Mandanten-/Lagerschlüssel |
| | `companyName` | string | Anzeigename |
| `QMSettings` ([#L45](../../app/core/settings/settings.model.ts#L45)) | `costCenter` | number | Kostenstelle QM |
| | `testInstructions` | number[] | Prüfanweisungen (ungenutzt) |
| `Branding` ([#L50](../../app/core/settings/settings.model.ts#L50)) | `iconUri` | string | Favicon-URL |
| | `name` | string | Anwendungsname/Titel |
| `LanguageConfiguration` ([languageConfiguration.model.ts](../../app/core/languageConfiguration.model.ts#L1)) | 23 Sprach-Keys | boolean | siehe Sprachtabelle (Modell enthält `lithuanian`, nicht `greek`) |
| `LanguageModel` ([language.model.ts](../../app/language/models/language.model.ts#L1)) | `name`, `iso`, `flag` | string | Eintrag der Sprachliste |

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET (statisch) | `assets/settings.json` | – | `Settings` | [settings.service.ts#L26](../../app/core/settings/settings.service.ts#L26) |
| GET (statisch) | `assets/i18n/<iso>.json` | Sprache | Schlüssel/Text | [translation.module.ts#L33](../../app/translation/translation.module.ts#L33) |
| GET (statisch) | `assets/images/flags/<flag>.png` | Flagge | Bild | [language.component.html#L5](../../app/language/component/language.component.html#L5) |
| GET (statisch, tot) | `env.json`, `config.<env>.json` | – | Objekt | [app.config.ts#L36](../../app/app.config.ts#L36) |

Keine Backend-API.

## 6. Zustände und Fehlerbehandlung

- **Laden:** Keine Startanzeige; Komponenten rendern, bevor die Konfiguration da ist (Flags `undefined`).
- **Fehler:** Fehlende/ungültige `settings.json` → keine Meldung, Anwendung funktionslos. Fehlende Sprachdatei → i18n-Keys sichtbar. Fehlende Flagge → defektes Bild.
- **Offline (Neu, PWA):** `settings.json` und i18n-Dateien sind Teil des Caches (PWA-8), werden aber mit Strategie „Network first“ geladen, damit Kundenänderungen sofort wirken.

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| E-D01 | M | `ConfigService` lädt die Konfiguration **vor** dem Start (`provideAppInitializer`), stellt sie als schreibgeschütztes Signal (`config()`) und typisiert bereit. Kein Zugriff auf eine noch nicht geladene Konfiguration möglich. | E-1, E-F01 |
| E-D02 | M | Ladereihenfolge: (1) `assets/config.json` (neues Format, optional), (2) Fallback `assets/settings.json` (Altformat). Beide Requests mit `cache: 'no-store'` bzw. Cache-Buster. | E-5, Specs 3.2, E-F01 |
| E-D03 | M | Altformat-Adapter bildet **alle** Keys aus Tabelle 2.3 inkl. `language.*` (auch `greek`) und `lithuanian` (optional) auf das neue Modell ab; unbekannte Keys werden ignoriert und als Warnung protokolliert. | E-1, E-3, E-5 |
| E-D04 | M | Validierung (Schema/Typprüfung) mit Defaultwerten: boolesche Flags `false`, `pagedMatrixMaxItems` `0`, `biUrl`/`reportUrl`/`imprintUrl`/`privacyUrl` `""`, `loginCompanies` `[]`, `language` = nur `german: true`, `deactivateSessionRequest` **`false`** (Altverhalten: Polling aktiv bei Fehlen). Pflicht ist nur `apiUrl` (sofern nicht über Build-Environment gesetzt). | E-5, E-6 |
| E-D05 | M | Fehlt die Konfiguration oder ist sie ungültig (kein JSON, `apiUrl` fehlt, falscher Typ), erscheint eine statische Fehlerseite „Konfiguration konnte nicht geladen werden“ mit Detailangabe (Datei/Key) und „Erneut versuchen“; keine leere Seite. | E-6 |
| E-D06 | M | `apiUrl`-Priorität: neues Format > `settings.json` > Build-Environment (`environment.apiUrl`). Fehlender Schrägstrich am Ende wird ergänzt. | Specs 3.2, E-F02 |
| E-D07 | M | Branding: `branding.name` → `document.title`, Toolbar-Titel und (über Build-/Deploy-Schritt oder dynamisches Manifest) `name`/`short_name`; `branding.iconUri` → Favicon. Neues Format erlaubt zusätzlich `logoUri` und Theme-Farben (CSS Custom Properties / Material-Theme); Fallback auf `assets/images/company_brand.png`. | E-2, PWA-1, E-F03 |
| E-D08 | M | Feature-Flags über `FeatureFlagService` (`isEnabled('showClaims')`) und `featureFlagGuard`; Tests je Flag (Specs 9 Kriterium 8). | E-1, E-F04 |
| E-D09 | M | `showReport` wird ausgewertet (Einstiegspunkt „Auswertung“ nur bei `true` und gesetztem `reportUrl`); `imprintUrl`/`privacyUrl` als Footer-Links (bei Wert `#` oder leer ausgeblendet). `companyName` als Copyright-Text im Footer (HTML-Entities erlaubt, sanitisiert). Annahme: Diese Erweiterungen sind abwärtskompatibel, da die Keys bereits existieren. | E-1, I-1, N-8 |
| E-D10 | M | Sprachliste als Datenkonstante (Key, ISO, Flagge/Kürzel, Eigenname mit korrekten Diakritika); angezeigt werden nur freigeschaltete Sprachen in fester Reihenfolge. Auswahl über `MatMenu`/`MatSelect` mit Kürzel und Namen; Flaggen optional (Barrierefreiheit: Name immer sichtbar). | E-3, N-7, E-F06 |
| E-D11 | M | Startsprache: (1) gespeicherte Benutzerwahl (`localStorage.language`), (2) Browsersprache, gemappt auf eine **freigeschaltete** Sprache (Sprachfamilie, z. B. `de-AT` → `de_DE`, `en` → `en_GB`/`en_US`), (3) erste freigeschaltete Sprache, (4) `de_DE`. Fallback-Sprache für fehlende Keys: `de_DE`. | Specs 3.4, E-F07 |
| E-D12 | M | Sprachwechsel ohne Neuladen; setzt zusätzlich Locale für Datum/Zahl/Währung (`LOCALE_ID` dynamisch bzw. Locale-Signal für Pipes) und `<html lang>`. | Specs 3.4, E-F06 |
| E-D13 | M | i18n-Dateien `assets/i18n/*.json` werden unverändert übernommen (Keys kompatibel). Library-Entscheidung: ngx-translate (aktuelle Version) oder Transloco; Angular-i18n (Build-Zeit) ist ungeeignet, da Wechsel ohne Neuladen gefordert. | Specs 3.4, E-F08 |
| E-D14 | S | Einstellungsseite `/settings` (im Benutzer-Menü verlinkt): Abschnitt „Persönlich“ mit `MatSlideToggle` „Auswahlbox in der Matrix“ (Key `matrix-combobox`, kompatibel) und Sprache; Abschnitt „Konfiguration“ (nur lesend) mit aktiven Flags, Version, API-Ziel ohne Zugangsdaten, Quelle (`config.json`/`settings.json`). | E-4, E-F09 |
| E-D15 | M | Keine internen Hostnamen in ausgelieferten Beispieldateien; `settings.json` im Repository als Vorlage mit Platzhaltern bzw. relative `apiUrl`. `env.json`/`config.development.json`/`AppConfig` entfallen. | Specs 2.3 Nr. 1, E-F10 |
| E-D16 | M | Unit-Tests: Adapter (alle Keys, fehlende Keys, falsche Typen, unbekannte Keys), Ladereihenfolge/Fallback, Fehlerseite, Sprachermittlung. | Specs 3.5, 9 |
| E-D17 | M | Neue optionale Keys für die Anmeldung über OIDC/Keycloak: `auth.mode` und `auth.oidc` (neues Format) bzw. `authMode` und `oidc` (in `settings.json`, vom alten Client ignoriert). Ohne diese Keys gilt das bisherige Verfahren. | A-10, E-5, [01-authentifizierung.md](01-authentifizierung.md#713-konfiguration) |

### 7.1 Kompatibilitätskonzept

**Ziel:** Bestehende Kundendateien `assets/settings.json` laufen ohne Änderung (E-5); neue Funktionen können über eine optionale neue Datei konfiguriert werden (Specs 3.2, offene Frage 11 – Empfehlung: neue Datei mit Fallback).

1. **Dateien und Reihenfolge**

   | Priorität | Datei | Format | Pflicht |
   |-----------|-------|--------|---------|
   | 1 | `assets/config.json` | neues Format mit `"schemaVersion": 1` | nein |
   | 2 | `assets/settings.json` | Altformat (unverändert, Tabelle 2.3) | ja, wenn 1 fehlt |
   | 3 | Build-Environment | nur `apiUrl` | nein |

   Antwortet `config.json` mit 404, wird ohne Fehlermeldung `settings.json` geladen. Ist `config.json` vorhanden, aber ungültig, erscheint die Fehlerseite (kein stiller Fallback, damit Fehlkonfiguration auffällt). Optional: `config.json` darf `"extends": "settings.json"` angeben; dann werden beide Dateien gemischt (Werte aus `config.json` überschreiben).

2. **Neues Modell (Vorschlag, gruppiert)**

   ```json
   {
     "schemaVersion": 1,
     "api": { "url": "https://…/server/api/" },
     "branding": { "name": "Ordermatrix", "iconUri": "./favicon.ico", "logoUri": "assets/images/company_brand.png", "primaryColor": "#0075bf", "copyright": "&#169; CSB-System" },
     "legal": { "imprintUrl": "", "privacyUrl": "" },
     "auth": { "mode": "legacy", "loginCompanies": [ { "company": 1, "companyName": "CSB" } ], "showForgotPassword": true, "deactivateSessionRequest": true, "showTimer": false, "resetTimerOnActivity": false, "oidc": null },
     "features": { "showOverHangingRock": true, "showClaims": false, "showMails": true, "showReport": false, "showPromotionItems": true, "showBasketButton": true, "showArchive": true },
     "matrix": { "showLastRow": true, "showCompactMatrix": false, "pagedMatrixMaxItems": 10, "hideBreadCrumbsInMatrix": false, "hideBottomMatrixNavigation": true, "showSetDeadlineButton": false, "showMinOrderDate": false, "fastSearchIsActive": true, "showItemHostNo": true, "showCalendarWeekCombobox": true, "saveWithoutShowingNextGroup": true, "editQuantityInBasket": true },
     "links": { "biUrl": "", "reportUrl": "" },
     "claims": { "comKey": 4, "qmSettings": { "costCenter": 29, "testInstructions": [1, 2, 3] } },
     "languages": { "enabled": ["de_DE", "en_GB", "en_US"], "default": "de_DE" }
   }
   ```

   Annahme: Gruppierung und Namen sind ein Vorschlag; verbindlich ist nur, dass jeder Alt-Key eine eindeutige Abbildung hat.

3. **Mapping Altformat → neues Modell** (Adapter `fromLegacySettings()`)

   | Alt-Key | Neuer Pfad |
   |---------|-----------|
   | `apiUrl` | `api.url` |
   | `companyName` | `branding.copyright` |
   | `branding.name` / `branding.iconUri` | `branding.name` / `branding.iconUri` |
   | `imprintUrl` / `privacyUrl` | `legal.imprintUrl` / `legal.privacyUrl` (`"#"` → leer) |
   | `loginCompanies`, `showForgotPassword`, `deactivateSessionRequest`, `showTimer`, `resetTimerOnActivity` | `auth.*` (gleicher Name) |
   | `authMode` (neu, optional) | `auth.mode` (`legacy`, falls nicht gesetzt) |
   | `oidc` (neu, optional) | `auth.oidc` (Felder siehe [01-authentifizierung.md](01-authentifizierung.md#713-konfiguration)) |
   | `showOverHangingRock`, `showClaims`, `showMails`, `showReport`, `showPromotionItems`, `showBasketButton`, `showArchive` | `features.*` |
   | `showLastRow`, `showCompactMatrix`, `pagedMatrixMaxItems`, `hideBreadCrumbsInMatrix`, `hideBottomMatrixNavigation`, `showSetDeadlineButton`, `showMinOrderDate`, `fastSearchIsActive`, `showItemHostNo`, `showCalendarWeekCombobox`, `saveWithoutShowingNextGroup`, `editQuantityInBasket` | `matrix.*` |
   | `biUrl`, `reportUrl` | `links.*` |
   | `comKey`, `qmSettings` | `claims.*` |
   | `language.<name> = true` | `languages.enabled[]` (über Sprachtabelle 2.3 auf ISO gemappt, Reihenfolge der Sprachliste) |

   Intern arbeitet die Anwendung ausschließlich mit dem neuen Modell. Zusätzlich wird für Übergangszwecke eine Funktion `toLegacySettings()` bereitgestellt (Tests: Roundtrip Alt → Neu → Alt ergibt dieselben Werte für alle bekannten Keys).

4. **Validierung**
   - Typprüfung je Key (boolean, number ≥ 0, string, Array, Objekt). Strings `"true"`/`"false"` werden **nicht** stillschweigend konvertiert, sondern als Fehler gemeldet. Annahme: Bestehende Kundendateien verwenden echte JSON-Booleans wie das Beispiel.
   - Fehlende Keys → Default (E-D04) + Konsolenwarnung im Entwicklungsmodus.
   - Unbekannte Keys → ignoriert (Specs 3.2).
   - Fehler (Pflicht-Key fehlt, Typfehler, ungültiges JSON) → Fehlerseite (E-D05) mit Liste der fehlerhaften Keys.
   - URL-Werte werden als URL geprüft; `#` und `""` bedeuten „nicht gesetzt“.
   - `auth.mode` muss `legacy`, `oidc` oder `both` sein. Bei `oidc`/`both` sind `auth.oidc.issuer` (HTTPS-URL, außer `localhost`) und `auth.oidc.clientId` Pflicht; ein `clientSecret` wird abgelehnt.

5. **Fehlerseite**
   - Statische, von der Konfiguration unabhängige Komponente (keine i18n-Abhängigkeit von der Konfiguration; Texte Deutsch + Englisch nach Browsersprache).
   - Inhalt: Titel, kurze Beschreibung, betroffene Datei/Keys (nur technische Namen, keine Werte), Schaltfläche „Erneut versuchen“ (lädt neu), Hinweis „Bitte wenden Sie sich an Ihren Administrator“.
   - Auch als PWA im Standalone-Modus erreichbar (Teil der App-Shell).

6. **Deployment:** Ein Build, Kundenkonfiguration nur über Austausch von `assets/settings.json` bzw. `assets/config.json` und `assets/custom/*` (Footer). Der Service Worker cacht diese Dateien nicht dauerhaft (Strategie „freshness“).

**Framework-Bausteine:** `@csb/core` (`ConfigService` mit Quellen, Adaptern und Schema, Konfigurations-Fehlerseite, `API_URL`, `FeatureFlagService`, `featureFlagGuard`), `@csb/ui` (`ThemeService` für Branding), `@csb/ui/layout` (`csb-language-menu`, `csb-section`), `@csb/ui/forms` (`csb-toggle`), `@csb/ui/display` (`csb-property-list`), `@csb/i18n` (`LanguageStore`, Startsprache, Locale), `@csb/pwa` (Manifest-Branding). Konfigurationsmodell, `settings.json`-Adapter und Flag-Liste bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|--------------------|----------------------|------------------------|
| Sprachauswahl | `MatMenu` in der Toolbar: Kürzel + Flagge, Liste mit Namen | wie Desktop | im Drawer/Benutzer-Menü, Liste als Vollbild-Dialog bei > 8 Sprachen |
| Einstellungsseite | zweispaltig (Persönlich / Konfiguration) | einspaltig, Abschnitte als `MatExpansionPanel` | einspaltig, Panels, Touch-Ziele ≥ 44 px |
| Konfigurations-Fehlerseite | zentrierte Karte max. 600 px | zentrierte Karte | volle Breite |

## 9. Abnahmekriterien

1. Die im Repository vorhandene `settings.json` (alle Keys aus Tabelle 2.3) wird ohne Änderung geladen; alle Flags wirken wie im Altsystem (Tests je Flag).
2. Ist zusätzlich eine gültige `assets/config.json` vorhanden, hat sie Vorrang; fehlt sie (404), wird ohne Meldung `settings.json` verwendet.
3. Fehlt jede Konfiguration, ist sie kein gültiges JSON oder fehlt `apiUrl`, erscheint die Fehlerseite statt einer leeren Seite.
4. Unbekannte Keys in beiden Formaten führen nicht zu einem Fehler.
5. Ein fehlender boolescher Key wirkt wie `false`; ein fehlender `language`-Block führt nicht zu einem Fehler (Deutsch verfügbar).
6. `branding.name` erscheint im Browser-Titel, `branding.iconUri` als Favicon.
7. Es werden genau die Sprachen mit `true` angeboten (Beispiel: 12), inklusive Griechisch.
8. Die gewählte Sprache bleibt nach Neuladen erhalten; eine Browsersprache ohne Übersetzungsdatei führt zu einer sinnvollen Fallback-Sprache, nie zu sichtbaren i18n-Keys.
9. Sprachwechsel ändert auch Datums- und Zahlenformate ohne Neuladen.
10. Ein Wechsel der Konfigurationsdatei (anderer Kunde) ändert Branding, Flags und Sprachen ohne Neubau (Specs 12.11).

## 10. Auffälligkeiten im Altcode

1. **Keine Fehlerbehandlung/Validierung** der Konfiguration; fehlende Datei → funktionslose Oberfläche ([settings.service.ts#L26-L29](../../app/core/settings/settings.service.ts#L26)).
2. **Mehrfaches Laden**: parallele Erstaufrufe laden `settings.json` mehrfach (kein `shareReplay`); Konsolenausgaben bei jedem Aufruf ([settings.service.ts#L22](../../app/core/settings/settings.service.ts#L22), [#L25](../../app/core/settings/settings.service.ts#L25)).
3. **Ungenutzte Keys**: `companyName`, `imprintUrl`, `privacyUrl`, `showReport`, `qmSettings.testInstructions` werden nirgends ausgewertet (Tabelle 2.3).
4. **Modell und Datei inkonsistent**: `greek` fehlt im Modell, `lithuanian` fehlt in Datei und Sprachliste ([languageConfiguration.model.ts#L15](../../app/core/languageConfiguration.model.ts#L15), [settings.json#L77](../../assets/settings.json#L77)).
5. **Bug – Flaggenkürzel**: `setDefaultFlag` liefert für Koreanisch `ko` und Griechisch `el`, es existieren nur `kr.png`/`gr.png` → defektes Bild ([language.component.ts#L75](../../app/language/component/language.component.ts#L75)); Tschechisch nutzt je nach Weg `cs` oder `cz`.
6. **Bug – Browsersprache**: `en` → `en_EN`, `de-AT` → `de_AT` usw. ohne Datei und ohne Fallback ([translation.service.ts#L17-L26](../../app/translation/translation.service.ts#L17)); nicht freigeschaltete Sprachen werden trotzdem aktiv.
7. **Sprachwahl nicht persistent**, `LOCALE_ID` fest `de-DE` ([app.module.ts#L71](../../app/app.module.ts#L71)).
8. **Fehlerhafte Eigennamen**: „româna“, „ceština“, „slovencina“, „slovenšcina“ (fehlende Diakritika), „Korean“/„Greek“ englisch ([language.component.ts#L32-L45](../../app/language/component/language.component.ts#L32)).
9. **Laufzeitfehler bei fehlenden Blöcken**: `language` ([language.component.ts#L81](../../app/language/component/language.component.ts#L81)), `qmSettings` ([claims.service.ts#L92](../../app/claims/shared/claims.service.ts#L92)).
10. **Synchroner Zugriff** auf `settingsService.settings` vor dem Laden ([header.component.ts#L61](../../app/header/header.component.ts#L61), [ordermatrix.service.ts#L170](../../app/ordermatrix/shared/ordermatrix.service.ts#L170)).
11. **Sicherheit/Betrieb – interne Hostnamen** in [settings.json#L2](../../assets/settings.json#L2), [#L34](../../assets/settings.json#L34), [config.development.json#L2](../../config.development.json#L2).
12. **Toter Code**: `AppConfig` mit `env.json`/`config.development.json` (nie registriert, Dateien nicht in Assets; `case 'default'` statt `default:` [app.config.ts#L53](../../app/app.config.ts#L53)); `TranslationService.currentLang`/`setCurrentLang` ungenutzt ([translation.service.ts#L9](../../app/translation/translation.service.ts#L9), [#L34-L36](../../app/translation/translation.service.ts#L34)); `LanguageService.channelPrefix`/`eventConstants` ungenutzt ([language.service.ts#L11-L15](../../app/language/services/language.service.ts#L11)); auskommentiertes `getSelected` ([language.component.ts#L166-L180](../../app/language/component/language.component.ts#L166)).
13. **Doppelte Initialisierung** der Übersetzung (Service-Konstruktor und `AppComponent`) ([translation.service.ts#L12](../../app/translation/translation.service.ts#L12), [app.component.ts#L39](../../app/app.component.ts#L39)); mehrfache `TranslateService`-Instanzen durch Modul-Provider ([translation.module.ts#L23-L27](../../app/translation/translation.module.ts#L23)).
14. **Einstellungsseite** ohne Navigation, hart codierter Text, Wert wird als String `"true"`/`"false"` gespeichert ([settings.component.html#L4](../../app/settings/settings.component.html#L4), [settings.component.ts#L23](../../app/settings/settings.component.ts#L23)).
15. **Logo nicht konfigurierbar** (fest `company_brand.png` per CSS) ([styles.scss#L78-L83](../../styles.scss#L78)).

## 11. Offene Fragen

1. Neues Konfigurationsformat: eigene Datei `assets/config.json` (Empfehlung) oder neue Keys in `settings.json` (Specs 10 Frage 11)?
2. Sollen die ungenutzten Keys (`companyName`, `imprintUrl`, `privacyUrl`, `showReport`, `testInstructions`) künftig ausgewertet werden (E-D09) oder weiterhin ignoriert?
3. Sollen die 7 nicht auswählbaren Übersetzungen (`da_DK`, `lt_LT`, `nb_NO`, `sr_Cyrl_RS`, `sr_Latn_RS`, `sv_SE`, `zh_CN`) im neuen Format auswählbar werden? Specs nennt 31 Dateien, vorhanden sind 30.
4. Soll die Sprachwahl benutzerbezogen (Backend) oder gerätebezogen (localStorage) gespeichert werden?
5. Welche Branding-Werte (Logo, Farben) je Mandant sind vorgesehen (Specs 10 Frage 5)?
6. Darf eine ungültige `config.json` auf `settings.json` zurückfallen, oder ist die Fehlerseite gewünscht (Empfehlung: Fehlerseite)?
7. Bleibt `deactivateSessionRequest` bei Fehlen „aktiv“ (Altverhalten: Polling) oder soll der Default künftig `true` sein?
8. Soll die Benutzereinstellung `matrix-combobox` an den Benutzer gebunden werden (Key mit Benutzername) oder gerätebezogen bleiben?
