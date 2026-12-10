# OrderMatrix – Spezifikation für die Neuentwicklung in Angular 22

## 1. Ziel und Kontext

Der bestehende OrderMatrix-Webclient (Angular 4.4, Angular Material 2.0.0-beta.12, Bootstrap 3, jQuery) wird vollständig neu in **Angular 22** geschrieben. Die Anwendung ermöglicht Händlern und Filialen das Bestellen von Artikeln in einer Wochen-/Tagesmatrix, das Verwalten eines Warenkorbs, das Einsehen von Statistiken, Archivdokumenten und Mails. Die Fachlogik und die bestehende Backend-API bleiben erhalten; die Oberfläche und die technische Basis werden erneuert.

### Verbindliche technische Vorgaben

| Thema | Anforderung |
|-------|-------------|
| Framework | Angular 22 (TypeScript, aktuelle empfohlene Muster: Standalone-Komponenten, Signals, Lazy Loading) |
| Styling | **Ausschließlich CSS** (kein SCSS, kein Sass, keine `.scss`-Dateien, keine `styleExt: scss` in der CLI-Konfiguration) |
| UI-Bibliothek | **Angular Material** (Version passend zu Angular 22), Theming über Material-Themes |
| Layout | Responsive Design für Desktop, **Tablet** und **Smartphone** |
| Installation | Als **PWA** installierbar (Web App Manifest, Service Worker, Icons) |
| Backend | Bestehende REST-API wird weiterverwendet (API-Vertrag bleibt unverändert, sofern nicht gesondert vereinbart) |

## 2. Ist-Analyse des bestehenden Projekts

### 2.1 Technischer Stand

- **Framework:** Angular 4.4.4, `@angular/cli` 1.2.6, TypeScript 2.2, RxJS 5.1, zone.js 0.8.9, Routing mit `HashLocationStrategy`.
- **UI:** `@angular/material` 2.0.0-beta.12 (nur vereinzelt genutzt, z. B. `MatDialog`), Bootstrap 3.3.7 mit Klassen wie `col-md-*`, `navbar-toggle`, `affix`, jQuery 3.1.1 (global über `scripts` eingebunden).
- **Weitere Libraries:** ngx-bootstrap, ng2-charts/chart.js, ng2-select, ng2-tree, ng2-treeview, ng-tree, ngx-mydatepicker, ngx-dropdown, ngx-virtual-scroller, ngx-translate, angular2-moment, angular-2-local-storage, file-saver, font-awesome 4.7.
- **Styling:** gemischt aus `styles.scss`, `*.scss` (5 Dateien) und `*.css` (28 Dateien) – Ziel ist eine einheitliche CSS-Basis.
- **Build/Deployment:** Azure Pipelines (`build-web-ui.yml`-Template), Build über `ng build --prod --extract-css=false --aot`.
- **Tests:** Karma/Jasmine und Protractor, nur wenige Spec-Dateien vorhanden (Ziel: neue Testabdeckung, siehe Abschnitt 9).

### 2.2 Fachliche Module (Ist)

| Bereich | Funktion (Ist) |
|---------|----------------|
| Authentifizierung | Login mit Benutzer, Passwort und Firma (Mandant, z. B. `CSB`, `CSB2`), Logout, Passwort ändern, Passwort vergessen, Admin-Route `password-admin/:user/:pw` |
| Startseite | Infotext als Dialog (sprachabhängig), Einstieg in die Module |
| Adressauswahl | Auswahl der Kundenadresse/Filiale (`address/getaddresslist`), Speicherung der Auswahl, Benutzerkonfiguration je Adresse |
| Ordermatrix – Katalog | Katalogbaum mit Gruppen und Artikeln, Breadcrumb-Navigation, Katalogsuche, Schnellsuche (`fastSearchIsActive`), Sichtbarkeitssteuerung (`setvisibility`) |
| Ordermatrix – Matrix | Erfassung von Mengen je Artikel, Tag und Kalenderwoche, Wochennavigation, Kalenderwochen-Dropdown, Speichern und „Speichern und nächste Gruppe“, Paginierung (`pagedMatrixMaxItems`), Lieferstand-Anzeige, Zeilen- und Summenanzeige, Fälligkeitsdatum (Bestelltermin) |
| Ordermatrix – Sonderverkauf/Aktionsartikel | Eigene Ansichten (`ordermatrix-view/1`, `ordermatrix-view/2`, Aktionsartikel über `matrix` mit `commercialMode`) |
| Warenkorb | Angebote je Katalog (`salesoffers/getbycatalog`), Mengen ändern, Warenkorb-Zähler im Menü, Angebotswert |
| Statistik | Diagramme zu Verkaufsdaten je Artikel (`salesorders/getstatisticdata`) |
| Archiv | Auswahl von Auswertungen (`archive/getEvaluations`), Dokumentgruppen, PDF-Abruf und Anzeige/Download |
| Mail-Postfach | Liste eingegangener Mails, Mail-Text, Anhänge, Anzahl ungelesener Mails im Header, Pop-up-Ansicht |
| BI-Auswertung | Öffnen eines externen BI-Reports in neuem Fenster (`analysis-call`) |
| Druck | Druckansicht der Matrix und weiterer Tabellen (`print`-Modul) |
| Sprache | Auswahl aus 23 konfigurierbaren Sprachen, aktuell 12 aktiv (per `settings.json` steuerbar, Übersetzungen in `assets/i18n/*.json`) |
| Session | Logout-Timer mit Restzeit-Anzeige (`showTimer`), optional Reset bei Benutzeraktivität |
| Wartungsmodus | Seite wird bei Wartung gesperrt (`pagestatus`, `MaintenanceGuard`) |
| Versionsinfo & Footer | Versionsinformation aus `version/getversioninfo`, Footer-Text je Sprache, Impressum/Datenschutz-Links |
| Benachrichtigungen | Toast-Meldungen und Benachrichtigungszentrale (`toast-notifications`) |
| Deaktivierte Module | Bestellungen (`orders`) und Reklamationen (`claims`) sind im Routing auskommentiert, aber im Code vorhanden |

### 2.3 Erkannte Schwachstellen, die in der Neuentwicklung behoben werden

1. **Hart codierte Umgebungs-URLs** in `config.development.json`, `env.json` und `assets/settings.json` (interne Hostnamen). Umgebungen müssen über Build-Konfiguration bzw. Laufzeit-Konfiguration austauschbar sein, ohne Code-Änderung.
2. **Token in `localStorage`** (Bearer-Token, Ablaufzeiten). Die Auth-Strategie ist in der Neuentwicklung zu prüfen (siehe offene Fragen).
3. **Layout nicht mobil-tauglich:** `body { overflow: hidden }`, feste Höhen, `affix`-Navigation, Bootstrap-Spalten ohne Smartphone-Variante, Mehrfach-Navigation im Header.
4. **Fehlerhafter Viewport-Tag** in `index.html` (`<meta name="viewport" width="device-width">`) – wird durch korrekten Tag ersetzt.
5. **Client-seitiger CORS-Header** (`Access-Control-Allow-Origin` als Request-Header) ist wirkungslos und wird entfernt.
6. **Globales jQuery und Bootstrap-JS** in den Build-Skripten – nicht mehr erforderlich.
7. **Doppelte/inkonsistente Navigationselemente** (z. B. `<li router-link-active>` ohne schließendes Tag im Header).
8. **Veraltete Libraries** (Angular 4, Material beta, RxJS 5, TypeScript 2.2, Node-Sass). Ersatz oder Entfernung je Library, siehe Abschnitt 3.

