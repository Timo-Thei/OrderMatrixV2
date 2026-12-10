# Modul Authentifizierung und Sitzung (A)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.1 / 12.1.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Das Modul regelt den Zugang zur Anwendung: Anmeldung mit Benutzername, Passwort und Firma (Mandant/Lager), Abmeldung, Schutz der Routen, Mitsenden des Bearer-Tokens, zentrale Reaktion auf abgelaufene Sitzungen (HTTP 401/403), die clientseitige Sitzungsuhr sowie die Passwortfunktionen „Passwort vergessen“, „Passwort ändern“ und „Passwort über Link setzen“.

**Neu in der Angular-22-Version:** Zusätzlich zur bisherigen Anmeldung (Benutzername/Passwort gegen `account/login`) ist eine Anmeldung über **OpenID Connect (OIDC)** möglich, mit **Keycloak** als Referenz-Identity-Provider. Das Verfahren wird je Installation konfiguriert (Abschnitt 7.1). Ohne neue Konfiguration bleibt das bisherige Verfahren aktiv.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [authentication.module.ts](../../app/authentication/authentication.module.ts#L15) | NgModule | Deklariert Login, Logout, LogoutRedirect, PasswordAdmin; stellt `AuthenticationService` bereit ([L27-L29](../../app/authentication/authentication.module.ts#L27)). |
| [authentication-routing.module.ts](../../app/authentication/authentication-routing.module.ts#L13) | Routing | Kindrouten unter `auth`. |
| [authentication.component.ts](../../app/authentication/authentication.component.ts#L8) / [.html](../../app/authentication/authentication.component.html#L1) | Component | Rahmen mit `<router-outlet>`, keine Logik. |
| [login.component.ts](../../app/authentication/login/login.component.ts#L19) / [.html](../../app/authentication/login/login.component.html#L1) | Component | Anmeldemaske, Mandantenauswahl, Fehlermeldungen. |
| [logout.component.ts](../../app/authentication/logout/logout.component.ts#L13) / [.html](../../app/authentication/logout/logout.component.html#L1) | Component | Abmelde-Schaltfläche im Header, navigiert zu `auth/logoutredirect`. |
| [logoutredirect.component.ts](../../app/authentication/logoutredirect/logoutredirect.component.ts#L14) | Component | Führt beim Erzeugen `AuthenticationService.logout()` aus. |
| [password-admin.component.ts](../../app/authentication/password-admin/password-admin.component.ts#L18) / [.html](../../app/authentication/password-admin/password-admin.component.html#L1) | Component | „Passwort vergessen“, „Passwort ändern“, „Passwort über Link setzen“. |
| [authentication.service.ts](../../app/authentication/shared/authentication.service.ts#L13) | Service | Login, Logout, Seitenstatus, Infotext, Passwort-APIs, Login-Zustand. |
| [forgotPassword.model.ts](../../app/authentication/shared/forgotPassword.model.ts#L1), [password.model.ts](../../app/authentication/shared/password.model.ts#L1), [page-status.model.ts](../../app/authentication/shared/page-status.model.ts#L1), [login.model.ts](../../app/shared/model/login.model.ts#L1) | Model | Datenmodelle (Abschnitt 4). |
| [auth.guard.ts](../../app/core/auth.guard.ts#L5) | Guard | Lässt Route nur zu, wenn `currentUser` im `localStorage` existiert. |
| [password-admin.guard.ts](../../app/core/password-admin.guard.ts#L5) | Guard | Lässt Link-Route nur für **nicht** angemeldete Benutzer zu. |
| [csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L16) | Service (HTTP-Wrapper) | Basis-URL, Header, Bearer-Token, 401/403-Behandlung. |
| [header.component.ts](../../app/header/header.component.ts#L110) | Component (Teil) | Sitzungsuhr, Ablaufprüfung, Seitenstatus-Polling. |
| [app.component.ts](../../app/app.component.ts#L72) | Component (Teil) | Timer-Reset bei Benutzeraktivität. |
| [basecontroller.ts](../../app/common/basecontroller.ts#L5) | Basisklasse | Liest `currentUser` aus dem `localStorage` in `authentificationData`. |

### 2.2 Routen und Guards

| Route | Komponente | Guards | Beleg |
|-------|------------|--------|-------|
| `auth` (Lazy, `loadChildren`) | AuthenticationModule | `MaintenanceGuard` | [app-routing.module.ts#L22](../../app/app-routing.module.ts#L22) |
| `auth` (leer) | LoginComponent | `MaintenanceGuard` | [authentication-routing.module.ts#L18](../../app/authentication/authentication-routing.module.ts#L18) |
| `auth/logout` | LogoutComponent | – | [#L19](../../app/authentication/authentication-routing.module.ts#L19) |
| `auth/logoutredirect` | LogoutRedirectComponent | – | [#L20](../../app/authentication/authentication-routing.module.ts#L20) |
| `auth/password-admin` | PasswordAdminComponent | – | [#L21](../../app/authentication/authentication-routing.module.ts#L21) |
| `auth/password-admin/:user/:pw` | PasswordAdminComponent | `PasswordAdminGuard` | [#L22](../../app/authentication/authentication-routing.module.ts#L22) |
| `home/password-admin/:user/:pw` | Redirect auf `auth/password-admin/:user/:pw` | – | [app-routing.module.ts#L11](../../app/app-routing.module.ts#L11) |

- `AuthGuard` prüft nur, ob `localStorage.currentUser` existiert; sonst Navigation nach `/auth` ([auth.guard.ts#L9-L16](../../app/core/auth.guard.ts#L9)). Gültigkeit oder Ablauf des Tokens wird nicht geprüft.
- `PasswordAdminGuard` gibt `true` zurück, wenn **kein** `currentUser` existiert; angemeldete Benutzer werden nach `/home` umgeleitet ([password-admin.guard.ts#L9-L18](../../app/core/password-admin.guard.ts#L9)).
- `MaintenanceGuard` gibt immer `true` zurück, die Prüfung ist auskommentiert ([maintenance.guard.ts#L18-L27](../../app/core/maintenance.guard.ts#L18)).
- Das `AuthenticationModule` wird zusätzlich **eager** im `AppModule` importiert ([app.module.ts#L48](../../app/app.module.ts#L48)). Dadurch werden die `auth`-Kindrouten bereits beim Start registriert. Annahme: Die eager registrierte Route `auth` greift vor der Lazy-Route aus `app-routing.module.ts`, sodass der `MaintenanceGuard` auf der Lazy-Route praktisch nie wirkt.

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `loginCompanies` | `{company:number, companyName:string}[]` | Auswahlliste „Firma/Lager“ im Login; bei genau einem Eintrag wird die Liste ausgeblendet und dieser Mandant gesetzt ([login.component.ts#L37-L64](../../app/authentication/login/login.component.ts#L37)). |
| `showForgotPassword` | boolean | Zeigt den Link „Passwort vergessen?“ in der Login-Maske ([login.component.ts#L38](../../app/authentication/login/login.component.ts#L38), [login.component.html#L57](../../app/authentication/login/login.component.html#L57)). Die Route `auth/password-admin` ist unabhängig davon immer erreichbar. |
| `deactivateSessionRequest` | boolean | `false`: Seitenstatus `pagestatus` wird beim Login-Aufbau, beim Header-Aufbau und danach alle 60 s abgefragt ([login.component.ts#L41](../../app/authentication/login/login.component.ts#L41), [header.component.ts#L61](../../app/header/header.component.ts#L61), [#L78-L82](../../app/header/header.component.ts#L78)). |
| `showTimer` | boolean | Zeigt die Restzeit der Sitzung im Header ([header.component.html#L94-L98](../../app/header/header.component.html#L94)); Voraussetzung für `resetTimerOnActivity` ([app.component.ts#L74](../../app/app.component.ts#L74)). |
| `resetTimerOnActivity` | boolean | Setzt bei `mousedown`, `keydown`, `touchstart` den Ablaufzeitpunkt neu ([app.component.ts#L78-L80](../../app/app.component.ts#L78)). Nur wirksam, wenn auch `showTimer` aktiv ist. |
| `apiUrl` | string | Basis-URL aller API-Aufrufe ([csbhttpclient.service.ts#L41](../../app/core/csbhttpclient.service.ts#L41), [#L52](../../app/core/csbhttpclient.service.ts#L52)). |
| `comKey`, `branding` | number / object | In Specs 12.1 genannt, werden im Authentifizierungsmodul **nicht** ausgewertet (`comKey` nur in Claims, `branding` in `AppComponent`, siehe [11-einstellungen-mandanten-sprache.md](11-einstellungen-mandanten-sprache.md)). |

Alle Keys bleiben kompatibel (E-5).

## 3. Funktionen

### A-F01 Anmeldemaske und Mandantenauswahl anzeigen

- **Auslöser:** Route `auth` (auch über `AuthGuard`-Umleitung).
- **Ablauf:**
  1. `authentificationData` wird auf das `loginModel` des Service gesetzt ([login.component.ts#L33](../../app/authentication/login/login.component.ts#L33)).
  2. Einstellungen werden geladen; `loginCompanies` und `showForgotPassword` werden übernommen, `componentIsLoaded`/`componentIsLoadedSubject` auf `true` gesetzt ([#L36-L40](../../app/authentication/login/login.component.ts#L36)).
  3. Bei `deactivateSessionRequest = false` wird `pagestatus` abgefragt ([#L41-L43](../../app/authentication/login/login.component.ts#L41)), siehe A-F09.
  4. Genau ein Mandant: Auswahl ausblenden, Mandant vorbelegen ([#L49-L51](../../app/authentication/login/login.component.ts#L49)).
  5. Mehrere Mandanten: Auswahl anzeigen; ist noch kein Mandant gesetzt (`company == 0`), wird ein Platzhalter-Eintrag „Lager auswählen“ (Wert 0) vorangestellt ([#L52-L63](../../app/authentication/login/login.component.ts#L52)).
  6. In `ngOnInit` wird der zuletzt verwendete Mandant aus `localStorage.lastCompany` vorbelegt ([#L68-L75](../../app/authentication/login/login.component.ts#L68)).
  7. Die Maske zeigt Benutzername, Passwort, optional Firma, optional Link „Passwort vergessen?“ (`href="/#/auth/password-admin"`), Schaltfläche „Anmelden“, Fehlermeldung und Ladeanzeige „Anmeldung wird verarbeitet!“ ([login.component.html#L22-L79](../../app/authentication/login/login.component.html#L22)).
  8. Die Maske ist ausgeblendet, solange `maintenanceMode` aktiv ist ([login.component.html#L1](../../app/authentication/login/login.component.html#L1)).
- **API:** keine (nur `pagestatus`, siehe A-F09).
- **Geschäftsregeln:** „Anmelden“ ist deaktiviert, solange Benutzername oder Passwort leer sind ([login.component.html#L64](../../app/authentication/login/login.component.html#L64)). Die Platzhaltertexte „Benutzername eingeben“ / „Passwort eingeben“ sind fest auf Deutsch ([#L23](../../app/authentication/login/login.component.html#L23), [#L38](../../app/authentication/login/login.component.html#L38)).
- **Fehlerfälle:** Fehlt `loginCompanies`, wird die Auswahl leer angezeigt ([#L45-L47](../../app/authentication/login/login.component.ts#L45)).
- **Beleg:** [login.component.ts#L28-L75](../../app/authentication/login/login.component.ts#L28), [login.component.html](../../app/authentication/login/login.component.html#L1).

### A-F02 Anmelden

- **Auslöser:** Absenden des Formulars ([login.component.html#L10](../../app/authentication/login/login.component.html#L10)).
- **Ablauf:**
  1. Nur wenn `company > 0`; sonst wird lediglich `error` geleert, es erfolgt keine Meldung ([login.component.ts#L78](../../app/authentication/login/login.component.ts#L78), [#L108-L110](../../app/authentication/login/login.component.ts#L108)).
  2. `isLoading = true`, Aufruf `AuthenticationService.login()` ([#L80-L82](../../app/authentication/login/login.component.ts#L80)).
  3. Service speichert `userName` vorab im `localStorage` ([authentication.service.ts#L38](../../app/authentication/shared/authentication.service.ts#L38)) und sendet den Login-Request ([#L40-L41](../../app/authentication/shared/authentication.service.ts#L40)).
  4. Aus der Antwort werden `access_token`, `expires`, `expires_in` und `Webpage` gelesen und im `localStorage` abgelegt ([#L43-L57](../../app/authentication/shared/authentication.service.ts#L43)).
  5. Mit Token: neues `LoginModel` (`userName`, `isAuth = true`, `company`) als `currentUser` sowie `lastCompany` speichern, `isAuthorizedSubject.next(true)` ([#L59-L70](../../app/authentication/shared/authentication.service.ts#L59)).
  6. Erfolg → Navigation nach `home` ([login.component.ts#L85-L88](../../app/authentication/login/login.component.ts#L85)).
- **API:** `POST account/login`, Body `{ userName, password, companyKey, isAuth: false, termsOfService: false }` ([authentication.service.ts#L41](../../app/authentication/shared/authentication.service.ts#L41)). Antwortfelder: `access_token`, `expires`, `expires_in`, `Webpage`.
- **Geschäftsregeln:** Das Feld heißt im Code `access_token`; gespeichert wird es unter dem Storage-Key `auth_token` ([#L43](../../app/authentication/shared/authentication.service.ts#L43), [#L57](../../app/authentication/shared/authentication.service.ts#L57)).
- **Fehlerfälle** (Originaltexte aus [de_DE.json](../../assets/i18n/de_DE.json#L38)):
  - Antwort ohne Token → `UserNamePasswordWrong`: „Benutzername oder Passwort ist falsch!“ ([login.component.ts#L90](../../app/authentication/login/login.component.ts#L90), [de_DE.json#L38](../../assets/i18n/de_DE.json#L38)).
  - HTTP **903** → `NoLicence`: „Fehler: Keine Lizenz verfügbar“ ([login.component.ts#L95-L96](../../app/authentication/login/login.component.ts#L95), [de_DE.json#L1263](../../assets/i18n/de_DE.json#L1263)).
  - HTTP 500–599 → `ServerErrorLogin`: „Server-Fehler: Login konnte nicht ausgeführt werden!“ ([#L98-L99](../../app/authentication/login/login.component.ts#L98), [de_DE.json#L1122](../../assets/i18n/de_DE.json#L1122)).
  - Sonstige Fehler (inkl. 401) → `LogOnError`: „Anmeldefehler“ ([#L101-L102](../../app/authentication/login/login.component.ts#L101), [de_DE.json#L27](../../assets/i18n/de_DE.json#L27)). Annahme: Bei 401/403 greift zusätzlich die globale Behandlung in A-F05 und lädt die Seite neu.
- **Beleg:** [login.component.ts#L77-L112](../../app/authentication/login/login.component.ts#L77), [authentication.service.ts#L36-L75](../../app/authentication/shared/authentication.service.ts#L36).

### A-F03 Zugriffsschutz für Routen

- **Auslöser:** Navigation auf geschützte Routen (`home`, `ordermatrix`, `settings`, `orders`, `claims`, `archive`).
- **Ablauf:** `AuthGuard.canActivate()` prüft `localStorage.getItem('currentUser')`; fehlt der Eintrag → `/auth` ([auth.guard.ts#L9-L16](../../app/core/auth.guard.ts#L9)).
- **API:** keine.
- **Geschäftsregeln:** Verwendung u. a. in [app-routing.module.ts#L10](../../app/app-routing.module.ts#L10), [#L13](../../app/app-routing.module.ts#L13), [#L23](../../app/app-routing.module.ts#L23).
- **Fehlerfälle:** Ein abgelaufenes Token wird nicht erkannt; erst der nächste API-Aufruf mit 401/403 löst A-F05 aus.
- **Beleg:** [auth.guard.ts](../../app/core/auth.guard.ts#L9).

### A-F04 Bearer-Token und Standard-Header an jeden Request

- **Auslöser:** Jeder Aufruf über `CSBHttpClientService` (`get`, `post`, `put`, `delete`).
- **Ablauf:**
  1. Einstellungen laden, `apiUrl` als Präfix ([csbhttpclient.service.ts#L38-L41](../../app/core/csbhttpclient.service.ts#L38), [#L52](../../app/core/csbhttpclient.service.ts#L52)).
  2. Header setzen: `Content-Type: application/json`, `If-Modified-Since: Mon, 26 Jul 1997 05:00:00 GMT`, `Cache-Control: no-cache`, `Pragma: no-cache`, `Access-Control-Allow-Origin: *` ([#L43-L48](../../app/core/csbhttpclient.service.ts#L43)).
  3. Ist `localStorage.auth_token` gesetzt, wird `Authorization: Bearer <token>` gesendet ([#L57-L61](../../app/core/csbhttpclient.service.ts#L57)).
- **API:** alle Endpunkte.
- **Geschäftsregeln:** Die Header gegen Caching sind fachlich relevant (aktuelle Bestelldaten, vgl. PWA-9).
- **Beleg:** [csbhttpclient.service.ts#L37-L83](../../app/core/csbhttpclient.service.ts#L37).

### A-F05 Zentrale Behandlung von 401/403 (abgelaufene Sitzung)

- **Auslöser:** HTTP-Fehler 401 oder 403 bei einem beliebigen API-Aufruf.
- **Ablauf:**
  1. Nur wenn die aktuelle URL weniger als zwei `?` enthält ([csbhttpclient.service.ts#L67](../../app/core/csbhttpclient.service.ts#L67)).
  2. Entfernen von `currentUser`, `auth_token`, `expires`, `expires_in`, `Webpage`, `address`, `userName`, `lastCompany` ([#L68-L75](../../app/core/csbhttpclient.service.ts#L68)).
  3. Harter Neuladen über `window.location.href = '/'` ([#L77](../../app/core/csbhttpclient.service.ts#L77)).
  4. Der Fehler wird an den Aufrufer weitergereicht ([#L79](../../app/core/csbhttpclient.service.ts#L79)).
- **API:** –
- **Geschäftsregeln:** Es wird **keine** Meldung angezeigt (Specs A-4 fordert eine verständliche Meldung). Annahme: Die `?`-Bedingung soll Umleitungen bei speziellen Deep-Links verhindern; der fachliche Zweck ist im Code nicht dokumentiert.
- **Fehlerfälle:** –
- **Beleg:** [csbhttpclient.service.ts#L66-L80](../../app/core/csbhttpclient.service.ts#L66).

### A-F06 Abmelden

- **Auslöser:** Klick auf „Abmelden“ im Header ([header.component.html#L115-L117](../../app/header/header.component.html#L115), [logout.component.html#L1](../../app/authentication/logout/logout.component.html#L1)) oder Ablauf der Sitzungsuhr (A-F07).
- **Ablauf:**
  1. `LogoutComponent.logout()` navigiert nach `auth/logoutredirect` ([logout.component.ts#L19-L22](../../app/authentication/logout/logout.component.ts#L19)).
  2. `LogoutRedirectComponent` ruft im Konstruktor `AuthenticationService.logout()` auf ([logoutredirect.component.ts#L21-L26](../../app/authentication/logoutredirect/logoutredirect.component.ts#L21)).
  3. `infoTextIsLoaded = false`; nur wenn ein `auth_token` existiert, wird `POST account/logout` gesendet ([authentication.service.ts#L78-L82](../../app/authentication/shared/authentication.service.ts#L78)).
  4. Nach **erfolgreicher** Antwort: Token und `loginModel` zurücksetzen, `lastCompany` als Mandant behalten ([#L85-L90](../../app/authentication/shared/authentication.service.ts#L85)), Storage-Keys `currentUser`, `auth_token`, `expires`, `expires_in`, `Webpage`, `address`, `userName` löschen (`lastCompany` bleibt) ([#L92-L99](../../app/authentication/shared/authentication.service.ts#L92)), dann `window.location.href = '/'` ([#L103](../../app/authentication/shared/authentication.service.ts#L103)).
- **API:** `POST account/logout`, Body `null` ([#L82](../../app/authentication/shared/authentication.service.ts#L82)).
- **Geschäftsregeln:** Der Warenkorb-Cache wird nicht explizit gelöscht; er verschwindet erst durch den harten Neuladen. `matrix-combobox` bleibt im Storage.
- **Fehlerfälle:** Schlägt der Request mit einem anderen Status als 401/403 fehl, werden **keine** lokalen Daten gelöscht; der Benutzer bleibt angemeldet (kein Fehler-Handler, [#L82-L105](../../app/authentication/shared/authentication.service.ts#L82)).
- **Beleg:** [authentication.service.ts#L77-L107](../../app/authentication/shared/authentication.service.ts#L77).

### A-F07 Sitzungsuhr und automatische Abmeldung

- **Auslöser:** Intervall von 1 s, gestartet im Konstruktor des Headers ([header.component.ts#L44](../../app/header/header.component.ts#L44)).
- **Ablauf:**
  1. `expires` aus dem Storage als Zahl lesen; ohne Wert, bei `NaN` oder ohne Anmeldung abbrechen ([header.component.ts#L111-L115](../../app/header/header.component.ts#L111)).
  2. Restzeit = `expires − jetzt`; bei ≤ 1000 ms Navigation nach `auth/logoutredirect` ([#L119-L126](../../app/header/header.component.ts#L119)).
  3. Restzeit als `[hh:]mm:ss` formatieren ([#L128-L137](../../app/header/header.component.ts#L128)).
  4. Anzeige „Verbleibende Zeit: {{stringTime}}“ nur bei `isAuth && stringTime && showTimer` ([header.component.html#L94-L98](../../app/header/header.component.html#L94)).
- **API:** keine.
- **Geschäftsregeln:** Die automatische Abmeldung erfolgt **unabhängig** von `showTimer`; das Flag steuert nur die Anzeige. Annahme: `expires` wird vom Server als Epoch-Millisekunden geliefert (der Reset in A-F08 schreibt ebenfalls Millisekunden).
- **Fehlerfälle:** –
- **Beleg:** [header.component.ts#L110-L138](../../app/header/header.component.ts#L110).

### A-F08 Sitzungsuhr bei Aktivität zurücksetzen

- **Auslöser:** `mousedown`, `keydown`, `touchstart` im Dokument, nur wenn `showTimer` **und** `resetTimerOnActivity` aktiv sind ([app.component.ts#L72-L82](../../app/app.component.ts#L72)).
- **Ablauf:** `expires = jetzt + expires_in × 1000` im Storage ([app.component.ts#L84-L96](../../app/app.component.ts#L84)).
- **API:** keine – das serverseitige Token wird **nicht** verlängert.
- **Geschäftsregeln:** Reset nur, wenn `expires_in` vorhanden ist ([#L87-L89](../../app/app.component.ts#L87)).
- **Beleg:** [app.component.ts#L72-L100](../../app/app.component.ts#L72).

### A-F09 Seitenstatus (Session-Check), Token-Erneuerung und Wartungsmodus

- **Auslöser:** Bei `deactivateSessionRequest = false`: Aufbau der Login-Maske ([login.component.ts#L41-L43](../../app/authentication/login/login.component.ts#L41)), Aufbau des Headers bei angemeldetem Benutzer ([header.component.ts#L60-L63](../../app/header/header.component.ts#L60)) und alle 60 s ([#L78-L82](../../app/header/header.component.ts#L78)).
- **Ablauf:**
  1. `GET pagestatus` ([authentication.service.ts#L110](../../app/authentication/shared/authentication.service.ts#L110)).
  2. `status = true` → `maintenanceMode = false`; enthält die Antwort `token.access_token`, wird `auth_token` überschrieben ([#L111-L117](../../app/authentication/shared/authentication.service.ts#L111)).
  3. `status = false` → `maintenanceMode = true` und `logout()` ([#L119-L122](../../app/authentication/shared/authentication.service.ts#L119)).
  4. Jeder Fehler (auch Netzwerkfehler) → `maintenanceMode = true` und `logout()` ([#L124-L129](../../app/authentication/shared/authentication.service.ts#L124)).
- **API:** `GET pagestatus` → `PageStatusModel { status: boolean, token?: { access_token } }` ([page-status.model.ts#L1-L4](../../app/authentication/shared/page-status.model.ts#L1)).
- **Geschäftsregeln:** Die Wartungsanzeige selbst ist in [02-navigation-adresse.md](02-navigation-adresse.md) (N-F11) beschrieben. `expires` wird bei Token-Erneuerung nicht aktualisiert.
- **Fehlerfälle:** Ein kurzzeitiger Netzwerkfehler versetzt die App in den Wartungsmodus und meldet den Benutzer ab.
- **Beleg:** [authentication.service.ts#L109-L130](../../app/authentication/shared/authentication.service.ts#L109).

### A-F10 Passwort vergessen

- **Auslöser:** Link „Passwort vergessen?“ (bei `showForgotPassword`) oder direkte Route `auth/password-admin` ohne Anmeldung ([password-admin.component.ts#L48-L51](../../app/authentication/password-admin/password-admin.component.ts#L48)).
- **Ablauf:**
  1. Formular mit Hinweis „Bitte geben Sie Benutzernamen und E-Mail-Adresse an.“, Benutzername und E-Mail ([password-admin.component.html#L14-L58](../../app/authentication/password-admin/password-admin.component.html#L14), [de_DE.json#L1303](../../assets/i18n/de_DE.json#L1303)).
  2. „Absenden“ nur aktiv, wenn beide Felder gefüllt sind ([#L53](../../app/authentication/password-admin/password-admin.component.html#L53)).
  3. Request senden, Ladeanzeige „Lade...“ ([password-admin.component.ts#L131-L141](../../app/authentication/password-admin/password-admin.component.ts#L131)).
  4. Erfolg → „Ihr Passwort wurde zurückgesetzt.“ und „Sie erhalten in Kürze eine E-Mail, mit der Sie Ihr Passwort ändern können.“ sowie Schaltfläche „Startseite“ ([password-admin.component.html#L71-L85](../../app/authentication/password-admin/password-admin.component.html#L71), [de_DE.json#L1206-L1207](../../assets/i18n/de_DE.json#L1206)).
- **API:** `POST user/forgotpassword`, Body `ForgotPassword { userName, email }` ([authentication.service.ts#L174-L180](../../app/authentication/shared/authentication.service.ts#L174)).
- **Geschäftsregeln:** Der Service liefert das `Response`-Objekt zurück; jede 2xx-Antwort gilt als Erfolg ([#L175-L176](../../app/authentication/shared/authentication.service.ts#L175)).
- **Fehlerfälle:** HTTP-Fehler oder falsy-Ergebnis → `ErrorOccurs`: „Es ist ein Fehler aufgetreten!“ ([password-admin.component.ts#L147](../../app/authentication/password-admin/password-admin.component.ts#L147), [#L153](../../app/authentication/password-admin/password-admin.component.ts#L153), [de_DE.json#L469](../../assets/i18n/de_DE.json#L469)). Annahme: Ob der Server bei unbekanntem Benutzer einen Fehler liefert, ist im Client nicht erkennbar (Specs 12.1 verlangt neutrale Bestätigung).
- **Beleg:** [password-admin.component.ts#L128-L157](../../app/authentication/password-admin/password-admin.component.ts#L128).

### A-F11 Passwort ändern (angemeldet)

- **Auslöser:** Menüpunkt „Passwort ändern“ im Header ([header.component.html#L104-L113](../../app/header/header.component.html#L104)) → `auth/password-admin`.
- **Ablauf:**
  1. Ohne Routenparameter: `user = loginModel.userName`, `showPasswordChange = isAuth` ([password-admin.component.ts#L48-L51](../../app/authentication/password-admin/password-admin.component.ts#L48)).
  2. Formular: altes Passwort (nur bei `isAuth`), neues Passwort, Wiederholung, Formathinweis „Bitte verwenden Sie mindestens 8 Zeichen, einen Großbuchstaben, einen Kleinbuchstaben und eine Zahl.“ ([password-admin.component.html#L92-L152](../../app/authentication/password-admin/password-admin.component.html#L92), [de_DE.json#L1302](../../assets/i18n/de_DE.json#L1302)).
  3. Prüfung Format und Gleichheit (A-D08), dann `passwordNew` setzen und `encryptMD5 = isAuth` (`true`) ([password-admin.component.ts#L78-L83](../../app/authentication/password-admin/password-admin.component.ts#L78)).
  4. Erfolg → „Das Passwort wurde geändert!“ / „Sie können sich nun anmelden.“ ([password-admin.component.html#L78-L81](../../app/authentication/password-admin/password-admin.component.html#L78), [de_DE.json#L119](../../assets/i18n/de_DE.json#L119), [#L1209](../../assets/i18n/de_DE.json#L1209)).
- **API:** `POST user/changepassword`, Body `Password { passwordOld, passwordNew, user, encryptMD5 }`; Antwort ist ein boolescher JSON-Wert ([authentication.service.ts#L145-L152](../../app/authentication/shared/authentication.service.ts#L145)).
- **Geschäftsregeln:** Ein vorheriger Aufruf von `user/checkuserpassword` erfolgt in diesem Ablauf **nicht**; das alte Passwort prüft der Server beim Ändern. Altes und neues Passwort dürfen identisch sein.
- **Fehlerfälle:**
  - Format verletzt → `PasswordWrongFormat`: „Das Passwort entspricht nicht dem vorgegebenem Format. Bitte verwenden Sie mindestens 8 Zeichen, einen Großbuchstaben, einen Kleinbuchstaben und eine Zahl.“ ([password-admin.component.ts#L115](../../app/authentication/password-admin/password-admin.component.ts#L115), [de_DE.json#L1208](../../assets/i18n/de_DE.json#L1208)).
  - Ungleich → `NewPasswordOldPasswordNotMatch`: „Neues Passwort und Passwort Bestätigung stimmen nicht überein!“ ([#L121](../../app/authentication/password-admin/password-admin.component.ts#L121), [de_DE.json#L1104](../../assets/i18n/de_DE.json#L1104)).
  - Server liefert `false` → `PasswordCouldNotBeChanged`: „Passwort konnte nicht geändert werden!“ ([#L87](../../app/authentication/password-admin/password-admin.component.ts#L87), [de_DE.json#L1111](../../assets/i18n/de_DE.json#L1111)).
  - HTTP-Fehler → keine Meldung, nur Ladeanzeige beendet ([#L92-L95](../../app/authentication/password-admin/password-admin.component.ts#L92)).
- **Beleg:** [password-admin.component.ts#L74-L126](../../app/authentication/password-admin/password-admin.component.ts#L74).

### A-F12 Passwort über Link setzen (Admin-/E-Mail-Link)

- **Auslöser:** Aufruf `#/auth/password-admin/:user/:pw` oder `#/home/password-admin/:user/:pw` ([app-routing.module.ts#L11](../../app/app-routing.module.ts#L11)) durch einen nicht angemeldeten Benutzer (`PasswordAdminGuard`).
- **Ablauf:**
  1. `user` und `pw` aus der Route lesen ([password-admin.component.ts#L44-L46](../../app/authentication/password-admin/password-admin.component.ts#L44)).
  2. `GET user/checkuserpassword/{user}/{pw}` ([authentication.service.ts#L159-L168](../../app/authentication/shared/authentication.service.ts#L159)); Fehler werden zu `false` ([password-admin.component.ts#L55](../../app/authentication/password-admin/password-admin.component.ts#L55)).
  3. Gültig → Formular „Passwort ändern“ ohne altes Passwort ([password-admin.component.html#L97](../../app/authentication/password-admin/password-admin.component.html#L97)).
  4. Ungültig → `pwInfos` verwerfen und Toast „Es ist ein Fehler aufgetreten!“ / „Eventuell ist der Link nicht gültig.“ ([password-admin.component.ts#L62-L67](../../app/authentication/password-admin/password-admin.component.ts#L62), [de_DE.json#L1216](../../assets/i18n/de_DE.json#L1216)).
  5. Speichern wie A-F11, jedoch `encryptMD5 = false`, da `pw` bereits verschlüsselt vorliegt ([password-admin.component.ts#L81](../../app/authentication/password-admin/password-admin.component.ts#L81)).
- **API:** `GET user/checkuserpassword/{user}/{pwCrypted}`; `POST user/changepassword`.
- **Geschäftsregeln:** Laut Kommentar ist `pw` das verschlüsselte Passwort ([authentication.service.ts#L157](../../app/authentication/shared/authentication.service.ts#L157)). Der Parametername `encryptMD5` lässt auf MD5 schließen (Annahme).
- **Fehlerfälle:** Der Service gibt das `Response`-Objekt statt des Body-Werts zurück ([#L162-L164](../../app/authentication/shared/authentication.service.ts#L162)); jede 2xx-Antwort gilt damit als „gültig“, auch wenn der Body `false` enthält.
- **Beleg:** [password-admin.component.ts#L42-L69](../../app/authentication/password-admin/password-admin.component.ts#L42), [password-admin.guard.ts](../../app/core/password-admin.guard.ts#L9).

### A-F13 Sitzung nach Neuladen wiederherstellen

- **Auslöser:** Start der Anwendung (z. B. F5).
- **Ablauf:** Der Service liest `currentUser` aus dem Storage und übernimmt ihn als `loginModel`; das Token kommt aus `currentUser.token` ([authentication.service.ts#L25-L34](../../app/authentication/shared/authentication.service.ts#L25)). `BaseController` liest `currentUser` ebenfalls ([basecontroller.ts#L10-L14](../../app/common/basecontroller.ts#L10)).
- **API:** keine.
- **Geschäftsregeln:** `currentUser` enthält kein Feld `token`, daher ist `this.token` nach dem Neuladen `undefined`. Für Requests wird jedoch `localStorage.auth_token` verwendet (A-F04), deshalb funktioniert die Sitzung trotzdem. `isAuthorizedSubject` sendet nach dem Neuladen **keinen** Wert, was Infotext und Versionsinfo betrifft (siehe N-F04, N-F13).
- **Beleg:** [authentication.service.ts#L25-L34](../../app/authentication/shared/authentication.service.ts#L25).

## 4. Datenmodelle

**LoginModel** ([login.model.ts](../../app/shared/model/login.model.ts#L1)) – als `currentUser` im Storage

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `userName` | string | Benutzername |
| `password` | string | Passwort (nur im Speicher während der Eingabe; in `currentUser` leer) |
| `company` | number | Mandant/Lager (`companyKey`) |
| `isAuth` | boolean | angemeldet |
| `termsOfService` | boolean | wird immer `false` gesendet, keine UI |

**Login-Request** ([authentication.service.ts#L41](../../app/authentication/shared/authentication.service.ts#L41)): `userName: string`, `password: string`, `companyKey: number`, `isAuth: false`, `termsOfService: false`.

**Login-Response** (ausgewertete Felder, [#L43-L47](../../app/authentication/shared/authentication.service.ts#L43))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `access_token` | string | Bearer-Token |
| `expires` | number (Annahme: Epoch-ms) | Ablaufzeitpunkt |
| `expires_in` | number (Sekunden) | Gültigkeitsdauer, Basis für Timer-Reset |
| `Webpage` | string | Wird gespeichert und vom Analysis-Call genutzt (siehe Modul BI) |

**Password** ([password.model.ts](../../app/authentication/shared/password.model.ts#L1))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `passwordOld` | string | altes Passwort (Klartext bei angemeldetem Benutzer, verschlüsselt beim Link) |
| `passwordNew` | string | neues Passwort |
| `user` | string | Benutzername |
| `encryptMD5` | boolean | `true`: Server soll `passwordOld` verschlüsseln |

**ForgotPassword** ([forgotPassword.model.ts](../../app/authentication/shared/forgotPassword.model.ts#L1)): `userName: string`, `email: string`.

**PageStatusModel** ([page-status.model.ts](../../app/authentication/shared/page-status.model.ts#L1)): `status: boolean`, `token: { access_token: string }`.

**LoginCompanySettings** ([settings.model.ts#L40-L43](../../app/core/settings/settings.model.ts#L40)): `company: number`, `companyName: string`.

**localStorage-Keys des Moduls**

| Key | Geschrieben | Gelöscht bei Logout | Gelöscht bei 401/403 |
|-----|-------------|---------------------|----------------------|
| `auth_token` | Login, `pagestatus` | ja | ja |
| `currentUser` | Login | ja | ja |
| `expires`, `expires_in` | Login, Timer-Reset | ja | ja |
| `Webpage` | Login | ja | ja |
| `userName` | Login (vor dem Request) | ja | ja |
| `address` | Adressmodul | ja | ja |
| `lastCompany` | Login | **nein** | ja |

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| POST | `account/login` | Body Login-Request | Token-Objekt | [authentication.service.ts#L40](../../app/authentication/shared/authentication.service.ts#L40) |
| POST | `account/logout` | Body `null` | – | [#L82](../../app/authentication/shared/authentication.service.ts#L82) |
| GET | `pagestatus` | – | `PageStatusModel` | [#L110](../../app/authentication/shared/authentication.service.ts#L110) |
| POST | `user/changepassword` | Body `Password` | `boolean` | [#L146](../../app/authentication/shared/authentication.service.ts#L146) |
| GET | `user/checkuserpassword/{user}/{pwCrypted}` | Pfad | Annahme: `boolean` | [#L161](../../app/authentication/shared/authentication.service.ts#L161) |
| POST | `user/forgotpassword` | Body `ForgotPassword` | Annahme: `boolean` | [#L175](../../app/authentication/shared/authentication.service.ts#L175) |
| GET | `configuration/getinfotext` | – | string (HTML) | [#L133](../../app/authentication/shared/authentication.service.ts#L133), fachlich Modul N |

**Neu im OIDC-Modus (Endpunkte des IdP, aus der Discovery ermittelt):**

| Methode | Endpunkt (Keycloak) | Zweck |
|---------|---------------------|-------|
| GET | `{issuer}/.well-known/openid-configuration` | Discovery |
| GET | `{issuer}/protocol/openid-connect/certs` | JWKS (Signaturprüfung) |
| Redirect | `{issuer}/protocol/openid-connect/auth` | Anmeldung (Code + PKCE) |
| POST | `{issuer}/protocol/openid-connect/token` | Code-Tausch und Refresh |
| Redirect | `{issuer}/protocol/openid-connect/logout` | RP-Initiated Logout |
| POST | `account/oidclogin` (Vorschlag) | nur bei Backend-Variante B (7.1.11) |

## 6. Zustände und Fehlerbehandlung

- **Laden:** Login „Anmeldung wird verarbeitet!“ mit Spinner ([login.component.html#L75-L79](../../app/authentication/login/login.component.html#L75), [de_DE.json#L608](../../assets/i18n/de_DE.json#L608)); Passwortseite „Lade...“ ([password-admin.component.html#L60-L65](../../app/authentication/password-admin/password-admin.component.html#L60)).
- **Fehler:** Inline-Text unter dem Formular (Login, Passwort), Toast nur bei ungültigem Link.
- **Sitzungsende:** Harte Weiterleitung auf `/` ohne Hinweis (A-F05, A-F07).
- **Wartung:** Login- und Passwortmaske ausgeblendet ([login.component.html#L1](../../app/authentication/login/login.component.html#L1), [password-admin.component.html#L1](../../app/authentication/password-admin/password-admin.component.html#L1)).
- **Offline (Neu, PWA):** Im Altsystem nicht vorhanden. Neu: Ohne Netz zeigt Login den Offline-Hinweis (PWA-10); ein Netzwerkfehler darf nicht als „Wartung“ oder „falsches Passwort“ gemeldet werden.

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| A-D01 | M | Login als Standalone-Route `/auth` (Lazy), Formular als Reactive Form in `MatCard` mit `MatFormField`/`MatInput` (Benutzername, Passwort mit Sichtbarkeits-Umschalter), `MatSelect` für Firma, `MatButton` „Anmelden“, `MatProgressBar` während des Logins. Alle Texte über i18n-Keys (`UserLogin`, `LogOn`, `LoggingIn`, …), keine fest codierten deutschen Platzhalter. | A-1, A-F01 |
| A-D02 | M | Mandantenauswahl: genau ein Eintrag → ausgeblendet und gesetzt; mehrere → Pflichtfeld mit Validierungsfehler statt Platzhalter-Eintrag „Lager auswählen“ (Wert 0); `lastCompany` wird vorbelegt, sofern in `loginCompanies` enthalten. Absenden ohne Firma zeigt eine Meldung. | A-1, A-F01, A-F02 |
| A-D03 | M | Login-Request und -Response unverändert (`POST account/login`, Feld `access_token`, `expires`, `expires_in`, `Webpage`). Fehlerabbildung: kein Token → `UserNamePasswordWrong`; 903 → `NoLicence`; 5xx → `ServerErrorLogin`; sonst `LogOnError`; Netzwerkfehler → eigener Offline-Text. | A-1, A-F02, Specs 12.1 |
| A-D04 | M | Sitzungszustand in einem `AuthStore` (Signals: `user`, `isAuthenticated`, `expiresAt`), Persistenz über einen Storage-Adapter. Nach Login Weiterleitung zur ursprünglich angeforderten URL (`returnUrl`), sonst `/home`. | A-2, A-F02, A-F13 |
| A-D05 | M | Funktionaler `authGuard` (`CanMatchFn`/`CanActivateFn`) prüft Anmeldung **und** Ablauf (`expiresAt`); bei Ablauf Weiterleitung auf `/auth?reason=expired`. | A-2, A-F03 |
| A-D06 | M | Funktionaler HTTP-Interceptor: Basis-URL, `Authorization: Bearer`, Cache-Header (`Cache-Control: no-cache`, `Pragma: no-cache`, `If-Modified-Since`), **ohne** `Access-Control-Allow-Origin`-Request-Header. | Specs 2.3/5, A-F04 |
| A-D07 | M | Interceptor bei 401/403: Sitzung lokal beenden (alle Keys inkl. Warenkorb-/Adress-Cache, PWA-12), Router-Navigation auf `/auth` (kein `window.location`-Reload), `MatSnackBar`-Meldung „Sitzung abgelaufen, bitte erneut anmelden“ (neuer i18n-Key). Gleichzeitige 401 führen nur zu einer Umleitung. Ausnahme für `account/login` selbst. | A-4, A-F05 |
| A-D08 | M | Passwortregel unverändert: mindestens 8 Zeichen, mindestens ein Groß-, ein Kleinbuchstabe, eine Ziffer; Wiederholung muss gleich sein. Umsetzung als Validatoren mit `mat-error` je Feld (`PasswordWrongFormat`, `NewPasswordOldPasswordNotMatch`). | A-5, A-F11 |
| A-D09 | M | Logout: `POST account/logout`; lokale Daten werden **immer** gelöscht, auch wenn der Request fehlschlägt (`finalize`). `lastCompany` bleibt erhalten. Danach Navigation auf `/auth`. | A-3, A-F06 |
| A-D10 | M | Sitzungsuhr als Service mit Signal `remaining` (ein `interval`, nur solange angemeldet, sauber beendet). Anzeige `[hh:]mm:ss` mit korrekter Stundenformatierung und übersetztem Label. Ablauf → Logout genau einmal. | A-8, A-F07 |
| A-D11 | S | Timer-Reset bei Aktivität (`pointerdown`, `keydown`, `touchstart`, gedrosselt) bei `showTimer && resetTimerOnActivity`. Verhalten kompatibel (nur clientseitig), siehe offene Frage 3. | A-8, A-F08 |
| A-D12 | M | Seitenstatus `GET pagestatus` bei `deactivateSessionRequest = false` beim Start und alle 60 s (nur solange angemeldet bzw. auf Login-Seite). Übernahme eines erneuerten Tokens. Netzwerkfehler ≠ Wartung: nur `status = false` aktiviert den Wartungsmodus. | N-9, A-F09 |
| A-D13 | S | „Passwort vergessen“ als eigene Route `/auth/forgot-password` (Link nur bei `showForgotPassword`); Bestätigung neutral formuliert. Die alte Route `auth/password-admin` ohne Parameter bleibt als Alias erhalten. | A-6, A-F10 |
| A-D14 | M | „Passwort ändern“ für angemeldete Benutzer als Route/Dialog (`MatDialog`, auf Smartphone Vollbild) mit Feldern altes, neues, Wiederholung; HTTP-Fehler werden angezeigt. | A-5, A-F11 |
| A-D15 | S | Link-Route `auth/password-admin/:user/:pw` und Redirect `home/password-admin/:user/:pw` bleiben kompatibel (bestehende E-Mails). Der Parameter wird nach dem Lesen per `router.navigate(..., { replaceUrl: true })` aus der URL entfernt; die Gültigkeit wird anhand des Response-Bodys (`true`/`false`) ausgewertet. | A-7, A-F12 |
| A-D16 | M | Mit Hash-Routing (`#/…`) erzeugte Alt-Links (z. B. `/#/auth/password-admin/...`) werden auf die neuen Pfade umgeleitet (Startup-Handler liest `location.hash`). | A-7, Specs 3.1 |
| A-D17 | S | Token-Speicherung über austauschbaren Adapter (`localStorage` kompatibel; `sessionStorage` oder Cookie-basiert vorbereitet). Keine Passwörter im Storage. | A-9, Specs 10 Frage 2 |
| A-D18 | M | Responsives Login-Layout ohne `position: fixed` und feste `32em`-Höhe; Logo aus `branding`. Auf Smartphone volle Breite, auf Tablet/Desktop zentrierte Karte (max. 440 px). Reines CSS. | RS-1, A-F01 |
| A-D19 | M | Unit-Tests: Guard, Interceptor (401/403, Header), AuthStore, Passwort-Validatoren, Timer-Formatierung, Login-Fehlerabbildung (903, 5xx). | Specs 3.5, 9 |
| A-D20 | M | Anmeldeverfahren konfigurierbar über `auth.mode` (`legacy`, `oidc`, `both`). Fehlt die Angabe, gilt `legacy`; bestehende `settings.json` verhalten sich unverändert. | A-10, E-5, 7.1 |
| A-D21 | M | Die Authentifizierung ist hinter einer Schnittstelle `AuthProvider` gekapselt (`login()`, `logout()`, `getAccessToken()`, `refresh()`, `session` als Signal). Implementierungen: `LegacyAuthProvider` (A-F02) und `OidcAuthProvider`. Guard, Interceptor, Sitzungsuhr und Header nutzen ausschließlich diese Schnittstelle. | A-10, 7.1.3 |
| A-D22 | M | OIDC-Ablauf: Authorization Code Flow mit PKCE (`S256`), Public Client ohne Client-Secret, `state`- und `nonce`-Prüfung, Validierung von `iss`, `aud`, `exp` und Signatur des ID-Tokens über die Discovery (`/.well-known/openid-configuration`) und JWKS. Kein Implicit Flow, kein Resource Owner Password Grant. | A-11, 7.1.4 |
| A-D23 | M | Anmeldung per Redirect (kein Pop-up, wegen iOS-Standalone-PWA und Pop-up-Blockern). Callback-Route `/auth/callback`; die Redirect-URI wird aus Origin und `base href` gebildet. Nach dem Callback Weiterleitung auf die gespeicherte `returnUrl`. | A-11, PWA, 7.1.4 |
| A-D24 | M | Token-Erneuerung über Refresh Token (vor Ablauf des Access Tokens, mit Puffer von 60 s). Keine Erneuerung per verstecktem IFrame (Third-Party-Cookie-Sperren). Schlägt die Erneuerung fehl, erfolgt eine erneute Anmeldung mit Hinweis. | A-4, A-12, 7.1.5 |
| A-D25 | M | Interceptor im OIDC-Modus: Bei 401 genau ein Erneuerungsversuch und eine Wiederholung des Requests; danach Verhalten wie A-D07. Das Access Token wird nur an `apiUrl` gesendet, nie an fremde Origins (z. B. `reportUrl`, `biUrl`). | A-4, 7.1.5 |
| A-D26 | M | Logout im OIDC-Modus: lokale Sitzung löschen (wie A-D09), danach RP-Initiated Logout zum `end_session_endpoint` mit `id_token_hint` und `post_logout_redirect_uri`. Schlägt der Logout am IdP fehl, ist die lokale Sitzung trotzdem beendet. | A-3, 7.1.6 |
| A-D27 | M | Mandantenermittlung im OIDC-Modus nach 7.1.7: Claim → Auswahl aus `loginCompanies` → Fehlerseite. Die Firmenauswahl der Login-Maske entfällt im OIDC-Modus. | A-1, A-13, 7.1.7 |
| A-D28 | M | Passwortfunktionen (A-F10 bis A-F12) sind im Modus `oidc` ausgeblendet und ihre Routen leiten auf die Anmeldung um. „Passwort ändern“ öffnet stattdessen die Kontoverwaltung des IdP (konfigurierbar, Keycloak: `{issuer}/account`). Im Modus `both` gelten sie nur für lokal angemeldete Benutzer. | A-5, A-6, A-7, 7.1.8 |
| A-D29 | M | Sitzungsuhr im OIDC-Modus: Die Restzeit richtet sich nach der Gültigkeit der IdP-Sitzung (Refresh Token, Keycloak `refresh_expires_in`), nicht nach dem einzelnen Access Token. Mit `resetTimerOnActivity` löst Aktivität (gedrosselt, höchstens alle 60 s) eine Token-Erneuerung aus und verlängert so die Idle-Zeit. | A-8, 7.1.5 |
| A-D30 | M | Token-Speicherung im OIDC-Modus: Access und ID Token nur im Speicher; Refresh Token standardmäßig in `sessionStorage` (konfigurierbar `memory`/`session`/`local`). Nach Schließen der PWA meldet die bestehende SSO-Sitzung den Benutzer ohne erneute Eingabe an, solange sie gültig ist. | A-9, 7.1.9 |
| A-D31 | M | Fehlerfälle des OIDC-Ablaufs mit eigener Meldung und „Erneut versuchen“: IdP nicht erreichbar, `error` im Callback (z. B. `access_denied`), ungültiger `state`, Token-Validierung fehlgeschlagen, kein Mandant, Backend lehnt Token ab (401/403/903). Keine Redirect-Schleifen: höchstens ein automatischer Redirect je Seitenaufruf. | A-11, 7.1.10 |
| A-D32 | S | Library: zertifizierte, IdP-neutrale OIDC-Bibliothek (Empfehlung: `angular-auth-oidc-client`), keine Keycloak-spezifische Bibliothek als Pflicht. Keycloak-spezifische Werte (z. B. Account-URL) nur über Konfiguration. | A-11, Offene Frage 9 |
| A-D33 | M | Unit- und E2E-Tests für den OIDC-Modus gegen einen Keycloak-Testcontainer: Login, Callback, Refresh, 401 mit Wiederholung, Logout, Mandant aus Claim, Moduswechsel `legacy`/`oidc`/`both`. | Specs 3.5, 9 |

### 7.1 Anmeldung über OpenID Connect / Keycloak

#### 7.1.1 Ziel und Grundsatz

- Unternehmen sollen Benutzer zentral in Keycloak (oder einem anderen OIDC-konformen IdP) verwalten und Single Sign-on nutzen können.
- Das bisherige Verfahren über `account/login` bleibt vollständig erhalten. Bestehende Installationen ohne neue Konfiguration ändern ihr Verhalten nicht (E-5).
- Die Umsetzung hält sich an den Standard OIDC und nutzt keine Keycloak-spezifischen Schnittstellen. Keycloak ist der Referenz- und Test-IdP.

#### 7.1.2 Anmeldemodi

| Modus | Login-Seite | Passwortfunktionen | Verwendung |
|-------|-------------|--------------------|------------|
| `legacy` (Default) | wie bisher: Benutzername, Passwort, Firma | wie bisher | bestehende Installationen |
| `oidc` | Schaltfläche „Mit Unternehmenskonto anmelden“; bei `autoLogin = true` direkte Weiterleitung zum IdP | beim IdP | nur SSO |
| `both` | SSO-Schaltfläche oben, darunter „oder“ und das bisherige Formular | nur für lokale Benutzer | Übergangsphase, gemischte Benutzergruppen |

#### 7.1.3 Konfiguration

Die Konfiguration ist optional und folgt dem Kompatibilitätskonzept in [11-einstellungen-mandanten-sprache.md](11-einstellungen-mandanten-sprache.md#71-kompatibilitätskonzept).

**Neues Format (`assets/config.json`):**

```json
{
  "schemaVersion": 1,
  "auth": {
    "mode": "both",
    "loginCompanies": [ { "company": 1, "companyName": "CSB" } ],
    "oidc": {
      "issuer": "https://sso.example.com/realms/ordermatrix",
      "clientId": "ordermatrix-web",
      "scope": "openid profile email",
      "autoLogin": false,
      "companyClaim": "ordermatrix_company",
      "userNameClaim": "preferred_username",
      "accountUrl": "https://sso.example.com/realms/ordermatrix/account",
      "tokenStorage": "session",
      "loginButtonLabel": null
    }
  }
}
```

**Altformat (`assets/settings.json`), optional ergänzt:**

```json
{
  "authMode": "oidc",
  "oidc": { "issuer": "https://sso.example.com/realms/ordermatrix", "clientId": "ordermatrix-web" }
}
```

Der alte Client ignoriert unbekannte Keys. Eine Datei kann so während des Parallelbetriebs beide Clients bedienen. Der alte Client bietet dabei weiter nur die bisherige Anmeldung an.

| Key | Pflicht | Default | Bedeutung |
|-----|---------|---------|-----------|
| `auth.mode` / `authMode` | nein | `legacy` | Anmeldemodus (7.1.2) |
| `oidc.issuer` | bei `oidc`/`both` | – | Issuer-URL, Keycloak: `https://<host>/realms/<realm>`; Discovery wird daraus abgeleitet |
| `oidc.clientId` | bei `oidc`/`both` | – | Client-ID des Public Clients |
| `oidc.scope` | nein | `openid profile email` | angeforderte Scopes |
| `oidc.autoLogin` | nein | `false` | im Modus `oidc` direkte Weiterleitung ohne Zwischenseite |
| `oidc.companyClaim` | nein | – | Claim mit Firmennummer(n) (7.1.7) |
| `oidc.userNameClaim` | nein | `preferred_username` | Claim für den angezeigten Benutzernamen |
| `oidc.accountUrl` | nein | – | Link „Passwort/Konto verwalten“ |
| `oidc.tokenStorage` | nein | `session` | `memory`, `session` oder `local` für das Refresh Token |
| `oidc.loginButtonLabel` | nein | i18n-Key `LoginWithSso` | Beschriftung der SSO-Schaltfläche, als Text oder Objekt je Sprache |

Validierung: Bei `oidc`/`both` ohne `issuer` oder `clientId` erscheint die Konfigurations-Fehlerseite (E-D05). Die Redirect-URIs werden nicht konfiguriert, sondern aus Origin und `base href` gebildet: `<origin><base>auth/callback` und `<origin><base>auth`.

#### 7.1.4 Ablauf der Anmeldung

1. Der Benutzer ruft eine geschützte Route auf oder klickt die SSO-Schaltfläche. Die Ziel-URL wird als `returnUrl` gespeichert.
2. Die App lädt die Discovery des Issuers und leitet mit `code_challenge` (PKCE), `state` und `nonce` zum `authorization_endpoint` weiter.
3. Der Benutzer meldet sich am IdP an (inkl. MFA, Passwort vergessen, Passwortänderung nach Richtlinie des IdP).
4. Der IdP leitet auf `/auth/callback?code=…&state=…` zurück. Die App prüft `state`, tauscht den Code am `token_endpoint` gegen Tokens und validiert das ID-Token.
5. Die App ermittelt Benutzer und Mandant (7.1.7) und ruft optional einen Backend-Endpunkt zur Benutzerprüfung auf (7.1.11).
6. Weiterleitung auf `returnUrl`, sonst `/home`. Die Query-Parameter `code` und `state` werden aus dem Verlauf entfernt.

#### 7.1.5 Sitzung, Token-Erneuerung und Sitzungsuhr

- Jeder API-Request erhält `Authorization: Bearer <access_token>`, wie im bisherigen Verfahren.
- Die Erneuerung erfolgt per Refresh Token kurz vor Ablauf (A-D24). Parallele Requests warten auf eine laufende Erneuerung, statt eigene auszulösen.
- `pagestatus` wird weiter für den Wartungsmodus abgefragt. Ein im Ergebnis enthaltenes Token wird im OIDC-Modus ignoriert.
- Die Sitzungsuhr zeigt die Restzeit der IdP-Sitzung (A-D29).

#### 7.1.6 Abmeldung

1. Optional `POST account/logout`, falls das Backend eine eigene Sitzung führt (7.1.11).
2. Lokale Daten löschen (Tokens, Benutzer, Adresse, Warenkorb-Cache, personenbezogene Cache-Einträge, PWA-12).
3. Weiterleitung zum `end_session_endpoint` mit `id_token_hint` und `post_logout_redirect_uri = <origin><base>auth`. Damit endet auch die SSO-Sitzung im Browser.

#### 7.1.7 Mandant (Firma/Lager)

Im bisherigen Verfahren wählt der Benutzer die Firma (`companyKey`) beim Login. Im OIDC-Modus gilt:

1. Ist `companyClaim` konfiguriert und enthält das Token genau einen Wert, wird dieser verwendet.
2. Enthält der Claim mehrere Werte, wählt der Benutzer nach der Anmeldung aus der Schnittmenge mit `loginCompanies` (Dialog, `lastCompany` vorbelegt).
3. Fehlt der Claim, wird wie bisher aus `loginCompanies` gewählt (bei einem Eintrag automatisch).
4. Ist kein gültiger Mandant ermittelbar, erscheint eine Fehlerseite mit Abmelden-Schaltfläche.

Wie das Backend den Mandanten erhält (Claim im Token, Header oder Parameter), ist offen (Offene Frage 10).

#### 7.1.8 Passwort und Konto

- Passwort vergessen, Passwort ändern, Richtlinien und MFA verwaltet der IdP.
- Im Benutzer-Menü erscheint „Konto verwalten“ mit Link auf `oidc.accountUrl`, sofern gesetzt.
- Alte Passwort-Links (`auth/password-admin/:user/:pw`) führen im Modus `oidc` auf die Anmeldung mit Hinweis.

#### 7.1.9 PWA und Sicherheit

- Der Service Worker cacht keine Requests an den IdP und keine Token-Antworten. Die Callback-Route wird wie jede App-Route aus der App-Shell bedient.
- Ohne Netz ist keine Anmeldung möglich. Die App zeigt die Offline-Seite (PWA-10) statt einer IdP-Fehlermeldung.
- Die Content-Security-Policy erlaubt `connect-src` für die Issuer-Origin (Discovery, Token, JWKS). Navigationen zum IdP sind Top-Level-Redirects.
- Der Redirect-Ablauf muss in installierten PWAs auf iOS und Android getestet werden (Rückkehr in das Standalone-Fenster).
- Tokens erscheinen nicht in Logs, URLs (außer dem einmaligen `code`) oder Fehlermeldungen.

#### 7.1.10 Fehlerbehandlung

| Situation | Verhalten |
|-----------|-----------|
| IdP oder Discovery nicht erreichbar | Meldung „Anmeldedienst nicht erreichbar“ + „Erneut versuchen“; im Modus `both` bleibt das lokale Formular nutzbar |
| Callback mit `error` (z. B. `access_denied`) | Meldung mit Text des Fehlercodes, Schaltfläche „Erneut anmelden“ |
| `state` ungültig oder Code bereits verwendet | Meldung, neuer Anmeldeversuch nur per Klick (keine Schleife) |
| Token-Validierung fehlgeschlagen | wie oben, Detail im Log ohne Token-Inhalt |
| Backend lehnt Token ab (401/403) | „Ihr Konto ist für OrderMatrix nicht freigeschaltet“ + Abmelden |
| Backend meldet 903 | bisheriger Text `NoLicence` |
| Refresh fehlgeschlagen | „Sitzung abgelaufen, bitte erneut anmelden“ (wie A-D07) |

#### 7.1.11 Voraussetzungen Backend und Keycloak

**Backend (Ausnahme von Specs 8 „Backend bleibt unverändert“), eine der Varianten:**

| Variante | Beschreibung | Auswirkung Frontend |
|----------|--------------|---------------------|
| A: Backend akzeptiert IdP-Token | Die API validiert das Keycloak-Access-Token (Signatur über JWKS, `iss`, `aud`, `exp`) und ordnet den Benutzer über `sub` oder `preferred_username` einem OrderMatrix-Benutzer zu. | Access Token wird direkt als Bearer gesendet. |
| B: Token-Austausch | Neuer Endpunkt (Vorschlag `POST account/oidclogin`) nimmt das IdP-Token entgegen und liefert ein Token im bisherigen Format (`access_token`, `expires`, `expires_in`, `Webpage`). | Danach Ablauf wie im bisherigen Verfahren. Token-Erneuerung über IdP + erneuten Austausch. |

In beiden Varianten bleiben die fachlichen Endpunkte unverändert. Lizenzprüfung (903) und Mandantenzuordnung erfolgen weiter im Backend.

**Keycloak-Client (Referenzkonfiguration):**

| Einstellung | Wert |
|-------------|------|
| Client-Typ | OpenID Connect, Public Client (Client Authentication aus) |
| Flows | Standard Flow an; Direct Access Grants und Implicit Flow aus |
| PKCE | `S256` erzwingen |
| Valid Redirect URIs | `https://<host>/<base>/auth/callback` |
| Valid Post Logout Redirect URIs | `https://<host>/<base>/auth` |
| Web Origins | Origin der App (CORS für Token-Endpunkt) |
| Refresh Token | Rotation aktiv („Revoke Refresh Token“) |
| Audience | Audience-Mapper für den API-Client (z. B. `ordermatrix-api`), falls Variante A |
| Mandant | Mapper für Claim `ordermatrix_company` (Benutzer- oder Gruppenattribut), falls 7.1.7 Nr. 1 genutzt wird |

**Framework-Bausteine:** `@csb/auth` (`AuthProvider` mit `LegacyAuthProvider`/`OidcAuthProvider`, `AuthStore`, `authGuard`, `authInterceptor`, `SessionTimerService`, `passwordValidators`), `@csb/core` (`StorageService`, `SESSION_CLEANUP`, `AppStatusService`, `legacyHashRedirect`), `@csb/ui/forms` (`csb-form`, `csb-text-field`, `csb-password-field`, `csb-select`), `@csb/ui/overlay` (`DialogService`), `@csb/ui/session` (`csb-session-timer`). Login-Maske, Endpunkt-Mapping und Fehlertexte bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|--------------------|----------------------|------------------------|
| Login-Karte | zentriert, max. 440 px, Logo oben | zentriert, max. 440 px | volle Breite, Logo verkleinert, Tastatur verdeckt keine Schaltfläche |
| Eingabefelder | `MatFormField` outline | wie Desktop | `autocomplete="username"`/`current-password`, Touch-Ziel ≥ 44 px |
| Passwort-Dialoge | `MatDialog` 480 px | `MatDialog` 480 px | Vollbild-Dialog (RS-5) |
| Sitzungsuhr | Text im Header | Icon + Zeit | nur Icon mit Zeit im Menü/Drawer |
| Logout / Passwort ändern | Benutzer-Menü (`MatMenu`) | Benutzer-Menü | im Navigation-Drawer |
| SSO-Schaltfläche (Modus `oidc`/`both`) | `MatButton` (flat) volle Kartenbreite über dem Formular, Trenner „oder“ | wie Desktop | volle Breite, Touch-Ziel ≥ 48 px |
| Callback- und OIDC-Fehlerseite | zentrierte Karte mit Spinner bzw. Meldung | wie Desktop | volle Breite |

## 9. Abnahmekriterien

1. Ohne Anmeldung führt jede geschützte Route zu `/auth`; nach Login wird die ursprünglich angeforderte Seite geöffnet.
2. Bei genau einem Mandanten in `loginCompanies` ist keine Firmenauswahl sichtbar; bei mehreren ist sie Pflicht und mit `lastCompany` vorbelegt.
3. Server-Antwort 903 zeigt „Fehler: Keine Lizenz verfügbar“, 5xx „Server-Fehler: Login konnte nicht ausgeführt werden!“, fehlendes Token „Benutzername oder Passwort ist falsch!“.
4. Jede API-Antwort 401/403 beendet die Sitzung, zeigt eine Meldung und führt genau einmal zur Anmeldung.
5. Logout löscht alle Sitzungs-Keys (außer `lastCompany`), auch wenn `account/logout` fehlschlägt.
6. Mit `showTimer = true` wird die Restzeit angezeigt; bei Ablauf erfolgt genau ein Logout. Mit `resetTimerOnActivity = true` verlängert eine Eingabe die Anzeige um `expires_in`.
7. Mit `deactivateSessionRequest = false` wird `pagestatus` alle 60 s abgefragt; `status = false` zeigt die Wartungsseite, ein Netzwerkfehler nicht.
8. Passwortregeln werden vor dem Request geprüft; die Meldungstexte entsprechen den i18n-Keys.
9. Ein bestehender Link `#/home/password-admin/<user>/<pw>` funktioniert weiterhin; ein ungültiger Link zeigt „Eventuell ist der Link nicht gültig.“
10. Die Login-Seite ist auf 360 px Breite ohne horizontales Scrollen bedienbar.
11. Ohne `auth.mode`/`authMode` verhält sich die Anmeldung exakt wie im bisherigen Verfahren (Regressionstest mit unveränderter Kunden-`settings.json`).
12. Im Modus `oidc` führt der Aufruf einer geschützten Route zum Keycloak-Login; nach erfolgreicher Anmeldung öffnet sich die ursprünglich angeforderte Seite, und API-Requests tragen das Access Token.
13. Im Modus `both` sind SSO-Schaltfläche und bisheriges Formular sichtbar; beide Wege führen zu einer gültigen Sitzung.
14. Ein abgelaufenes Access Token wird ohne Benutzerinteraktion erneuert; eine 401-Antwort führt zu genau einem Erneuerungsversuch.
15. Logout im OIDC-Modus beendet auch die Keycloak-Sitzung: ein erneuter Aufruf verlangt wieder die Anmeldung am IdP.
16. Der Mandant wird aus dem konfigurierten Claim übernommen; bei mehreren Werten erscheint die Auswahl, ohne gültigen Mandanten die Fehlerseite.
17. Der OIDC-Ablauf funktioniert in der installierten PWA auf iOS und Android sowie im Browser auf Desktop.
18. Kein Token erscheint in `localStorage` (Default `tokenStorage = session`), in URLs nach dem Callback oder in Logs.

## 10. Auffälligkeiten im Altcode

1. **Sicherheit – Token und Sitzungsdaten in `localStorage`** (`auth_token`, `currentUser`, `expires`, `Webpage`, `userName`) – XSS-anfällig ([authentication.service.ts#L48-L65](../../app/authentication/shared/authentication.service.ts#L48)).
2. **Sicherheit – Passwort(hash) in der URL** (`password-admin/:user/:pw`); landet in Browser-Verlauf, Server-Logs und Referer ([authentication-routing.module.ts#L22](../../app/authentication/authentication-routing.module.ts#L22)). Zusätzlich GET-Request mit Passwort im Pfad ([authentication.service.ts#L160-L161](../../app/authentication/shared/authentication.service.ts#L160)). Annahme: MD5-Verfahren (`encryptMD5`).
3. **Bug – Link-Prüfung immer „gültig“**: `checkUserPassword` liefert das `Response`-Objekt statt des Body-Werts ([authentication.service.ts#L162-L164](../../app/authentication/shared/authentication.service.ts#L162)); ebenso `forgotPassword` ([#L175-L176](../../app/authentication/shared/authentication.service.ts#L175)).
4. **Bug – Logout ohne Fehlerbehandlung**: Bei Fehlern des Logout-Requests bleiben Token und Benutzerdaten erhalten ([authentication.service.ts#L82-L105](../../app/authentication/shared/authentication.service.ts#L82)).
5. **Bug – Mehrfach-Logout**: Die Sitzungsuhr navigiert jede Sekunde erneut nach `auth/logoutredirect`, solange der Logout-Request läuft ([header.component.ts#L124-L126](../../app/header/header.component.ts#L124)); `setInterval` wird nie beendet ([#L44](../../app/header/header.component.ts#L44), [#L78](../../app/header/header.component.ts#L78)).
6. **Bug – Zeitformat**: `hourDef > 10` statt `>= 10` erzeugt für 10 Stunden „010:“; ab 24 Stunden wird über `getUTCHours` falsch angezeigt ([header.component.ts#L128-L133](../../app/header/header.component.ts#L128)).
7. **Bug – Wartungsmodus bei Netzwerkfehler**: Jeder Fehler von `pagestatus` aktiviert den Wartungsmodus und meldet ab ([authentication.service.ts#L124-L129](../../app/authentication/shared/authentication.service.ts#L124)).
8. **Bug (Race) – Mandant**: Liefert `getSettings()` synchron aus dem Cache, setzt der Konstruktor den einzigen Mandanten, danach überschreibt `ngOnInit` ihn mit `lastCompany` (0 beim ersten Login); `login()` tut dann stillschweigend nichts ([login.component.ts#L49-L51](../../app/authentication/login/login.component.ts#L49), [#L70](../../app/authentication/login/login.component.ts#L70), [#L78](../../app/authentication/login/login.component.ts#L78)).
9. **Inkonsistenz**: 401/403 löscht `lastCompany`, Logout nicht ([csbhttpclient.service.ts#L75](../../app/core/csbhttpclient.service.ts#L75) vs. [authentication.service.ts#L94](../../app/authentication/shared/authentication.service.ts#L94)).
10. **Wirkungsloser Header** `Access-Control-Allow-Origin` im Request ([csbhttpclient.service.ts#L48](../../app/core/csbhttpclient.service.ts#L48)); unklare `?`-Zählung in der 401-Behandlung ([#L67](../../app/core/csbhttpclient.service.ts#L67)).
11. **Toter Code**: auskommentierter Logout in `LogoutComponent` ([logout.component.ts#L20](../../app/authentication/logout/logout.component.ts#L20)); ungenutzter `ClaimsService`/`AddressService` in `LogoutRedirectComponent` ([logoutredirect.component.ts#L18-L28](../../app/authentication/logoutredirect/logoutredirect.component.ts#L18)); `MaintenanceGuard` immer `true` ([maintenance.guard.ts#L18-L27](../../app/core/maintenance.guard.ts#L18)); `this.token` wird nach Reload nie gesetzt ([authentication.service.ts#L27](../../app/authentication/shared/authentication.service.ts#L27)); leere `AuthenticationComponent`.
12. **Hart codierte Texte/Pfade**: „Lager auswählen“ ([login.component.ts#L58](../../app/authentication/login/login.component.ts#L58)), Platzhalter auf Deutsch ([login.component.html#L23](../../app/authentication/login/login.component.html#L23)), „Verbleibende Zeit:“ ([header.component.html#L97](../../app/header/header.component.html#L97)), Link `href="/#/auth/password-admin"` ignoriert `base href` ([login.component.html#L58](../../app/authentication/login/login.component.html#L58)).
13. **Doppelte Modulregistrierung**: `AuthenticationModule` eager ([app.module.ts#L48](../../app/app.module.ts#L48)) und lazy ([app-routing.module.ts#L22](../../app/app-routing.module.ts#L22)).
14. **AuthGuard prüft keinen Ablauf**, nur die Existenz von `currentUser` ([auth.guard.ts#L10](../../app/core/auth.guard.ts#L10)).
15. **HTTP-Fehler beim Passwort ändern ohne Meldung** ([password-admin.component.ts#L92-L95](../../app/authentication/password-admin/password-admin.component.ts#L92)).

## 11. Offene Fragen

1. Token-Strategie (localStorage vs. HttpOnly-Cookie) – Specs 10 Frage 2.
2. Kann der Passwort-Link künftig ein einmaliges Reset-Token statt `user/pw` enthalten (Backend-Änderung)? Bis dahin: Kompatibilität gemäß A-D15.
3. Verlängert der Server die Token-Gültigkeit bei Aktivität? Falls nein, ist `resetTimerOnActivity` nur kosmetisch und führt zu 401 vor Ablauf der angezeigten Zeit.
4. Format von `expires` (Epoch-ms oder ISO-Datum)? Der Altcode setzt Epoch-ms voraus.
5. Liefert `user/forgotpassword` bei unbekanntem Benutzer einen Fehlerstatus? (Specs 12.1 verlangt neutrale Bestätigung.)
6. Soll der HTTP-Status 903 („Keine Lizenz“) weiterhin gesondert behandelt werden, und gibt es weitere Sonderstatus?
7. Soll „Passwort vergessen“ auch ohne `showForgotPassword` per URL erreichbar bleiben (Altverhalten)?
8. **OIDC – Backend-Variante:** Validiert die API künftig Keycloak-Tokens direkt (Variante A) oder wird ein Token-Austausch-Endpunkt bereitgestellt (Variante B)? Ohne eine der beiden Varianten ist der OIDC-Modus nicht umsetzbar.
9. **OIDC – Bibliothek:** IdP-neutrale Bibliothek (`angular-auth-oidc-client`, Empfehlung) oder `keycloak-angular`/`keycloak-js` (enger an Keycloak gebunden)?
10. **OIDC – Mandant:** Wie erhält das Backend den Mandanten: Claim im Token, eigener Header oder wie bisher `companyKey`? Wie heißt der Claim, und wird er über Benutzer- oder Gruppenattribute gepflegt?
11. **OIDC – Benutzerzuordnung:** Über welches Merkmal wird ein Keycloak-Benutzer einem OrderMatrix-Benutzer zugeordnet (`sub`, `preferred_username`, E-Mail)? Werden Benutzer automatisch angelegt oder müssen sie vorab existieren?
12. **OIDC – Mehrere IdPs:** Genügt ein IdP je Installation, oder sollen mehrere (z. B. je Mandant ein Realm) auswählbar sein? Keycloak-Identity-Brokering (z. B. Entra ID) wäre die Alternative ohne Mehrfachkonfiguration im Client.
13. **OIDC – Externe Reports:** Welches Token erhält der Report-Server (`reportUrl`, Modul I) im OIDC-Modus? Das Access Token für die API darf nicht an fremde Origins gehen (A-D25).
14. **OIDC – Sitzungszeiten:** Welche Keycloak-Werte gelten für SSO Session Idle/Max und Access-Token-Lebensdauer? Sie bestimmen Sitzungsuhr und Erneuerungsintervall.
