# @csb/auth – Authentifizierung und Sitzung

Präfix der Anforderungs-IDs: **FW-AUTH**. Übersicht: [README.md](./README.md).

## 1. Zweck

`@csb/auth` kapselt Anmeldung, Token-Verwaltung, Sitzungsende und Sitzungsuhr hinter einer einheitlichen Schnittstelle. Unterstützt werden ein konfigurierbares **Legacy-Verfahren** (Benutzer/Passwort/Mandant gegen einen REST-Endpunkt) und **OpenID Connect** (Authorization Code Flow mit PKCE, IdP-neutral, Referenz Keycloak). Fachliche Login-Masken, Texte und Endpunkt-Details liefert die App.

## 2. Abhängigkeiten

| Art | Pakete |
|-----|--------|
| peerDependencies | `@angular/core`, `@angular/common`, `@angular/router` (^22), `rxjs` |
| `@csb`-Pakete | `@csb/core` (Storage, Session-Cleanup, Config, HTTP-Fehler), `@csb/notifications` (Meldung „Sitzung abgelaufen“) |
| Drittbibliotheken | Zertifizierte, IdP-neutrale OIDC-Bibliothek (Empfehlung `angular-auth-oidc-client`), nur im sekundären Teil `OidcAuthProvider` genutzt (siehe FW-AUTH-D30) |

## 3. Öffentliche API (Überblick)

| Export | Art | Beschreibung |
|--------|-----|--------------|
| `provideCsbAuth(options)` | Provider-Funktion | Modus (`legacy`/`oidc`/`both`, auch als Funktion der Laufzeitkonfiguration), Optionen je Verfahren |
| `AuthProvider` | Abstrakte Klasse | `login()`, `logout()`, `getAccessToken()`, `refresh()`, `session: Signal<AuthSession \| null>` |
| `LegacyAuthProvider` | Implementierung | Login gegen konfigurierbaren Endpunkt mit Request-/Response-Mapping |
| `OidcAuthProvider` | Implementierung | Code Flow + PKCE, Refresh, RP-Initiated Logout |
| `AuthStore` | Service | Signals `user`, `isAuthenticated`, `expiresAt`, `tenant`, `mode` |
| `authGuard` | `CanMatchFn`/`CanActivateFn` | Prüft Anmeldung und Ablauf, Weiterleitung mit `returnUrl`/`reason` |
| `authInterceptor` | Funktionaler Interceptor | Bearer-Token nur an `API_URL`; 401/403-Behandlung; im OIDC-Modus ein Refresh-Versuch |
| `SessionTimerService` | Service | Signal `remaining`, Ablauf → Logout genau einmal, Reset bei Aktivität |
| `TokenStorage` | Abstraktion | Strategien `memory`, `session`, `local`; legacy-kompatibler Key `auth_token` |
| `TenantResolver` | Token | Ermittlung des Mandanten (Claim → Auswahl → Fehler) |
| `oidcCallbackRoute()` | Route-Factory | Fertige Callback-Route `/auth/callback` |
| `passwordValidators` | Validatoren | Konfigurierbare Passwortregeln (Länge, Groß/Klein, Ziffer) und Gleichheitsprüfung |
| `formatRemaining` | Funktion/Pipe | Formatierung `[hh:]mm:ss` |

## 4. Anforderungen

### 4.1 Allgemein

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-AUTH-D01 | M | Guard, Interceptor, Sitzungsuhr und UI nutzen ausschließlich `AuthProvider`/`AuthStore`, nie eine konkrete Implementierung. | A-D21 |
| FW-AUTH-D02 | M | Modus `legacy`, `oidc` oder `both` per Option; ohne Angabe gilt `legacy`. Der Modus kann aus der Laufzeitkonfiguration gelesen werden. | A-D20, A-10 |
| FW-AUTH-D03 | M | `AuthStore` hält den Sitzungszustand in Signals und persistiert ihn über `TokenStorage`. Nach Neuladen wird eine gültige Sitzung wiederhergestellt. | A-D04 |
| FW-AUTH-D04 | M | `authGuard` prüft Anmeldung **und** Ablaufzeit. Bei fehlender/abgelaufener Sitzung Weiterleitung auf die Login-Route (konfigurierbar) mit `returnUrl` und `reason=expired`. Nach Login Rückkehr auf `returnUrl` (nur interne Pfade, FW-CORE-D62). | A-D05, A-D04 |
| FW-AUTH-D05 | M | Sitzungsende (Logout, 401/403, Ablauf) löst `SESSION_CLEANUP` aus (FW-CORE-D33). Lokale Daten werden **immer** gelöscht, auch wenn der Server-Logout fehlschlägt. Persistente Keys bleiben (z. B. `lastCompany`). | A-D09, A-3, PWA-12 |
| FW-AUTH-D06 | M | Keine Passwörter im Storage oder Log. | A-D17 |

### 4.2 Interceptor

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-AUTH-D10 | M | `Authorization: Bearer <token>` wird **nur** an Requests auf `API_URL` gesendet, nie an fremde Origins (z. B. Report- oder BI-URLs). | A-D06, A-D25 |
| FW-AUTH-D11 | M | Bei 401/403: Sitzung lokal beenden, Router-Navigation zur Login-Route (kein Reload), genau eine Meldung über `@csb/notifications` (i18n-Schlüssel konfigurierbar). Parallele Fehler führen nur zu einer Umleitung. Konfigurierbare Ausnahmen (z. B. Login-Endpunkt). | A-D07, A-4 |
| FW-AUTH-D12 | M | Im OIDC-Modus bei 401 genau ein Refresh-Versuch und eine Wiederholung des Requests; danach wie FW-AUTH-D11. Gleichzeitige Requests teilen sich einen Refresh. | A-D25 |

