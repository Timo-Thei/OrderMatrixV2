# Modul Reklamationen (RK)

> **STATUS: OFFEN – Aufnahme in die Neuentwicklung ist NICHT entschieden** ([Specs.md](../Specs.md), Abschnitt 10, Frage 1; Abschnitt 8 „Nicht im Umfang (sofern nicht freigegeben)“).
> Die Lazy-Route `claims` ist in [app-routing.module.ts](../../app/app-routing.module.ts#L21) auskommentiert. Das `ClaimsModule` wird jedoch in [app.module.ts](../../app/app.module.ts#L17) importiert und **eager** in die `imports` aufgenommen ([app.module.ts](../../app/app.module.ts#L51)); seine Routen ([claims.routing.ts](../../app/claims/claims.routing.ts#L10-L21)) werden damit vor dem Wildcard-Eintrag des `AppRoutingModule` registriert. Header-Link und Startseiten-Kachel erscheinen bei `showClaims = true` ([header.component.html](../../app/header/header.component.html#L63-L69), [home.component.html](../../app/home/home.component.html#L61-L77)); die ausgelieferte `settings.json` setzt `"showClaims": true` ([settings.json](../../assets/settings.json#L31)). Annahme: Das Modul ist im Altsystem daher erreichbar (zur Laufzeit zu verifizieren).
> Diese Datei dokumentiert das Modul vollständig als Entscheidungsgrundlage. Alle Anforderungen in Abschnitt 7 gelten nur **nach fachlicher Freigabe** (Specs-ID B-2, Prio K).

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.7 / 12.13.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Kunden erfassen Reklamationen zu gelieferter Ware. Dazu suchen sie die betroffene Lieferung (nach Artikelnummer oder Los), wählen eine Lieferposition bzw. ein Los aus, geben die reklamierte Menge, Notizen und eine Qualitätsbewertung je QM-Prüfpunkt (Stichprobe) ein und schließen die Reklamation ab; der Abschluss übermittelt und druckt den Reklamationsbericht. Eine Übersicht zeigt alle Reklamationen der Adresse mit reklamierter und akzeptierter Menge, Status und QM-Ergebnis.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [claims.module.ts](../../app/claims/claims.module.ts#L24-L53) | NgModule | Deklariert 6 Komponenten, stellt `ClaimsService`, `ReturnsService`, `LastOrdersService`, `ClaimGuard` bereit; nutzt ngx-bootstrap `Collapse`/`Accordion`, `ng2-validation`, `ngx-mydatepicker`. |
| [claims.routing.ts](../../app/claims/claims.routing.ts#L10-L21) | Routing | Routen `claims/claimsmanager`, `claims/newclaim`. |
| [claimsmanager.component.ts](../../app/claims/claimsmanager/claimsmanager.component.ts#L6-L30) / [.html](../../app/claims/claimsmanager/claimsmanager.component.html#L1) | Component | Einstiegsseite; lädt QM-Daten vor und bettet `claimslist` ein. |
| [claimslist.component.ts](../../app/claims/claimslist/claimslist.component.ts#L9-L71) / [.html](../../app/claims/claimslist/claimslist.component.html#L1-L50) | Component | Liste der Reklamationen, Button „Erfassen“, Löschlogik (ohne UI). |
| [newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L18-L154) / [.html](../../app/claims/newclaim/newclaim.component.html#L1-L127) / [.scss](../../app/claims/newclaim/newclaim.component.scss#L1-L22) | Component | Erfassung einer neuen Reklamation inkl. Modal-Dialog (jQuery/Bootstrap). |
| [claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L16-L141) / [.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L1-L130) | Component | Lieferungssuche im Dialog, Lose aufklappen, Position wählen. |
| [claimssearch.model.ts](../../app/claims/claimsorderlist/claimssearch.model.ts#L3-L6) | Model | Formularwerte der Suche. |
| [claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L19-L148) / [.html](../../app/claims/claimitementry/claimitementry.component.html#L1-L164) / [.scss](../../app/claims/claimitementry/claimitementry.component.scss#L1-L9) | Component | Erfassung einer Reklamationsposition inkl. QM-Bewertung. |
| [claimsitementry.model.ts](../../app/claims/claimitementry/claimsitementry.model.ts#L1-L3) | Model | Leere Klasse (ungenutzt). |
| [claimqmentry.component.ts](../../app/claims/claimqmentry/claimqmentry.component.ts#L13-L36) / [.html](../../app/claims/claimqmentry/claimqmentry.component.html#L1-L21) | Component | QM-Erfassung als eigene Komponente – **Stub**, in keiner Vorlage verwendet. |
| [claim.guard.ts](../../app/claims/shared/claim.guard.ts#L4-L15) | Guard (CanDeactivate) | Verhindert Verlassen einer nicht abgeschlossenen Reklamation. |
| [claims.service.ts](../../app/claims/shared/claims.service.ts#L22-L186) | Service | API `claimsmanagement/*`, Zustand der aktuellen Reklamation (Subjects). |
| [lastorder.service.ts](../../app/claims/shared/lastorder.service.ts#L10-L60) | Service | Lieferungssuche `salesorders/getlastordersby*`. |
| [returns.service.ts](../../app/claims/shared/returns.service.ts#L10-L80) | Service | Retouren/ausgelieferte Artikel – **ungenutzt**. |
| [claim-header.model.ts](../../app/claims/shared/claim-header.model.ts#L3-L18), [claim-item.model.ts](../../app/claims/shared/claim-item.model.ts#L3-L28), [claimStatus.enum.ts](../../app/claims/shared/claimStatus.enum.ts#L1-L7), [orders.model.ts](../../app/claims/shared/orders.model.ts#L1-L29), [lastorder.model.ts](../../app/claims/shared/lastorder.model.ts#L1-L12), [user-address.model.ts](../../app/claims/shared/user-address.model.ts#L1-L5), [contact.model.ts](../../app/claims/shared/contact.model.ts#L1-L4), [qmsample.model.ts](../../app/claims/shared/qmsample.model.ts#L1-L21), [qmcheckpoint.model.ts](../../app/claims/shared/qmcheckpoint.model.ts#L1-L30), [qmrating.model.ts](../../app/claims/shared/qmrating.model.ts#L1-L15), [returns.model.ts](../../app/claims/shared/returns.model.ts#L1-L8), [returnitem.model.ts](../../app/claims/shared/returnitem.model.ts#L1-L14), [returnreason.model.ts](../../app/claims/shared/returnreason.model.ts#L1-L5) | Models/Enums | siehe Abschnitt 4. |
| [emitter.service.ts](../../app/core/emitter.service.ts#L1-L22) | Service (geteilt) | Globale Event-Kanäle (`CLAIM`, `CLAIMENTRY`, `closeModal`, `error`, `itemExistsError`, `disableSavingButton`, `RELOADCLAIM`). |
| [search.pipe.ts](../../app/shared/search.pipe.ts#L57-L81) | Pipe (geteilt) | Filter in Lieferungs- und Positionsliste. |
| [logoutredirect.component.ts](../../app/authentication/logoutredirect/logoutredirect.component.ts#L7-L29) | Component (fremd) | Injiziert `ClaimsService`, Aufräumlogik auskommentiert. |

### 2.2 Routen und Guards

| Pfad | Komponente | Guards | Beleg |
|------|------------|--------|-------|
| `/claims` | (kein Container, nur Kinder) | `AuthGuard`, `MaintenanceGuard` | [claims.routing.ts](../../app/claims/claims.routing.ts#L11-L13) |
| `/claims` (leer) | Redirect auf `claimsmanager` | – | [claims.routing.ts](../../app/claims/claims.routing.ts#L15) |
| `/claims/claimsmanager` | `ClaimsmanagerComponent` | `AuthGuard` | [claims.routing.ts](../../app/claims/claims.routing.ts#L16) |
| `/claims/newclaim` | `NewClaimComponent` | `AuthGuard`; `canDeactivate: ClaimGuard` | [claims.routing.ts](../../app/claims/claims.routing.ts#L17) |
| `/claims/**` | Redirect auf `/claims` | – | [claims.routing.ts](../../app/claims/claims.routing.ts#L18) |
| Lazy-Route `claims` im App-Routing | auskommentiert (Translation-Service-Problem bei Lazy Loading) | – | [app-routing.module.ts](../../app/app-routing.module.ts#L14-L21) |

Einstiege: Header-Link `/claims/claimsmanager` (Key `Complaints` = „Reklamationen“, [de_DE.json](../../assets/i18n/de_DE.json#L1050)) und Startseiten-Kachel `/claims` (Keys `Complaintmanagement` = „Reklamationsmanagement“, `EnterComplaints` = „Reklamationen erfassen“, [de_DE.json](../../assets/i18n/de_DE.json#L1049), [#L1159](../../assets/i18n/de_DE.json#L1159)), beide nur bei `showClaims == true` ([header.component.html](../../app/header/header.component.html#L63-L69), [header.component.ts](../../app/header/header.component.ts#L52), [home.component.html](../../app/home/home.component.html#L61-L77), [home.component.ts](../../app/home/home.component.ts#L47)). Die Routen selbst prüfen das Flag **nicht**.

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `showClaims` | boolean | Blendet Header-Link und Startseiten-Kachel ein/aus ([settings.model.ts](../../app/core/settings/settings.model.ts#L15), [settings.json](../../assets/settings.json#L31)). Kein Routenschutz. |
| `qmSettings.costCenter` | number | Kostenstelle für die QM-Stichprobenabfrage (`getqmsamples/…/{costCenter}`) und wird als `claim.costCenter` mitgesendet ([settings.model.ts](../../app/core/settings/settings.model.ts#L45-L48), [settings.json](../../assets/settings.json#L22-L29), [claims.service.ts](../../app/claims/shared/claims.service.ts#L92-L99), [claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L95)). |
| `qmSettings.testInstructions` | number[] | Im Modell definiert ([settings.model.ts](../../app/core/settings/settings.model.ts#L47)), im Code **nicht ausgewertet**. Muss trotzdem kompatibel gelesen werden. |
| `comKey` | number | Firmenschlüssel; wird in jede neue Reklamation übernommen ([claims.service.ts](../../app/claims/shared/claims.service.ts#L162-L163)). |
| `apiUrl` | string | Basis-URL aller Requests ([csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L41-L52)). |

## 3. Funktionen

### RK-F01 Einstieg und QM-Vorladen (Reklamationsmanager)
- **Auslöser:** Route `/claims` bzw. `/claims/claimsmanager`.
- **Ablauf:**
  1. Der Konstruktor abonniert `addressService.userAddressSubject` und ruft je Adresse `claimsService.getQMSamples(0, addressKey)` auf – Kommentar „Evtl. vorladen der QM Daten“ ([claimsmanager.component.ts](../../app/claims/claimsmanager/claimsmanager.component.ts#L15-L21)).
  2. `getQMSamples` liest die Settings, merkt `costCenter`, setzt `isLoading` und lädt die Stichprobe; das Ergebnis wird in `pureQMSample` und im `ReplaySubject qmSample` abgelegt ([claims.service.ts](../../app/claims/shared/claims.service.ts#L87-L111)).
  3. Die Vorlage zeigt nur `<claimslist>` ([claimsmanager.component.html](../../app/claims/claimsmanager/claimsmanager.component.html#L1)).
  4. Beim Verlassen wird die Subscription beendet ([claimsmanager.component.ts](../../app/claims/claimsmanager/claimsmanager.component.ts#L25-L29)).
- **API:** `GET claimsmanagement/getqmsamples/{addressId}/0/{qmSettings.costCenter}` → `QMSample`.
- **Geschäftsregeln:** Artikelnummer `0` – Annahme: liefert den allgemeinen QM-Prüfplan der Kostenstelle unabhängig vom Artikel.
- **Fehlerfälle:** `isLoading = false`, Fehler weitergereicht, kein Handler im Aufrufer ([claims.service.ts](../../app/claims/shared/claims.service.ts#L106-L109)).
- **Beleg:** siehe oben.

### RK-F02 Reklamationsliste anzeigen
- **Auslöser:** Anzeige von `claimslist` (in RK-F01) und jeder Adresswechsel.
- **Ablauf:**
  1. `loadClaims()` setzt `isLoading`, wartet auf die Adresse und ruft `claimsService.loadClaims(addressKey)` ([claimslist.component.ts](../../app/claims/claimslist/claimslist.component.ts#L26-L48), [claims.service.ts](../../app/claims/shared/claims.service.ts#L49-L60)).
  2. Darstellung je Reklamation: Kopfzeile `reportID reportDesc - creationDate` ([claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L28-L31)); je Position: Artikelnummer, Bezeichnung, „Reklamierte Menge“ (`quantity unit`), „Akzeptierte Menge“ (`acceptedQuantity unit`), Status, „Ergebnis“ (`qmInstructionResult`) ([claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L17-L40)).
  3. Status-Text: `getStatusDesc(status)` → bei `status > 2` „Abgeschlossen“, sonst „Offen“ ([claimslist.component.ts](../../app/claims/claimslist/claimslist.component.ts#L64-L70)).
  4. Button „Erfassen“ navigiert nach `/claims/newclaim` ([claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L4)).
- **API:** `GET claimsmanagement/getclaims/{addressId}` → `ClaimHeader[]`.
- **Geschäftsregeln:** Spaltentitel teils übersetzt (`Report` = „Bericht“, `Date` = „Datum“, `Item`, `State` = „Status“; [de_DE.json](../../assets/i18n/de_DE.json#L840), [#L375](../../assets/i18n/de_DE.json#L375), [#L929](../../assets/i18n/de_DE.json#L929)), teils fest deutsch („Reklamierte Menge“, „Akzeptierte Menge“, „Ergebnis“). Status wird je **Position** angezeigt, nicht je Kopf.
- **Fehlerfälle:** Leer/keine Daten: fest codiert „Kein Daten gefunden“ (Tippfehler im Original, [claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L10-L12)). Laden: Spinner + `LoadingData` ([claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L47-L49)). Fehler: nur `isLoading = false` ([claimslist.component.ts](../../app/claims/claimslist/claimslist.component.ts#L44-L46)), keine Meldung.
- **Beleg:** siehe oben.

### RK-F03 Reklamation löschen (ohne Bedienelement)
- **Auslöser:** Methode `deleteItem(claim)` – in keiner Vorlage gebunden ([claimslist.component.ts](../../app/claims/claimslist/claimslist.component.ts#L50-L62), [claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L1-L50)).
- **Ablauf:**
  1. `claim.AddressId = addressKey` ([claimslist.component.ts](../../app/claims/claimslist/claimslist.component.ts#L51)).
  2. `DELETE claimsmanagement/deleteclaim` mit der Reklamation als JSON-Body ([claims.service.ts](../../app/claims/shared/claims.service.ts#L148-L157)); Erfolg sendet `RELOADCLAIM` (kein Empfänger vorhanden).
  3. Danach Liste neu laden ([claimslist.component.ts](../../app/claims/claimslist/claimslist.component.ts#L52-L61)).
- **API:** `DELETE claimsmanagement/deleteclaim`, Body `ClaimHeader` (inkl. `AddressId`).
- **Geschäftsregeln:** Keine Statusprüfung im Client, keine Rückfrage. Annahme: Backend prüft, ob Löschen im aktuellen Status erlaubt ist.
- **Fehlerfälle:** Kein Fehler-Handler ([claimslist.component.ts](../../app/claims/claimslist/claimslist.component.ts#L52)).
- **Beleg:** siehe oben. Specs B-2 nennt „Löschen“ ausdrücklich.

### RK-F04 Neue Reklamation beginnen
- **Auslöser:** Route `/claims/newclaim`.
- **Ablauf:**
  1. Konstruktor erzeugt leere `UserAddress`/`ClaimHeader`, abonniert `claimsService.Claim` und ruft `getNewClaim()` ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L55-L67)).
  2. `getNewClaim()` liest Settings, setzt `comKey` und `reportDesc = ''` und publiziert die Reklamation ([claims.service.ts](../../app/claims/shared/claims.service.ts#L159-L167)).
  3. Kundenanschrift über `claimsService.userAddressSubject` → `getUserAddress(addressKey)` ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L69-L71), [claims.service.ts](../../app/claims/shared/claims.service.ts#L37-L41), [#L62-L73](../../app/claims/shared/claims.service.ts#L62-L73)).
  4. Anzeige (schreibgeschützt): `Customer` („Kunde“) = `addressId`, `addressDesc`, `postalCodeStreet`; Eingabefeld „Erfasser“ → `claim.reportDesc` (Autofokus) ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L6-L36)). Eine Ansprechpartner-Auswahl (`contacts`) ist auskommentiert ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L30-L32), [newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L35)).
  5. Buttons: „Hinzufügen“ (`Add`) öffnet den Dialog, deaktiviert solange `claim.reportDesc == ''` oder gespeichert wird; „Beenden“ (`Exit`) → RK-F12 ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L47-L55)).
- **API:** `GET claimsmanagement/getuseraddress/{addressId}` → `UserAddress`.
- **Geschäftsregeln:** „Erfasser“ ist Pflicht, bevor Positionen hinzugefügt werden können. `isPrinted = false` beim Start ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L99-L101)).
- **Fehlerfälle:** Kein Handler für Adressfehler.
- **Beleg:** siehe oben.

### RK-F05 Lieferungen suchen (Dialog)
- **Auslöser:** Klick „Hinzufügen“ öffnet das Bootstrap-Modal `#modalDialog` (statischer Hintergrund, ESC deaktiviert); im Body wird `claimsorderslist` angezeigt, solange `claimEntry` falsch ist ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L48), [#L108-L117](../../app/claims/newclaim/newclaim.component.html#L108-L117)).
- **Ablauf:**
  1. Beim Erzeugen werden `disableSavingButton` und `error` zurückgesetzt ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L42-L49)).
  2. Formular „Lieferungen durchsuchen“ (`SearchDeliveries`): Feld `searchterm` („Suchbegriff“), Auswahl `selectedOption` („Suchkriterium“) mit `Artikelnummer` (1, Vorgabe) und `Los` (2); Option `Suchbegriff` (3) auskommentiert ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L28-L32), [#L51-L55](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L51-L55), [claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L2-L36)).
  3. Absenden (`Search` = „Suche“) → `searchOrders(value)`: Fehler zurücksetzen, Listen leeren, Filter leeren, `getLastOrders(addressId, searchterm, +selectedOption)` ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L78-L85)).
  4. Ergebnis → `orders`; alle Zeilen zugeklappt ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L86-L92)).
  5. Gibt es Treffer, werden die QM-Stichproben für den Artikel der **ersten** Zeile vorgeladen – Kommentar „Ist etwas langsam“ ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L94-L97)).
- **API:** je Option (Suchbegriff unkodiert im Pfad, [lastorder.service.ts](../../app/claims/shared/lastorder.service.ts#L17-L41)):
  - 1 → `GET salesorders/getlastordersbyitemid/{addressId}/{searchterm}`
  - 2 → `GET salesorders/getlastordersbylot/{addressId}/{searchterm}`
  - 3 → `GET salesorders/getlastordersbysearchterm/{addressId}/{searchterm}` (im UI nicht wählbar)
  - danach `GET claimsmanagement/getqmsamples/{addressId}/{orders[0].itemId}/{costCenter}`.
- **Geschäftsregeln:** Suchbegriff hat keinen Validator; der Hinweis „Suchbegriff ist erforderlich.“ ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L11-L13)) kann daher nie erscheinen und der Button ist immer aktiv ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L53)).
- **Fehlerfälle:** `handleError` baut `"{status} - {statusText} {body.error}"` und loggt ([lastorder.service.ts](../../app/claims/shared/lastorder.service.ts#L44-L58)); `isLoading` bleibt dabei `true` (Spinner „Lieferungen suchen“ bleibt stehen, [claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L120-L124)); der Aufrufer hat keinen Fehler-Handler. Leer: „Keine Daten gefunden“ ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L126-L128)).
- **Beleg:** siehe oben.

### RK-F06 Lieferungen filtern und Lose aufklappen
- **Auslöser:** Ergebnisliste vorhanden ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L38)).
- **Ablauf:**
  1. Tabelle „Lieferungen“ (`Deliveries`): Spalten Lose (Auf-/Zuklapp-Icon), Artikel, Bezeichnung, `DeliveryDate` (Lieferdatum), „Beleg“ (`documentId`), Menge + Einheit, Plus-Icon ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L50-L72)).
  2. Klick auf eine Zeile → `toggleCollapse(idx)`: geöffnete Zeile schließen, sonst alle schließen und diese öffnen (Akkordeon) ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L102-L114)).
  3. Aufgeklappt: Unterpositionen (Lose) mit Menge in Einheit, Menge in Basiseinheit, MHD, Losnummer, Plus-Icon „Retoure“ ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L73-L97)). Ohne Unterpositionen eine Zeile mit den Daten der Lieferung selbst ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L98-L107)).
  4. Filterfeld „Los suchen“ filtert die Lieferungen per `search: query` (Volltext über das gesamte JSON-Objekt inkl. Unterpositionen, [search.pipe.ts](../../app/shared/search.pipe.ts#L73-L76)); ist der Filter nicht leer, werden alle Zeilen aufgeklappt, sonst zugeklappt ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L45), [claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L116-L130)).
- **API:** –
- **Geschäftsregeln:** Der Auf-/Zuklapp-Zustand wird über den Index der **ungefilterten** Liste geführt, die Vorlage nutzt aber den Index der **gefilterten** Liste ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L62)) – Annahme: bei aktivem Filter können falsche Zeilen auf-/zuklappen und `addReturn(idx, i)` greift auf die falsche Lieferung zu ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L132-L135)).
- **Fehlerfälle:** RegExp-Fehler bei Sonderzeichen im Filter ([search.pipe.ts](../../app/shared/search.pipe.ts#L75)).
- **Beleg:** siehe oben.

### RK-F07 Lieferposition bzw. Los zur Reklamation auswählen
- **Auslöser:** Plus-Icon in einer Lieferzeile (`addReturnItem(order)`) oder in einer Loszeile (`addReturn(idx, i)`) ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L71), [#L95](../../app/claims/claimsorderlist/claimsorderlist.component.html#L95), [#L105](../../app/claims/claimsorderlist/claimsorderlist.component.html#L105)).
- **Ablauf:**
  1. `ngOnInit()` wird erneut aufgerufen (Formular zurücksetzen, Subscriptions neu anlegen) ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L132-L140)).
  2. `claimsService.startClaimItem(order)` sendet `CLAIMENTRY = true` und publiziert die Position in `itemToClaim` ([claims.service.ts](../../app/claims/shared/claims.service.ts#L177-L181)).
  3. `NewClaimComponent` übernimmt die Position als `actOrder`, **nur wenn** `orderId > 0`, und schaltet den Dialog-Body auf `claimitementry` ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L73-L77), [#L87-L89](../../app/claims/newclaim/newclaim.component.ts#L87-L89), [newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L115-L116)).
- **API:** –
- **Geschäftsregeln:** Annahme: Ist `orderId` einer Losposition 0/leer, wird die Erfassung trotzdem angezeigt, aber mit `actOrder = null` bzw. der vorherigen Position (Fehlerrisiko).
- **Fehlerfälle:** keine Meldungen.
- **Beleg:** siehe oben.

### RK-F08 Reklamationsposition erfassen
- **Auslöser:** Dialog im Modus `claimEntry = true`.
- **Ablauf** (Getter `item`, beim ersten Rendern, [claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L57-L110)):
  1. Neue `ClaimItem` aus der Lieferposition vorbelegen: `itemId`, `itemDesc` (= `itemCaption`), `quantity`, `unit`, `bestBeforeDate` (= `bestBefore`), `documentNumber` (= `documentId`), `recordKey` (= `itemLineKey`), `isSubItem`, `orderId`, `lot` ([#L60-L76](../../app/claims/claimitementry/claimitementry.component.ts#L60-L76)).
  2. `deliveryDate` wird auf Mitternacht UTC des lokalen Datums normalisiert ([#L71-L74](../../app/claims/claimitementry/claimitementry.component.ts#L71-L74)).
  3. Menge in PE: bei `unit === baseUnit` = `quantity`, sonst `quantityBaseUnit`; `unitPU = baseUnit` ([#L78-L84](../../app/claims/claimitementry/claimitementry.component.ts#L78-L84)).
  4. QM-Stichprobe aus `pureQMSample` übernehmen und auf `qmSample` abonnieren; `qmsample.lotNumber = lot` ([#L86-L93](../../app/claims/claimitementry/claimitementry.component.ts#L86-L93)).
  5. `claim.costCenter = claimsService.costCenter` ([#L95](../../app/claims/claimitementry/claimitementry.component.ts#L95)).
  6. **Dublettenprüfung:** Existiert in `claim.items` bereits eine Position mit gleicher `itemId` **und** `documentNumber`, wird sie nicht hinzugefügt, die Meldung „Artikel existiert bereits in der Liste“ gesendet, `CLAIMENTRY = false` gesetzt und der Dialog geschlossen; sonst wird die Position **sofort** an `claim.items` angehängt ([#L97-L106](../../app/claims/claimitementry/claimitementry.component.ts#L97-L106)). Die Meldung erscheint unter den Buttons von „Neue Reklamation“ ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L83-L85), [newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L65)).
  7. Formular ([claimitementry.component.html](../../app/claims/claimitementry/claimitementry.component.html#L1-L107)): schreibgeschützt Artikel/Bezeichnung, `Order` („Auftrag“), Einheiten, „MHD“, „Losnummer“, „Beleg“; editierbar „Liefermenge in BE“ (`quantity`, Pflicht, min 1, max = gelieferte Menge, Meldung „Max. Menge = {quantity}“), „Liefermenge in PE“ (`claimedQuantityPU`, min 1, max = `quantityBaseUnit`, Meldung „Max. Menge = {quantityBaseUnit}“, gesperrt wenn `unit === baseUnit`), `Notes` („Notizen“) in zwei Zeilen `note1`/`note2`.
  8. Enter-Taste wird im Formular unterdrückt (`preventEnter`, [claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L112-L116)).
  9. Ein Feld „Retourgrund“ (`returnReason` aus `returnsService.returnReasons`) ist auskommentiert ([claimitementry.component.html](../../app/claims/claimitementry/claimitementry.component.html#L118-L126)).
- **API:** – (QM-Daten aus RK-F01/RK-F05).
- **Geschäftsregeln:** Die Mengenvalidierung wirkt nur als Anzeige; `isInvalid()` prüft sie **nicht** (siehe RK-F09), Speichern ist also mit Menge > Liefermenge oder leer möglich. Annahme: „BE“ = Bestelleinheit (`unit`), „PE“ = im Code `unitPU = baseUnit` (Basiseinheit).
- **Fehlerfälle:** Lade-/Speicherhinweise `LoadingData` / `SavingChanges` („Änderungen werden gespeichert“) ([claimitementry.component.html](../../app/claims/claimitementry/claimitementry.component.html#L137-L148), [de_DE.json](../../assets/i18n/de_DE.json#L873)).
- **Beleg:** siehe oben.

### RK-F09 QM-Prüfung (Stichprobe) bewerten
- **Auslöser:** Erfassungsdialog mit geladener Stichprobe (`qmsample?.checkpoints`).
- **Ablauf:**
  1. Je `QMCheckpoint` ein Label (`caption`) und eine Auswahlliste der `ratings` (`ratingId` / `caption`), gebunden an `checkpoint.selectedRating` ([claimitementry.component.html](../../app/claims/claimitementry/claimitementry.component.html#L150-L160)).
  2. `isInvalid()`: ungültig, solange für einen Prüfpunkt keine Bewertung gewählt ist (`+selectedRating` ist `NaN` oder `0`) ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L118-L129)).
  3. Der Speichern-Button des Dialogs ist bei `isInvalid() || disabled` gesperrt ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L120), [newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L139-L145)).
  4. Die Bewertungen werden als Teil von `actItem.qmSample` mit der Position gespeichert ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L87-L92)).
- **API:** `GET claimsmanagement/getqmsamples/{addressId}/{itemId}/{costCenter}` (vorgeladen).
- **Geschäftsregeln:** Alle Prüfpunkte sind Pflicht. Ohne Stichprobe (`qmsample` leer) ist die Position sofort speicherbar. Felder wie `checkpointType`, `minimumValue`/`maximumValue`, `measuringUnit`, `numberOfRequiredMeassurement` (Messwerte) und `QMRating.colorCode` werden **nicht** genutzt – nur Bewertungsauswahl. `qmSettings.testInstructions` wird nicht ausgewertet.
- **Fehlerfälle:** keine Meldung; Button bleibt gesperrt.
- **Beleg:** siehe oben. Die separate Komponente `ClaimQMEntryComponent` ist ein unfertiger Stub (bindet nicht existierende `ratings` und `selectedRation`, [claimqmentry.component.html](../../app/claims/claimqmentry/claimqmentry.component.html#L2-L7), [claimqmentry.component.ts](../../app/claims/claimqmentry/claimqmentry.component.ts#L19-L36)) und wird nirgends verwendet.

### RK-F10 Position übernehmen
- **Auslöser:** Button `Save` („Speichern“) im Dialog-Footer, sichtbar bei `actOrder.orderId > 0` ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L120)).
- **Ablauf:**
  1. `NewClaimComponent.save()` ruft – falls gültig – `itemEntry.save()` ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L112-L116)).
  2. `ClaimItemEntryComponent.save()` sendet `disableSavingButton = true`, `CLAIM = claim`, `CLAIMENTRY = false` und schließt das Modal per jQuery ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L130-L138)). Es erfolgt **kein** API-Aufruf; der frühere Aufruf von `postItem` ist auskommentiert ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L139-L146)).
  3. `NewClaimComponent` speichert eine tiefe Kopie als `claimReady` ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L79-L81)) und zeigt die Positionen: Artikel, Bezeichnung, „Losnummer“, „reklamierte Menge in BE“, „reklamierte Menge in PE“, „Belegnummer“; Spalten QM-Status, Retourgrund und Löschen sind auskommentiert ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L67-L105)).
- **API:** – (nur lokal bis RK-F12).
- **Geschäftsregeln:** Positionen lassen sich nach Übernahme weder bearbeiten noch entfernen. Der Filter `search: {…: query}` in der Positionsliste hat kein Eingabefeld (`query` existiert nicht) und filtert daher nicht ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L87)).
- **Fehlerfälle:** Die auskommentierte Variante kannte die Meldung „Speichern fehlgeschlagen!“ ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L145)); aktuell keine.
- **Beleg:** siehe oben.

### RK-F11 Dialog abbrechen
- **Auslöser:** `×` oder `Cancel` („Abbrechen“) im Dialog ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L112), [#L121](../../app/claims/newclaim/newclaim.component.html#L121)).
- **Ablauf:**
  1. `actOrder = null`, `claimEntry = false`, `close()` sendet `closeModal` ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L135-L137)).
  2. Die Erfassungskomponente entfernt daraufhin die **letzte** Position aus `claim.items` (`pop()`), da sie in RK-F08 bereits angehängt wurde ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L45-L49)).
  3. Die Suchliste setzt Ergebnisse und Formular zurück ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L57-L65)).
- **API:** –
- **Geschäftsregeln:** Abbrechen verwirft die gerade erfasste Position.
- **Fehlerfälle:** Die `closeModal`-Subscriptions werden nie beendet. Annahme aus der Codeanalyse: Jede bereits zerstörte Erfassungsinstanz entfernt beim nächsten Abbrechen ebenfalls eine Position, sodass bereits übernommene Positionen aus `claim` verschwinden, während `claimReady` (Anzeige) sie weiter zeigt; ebenso wird beim Abbrechen in der Suchansicht (ohne neue Position) ggf. eine übernommene Position entfernt.
- **Beleg:** siehe oben.

### RK-F12 Reklamation abschließen und drucken
- **Auslöser:** Button `Exit` („Beenden“, [de_DE.json](../../assets/i18n/de_DE.json#L227)) ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L51-L53)).
- **Ablauf** (`print()`, [newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L118-L133)):
  1. Fehlermeldung zurücksetzen.
  2. Mit Positionen: `isPrinted = true`, `isSavingData = true`, `claim.AddressId = userAddress.addressId`, dann `claimsService.print(claim)`.
  3. Service: `POST claimsmanagement/print` mit der kompletten Reklamation; bei Erfolg wird eine leere Reklamation und ein leeres `Orders` publiziert und nach `/claims/claimsmanager` navigiert ([claims.service.ts](../../app/claims/shared/claims.service.ts#L134-L146)).
  4. Ohne Positionen: nur Navigation nach `/claims`.
- **API:** `POST claimsmanagement/print`, Body `ClaimHeader` (mit `AddressId`, `comKey`, `reportDesc`, `costCenter`, `items[]` inkl. `qmSample`); Antwortinhalt wird nicht ausgewertet.
- **Geschäftsregeln:** Annahme: Da `createclaim` nicht aufgerufen wird, legt das Backend die Reklamation beim `print` an und erzeugt den Bericht serverseitig (kein Dokument im Client). `AddressId` stammt hier aus `getuseraddress` (`addressId`), beim Löschen aus `addressKey` (RK-F03).
- **Fehlerfälle:** „Reklamation konnte nicht abgeschlossen werden“ ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L127)) unter den Buttons. `isPrinted` bleibt dabei `true`, sodass der Verlassen-Schutz (RK-F13) danach nicht mehr greift und die Erfassung verloren gehen kann.
- **Beleg:** siehe oben.

### RK-F13 Schutz vor Verlassen einer offenen Reklamation
- **Auslöser:** Navigation weg von `/claims/newclaim`.
- **Ablauf:**
  1. `ClaimGuard.canDeactivate`: Gibt es Positionen und ist `isPrinted` falsch → `window.alert('Aktuelle Reklamation wurde nicht abgeschlossen! Bitte auf Beenden klicken!')` und Navigation abbrechen; Ausnahmen werden verschluckt ([claim.guard.ts](../../app/claims/shared/claim.guard.ts#L6-L14)).
  2. Zusätzlich sendet `ngOnDestroy` bei nicht gedruckter Reklamation mit Positionen automatisch `print` ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L103-L106)) – Annahme: nur wirksam, wenn der Guard umgangen wird (z. B. Logout/401-Umleitung über `window.location`).
- **API:** ggf. `POST claimsmanagement/print`.
- **Geschäftsregeln:** Browser-Schließen/Neuladen wird nicht abgefangen (kein `beforeunload`).
- **Fehlerfälle:** Ergebnis von `print` in `ngOnDestroy` wird ignoriert.
- **Beleg:** siehe oben.

### RK-F14 Einzelne Position an den Server senden (ungenutzt)
- **Auslöser:** keiner – `postItem` wird nirgends aufgerufen (Aufruf auskommentiert, [claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L139)).
- **Ablauf:** Tiefe Kopie der Reklamation, nur mit der **letzten** Position; `POST claimsmanagement/createclaim`; `reportID` aus der Antwort übernehmen, `claim` publizieren, `CLAIMENTRY = false` ([claims.service.ts](../../app/claims/shared/claims.service.ts#L113-L132)).
- **API:** `POST claimsmanagement/createclaim`, Body `ClaimHeader` mit genau einer Position → `ClaimHeader` (`reportID`).
- **Geschäftsregeln:** Annahme: früheres Konzept „Position sofort speichern, Bericht über `reportID` fortführen“.
- **Fehlerfälle:** Fehler weitergereicht.
- **Beleg:** siehe oben.

### RK-F15 Ansprechpartner laden (ungenutzt)
- **Auslöser:** keiner – `getContacts` wird nicht aufgerufen; Auswahl im Template auskommentiert ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L30-L32)).
- **Ablauf:** `GET claimsmanagement/getcontacts/{addressId}` → `Contact[]` ([claims.service.ts](../../app/claims/shared/claims.service.ts#L75-L85)); Zielfeld wäre `ClaimHeader.contactId` ([claim-header.model.ts](../../app/claims/shared/claim-header.model.ts#L11)).
- **API:** siehe Ablauf.
- **Geschäftsregeln:** Heute ersetzt das Freitextfeld „Erfasser“ (`reportDesc`) die Auswahl.
- **Fehlerfälle:** Fehler weitergereicht.
- **Beleg:** siehe oben.

### RK-F16 Retouren und ausgelieferte Artikel (ungenutzt)
- **Auslöser:** keiner – `ReturnsService` wird injiziert ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L42), [claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L41), [newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L56)), aber keine Methode wird aufgerufen; das Laden von Retourgründen ist auskommentiert ([returns.service.ts](../../app/claims/shared/returns.service.ts#L16-L18)), die Eigenschaft `returnReasons` existiert nicht.
- **Ablauf:** `getOrders(addressId, searchterm, option)` ([returns.service.ts](../../app/claims/shared/returns.service.ts#L20-L47)) und `getReturns(addressId)` ([returns.service.ts](../../app/claims/shared/returns.service.ts#L49-L56)).
- **API:**
  - 1 → `GET salesorders/getdelivereditemsbyitemid/{addressId}/{searchterm}`
  - 2 → `GET salesorders/getdelivereditemsbyitemcaption/{addressId}/{searchterm}` (Option heißt `lot`, Endpunkt sucht nach Bezeichnung)
  - 3 → `GET salesorders/getdelivereditemsbysearchterm/{addressId}/{searchterm}`
  - `GET salesreturns/{addressId}` → `Returns[]`
- **Geschäftsregeln:** Vorgänger der Lieferungssuche (Annahme).
- **Fehlerfälle:** `handleError` wie in RK-F05 ([returns.service.ts](../../app/claims/shared/returns.service.ts#L58-L72)); `handleErrorPromise` mit Text „Fehler bei Abfrage“ ([returns.service.ts](../../app/claims/shared/returns.service.ts#L74-L79)) ungenutzt.
- **Beleg:** siehe oben.

### Statusübergänge der Reklamation

Enum `ClaimStatus` ([claimStatus.enum.ts](../../app/claims/shared/claimStatus.enum.ts#L1-L7)), verwendet in `ClaimHeader.status` und `ClaimItem.status` ([claim-header.model.ts](../../app/claims/shared/claim-header.model.ts#L9), [claim-item.model.ts](../../app/claims/shared/claim-item.model.ts#L9)):

| Wert | Name | Bedeutung (Annahme aus dem Namen) | Anzeige im Altsystem ([claimslist.component.ts](../../app/claims/claimslist/claimslist.component.ts#L64-L70)) |
|------|------|-----------------------------------|------------------|
| 1 | `Open` | Reklamation angelegt, offen | „Offen“ |
| 2 | `QMEntered` | QM-Prüfung erfasst | „Offen“ |
| 3 | `QMFinished` | QM-Prüfung abgeschlossen | „Abgeschlossen“ |
| 4 | `CreditNote` | Gutschrift erstellt | „Abgeschlossen“ |
| 99 | `ALL` | Filterwert „alle“ (nicht verwendet) | – |

Übergänge (Client setzt **keinen** Status; Status wird nur gelesen und angezeigt):

| Von | Nach | Auslöser | Ort | Beleg |
|-----|------|----------|-----|-------|
| – | Entwurf (nur im Client) | Route `/claims/newclaim`, `getNewClaim()` | Client | [claims.service.ts](../../app/claims/shared/claims.service.ts#L159-L167) |
| Entwurf | Entwurf + Position | Speichern im Dialog (lokal) | Client | [claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L130-L138) |
| Entwurf + Position | Entwurf (Position verworfen) | Abbrechen im Dialog | Client | [claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L46-L48) |
| Entwurf ohne Position | verworfen | „Beenden“ ohne Positionen | Client | [newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L130-L132) |
| Entwurf mit Positionen | übermittelt (Annahme: `Open` = 1) | „Beenden“ → `POST claimsmanagement/print` | Backend | [newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L120-L129) |
| `Open` (1) | `QMEntered` (2) → `QMFinished` (3) → `CreditNote` (4) | Bearbeitung im ERP/QM (Annahme) | Backend | nur Anzeige |
| beliebig (Annahme: Backend prüft) | gelöscht | `DELETE claimsmanagement/deleteclaim` (kein UI) | Backend | [claims.service.ts](../../app/claims/shared/claims.service.ts#L148-L157) |

Dialog-Zustände in „Neue Reklamation“: **Suche** (`claimEntry = false`) → Plus-Icon → **Positionserfassung** (`claimEntry = true`) → Speichern/Abbrechen/Dublette → **geschlossen** ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L87-L89), [newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L115-L116)).

## 4. Datenmodelle

Feldnamen (inkl. Groß-/Kleinschreibung und Tippfehlern) sind Teil des API-Vertrags und bleiben unverändert.

### ClaimHeader ([claim-header.model.ts](../../app/claims/shared/claim-header.model.ts#L3-L18))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `AddressId` | number | Adresse (großes `A`!), vom Client vor `print`/`delete` gesetzt |
| `reportID` | number | Berichts-/Reklamationsnummer (vom Server) |
| `reportDesc` | string | Freitext „Erfasser“ (Pflicht im UI) |
| `comKey` | number | Firmenschlüssel aus `settings.comKey` |
| `creationDate` | Date | Anlagedatum |
| `status` | `ClaimStatus` | Status des Kopfs |
| `items` | `ClaimItem[]` | Positionen |
| `contactId` | number | Ansprechpartner (ungenutzt) |
| `costCenter` | number | Kostenstelle aus `qmSettings.costCenter` |

### ClaimItem ([claim-item.model.ts](../../app/claims/shared/claim-item.model.ts#L3-L28))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `itemId` / `itemDesc` | number / string | Artikel |
| `recordKey` | number | Schlüssel der Lieferposition (`Orders.itemLineKey`) |
| `deliveryDate` | Date | Lieferdatum (UTC-Mitternacht) |
| `isSubItem` | boolean | Position ist ein Los/Unterposition |
| `status` | `ClaimStatus` | Status der Position |
| `quantity` / `unit` | number / string | reklamierte Menge in BE |
| `acceptedQuantity` | number | akzeptierte Menge (vom Server) |
| `claimedQuantityPU` / `unitPU` | number / string | reklamierte Menge in PE (Basiseinheit) |
| `acceptedQuanaityPU` | number | akzeptierte Menge PE (Tippfehler im Feldnamen) |
| `bestBeforeDate` | string | MHD |
| `lot` | string | Losnummer |
| `documentNumber` | number | Belegnummer (Teil der Dublettenprüfung) |
| `orderId` | number | Auftrag |
| `qmId`, `creditNoteId` | number | QM-Vorgang, Gutschrift (vom Server, nicht angezeigt) |
| `note1`, `note2` | string | Notizen |
| `qmStatus` | number | QM-Status (Spalte auskommentiert) |
| `qmInstructionResult` | string | QM-Ergebnis („Ergebnis“ in der Liste) |
| `returnReason` | number | Retourgrund (UI auskommentiert) |
| `qmSample` | `QMSample` | Stichprobe mit gewählten Bewertungen |

### ClaimStatus ([claimStatus.enum.ts](../../app/claims/shared/claimStatus.enum.ts#L1-L7))
`Open = 1`, `QMEntered = 2`, `QMFinished = 3`, `CreditNote = 4`, `ALL = 99` (siehe Statusübergänge). Das Enum wird nicht exportiert (globale Skriptdeklaration).

### Orders – Lieferposition ([orders.model.ts](../../app/claims/shared/orders.model.ts#L1-L23))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `itemLineKey` | number | Schlüssel der Lieferposition |
| `itemId` / `itemCaption` | number / string | Artikel |
| `deliveryDate` | string | Lieferdatum |
| `orderId` | number | Auftrag (muss > 0 sein, RK-F07) |
| `docNo` | number | Belegnummer (nicht genutzt) |
| `quantity` / `unit` | number / string | Liefermenge in BE |
| `quantityBaseUnit` / `baseUnit` | number / string | Liefermenge in Basiseinheit |
| `quantityOrderUnit` / `OrderUnit` | number / string | Menge in Bestelleinheit (nicht genutzt; großes `O`) |
| `bestBefore` | string | MHD |
| `lot` | string | Los |
| `documentId` | number | Beleg (angezeigt als „Beleg“) |
| `isSubItem` | boolean | Unterposition (Los) |
| `subItems` | `Orders[]` | Lose der Lieferung |

### OrderSearchEnum ([orders.model.ts](../../app/claims/shared/orders.model.ts#L25-L29))
`byItemId = 1`, `lot = 2`, `bySearchtermn = 3`.

### ClaimsSearch ([claimssearch.model.ts](../../app/claims/claimsorderlist/claimssearch.model.ts#L3-L6))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `searchterm` | string | Suchbegriff |
| `selectedOption` | `OrderSearchEnum` | Suchkriterium |

### UserAddress ([user-address.model.ts](../../app/claims/shared/user-address.model.ts#L1-L5))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `addressId` | number | Kundennummer |
| `addressDesc` | string | Name |
| `postalCodeStreet` | string | PLZ/Straße |

### Contact ([contact.model.ts](../../app/claims/shared/contact.model.ts#L1-L4))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `contactId` | number | Ansprechpartner-ID |
| `contactName` | string | Name |

### QMSample ([qmsample.model.ts](../../app/claims/shared/qmsample.model.ts#L2-L21))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `devision` | `QMArea` | Bereich (Tippfehler im Feldnamen): `Unknown 0`, `Procurement 1`, `Manufacture 2`, `Inventory 3`, `Sales 4` |
| `idNumber` | number | Kennung |
| `sampleId` | number | Stichprobe |
| `lotNumber` | string | Los (vom Client gesetzt) |
| `checkPoint` | number | Prüfpunkt |
| `checkpoints` | `QMCheckpoint[]` | Prüfpunkte |

### QMCheckpoint ([qmcheckpoint.model.ts](../../app/claims/shared/qmcheckpoint.model.ts#L3-L30))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `checkpointType` | `QMCheckpointType` | `Measurement 0`, `Evaluation 1`, `All 99` |
| `checkpointId` | number | ID |
| `caption` | string | Bezeichnung (Label im UI) |
| `minimumValue` / `maximumValue` | number | Grenzwerte (Messung, ungenutzt) |
| `evaluationCaption` | string | Bewertungstext |
| `sortId` | number | Reihenfolge (Client sortiert nicht) |
| `storageStatusSet` | number | Lagerstatus |
| `measuringUnit` / `unitCaption` / `decimalDigits` | string / string / number | Messeinheit (ungenutzt) |
| `linkedCheckpoint` | number | verknüpfter Prüfpunkt |
| `numberOfRequiredMeassurement` | number | Anzahl Messungen (ungenutzt) |
| `costCenter` | number | Kostenstelle |
| `ratings` | `QMRating[]` | Auswahlwerte |
| `selectedRating` | number | gewählte Bewertung (vom Client gesetzt, als String aus `<select>`) |

### QMRating ([qmrating.model.ts](../../app/claims/shared/qmrating.model.ts#L1-L15))
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `ratingId` | number | Wert der Auswahl (0 gilt als „nicht gewählt“) |
| `caption` | string | Anzeigetext |
| `colorCode` | `QMRatingColorCode` | `NoColor 0`, `Green 1`, `Yellow 2`, `Red 3` (ungenutzt) |
| `isCheckpointFollowing` | boolean | Folgeprüfpunkt (ungenutzt) |
| `attachmentId` / `sampleAttachmentId` | number | Anhänge (ungenutzt) |

### LastOrder ([lastorder.model.ts](../../app/claims/shared/lastorder.model.ts#L1-L12)) – nur deklariert, nicht befüllt
`itemKey`, `description1`, `description2`, `orderUnit`, `orderKey`, `orderDateString`, `orderQuantity`, `orderPrice`, `orderCurrency`.

### Returns / ReturnItem / ReturnReason (ungenutzt)
| Modell | Felder | Beleg |
|--------|--------|-------|
| `Returns` | `orderId`, `orderDate`, `items: ReturnItem[]`, `releasable` | [returns.model.ts](../../app/claims/shared/returns.model.ts#L3-L8) |
| `ReturnItem` | `itemId`, `itemCaption`, `quantity`, `unit`, `orderItemLineId`, `texts: string[]`, `releasable` | [returnitem.model.ts](../../app/claims/shared/returnitem.model.ts#L1-L14) |
| `ReturnReason` | `returnReasonKey`, `returnReasonDesc`, `blockedFlag` | [returnreason.model.ts](../../app/claims/shared/returnreason.model.ts#L1-L5) |

## 5. API-Endpunkte

Alle Pfade relativ zu `apiUrl`, Header `Content-Type: application/json` und Bearer-Token; `DELETE` sendet einen JSON-Body ([csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L34-L61)). Pfadparameter werden unkodiert angehängt.

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET | `claimsmanagement/getclaims/{addressId}` | `addressKey` | `ClaimHeader[]` | [claims.service.ts#L52](../../app/claims/shared/claims.service.ts#L52) ← RK-F02, RK-F03 |
| GET | `claimsmanagement/getuseraddress/{addressId}` | `addressKey` | `UserAddress` | [claims.service.ts#L64](../../app/claims/shared/claims.service.ts#L64) ← RK-F04 |
| GET | `claimsmanagement/getcontacts/{addressId}` | `addressKey` | `Contact[]` | [claims.service.ts#L77](../../app/claims/shared/claims.service.ts#L77) ← ungenutzt (RK-F15) |
| GET | `claimsmanagement/getqmsamples/{addressId}/{itemId}/{costCenter}` | `addressKey`, Artikel (`0` im Manager), `qmSettings.costCenter` | `QMSample` | [claims.service.ts#L94-L99](../../app/claims/shared/claims.service.ts#L94-L99) ← RK-F01, RK-F05 |
| POST | `claimsmanagement/createclaim` | Body `ClaimHeader` mit nur der letzten Position | `ClaimHeader` (`reportID`) | [claims.service.ts#L119](../../app/claims/shared/claims.service.ts#L119) ← ungenutzt (RK-F14) |
| POST | `claimsmanagement/print` | Body `ClaimHeader` komplett inkl. `AddressId` | nicht ausgewertet | [claims.service.ts#L135](../../app/claims/shared/claims.service.ts#L135) ← RK-F12, RK-F13 |
| DELETE | `claimsmanagement/deleteclaim` | Body `ClaimHeader` inkl. `AddressId` | nicht ausgewertet | [claims.service.ts#L149](../../app/claims/shared/claims.service.ts#L149) ← RK-F03 (kein UI) |
| GET | `salesorders/getlastordersbyitemid/{addressId}/{searchterm}` | Artikelnummer | `Orders[]` | [lastorder.service.ts#L24](../../app/claims/shared/lastorder.service.ts#L24) ← RK-F05 |
| GET | `salesorders/getlastordersbylot/{addressId}/{searchterm}` | Losnummer | `Orders[]` | [lastorder.service.ts#L27](../../app/claims/shared/lastorder.service.ts#L27) ← RK-F05 |
| GET | `salesorders/getlastordersbysearchterm/{addressId}/{searchterm}` | Suchbegriff | `Orders[]` | [lastorder.service.ts#L30](../../app/claims/shared/lastorder.service.ts#L30) ← Option auskommentiert |
| GET | `salesorders/getdelivereditemsbyitemid/{addressId}/{searchterm}` | Artikelnummer | `Orders[]` | [returns.service.ts#L28](../../app/claims/shared/returns.service.ts#L28) ← ungenutzt |
| GET | `salesorders/getdelivereditemsbyitemcaption/{addressId}/{searchterm}` | Bezeichnung | `Orders[]` | [returns.service.ts#L31](../../app/claims/shared/returns.service.ts#L31) ← ungenutzt |
| GET | `salesorders/getdelivereditemsbysearchterm/{addressId}/{searchterm}` | Suchbegriff | `Orders[]` | [returns.service.ts#L34](../../app/claims/shared/returns.service.ts#L34) ← ungenutzt |
| GET | `salesreturns/{addressId}` | `addressKey` | `Returns[]` | [returns.service.ts#L50](../../app/claims/shared/returns.service.ts#L50) ← ungenutzt |

## 6. Zustände und Fehlerbehandlung

| Zustand | Altsystem | Beleg |
|---------|-----------|-------|
| Laden Liste | Spinner + „Daten werden geladen!“, nur wenn Service- **und** Komponentenflag gesetzt | [claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L47-L49) |
| Leer Liste | „Kein Daten gefunden“ (fest codiert) | [claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L10-L12) |
| Suche läuft | „Lieferungen suchen“ (fest codiert); bleibt bei Fehler stehen | [claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L120-L124), [lastorder.service.ts](../../app/claims/shared/lastorder.service.ts#L40) |
| Suche leer | „Keine Daten gefunden“ | [claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L126-L128) |
| Dublette | „Artikel existiert bereits in der Liste“ | [claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L103) |
| Speichern (Abschluss) | „Änderungen werden gespeichert“; Buttons gesperrt | [newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L59-L64) |
| Fehler Abschluss | „Reklamation konnte nicht abgeschlossen werden“ | [newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L127) |
| Dialogfehler | Kanal `error` wird angezeigt ([newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L118)), aber nur mit `undefined` befüllt | [claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L48), [#L79](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L79) |
| Verlassen ohne Abschluss | `window.alert` „Aktuelle Reklamation wurde nicht abgeschlossen! Bitte auf Beenden klicken!“ | [claim.guard.ts](../../app/claims/shared/claim.guard.ts#L9) |
| 401/403 | globale Abmeldung | [csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L67-L78) |
| Offline (PWA) | nicht vorhanden; ein nicht übermittelter Entwurf geht beim Neuladen verloren | – |

## 7. Anforderungen an die Neuentwicklung

Alle Anforderungen gelten nur bei Freigabe des Moduls (B-2). Die Priorität bezieht sich auf den Fall der Freigabe.

| ID | Prio (M/S/K) | Anforderung | Bezug (Specs-ID, Funktion) |
|----|--------------|-------------|----------------------------|
| RK-D01 | M | Lazy geladene Standalone-Routen `claims` → `claimsmanager` (Liste) und `claims/newclaim` (Erfassung) mit `authGuard`, `maintenanceGuard` **und** einem `canMatch`-Guard auf `settings.showClaims` (Abweichung: Altsystem prüft das Flag nur im Menü). | B-2, RK-F01, E-5 |
| RK-D02 | M | Menüeintrag „Reklamationen“ und Startseiten-Kachel nur bei `showClaims === true`; bestehende i18n-Keys `Complaints`, `Complaintmanagement`, `EnterComplaints`. | RK-F01 |
| RK-D03 | M | `settings.json`-Keys `showClaims`, `qmSettings.costCenter`, `qmSettings.testInstructions`, `comKey` werden unverändert gelesen; `testInstructions` bleibt im Modell, auch wenn ungenutzt. | E-5, Abschnitt 2.3 |
| RK-D04 | M | `ClaimsService` mit `HttpClient` und typisierten Interfaces für alle Modelle aus Abschnitt 4 (Feldnamen inkl. `AddressId`, `acceptedQuanaityPU`, `devision` unverändert); Zustand der laufenden Erfassung als Signal-Store (`claim`, `items`, `qmSample`, `saving`, `error`) statt globalem `EmitterService`/Subjects. | B-2, Kap. 8 |
| RK-D05 | M | Reklamationsliste: `GET claimsmanagement/getclaims/{addressKey}`, Neuladen bei Adresswechsel; Kopf (Bericht-Nr., Erfasser, Datum) mit Positionen (Artikel, Bezeichnung, reklamierte Menge, akzeptierte Menge, Status, Ergebnis). Desktop `mat-table` bzw. `mat-expansion-panel` je Reklamation, Smartphone `mat-card`. | RK-F02 |
| RK-D06 | M | Statusabbildung `ClaimStatus` 1–2 → „Offen“, 3–4 → „Abgeschlossen“ als reine Funktion mit Unit-Test; Texte über neue i18n-Keys. Optional (S) detaillierter Text je Status. | RK-F02, Statusübergänge |
| RK-D07 | S | Löschen einer Reklamation per `DELETE claimsmanagement/deleteclaim` (Body inkl. `AddressId`) mit Bestätigungsdialog (`MatDialog`); nur anbieten, wenn fachlich freigegeben und Status zulässig (siehe Offene Fragen). | B-2, RK-F03 |
| RK-D08 | M | Erfassungsseite: Kundenanschrift aus `GET claimsmanagement/getuseraddress/{addressKey}` schreibgeschützt; Pflichtfeld „Erfasser“ (`reportDesc`, `mat-form-field`, `required`); neue Reklamation mit `comKey` aus Settings. | RK-F04 |
| RK-D09 | M | Lieferungssuche in einem `MatDialog` (Smartphone: Vollbild, RS-5) mit Suchbegriff (Pflicht) und Kriterium Artikelnummer/Los (`mat-select`, Vorgabe Artikelnummer); Endpunkte `salesorders/getlastordersbyitemid|bylot/{addressKey}/{term}` mit URL-Kodierung des Suchbegriffs (`encodeURIComponent`). | RK-F05 |
| RK-D10 | M | Ergebnisliste mit aufklappbaren Losen (`mat-expansion-panel` oder `mat-table` mit Detailzeile), Filterfeld ohne RegExp-Auswertung; Auswahl über eindeutige Schlüssel (`itemLineKey`), nicht über Listenindex. | RK-F06, RK-F07 |
| RK-D11 | M | QM-Stichprobe je **gewähltem** Artikel laden (`GET claimsmanagement/getqmsamples/{addressKey}/{itemId}/{costCenter}`), nicht nur für die erste Trefferzeile; Ladeanzeige bis zur Verfügbarkeit, Speichern bis dahin gesperrt. | RK-F05, RK-F09 |
| RK-D12 | M | Positionserfassung als Reactive Form: Vorbelegung gemäß RK-F08; Menge BE Pflicht, 1 ≤ Menge ≤ Liefermenge; Menge PE 1 ≤ Menge ≤ `quantityBaseUnit`, gesperrt bei `unit === baseUnit`; zwei Notizfelder; Speichern nur bei gültigem Formular (Abweichung: Altsystem prüft Mengen nicht). | RK-F08 |
| RK-D13 | M | Dublettenprüfung (gleiche `itemId` + `documentNumber`) vor dem Hinzufügen; Meldung „Artikel existiert bereits in der Liste“ (i18n) im Dialog, ohne die Liste zu verändern. | RK-F08 |
| RK-D14 | M | QM-Bewertung je Prüfpunkt als `mat-select` (oder `mat-button-toggle-group` bei wenigen Werten), Reihenfolge nach `sortId`, alle Prüfpunkte Pflicht; Farbcode `colorCode` optional als Farbmarker (K). | RK-F09 |
| RK-D15 | M | Position erst beim Speichern zur Reklamation hinzufügen (kein vorzeitiges Anhängen und `pop()` beim Abbrechen); Abbrechen verwirft nur die aktuelle Eingabe. | RK-F10, RK-F11 |
| RK-D16 | S | Positionen in der Entwurfsliste vor Abschluss bearbeiten und entfernen können (im Altsystem nicht möglich, Löschspalte auskommentiert). | RK-F10 |
| RK-D17 | M | Abschluss: `POST claimsmanagement/print` mit vollständiger Reklamation (`AddressId`, `comKey`, `reportDesc`, `costCenter`, `items` inkl. `qmSample`); während des Sendens Fortschrittsanzeige und gesperrte Buttons; bei Erfolg Snackbar und Rückkehr zur Liste; bei Fehler Meldung „Reklamation konnte nicht abgeschlossen werden“ (i18n) und Entwurf bleibt geschützt (`isPrinted` erst nach Erfolg setzen). | RK-F12 |
| RK-D18 | M | Funktionaler `CanDeactivateFn` mit Material-Dialog statt `window.alert` (Text „Aktuelle Reklamation wurde nicht abgeschlossen! Bitte auf Beenden klicken!“), zusätzlich `beforeunload`-Warnung; kein automatisches Senden in `ngOnDestroy`. | RK-F13 |
| RK-D19 | K | Ansprechpartner-Auswahl über `GET claimsmanagement/getcontacts/{addressKey}` (`contactId`) nur bei fachlichem Bedarf. | RK-F15 |
| RK-D20 | K | Retourgrund, `createclaim` und `ReturnsService`-Endpunkte nur nach fachlicher Klärung übernehmen; sonst entfallen sie. | RK-F14, RK-F16 |
| RK-D21 | M | Ladezustände `mat-progress-bar`, Leerzustände mit übersetzten Texten, Fehler als `MatSnackBar`; keine fest codierten deutschen Texte (alle Labels wie „Liefermenge in BE“, „MHD“, „Losnummer“, „Erfasser“ als i18n-Keys). | Specs 3.4, 12 (allg.) |
| RK-D22 | M | Keine Offline-Speicherung von Reklamationsdaten im Service Worker; bei Offline Hinweis und Abschluss sperren. | PWA-9, PWA-10 |
| RK-D23 | M | Nur CSS, kein SCSS (`*.scss` des Altmoduls entfallen), kein jQuery/Bootstrap-Modal; Dialogbreite über `MatDialogConfig` statt fester `950px`. | Specs 3.3, 2.3 Nr. 6 |
| RK-D24 | S | Druck/Bericht: Hinweis auf serverseitige Berichtserstellung; falls der Server ein Dokument liefert, Anzeige/Download wie im Archiv (Modul 07). | D-1, RK-F12 |

**Framework-Bausteine:** `@csb/ui/forms` (`csb-form`, `csb-select`, `csb-autocomplete`, `csb-number-field`, `csb-textarea`, `csb-date-field`), `@csb/ui/files` (`csb-file-field`, `FileService`), `@csb/ui/data` (`csb-responsive-table`), `@csb/ui/navigation` (`csb-stepper`), `@csb/ui/overlay` (`ConfirmDialogService`), `@csb/core` (`featureFlagGuard`, `unsavedChangesGuard`), `@csb/notifications`, `@csb/print`. Gilt nur bei Aufnahme des Moduls. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|---------------------|----------------------|-----------------------|
| Reklamationsliste | Tabelle mit Kopfzeile je Reklamation und allen Spalten | Tabelle; „Ergebnis“ ggf. umbrechend | Karte je Reklamation, Positionen als Liste mit Status-Chip |
| Button „Erfassen“ | Primär-Button oberhalb der Liste | wie Desktop | `mat-fab` (extended) unten rechts unter Beachtung der Safe-Area (RS-8) |
| Kopf „Neue Reklamation“ | Kunde/Anschrift und Erfasser nebeneinander | zweispaltig | einspaltig |
| Lieferungssuche | `MatDialog` ca. 900 px breit | `MatDialog` 90 vw | Vollbild-Dialog (RS-5) |
| Lieferungen/Lose | Tabelle mit Detailzeile | Tabelle mit Detailzeile, Belegspalte ausblendbar | Expansion-Panels je Lieferung, Lose als Liste mit „Auswählen“-Button (≥ 44 × 44 px, RS-3) |
| Positionserfassung | Formular zweispaltig (Label/Feld) | zweispaltig | einspaltig, Zahlenfelder mit `inputmode="numeric"` |
| QM-Prüfpunkte | Label links, Auswahl rechts | wie Desktop | Label über Auswahl |
| Entwurfspositionen | Tabelle | Tabelle | Karten |
| Aktionen Speichern/Abbrechen/Beenden | rechts im Footer | rechts im Footer | fixierte Aktionsleiste unten |

Hinweis: Breakpoints gemäß Modulvorlage; [Specs.md](../Specs.md) 5.1 nennt Desktop ab 960 px – abzustimmen.

## 9. Abnahmekriterien

1. Bei `showClaims = false` sind Menüeintrag, Kachel **und** Routen `/claims/**` nicht erreichbar; bei `true` erreichbar.
2. Die Liste ruft `GET claimsmanagement/getclaims/{addressKey}` auf und zeigt Kopf und Positionen; Status 1/2 → „Offen“, 3/4 → „Abgeschlossen“.
3. „Hinzufügen“ ist gesperrt, solange „Erfasser“ leer ist.
4. Suche nach Artikelnummer bzw. Los ruft den jeweiligen Endpunkt mit URL-kodiertem Suchbegriff auf; ein Fehler beendet die Ladeanzeige und zeigt eine Meldung.
5. Für den gewählten Artikel werden die QM-Prüfpunkte mit `qmSettings.costCenter` geladen; Speichern ist erst möglich, wenn alle Prüfpunkte bewertet sind.
6. Eine Menge > Liefermenge oder < 1 verhindert das Speichern mit Hinweis „Max. Menge = …“ (übersetzt).
7. Eine zweite Position mit gleicher Artikel- und Belegnummer wird abgewiesen („Artikel existiert bereits in der Liste“); die bestehende Liste bleibt unverändert.
8. Mehrfaches Öffnen und Abbrechen des Dialogs verändert bereits übernommene Positionen nicht.
9. „Beenden“ sendet `POST claimsmanagement/print` mit allen Positionen, `AddressId`, `comKey`, `costCenter`; bei Erfolg Rückkehr zur Liste, bei Fehler Meldung und Entwurf bleibt erhalten und geschützt.
10. Verlassen der Erfassung mit nicht abgeschlossenen Positionen zeigt einen Material-Bestätigungsdialog; Neuladen zeigt eine Browser-Warnung.
11. Alle Dialoge sind auf 360 px Breite als Vollbild bedienbar, ohne horizontales Seiten-Scrollen.
12. Im Service-Worker-Cache befinden sich keine Antworten von `claimsmanagement/*` oder `salesorders/*`.

## 10. Auffälligkeiten im Altcode

1. **Routen faktisch aktiv** trotz auskommentierter Lazy-Route ([app-routing.module.ts](../../app/app-routing.module.ts#L21), [app.module.ts](../../app/app.module.ts#L51)); Flag `showClaims` schützt nur Menü/Kachel, nicht die Route.
2. **Vorzeitiges Anhängen der Position im Getter** `item` mit Seiteneffekten (Push, Emitter, jQuery) während der Change Detection ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L57-L110)) und **`pop()` beim Abbrechen** über nie beendete `closeModal`-Subscriptions ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L45-L49)) – Risiko des Verlusts übernommener Positionen.
3. **Mengenvalidierung wirkungslos:** `isInvalid()` prüft nur QM-Bewertungen ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L118-L129)).
4. **QM-Stichprobe nur für den ersten Treffer** geladen ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L95-L97)) bzw. für Artikel `0` ([claimsmanager.component.ts](../../app/claims/claimsmanager/claimsmanager.component.ts#L19)); bei Auswahl eines anderen Artikels werden ggf. falsche Prüfpunkte angezeigt (Annahme: Prüfplan ist artikelabhängig).
5. **`isPrinted` vor Erfolg gesetzt** ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L121)) – nach Fehlschlag kein Verlassen-Schutz mehr.
6. **Index-Mismatch** zwischen gefilterter Anzeige und ungefilterter Datenliste in der Lieferungssuche ([claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L62), [claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L132-L135)).
7. **`ngOnInit()` manuell erneut aufgerufen** ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L133), [#L138](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L138)) – erzeugt bei jeder Auswahl neue, nie beendete Subscriptions; ebenso die Konstruktor-Subscriptions in [newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L62-L96).
8. **Spinner hängt** bei Suchfehler, da `handleError` `isLoading` nicht zurücksetzt ([lastorder.service.ts](../../app/claims/shared/lastorder.service.ts#L40-L58)).
9. **Unkodierte Pfadparameter** (Suchbegriff) ([lastorder.service.ts](../../app/claims/shared/lastorder.service.ts#L24-L30)); Sonderzeichen wie `/`, `#`, `?` brechen die URL.
10. **Toter/unfertiger Code:** `ClaimQMEntryComponent` (Stub mit nicht existierenden Bindungen), `ClaimsItemEntryViewModel` (leer), `ReturnsService` komplett, `postItem`, `getContacts`, `deleteItem` ohne UI, `RELOADCLAIM` ohne Empfänger, `LastOrder`-Modell, auskommentierte Felder Retourgrund/QM-Status/Löschen/Kontakt, Option „Suchbegriff“; ungenutzte Module `NgxMyDatePickerModule`, `AccordionModule`, `CustomFormsModule` ([claims.module.ts](../../app/claims/claims.module.ts#L31-L33)); Import `add` aus `ngx-bootstrap/chronos` ([claimsorderlist.component.ts](../../app/claims/claimsorderlist/claimsorderlist.component.ts#L14)).
11. **Doppelter Feldname** `frm-lot` für MHD und Losnummer im selben Formular ([claimitementry.component.html](../../app/claims/claimitementry/claimitementry.component.html#L68), [#L75](../../app/claims/claimitementry/claimitementry.component.html#L75)) – Annahme: kann zu Fehlanzeige führen.
12. **jQuery-Modal** (`jQuery('#modalDialog').modal('toggle')`) und feste Dialogbreite 950 px ([newclaim.component.ts](../../app/claims/newclaim/newclaim.component.ts#L151-L153), [newclaim.component.scss](../../app/claims/newclaim/newclaim.component.scss#L10-L12)); `window.alert` im Guard ([claim.guard.ts](../../app/claims/shared/claim.guard.ts#L9)); `console.log` der QM-Daten ([claimitementry.component.ts](../../app/claims/claimitementry/claimitementry.component.ts#L89)).
13. **Fest codierte deutsche Texte** und Tippfehler („Kein Daten gefunden“, [claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L11)); Vorlage nutzt nicht definierte Variablen `shortDate`, `selectedOption`, `query` ([claimslist.component.html](../../app/claims/claimslist/claimslist.component.html#L30), [claimsorderlist.component.html](../../app/claims/claimsorderlist/claimsorderlist.component.html#L23), [newclaim.component.html](../../app/claims/newclaim/newclaim.component.html#L87)).
14. **Nicht exportierte globale Enums** (`ClaimStatus`, `QMArea`, `QMCheckpointType`, `QMRatingColorCode`) ([claimStatus.enum.ts](../../app/claims/shared/claimStatus.enum.ts#L1)).
15. **`DELETE` mit Body** ([claims.service.ts](../../app/claims/shared/claims.service.ts#L149)) – in Angular `HttpClient` über `delete(url, { body })` möglich; Proxys/Firewalls können Bodies bei DELETE verwerfen (Hinweis).

## 11. Offene Fragen

1. **Scope-Entscheidung (Specs 10, Frage 1):** Soll das Modul übernommen werden?
   **Bewertung des Implementierungsstands: teilweise (Kernablauf vorhanden, fehleranfällig; Randfunktionen unfertig).**
   - *Vollständig/benutzbar:* Liste (RK-F02), Neuanlage mit Erfasser (RK-F04), Lieferungssuche nach Artikel/Los (RK-F05/F06), Positionserfassung mit QM-Bewertung (RK-F08/F09), Abschluss per `print` (RK-F12), Verlassen-Schutz (RK-F13).
   - *Teilweise/fehlerhaft:* Mengenvalidierung, QM-Daten nur für ersten Treffer, Positionsverlust beim Abbrechen, Index-Fehler beim Filtern, hängender Spinner (Abschnitt 10).
   - *Unfertig/tot:* Löschen ohne UI (obwohl in B-2 gefordert), Positionen bearbeiten/entfernen, Retourgrund, Ansprechpartner, Suche per Suchbegriff, separate QM-Komponente, `createclaim`, `ReturnsService`, Messwert-Prüfpunkte.
   - Annahme zum Aufwand: mittel (10 genutzte bzw. 14 bekannte Endpunkte, mehrstufiger Dialog, QM-Logik). Die Neuentwicklung sollte den Ablauf fachlich neu bestätigen statt 1:1 zu portieren.
2. Wird das Modul produktiv genutzt (`showClaims` bei welchen Kunden `true`)? Ist es zur Laufzeit erreichbar (siehe Statushinweis)?
3. Legt `POST claimsmanagement/print` die Reklamation an, oder muss vorher `createclaim` aufgerufen werden? Liefert `print` ein Dokument zurück, das angezeigt werden soll?
4. Ist der QM-Prüfplan artikelabhängig (dann je gewähltem Artikel laden, RK-D11) oder je Kostenstelle gleich (dann reicht `itemId = 0`)? Welche Bedeutung hat `qmSettings.testInstructions`?
5. Sollen Mess-Prüfpunkte (`checkpointType = Measurement`, Min/Max, Einheit, Anzahl Messungen) unterstützt werden?
6. Soll Löschen angeboten werden, und in welchen Status (nur `Open`)? Prüft das Backend den Status?
7. Werden Retourgrund (`returnReason`, Retourgründe-Endpunkt unbekannt) und Ansprechpartner (`contactId`) benötigt?
8. Was bedeuten „BE“ und „PE“ fachlich (Bestell-/Basis- oder Preiseinheit), und welche Menge ist führend?
9. Soll der Status je Kopf, je Position oder beides angezeigt werden? Werden detaillierte Statustexte (QM erfasst, Gutschrift) gewünscht?
10. Soll ein Entwurf lokal zwischengespeichert werden (Konflikt mit PWA-9 – Annahme: nein)?