## 3. Technische Anforderungen

### 3.1 Architektur

- Angular 22 mit **Standalone-Komponenten**; kein NgModule-Zwang.
- **Lazy Loading** pro Fachbereich (Ordermatrix, Archiv, Mail, Einstellungen, Auth).
- **Signals** für lokalen Komponentenzustand; RxJS für HTTP-Streams.
- **HTTP-Interceptor** für Authentifizierung, Fehlerbehandlung (401/403 → Logout/Login-Weiterleitung) und Basis-URL.
- **Routing:** `PathLocationStrategy` mit korrekter `base href` (Hash-Routing entfällt; wichtig für PWA-Startseite und Deep-Links).
- **Guards:** `AuthGuard`, `MaintenanceGuard`, `PasswordAdminGuard`, `CanDeactivate` für ungespeicherte Matrixänderungen.
- Typisierte Modelle für alle API-Antworten (bestehende Modelle aus `app/**/shared` als Vorlage).

### 3.2 Konfiguration

- Umgebungsabhängige API-URL über Build-Environments (`environment.ts`, `environment.prod.ts`).
- Feature-Flags und Mandantenspezifisches über eine **Laufzeitkonfiguration**, damit ein Build für mehrere Kunden genutzt werden kann. Alle bestehenden Flags werden übernommen (siehe Abschnitt 4.12).
- **Kompatibilität der bestehenden Konfigurationsdatei (verbindlich):** `assets/settings.json` muss unverändert weiter funktionieren. Keys, Datentypen und Bedeutung bleiben erhalten, sodass bestehende Deployments ohne Anpassung laufen.
- Eine **neue Konfiguration darf eingeführt werden** (z. B. versioniertes Format `assets/config.json` mit Schema-Validierung). Die App lädt diese, sofern vorhanden, und fällt andernfalls auf `settings.json` zurück. Alternativ wird `settings.json` beim Start in das neue Modell konvertiert. Die Entscheidung ist in Abschnitt 10 offen.
- Ein Parser für das neue Format muss alle Keys aus `settings.json` abbilden können. Unbekannte Keys werden ignoriert und nicht als Fehler behandelt.
- Die API-URL wird nicht mehr in Code- oder Konfigurationsdateien mit internen Hostnamen hinterlegt. Sie wird pro Umgebung über Build-Environments oder über die Laufzeitkonfiguration gesetzt. Der bestehende Wert `apiUrl` in `settings.json` bleibt gültig.
- Keine Zugangsdaten, Tokens oder Secrets im Quellcode oder in Konfigurationsdateien.
- Die Anmeldung über OIDC/Keycloak wird optional konfiguriert (`auth.mode`, `auth.oidc` in der neuen Konfiguration bzw. `authMode`, `oidc` in `settings.json`). Fehlen die Keys, gilt das bisherige Verfahren. Die OIDC-Konfiguration enthält nur öffentliche Werte (Issuer, Client-ID), kein Client-Secret.

### 3.3 Styling (CSS)

- Ausschließlich **CSS** mit CSS-Custom-Properties für Farben, Abstände und Typografie (Theme-Variablen).
- Keine `.scss`-, `.sass`- oder `.less`-Dateien; keine Präprozessor-Abhängigkeiten (node-sass entfällt).
- Angular Material über ein Material-Theme (Farbpalette per Branding konfigurierbar, siehe Abschnitt 4.12).
- Bootstrap, jQuery und font-awesome 4.7 werden **nicht** übernommen. Icons über Material Icons oder Material Symbols; Layout über CSS Grid/Flexbox und Angular-CDK-Layout (`BreakpointObserver`).
- Komponentenstile über `styleUrl`/`styleUrls` mit `.css`-Dateien oder View Encapsulation.

### 3.4 Internationalisierung

- Mehrsprachigkeit mit bestehender Übersetzungsbasis (`assets/i18n/*.json`, 30 Dateien). Übernahme der Schlüssel, damit Übersetzungen nicht neu erstellt werden müssen.
- Sprachwechsel ohne Neuladen der Seite.
- Zahlen, Datum, Währung über die Locale des Benutzers (Standard `de-DE`).
- Die Sprachauswahl wird über `settings.json` (Flags je Sprache) gesteuert.

### 3.5 Qualität und Tests

- Unit-Tests für Services, Guards, Interceptor und Modelle (Test-Runner gemäß aktuellem Angular-Standard, z. B. Vitest oder Karma/Jasmine – Entscheidung in Abschnitt 10).
- E2E-Tests für Login, Matrix-Erfassung, Warenkorb und Responsive-Ansichten.
- Linting mit ESLint; Build muss im Azure-Pipeline-Template laufen.

### 3.6 Framework `@csb`

- Querschnittsfunktionen werden nicht in der App, sondern in einem **fachneutralen Framework** umgesetzt. Es entsteht in einem eigenen Repository und wird **paketweise über npm** eingebunden (privat auf npmjs.org, Scope `@csb`, Angular-CLI-Workspace mit ng-packagr, SemVer je Paket).
- Pakete: `@csb/core` (Konfiguration, HTTP, Fehlerbehandlung, Storage, Feature-Flags, Wartungsmodus), `@csb/auth`, `@csb/i18n`, `@csb/notifications`, `@csb/ui` (CSS-Theme, Shell, Basiskomponenten), `@csb/pwa`, `@csb/print`, `@csb/testing` sowie `@csb/eslint-config` und `@csb/tsconfig`.
- Fachliche Modelle, API-Clients, App-Konfigurationsschlüssel (z. B. `settings.json`-Flags) und Fachseiten bleiben in der App und werden über Erweiterungspunkte der Pakete eingehängt.
- Die technischen Vorgaben aus Abschnitt 1 und 3 (Angular 22, nur CSS, Angular Material, Responsive, PWA) gelten auch für das Framework.
- Spezifikation: [framework/README.md](./framework/README.md).

## 4. Funktionale Anforderungen

Die Priorität ist wie folgt: **M** = Muss, **S** = Soll, **K** = Kann.

### 4.1 Authentifizierung und Benutzerkonto

