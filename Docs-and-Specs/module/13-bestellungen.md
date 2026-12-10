# Modul Bestellungen (BE)

> **STATUS: OFFEN – Aufnahme in die Neuentwicklung ist NICHT entschieden** ([Specs.md](../Specs.md), Abschnitt 10, Frage 1; Abschnitt 8 „Nicht im Umfang (sofern nicht freigegeben)“).
> Die Lazy-Route `orders` ist in [app-routing.module.ts](../../app/app-routing.module.ts#L20) auskommentiert. Das `OrdersModule` wird jedoch in [app.module.ts](../../app/app.module.ts#L29) importiert und **eager** in die `imports` aufgenommen ([app.module.ts](../../app/app.module.ts#L50)); seine eigenen Routen ([orders-routing.module.ts](../../app/orders/orders-routing.module.ts#L9-L20)) werden damit vor dem Wildcard-Eintrag des `AppRoutingModule` registriert ([app.module.ts](../../app/app.module.ts#L50-L53)). Der Menüpunkt „Bestellungen“ ist im Header ohne Flag sichtbar ([header.component.html](../../app/header/header.component.html#L57-L62)). Annahme: Das Modul ist im Altsystem daher trotz auskommentierter Route erreichbar (zur Laufzeit zu verifizieren).
> Diese Datei dokumentiert das Modul vollständig als Entscheidungsgrundlage. Alle Anforderungen in Abschnitt 7 gelten nur **nach fachlicher Freigabe** (Specs-ID B-1, Prio K).

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.7 / 12.13.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Das Modul zeigt dem angemeldeten Kunden die Bestellungen (Aufträge, Angebote, Lieferungen, Rechnungen) der aktuell gewählten Adresse/Filiale mit Status, Datum, optionalem Bestellwert und den einzelnen Artikelpositionen. Aus einer Position kann der Benutzer direkt in die Ordermatrix des passenden Katalogs springen, um den Artikel erneut zu bestellen. Die Liste kann nach Artikel gefiltert und gedruckt werden. Es handelt sich um eine reine Lese-Ansicht; Bestellungen werden hier nicht verändert.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [orders.module.ts](../../app/orders/orders.module.ts#L13-L31) | NgModule | Bündelt Routing, `OrdersService`, `PrintModule`, `SharedPipesModule` (Pipe `search`), `TranslationModule`. |
| [orders-routing.module.ts](../../app/orders/orders-routing.module.ts#L9-L20) | Routing | Route `orders` mit Kindroute `orderlist`. |
| [orders.component.ts](../../app/orders/orders.component.ts#L3-L14) / [.html](../../app/orders/orders.component.html#L1) | Component | Container mit `<router-outlet>`, keine Logik. |
| [orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L14-L130) / [.html](../../app/orders/orderlist/orderlist.component.html#L1-L77) / [.css](../../app/orders/orderlist/orderlist.component.css#L1-L47) | Component | Bestellliste: Laden, Filter, Status-Text, Währungsformat, Sprung in Katalog, Druck. |
| [orders.service.ts](../../app/orders/shared/orders.service.ts#L11-L30) | Service | `loadOrders(addressId)` gegen die API, Ladeflag `isLoading`. |
| [order.model.ts](../../app/orders/shared/order.model.ts#L4-L14) | Model | Bestellkopf `Order`. |
| [orderitem.model.ts](../../app/orders/shared/orderitem.model.ts#L1-L7) | Model | Bestellposition `OrderItem`. |
| [order-state.enum.ts](../../app/orders/shared/order-state.enum.ts#L1-L56) | Enum | `OrderState` (Angebot … Rechnung gedruckt). |
| [search.pipe.ts](../../app/shared/search.pipe.ts#L57-L81) | Pipe (geteilt) | Filter der Positionen. |
| [print.component.ts](../../app/print/print.component.ts#L12-L103) | Component (geteilt) | Druckbutton, öffnet Druck-Pop-up. |
| [catalogs.service.ts](../../app/ordermatrix/shared/catalogs.service.ts#L113-L132) | Service (fremd) | `loadCatalogs` für den Katalogsprung. |
| [header.component.html](../../app/header/header.component.html#L57-L62) | Navigation | Menüeintrag „Bestellungen“ (`/orders/orderlist`), Icon `fa-truck`, Text-Key `Orders`. |

### 2.2 Routen und Guards

| Pfad | Komponente | Guards | Beleg |
|------|------------|--------|-------|
| `/orders` | `OrdersComponent` (Container) | `AuthGuard`, `MaintenanceGuard` | [orders-routing.module.ts](../../app/orders/orders-routing.module.ts#L11-L13) |
| `/orders` (leer) | Redirect auf `orderlist` | – | [orders-routing.module.ts](../../app/orders/orders-routing.module.ts#L15) |
| `/orders/orderlist` | `OrderlistComponent` | (vom Elternteil geerbt) | [orders-routing.module.ts](../../app/orders/orders-routing.module.ts#L16) |
| `/orders/**` | Redirect auf `/orders` | – | [orders-routing.module.ts](../../app/orders/orders-routing.module.ts#L17) |
| Lazy-Route `orders` im App-Routing | auskommentiert (Grund: Translation-Service wird bei Lazy Loading mehrfach instanziiert) | – | [app-routing.module.ts](../../app/app-routing.module.ts#L14-L20) |

Die Anwendung nutzt `HashLocationStrategy` ([app.module.ts](../../app/app.module.ts#L72)), die URL lautet im Altsystem also `#/orders/orderlist`.

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `apiUrl` | string | Basis-URL aller Requests ([csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L41-L52)). |
| – | – | Es gibt **kein** Flag, das das Modul ein- oder ausblendet; der Header-Link ist immer sichtbar ([header.component.html](../../app/header/header.component.html#L57-L62)). Auf der Startseite gibt es keine Kachel für Bestellungen (Annahme aus [home.component.html](../../app/home/home.component.html#L61-L77), wo nur die Reklamationskachel steht). |

Weitere steuernde Daten (keine `settings.json`-Keys): Benutzerkonfiguration der Adresse `UserConfiguration.currency` ([user-configuration.model.ts](../../app/address/models/user-configuration.model.ts#L4)) bestimmt das Währungsformat ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L121-L129)).

## 3. Funktionen

### BE-F01 Bestellliste je Adresse laden
- **Auslöser:** Aufruf der Route `/orders/orderlist` und jeder Wechsel der ausgewählten Adresse (`addressService.userAddressSubject`).
- **Ablauf:**
  1. In `ngOnInit` wird `userAddressSubject` abonniert; bei jeder Adresse wird `addressKey` gemerkt und `ordersService.loadOrders(addressKey)` aufgerufen ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L42-L46)).
  2. Der Service setzt `isLoading = true` und ruft die API ([orders.service.ts](../../app/orders/shared/orders.service.ts#L18-L21)).
  3. Bei Erfolg: `isLoading = false`, Rückgabe des JSON ([orders.service.ts](../../app/orders/shared/orders.service.ts#L22-L23)).
  4. Die Komponente speichert die Liste und berechnet `hasOrderValue = orders.some(o => o.orderValue != undefined)` ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L46-L49)).
  5. Parallel wird `addressService.userConfiguration` abonniert und in `userConfig` gespeichert ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L51-L53)).
  6. Beim Verlassen werden beide Subscriptions beendet ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L56-L63)).
- **API:** `GET salesorders/getordersbyaddress/{addressId}` → `Order[]` ([orders.service.ts](../../app/orders/shared/orders.service.ts#L21)).
- **Geschäftsregeln:** Die Liste gehört immer zur aktuell gewählten Adresse. Reihenfolge wie vom Server geliefert (keine Client-Sortierung).
- **Fehlerfälle:** Service setzt `isLoading = false` und reicht den Fehler weiter ([orders.service.ts](../../app/orders/shared/orders.service.ts#L25-L28)); die Komponente hat keinen Fehler-Handler ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L46)) – es erscheint keine Meldung. Bei 401/403 wird global abgemeldet ([csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L67-L78)).
- **Beleg:** siehe oben.

### BE-F02 Bestellungen mit Positionen anzeigen
- **Auslöser:** Liste geladen und nicht leer (`orders?.length > 0`, [orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L1)).
- **Ablauf:**
  1. Tabellenkopf: Spalte 1 = „OrderId – EstimatedDeliveryDate – OrderStatusCode“ und, nur wenn `hasOrderValue`, „OrderValue“; danach „Item“, Bezeichnung (ohne Titel), „Quantity“ (über Getter `quantityDebug`), Aktionsspalte ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L23-L40), [orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L25-L27)).
  2. Je Bestellung eine Kopfzeile über alle Spalten: `orderId - orderDate - <Statustext>` und, falls `orderValue` gesetzt, ` - <formatierter Wert>` ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L42-L48)).
  3. Darunter je Position eine Zeile: Artikelnummer (rechtsbündig), Bezeichnung, Menge (`orderQuantity`, String), Aktions-Icon ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L49-L61)).
  4. Jede zweite Bestellung (Kopf und Positionen) wird mit Klasse `alternatingRow` hinterlegt ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L43), [#L51](../../app/orders/orderlist/orderlist.component.html#L51)).
- **API:** – (Daten aus BE-F01).
- **Geschäftsregeln:** Übersetzungen (de): `OrderId` = „Bestellnummer“, `EstimatedDeliveryDate` = „voraussichtliches Lieferdatum“, `OrderStatusCode` = „Auftragsstatus“, `OrderValue` = „Bestellwert“, `Item` = „Artikel“, `Quantity` = „Menge“ ([de_DE.json](../../assets/i18n/de_DE.json#L737), [#L1056](../../assets/i18n/de_DE.json#L1056), [#L751](../../assets/i18n/de_DE.json#L751), [#L755](../../assets/i18n/de_DE.json#L755), [#L41](../../assets/i18n/de_DE.json#L41), [#L823](../../assets/i18n/de_DE.json#L823)). Der Kopf nennt „voraussichtliches Lieferdatum“, angezeigt wird aber das Feld `orderDate` ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L27), [#L44](../../app/orders/orderlist/orderlist.component.html#L44)); siehe Offene Fragen.
- **Fehlerfälle:** –
- **Beleg:** siehe oben.

### BE-F03 Bestellstatus als Text anzeigen
- **Auslöser:** Rendering jeder Bestellkopfzeile.
- **Ablauf:** `getStateText(orderState)` bildet den Enum-Wert per `switch` auf einen Übersetzungsschlüssel ab und übersetzt sofort mit `translator.instant` ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L92-L119)).
- **API:** –
- **Geschäftsregeln:** Zuordnung (Enum-Werte aus [order-state.enum.ts](../../app/orders/shared/order-state.enum.ts#L1-L56), Texte aus `de_DE.json`):

  | Wert | Enum | i18n-Key | Text (de) |
  |------|------|----------|-----------|
  | 0 | `Offer` | `Offer` | „Angebot“ ([L712](../../assets/i18n/de_DE.json#L712)) |
  | 1 | `OfferAccepted` | `OfferAccepted` | „Angebot akzeptiert“ ([L1264](../../assets/i18n/de_DE.json#L1264)) |
  | 2 | `OfferAcceptedPart` | `OfferAcceptedPart` | „Angebot teilweise akzeptiert“ ([L1265](../../assets/i18n/de_DE.json#L1265)) |
  | 3 | `OfferAcceptedNot` | `OfferAcceptedNot` | „Angebot nicht akzeptiert“ ([L1266](../../assets/i18n/de_DE.json#L1266)) |
  | 10 | `StandingOrder` | `StandingOrder` | „Dauerauftrag“ ([L1267](../../assets/i18n/de_DE.json#L1267)) |
  | 20 | `Order` | `OpenOrder` (!) | „offene Bestellung“ ([L720](../../assets/i18n/de_DE.json#L720)) |
  | 40 | `DeliveryOpen` | `DeliveryOpen` | „Lieferung ausstehend“ ([L1268](../../assets/i18n/de_DE.json#L1268)) |
  | 60 | `DeliveryUnchecked` | `DeliveryUnchecked` | „Lieferung ungeprüft“ ([L1269](../../assets/i18n/de_DE.json#L1269)) |
  | 70 | `DeliveryChecked` | `DeliveryChecked` | „Lieferung geprüft“ ([L1270](../../assets/i18n/de_DE.json#L1270)) |
  | 71 | `BillPartPaid` | `BillPartPaid` | „Rechungen teilweise bezahlt“ (Tippfehler im Original, [L1271](../../assets/i18n/de_DE.json#L1271)) |
  | 80 | `BillPrinted` | `BillPrinted` | „Rechnung gedruckt“ ([L1272](../../assets/i18n/de_DE.json#L1272)) |
  | sonst | – | `Unknown` | „Unbekannt“ ([L141](../../assets/i18n/de_DE.json#L141)) |

  Der Status wird nur angezeigt; es gibt keine Statusübergänge im Client.
- **Fehlerfälle:** Unbekannte Werte → „Unbekannt“ ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L116-L117)).
- **Beleg:** siehe oben.

### BE-F04 Bestellwert als Währung formatieren
- **Auslöser:** Rendering einer Kopfzeile mit `orderValue != undefined` ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L45-L46)).
- **Ablauf:** `currecyFormat(value)` erzeugt `Intl.NumberFormatOptions` mit `style: 'decimal'`; ist `userConfig.currency` gesetzt, wird `style: 'currency'` und `currency = userConfig.currency` verwendet; formatiert mit `Intl.NumberFormat(undefined, …)` ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L121-L129)).
- **API:** – (Währung aus der Benutzerkonfiguration der Adresse, siehe Modul 02).
- **Geschäftsregeln:** Locale = Browser-Standard (`undefined`), nicht die gewählte App-Sprache. Ohne Währung nur Dezimalformat ohne Symbol. Die Spaltenüberschrift „Bestellwert“ erscheint nur, wenn mindestens eine Bestellung einen Wert hat ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L29-L30)).
- **Fehlerfälle:** Ist `userConfig` beim Rendern noch nicht geladen, führt der Zugriff `this.userConfig.currency` zu einem Laufzeitfehler ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L124)); Annahme: tritt auf, wenn die Bestellungen vor der Benutzerkonfiguration geliefert werden.
- **Beleg:** siehe oben. Gleiche Logik existiert im Warenkorb ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L271-L273)).

### BE-F05 Positionen nach Artikel filtern
- **Auslöser:** Eingabe im Textfeld mit Platzhalter `SearchTerm` („Suchbegriff“, [de_DE.json](../../assets/i18n/de_DE.json#L882)) ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L6-L9)).
- **Ablauf:** Die Positionen jeder Bestellung laufen durch die Pipe `search:{itemId: query, itemDesc: query}` ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L49)). Die Pipe ([search.pipe.ts](../../app/shared/search.pipe.ts#L57-L81)):
  1. Ohne Filterwert → alle Positionen.
  2. Ist `filter.itemId > 0` (numerische Eingabe) → nur Positionen mit exakt gleicher Artikelnummer ([search.pipe.ts](../../app/shared/search.pipe.ts#L63-L64)).
  3. Sonst → Treffer, wenn ein Feld (`itemId`, `itemDesc`) den Suchbegriff als regulären Ausdruck (case-insensitive) enthält oder der Filter leer ist ([search.pipe.ts](../../app/shared/search.pipe.ts#L66-L68)).
- **API:** –
- **Geschäftsregeln:** Es werden nur Positionen gefiltert; Bestellköpfe bleiben auch ohne passende Position sichtbar ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L42-L48)).
- **Fehlerfälle:** Die Eingabe wird ungeprüft als RegExp verwendet; Sonderzeichen wie `(` oder `[` lösen einen Laufzeitfehler aus ([search.pipe.ts](../../app/shared/search.pipe.ts#L67)).
- **Beleg:** siehe oben.

### BE-F06 Artikel erneut bestellen (Sprung in die Ordermatrix)
- **Auslöser:** Klick auf das Plus-Icon einer Position; das Icon erscheint nur bei `catalogId > 0 && catalogGroupId > 0` ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L57-L60)).
- **Ablauf** (`goToCatalog(itemId, catalogId, groupId)`, [orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L64-L90)):
  1. Sind Bestellkataloge im `CatalogsService` bereits geladen, wird geprüft, ob `catalogId` darunter ist ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L66-L67)).
  2. Gefunden → Ansicht `1`, sonst → Ansicht `2` ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L68-L72)). Annahme: `1` = Bestellkatalog, `2` = Sonderverkauf (vgl. Header-Links [header.component.html](../../app/header/header.component.html#L29-L37)).
  3. Navigation nach `/ordermatrix/ordermatrix-view/{1|2};catalogId={catalogId};catalogGroupId={groupId}`; danach wird über `EmitterService.get('CATALOGSEARCH')` die Artikelnummer als Suchbegriff gesendet ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L74-L76)), den der `CatalogsService` auswertet ([catalogs.service.ts](../../app/ordermatrix/shared/catalogs.service.ts#L95)).
  4. Sind keine Kataloge geladen, werden sie zuerst geladen und dann wie in 2–3 verfahren ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L77-L88)).
- **API:** ggf. `GET catalogs/getcatalogs/{addressId}` → `Catalog[]` ([catalogs.service.ts](../../app/ordermatrix/shared/catalogs.service.ts#L116)).
- **Geschäftsregeln:** Gleicher Mechanismus wie im Warenkorb ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L102-L115)), dort zusätzlich mit Datum.
- **Fehlerfälle:** Navigationsfehler werden ignoriert (`() => { }`, [orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L76)); Fehler beim Katalogladen haben keinen Handler ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L78)).
- **Beleg:** siehe oben.

### BE-F07 Bestellliste drucken
- **Auslöser:** Klick auf den Druckbutton („Drucken“, [print.component.html](../../app/print/print.component.html#L1-L5), [de_DE.json](../../assets/i18n/de_DE.json#L796)) neben dem Suchfeld ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L12-L14)).
- **Ablauf:** `PrintComponent.printDiv()` kopiert das HTML des Elements `#ordertable` ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L20-L21)) in ein Pop-up-Fenster mit Uhrzeit, Stylesheets der Seite, `/assets/custom/print.css` und Bootstrap vom CDN, und ruft nach 2 s `print()` auf ([print.component.ts](../../app/print/print.component.ts#L43-L102)).
- **API:** –
- **Geschäftsregeln:** Druckt die aktuell gefilterte Tabelle (DOM-Kopie).
- **Fehlerfälle:** Pop-up-Blocker verhindert den Druck (kein Hinweis). Die Vorlage bindet `(sectionChange)="sectionChange($event)"`, die Methode existiert in `OrderlistComponent` aber nicht ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L19-L130)). Da `afterPrint()` (einziger Emitter von `sectionChange`, [print.component.ts](../../app/print/print.component.ts#L35-L40)) nirgends aufgerufen wird, bleibt der Fehler nach Analyse folgenlos (Annahme: bei AOT-Build mit strenger Template-Prüfung wäre er ein Compile-Fehler).
- **Beleg:** siehe oben; Details siehe Modul 12 (Druck).

### BE-F08 Lade- und Leerzustand
- **Auslöser:** Während des Ladens bzw. nach leerer Antwort.
- **Ablauf:** Bei `ordersService.isLoading` Spinner mit Text `LoadingData` = „Daten werden geladen!“ ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L69-L72), [de_DE.json](../../assets/i18n/de_DE.json#L604)). Bei leerer Liste und nicht ladend fest codiert „Keine Daten gefunden“ ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L74-L77)).
- **API:** –
- **Geschäftsregeln:** Der Leertext ist nicht übersetzt.
- **Fehlerfälle:** Kein eigener Fehlerzustand (siehe BE-F01).
- **Beleg:** siehe oben.

## 4. Datenmodelle

### Order ([order.model.ts](../../app/orders/shared/order.model.ts#L4-L14))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `orderId` | number | Bestell-/Belegnummer |
| `orderDate` | string | Datum, vom Server formatiert (Annahme: Datum als fertiger Anzeigetext, da ohne Pipe ausgegeben) |
| `orderState` | `OrderState` | Status (siehe unten) |
| `orderItems` | `OrderItem[]` | Positionen (Konstruktor initialisiert leeres Array) |
| `orderValue` | number (optional) | Bestellwert; fehlt er, wird kein Wert angezeigt |

### OrderItem ([orderitem.model.ts](../../app/orders/shared/orderitem.model.ts#L1-L7))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `itemId` | number | Artikelnummer |
| `itemDesc` | string | Artikelbezeichnung |
| `orderQuantity` | string | Menge (als Text, Annahme: inkl. Formatierung durch Server) |
| `catalogId` | number | Katalog des Artikels (0 = keiner) |
| `catalogGroupId` | number | Katalog-Gruppe (0 = keine) |

### OrderState ([order-state.enum.ts](../../app/orders/shared/order-state.enum.ts#L1-L56))
| Wert | Name |
|------|------|
| 0 | Offer |
| 1 | OfferAccepted |
| 2 | OfferAcceptedPart |
| 3 | OfferAcceptedNot |
| 10 | StandingOrder |
| 20 | Order |
| 40 | DeliveryOpen |
| 60 | DeliveryUnchecked |
| 70 | DeliveryChecked |
| 71 | BillPartPaid |
| 80 | BillPrinted |

### UserConfiguration (fremd, [user-configuration.model.ts](../../app/address/models/user-configuration.model.ts#L1-L5))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `currency` | string | ISO-Währungscode für die Formatierung des Bestellwerts |

## 5. API-Endpunkte

Alle Pfade relativ zu `apiUrl`, Header `Content-Type: application/json` und Bearer-Token ([csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L43-L61)).

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET | `salesorders/getordersbyaddress/{addressId}` | `addressId` = `addressKey` der gewählten Adresse (Pfad) | `Order[]` | [orders.service.ts](../../app/orders/shared/orders.service.ts#L21) ← BE-F01 |
| GET | `catalogs/getcatalogs/{addressId}` | `addressId` (Pfad) | `Catalog[]` | [catalogs.service.ts](../../app/ordermatrix/shared/catalogs.service.ts#L116) ← BE-F06 (nur wenn Kataloge noch nicht geladen) |

## 6. Zustände und Fehlerbehandlung

| Zustand | Altsystem | Beleg |
|---------|-----------|-------|
| Laden | Spinner + „Daten werden geladen!“ | [orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L69-L72) |
| Leer | „Keine Daten gefunden“ (fest codiert) | [orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L74-L77) |
| Fehler | Keine Anzeige; Ladeflag wird zurückgesetzt; Subscription auf Adresswechsel endet durch den Fehler (Annahme: danach kein Nachladen bei Adresswechsel) | [orders.service.ts](../../app/orders/shared/orders.service.ts#L25-L28), [orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L43-L49) |
| 401/403 | Globale Abmeldung, Weiterleitung auf `/` | [csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L67-L78) |
| Speichern | entfällt (Lese-Ansicht) | – |
| Offline (PWA) | nicht vorhanden | – |

## 7. Anforderungen an die Neuentwicklung

Alle Anforderungen gelten nur bei Freigabe des Moduls (B-1). Die Priorität bezieht sich auf den Fall der Freigabe.

| ID | Prio (M/S/K) | Anforderung | Bezug (Specs-ID, Funktion) |
|----|--------------|-------------|----------------------------|
| BE-D01 | M | Lazy geladene Standalone-Route `orders` (`loadChildren` mit Routes-Datei) mit `''` → `orderlist`, Wildcard → `''`; funktionale Guards `authGuard` und `maintenanceGuard`. Pfad `orders/orderlist` bleibt für Lesezeichen erhalten. | B-1, BE-F01 |
| BE-D02 | M | `OrdersService` (providedIn root oder Route-Provider) mit `HttpClient`: `GET salesorders/getordersbyaddress/{addressKey}`; API-Vertrag und Modelle (`Order`, `OrderItem`, `OrderState` mit unveränderten Zahlenwerten) als TypeScript-Interfaces/Enum übernehmen. | B-1, BE-F01, Kap. 8 |
| BE-D03 | M | Zustand über Signals (`orders`, `loading`, `error`, `filter`); Neuladen bei Adresswechsel per `toObservable`/`switchMap` bzw. `rxResource`/`httpResource`, ältere Requests werden abgebrochen; ein Fehler beendet die Reaktion auf spätere Adresswechsel nicht. | BE-F01, Kap. 6 |
| BE-D04 | M | Darstellung als gruppierte Liste: Bestellkopf (Bestellnummer, Datum, Status, optional Bestellwert) mit Positionen (Artikelnummer, Bezeichnung, Menge, Aktion). Desktop: `mat-table` mit Kopfzeilen je Bestellung (`multiTemplateDataRows`) oder `mat-expansion-panel` je Bestellung; Smartphone: `mat-card` je Bestellung. | BE-F02 |
| BE-D05 | M | Statusabbildung für alle 11 `OrderState`-Werte plus Fallback „Unbekannt“ mit den bestehenden i18n-Keys (Wert 20 → `OpenOrder`); als reine Funktion/Pipe mit Unit-Test. Status als `mat-chip` o. ä. | BE-F03 |
| BE-D06 | M | Währungsformat über `Intl.NumberFormat`/`CurrencyPipe` mit `userConfiguration.currency`; ohne Währung Dezimalformat. Locale = aktive App-Sprache (Abweichung vom Altsystem, das die Browser-Locale nutzt). Kein Fehler, wenn die Konfiguration noch nicht geladen ist. | BE-F04, Specs 3.4 |
| BE-D07 | M | Spalte/Feld „Bestellwert“ nur anzeigen, wenn mindestens eine Bestellung einen Wert hat. | BE-F04 |
| BE-D08 | S | Filterfeld (`mat-form-field` + `matInput`, Signal mit Debounce): numerische Eingabe → exakte Artikelnummer, sonst Teiltext (case-insensitive) in Artikelnummer/Bezeichnung **ohne** RegExp-Auswertung der Eingabe. Bestellungen ohne Treffer werden ausgeblendet (Abweichung, fachlich bestätigen). | BE-F05 |
| BE-D09 | S | Aktion „Erneut bestellen“ (`mat-icon-button` mit `aria-label`, Tooltip) nur bei `catalogId > 0 && catalogGroupId > 0`; Zielansicht 1 (Bestellkatalog) oder 2 (sonst) anhand `catalogs/getcatalogs/{addressKey}`; Übergabe von Katalog, Gruppe und Artikelnummer per Routenparameter/Router-State statt globalem `EmitterService`. | BE-F06, Modul 03/04 |
| BE-D10 | S | Druck über `window.print()` und `@media print` in CSS (Navigation/Filter ausblenden, Kopf mit Adresse und Datum), kein Pop-up, kein CDN-Stylesheet. | D-1, BE-F07 |
| BE-D11 | M | Ladezustand `mat-progress-bar`, Leerzustand mit übersetztem Text (neuer i18n-Key statt fest codiert), Fehler als `MatSnackBar` mit „Erneut versuchen“. | Specs 12 (allg. Regeln), BE-F08 |
| BE-D12 | M | Navigationseintrag „Bestellungen“ (Key `Orders`, Icon z. B. `local_shipping`). Annahme: weiterhin ohne Flag; falls ein Flag gewünscht ist, nur additiv (neuer Key, Default = sichtbar), bestehende Keys bleiben kompatibel. | E-5, Offene Frage 2 |
| BE-D13 | M | Keine Offline-Speicherung von Bestelldaten im Service Worker; offline Hinweis gemäß PWA-10. | PWA-9, PWA-10 |
| BE-D14 | M | Styling ausschließlich mit CSS-Dateien der Komponenten (kein SCSS), Material-Theme-Variablen statt fester Farben (`lightgray`, `alternatingRow`). | Specs 3.3 |
| BE-D15 | S | Barrierefreiheit: Tabellen-Semantik bzw. Listen mit Überschriften, fokussierbare Aktionen, Kontrast gemäß Theme. | Specs 9 (Accessibility) |

**Framework-Bausteine:** `@csb/ui/data` (`csb-responsive-table`, `csb-filter-bar`), `@csb/ui/forms` (`csb-date-range`), `@csb/ui/display` (`csb-status-chip`, `csb-amount`), `@csb/ui/overlay` (`DialogService`), `@csb/core` (`featureFlagGuard`), `@csb/notifications`, `@csb/print`. Gilt nur bei Aufnahme des Moduls. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|---------------------|----------------------|-----------------------|
| Filter + Druck | Filterfeld links, Druckbutton rechts in einer Zeile | wie Desktop | Filterfeld volle Breite; Druck im Überlaufmenü (`mat-menu`) |
| Bestellliste | Tabelle mit Kopfzeile je Bestellung und allen Spalten | Tabelle; Bezeichnung umbrechend, Aktionsspalte schmal | Karte je Bestellung: Kopf (Nr., Datum, Status-Chip, Wert), Positionen als Liste (Artikelnr. + Bezeichnung, Menge rechts) |
| Bestellwert | eigener Teil der Kopfzeile | wie Desktop | in Kartenkopf, rechtsbündig |
| Aktion „Erneut bestellen“ | Icon-Button in letzter Spalte | Icon-Button | Icon-Button je Position, Zielgröße ≥ 44 × 44 px (RS-3) |
| Scrollen | Seite scrollt (kein festes `max-height: 78vh` wie im Altsystem, [orderlist.component.css](../../app/orders/orderlist/orderlist.component.css#L10-L15)) | Seite scrollt | Seite scrollt, kein horizontales Scrollen (RS-1) |

Hinweis: Die Breakpoints folgen der Modulvorlage; [Specs.md](../Specs.md) Abschnitt 5.1 nennt für Desktop ab 960 px – siehe Offene Fragen.

## 9. Abnahmekriterien

1. Nach Auswahl einer Adresse ruft die Ansicht genau `GET salesorders/getordersbyaddress/{addressKey}` auf und zeigt alle gelieferten Bestellungen mit Positionen.
2. Ein Adresswechsel lädt die Liste neu; ein vorheriger Fehler verhindert das nicht.
3. Für jeden der 11 `OrderState`-Werte und einen unbekannten Wert wird der korrekte übersetzte Text angezeigt (Unit-Test).
4. Bestellwerte erscheinen nur, wenn vorhanden; mit `currency = "EUR"` und Sprache Deutsch wird z. B. `1.234,50 €` angezeigt, ohne Währung `1.234,5`.
5. Die Eingabe `4711` zeigt nur Positionen mit Artikelnummer 4711; die Eingabe `(` erzeugt keinen Fehler.
6. Das Aktions-Icon erscheint nur bei Positionen mit `catalogId > 0` und `catalogGroupId > 0` und öffnet die Matrix im richtigen Katalog/der richtigen Gruppe mit dem Artikel als Suchbegriff.
7. Ladeanzeige, Leertext (übersetzt) und Fehlermeldung (Snackbar) werden angezeigt.
8. Der Druck erzeugt eine lesbare A4-Ausgabe ohne Navigation.
9. Auf 360 px Breite ist die Liste ohne horizontales Seiten-Scrollen bedienbar.
10. Im Service-Worker-Cache befinden sich keine Antworten von `salesorders/*`.

## 10. Auffälligkeiten im Altcode

1. **Route faktisch aktiv:** Lazy-Route auskommentiert ([app-routing.module.ts](../../app/app-routing.module.ts#L20)), Modul aber eager importiert ([app.module.ts](../../app/app.module.ts#L50)) und Menüpunkt ohne Flag sichtbar ([header.component.html](../../app/header/header.component.html#L57-L62)). Die Aussage „deaktiviert“ in Specs 2.2/4.7 ist damit vermutlich ungenau (Annahme, zur Laufzeit prüfen).
2. **Fehlende Methode `sectionChange`** im `OrderlistComponent`, obwohl im Template gebunden ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L13)).
3. **Möglicher Laufzeitfehler** in `currecyFormat`, wenn `userConfig` noch `undefined` ist ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L124)); Methodenname mit Tippfehler („currecy“).
4. **Spaltenkopf widersprüchlich:** „voraussichtliches Lieferdatum“ über dem Feld `orderDate` ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L27), [#L44](../../app/orders/orderlist/orderlist.component.html#L44)).
5. **Debug-Getter** `quantityDebug` statt direktem Key ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L25-L27)) und auskommentierte Spalte ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L36)).
6. **RegExp-Injection** im Filter ([search.pipe.ts](../../app/shared/search.pipe.ts#L67)); Bestellköpfe ohne Treffer bleiben sichtbar.
7. **Kein Fehler-Handling** in der Komponente; Fehler beendet die Adress-Subscription ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L43-L49)).
8. **Fest codierter deutscher Text** „Keine Daten gefunden“ ([orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L76)).
9. **Globaler `EmitterService`** für die Übergabe des Suchbegriffs an die Matrix ([orderlist.component.ts](../../app/orders/orderlist/orderlist.component.ts#L75)) – nicht übernehmen.
10. **Druck-Pop-up mit externem CDN-Stylesheet** ([print.component.ts](../../app/print/print.component.ts#L86-L90)) – nicht übernehmen (siehe D-1).
11. **Ungenutzte Imports/Module:** `ModalModule.forRoot()` im Modul ([orders.module.ts](../../app/orders/orders.module.ts#L17)) und `ReplaySubject`, `Subject`, `OrderItem` im Service ([orders.service.ts](../../app/orders/shared/orders.service.ts#L3-L9)) werden nicht verwendet.
12. Feste Höhen (`max-height: 78vh`, `height: 50vh`) in [orderlist.component.css](../../app/orders/orderlist/orderlist.component.css#L13), [#L27](../../app/orders/orderlist/orderlist.component.css#L27) – widerspricht RS-6/RS-9.

## 11. Offene Fragen

1. **Scope-Entscheidung (Specs 10, Frage 1):** Soll das Modul übernommen werden?
   **Bewertung des Implementierungsstands: weitgehend vollständig.** Die Lese-Ansicht (Laden je Adresse, Status, Bestellwert, Filter, Katalogsprung, Druck) ist funktional umgesetzt und nach Analyse im Altsystem erreichbar (siehe Statushinweis). Es fehlen lediglich Fehlerbehandlung und Robustheit (Auffälligkeiten 2, 3, 6, 7). Umfang der Neuentwicklung gering (1 Endpunkt, 1 Ansicht); Aufwand Annahme: klein.
2. Ist das Modul in Produktion tatsächlich erreichbar und wird es genutzt (Laufzeitprüfung, Nutzungsstatistik)? Soll es ein Konfigurations-Flag erhalten (z. B. `showOrders`, additiv, Default `true`)?
3. Welches Datum liefert `orderDate` – Bestelldatum oder voraussichtliches Lieferdatum? Welche Spaltenbeschriftung ist korrekt?
4. In welchem Format liefert der Server `orderDate` und `orderQuantity` (fertig formatierter Text oder ISO-Datum/Zahl)? Soll der Client lokalisiert formatieren?
5. Sollen Bestellköpfe ohne Filtertreffer ausgeblendet werden (BE-D08)?
6. Soll eine Sortierung/Paginierung (z. B. `mat-paginator`) ergänzt werden, falls die Liste lang ist? Liefert der Server die Liste begrenzt?
7. Ist Ansicht `2` (Sonderverkauf) als Ziel für Artikel außerhalb der Bestellkataloge fachlich richtig (BE-F06)?
