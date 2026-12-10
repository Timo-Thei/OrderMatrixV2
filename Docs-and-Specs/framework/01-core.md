# @csb/core – Konfiguration, HTTP, Fehlerbehandlung, Routing-Basis

Präfix der Anforderungs-IDs: **FW-CORE**. Übersicht: [README.md](./README.md).

## 1. Zweck

`@csb/core` ist das Basispaket aller anderen `@csb`-Pakete. Es stellt fachneutrale Infrastruktur bereit: Laufzeitkonfiguration, HTTP-Basis, zentrale Fehlerbehandlung, Storage-Abstraktion, Feature-Flags, App-Status (Wartungsmodus) und Schutz vor ungespeicherten Änderungen.

## 2. Abhängigkeiten

| Art | Pakete |
|-----|--------|
| peerDependencies | `@angular/core`, `@angular/common`, `@angular/router` (^22) , `rxjs` |
| `@csb`-Pakete | keine |
| Drittbibliotheken | keine (Schema-Validierung über eigene, schlanke Validatoren; optional Adapter für eine Schema-Bibliothek, siehe offene Fragen) |

## 3. Öffentliche API (Überblick)

| Export | Art | Beschreibung |
|--------|-----|--------------|
| `provideCsbCore(options)` | Provider-Funktion | Registriert Konfiguration, Interceptors, ErrorHandler, Storage und App-Initializer |
| `ConfigService<T>` | Service | Lädt und hält die Laufzeitkonfiguration (`config: Signal<T>`, `source: Signal<string>`) |
| `ConfigSource` | Interface | Eine Konfigurationsquelle (`url`, `adapter(raw) → T`, `optional`) |
| `ConfigSchema<T>` | Typ | Beschreibung von Keys, Typen und Defaults für Validierung und Normalisierung |
| `CSB_CONFIG_ERROR_PAGE` | Token | Austauschbare Fehlerseite, wenn keine Konfiguration geladen werden kann |
| `API_URL` | Token/Signal | Effektive Basis-URL der API (mit abschließendem `/`) |
| `baseUrlInterceptor`, `correlationIdInterceptor`, `noCacheInterceptor`, `httpErrorInterceptor` | Funktionale Interceptors | HTTP-Basis (siehe 4.2) |
| `HttpErrorMapper` | Service/Token | Abbildung von HTTP-Fehlern auf i18n-Schlüssel (erweiterbar je App) |
| `CsbErrorHandler` | `ErrorHandler` | Zentrale Fehlererfassung mit Korrelations-ID und optionalem Versand an das Backend |
| `ERROR_REPORTER` | Token | Schnittstelle zum Melden von Fehlern (App liefert Endpunkt) |
| `StorageService` | Service | Typisierte Key-Value-Abstraktion über `localStorage`/`sessionStorage`/Speicher, mit Namensraum und `clear(scope)` |
| `SESSION_CLEANUP` | Multi-Token | Callbacks, die beim Sitzungsende ausgeführt werden (z. B. Caches leeren) |
| `FeatureFlagService` | Service | `isEnabled(flag)`, `flag(flag): Signal<boolean>` |
| `featureFlagGuard(flag)` | `CanMatchFn` | Route nur erreichbar, wenn Flag aktiv |
| `AppStatusService` | Service | Liefert `maintenance: Signal<boolean>` aus einer konfigurierbaren Prüffunktion mit Intervall |
| `maintenanceGuard(redirect)` | `CanActivateFn` | Leitet bei aktivem Wartungsmodus auf die Wartungsroute um |
| `UnsavedChangesService` | Service | Register für Komponenten mit ungespeicherten Änderungen |
| `unsavedChangesGuard` | `CanDeactivateFn` | Fragt vor dem Verlassen nach (Dialog über `CONFIRM_HANDLER`) |
| `CONFIRM_HANDLER` | Token | Abstraktion für Bestätigungsdialoge (Default: `window.confirm`; `@csb/ui` liefert Material-Dialog) |
| `legacyHashRedirect()` | Startup-Funktion | Leitet Alt-Links `/#/pfad` auf `/pfad` um |
| `BUILD_INFO` | Token | Client-Version, Build-Datum, Commit (aus Build-Environment) |

## 4. Anforderungen