| ID | Prio | Anforderung |
|----|------|-------------|
| A-1 | M | Login mit Benutzername, Passwort und Firma (Auswahl aus `loginCompanies`). |
| A-2 | M | Nach erfolgreichem Login wird der Benutzer zur Startseite geleitet; geschützte Routen sind ohne Login nicht erreichbar. |
| A-3 | M | Logout beendet die Sitzung serverseitig und löscht lokale Sitzungsdaten. |
| A-4 | M | Bei abgelaufener Sitzung (401/403) erfolgt eine Weiterleitung zum Login mit verständlicher Meldung. |
| A-5 | M | Passwort ändern (Eingabe altes/neues Passwort, Bestätigung, Validierung). |
| A-6 | S | Passwort vergessen (Anfrage per Benutzername/E-Mail), sichtbar nur bei Flag `showForgotPassword`. |
| A-7 | S | Admin-Passwortzurücksetzung über Link `auth/password-admin/:user/:pw` bleibt erhalten (nur mit gültigem `PasswordAdminGuard`). |
| A-8 | M | Sitzungs-Timer mit Anzeige der Restzeit (Flag `showTimer`); optional Zurücksetzen bei Aktivität (`resetTimerOnActivity`). |
| A-9 | S | Token-Speicherung so gestalten, dass sie gegen XSS möglichst geschützt ist (Entscheidung in Abschnitt 10). |
| A-10 | M | Anmeldeverfahren konfigurierbar: `legacy` (bisher, Default), `oidc` (OpenID Connect, z. B. Keycloak) oder `both`. Ohne Konfiguration gilt `legacy`. Details: [01-authentifizierung.md](./module/01-authentifizierung.md), Abschnitt 7.1. |
| A-11 | M | OIDC-Anmeldung über Authorization Code Flow mit PKCE per Redirect (Public Client, kein Client-Secret). Keycloak ist Referenz-IdP; die Umsetzung bleibt IdP-neutral. |
| A-12 | M | Im OIDC-Modus: automatische Token-Erneuerung per Refresh Token, Logout auch am IdP (RP-Initiated Logout), Passwort- und Kontoverwaltung beim IdP. |
| A-13 | M | Im OIDC-Modus wird der Mandant aus einem konfigurierbaren Claim ermittelt, sonst aus `loginCompanies` gewählt. |

### 4.2 Startseite und Navigation

| ID | Prio | Anforderung |
|----|------|-------------|
| N-1 | M | Startseite mit Einstiegen in alle aktiven Module; Module werden anhand der Flags ein-/ausgeblendet. |
| N-2 | M | Infotext wird als Dialog angezeigt, sprachabhängig, aus `configuration/getinfotext`. |
| N-3 | M | Hauptnavigation: Start, Katalog/Ordermatrix, Sonderverkauf (Flag), Aktionsartikel (Flag), Warenkorb (Flag, mit Zähler), Bestellungen, Reklamationen (Flag), Archiv (Flag), BI (URL nicht leer), Mail (Flag, mit Ungelesen-Zähler). |
| N-4 | M | Auf Smartphone: Navigation als Bottom-Navigation oder Hamburger-Menü (Navigation Drawer). Auf Tablet und Desktop: Seitenleiste oder Top-Navigation. |
| N-5 | M | Aktive Menüpunkte sind visuell hervorgehoben (Route-basiert). |
| N-6 | M | Adressauswahl (Kunden-/Filialadresse) im Header; Auswahl wird gespeichert und pro Benutzer wiederhergestellt. |
| N-7 | M | Sprachauswahl im Header mit Flagge/Kürzel und Namen der Sprache. |
| N-8 | M | Footer mit Impressum-, Datenschutz-Link (URLs aus Konfiguration) und Versionsinformation. |
| N-9 | M | Wartungsmodus: Ist `pagestatus` als gesperrt markiert, wird nur eine Wartungsmeldung angezeigt. |

### 4.3 Katalog (Ordermatrix)

| ID | Prio | Anforderung |
|----|------|-------------|
| K-1 | M | Katalogliste mit Gruppen (`catalogs/getcatalogs`) und Navigation über Breadcrumb. |
| K-2 | M | Suche nach Suchbegriff (`getcatalogsbysearchterm`), auf Smartphone mit eigener Suchansicht. |
| K-3 | M | Sichtbarkeit von Katalogen und Gruppen für den Benutzer setzen (`setvisibility`, `setvisibilitygroup`); inaktive Gruppen/Artikel ausblenden. |
| K-4 | S | Kostenstellen-basierte Katalogübersicht (`getallcatalogswithcostcenter`) mit Umschaltung. |
| K-5 | M | Liste ist für große Datenmengen performant (virtuelles Scrolling oder Paginierung, `pagedMatrixMaxItems`). |

### 4.4 Ordermatrix – Erfassung

| ID | Prio | Anforderung |
|----|------|-------------|
| M-1 | M | Matrix mit Artikelzeilen und Tagesspalten für die gewählte Kalenderwoche (`ordermatrix/getordermatrix`, `getordermatrix2`, `getordermatrixforitem`). |
| M-2 | M | Mengen direkt in der Matrix erfassen; auf Touch-Geräten mit ausreichend großen Eingabefeldern (min. 44 × 44 px Touch-Target) und numerischer Tastatur. |
| M-3 | M | Wochennavigation (vor/zurück und Auswahl der Kalenderwoche über `ordermatrix/calendarweeks`). |
| M-4 | M | Gruppenauswahl (Dropdown, Flag `showCalendarWeekCombobox`) und Navigation zwischen Gruppen. |
| M-5 | M | Speichern (`ordermatrix/save`) mit Optionen „Speichern und nächste Gruppe“ und „Speichern und verlassen“ (Flag `saveWithoutShowingNextGroup`). |
| M-6 | M | Ungespeicherte Änderungen werden beim Verlassen der Seite abgefragt (`CanDeactivate`). |
| M-7 | M | Heutiger Tag ist erkennbar hervorgehoben. |
| M-8 | M | Bestelltermin (`setorderdeadline`) wird angezeigt; Anzeige Mindestbestelldatum über Flag `showMinOrderDate`. |
| M-9 | K | Bestellstatus-Spalte (vgl. Commit „Add order state column“): im Matrix-Code nicht vorhanden, nur im Modul `orders`. Bedeutung klären (siehe [04-ordermatrix.md](./module/04-ordermatrix.md), Offene Fragen). |
| M-10 | M | Artikelnummer/Host-Nummer je Artikel anzeigbar (Flag `showItemHostNo`). |
| M-11 | S | Kompakte Matrixansicht (Flag `showCompactMatrix`). |
| M-12 | S | Schnellsuche innerhalb der Matrix (Flag `fastSearchIsActive`), Artikelsuche über `itemsearch`. |
| M-13 | K | Import: `ImportState` ist im Altsystem nur das Ergebnis des Speicherns (`Ok`, `OrderRhythmError`, `ImportError`), keine eigene Importfunktion. Eine Importfunktion wird nur auf ausdrücklichen Wunsch umgesetzt. |
| M-14 | M | Aktionsartikel (`commercialMode`) und Sonderverkauf (`ordermatrix-view/2`) als eigene Ansichten. |
| M-15 | S | Druckansicht der Matrix über den Druckdialog des Browsers; auf Smartphone als lesbare Liste. |
| M-16 | M | Eine Änderung wird nur gespeichert, wenn die Eingabe gültig ist; Fehler werden als Toast angezeigt. |