### 4.3 Legacy-Verfahren

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-AUTH-D20 | M | Login- und Logout-Endpunkt, Request-Mapping (z. B. `userName`, `password`, `companyKey`) und Response-Mapping (Token, Ablauf, Benutzer, Zusatzfelder) werden von der App konfiguriert. | A-D03 |
| FW-AUTH-D21 | M | Fehler werden über eine konfigurierbare Abbildung (Status/Antwort → i18n-Schlüssel) gemeldet, z. B. kein Token, `903`, 5xx, Netzwerkfehler. Meldungen geben keine Hinweise auf existierende Benutzer. | A-D03, Specs 12.1 |
| FW-AUTH-D22 | M | Token-Speicherung über `TokenStorage`; Default `local` mit Key `auth_token` (kompatibel zur Altanwendung). | A-D17, A-9 |
| FW-AUTH-D23 | S | Optionale Übernahme eines vom Server erneuerten Tokens (z. B. über `AppStatusService`, FW-CORE-D53). | A-D12 |

### 4.4 OpenID Connect

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-AUTH-D30 | M | Umsetzung über eine zertifizierte, IdP-neutrale Bibliothek; keine Keycloak-spezifische Bibliothek als Pflicht. IdP-spezifische Werte (z. B. Account-URL) nur über Optionen. | A-D32 |
| FW-AUTH-D31 | M | Authorization Code Flow mit PKCE (`S256`), Public Client ohne Client-Secret, `state`/`nonce`-Prüfung, Validierung von `iss`, `aud`, `exp` und Signatur über Discovery/JWKS. | A-D22, A-11 |
| FW-AUTH-D32 | M | Anmeldung per **Redirect** (kein Pop-up). Callback-Route über `oidcCallbackRoute()`; Redirect-URI aus Origin und `base href`. Nach Callback Rückkehr auf `returnUrl`. | A-D23 |
| FW-AUTH-D33 | M | Refresh Token vor Ablauf des Access Tokens (Puffer konfigurierbar, Default 60 s); kein Silent Renew per IFrame. Fehlgeschlagene Erneuerung → erneute Anmeldung mit Hinweis. | A-D24, A-12 |
| FW-AUTH-D34 | M | Logout: lokale Sitzung beenden (FW-AUTH-D05), danach RP-Initiated Logout mit `id_token_hint` und `post_logout_redirect_uri`. Fehler am IdP verhindern das lokale Logout nicht. | A-D26 |
| FW-AUTH-D35 | M | Token-Speicherung: Access und ID Token nur im Speicher; Refresh Token Default `session`, konfigurierbar `memory`/`session`/`local`. | A-D30, A-9 |
| FW-AUTH-D36 | M | `TenantResolver`: Mandant aus konfigurierbarem Claim; sonst Auswahl aus einer von der App gelieferten Liste; sonst Fehlerzustand. | A-D27, A-13 |
| FW-AUTH-D37 | M | Fehlerzustände als typisierte Ergebnisse (IdP nicht erreichbar, `error` im Callback, ungültiger `state`, Token-Validierung, kein Mandant, Backend lehnt Token ab) für eine App-seitige Fehleranzeige mit „Erneut versuchen“. | A-D31 |
| FW-AUTH-D38 | M | Im Modus `both` bietet `AuthStore` beide Verfahren an; die App entscheidet über die Darstellung. `AuthStore.capabilities()` meldet, ob Passwortfunktionen lokal oder beim IdP liegen. | A-D28 |

### 4.5 Sitzungsuhr

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-AUTH-D40 | M | `SessionTimerService` mit Signal `remaining` (ein Intervall, nur während Anmeldung aktiv, sauber beendet). Ablauf → Logout genau einmal. | A-D10, A-8 |
| FW-AUTH-D41 | S | Optionaler Reset bei Aktivität (`pointerdown`, `keydown`, `touchstart`, gedrosselt). Im OIDC-Modus richtet sich die Restzeit nach der IdP-Sitzung; Aktivität löst gedrosselt einen Refresh aus. | A-D11, A-D29 |
| FW-AUTH-D42 | M | `formatRemaining` liefert `[hh:]mm:ss` mit korrekter Stundenformatierung. Die Anzeige-Komponente liegt in `@csb/ui` (`csb-session-timer`). | A-D10 |

### 4.6 Passwort-Hilfen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-AUTH-D50 | M | `passwordValidators.policy({ minLength, upper, lower, digit })` und `passwordValidators.match(a, b)` als Reactive-Forms-Validatoren mit Fehlerschlüsseln, die die App auf i18n-Texte abbildet. | A-D08 |

## 5. Tests und Abnahme

- Unit-Tests: Guard (angemeldet, abgelaufen, `returnUrl`), Interceptor (Header nur an `API_URL`, 401/403 einmalige Umleitung, OIDC-Refresh mit Wiederholung, parallele Requests), `AuthStore`-Wiederherstellung, `TokenStorage`-Strategien, Sitzungsuhr und Formatierung, Passwort-Validatoren, Fehlerabbildung.
- E2E (im Framework-Repository über die Showcase-App): OIDC gegen einen Keycloak-Testcontainer (Login, Callback, Refresh, 401 mit Wiederholung, Logout, Mandant aus Claim, Moduswechsel).

## 6. Offene Fragen

1. Token-Speicherung im Legacy-Modus (Specs.md Abschnitt 10, Frage 2): bleibt `localStorage` Default?
2. Wird `angular-auth-oidc-client` als Abhängigkeit freigegeben oder eine Alternative gewählt?
