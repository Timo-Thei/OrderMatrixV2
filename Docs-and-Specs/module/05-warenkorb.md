# Modul Warenkorb (W)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.5 / 12.5.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Der Warenkorb zeigt alle bereits gespeicherten Bestellpositionen (Angebote) der aktuell gewählten Adresse, gruppiert nach Katalog und Angebot (Liefertag). Der Benutzer kann die Positionen durchsuchen, drucken, bei aktivem Flag die Mengen direkt ändern und speichern, den aktuellen Bestellwert gegen Mindest-/Höchstbestellwert prüfen und per Klick in die Matrix des Artikels springen. Im Header zeigt ein Warenkorb-Button die Anzahl der Positionen.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts) | Component | Laden/Anzeigen des Warenkorbs, Mengenänderung, Speichern, Druck, Bestellwert-Prüfung, Sprung in die Matrix |
| [basket.component.html](../../app/ordermatrix/basket/basket.component.html) | Template | Fieldset je Katalog, Tabelle je Katalog mit Angebotsblöcken (`tbody` je Angebot) |
| [basket.component.css](../../app/ordermatrix/basket/basket.component.css) | Styles | Scrollbereich (76vh), Farben für Bestellwert-Status |
| [basket.service.ts](../../app/ordermatrix/shared/basket.service.ts) | Service | `GET salesoffers/getbycatalog/{addr}`, Cache als `ReplaySubject(1)` |
| [basketcatalog.model.ts](../../app/ordermatrix/shared/basketcatalog.model.ts) | Model | Katalog mit Angeboten |
| [basketoffer.model.ts](../../app/ordermatrix/shared/basketoffer.model.ts) | Model | Angebot (Liefertag) mit Positionen und Bestellwert |
| [basketitem.model.ts](../../app/ordermatrix/shared/basketitem.model.ts) | Model | Position (Artikel, Menge, Einheit) |
| [orderitem.model.ts](../../app/ordermatrix/shared/orderitem.model.ts) | Model | Speicherformat für `ordermatrix/save` |
| [import-result.model.ts](../../app/ordermatrix/shared/import-result.model.ts) | Model | Ergebnis des Speicherns (`state`, `errorText`) |
| [ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L307) | Service | `saveMatrix` (gemeinsam mit Modul M) inkl. Toast-Meldungen |
| [address.service.ts](../../app/address/services/address.service.ts#L23) | Service | Liefert Adresse (`userAddressSubject`) und Benutzerkonfiguration (`userConfiguration`) |
| [user-configuration.model.ts](../../app/address/models/user-configuration.model.ts) | Model | `minimumOrderValue`, `maximumOrderValue`, `currency` |
| [header.component.ts](../../app/header/header.component.ts#L91) / [.html](../../app/header/header.component.html#L48-L56) | Component | Warenkorb-Button mit Positionszähler |
| [header.component.css](../../app/header/header.component.css#L97-L111) | Styles | Zähler-Badge über `::after` mit `attr(data-count)` |
| [search.pipe.ts](../../app/shared/search.pipe.ts#L57) | Pipe | Clientseitiger Filter der Positionen |

### 2.2 Routen und Guards

| Route | Komponente | Guards | Beleg |
|-------|-----------|--------|-------|
| `/ordermatrix` (lazy) | `OrderMatrixModule` | `AuthGuard`, `MaintenanceGuard` | [app-routing.module.ts](../../app/app-routing.module.ts#L13) |
| `/ordermatrix/basket` | `BasketComponent` | `AuthGuard`, `MaintenanceGuard` | [ordermatrix-routing.module.ts](../../app/ordermatrix/ordermatrix-routing.module.ts#L24) |

- Die Route ist **nicht** an `showBasketButton` gebunden; sie ist auch bei `showBasketButton = false` per URL erreichbar ([ordermatrix-routing.module.ts](../../app/ordermatrix/ordermatrix-routing.module.ts#L24)).
- Einstieg: Header-Button ([header.component.html](../../app/header/header.component.html#L48-L56)) und „Speichern und verlassen“ der Matrix, wenn `showBasketButton` aktiv ist ([matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L687-L694)).

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `showBasketButton` | boolean | Blendet den Warenkorb-Button im Header ein ([header.component.html](../../app/header/header.component.html#L49), [header.component.ts](../../app/header/header.component.ts#L55)). Nach „Speichern und verlassen“ in der Matrix wird zum Warenkorb statt zum Katalog navigiert ([matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L690-L694)). Modell: [settings.model.ts](../../app/core/settings/settings.model.ts#L25), Wert: [settings.json](../../assets/settings.json#L41). |
| `editQuantityInBasket` | boolean | `true`: Mengen-Eingabefeld + Einheit-Spalte + Button „Speichern“; `false`: nur Text `quantityUnit` ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L36-L39), [#L54-L63](../../app/ordermatrix/basket/basket.component.html#L54-L63), [#L105-L117](../../app/ordermatrix/basket/basket.component.html#L105-L117)). Modell: [settings.model.ts](../../app/core/settings/settings.model.ts#L20), Wert: [settings.json](../../assets/settings.json#L36). |
| `showMinOrderDate` | boolean | In Specs 12.5 als Flag genannt, wird im Warenkorb-Code **nicht** ausgewertet (kein Treffer in `basket/**`). |

Alle Keys bleiben unverändert kompatibel (Specs 3.2, E-5).

## 3. Funktionen

### W-F01 Warenkorb laden (Service-Cache)
- **Auslöser:** Adressauswahl/-wechsel (`userAddressSubject`), Aufruf der Seite, Speichern in Matrix oder Warenkorb.
- **Ablauf:**
  1. `BasketService` abonniert im Konstruktor `userAddressSubject` und lädt bei jeder Adresse den Warenkorb ([basket.service.ts](../../app/ordermatrix/shared/basket.service.ts#L21-L24)).
  2. `loadBasket(addressId)` setzt `isLoading`, ruft `GET salesoffers/getbycatalog/{addressId}` und schreibt das Ergebnis in den `ReplaySubject` `basketOffers` ([basket.service.ts](../../app/ordermatrix/shared/basket.service.ts#L27-L34)).
  3. Bei Fehler wird ein leeres Array in den Subject geschrieben und der Fehler weitergereicht ([basket.service.ts](../../app/ordermatrix/shared/basket.service.ts#L35-L39)).
  4. `getBaseketOffers()` liefert den Subject als Observable ([basket.service.ts](../../app/ordermatrix/shared/basket.service.ts#L42-L44)).
  5. Die Komponente abonniert `getBaseketOffers()` **und** lädt bei jeder Adresse zusätzlich selbst mit `loadBasket` ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L55-L72)). Bei Fehler wird `basketCatalogs = undefined` gesetzt ([#L68-L71](../../app/ordermatrix/basket/basket.component.ts#L68-L71)).
  6. Andere Module laden den Warenkorb nach dem Speichern neu ([matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L584), [#L673](../../app/ordermatrix/matrix/matrix.component.ts#L673)).
- **API:** `GET salesoffers/getbycatalog/{addressId}` → `BasketCatalog[]`.
- **Geschäftsregeln:** Ein Cache-Stand je Anwendung (Singleton-Service im `OrderMatrixModule`, [ordermatrix.module.ts](../../app/ordermatrix/ordermatrix.module.ts#L62)).
- **Fehlerfälle:** Keine eigene Meldung; leere Liste → Text „Keine Daten gefunden“ ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L132-L135)). 401/403 behandelt der HTTP-Client global ([csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L67)).
- **Beleg:** siehe oben.

### W-F02 Warenkorb anzeigen
- **Auslöser:** Route `/ordermatrix/basket`.
- **Ablauf:**
  1. Je Katalog ein `fieldset` mit Legende `{{catalog.id}} - {{catalog.description}}` ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L18-L19)).
  2. Je Katalog eine Tabelle (`#ordertable`) mit Spalten Artikel, Bezeichnung (ohne Überschrift), Menge (+ Einheit bei `editQuantityInBasket`), Kataloggruppe ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L44-L67)).
  3. Je Angebot ein `tbody`: Kopfzeile `{{offer.offerId}} - {{offer.offerDate}}` ([#L69-L72](../../app/ordermatrix/basket/basket.component.html#L69-L72)), optional Auftragskonditionen (W-F06), optional aktueller Bestellwert (W-F07), dann die Positionen ([#L99-L122](../../app/ordermatrix/basket/basket.component.html#L99-L122)).
  4. Abwechselnde Zeilenfarbe je Angebot (`alternatingRow` bei geradem Index) ([#L69-L70](../../app/ordermatrix/basket/basket.component.html#L69-L70)).
  5. Spaltenbreiten fest: 15 % / 65 % / 10 % / 5 % / 5 % ([#L50-L66](../../app/ordermatrix/basket/basket.component.html#L50-L66)); Scrollbereich `height: 76vh` ([basket.component.css](../../app/ordermatrix/basket/basket.component.css#L5-L8)).
- **API:** keine (Daten aus W-F01).
- **Geschäftsregeln:** Bei `editQuantityInBasket = false` wird `quantityUnit` (vom Server formatierter Text) angezeigt, sonst `quantity` + `unit` ([#L105-L117](../../app/ordermatrix/basket/basket.component.html#L105-L117)). Ein Einzelpreis wird im Altsystem **nicht** angezeigt (Modell enthält keinen Preis, [basketitem.model.ts](../../app/ordermatrix/shared/basketitem.model.ts)).
- **Fehlerfälle:** Leer/Fehler → „Keine Daten gefunden“ (hart codiert, nicht übersetzt) ([#L132-L135](../../app/ordermatrix/basket/basket.component.html#L132-L135)).
- **Beleg:** [basket.component.html](../../app/ordermatrix/basket/basket.component.html).

### W-F03 Positionen filtern
- **Auslöser:** Eingabe im Feld „Suchbegriff“ (`SearchTerm`) je Katalog ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L24-L29)).
- **Ablauf:**
  1. Eingabe wird an `query` gebunden; Positionen werden mit `search: {itemId: query, description: query}` gefiltert ([#L99](../../app/ordermatrix/basket/basket.component.html#L99)).
  2. Ist `filter.itemId > 0` (numerischer Suchbegriff), wird exakt auf `item.itemId === parseInt(query)` gefiltert ([search.pipe.ts](../../app/shared/search.pipe.ts#L63-L64)).
  3. Sonst Treffer, wenn `itemId` oder `description` den Suchbegriff als regulären Ausdruck (case-insensitiv) enthält oder der Begriff leer ist ([search.pipe.ts](../../app/shared/search.pipe.ts#L66-L68)).
- **API:** keine.
- **Geschäftsregeln:** `query` ist **eine** gemeinsame Variable für alle Kataloge (nicht in der Komponente deklariert) – Eingabe in einem Katalog filtert alle Kataloge.
- **Fehlerfälle:** Sonderzeichen wie `(` oder `[` erzeugen einen ungültigen RegExp → Laufzeitfehler (Annahme: Template-Fehler in der Konsole, Liste wird nicht aktualisiert).
- **Beleg:** [basket.component.html](../../app/ordermatrix/basket/basket.component.html#L25), [search.pipe.ts](../../app/shared/search.pipe.ts#L57-L81).

### W-F04 Menge ändern (vormerken)
- **Auslöser:** `change`-Event am Zahlenfeld der Position, nur bei `editQuantityInBasket` ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L106-L112)).
- **Ablauf (`itemChanged`):**
  1. Neues `OrderItem` mit `itemId`, `catalogGroupId = basketItem.group`, `catalogId = catalog.id`, `quantity = basketItem.quantity` ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L122-L127)).
  2. Das Angebot, das die Position enthält, wird gesucht ([#L129-L131](../../app/ordermatrix/basket/basket.component.ts#L129-L131)).
  3. `offerDate` (String) wird als `dd.MM.yyyy` interpretiert: Tag = Zeichen 0–1, Monat = Zeichen 3–4 (−1), Jahr = Zeichen 6–9; daraus `new Date(year, month, day)` (lokale Mitternacht) ([#L133-L141](../../app/ordermatrix/basket/basket.component.ts#L133-L141)). Ohne Angebot: `new Date()` ([#L142-L144](../../app/ordermatrix/basket/basket.component.ts#L142-L144)).
  4. Die Änderung wird in `_importedItems` gesammelt; existiert bereits ein Eintrag mit gleicher `catalogId` und `itemId`, wird er ersetzt, sonst angehängt ([#L146-L158](../../app/ordermatrix/basket/basket.component.ts#L146-L158)).
- **API:** keine (erst W-F05).
- **Geschäftsregeln:** Schlüssel der Änderung ist (`catalogId`, `itemId`) – **nicht** das Datum. Gibt es denselben Artikel in zwei Angeboten (Liefertagen) eines Katalogs, überschreibt die zweite Änderung die erste. Keine Validierung (negativ, leer, Dezimal möglich).
- **Fehlerfälle:** keine.
- **Beleg:** [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L121-L159).

### W-F05 Mengen speichern
- **Auslöser:** Button „Speichern“ (`Save`), nur bei `editQuantityInBasket` ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L36-L39)).
- **Ablauf (`saveQuantities`):**
  1. `isSaving = true` (Anzeige „Änderungen werden gespeichert“, [#L4-L8](../../app/ordermatrix/basket/basket.component.html#L4-L8)) ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L162)).
  2. Nur wenn `_importedItems` nicht leer: `ordermatrixService.saveMatrix(addressId, _importedItems)` ([#L163-L164](../../app/ordermatrix/basket/basket.component.ts#L163-L164)).
  3. Erfolg: `isSaving = false`, Warenkorb neu laden (`isLoading`), `_importedItems` leeren ([#L165-L180](../../app/ordermatrix/basket/basket.component.ts#L165-L180)). Eine eigene Erfolgsmeldung ist auskommentiert ([#L166-L171](../../app/ordermatrix/basket/basket.component.ts#L166-L171)); die Meldung kommt aus `saveMatrix`.
  4. Fehler: nur `isSaving = false`; `_importedItems` bleibt erhalten ([#L181](../../app/ordermatrix/basket/basket.component.ts#L181)).
- **API:** `POST ordermatrix/save?addressId={addr}`, Body: JSON-Array `OrderItem[]` (`itemId`, `quantity`, `date`, `catalogId`, `catalogGroupId`) ([ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L307-L312)). Antwort `ImportResult`.
- **Geschäftsregeln:** Auswertung `state` und HTTP-Status wie Modul M (12.4):
  - `state 0` → „Speichern war erfolgreich“ (success) ([ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L321-L323))
  - `state 1` → „Der Bestellzeitpunkt für Artikel {errorText} ist abgelaufen:“ (error) ([#L324-L326](../../app/ordermatrix/shared/ordermatrix.service.ts#L324-L326))
  - `state 2` → `errorText` (error) ([#L327-L328](../../app/ordermatrix/shared/ordermatrix.service.ts#L327-L328))
- **Fehlerfälle** (Toast-Titel „Speichern“, Typ error, [ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L337-L364)):
  - 400 → „Verfügbare Menge ist nicht ausreichend“
  - 500 → „Verbindungsproblem, bitte prüfen Sie Ihre Verbindung zu dem Server“
  - 405 → „Der Bestellzeitpunkt für folgende Artikel ist abgelaufen: “ + kommagetrennte Artikel aus dem Body
  - andere Status → Toast ohne Text (Meldung `undefined`)
- **Beleg:** [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L161-L183).

### W-F06 Auftragskonditionen anzeigen (Mindest-/Höchstbestellwert)
- **Auslöser:** Benutzerkonfiguration geladen (`addressService.userConfiguration`, [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L74-L76)); geladen bei `setAddress` über `GET configuration/userconfig/{addressKey}` ([address.service.ts](../../app/address/services/address.service.ts#L28-L37), [#L60-L63](../../app/address/services/address.service.ts#L60-L63)).
- **Ablauf:** Je Angebot wird eine Zeile „Auftragskonditionen: Mindestbestellwert = {min} / Maximalbestellwert = {max}“ gezeigt, wenn `minimumOrderValue` oder `maximumOrderValue` truthy ist; der Schrägstrich nur, wenn beide gesetzt sind ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L73-L89)).
- **API:** `GET configuration/userconfig/{addressKey}` → `UserConfiguration`.
- **Geschäftsregeln:** Wert `0`, `null` oder fehlend = keine Grenze (Prüfung mit `!!`). Beträge über `currecyFormat` (W-F08).
- **Fehlerfälle:** Ist `userConfig` noch nicht geladen, greift das Template auf `userConfig.minimumOrderValue` zu → Laufzeitfehler (`undefined`), siehe Abschnitt 10.
- **Beleg:** siehe oben. Texte: `OrderConditions` = „Auftragskonditionen“, `MinimumOrderValue` = „Mindestbestellwert“, `MaximumOrderValue` = „Maximalbestellwert“ ([de_DE.json](../../assets/i18n/de_DE.json#L729), [#L1296-L1297](../../assets/i18n/de_DE.json#L1296-L1297)).

### W-F07 Aktuellen Bestellwert prüfen
- **Auslöser:** Anzeige je Angebot, wenn `offer.offerValue` truthy ist ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L90-L98)).
- **Ablauf:**
  1. Zeile „Aktueller Bestellwert: {offerValue}“ mit Statustext in Klammern (CSS `::before "("`, `::after ")"`, [basket.component.css](../../app/ordermatrix/basket/basket.component.css#L19-L25)).
  2. CSS-Klasse und Übersetzungsschlüssel kommen aus `getOrderValueClass(offerValue)` ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L278-L289)).
- **Berechnung (exakt):**
  - Der Bestellwert wird **nicht** im Client berechnet; er kommt je Angebot als `offerValue` vom Server ([basketoffer.model.ts](../../app/ordermatrix/shared/basketoffer.model.ts#L7)).
  - Ist weder `minimumOrderValue` noch `maximumOrderValue` truthy → `''` (keine Klasse, kein Text).
  - `conditionsNotMet`, wenn (`min` truthy **und** `offerValue < min`) **oder** (`max` truthy **und** `offerValue > max`).
  - Sonst `conditionsMet`. Gleichheit mit einer Grenze gilt als erfüllt.
  - Die Prüfung gilt je **Angebot** (Liefertag), nicht je Katalog oder Gesamtwarenkorb.
- **Darstellung:** `conditionsNotMet` → Hintergrund `#ff000080`, Text „Es sind nicht alle Lieferbedingungen erfüllt“; `conditionsMet` → `#00ff0080`, Text „Es sind alle Lieferbedingungen erfüllt“ ([basket.component.css](../../app/ordermatrix/basket/basket.component.css#L27-L33), [de_DE.json](../../assets/i18n/de_DE.json#L1298-L1300)).
- **Geschäftsregeln:** Das Altsystem sperrt **keine** Aktion bei Verletzung (es gibt keinen Bestell-Button im Warenkorb); die Anzeige ist rein informativ (Specs 12.5 entsprechend angepasst; Sperre siehe Offene Fragen).
- **Fehlerfälle:** `offerValue = 0` → Zeile wird ausgeblendet.
- **Beleg:** siehe oben.

### W-F08 Währungsformat
- **Auslöser:** Anzeige von Grenzen und Bestellwert.
- **Ablauf (`currecyFormat`):** `Intl.NumberFormat(undefined, {style})`. Ist `userConfig.currency` truthy → `style: 'currency'`, `currency: userConfig.currency`; sonst `style: 'decimal'` ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L268-L276)).
- **Geschäftsregeln:** Locale = Browser-Standard (`undefined`), nicht die App-Locale `de-DE` ([app.module.ts](../../app/app.module.ts#L71)). `currency` muss ein ISO-4217-Code sein (Annahme, sonst `RangeError`).
- **Beleg:** siehe oben.

### W-F09 Sprung in die Matrix des Artikels
- **Auslöser:** Klick auf das Plus-Symbol in der Spalte Kataloggruppe ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L118-L121)).
- **Ablauf (`sendSearchResult`):**
  1. Ist die Katalogliste `catalogService.orderCatalogs` gefüllt, wird geprüft, ob `catalogId` darin enthalten ist → `param = 1` (Bestellkataloge), sonst `param = 2` (Sonderverkauf) ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L93-L99)).
  2. Navigation nach `/ordermatrix/ordermatrix-view/{param}` mit Matrix-Parametern `catalogId`, `catalogGroupId`, `date = offerDate` ([#L102](../../app/ordermatrix/basket/basket.component.ts#L102)).
  3. Danach `EmitterService.get('CATALOGSEARCH').emit(itemId)` zur Hervorhebung des Artikels ([#L103](../../app/ordermatrix/basket/basket.component.ts#L103)).
  4. Ist die Katalogliste leer, wird sie über `catalogService.loadCatalogs(addressId)` geladen und dann identisch verfahren ([#L105-L117](../../app/ordermatrix/basket/basket.component.ts#L105-L117)).
- **API:** indirekt `catalogs/getcatalogs/{addr}` (Modul K).
- **Fehlerfälle:** Navigationsfehler werden ignoriert (`() => { }`).
- **Beleg:** [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L89-L119).

### W-F10 Drucken (einzelner Katalog / alle Kataloge)
- **Auslöser:** Button „Drucken“ je Katalog ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L32-L34)) bzw. „Alle Kataloge drucken“ (hart codiert) ([#L15-L16](../../app/ordermatrix/basket/basket.component.html#L15-L16)).
- **Ablauf:**
  1. `printSection`: sucht unter dem Elternelement des Buttons das Kind mit `id="ordertable"` und nimmt dessen `innerHTML` ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L185-L199)).
  2. `printAllSections`: konkateniert `innerHTML` aller Elemente mit Klasse `ordertable` ([#L201-L209](../../app/ordermatrix/basket/basket.component.ts#L201-L209)).
  3. `print()`: öffnet Pop-up, schreibt HTML per `document.write`, kopiert alle `<style>`-Inhalte, bindet `/assets/custom/print.css` und Bootstrap 3.3.7 vom CDN ein, ruft nach 2 s `print()` und schließt das Fenster ([#L212-L266](../../app/ordermatrix/basket/basket.component.ts#L212-L266)).
  4. Druckspezifisch: Überschrift `h3.print` mit Katalog ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L46)), Menge als `span.print` statt Eingabefeld ([#L107-L111](../../app/ordermatrix/basket/basket.component.html#L107-L111)), Spalte Kataloggruppe `noprint` ([#L65](../../app/ordermatrix/basket/basket.component.html#L65), [#L118](../../app/ordermatrix/basket/basket.component.html#L118)).
- **Details:** siehe Modul [12-druck.md](./12-druck.md) (D-F02).

### W-F11 Warenkorb-Zähler im Header
- **Auslöser:** Jede neue Ausgabe von `basketOffers` (Adresswechsel, Speichern).
- **Ablauf (`LoadBasketItems`):** `itemCount = 0`; für alle Kataloge mit `offers` wird über alle Angebote `offer.items.length` addiert ([header.component.ts](../../app/header/header.component.ts#L91-L107)).
- **Darstellung:** Link mit Icon `fa-shopping-cart` und Text „Warenkorb“ (`Basket`); bei `itemCount > 0` Klasse `fa-stack-dt` und Attribut `data-count` → rotes rundes Badge über CSS `::after` ([header.component.html](../../app/header/header.component.html#L48-L56), [header.component.css](../../app/header/header.component.css#L97-L111)). Aktiv-Markierung, wenn Route mit `/ordermatrix/basket` beginnt.
- **Geschäftsregeln:** Gezählt wird die **Anzahl der Positionen** über alle Angebote (ein Artikel an zwei Liefertagen zählt doppelt), nicht die Summe der Mengen. Sichtbar nur bei `showBasketButton` und angemeldetem Benutzer ([header.component.html](../../app/header/header.component.html#L19-L21), [#L49](../../app/header/header.component.html#L49)).
- **Beleg:** siehe oben.

## 4. Datenmodelle

**BasketCatalog** ([basketcatalog.model.ts](../../app/ordermatrix/shared/basketcatalog.model.ts))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `id` | number | Katalognummer (auch `catalogId` beim Speichern) |
| `description` | string | Katalogbezeichnung |
| `offers` | BasketOffer[] | Angebote (Liefertage) |

**BasketOffer** ([basketoffer.model.ts](../../app/ordermatrix/shared/basketoffer.model.ts))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `offerId` | number | Angebotsnummer |
| `offerDate` | string | Liefer-/Angebotsdatum als Text, vom Client als `dd.MM.yyyy` interpretiert |
| `items` | BasketItem[] | Positionen |
| `offerValue` | number | Bestellwert des Angebots (vom Server berechnet) |

**BasketItem** ([basketitem.model.ts](../../app/ordermatrix/shared/basketitem.model.ts))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `itemId` | number | Artikelnummer |
| `description` | string | Artikelbezeichnung |
| `quantityUnit` | string | Menge mit Einheit als Text (Anzeige ohne Bearbeitung) |
| `group` | number | Kataloggruppe (→ `catalogGroupId`) |
| `quantity` | number | Menge (bearbeitbar) |
| `unit` | string | Einheit |

**UserConfiguration** ([user-configuration.model.ts](../../app/address/models/user-configuration.model.ts))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `minimumOrderValue` | number | Mindestbestellwert; 0/leer = keine Grenze |
| `maximumOrderValue` | number | Höchstbestellwert; 0/leer = keine Grenze |
| `currency` | string | Währungscode für `Intl.NumberFormat`; leer = Dezimalformat |

**OrderItem** (Speicherformat, [orderitem.model.ts](../../app/ordermatrix/shared/orderitem.model.ts))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `itemId` | number | Artikel |
| `quantity` | number | neue Menge |
| `date` | Date | Angebotsdatum (lokale Mitternacht, JSON als ISO-UTC) |
| `catalogId` | number | Katalog |
| `catalogGroupId` | number | Kataloggruppe |

**ImportResult** ([import-result.model.ts](../../app/ordermatrix/shared/import-result.model.ts)): `state` (`0 Ok`, `1 OrderRhythmError`, `2 ImportError`), `errorText`.

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET | `salesoffers/getbycatalog/{addressId}` | Adresse | `BasketCatalog[]` | [basket.service.ts](../../app/ordermatrix/shared/basket.service.ts#L30) |
| POST | `ordermatrix/save?addressId={addressId}` | Body `OrderItem[]` | `ImportResult` | [ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L312) |
| GET | `configuration/userconfig/{addressKey}` | Adresse | `UserConfiguration` | [address.service.ts](../../app/address/services/address.service.ts#L61) |
| GET | `catalogs/getcatalogs/{addressId}` (indirekt) | Adresse | Katalogliste | `loadCatalogs` in W-F09 |

## 6. Zustände und Fehlerbehandlung

| Zustand | Altsystem | Neu |
|---------|-----------|-----|
| Laden | `isLoading` → Spinner + „Daten werden geladen!“ ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L9-L13)); liegt **innerhalb** des Blocks `basketCatalogs?.length > 0` und ist beim ersten Laden daher unsichtbar | `MatProgressBar` oberhalb der Liste, unabhängig vom Inhalt |
| Leer | „Keine Daten gefunden“ (hart codiert) | Übersetzter Leerzustand (`NoItemsInBasket` = „Keine Artikel im Warenkorb vorhanden!“, [de_DE.json](../../assets/i18n/de_DE.json#L677)) |
| Fehler beim Laden | `basketCatalogs = undefined` → Leertext, keine Meldung | Fehler-Snackbar + Leerzustand mit „Erneut versuchen“ |
| Speichern | `isSaving` → „Änderungen werden gespeichert“ | Button deaktiviert + Spinner im Button |
| Speicherfehler | Toast aus `saveMatrix`, Änderungen bleiben vorgemerkt | Snackbar, Änderungen bleiben markiert |
| Offline (PWA) | nicht vorhanden | Kein Caching der Warenkorbdaten (PWA-9); Offline-Hinweis, Speichern gesperrt |

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| W-D01 | M | `BasketService` als `providedIn: 'root'` mit Signal `basket = signal<BasketCatalog[]>([])`, `loading`/`error`-Signals; Laden per `HttpClient` aus `salesoffers/getbycatalog/{addr}`; Neuladen bei Adresswechsel genau **einmal** (kein doppelter Request aus Service und Komponente). | W-1, W-F01 |
| W-D02 | M | Darstellung je Katalog als `mat-expansion-panel` (Titel `id - description`), je Angebot Untergruppe mit `offerId - offerDate`; Positionen in `mat-table` (Desktop/Tablet). | W-1, W-F02 |
| W-D03 | M | Filterfeld (`mat-form-field` + `matInput`) **je Katalog** mit eigenem Zustand; Filter als reiner Textvergleich (kein RegExp aus Benutzereingabe), numerische Eingabe filtert exakt nach Artikelnummer. | W-F03 |
| W-D04 | M | Mengenfeld bei `editQuantityInBasket` als `matInput type="number" inputmode="numeric" min="0" step="1"`; ungültige Werte werden abgelehnt. Geänderte Zeilen werden markiert. | W-2, W-F04, M-16 |
| W-D05 | M | Änderungen werden je (`catalogId`, `itemId`, **Angebotsdatum**) vorgemerkt, damit derselbe Artikel an verschiedenen Liefertagen getrennt gespeichert wird. | W-F04 |
| W-D06 | M | Speichern über denselben `OrderMatrixService.save()` wie Modul M (`POST ordermatrix/save`), gleiche Ergebnis-/Fehlermeldungen (state 0/1/2, HTTP 400/405/500). Button „Speichern“ nur aktiv, wenn Änderungen vorliegen; Ladezustand wird bei leerer Änderungsliste nicht gesetzt. | W-2, W-F05, 12.4 |
| W-D07 | M | Datum für `OrderItem.date` ohne Zeitzonenversatz senden (`yyyy-MM-dd` bzw. Format wie Modul M). `offerDate` wird robust geparst (Format vom Server, Annahme `dd.MM.yyyy`). | W-F04, 12.4 |
| W-D08 | M | Position entfernen = Menge 0 speichern (Button „Entfernen“ mit Bestätigung). | W-2 |
| W-D09 | M | Bestellwert je Angebot anzeigen (`offerValue`), auch bei Wert 0. Prüfung exakt wie W-F07 (`< min` oder `> max` verletzt; 0/leer = keine Grenze; Grenzwert gleich = erfüllt) als reine, unit-getestete Funktion. | W-4, W-F07, 12.5 |
| W-D10 | M | Status als `mat-chip`/Text mit Icon (nicht nur Farbe): „Es sind alle Lieferbedingungen erfüllt“ / „Es sind nicht alle Lieferbedingungen erfüllt“ (i18n `conditionsMet`/`conditionsNotMet`). Farben über CSS-Custom-Properties. | W-F07, Barrierefreiheit |
| W-D11 | S | Sperre bei Grenzverletzung nur, wenn fachlich bestätigt (Altsystem hat keinen Bestell-Button, siehe Offene Fragen). | 12.5 |
| W-D12 | M | Währungsformat über Angular `CurrencyPipe`/`Intl` mit App-Locale (Standard `de-DE`) und `currency` aus Benutzerkonfiguration; ohne Währung Dezimalformat. Template darf bei noch nicht geladener Konfiguration nicht fehlschlagen (Signal mit `undefined`-Behandlung). | W-F06, W-F08, 3.4 |
| W-D13 | M | Sprung in die Matrix (`mat-icon-button` „In Matrix öffnen“) mit gleicher Logik `1` = Bestellkatalog / `2` = Sonderverkauf und Parametern `catalogId`, `catalogGroupId`, `date`; Hervorhebung des Artikels über Service-Signal statt globalem EventEmitter. | W-F09 |
| W-D14 | M | Header-Zähler aus `computed(() => Summe offers.items.length)`; Anzeige über `matBadge` am Warenkorb-Icon, ausgeblendet bei 0. | W-3, W-F11 |
| W-D15 | M | Route `ordermatrix/basket` lazy, Guards `authGuard`, `maintenanceGuard` und zusätzlich Feature-Guard für `showBasketButton`. | 12.2 (Menü), W-F11 |
| W-D16 | S | Drucken über `window.print()` + `@media print`-CSS (Modul D); „Alle drucken“ und „Katalog drucken“ (setzt CSS-Klasse am Host, die andere Kataloge im Druck ausblendet). | D-1, W-F10 |
| W-D17 | M | Keine Bootstrap-/font-awesome-Klassen; reines CSS (`basket.component.css`), keine festen Höhen wie `76vh` für Textcontainer. | 3.3, RS-9 |
| W-D18 | S | Smartphone: Karten-Ansicht (`mat-card` je Position) statt Tabelle. | W-5 |

**Framework-Bausteine:** `@csb/ui/data` (`csb-responsive-table`), `@csb/ui/forms` (`csb-number-field` mit `stepper`), `@csb/ui/display` (`csb-amount`, `csb-quantity`), `@csb/ui/feedback` (`csb-alert`, `csb-empty-state`), `@csb/i18n` (`csbCurrency`), `@csb/notifications`, `@csb/print` (Scope-Druck). Warenkorb-Store und Bestellwertprüfung bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|--------------------|----------------------|-----------------------|
| Katalog | Expansion-Panels, alle geöffnet | Expansion-Panels, erstes geöffnet | Expansion-Panels, eingeklappt |
| Positionen | `mat-table` mit allen Spalten | `mat-table`, Spalte Kataloggruppe als Icon | `mat-card` je Position: Artikel-Nr. + Bezeichnung, Menge darunter, Aktionen als Icon-Buttons (≥ 44 × 44 px) |
| Filter | Feld rechts in der Panel-Kopfzeile | Feld volle Breite im Panel | Feld volle Breite, sticky oben |
| Bestellwert/Konditionen | Zeile oberhalb der Positionen | wie Desktop | Info-Karte mit Status-Chip |
| Speichern / Drucken | Buttons in Toolbar | Buttons in Toolbar | Speichern als FAB/Bottom-Bar; Drucken im Overflow-Menü |
| Header-Zähler | Icon + Text + Badge | Icon + Badge | Icon + Badge in Bottom-Navigation/Drawer |

## 9. Abnahmekriterien

1. Nach Adresswechsel wird `salesoffers/getbycatalog/{addr}` genau einmal aufgerufen und der Warenkorb samt Zähler aktualisiert.
2. Der Header-Zähler entspricht der Anzahl aller Positionen über alle Angebote; bei 0 ist kein Badge sichtbar.
3. Bei `editQuantityInBasket = false` gibt es kein Eingabefeld und keinen Speichern-Button; angezeigt wird `quantityUnit`.
4. Bei `editQuantityInBasket = true` werden nur geänderte Positionen gesendet; nach Erfolg wird der Warenkorb neu geladen und die Markierungen verschwinden.
5. Derselbe Artikel an zwei Liefertagen kann unabhängig geändert und gespeichert werden.
6. Für `min = 100`, `max = 500`: Bestellwert 99,99 → nicht erfüllt; 100 → erfüllt; 500 → erfüllt; 500,01 → nicht erfüllt. Für `min = 0`, `max = 0` → keine Konditionszeile, kein Status.
7. Mit `currency = "EUR"` und Locale `de-DE` wird `1234.5` als „1.234,50 €“ angezeigt; ohne `currency` als „1.234,5“.
8. Die Seite wirft keinen Fehler, wenn die Benutzerkonfiguration später als der Warenkorb geladen wird.
9. Fehlercodes 400/405/500 und `state` 1/2 erzeugen die Meldungen aus W-F05.
10. Ein Filterbegriff mit Sonderzeichen (z. B. `(`) erzeugt keinen Fehler.
11. Ist `showBasketButton = false`, ist weder Button noch Route erreichbar.
12. Auf 360 px Breite ist der Warenkorb ohne horizontales Scrollen bedienbar.
13. Druck (einzeln/alle) erzeugt eine Liste ohne Eingabefelder und ohne Aktionsspalte.

## 10. Auffälligkeiten im Altcode

- **Ladeanzeige nie sichtbar beim ersten Laden:** Spinner liegt im Block `basketCatalogs?.length > 0`; bei leerem Start zeigt die Seite „Keine Daten gefunden“, während noch geladen wird ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L1-L13), [#L132-L135](../../app/ordermatrix/basket/basket.component.html#L132-L135)).
- **Hängender Speicher-Spinner:** `isSaving = true` wird vor der Prüfung `_importedItems.length > 0` gesetzt; ohne Änderungen bleibt „Änderungen werden gespeichert“ dauerhaft stehen ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L162-L163)).
- **Änderungsschlüssel ohne Datum:** gleicher Artikel an zwei Liefertagen überschreibt sich ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L149-L151)).
- **Zeitzonenversatz:** `new Date(year, month, day)` (lokale Mitternacht) wird per `JSON.stringify` als UTC serialisiert (in MEZ Vortag 23:00 Z) ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L139), [ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L312)). Annahme: Backend kompensiert; zu prüfen.
- **Doppeltes Laden:** Service lädt im Konstruktor bei jeder Adresse ([basket.service.ts](../../app/ordermatrix/shared/basket.service.ts#L21-L24)), die Komponente lädt zusätzlich ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L62-L72)). Kommentar „Nur gucken, nicht anfassen! Das Funktioniert NUR so“ deutet auf ungeklärte Abhängigkeiten.
- **Nicht deklarierte, gemeinsame Variable `query`:** ein Filter wirkt auf alle Kataloge ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L25)).
- **RegExp aus Benutzereingabe** in der Such-Pipe (Fehler bei Sonderzeichen, potenziell ReDoS) ([search.pipe.ts](../../app/shared/search.pipe.ts#L67)).
- **`userConfig` ohne Null-Prüfung** im Template und in `currecyFormat`/`getOrderValueClass` ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L73), [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L271), [#L279](../../app/ordermatrix/basket/basket.component.ts#L279)).
- **`offerValue = 0` wird ausgeblendet** (truthy-Prüfung) ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L90)).
- **Druck per Pop-up mit `document.write`/`innerHTML`**, externes Bootstrap-CDN und nicht existierende `/assets/custom/print.css` ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L212-L266)); Details in [12-druck.md](./12-druck.md).
- **Keine Mengenvalidierung** (negative/Dezimalwerte möglich) ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L107-L110)).
- **Hart codierte Texte:** „Alle Kataloge drucken“, „Keine Daten gefunden“, `data-title="Artikel"`/`"Menge"` ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L16), [#L134](../../app/ordermatrix/basket/basket.component.html#L134), [#L103](../../app/ordermatrix/basket/basket.component.html#L103), [#L106](../../app/ordermatrix/basket/basket.component.html#L106)).
- **Toter Code:** auskommentierte `<print>`-Komponente ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L31)), auskommentierte Erfolgsmeldung ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L166-L171)), ungenutzte `isLoading` im Service ([basket.service.ts](../../app/ordermatrix/shared/basket.service.ts#L15)), ungenutztes injiziertes `pushService` ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L48)), Tippfehler `getBaseketOffers`, `currecyFormat`.
- **Route ohne Feature-Guard:** `/ordermatrix/basket` ist auch bei `showBasketButton = false` erreichbar ([ordermatrix-routing.module.ts](../../app/ordermatrix/ordermatrix-routing.module.ts#L24)).
- **Subscriptions ohne Abmeldung:** `getBaseketOffers()` und `getSettings()` in `ngOnInit` werden nicht beendet ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L55-L60)).

## 11. Offene Fragen

1. Soll bei verletzten Grenzen eine Aktion gesperrt werden? Im Altsystem gibt es im Warenkorb keinen Bestell-Button und keine Sperre. Gibt es einen Bestellabschluss im Warenkorb, oder bleibt die Prüfung ein Hinweis?
2. Gilt die Prüfung je **Angebot/Liefertag** (wie Altsystem) oder je Katalog bzw. für den ganzen Warenkorb?
3. W-1 nennt „Einzelpreis (falls vorhanden)“: Liefert `salesoffers/getbycatalog` Preise? Das Modell enthält keine.
4. Ist „Position entfernen“ = Menge 0 speichern fachlich korrekt (W-2)?
5. Welche Rolle hat `showMinOrderDate` im Warenkorb (Specs 12.5 nennt es, Altcode nutzt es hier nicht)?
6. Format von `offerDate` im API-Vertrag (Altcode erwartet `dd.MM.yyyy`) und Zeitzonenbehandlung von `OrderItem.date` im Backend.