### 4.5 Warenkorb (Basket)

| ID | Prio | Anforderung |
|----|------|-------------|
| W-1 | M | Anzeige aller Warenkorbpositionen je Katalog (`salesoffers/getbycatalog`) mit Menge, Einzelpreis (falls vorhanden) und Gesamtwert. |
| W-2 | M | Mengen im Warenkorb ändern (Flag `editQuantityInBasket`) und Positionen entfernen. |
| W-3 | M | Warenkorb-Zähler (Anzahl Positionen) im Menü aktuell halten. |
| W-4 | M | Angebotswert je Katalog anzeigen. |
| W-5 | S | Warenkorb ist auch auf Smartphone mit Karten-Ansicht statt Tabelle bedienbar. |

### 4.6 Statistik

| ID | Prio | Anforderung |
|----|------|-------------|
| S-1 | S | Statistik je Artikel mit Diagramm (`salesorders/getstatisticdata`) – Linien-/Balkendiagramm mit Tooltip. |
| S-2 | S | Diagramme sind responsiv (Skalierung auf Smartphone) und haben eine Tabellenalternative für Screenreader. |

### 4.7 Bestellungen und Reklamationen (deaktiviert, Entscheidung offen)

| ID | Prio | Anforderung |
|----|------|-------------|
| B-1 | K | Bestellliste je Adresse (`salesorders/getordersbyaddress`) – nur umsetzen, wenn fachlich freigegeben. |
| B-2 | K | Reklamationsmodul (Claims): Liste, Neuanlage mit Artikelpositionen, QM-Stichproben, Drucken, Löschen (`claimsmanagement/*`). Nur nach Freigabe. |

### 4.8 Archiv

| ID | Prio | Anforderung |
|----|------|-------------|
| R-1 | M | Liste der verfügbaren Auswertungen (`archive/getEvaluations`) mit Gruppierung nach Dokumentgruppen. |
| R-2 | M | Dokumente je Auswertung (`archive/documentsbyevaluation/:param`) anzeigen. |
| R-3 | M | PDF-Dokumente im Browser anzeigen oder herunterladen; auf Smartphone über nativen Viewer oder Download. |
| R-4 | M | Mimetype-Erkennung für PDF (Standard) und weitere Formate gemäß Bestand. |

### 4.9 Mail-Postfach

| ID | Prio | Anforderung |
|----|------|-------------|
| P-1 | M | Liste der Mails (`mailmanager/getmails`) mit Ungelesen-Markierung und Anzahl im Header. |
| P-2 | M | Mail-Text (`mailmanager/getmailtext/:sender/:id`) in Detailansicht oder Dialog. |
| P-3 | M | Anhänge (`mailmanager/getmailattachement/:id/:filename`) herunterladen. |
| P-4 | S | Auf Smartphone als Vollbild-Ansicht, auf Desktop als Seitenpanel. |
| P-5 | S | Postfach wird beim Öffnen aktualisiert. Ein automatisches Polling existiert im Bestand nur auskommentiert und ist nicht Teil des Umfangs, sofern nicht freigegeben (siehe offene Frage 7). |

### 4.10 Auswertungen und BI

| ID | Prio | Anforderung |
|----|------|-------------|
| I-1 | S | Auswertungs-Link (Flag `showReport`, URL `reportUrl`) öffnet den Report in einem neuen Tab/Fenster. |
| I-2 | S | BI-Link im Menü, wenn `biUrl` gesetzt ist. |

### 4.11 Benachrichtigungen

| ID | Prio | Anforderung |
|----|------|-------------|
| T-1 | M | Erfolgs-, Warn- und Fehlermeldungen als Toast (Material Snackbar) mit automatischem Ausblenden. |
| T-2 | S | Benachrichtigungszentrale mit Verlauf der letzten Meldungen. |
| T-3 | M | Fehler aus der API werden mit verständlicher Meldung angezeigt, nicht als Rohdaten. |

### 4.12 Einstellungen und Mandanten

| ID | Prio | Anforderung |
|----|------|-------------|
| E-1 | M | Alle bestehenden Flags aus `assets/settings.json` werden unterstützt, insbesondere: `showClaims`, `showOverHangingRock`, `showMails`, `showReport`, `showPromotionItems`, `showBasketButton`, `showTimer`, `showArchive`, `showCalendarWeekCombobox`, `saveWithoutShowingNextGroup`, `showForgotPassword`, `fastSearchIsActive`, `showItemHostNo`, `hideBreadCrumbsInMatrix`, `hideBottomMatrixNavigation`, `showSetDeadlineButton`, `showMinOrderDate`, `editQuantityInBasket`, `deactivateSessionRequest`, `pagedMatrixMaxItems`. |
| E-2 | M | `branding` (Name, Icon) wird für Titel, Manifest-Name und Header verwendet. |
| E-3 | M | Sprachen werden über `language`-Flags aktiviert/deaktiviert. |
| E-4 | S | Einstellungsseite (`settings`) zeigt die aktiven Einstellungen an (nur lesend für den Benutzer). |
| E-5 | M | Die bestehende `settings.json` ist unverändert lauffähig (Rückwärtskompatibilität, siehe Abschnitt 3.2). Ein Konfigurationsformat-Wechsel darf keine Änderung an bestehenden Kundendateien erzwingen. |
| E-6 | M | Fehlt die Konfigurationsdatei oder ist sie ungültig, zeigt die App eine verständliche Fehlerseite statt eines leeren Bildschirms. |

### 4.13 Druck

| ID | Prio | Anforderung |
|----|------|-------------|
| D-1 | S | Druckansicht für Matrix und Tabellen mit eigenem Druck-Stylesheet (`@media print`, CSS). |

## 5. Responsive Design (Desktop, Tablet, Smartphone)

### 5.1 Breakpoints

Die Oberfläche richtet sich nach den Breakpoints des Angular CDK (`BreakpointObserver`) bzw. folgenden CSS-Media-Queries:

| Gerätegruppe | Breite | Layout |
|--------------|--------|--------|
| Smartphone | bis 599 px | Einspaltig, Bottom-Navigation oder Drawer, Tabellen als Karten oder horizontal scrollbar mit fixierter Artikelspalte |
| Tablet | 600 px – 959 px | Zweispaltig wo sinnvoll, Seitenpanel einklappbar, Matrix mit fixierter Artikelspalte |
| Desktop | ab 960 px | Volle Matrixansicht, Seitenleiste dauerhaft sichtbar |

### 5.2 Anforderungen