### 4.1 Laufzeitkonfiguration

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-CORE-D01 | M | `ConfigService` lädt die Konfiguration **vor** dem App-Start (`provideAppInitializer`) und stellt sie als schreibgeschütztes, typisiertes Signal bereit. Ein Zugriff vor dem Laden ist nicht möglich (Fehler statt `undefined`). | E-D01 |
| FW-CORE-D02 | M | Die App übergibt eine **geordnete Liste von Quellen** (`ConfigSource[]`). Die erste vorhandene Quelle gewinnt; optionale Quellen (HTTP 404) werden übersprungen. Requests laufen mit `cache: 'no-store'` bzw. Cache-Buster. | E-D02, Specs 3.2 |
| FW-CORE-D03 | M | Jede Quelle hat einen **Adapter**, der Rohdaten in das Zielmodell überführt. So kann die App z. B. `assets/config.json` (neu) und `assets/settings.json` (alt) unterstützen, ohne dass das Framework die fachlichen Keys kennt. | E-D03, E-5 |
| FW-CORE-D04 | M | Validierung über `ConfigSchema<T>`: Typprüfung, Defaultwerte, Pflichtfelder. Unbekannte Keys werden ignoriert und als Warnung protokolliert, nicht als Fehler behandelt. | E-D04, Specs 3.2 |
| FW-CORE-D05 | M | Fehlt jede Quelle oder ist das Ergebnis ungültig, startet die App mit einer **statischen Fehlerseite** (Datei/Key, „Erneut versuchen“) statt eines leeren Bildschirms. Die Seite ist über `CSB_CONFIG_ERROR_PAGE` austauschbar und hat keine Abhängigkeit zu nicht geladenen Diensten (i18n mit eingebautem Fallback-Text). | E-D05, E-6 |
| FW-CORE-D06 | M | `API_URL` ergibt sich aus einer konfigurierbaren Prioritätsfunktion (Default: Konfiguration > Build-Environment). Ein fehlender Schrägstrich am Ende wird ergänzt. | E-D06, Specs 3.2 |
| FW-CORE-D07 | S | `ConfigService.source()` liefert die tatsächlich genutzte Quelle (für Einstellungs- oder Diagnoseseiten). | E-D14 |
| FW-CORE-D08 | M | Keine Secrets in Konfigurationsdateien: Das Schema kann Felder als „verboten“ markieren (z. B. `clientSecret`); solche Werte führen zu einem Validierungsfehler. | Specs 3.2 |

### 4.2 HTTP-Basis

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-CORE-D10 | M | `baseUrlInterceptor` stellt relativen Pfaden `API_URL` voran; absolute URLs und Asset-Pfade (`assets/…`) bleiben unverändert. | Specs 3.1, A-D06 |
| FW-CORE-D11 | M | `noCacheInterceptor` setzt für API-Requests `Cache-Control: no-cache`, `Pragma: no-cache` und `If-Modified-Since` (abschaltbar). Kein `Access-Control-Allow-Origin` als Request-Header. | A-D06, Specs 2.3 Nr. 5 |
| FW-CORE-D12 | M | `correlationIdInterceptor` sendet je Request eine Korrelations-ID (Header-Name konfigurierbar, Default `X-Correlation-Id`). Die ID ist im Fehlerfall für ErrorHandler und Meldungen verfügbar. | Specs 7 Logging |
| FW-CORE-D13 | M | `httpErrorInterceptor` normalisiert Fehler in ein einheitliches `CsbHttpError` (Status, i18n-Schlüssel, Rohtext optional, Korrelations-ID, `isNetworkError`). Die Zuordnung Status → Schlüssel ist über `HttpErrorMapper` je App erweiterbar (z. B. Status `903`). | T-D07, T-3 |
| FW-CORE-D14 | M | Die Interceptors sind einzeln nutzbar und in der Reihenfolge dokumentiert (Base-URL → Korrelation → No-Cache → Auth aus `@csb/auth` → Fehler). | – |
| FW-CORE-D15 | S | Ein `HttpContextToken` erlaubt es, einzelne Requests von Interceptor-Verhalten auszunehmen (z. B. keine Fehlermeldung, kein Base-URL-Präfix). | – |

### 4.3 Fehlerbehandlung und Logging

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-CORE-D20 | M | `CsbErrorHandler` ersetzt den Angular-`ErrorHandler`, protokolliert Fehler mit Korrelations-ID und übergibt sie an `ERROR_REPORTER` (falls registriert). | Specs 7 Logging |
| FW-CORE-D21 | M | Der Reporter sendet keine personenbezogenen Daten und keine Tokens; Stacktraces werden gekürzt. Versandfehler des Reporters erzeugen keine Endlosschleife. | Specs 7 Sicherheit |
| FW-CORE-D22 | S | Ein `LoggerService` mit Leveln (`debug`, `info`, `warn`, `error`); Level per Konfiguration. Kein `console.log` in Paketcode außerhalb des Loggers. | Wartbarkeit |

