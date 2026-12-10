# Modul Startseite, Navigation und Adressauswahl (N)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.2 / 12.2.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Das Modul bildet den Anwendungsrahmen: Header mit Logo, Hauptnavigation, Adress-(Filial-)auswahl, Sprachauswahl, Benutzeraktionen und Warenkorb-Zähler; Startseite mit Kacheln zu den Fachmodulen und Infotext-Dialog; Footer mit kundenspezifischem Text und Versionsinformation; Wartungsanzeige sowie das Routing der Anwendung.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [app.component.ts](../../app/app.component.ts#L26) / [.html](../../app/app.component.html#L1) | Component | Rahmen: Header, Inhalt, Mail-Seitenleiste, Wartungshinweis, Footer; Branding und Timer-Reset (siehe Module A, E). |
| [app-routing.module.ts](../../app/app-routing.module.ts#L9) | Routing | Wurzelrouten. |
| [app.module.ts](../../app/app.module.ts#L34) | NgModule | Importiert alle Feature-Module eager; `HashLocationStrategy`, `LOCALE_ID = de-DE` ([#L71-L72](../../app/app.module.ts#L71)). |
| [header.component.ts](../../app/header/header.component.ts#L19) / [.html](../../app/header/header.component.html#L1) | Component | Logo, Adressauswahl, Navigation, Mail-Button, Timer, Sprache, Passwort, Logout, Toasts. |
| [home.component.ts](../../app/home/home.component.ts#L18) / [.html](../../app/home/home.component.html#L1) | Component | Startseite mit Kacheln, Infotext-Auslösung. |
| [infotext.component.ts](../../app/home/infotext.component.ts#L12) / [.html](../../app/home/infotext.component.html#L1) | Component (Dialog) | Anzeige des Infotexts als HTML. |
| [address.component.ts](../../app/address/components/address.component.ts#L15) / [.html](../../app/address/components/address.component.html#L1) | Component | Dropdown mit Suche zur Adressauswahl. |
| [address.service.ts](../../app/address/services/address.service.ts#L11) | Service | Adressliste, aktuelle Adresse, Benutzerkonfiguration je Adresse. |
| [address.model.ts](../../app/address/models/address.model.ts#L1), [user-configuration.model.ts](../../app/address/models/user-configuration.model.ts#L1) | Model | Adresse, Benutzerkonfiguration. |
| [address.module.ts](../../app/address/address.module.ts#L8) | NgModule | Deklariert/exportiert `AddressComponent`, stellt `AddressService` bereit. |
| [footer.component.ts](../../app/footer/footer.component.ts#L14) / [.html](../../app/footer/footer.component.html#L1) | Component | Kundenspezifischer Footer-Text, Version. |
| [footer.service.ts](../../app/footer/services/footer.service.ts#L12) | Service | Lädt Footer-Datei und Versionsinfo. |
| [maintenance.guard.ts](../../app/core/maintenance.guard.ts#L11) | Guard | Gibt immer `true` zurück (Prüfung auskommentiert). |
| [basecontroller.ts](../../app/common/basecontroller.ts#L5) | Basisklasse | `authentificationData`, Hilfsfunktionen für aktive Routen. |
| [core/emitter.service.ts](../../app/core/emitter.service.ts#L7) | Service (statisch) | Globaler Event-Bus über statische `EventEmitter`. |
| [shared/services/emitter.service.ts](../../app/shared/services/emitter.service.ts#L4) | Service (Instanz) | Zweiter, instanzbasierter Event-Bus. |

### 2.2 Routen und Guards

| Route | Ziel | Guards | Beleg |
|-------|------|--------|-------|
| `home` | HomeComponent | `AuthGuard`, `MaintenanceGuard` | [app-routing.module.ts#L10](../../app/app-routing.module.ts#L10) |
| `home/password-admin/:user/:pw` | Redirect `auth/password-admin/:user/:pw` | – | [#L11](../../app/app-routing.module.ts#L11) |
| `ordermatrix` | Lazy `OrderMatrixModule` | `AuthGuard`, `MaintenanceGuard` | [#L13](../../app/app-routing.module.ts#L13) |
| `orders`, `claims` | im Root-Routing auskommentiert | – | [#L20-L21](../../app/app-routing.module.ts#L20) |
| `auth` | Lazy `AuthenticationModule` | `MaintenanceGuard` | [#L22](../../app/app-routing.module.ts#L22) |
| `settings` | SettingsComponent | `AuthGuard`, `MaintenanceGuard` | [#L23](../../app/app-routing.module.ts#L23) |
| `''` | Redirect `home` | – | [#L24](../../app/app-routing.module.ts#L24) |
| `**` | Redirect `home` | – | [#L25](../../app/app-routing.module.ts#L25) |

- Hash-Routing über `HashLocationStrategy` ([app.module.ts#L72](../../app/app.module.ts#L72)).
- `OrdersModule` und `ClaimsModule` werden eager im `AppModule` importiert ([app.module.ts#L50-L51](../../app/app.module.ts#L50)) und bringen eigene `forChild`-Routen mit (`orders` [orders-routing.module.ts#L11](../../app/orders/orders-routing.module.ts#L11), `claims` [claims.routing.ts#L12](../../app/claims/claims.routing.ts#L12)). Die Routen sind damit trotz Auskommentierung erreichbar und **nicht** über `showClaims` geschützt. Gleiches gilt für `archive` ([archive.routing.ts#L9](../../app/archive/archive.routing.ts#L9)), das nicht über `showArchive` geschützt ist.

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `showOverHangingRock` | boolean | Menüpunkt und Kachel „Sonderverkauf“ ([header.component.ts#L51](../../app/header/header.component.ts#L51), [header.component.html#L35](../../app/header/header.component.html#L35), [home.component.ts#L46](../../app/home/home.component.ts#L46), [home.component.html#L25](../../app/home/home.component.html#L25)). |
| `showPromotionItems` | boolean | Menüpunkt und Kachel „Werbeartikel“ ([header.component.html#L42](../../app/header/header.component.html#L42), [home.component.html#L42](../../app/home/home.component.html#L42)). |
| `showBasketButton` | boolean | Menüpunkt „Warenkorb“ mit Zähler ([header.component.html#L49](../../app/header/header.component.html#L49)). |
| `showClaims` | boolean | Menüpunkt „Reklamationen“, Kachel „Reklamationsmanagement“ ([header.component.html#L64](../../app/header/header.component.html#L64), [home.component.html#L61](../../app/home/home.component.html#L61)). |
| `showArchive` | boolean | Menüpunkt und Kachel „Archiv“ ([header.component.html#L71](../../app/header/header.component.html#L71), [home.component.html#L78](../../app/home/home.component.html#L78)). |
| `showMails` | boolean | Mail-Button im Header ([header.component.html#L84](../../app/header/header.component.html#L84)). |
| `biUrl` | string | Menüpunkt „BI“ als externer Link, sichtbar bei `biUrl !== ''` ([header.component.html#L77-L82](../../app/header/header.component.html#L77)). |
| `showTimer` | boolean | Restzeit im Header (Details Modul A). |
| `deactivateSessionRequest` | boolean | Seitenstatus-Polling und damit Wartungsmodus (Modul A, A-F09). |
| `reportUrl` | string | Wird in `HomeComponent` gelesen, aber nicht im Template verwendet ([home.component.ts#L49](../../app/home/home.component.ts#L49)). |
| `hideBreadCrumbsInMatrix`, `showReport` | boolean | In Specs 12.2 genannt, im Navigationsmodul **nicht** ausgewertet (`hideBreadCrumbsInMatrix` nur in der Matrix, `showReport` nirgends, siehe Modul E). |
| `imprintUrl`, `privacyUrl` | string | Im Modell vorhanden, im Code **nicht** ausgewertet; Impressum/Datenschutz kommen nur über die Footer-Textdatei (Annahme). |

## 3. Funktionen

### N-F01 Anwendungsrahmen

- **Auslöser:** Start der Anwendung.
- **Ablauf:**
  1. `AppComponent` setzt Branding, registriert den Mail-Seitenleisten-Zustand und den Timer-Reset und konfiguriert die Übersetzung ([app.component.ts#L31-L40](../../app/app.component.ts#L31)).
  2. Layout: `scrollarea` mit Header, Inhalt (`appcontent`) und Footer außerhalb ([app.component.html#L1-L16](../../app/app.component.html#L1)).
  3. Bei angemeldetem Benutzer wird die Mail-Liste eingeblendet, wenn der Event `state` den Wert `'in'` liefert ([app.component.ts#L42-L51](../../app/app.component.ts#L42), [app.component.html#L7-L10](../../app/app.component.html#L7)).
  4. Der `router-outlet` wird bei Wartungsmodus ausgeblendet (N-F11).
- **API:** keine.
- **Geschäftsregeln:** Feste Höhen über `calc(100% ± …)` ([app.component.css#L35-L48](../../app/app.component.css#L35)); Ein-/Ausblend-Animation auskommentiert ([app.component.ts#L13-L24](../../app/app.component.ts#L13)).
- **Beleg:** [app.component.ts](../../app/app.component.ts#L26), [app.component.html](../../app/app.component.html#L1).

### N-F02 Routing und Standardweiterleitungen

- **Auslöser:** URL-Aufruf, Navigation.
- **Ablauf:** Leere Route und unbekannte Routen → `home` ([app-routing.module.ts#L24-L25](../../app/app-routing.module.ts#L24)); `home` erfordert Anmeldung ([#L10](../../app/app-routing.module.ts#L10)), sonst `/auth` ([auth.guard.ts#L14](../../app/core/auth.guard.ts#L14)).
- **API:** keine.
- **Geschäftsregeln:** Hash-URLs (`/#/home`) ([app.module.ts#L72](../../app/app.module.ts#L72)). Ein Kommentar begründet die Auskommentierung von `orders`/`claims` mit mehrfacher Instanziierung des Übersetzungsdienstes bei Lazy Loading ([app-routing.module.ts#L14-L19](../../app/app-routing.module.ts#L14)).
- **Beleg:** [app-routing.module.ts](../../app/app-routing.module.ts#L9).

### N-F03 Startseite mit Kacheln

- **Auslöser:** Route `home`.
- **Ablauf:**
  1. Flags laden (`showOverHangingRock`, `showClaims`, `showArchive`, `reportUrl`, `showPromotionItems`) ([home.component.ts#L45-L51](../../app/home/home.component.ts#L45)).
  2. Kacheln (Icon, Titel, Untertitel), linke Spalte:
     - „Bestellprozess“ / „Kataloge durchsuchen und Bestellungen tätigen“ → `/ordermatrix/ordermatrix-view/1` (immer) ([home.component.html#L8-L24](../../app/home/home.component.html#L8), [de_DE.json#L1065](../../assets/i18n/de_DE.json#L1065), [#L1070](../../assets/i18n/de_DE.json#L1070)).
     - „Sonderverkauf“ / „Sonderverkauf durchsuchen und Bestellungen tätigen“ (fest deutsch) → `/ordermatrix/ordermatrix-view/2` bei `showOverHangingRock` ([#L25-L41](../../app/home/home.component.html#L25)).
     - „Werbeartikel“ / „Aktuell beworbene Artikel“ → `/ordermatrix/matrix;commercialMode=true` bei `showPromotionItems` ([#L42-L58](../../app/home/home.component.html#L42), [de_DE.json#L1067](../../assets/i18n/de_DE.json#L1067), [#L1052](../../assets/i18n/de_DE.json#L1052)).
  3. Rechte Spalte nur bei `showClaims`: „Reklamationsmanagement“ / „Reklamationen erfassen“ → `/claims` ([#L61-L77](../../app/home/home.component.html#L61)); darin „Archiv“ (fest deutsch) → `/archive/menu` bei `showArchive` ([#L78-L93](../../app/home/home.component.html#L78)).
  4. Ladeanzeige `LoadingAnalysisLink`, solange der Analysis-Call einen Link lädt ([home.component.html#L3-L7](../../app/home/home.component.html#L3), [home.component.ts#L54-L56](../../app/home/home.component.ts#L54)).
- **API:** keine (Infotext siehe N-F04).
- **Geschäftsregeln:** Keine Kacheln für Warenkorb, Mail, BI. Die Archiv-Kachel ist an `showClaims` gekoppelt (siehe Abschnitt 10).
- **Beleg:** [home.component.html](../../app/home/home.component.html#L1), [home.component.ts](../../app/home/home.component.ts#L44).

### N-F04 Infotext-Dialog

- **Auslöser:** `isAuthorizedSubject` sendet einen Wert (nach Login in derselben Seitensitzung) ([home.component.ts#L58-L60](../../app/home/home.component.ts#L58)).
- **Ablauf:**
  1. `GET configuration/getinfotext` ([authentication.service.ts#L132-L139](../../app/authentication/shared/authentication.service.ts#L132)).
  2. Ist der Text nicht leer und `infoTextIsLoaded` noch `false`: `MatDialog` mit `InfoTextComponent` (350 × 650 px) öffnen ([home.component.ts#L84-L91](../../app/home/home.component.ts#L84)).
  3. Nach 500 ms wird der Text über den Event `infoText` an den Dialog übergeben ([#L92](../../app/home/home.component.ts#L92)); der Dialog setzt ihn mit `bypassSecurityTrustHtml` als HTML ([infotext.component.ts#L21-L23](../../app/home/infotext.component.ts#L21), [infotext.component.html#L2](../../app/home/infotext.component.html#L2)).
  4. `infoTextIsLoaded = true`; der Dialog erscheint bis zum Logout nicht erneut ([home.component.ts#L93](../../app/home/home.component.ts#L93), [authentication.service.ts#L78](../../app/authentication/shared/authentication.service.ts#L78)).
  5. Schaltfläche „Schließen“ (fest deutsch) ([infotext.component.html#L5](../../app/home/infotext.component.html#L5)).
- **API:** `GET configuration/getinfotext` → string (HTML).
- **Geschäftsregeln:** Der Request enthält keinen Sprachparameter. Annahme: Die Sprachabhängigkeit (Specs N-2) entsteht serverseitig, z. B. über den `Accept-Language`-Header des Browsers.
- **Fehlerfälle:** Fehler werden nicht angezeigt (kein Fehler-Handler, [home.component.ts#L85](../../app/home/home.component.ts#L85)).
- **Beleg:** [home.component.ts#L84-L96](../../app/home/home.component.ts#L84), [infotext.component.ts](../../app/home/infotext.component.ts#L12).

### N-F05 Hauptnavigation im Header

- **Auslöser:** Anzeige des Headers (immer).
- **Ablauf:**
  1. Logo (CSS-Hintergrund `company_brand.png`) mit Link `/home` ([header.component.html#L5-L6](../../app/header/header.component.html#L5), [styles.scss#L78-L83](../../styles.scss#L78)).
  2. Nur bei Anmeldung: Adressauswahl (N-F08/N-F09) ([header.component.html#L8-L11](../../app/header/header.component.html#L8)) und Menü ([#L19-L83](../../app/header/header.component.html#L19)):

     | Menüpunkt (i18n de) | Ziel | Bedingung | Beleg |
     |---------------------|------|-----------|-------|
     | „Hauptmaske“ | `/` | immer | [#L22-L27](../../app/header/header.component.html#L22) |
     | „Bestellkataloge“ | `/ordermatrix/ordermatrix-view/1` | immer | [#L28-L33](../../app/header/header.component.html#L28) |
     | „Sonderverkauf“ (fest deutsch) | `/ordermatrix/ordermatrix-view/2` | `showOverHangingRock` | [#L34-L40](../../app/header/header.component.html#L34) |
     | „Werbeartikel“ | `/ordermatrix/matrix;commercialMode=true` | `showPromotionItems` | [#L41-L47](../../app/header/header.component.html#L41) |
     | „Warenkorb“ + Zähler | `/ordermatrix/basket` | `showBasketButton` | [#L48-L56](../../app/header/header.component.html#L48) |
     | „Bestellungen“ | `/orders/orderlist` | **immer** | [#L57-L62](../../app/header/header.component.html#L57) |
     | „Reklamationen“ | `/claims/claimsmanager` | `showClaims` | [#L63-L69](../../app/header/header.component.html#L63) |
     | „Archiv“ | `/archive/menu` | `showArchive` | [#L70-L76](../../app/header/header.component.html#L70) |
     | „BI“ | `biUrl` in neuem Tab | `biUrl !== ''` | [#L77-L82](../../app/header/header.component.html#L77) |
     | Mail-Button | Mail-Seitenleiste | `isAuth && showMails` | [#L84-L85](../../app/header/header.component.html#L84) |

  3. Hamburger-Schaltfläche (Bootstrap-Collapse für den rechten Bereich) ([#L86-L93](../../app/header/header.component.html#L86)).
  4. Restzeit-Anzeige (Modul A) ([#L94-L98](../../app/header/header.component.html#L94)).
  5. Rechter Bereich: Sprachauswahl (immer, auch vor Login), „Passwort ändern“ und „Abmelden“ bei Anmeldung ([#L102-L118](../../app/header/header.component.html#L102)).
  6. Toast-Container ([#L122](../../app/header/header.component.html#L122)).
- **API:** keine (Adressliste siehe N-F08).
- **Geschäftsregeln:** Die Navigation ist `affix` (Bootstrap-JS, `data-offset-top="100"`) ([#L14-L16](../../app/header/header.component.html#L14)). Texte: „Hauptmaske“, „Bestellkataloge“, „Werbeartikel“, „Warenkorb“, „Bestellungen“, „Reklamationen“, „Archiv“ ([de_DE.json#L1059](../../assets/i18n/de_DE.json#L1059), [#L728](../../assets/i18n/de_DE.json#L728), [#L1067](../../assets/i18n/de_DE.json#L1067), [#L277](../../assets/i18n/de_DE.json#L277), [#L29](../../assets/i18n/de_DE.json#L29), [#L1050](../../assets/i18n/de_DE.json#L1050), [#L259](../../assets/i18n/de_DE.json#L259)).
- **Beleg:** [header.component.html](../../app/header/header.component.html#L1), [header.component.ts#L49-L58](../../app/header/header.component.ts#L49).

### N-F06 Hervorhebung des aktiven Menüpunkts

- **Auslöser:** jede Change Detection.
- **Ablauf:** `isCurrentStateEqual(url)` vergleicht die Router-URL exakt, `currentStateStartWidh(prefix)` per Präfix ([basecontroller.ts#L21-L34](../../app/common/basecontroller.ts#L21)); Treffer setzen die CSS-Klasse `activeLink` ([header.component.html#L24](../../app/header/header.component.html#L24), [#L30](../../app/header/header.component.html#L30), [#L44](../../app/header/header.component.html#L44)).
- **Geschäftsregeln:** „Hauptmaske“ ist nur bei exakt `/home` aktiv; Katalog-Menüs nur bei exakt `/ordermatrix/ordermatrix-view/1` bzw. `/2` (Unterseiten mit weiteren Parametern sind nicht aktiv).
- **Beleg:** [basecontroller.ts](../../app/common/basecontroller.ts#L21).

### N-F07 Warenkorb-Zähler im Menü

- **Auslöser:** Erzeugung des Headers; danach jede neue Emission von `basketOffers`.
- **Ablauf:** Abonnement von `BasketService.getBaseketOffers()`; Zähler = Summe der `items.length` aller Angebote aller Kataloge ([header.component.ts#L91-L107](../../app/header/header.component.ts#L91)). Der Warenkorb wird bei jeder neuen Adresse geladen ([basket.service.ts#L22-L24](../../app/ordermatrix/shared/basket.service.ts#L22)). Anzeige als `data-count`-Badge (CSS-Klasse `fa-stack-dt` bei `itemCount > 0`) ([header.component.html#L51-L52](../../app/header/header.component.html#L51)).
- **API:** indirekt `GET salesoffers/getbycatalog/{addressId}` ([basket.service.ts#L30](../../app/ordermatrix/shared/basket.service.ts#L30)).
- **Geschäftsregeln:** Gezählt werden Positionen, nicht Mengen.
- **Beleg:** [header.component.ts#L91-L107](../../app/header/header.component.ts#L91).

### N-F08 Adressliste laden

- **Auslöser:** Header-Konstruktor bei angemeldetem Benutzer ([header.component.ts#L60-L65](../../app/header/header.component.ts#L60)) und nach Login über `isAuthorizedSubject` ([#L72-L76](../../app/header/header.component.ts#L72)).
- **Ablauf:**
  1. `GET address/getaddresslist` ([address.service.ts#L44](../../app/address/services/address.service.ts#L44)).
  2. Nicht leere Liste: `addressList` setzen, **immer die erste Adresse** als aktuelle Adresse wählen, `localStorage.address` überschreiben, `userAddressSubject` emittieren ([#L46-L52](../../app/address/services/address.service.ts#L46)).
  3. `AddressComponent` übernimmt aktuelle Adresse und Liste ([address.component.ts#L30-L47](../../app/address/components/address.component.ts#L30)).
- **API:** `GET address/getaddresslist` → `Address[]`.
- **Geschäftsregeln:** Eine zuvor gewählte Adresse wird nach Neuladen **nicht** wiederhergestellt (Specs N-6 fordert dies). Die Benutzerkonfiguration wird für die Startadresse **nicht** geladen (nur in `setAddress`, N-F10).
- **Fehlerfälle:** Fehler werden weitergereicht, aber nirgends angezeigt ([address.service.ts#L55-L57](../../app/address/services/address.service.ts#L55)). Leere Liste: Dropdown unsichtbar ([address.component.html#L2](../../app/address/components/address.component.html#L2)).
- **Beleg:** [address.service.ts#L43-L58](../../app/address/services/address.service.ts#L43).

### N-F09 Adresse suchen und wechseln

- **Auslöser:** Klick auf die aktuelle Adresse im Header (Bootstrap-Dropdown).
- **Ablauf:**
  1. Anzeige „{addressKey} {name1}“ ([address.component.html#L3-L5](../../app/address/components/address.component.html#L3)).
  2. Suchfeld (Platzhalter „Suche“, fest deutsch) filtert bei jedem `keyup` nach `name1` (ohne Groß-/Kleinschreibung) oder `addressKey` (Teilstring) ([address.component.html#L7](../../app/address/components/address.component.html#L7), [address.component.ts#L62-L75](../../app/address/components/address.component.ts#L62)).
  3. Auswahl: `localStorage.address` setzen, `AddressService.setAddress()`, globalen Event `address` senden, Navigation nach `home` ([address.component.ts#L78-L84](../../app/address/components/address.component.ts#L78)).
  4. Folgewirkungen: Warenkorb neu laden ([basket.service.ts#L22-L24](../../app/ordermatrix/shared/basket.service.ts#L22)), Katalog-Caches leeren ([ordermatrix-view.component.ts#L50-L57](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L50)), Benutzerkonfiguration laden (N-F10).
- **API:** `GET configuration/userconfig/{addressKey}` (N-F10).
- **Geschäftsregeln:** Die Adresse wird gewechselt, **bevor** die Navigation (und damit ein eventueller `CanDeactivate`-Dialog der Matrix, [ordermatrix-routing.module.ts#L20-L21](../../app/ordermatrix/ordermatrix-routing.module.ts#L20)) erfolgt. Annahme: Bricht der Benutzer den Dialog ab, bleibt die Matrix mit bereits gewechselter Adresse stehen.
- **Beleg:** [address.component.ts](../../app/address/components/address.component.ts#L15), [address.component.html](../../app/address/components/address.component.html#L1).

### N-F10 Benutzerkonfiguration je Adresse

- **Auslöser:** `AddressService.setAddress()` ([address.service.ts#L28-L37](../../app/address/services/address.service.ts#L28)), aufgerufen nur aus N-F09 ([address.component.ts#L81](../../app/address/components/address.component.ts#L81)).
- **Ablauf:** `GET configuration/userconfig/{addressKey}` → `UserConfiguration` in `userConfiguration` (ReplaySubject) ([address.service.ts#L60-L63](../../app/address/services/address.service.ts#L60)); Abnehmer sind Warenkorb und Bestellliste ([basket.component.ts#L74](../../app/ordermatrix/basket/basket.component.ts#L74), [orderlist.component.ts#L51](../../app/orders/orderlist/orderlist.component.ts#L51)).
- **Geschäftsregeln:** Bei `setAddress(undefined)` wirft `this.userAddress.addressKey` einen Fehler ([address.service.ts#L35](../../app/address/services/address.service.ts#L35)).
- **Beleg:** [address.service.ts#L23-L37](../../app/address/services/address.service.ts#L23).

### N-F11 Wartungsmodus anzeigen

- **Auslöser:** `AuthenticationService.maintenanceMode = true` (gesetzt durch `pagestatus`, Modul A-F09).
- **Ablauf:** Anzeige „Die Seite ist aktuell leider nicht erreichbar. Bitte versuchen Sie es später noch einmal!“ (fest deutsch) und Ausblenden des `router-outlet` ([app.component.html#L4-L13](../../app/app.component.html#L4)); Login-/Passwortmaske werden ebenfalls ausgeblendet.
- **Geschäftsregeln:** `MaintenanceGuard` ist wirkungslos (immer `true`) ([maintenance.guard.ts#L18-L27](../../app/core/maintenance.guard.ts#L18)). Header und Footer bleiben sichtbar. Der Modus endet erst durch einen späteren erfolgreichen `pagestatus` (60-s-Polling, nur bei angemeldetem Header).
- **Beleg:** [app.component.html#L4-L6](../../app/app.component.html#L4).

### N-F12 Footer-Text sprachabhängig

- **Auslöser:** Erzeugung des Footers und Event `language_languageChanged` ([footer.component.ts#L26-L38](../../app/footer/footer.component.ts#L26)).
- **Ablauf:**
  1. Datei `../assets/custom/ordermatrix.footer_<xx>.txt` laden, `xx` = erste zwei Zeichen der aktuellen Sprache ([footer.component.ts#L63](../../app/footer/footer.component.ts#L63), [footer.service.ts#L21-L32](../../app/footer/services/footer.service.ts#L21)).
  2. Inhalt per `[innerHTML]` anzeigen (Angular-Sanitizing aktiv) ([footer.component.html#L2](../../app/footer/footer.component.html#L2)).
  3. Fehlt die Datei, liefert der Service leeren Text ([footer.service.ts#L28-L31](../../app/footer/services/footer.service.ts#L28)).
- **API:** statische Datei, keine Backend-API.
- **Geschäftsregeln:** Annahme: Impressum- und Datenschutz-Links stehen kundenspezifisch in dieser Datei, da `imprintUrl`/`privacyUrl` nicht ausgewertet werden. Die Datei liegt nicht im Repository; `angular-cli.json` kopiert einen Ordner `custom` (nicht `assets/custom`) ([angular-cli.json#L9-L13](../../../angular-cli.json#L9)).
- **Beleg:** [footer.component.ts#L61-L71](../../app/footer/footer.component.ts#L61).

### N-F13 Versionsinformation

- **Auslöser:** `zip(componentIsLoadedSubject, isAuthorizedSubject)` – beide müssen gesendet haben, der zweite Wert muss `true` sein ([footer.component.ts#L40-L46](../../app/footer/footer.component.ts#L40)).
- **Ablauf:** `GET version/getversioninfo` → string; Anzeige „Version {{versionInfo}}“ rechts im Footer ([footer.service.ts#L34-L41](../../app/footer/services/footer.service.ts#L34), [footer.component.html#L3-L8](../../app/footer/footer.component.html#L3)).
- **Geschäftsregeln:** `componentIsLoadedSubject` sendet nur die Login-Komponente ([login.component.ts#L40](../../app/authentication/login/login.component.ts#L40)); nach Neuladen bei bestehender Sitzung erscheint keine Version.
- **Fehlerfälle:** nur Konsolenausgabe „Version laden: Fehler“ ([footer.component.ts#L76](../../app/footer/footer.component.ts#L76)).
- **Beleg:** [footer.component.ts#L73-L77](../../app/footer/footer.component.ts#L73).

### N-F14 Komponentenübergreifende Ereignisse (Event-Bus)

- **Auslöser:** technisch.
- **Ablauf:** Zwei Implementierungen: statisch `EmitterService.get(id)` mit Konsolen-Logging ([core/emitter.service.ts#L11-L20](../../app/core/emitter.service.ts#L11)) und instanzbasiert ([shared/services/emitter.service.ts#L7-L12](../../app/shared/services/emitter.service.ts#L7)). Verwendete Kanäle im Modul: `address` (statisch, [address.component.ts#L82](../../app/address/components/address.component.ts#L82)), `state` (Mail-Seitenleiste, [app.component.ts#L43](../../app/app.component.ts#L43)), `infoText` ([home.component.ts#L92](../../app/home/home.component.ts#L92)), `language_languageChanged` ([footer.component.ts#L35](../../app/footer/footer.component.ts#L35)).
- **Geschäftsregeln:** Wird durch typisierte Services mit Signals ersetzt (N-D12).
- **Beleg:** siehe oben.

## 4. Datenmodelle

**Address** ([address.model.ts](../../app/address/models/address.model.ts#L1))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `addressKey` | number | Adress-/Filialnummer (wird als `addressId` an viele Endpunkte übergeben) |
| `searchTerm` | string | Suchbegriff (im Client nicht genutzt) |
| `name1` | string | Name (Anzeige, Suche) |
| `name2`–`name4` | string | weitere Namenszeilen (im Client nicht angezeigt) |

**UserConfiguration** ([user-configuration.model.ts](../../app/address/models/user-configuration.model.ts#L1))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `minimumOrderValue` | number | Mindestbestellwert (Warenkorb) |
| `maximumOrderValue` | number | Höchstbestellwert (Warenkorb) |
| `currency` | string | Währung |

**localStorage:** `address` = `addressKey` der aktuellen Adresse ([address.component.ts#L80](../../app/address/components/address.component.ts#L80), [address.service.ts#L50](../../app/address/services/address.service.ts#L50)).

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET | `address/getaddresslist` | – | `Address[]` | [address.service.ts#L44](../../app/address/services/address.service.ts#L44) |
| GET | `configuration/userconfig/{addressKey}` | Pfad | `UserConfiguration` | [address.service.ts#L61](../../app/address/services/address.service.ts#L61) |
| GET | `configuration/getinfotext` | – | string (HTML) | [authentication.service.ts#L133](../../app/authentication/shared/authentication.service.ts#L133) |
| GET | `version/getversioninfo` | – | string | [footer.service.ts#L35](../../app/footer/services/footer.service.ts#L35) |
| GET | `pagestatus` | – | `PageStatusModel` | Modul A ([authentication.service.ts#L110](../../app/authentication/shared/authentication.service.ts#L110)) |
| GET (statisch) | `assets/custom/ordermatrix.footer_<xx>.txt` | Sprache | Text/HTML | [footer.service.ts#L23](../../app/footer/services/footer.service.ts#L23) |
| GET | `salesoffers/getbycatalog/{addressId}` | Pfad | `BasketCatalog[]` | Zähler, [basket.service.ts#L30](../../app/ordermatrix/shared/basket.service.ts#L30) |

## 6. Zustände und Fehlerbehandlung

- **Laden:** Keine Ladeanzeige für Adressliste, Infotext oder Version; nur `LoadingAnalysisLink` auf der Startseite.
- **Leer:** Keine Adressen → kein Dropdown, kein Hinweis. Leerer Infotext → kein Dialog. Fehlende Footer-Datei → leerer Footer.
- **Fehler:** Keine Benutzer-Meldungen (nur Konsole).
- **Wartung:** Vollflächige Meldung (N-F11).
- **Offline (Neu, PWA):** App-Shell (Header/Footer/Startseite) aus dem Service-Worker-Cache; Fachdaten nicht (PWA-9). Offline-Hinweis mit „Erneut versuchen“ (PWA-10).

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| N-D01 | M | Shell-Komponente (Standalone) mit `MatToolbar`, `MatSidenav` (Drawer) und Inhaltsbereich; Header/Footer nur einmal; kein `overflow: hidden`, keine festen `calc`-Höhen; reines CSS mit Custom Properties. | N-4, RS-6, N-F01 |
| N-D02 | M | Routing mit `PathLocationStrategy`, Lazy Loading je Feature, `''` → `home`, `**` → `home` (oder 404-Seite mit Link). Alt-Hash-URLs (`/#/…`) werden beim Start auf Pfad-URLs umgeleitet. | Specs 3.1, N-F02 |
| N-D03 | M | Feature-Routen sind zusätzlich zum `authGuard` über einen `featureFlagGuard` geschützt (`showClaims`, `showArchive`, `showMails`, `showOverHangingRock`, `showPromotionItems`, `showBasketButton`); deaktivierte Module sind auch per URL nicht erreichbar. | Specs 12.2 „Menü“, N-F05 |
| N-D04 | M | Navigation als Konfigurationsliste (Label-Key, Icon, Route, Flag, Badge) und daraus generiert: Material-Icons statt font-awesome; `routerLinkActive` (mit `routerLinkActiveOptions`) für die Hervorhebung; „Sonderverkauf“ und „Archiv“ über i18n-Keys. | N-3, N-5, N-F05, N-F06 |
| N-D05 | M | Menüpunkt „Bestellungen“ nur, wenn das Modul freigegeben ist (Specs 10 Frage 1); BI-Link nur bei nicht leerem `biUrl` (auch `undefined`/`null` gelten als leer), öffnet `target="_blank"` mit `rel="noopener"`. | N-3, I-2 |
| N-D06 | M | Warenkorb-Badge über `MatBadge`, Wert als `computed`-Signal aus dem Warenkorb-Store (Anzahl Positionen); Mail-Badge analog. | N-3, W-3, N-F07 |
| N-D07 | M | Startseite als Kachel-Raster (`MatCard`) aus derselben Navigationskonfiguration; jede Kachel hat einen eigenen Flag-Bezug (Archiv **nicht** an `showClaims` gekoppelt). | N-1, N-F03 |
| N-D08 | M | Infotext: `MatDialog` (Desktop max. 650 px, Smartphone Vollbild), Text als Dialog-Daten (`MAT_DIALOG_DATA`) statt Event + Timeout; HTML über Angular-Sanitizer (kein `bypassSecurityTrustHtml`); einmal pro Sitzung, auch nach Neuladen (Merker in `sessionStorage`); „Schließen“ übersetzt. Sprache: aktuelle Sprache als `Accept-Language` mitsenden. | N-2, N-F04 |
| N-D09 | M | Adressauswahl als `MatAutocomplete` bzw. `MatSelect` mit Suchfeld (Filter auf `name1` und `addressKey`); auf Smartphone als Vollbild-Dialog/Bottom-Sheet. Anzeige `addressKey name1`, optional `name2`. | N-6, N-F09 |
| N-D10 | M | Wiederherstellung: Nach Laden der Adressliste wird `localStorage.address` verwendet, sofern in der Liste enthalten; sonst erste Adresse. Für jede gesetzte Adresse (auch die initiale) wird `configuration/userconfig/{addr}` geladen. | N-6, Specs 12.2, N-F08, N-F10 |
| N-D11 | M | Adresswechsel fragt **vor** dem Wechsel nach ungespeicherten Matrix-Änderungen (gemeinsamer `UnsavedChangesService`); erst nach Bestätigung werden Adresse, Warenkorb, Katalog-Cache und Benutzerkonfiguration neu geladen. Danach bleibt der Benutzer auf der aktuellen Route, sofern fachlich möglich (sonst `home`). | Specs 12.2 „Adresswechsel“, M-6, N-F09 |
| N-D12 | M | Event-Bus entfällt; Zustand über injizierbare Stores mit Signals (`AddressStore`, `BasketStore`, `LanguageStore`, `MailUiStore`). | Specs 3.1, N-F14 |
| N-D13 | M | Wartungsmodus als eigene Route/Komponente (`/maintenance`) mit übersetztem Text; `maintenanceGuard` leitet bei aktivem Modus dorthin; automatischer Wiederholungsversuch. | N-9, N-F11 |
| N-D14 | M | Footer: kundenspezifischer Text aus `assets/custom/ordermatrix.footer_<xx>.txt` (kompatibel), Fallback auf `en`, danach leer; zusätzlich Links „Impressum“/„Datenschutz“ aus `imprintUrl`/`privacyUrl`, sofern gesetzt und ≠ `#`. | N-8, N-F12 |
| N-D15 | M | Versionsinfo wird nach Anmeldung **und** nach Neuladen mit gültiger Sitzung geladen; zusätzlich Client-Version (Build) anzeigen. | N-8, N-F13 |
| N-D16 | S | Header zeigt auf Smartphone nur Logo, Adresse (gekürzt), Badges und Menü-Schaltfläche; Sprache, Passwort, Logout im Benutzer-Menü/Drawer. | N-4, N-7 |
| N-D17 | M | Fehler beim Laden von Adressliste/Benutzerkonfiguration werden als Snackbar gemeldet; leere Adressliste zeigt einen Hinweis. | T-3, N-F08 |

**Framework-Bausteine:** `@csb/ui/layout` (`csb-shell`, `csb-nav-tiles`, `csb-footer`, `csb-language-menu`), `@csb/ui/navigation` (`NavItem`, `csb-nav-list`, `csb-bottom-nav`), `@csb/ui/overlay` (`csb-info-dialog`, `csb-select-dialog`), `@csb/ui/forms` (`csb-autocomplete`), `@csb/ui/feedback` (`csb-status-page`), `@csb/core` (`featureFlagGuard`, `maintenanceGuard`, `AppStatusService`, `UnsavedChangesService`, `legacyHashRedirect`). Adress-Store, Navigationseinträge und Endpunkte bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|--------------------|----------------------|------------------------|
| Hauptnavigation | Seitenleiste dauerhaft (`MatSidenav mode="side"`) oder Top-Navigation mit Labels | Seitenleiste einklappbar (nur Icons) | Bottom-Navigation (max. 5 Einträge: Start, Katalog, Warenkorb, Mail, Mehr) oder Drawer (`mode="over"`) |
| Logo | volle Größe | verkleinert | nur Icon/Kurzname |
| Adressauswahl | Autocomplete in Toolbar | Autocomplete in Toolbar (gekürzt) | Schaltfläche → Vollbild-Dialog mit Suche |
| Sprache / Passwort / Logout | Benutzer-Menü in Toolbar | Benutzer-Menü | im Drawer |
| Startseiten-Kacheln | 3 Spalten | 2 Spalten | 1 Spalte, Touch-Ziel ≥ 44 px |
| Infotext-Dialog | max. 650 px breit | max. 650 px | Vollbild |
| Footer | einzeilig, Version rechts | zweizeilig | gestapelt, oberhalb Bottom-Navigation, Safe-Area beachtet |

## 9. Abnahmekriterien

1. Jeder Menüpunkt und jede Kachel erscheint genau dann, wenn das zugehörige Flag aktiv ist; deaktivierte Module sind auch per URL nicht erreichbar.
2. Der aktive Menüpunkt ist auch auf Unterseiten (z. B. Matrix einer Gruppe) hervorgehoben.
3. Nach Neuladen ist die zuletzt gewählte Adresse wieder ausgewählt; die Benutzerkonfiguration ist geladen.
4. Ein Adresswechsel mit ungespeicherten Matrix-Änderungen zeigt zuerst eine Rückfrage; bei Abbruch bleibt die alte Adresse aktiv.
5. Die Adresssuche findet Einträge über Namensteil (ohne Groß-/Kleinschreibung) und Nummernteil.
6. Der Infotext erscheint einmal pro Sitzung (auch nach Neuladen nicht erneut), skriptfreie HTML-Darstellung.
7. Der Warenkorb-Badge zeigt nach jeder Warenkorbänderung die aktuelle Positionsanzahl.
8. Die Wartungsseite erscheint bei `pagestatus.status = false` und verschwindet nach erfolgreicher Prüfung.
9. Footer-Text wechselt mit der Sprache; Version ist nach Login und nach Neuladen sichtbar.
10. Deep-Links und Browser-Zurück funktionieren; alte `/#/…`-Links werden umgeleitet.
11. Auf 360 px Breite ist die Navigation vollständig erreichbar, ohne horizontales Scrollen.

## 10. Auffälligkeiten im Altcode

1. **Bug – Archiv-Kachel an `showClaims` gekoppelt**: Die Archiv-Kachel liegt im Container mit `*ngIf="showClaims == true"` ([home.component.html#L61](../../app/home/home.component.html#L61), [#L78](../../app/home/home.component.html#L78)).
2. **Bug – Adresse wird nicht wiederhergestellt**: `getAddressList` wählt immer `list[0]` und überschreibt `localStorage.address` ([address.service.ts#L49-L50](../../app/address/services/address.service.ts#L49)).
3. **Bug – Benutzerkonfiguration fehlt für Startadresse**: `getConfiguration` nur in `setAddress` ([address.service.ts#L35-L36](../../app/address/services/address.service.ts#L35)); Mindest-/Höchstbestellwert im Warenkorb erst nach manuellem Adresswechsel verfügbar.
4. **Sicherheit – XSS**: Infotext wird per `bypassSecurityTrustHtml` ungefiltert gerendert ([infotext.component.ts#L22](../../app/home/infotext.component.ts#L22)).
5. **Bug – Infotext und Version nach Neuladen**: hängen an `isAuthorizedSubject`/`componentIsLoadedSubject`, die nur beim Login senden ([home.component.ts#L58](../../app/home/home.component.ts#L58), [footer.component.ts#L41](../../app/footer/footer.component.ts#L41)).
6. **Ungeschützte Routen**: `orders`, `claims`, `archive` per URL erreichbar, unabhängig von Flags; Menüpunkt „Bestellungen“ ohne Flag immer sichtbar ([header.component.html#L57-L62](../../app/header/header.component.html#L57), [app.module.ts#L50-L51](../../app/app.module.ts#L50)).
7. **BI-Link bei fehlendem Key**: `biUrl !== ''` ist bei `undefined` wahr → Link mit leerem `href` ([header.component.html#L77](../../app/header/header.component.html#L77)).
8. **Ungültiges HTML**: nicht geschlossenes `<li router-link-active="active">` ([header.component.html#L114](../../app/header/header.component.html#L114)); `router-link-active` ist zudem keine Angular-Direktive ([#L20](../../app/header/header.component.html#L20)).
9. **Race Condition**: Infotext wird per `setTimeout(500)` über einen Event an den Dialog übergeben ([home.component.ts#L92](../../app/home/home.component.ts#L92)); Subscription im Dialog wird nie beendet ([infotext.component.ts#L21](../../app/home/infotext.component.ts#L21), `subscription` bleibt `undefined`).
10. **Toter Code**: `loadReport()` und `reportUrl` in `HomeComponent` ohne Template-Bezug ([home.component.ts#L80-L82](../../app/home/home.component.ts#L80)); Fallback auf `en` im Footer nie erreicht, weil der Service Fehler bereits abfängt ([footer.component.ts#L65-L69](../../app/footer/footer.component.ts#L65), [footer.service.ts#L28-L31](../../app/footer/services/footer.service.ts#L28)); `MaintenanceGuard` immer `true`; auskommentierte Animationen und CSS-Media-Queries ([app.component.css#L55-L87](../../app/app.component.css#L55)); `searchTerm`, `name2`–`name4` ungenutzt.
11. **Doppelter Event-Bus** mit Konsolen-Logging bei jedem Zugriff ([core/emitter.service.ts#L12-L18](../../app/core/emitter.service.ts#L12)).
12. **Mehrfaches Laden der Adressliste** (Konstruktor und `isAuthorizedSubject`) ([header.component.ts#L64](../../app/header/header.component.ts#L64), [#L74](../../app/header/header.component.ts#L74)).
13. **Hart codierte deutsche Texte**: „Sonderverkauf“, „Archiv“, „Suche“, „Schließen“, Wartungsmeldung ([home.component.html#L37-L38](../../app/home/home.component.html#L37), [#L89](../../app/home/home.component.html#L89), [address.component.html#L7](../../app/address/components/address.component.html#L7), [infotext.component.html#L5](../../app/home/infotext.component.html#L5), [app.component.html#L5](../../app/app.component.html#L5)); i18n-Key `LoadingAnalysisLink` fehlt in `de_DE.json`.
14. **Abhängigkeit von jQuery/Bootstrap-JS** für Dropdown, Collapse und Affix ([address.component.html#L3](../../app/address/components/address.component.html#L3), [header.component.html#L15](../../app/header/header.component.html#L15), [#L88](../../app/header/header.component.html#L88)).
15. **`setAddress` vor Navigation**: Adresswechsel erfolgt vor `CanDeactivate`-Rückfrage ([address.component.ts#L81-L83](../../app/address/components/address.component.ts#L81)).

## 11. Offene Fragen

1. Sollen `orders` (Bestellungen) und `claims` in Navigation/Startseite enthalten sein (Specs 10 Frage 1)? Falls ja, mit welchem Flag für „Bestellungen“?
2. Ist der Infotext serverseitig sprachabhängig (über `Accept-Language`) oder muss ein Sprachparameter ergänzt werden?
3. Sollen `imprintUrl`/`privacyUrl` künftig als Links ausgewertet werden, zusätzlich zur Footer-Datei?
4. Wo liegen produktiv die Footer-Dateien (`assets/custom` vs. `custom`)?
5. Soll nach Adresswechsel weiterhin zur Startseite navigiert werden oder die aktuelle Seite mit neuer Adresse neu geladen werden?
6. Bevorzugte Smartphone-Navigation: Bottom-Navigation oder Drawer (N-4)?
7. Welche Startseiten-Kacheln sollen zusätzlich angeboten werden (Warenkorb, Mail, BI)?