| ID | Prio | Anforderung |
|----|------|-------------|
| RS-1 | M | Alle Module sind auf Smartphone (ab 360 px Breite) vollständig bedienbar; kein horizontales Scrollen der Seite (nur innerhalb der Matrix-Tabelle). |
| RS-2 | M | Tablets im Hoch- und Querformat werden unterstützt. |
| RS-3 | M | Touch-Bedienung: Ziele mindestens 44 × 44 px; keine reinen Hover-Funktionen. |
| RS-4 | M | Die Matrix bleibt auf Tablet und Smartphone nutzbar: Artikelspalte fixiert, Tage horizontal scrollbar, Eingabefelder mit `inputmode="numeric"`. |
| RS-5 | M | Dialoge (Material) sind auf Smartphone als Vollbild dargestellt. |
| RS-6 | M | Kein `overflow: hidden` auf `body`; die Seite muss auf iOS Safari und Android Chrome scrollbar sein. |
| RS-7 | M | Viewport-Meta-Tag korrekt gesetzt (`width=device-width, initial-scale=1`), `viewport-fit=cover` für Geräte mit Notch. |
| RS-8 | S | Safe-Area-Insets (`env(safe-area-inset-*)`) werden berücksichtigt. |
| RS-9 | M | Texte skalieren mit der Systemschriftgröße (keine festen `px`-Höhen für Textcontainer). |
| RS-10 | S | Querformat auf Smartphone funktioniert ohne Layoutbruch. |

## 6. Progressive Web App (PWA)

### 6.1 Installation

| ID | Prio | Anforderung |
|----|------|-------------|
| PWA-1 | M | Web App Manifest (`manifest.webmanifest`) mit `name`, `short_name` (aus `branding.name`), `start_url`, `scope`, `display: standalone`, `theme_color`, `background_color`, `lang: de`. |
| PWA-2 | M | Icons in mindestens 192 × 192 und 512 × 512 px, zusätzlich maskable-Icon (512 × 512, Safe Zone) und Apple Touch Icon (180 × 180). |
| PWA-3 | M | Installation auf Android (Chrome/Edge) und iOS (Safari „Zum Home-Bildschirm“) ist möglich. |
| PWA-4 | S | Eigener Install-Hinweis (Button „App installieren“) über das `beforeinstallprompt`-Event; auf iOS ein Hinweis mit Anleitung. |
| PWA-5 | M | Nach Installation startet die App im Standalone-Modus ohne Browser-Adressleiste; Login und Routing funktionieren dort. |
| PWA-6 | M | Die Installation erfüllt die Kriterien der Browser für PWA (HTTPS, Manifest, Service Worker). |

### 6.2 Service Worker und Caching

| ID | Prio | Anforderung |
|----|------|-------------|
| PWA-7 | M | Service Worker über `@angular/service-worker` (bzw. aktuelles PWA-Paket für Angular 22). |
| PWA-8 | M | App-Shell und statische Assets (JS, CSS, Bilder, Fonts, i18n-JSON) werden gecacht, damit die Anwendung schnell startet. |
| PWA-9 | M | **API-Daten werden nicht offline gespeichert** (Bestellungen und Warenkorb sind immer aktuell, kein Offline-Caching von Fachdaten, keine Datenlecks auf gemeinsam genutzten Geräten). |
| PWA-10 | M | Ohne Netz zeigt die App eine verständliche Offline-Seite mit Hinweis und Wiederholen-Button. |
| PWA-11 | M | Neue Versionen werden erkannt; der Benutzer erhält einen Hinweis „Neue Version verfügbar – Aktualisieren“. |
| PWA-12 | S | Das Logout löscht lokal gecachte Benutzerdaten aus Storage und Cache-Einträgen für personenbezogene Daten. |
| PWA-13 | S | Die Offline-Seite und Icons sind über den Service Worker verfügbar. |

### 6.3 Sicherheit im PWA-Kontext

- Keine Zugangsdaten im Manifest oder Service Worker.
- Service Worker nur über HTTPS (Ausnahme: `localhost` in der Entwicklung).
- Authentifizierte API-Aufrufe werden **nicht** durch den Service Worker gecacht.
- Requests an den OIDC-Identity-Provider (Discovery, Token, JWKS) werden nicht gecacht. Die Anmeldung erfolgt per Redirect, nicht per Pop-up; der Ablauf ist in installierten PWAs auf iOS und Android zu testen.

## 7. Nicht-funktionale Anforderungen

| Kategorie | Anforderung |
|-----------|-------------|
| Performance | Erstladung (LCP) < 2,5 s auf Mobilgerät mit 4G; Interaktion (INP) < 200 ms; Matrix mit mindestens 500 Artikeln flüssig scrollbar. |
| Bundle | Lazy Loading je Fachbereich; Initial-Bundle so klein wie möglich (keine jQuery-Abhängigkeit). |
| Barrierefreiheit | WCAG 2.1 AA: Kontraste, Tastatursteuerung, ARIA-Labels, Fokus-Indikatoren, Screenreader-Unterstützung für Matrix und Diagramme. |
| Browser | Aktuelle Versionen von Chrome, Edge, Firefox, Safari (Desktop, iOS, Android). |
| Sicherheit | Keine Secrets im Code; HTTP-Interceptor für Auth; Sicherheits-Header über Hosting (CSP, HSTS); XSS-Schutz über Angular-Sanitizing (kein `innerHTML` ohne Prüfung). |
| Wartbarkeit | Einheitliche Ordnerstruktur pro Feature, Linting, Modelle typisiert, keine Dateien mit SCSS. |
| Logging | Fehler im Frontend werden zentral (ErrorHandler) erfasst und mit Korrelations-ID an das Backend gemeldet. |
| Deployment | Build über bestehende Azure-Pipeline; Umgebungswechsel ohne Neubau über Laufzeitkonfiguration (`settings.json`). |

## 8. Migration und Abgrenzung

- **Backend bleibt unverändert.** Der API-Vertrag (Endpunkte, Modelle) wird übernommen. Änderungen am Backend sind nicht Teil dieser Spezifikation. **Ausnahme:** Für die Anmeldung über OIDC/Keycloak (A-10 bis A-13) muss das Backend Keycloak-Tokens akzeptieren oder einen Token-Austausch anbieten (siehe [01-authentifizierung.md](./module/01-authentifizierung.md), 7.1.11). Das bisherige Anmeldeverfahren funktioniert ohne Backend-Änderung.
- **Übersetzungen** (`assets/i18n/*.json`) werden übernommen.
- **Daten** werden nicht migriert; das Frontend liest ausschließlich über die API.
- **Nicht im Umfang** (sofern nicht freigegeben): Bestellungen (`orders`), Reklamationen (`claims`), Itemchart-Komponente (auskommentiert), `ng-tree`/`ng2-tree`-Varianten, Kundenspezifische Sonderfunktionen ohne Flag.
- **Parallelbetrieb:** Der alte Client bleibt bis zur Abnahme des neuen Clients produktiv.

## 9. Abnahmekriterien