### 4.4 Storage und Sitzungsbereinigung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-CORE-D30 | M | `StorageService` kapselt `localStorage`, `sessionStorage` und Speicher (In-Memory) hinter einer typisierten Schnittstelle (`get<T>`, `set`, `remove`). Fehler (z. B. Safari Private Mode, Quota) werden abgefangen. | A-D17, N-D10 |
| FW-CORE-D31 | M | Keys können **ohne Präfix** verwendet werden, damit bestehende Keys der Altanwendung (z. B. `auth_token`, `address`, `language`, `lastCompany`) kompatibel bleiben. Optional ist ein Namensraum-Präfix konfigurierbar. | Specs 3.2 |
| FW-CORE-D32 | M | Keys werden beim Setzen einem Bereich zugeordnet (`session` oder `persistent`). `clear('session')` löscht alle Sitzungs-Keys; persistente Keys (z. B. `lastCompany`, `language`) bleiben. | A-D09, PWA-12 |
| FW-CORE-D33 | M | `SESSION_CLEANUP` (Multi-Provider): Beim Sitzungsende werden alle registrierten Bereinigungen ausgeführt (Storage, Stores, Caches, Benachrichtigungsverlauf). `@csb/auth` löst dies aus. | A-D07, T-D08, PWA-12 |

### 4.5 Feature-Flags

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-CORE-D40 | M | `FeatureFlagService` liest Flags über eine von der App gelieferte Funktion (`(config) => Record<string, boolean>`). Flag-Namen sind in der App typisiert (generischer Typparameter). | E-D08 |
| FW-CORE-D41 | M | `featureFlagGuard(flag)` als `CanMatchFn`: deaktivierte Routen sind auch per URL nicht erreichbar; Umleitung konfigurierbar (Default `/`). | N-D03 |
| FW-CORE-D42 | S | Strukturdirektive `*csbIfFeature="'flag'"` für Template-Bedingungen. | N-D04 |

### 4.6 App-Status und Wartungsmodus

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-CORE-D50 | M | `AppStatusService` führt eine von der App gelieferte Prüffunktion (z. B. `GET pagestatus`) beim Start und in einem konfigurierbaren Intervall (Default 60 s) aus, solange aktiviert. | A-D12, N-D13 |
| FW-CORE-D51 | M | Netzwerkfehler gelten **nicht** als Wartung; nur ein explizites Ergebnis „gesperrt“ aktiviert den Modus. | A-D12 |
| FW-CORE-D52 | M | `maintenanceGuard` leitet bei aktivem Modus auf die konfigurierte Route um; nach Ende des Wartungsmodus kehrt die App automatisch zurück. | N-D13, N-9 |
| FW-CORE-D53 | S | Die Prüffunktion kann Nebenwirkungen melden (z. B. erneuertes Token), die per Callback an andere Pakete weitergegeben werden. | A-D12 |

### 4.7 Routing-Hilfen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-CORE-D60 | M | `UnsavedChangesService` + `unsavedChangesGuard`: Komponenten melden `hasUnsavedChanges` (Signal). Guard und andere Auslöser (z. B. Adresswechsel) fragen über `CONFIRM_HANDLER` nach. `beforeunload` wird bei ungespeicherten Änderungen registriert. | M-6, N-D11 |
| FW-CORE-D61 | M | `legacyHashRedirect()` liest beim Start `location.hash` und navigiert auf den entsprechenden Pfad (`replaceUrl`). | N-D02, A-D16 |
| FW-CORE-D62 | S | `returnUrl`-Hilfen: sichere Übernahme nur von App-internen Pfaden (keine offenen Weiterleitungen). | A-D04 |

## 5. Tests und Abnahme

- Unit-Tests: Quellenreihenfolge und Fallback, Adapter-Aufruf, Schema (fehlende Keys, falsche Typen, unbekannte Keys, verbotene Keys), Fehlerseite, `API_URL`-Priorität, jeder Interceptor, Fehler-Mapping, Storage-Bereiche und `clear`, Feature-Flag-Guard, App-Status (Netzwerkfehler ≠ Wartung), Unsaved-Changes-Guard, Hash-Redirect.
- Abnahme: Eine Beispiel-App mit zwei Quellen startet mit jeder Quelle; ohne Quelle erscheint die Fehlerseite.

## 6. Offene Fragen

1. Eigene Schema-Validatoren oder eine Bibliothek (z. B. Zod/Valibot) als optionale Abhängigkeit?
2. Endpunkt und Format für den Fehler-Reporter (Specs 7 Logging) – Backend-Thema.