1. Alle Muss-Anforderungen (M) sind umgesetzt und getestet.
2. Die Anwendung wird auf Desktop (Chrome, Edge), Tablet (iPad, Android-Tablet) und Smartphone (iPhone, Android) ohne Layoutfehler bedient.
3. Die App ist auf Android und iOS installierbar und startet im Standalone-Modus.
4. Lighthouse-PWA-Prüfung ist bestanden (installierbar, Manifest, Service Worker, Icons, HTTPS).
5. Lighthouse Accessibility-Score ≥ 90 für Login, Katalog und Matrix.
6. Kein SCSS im Projekt (`*.scss`, `*.sass` nicht vorhanden; `angular.json` ohne `scss`-Styleext).
7. Angular Material ist für alle Standardkomponenten genutzt (Buttons, Dialoge, Menüs, Formularfelder, Tabellen, Snackbars).
8. Alle Flags aus `settings.json` werden korrekt ausgewertet (Tests je Flag).
9. Unit-Tests für Auth, Guards, Interceptor und Matrix-Berechnungen sind vorhanden und grün.
10. Die Anmeldung über Keycloak (Modus `oidc` und `both`) ist gegen eine Keycloak-Testinstanz erfolgreich getestet; ohne OIDC-Konfiguration verhält sich die Anmeldung wie bisher.

## 10. Offene Fragen

1. **Bestellungen (`orders`) und Reklamationen (`claims`):** Sollen diese Module in der Neuentwicklung enthalten sein oder entfallen sie?
2. **Authentifizierung:** Bleibt die Token-Speicherung im Browser (`localStorage`) bestehen oder soll auf HttpOnly-Cookies bzw. Backend-Session umgestellt werden? Dies ist ein Backend-Thema.
3. **Test-Runner:** Karma/Jasmine (bisheriger Standard) oder Vitest/Jest?
4. **Chart-Bibliothek:** Ersatz für `ng2-charts`/chart.js (aktuelle Version oder alternative Library)?
5. **Branding:** Liegen Farbpalette, Logo und Schriften für das Material-Theme vor? Gibt es mehrere Themes je Mandant?
6. **Offline-Nutzung:** Ist ein reiner Online-Betrieb mit Offline-Hinweis ausreichend (aktuelle Annahme), oder sind Offline-Funktionen (z. B. Matrix-Entwurf speichern) gewünscht?
7. **Mail-Aktualisierung:** Soll das Polling beibehalten oder durch Push-Benachrichtigungen (Web Push) ersetzt werden?
8. **Zielgeräte:** Mindest-Betriebssystemversionen (iOS/Android) und Browser-Versionen?
9. **Hosting:** Wird die PWA über HTTPS auf einem bestehenden Webserver oder über den Azure-Pipeline-Deploy bereitgestellt?
10. **Importfunktion:** Im Altsystem gibt es keine Importfunktion (`ImportState` ist nur das Speicherergebnis). Wird eine Importfunktion (z. B. Datei-Upload) neu benötigt?
11. **Konfigurationsformat:** Neue Datei (z. B. `assets/config.json` mit Versionsfeld) neben `settings.json` oder neue Keys innerhalb von `settings.json`? Empfehlung: neue Datei mit Fallback auf `settings.json`.
12. **OIDC/Keycloak – Backend:** Validiert die API Keycloak-Tokens direkt, oder wird ein Token-Austausch-Endpunkt bereitgestellt? Wie werden Benutzer und Mandant zugeordnet? Weitere OIDC-Fragen: [01-authentifizierung.md](./module/01-authentifizierung.md), Offene Fragen 8–14.
13. **Framework `@csb`:** CI-System und Name des Framework-Repositorys, npm-Organisation `csb` (kostenpflichtiger Plan für private Pakete) und Zugriffsrechte. Details: [framework/00-repository-und-release.md](./framework/00-repository-und-release.md#7-offene-fragen).

## 11. Annahmen

- Die Backend-API ist unverändert verfügbar und liefert dieselben Modelle.
- Mandanten werden über dasselbe Frontend mit unterschiedlicher Laufzeitkonfiguration bedient.
- Die Anwendung wird ausschließlich von angemeldeten Geschäftskunden genutzt; eine öffentliche Registrierung ist nicht vorgesehen.

## 12. Fachliche Module – Detailspezifikation

Ausführliche Detailspezifikationen je Modul (Funktionsanalyse des Altsystems mit Codebelegen, Datenmodelle, Detailanforderungen, Responsive-Verhalten) stehen in separaten Dateien unter [module/](./module/README.md). Dieser Abschnitt fasst sie zusammen.

Diese Spezifikation beschreibt je Modul Zweck, steuernde Flags, verwendete Endpunkte, Datenmodelle, Abläufe, Zustände und Abnahmekriterien. Die Endpunkte sind die Verträge der bestehenden Backend-API und bleiben unverändert. Die Pfade sind relativ zur konfigurierten `apiUrl`.

Allgemeine Regeln für alle Module:
- Jeder Request sendet das Bearer-Token. Antwortet die API mit 401 oder 403, wird die Sitzung beendet und zur Anmeldung weitergeleitet (siehe 12.1).
- Ladezustände werden mit Skeleton oder Fortschrittsanzeige (`MatProgressBar`/`MatSpinner`) dargestellt. Leere Listen zeigen einen Hinweistext.
- Fehler werden als Snackbar (`MatSnackBar`) gemeldet. Die Texte sind übersetzbar (i18n).
- Alle Module sind auf Desktop, Tablet und Smartphone bedienbar (Abschnitt 5).

### 12.1 Authentifizierung und Sitzung (A)

- **Flags:** `showForgotPassword`, `loginCompanies`, `comKey`, `branding`, `deactivateSessionRequest`, `showTimer`, `resetTimerOnActivity`.
- **Login:** `POST account/login` mit `userName`, `password`, `companyKey`. Die Antwort enthält `access_token` (gespeichert unter dem Storage-Key `auth_token`), `expires`, `expires_in`, `Webpage` und den Benutzer. Die Werte werden im Speicher und im Storage abgelegt (Token-Strategie siehe Abschnitt 10).
- **Logout:** `POST account/logout`. Anschließend werden alle Sitzungsdaten gelöscht, auch die Adresse und der Warenkorb-Cache.
- **Mandantenwahl:** Liste aus `loginCompanies`. Der zuletzt gewählte Mandant (`lastCompany`) wird vorausgewählt.
- **Passwort vergessen:** `user/forgotpassword` (nur bei `showForgotPassword`). Eine Bestätigung wird immer angezeigt, unabhängig davon, ob der Benutzer existiert.
- **Passwort ändern:** `user/changepassword`. Das alte Passwort prüft der Server beim Ändern. `user/checkuserpassword/{user}/{pw}` wird nur beim Aufruf über den Passwort-Link (`password-admin/:user/:pw`) verwendet, um den Link zu validieren.
- **Sitzungszeit:** Läuft die Sitzung ab (`expires`), wird der Benutzer nach Ablauf auf die Anmeldung geleitet. Mit `showTimer` wird die Restzeit angezeigt. Mit `resetTimerOnActivity` setzt jede Eingabe (Maus, Tastatur, Touch) die Zeit zurück.
- **Validierung:** Benutzername und Passwort sind Pflichtfelder. Fehlgeschlagene Anmeldungen zeigen eine allgemeine Meldung, die keine Hinweise auf existierende Benutzer gibt.
- **Akzeptanz:** Nach Logout ist keine geschützte Route mehr erreichbar. Ein abgelaufenes Token führt zur Anmeldung, ohne dass Daten verloren gehen, die bereits gespeichert wurden.
- **OIDC/Keycloak (A-10 bis A-13):** Konfigurierbarer Modus `legacy`/`oidc`/`both`. Im OIDC-Modus Anmeldung per Redirect zum IdP (Code Flow + PKCE), Token-Erneuerung per Refresh Token, Logout auch am IdP, Passwortfunktionen beim IdP, Mandant aus Claim oder Auswahl. Vollständige Spezifikation: [01-authentifizierung.md](./module/01-authentifizierung.md), Abschnitt 7.1.

### 12.2 Startseite, Navigation und Adressauswahl (N)

- **Flags:** `hideBreadCrumbsInMatrix`, `showTimer`, `showMails`, `showArchive`, `showReport`, `showClaims`, `showBasketButton`.
- **Adressen:** `address/getaddresslist` liefert die Liste der Adressen (`addressKey`, `searchTerm`, `name1` bis `name4`). Die Auswahl wird im Header angeboten und als `address` im Storage gespeichert.
- **Adresswechsel:** Ein Wechsel lädt Benutzerkonfiguration (`configuration/userconfig/{addr}`), Warenkorb und Katalog neu. Offene, nicht gespeicherte Eingaben werden vorher abgefragt.
- **Benutzerkonfiguration:** Liefert `minimumOrderValue`, `maximumOrderValue` und `currency`. Die Werte gelten für die Warenkorb-Prüfung (12.5).
- **Menü:** Die Menüpunkte werden nur angezeigt, wenn das zugehörige Flag aktiv ist. Nicht aktive Routen sind auch direkt über die URL nicht erreichbar.
- **Infotext:** `configuration/getinfotext` wird auf der Startseite angezeigt.
- **Wartungsmodus:** `pagestatus` wird beim Start geprüft. Ist die Anwendung im Wartungsmodus, wird eine Wartungsseite statt der Anwendung angezeigt.
- **Versionsinfo:** `version/getversioninfo` wird im Footer oder in den Einstellungen angezeigt.
- **Akzeptanz:** Die Navigation funktioniert mit Browser-Zurück und Deep-Links. Im Hash-Routing bleiben Adresse und Filter nach einem Reload erhalten.

### 12.3 Katalog (K)

- **Flags:** `fastSearchIsActive`, `showItemHostNo`, `showPromotionItems`, `showCompactMatrix`.
- **Endpunkte:** `catalogs/getcatalogs/{addr}` (Liste), `catalogs/getcatalogsbysearchterm/{addr}/{term}` (Suche), `getallcatalogswithcostcenter/{addr}` (Kostenstellen).
- **Suche:** Die Suche wird per Absenden ausgelöst (Live-Suche mit Entprellung ist optional und bräuchte ein neues Flag). `fastSearchIsActive` steuert im Altsystem die Schnellbestell-Matrix je Artikel in der Trefferliste und behält diese Bedeutung (siehe [03-katalog.md](./module/03-katalog.md), K-F10).
- **Sichtbarkeit:** `catalogs/setvisibility/` (PUT) und `setvisibilitygroup/` (PUT) setzen die Sichtbarkeit von Artikeln bzw. Gruppen je Adresse (`addressId`, `itemId`, `visible`).
- **Artikelnummer:** Mit `showItemHostNo` wird die Artikelnummer des Hosts angezeigt.
- **Akzeptanz:** Ein Katalogwechsel setzt Suchbegriff und Filter zurück. Die Ergebnisliste bleibt bei Fehlern sichtbar, und die Fehlermeldung erscheint darüber.

### 12.4 Ordermatrix – Erfassung (M)

Herzstück der Anwendung. Die Berechnung ist durch Unit-Tests abzusichern.

- **Flags:** `showCompactMatrix`, `pagedMatrixMaxItems`, `showLastRow`, `saveWithoutShowingNextGroup`, `showCalendarWeekCombobox`, `showSetDeadlineButton`, `showMinOrderDate`, `hideBottomMatrixNavigation`, `showPromotionItems`, `editQuantityInBasket`.
- **Laden:** `ordermatrix/getordermatrix/{addr}/{catalogId}/{groupId}/{yyyy-MM-dd}/{days}`. Mit `showCompactMatrix` wird `getordermatrix2` verwendet. Für einzelne Artikel gilt `getordermatrixforitem/...` mit `itemId`. Das Startdatum wird ohne Zeitzonenversatz als `yyyy-MM-dd` gesendet.
- **Kalenderwochen:** `ordermatrix/calendarweeks/{addr}` füllt die Wochenauswahl. Die Startdaten werden in `Date` umgewandelt.
- **Aktionsartikel und Sonderverkauf:** Im Aktionsmodus werden Katalog 0 und Gruppe 0 verwendet.
- **Eingabe:** Je Artikel und Tag wird eine Menge erfasst. Die Zelle hält die bisherige Menge (`quantity`) und die neue Menge (`newQuantity`). Geänderte Zellen sind markiert (`hasChanged`). Eine Menge von 0 oder leer bedeutet "keine Bestellung". Ungültige Eingaben (negativ, nicht ganzzahlig) werden abgelehnt.
- **Bestellzeitpunkt:** Zellen mit `isEditable = false` sind nicht änderbar. `isLastChance` markiert die letzte Bestellmöglichkeit. `orderDateTimeTill` wird als Hinweis angezeigt.
- **Speichern:** `ordermatrix/save?addressId=` (POST) sendet alle geänderten Positionen als `OrderItem[]` (`itemId`, `quantity`, `date`, `catalogId`, `catalogGroupId`). Nur geänderte Zellen werden gesendet.
- **Speicherergebnis (`state`):**
  - `0`: erfolgreich. Änderungen werden als gespeichert markiert.
  - `1`: Der Bestellzeitpunkt eines oder mehrerer Artikel ist abgelaufen. `errorText` enthält die betroffenen Artikel.
  - `2`: Fehler mit Text in `errorText`.
- **HTTP-Fehler beim Speichern:**
  - `400`: Verfügbare Menge reicht nicht aus.
  - `405`: Liste der Artikel mit abgelaufenem Bestellzeitpunkt (kommagetrennt im Body).
  - `500`: Verbindungsproblem zum Server.
- **Speichermodi:** Speichern (bleiben), Speichern und Weiter (nächste Gruppe), Speichern und Beenden (zurück zum Katalog).
- **Bestellzeitpunkt setzen:** `setorderdeadline/{addr}/{cat}/{grp}/{date}` (PUT), nur mit `showSetDeadlineButton`.
- **Ungespeicherte Änderungen:** Beim Verlassen der Matrix oder beim Adresswechsel wird eine Bestätigung angezeigt.
- **Akzeptanz:**
  - Nur geänderte Zellen werden gesendet.
  - Jeder Fehlercode (400, 405, 500, state 1 und 2) erzeugt die passende Meldung.
  - Nach erfolgreichem Speichern sind alle Zellen unmarkiert.
  - Auf dem Smartphone ist die Matrix horizontal scrollbar und die Eingabe per Zahlentastatur möglich.

### 12.5 Warenkorb (W)

- **Flags:** `showBasketButton`, `editQuantityInBasket`, `showMinOrderDate`.
- **Endpunkt:** `salesoffers/getbycatalog/{addr}` liefert Katalogangebote mit Positionen (`itemId`, `description`, `quantityUnit`, `group`, `quantity`, `unit`).
- **Datenhaltung:** Der Warenkorb wird im Dienst gecacht und über einen ReplaySubject bereitgestellt. Er wird bei Adresswechsel neu geladen.
- **Mindest- und Höchstbestellwert:** Die Summe wird gegen `minimumOrderValue` und `maximumOrderValue` aus der Benutzerkonfiguration geprüft. Ist eine Grenze verletzt, wird der Bestellwert farblich markiert und ein Hinweis mit Währung (`currency`) angezeigt (Ist-Verhalten: nur Hinweis, keine Sperre; ob eine Sperre gewünscht ist, ist offen, siehe [05-warenkorb.md](./module/05-warenkorb.md)). Ein Wert von 0 bzw. leer bedeutet "keine Grenze".
- **Mengenänderung:** Mit `editQuantityInBasket` können Mengen direkt im Warenkorb geändert werden. Die Speicherung erfolgt wie in 12.4.
- **Akzeptanz:** Der Warenkorb zeigt die Summe aktuell an. Bei Verletzung der Grenzen wird der Hinweis sichtbar angezeigt.

### 12.6 Statistik (S)

- **Endpunkt:** `salesorders/getstatisticdata/{addressId}/{itemId}/{days}/{calWeekBack}` liefert `data` (Zahlenreihe) und `label`.
- **Darstellung:** Liniendiagramm mit Beschriftungen. Die Chart-Bibliothek ist offen (Abschnitt 10).
- **Parameter:** Zeitraum in Tagen und Rückblick in Kalenderwochen werden per Auswahl gesetzt. Ein Wechsel lädt die Daten neu.
- **Akzeptanz:** Die Statistik ist auf dem Smartphone lesbar (Diagramm skaliert, Legende umbrochen).

### 12.7 Archiv (R)

- **Flags:** `showArchive`.
- **Auswertungen:** `archive/getEvaluations` liefert `EvaluationId` und `EvaluationDesc`.
- **Dokumentsuche:** `archive/documentsbyevaluation/{eval}/{from}/{till}/{addr}`. Der Zeitraum (Von/Bis) ist Pflicht und darf nicht umgekehrt sein.
- **Dokument öffnen:** `archive/getdocument/{encryptedKey}`. Fehlt der MIME-Typ, wird `application/pdf` angenommen. Das Dokument öffnet sich im Viewer oder als Download.
- **Metadaten:** Dokumentname, Erweiterung, Gruppe, Datum, Projekt. Die Liste ist sortier- und filterbar.
- **Akzeptanz:** Ein Dokument kann auf dem Smartphone geöffnet oder heruntergeladen werden. Ungültige Zeiträume werden vor dem Request abgelehnt.

### 12.8 Mail-Postfach (P)

- **Flags:** `showMails`.
- **Endpunkte:** `mailmanager/getmails/` (Liste mit `id`, `subject`, `sender`, `date`, `status`, `hasAttachements`), `getmailtext/{sender}/{id}` (Inhalt), `getmailattachement/{id}/{filename}/` (Anhang).
- **Aktualisierung:** Die Liste wird beim Öffnen geladen. Ein automatisches Polling existiert im Altsystem nur auskommentiert und wird nicht übernommen (Abschnitt 10, Frage 7).
- **Status:** Ungelesene Mails werden hervorgehoben. Der Status wird nach dem Öffnen aktualisiert.
- **Anhänge:** Download pro Datei. Der Dateiname wird für den Request URL-kodiert.
- **Akzeptanz:** Der Mail-Text wird sicher dargestellt (HTML wird bereinigt, keine Skripte), Anhänge lassen sich herunterladen.

### 12.9 Auswertungen und BI (I)

- **Flags:** `showReport`, `reportUrl`, `biUrl`.
- **Verhalten:** Die Auswertungen öffnen sich als externe URL in einem neuen Tab oder Fenster. Die Benutzerdaten (Token, Webpage, Benutzer, Itemkey) werden über den Analysis-Call-Mechanismus übergeben, sofern vorhanden. Die Übergabe darf keine Zugangsdaten im Klartext in der URL enthalten.
- **Akzeptanz:** Bei deaktiviertem Flag ist der Einstiegspunkt nicht sichtbar. Bei Popup-Blockern erscheint ein Hinweis mit Link.

### 12.10 Benachrichtigungen

- **Umsetzung:** Zentral über `MatSnackBar`. Erfolgs-, Fehler- und Hinweistyp mit unterschiedlicher Farbe und Dauer (Fehler bleiben länger sichtbar).
- **Akzeptanz:** Mehrere Meldungen erscheinen nacheinander, nicht übereinander. Auf Smartphones liegen Meldungen oberhalb der Tab-Leiste.

### 12.11 Einstellungen, Mandanten und Branding (E)

- Anforderungen siehe Abschnitt 4.12 (E-1 bis E-6) und Abschnitt 3.2 (Konfiguration).
- **Akzeptanz:** Ein Mandantenwechsel über eine andere Konfigurationsdatei ändert Branding, Flags und Sprachen ohne Neubau der Anwendung.

### 12.12 Druck (D)

- **Umsetzung:** Eigene Druckansicht für Matrix und Tabellen per `@media print` in CSS. Navigation und Eingabeelemente werden ausgeblendet.
- **Akzeptanz:** Eine Matrix ist auf A4 lesbar gedruckt, mit Adresse, Datum und Zeitraum im Kopf.

### 12.13 Bestellungen (`orders`) und Reklamationen (`claims`)

- Status offen (Abschnitt 10, Frage 1). Der Lazy-Load-Eintrag in `app-routing.module.ts` ist auskommentiert, aber `OrdersModule` und `ClaimsModule` werden in `app.module.ts` direkt importiert. Die Routen sind damit vermutlich weiterhin per URL erreichbar (im laufenden System zu prüfen). Bei Aufnahme gelten die Endpunkte `salesorders/*` und `claimsmanagement/*` als Basis. Details: [13-bestellungen.md](./module/13-bestellungen.md), [14-reklamationen.md](./module/14-reklamationen.md).
