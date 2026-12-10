# Modul Katalog (K)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.3 / 12.3.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Der Katalog ist der Einstieg in die Bestellerfassung. Der Benutzer wählt für die aktuelle Kundenadresse einen Bestellkatalog bzw. einen Sonderverkaufs-Katalog (Kataloge mit Kostenstelle, im Code „Überhänge“) und darin eine Warengruppe. Danach öffnet sich die Ordermatrix ([04-ordermatrix.md](./04-ordermatrix.md)). Zusätzlich bietet das Modul:

- eine Artikelsuche über alle Kataloge mit Direktsprung in die Matrix,
- eine Schnellbestellung direkt aus der Trefferliste (Flag `fastSearchIsActive`),
- die Breadcrumb-Navigation,
- die Ermittlung der „nächsten Gruppe“ für „Speichern und nächste Gruppe“,
- die Filter „Eigene Gruppen“ und „Alle Gruppen“ auf Basis der Artikel-Sichtbarkeit.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [catalogs.service.ts](../../app/ordermatrix/shared/catalogs.service.ts#L22) | Service (Modul-Provider) | Zentraler Zustand: Kataloglisten, aktueller Katalog/aktuelle Gruppe getrennt für Bestellkataloge und Kostenstellen-Kataloge, Breadcrumb, nächste Gruppe, Suche, Sichtbarkeit ([L22–L74](../../app/ordermatrix/shared/catalogs.service.ts#L22)) |
| [catalogs.component.ts](../../app/ordermatrix/catalogs/catalogs.component.ts#L21) / [.html](../../app/ordermatrix/catalogs/catalogs.component.html#L1) | Component | Katalog- und Gruppenliste, Filter „Alle/Eigene Gruppen“, Zurück-Navigation, Bestellschluss-Countdown |
| [catalogswithitems.component.ts](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L14) | Component (Inline-Template) | Trefferliste der Artikelsuche (Route `searchresult`), optional mit Schnellbestell-Matrix |
| [catalog-breadcrumb.component.ts](../../app/ordermatrix/catalog-breadcrumb/catalog-breadcrumb.component.ts#L15) / [.html](../../app/ordermatrix/catalog-breadcrumb/catalog-breadcrumb.component.html#L1) | Component | Breadcrumb „Katalog > Katalogname > Gruppe“ |
| [itemsearch.component.ts](../../app/ordermatrix/itemsearch/itemsearch.component.ts#L10) | Component (Inline-Template) | Suchformular „Suche nach Artikelnummer oder Bezeichnung“ |
| [search-matrix.component.ts](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L11) / [.html](../../app/ordermatrix/itemsearch/search-matrix.component.html#L1) | Component | Mini-Matrix für einen Artikel in der Trefferliste (Schnellbestellung). Stil als **SCSS** ([L14](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L14)) |
| [combobox-controller.component.ts](../../app/ordermatrix/combobox-controller/combobox-controller.component.ts#L9) | Component | Mengen-Auswahlbox 1–9/„+10“. Nur noch in auskommentiertem Template-Code referenziert ([divsmatrix.html L319](../../app/ordermatrix/matrix/divsmatrix.html#L319)), also **toter Code** |
| [catalog.model.ts](../../app/ordermatrix/shared/catalog.model.ts#L3) | Model | Katalog mit `rootNode` |
| [cataloggroup.model.ts](../../app/ordermatrix/shared/cataloggroup.model.ts#L4) | Model | Gruppenknoten (Baum) mit berechnetem `isGroupActive` |
| [catalogitem.model.ts](../../app/ordermatrix/shared/catalogitem.model.ts#L1) | Model | Artikelzuordnung inkl. Sichtbarkeit `isActive` |
| [catalogsItem.model.ts](../../app/ordermatrix/shared/catalogsItem.model.ts#L4) | Model | Payload für das Ereignis `VISIBILITY_CHANGE` |
| [catalogsearchresult.model.ts](../../app/ordermatrix/shared/catalogsearchresult.model.ts#L1) | Model | Suchergebnis je Gruppe mit Artikeln |
| [node.model.ts](../../app/ordermatrix/shared/node.model.ts#L1) | Model | Generischer Baumknoten |
| [breadcrumb.model.ts](../../app/ordermatrix/shared/breadcrumb.model.ts#L4) | Model | Breadcrumb-Eintrag |
| [visibility.model.ts](../../app/ordermatrix/shared/visibility.model.ts#L1) | Model | Body für `setvisibility` |
| [cataloggroupisactive.filter.ts](../../app/ordermatrix/cataloggroupisactive.filter.ts#L9) | Pipe `catalogGroupIsActiveFilter` | Blendet Gruppen ohne aktive Artikel aus |
| [groupisactive.filter.ts](../../app/ordermatrix/groupisactive.filter.ts#L8) | Pipe `groupIsActiveFilter` | Matrix: blendet Matrixgruppen ohne aktive Artikel aus |
| [itemisactive.filter.ts](../../app/ordermatrix/itemisactive.filter.ts#L8) | Pipe `itemIsActiveFilter` | Matrix: blendet inaktive Artikel aus |
| [search.pipe.ts](../../app/shared/search.pipe.ts#L17) | Pipe `search` (shared) | Textfilter für Listen und Matrix |
| [minorderdate.pipe.ts](../../app/shared/minorderdate.pipe.ts#L9) | Pipe `minorderdate` (shared) | Countdown bis Bestellschluss |

### 2.2 Routen und Guards

Die Routen sind Kinder von `ordermatrix` ([ordermatrix-routing.module.ts L15–L28](../../app/ordermatrix/ordermatrix-routing.module.ts#L15)).

| Route | Komponente | Guards | Bedeutung |
|-------|-----------|--------|-----------|
| `ordermatrix/ordermatrix-view/1` | `OrderMatrixViewComponent` (enthält `catalogs` und `matrix`) | `AuthGuard`, `MaintenanceGuard`, CanDeactivate `MatrixCanDeactivateGuard` ([L20](../../app/ordermatrix/ordermatrix-routing.module.ts#L20)) | Bestellkataloge (`isOrderCatalog = true`, [ordermatrix-view.component.ts L66–L67](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L66)) |
| `ordermatrix/ordermatrix-view/2` | dito | dito | Sonderverkauf = Kataloge mit Kostenstelle (`isOrderCatalog = false`, [L80–L82](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L80)). Der Menüpunkt heißt „Sonderverkauf“ und erscheint nur bei `showOverHangingRock` ([header.component.html L34–L39](../../app/header/header.component.html#L34)) |
| Matrix-Parameter `;catalogId=…;catalogGroupId=…;date=…` | dito | dito | Deep-Link direkt in eine Gruppe ([L59–L62](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L59)) |
| `ordermatrix/catalogs` | `CatalogsComponent` standalone | `AuthGuard`, `MaintenanceGuard` ([L22](../../app/ordermatrix/ordermatrix-routing.module.ts#L22)) | Annahme: In der Anwendung nicht verlinkt. Die Komponente erhält dort kein `@Input catalogs`. |
| `ordermatrix/searchresult` | `CatalogsWithItemsComponent` | `AuthGuard`, `MaintenanceGuard` ([L23](../../app/ordermatrix/ordermatrix-routing.module.ts#L23)) | Trefferliste der Suche |

Sichtbarkeit von Katalog und Matrix in der View: Der Katalog wird ausgeblendet, sobald eine Gruppe mit `nodeId != 0` und ein Katalog mit `actCatalogId != 0` gewählt sind. Dann wird die Matrix angezeigt. Siehe [ordermatrix-view.component.html L1–L8](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.html#L1).

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `showOverHangingRock` | boolean | Menüpunkt „Sonderverkauf“ (`ordermatrix-view/2`) ein/aus ([settings.model.ts L14](../../app/core/settings/settings.model.ts#L14), [header.component.html L35](../../app/header/header.component.html#L35)) |
| `showMinOrderDate` | boolean | Zeigt „Ihre Bestellung endet in“ und einen Countdown bis `minOrderDateTime` je Katalog/Gruppe ([catalogs.component.html L34–L48](../../app/ordermatrix/catalogs/catalogs.component.html#L34), [L82–L86](../../app/ordermatrix/catalogs/catalogs.component.html#L82)) |
| `fastSearchIsActive` | boolean | In der Trefferliste klappt je Artikel eine Schnellbestell-Matrix auf ([catalogswithitems.component.ts L37–L68](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L37)). **Hinweis:** Das ist **keine** Live-Suche wie in Specs 12.3 beschrieben (siehe Abschnitt 11). |
| `showItemHostNo` | boolean | Host-Artikelnummer in der Schnellbestell-Matrix ([search-matrix.component.html L34](../../app/ordermatrix/itemsearch/search-matrix.component.html#L34)) |
| `hideBreadCrumbsInMatrix` | boolean | Blendet die Breadcrumb in der Matrix aus ([divsmatrix.html L5–L8](../../app/ordermatrix/matrix/divsmatrix.html#L5)) |
| `showPromotionItems` | boolean | Menüpunkt „Werbeartikel“ (Aktionsmodus, kein Katalog), siehe [04-ordermatrix.md](./04-ordermatrix.md) |

Alle Keys müssen mit Name, Typ und Bedeutung erhalten bleiben (Specs 3.2).

## 3. Funktionen

### K-F01 Bestellkataloge laden
- **Auslöser:** Aufruf von `ordermatrix/ordermatrix-view/1` (Menü „Bestellkataloge“, [header.component.html L28–L33](../../app/header/header.component.html#L28)) oder Adresswechsel. Hinweis: `userAddressSubject` ist ein `ReplaySubject(1)` ([address.service.ts L14](../../app/address/services/address.service.ts#L14)).
- **Ablauf:**
  1. `isOrderCatalog = true` ([ordermatrix-view.component.ts L67](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L67)).
  2. Ist der Cache `orderCatalogs` leer, wird mit der aktuellen Adresse `loadCatalogs(addressKey)` aufgerufen ([L69–L75](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L69)). Sonst wird der Cache verwendet ([L76–L78](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L76)).
  3. Der Service setzt `isLoading`, mappt jedes Element auf `new Catalog(...)` und damit rekursiv auf `CatalogGroup`/`CatalogItem` ([catalogs.service.ts L113–L132](../../app/ordermatrix/shared/catalogs.service.ts#L113), [catalog.model.ts L9–L14](../../app/ordermatrix/shared/catalog.model.ts#L9)).
  4. Danach folgt `setCatalogGroupById(catalogId, catalogGroupId, catalogs)` (K-F06).
- **API:** `GET catalogs/getcatalogs/{addressId}`.
- **Geschäftsregeln:** `minOrderDateTime` wird per `new Date(...)` umgewandelt ([cataloggroup.model.ts L33](../../app/ordermatrix/shared/cataloggroup.model.ts#L33)). Ein Datum mit Jahr ≤ 1900 gilt als „nicht gesetzt“ ([catalogs.component.html L84](../../app/ordermatrix/catalogs/catalogs.component.html#L84)).
- **Fehlerfälle:** `isLoading = false`, der Fehler wird weitergereicht ([L128–L131](../../app/ordermatrix/shared/catalogs.service.ts#L128)). Es gibt keine eigene Meldung im Modul. Eine leere Liste zeigt den hart codierten Text „Kein Katalog gefunden“ ([catalogs.component.html L155–L158](../../app/ordermatrix/catalogs/catalogs.component.html#L155)).
- **Beleg:** siehe oben.

### K-F02 Sonderverkaufs-Kataloge (mit Kostenstelle) laden
- **Auslöser:** `ordermatrix/ordermatrix-view/2` (Menü „Sonderverkauf“).
- **Ablauf:** wie K-F01, jedoch `isOrderCatalog = false` und `getAllGatalogsWithCostCenter` ([ordermatrix-view.component.ts L80–L93](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L80), [catalogs.service.ts L184–L201](../../app/ordermatrix/shared/catalogs.service.ts#L184)).
- **API:** `GET catalogs/getallcatalogswithcostcenter/{addressId}`.
- **Geschäftsregeln:** Der Service hält für beide Katalogarten **getrennte** Zustände (`actCatalogId`/`actCatalogWithCostCentergId`, `currentCatalogGroup`/`currentCatalogGroupwithCostCenter` usw., [L34–L63](../../app/ordermatrix/shared/catalogs.service.ts#L34)). Jede Methode verzweigt über `isOrderCatalog`. `Catalog.costCenter` wird übernommen ([catalog.model.ts L11](../../app/ordermatrix/shared/catalog.model.ts#L11)), aber im Modul nicht angezeigt.
- **Fehlerfälle:** wie K-F01.

### K-F03 Katalog- und Gruppennavigation
- **Auslöser:** Klick auf einen Katalog, eine Gruppe oder den Zurück-Pfeil.
- **Ablauf:**
  1. **Keine Gruppe aktiv:** Liste aller Kataloge mit `rootNode.description1/2` ([catalogs.component.html L69–L89](../../app/ordermatrix/catalogs/catalogs.component.html#L69)). Ein Klick ruft `setCurrentCatalog(catalog)` auf ([catalogs.component.ts L93–L95](../../app/ordermatrix/catalogs/catalogs.component.ts#L93)).
  2. `setCurrentCatalog` setzt den aktuellen Katalog, sendet `currentCatalogSub`/`actCatalogSub` und setzt die Wurzel als aktuelle Gruppe ([catalogs.service.ts L445–L461](../../app/ordermatrix/shared/catalogs.service.ts#L445)).
  3. **Gruppe aktiv:** Überschrift mit Zurück-Pfeil und Name der Gruppe, darunter die Unterknoten `children` ([catalogs.component.html L33–L67](../../app/ordermatrix/catalogs/catalogs.component.html#L33)). Ein Klick auf eine Gruppe löscht zuerst den Matrix-Suchbegriff (`CATALOGSEARCH` = '') und ruft dann `setCurrentCatalogGroup` auf ([catalogs.component.ts L97–L100](../../app/ordermatrix/catalogs/catalogs.component.ts#L97)).
  4. `setCurrentCatalogGroup` setzt die Gruppe, sendet `currentCatalogGroupSub`/`actCatalogGroupSub`, sammelt alle Artikel der Unterknoten (`getItemHierarchy`) und ermittelt die nächste Gruppe (K-F07) ([catalogs.service.ts L463–L485](../../app/ordermatrix/shared/catalogs.service.ts#L463), [L390–L407](../../app/ordermatrix/shared/catalogs.service.ts#L390)).
  5. Hat die gewählte Gruppe eine `nodeId ≠ 0`, lädt der `OrdermatrixService` die Matrix ([ordermatrix.service.ts L69–L78](../../app/ordermatrix/shared/ordermatrix.service.ts#L69)) und die View schaltet auf die Matrix um. Annahme: `rootNode.nodeId` ist 0, daher öffnet erst die Wahl einer Gruppe der 1. Ebene die Matrix. Die Matrix zeigt dann alle Untergruppen als Gruppenblöcke.
  6. Hat der gewählte Katalog keine Untergruppen (`rootNode.children.length === 0`), wird die Matrix direkt geladen ([ordermatrix.service.ts L53–L66](../../app/ordermatrix/shared/ordermatrix.service.ts#L53)).
  7. **Zurück** (`navigateBack`): Die Elterngruppe wird zur aktuellen Gruppe. Gibt es keine Elterngruppe, werden die aktuelle Gruppe auf `undefined` und `actCatalogId` auf 0 gesetzt, also zurück zur Katalogliste ([catalogs.service.ts L409–L443](../../app/ordermatrix/shared/catalogs.service.ts#L409)).
- **API:** keine (rein clientseitig auf dem geladenen Baum).
- **Geschäftsregeln:** Die Suche nach Knoten erfolgt über `treeStructToArray` (Baum flach machen) und `findEntityByValue`. Der Vergleich ist stringbasiert und unabhängig von Groß-/Kleinschreibung ([L487–L526](../../app/ordermatrix/shared/catalogs.service.ts#L487)).
- **Fehlerfälle:** keine Behandlung.

### K-F04 Filter „Alle Gruppen“ / „Eigene Gruppen“
- **Auslöser:** Klick auf „Alle Gruppen“ oder „Eigene Gruppen“ ([catalogs.component.html L21–L28](../../app/ordermatrix/catalogs/catalogs.component.html#L21), i18n `AllGroups`/`OwnGroups`).
- **Ablauf:** Der Klick setzt `catalogsService.showAllGroups` ([catalogs.component.ts L57–L63](../../app/ordermatrix/catalogs/catalogs.component.ts#L57)). Die Gruppenliste wird mit `catalogGroupIsActiveFilter:showAllCatalogs` gefiltert ([catalogs.component.html L54](../../app/ordermatrix/catalogs/catalogs.component.html#L54)).
- **Geschäftsregeln:**
  - `CatalogGroup.isGroupActive` ist rekursiv. Eine Gruppe mit Kindern ist aktiv, wenn mindestens ein Kind aktiv ist. Eine Blattgruppe ist aktiv, wenn mindestens ein `CatalogItem.isActive` gilt. Sonst ist sie inaktiv ([cataloggroup.model.ts L11–L21](../../app/ordermatrix/shared/cataloggroup.model.ts#L11)).
  - Der Filter gibt bei `all = false` nur aktive Gruppen zurück ([cataloggroupisactive.filter.ts L10–L15](../../app/ordermatrix/cataloggroupisactive.filter.ts#L10)).
  - Die Katalogliste (oberste Ebene) wird **nicht** nach Aktivität gefiltert ([catalogs.component.html L76](../../app/ordermatrix/catalogs/catalogs.component.html#L76)).
  - `showAllGroups` wirkt auch auf die Gruppenauswahl der Matrix und auf die „nächste Gruppe“ ([catalogs.service.ts L228–L257](../../app/ordermatrix/shared/catalogs.service.ts#L228), [matrix.component.ts L251–L257](../../app/ordermatrix/matrix/matrix.component.ts#L251)).
  - Der Startwert ist `undefined`, also „Eigene Gruppen“. Der Wert wird nicht gespeichert ([catalogs.service.ts L74](../../app/ordermatrix/shared/catalogs.service.ts#L74)).
  - Die Matrix-Pipes `groupIsActiveFilter` und `itemIsActiveFilter` funktionieren analog auf Ebene von Matrixgruppen und Artikeln ([groupisactive.filter.ts L9–L14](../../app/ordermatrix/groupisactive.filter.ts#L9), [itemisactive.filter.ts L9–L14](../../app/ordermatrix/itemisactive.filter.ts#L9)), siehe M-F19.

### K-F05 Breadcrumb
- **Auslöser:** Jede Änderung der aktuellen Gruppen-ID (`actCatalogGroupSub`). Der Service baut die Breadcrumb im Konstruktor-Abonnement neu auf ([catalogs.service.ts L81–L93](../../app/ordermatrix/shared/catalogs.service.ts#L81)).
- **Ablauf:**
  1. `buildBreadcrumb` ist nur aktiv, wenn `actCatalogId > 0`. Es sucht rekursiv die aktive Gruppe (`breadcrumbBuilder`) und stellt dann den Katalog-Wurzelknoten und den festen Eintrag **„Katalog“** (ID 0/0, nicht übersetzt) voran ([L302–L320](../../app/ordermatrix/shared/catalogs.service.ts#L302), [L365–L383](../../app/ordermatrix/shared/catalogs.service.ts#L365)).
  2. Darstellung: Bootstrap-`ol.breadcrumb`. Der aktive Eintrag ist nicht klickbar ([catalog-breadcrumb.component.html L1–L6](../../app/ordermatrix/catalog-breadcrumb/catalog-breadcrumb.component.html#L1)).
  3. Ein Klick merkt sich den Eintrag und meldet `breadcrumbChanged`. Die Matrix prüft auf ungespeicherte Änderungen und fragt mit `UnsavedChanges` nach ([matrix.component.ts L224–L236](../../app/ordermatrix/matrix/matrix.component.ts#L224)). Danach sendet sie `catalogChanged(true)` und die Breadcrumb navigiert ([catalog-breadcrumb.component.ts L26–L43](../../app/ordermatrix/catalog-breadcrumb/catalog-breadcrumb.component.ts#L26)).
  4. `setCatalogGroup`: Weicht das Ziel vom aktuellen Zustand ab, wird es als Gruppe gesetzt. Ein Ziel mit IDs 0/0 setzt alles zurück auf die Katalogliste. Anschließend wird der Matrix-Suchbegriff gelöscht ([L45–L62](../../app/ordermatrix/catalog-breadcrumb/catalog-breadcrumb.component.ts#L45)).
- **Geschäftsregeln:** Die Breadcrumb ist nur in der Matrix eingebunden und nur, wenn `!commercialMode && !hideBreadCrumbsInMatrix` gilt ([divsmatrix.html L5–L8](../../app/ordermatrix/matrix/divsmatrix.html#L5)).
- **Fehlerfälle:** Fehlt der Katalog in `catalogs`, entsteht ein Laufzeitfehler (`actCat.rootNode`, [L306–L307](../../app/ordermatrix/shared/catalogs.service.ts#L306)).

### K-F06 Gruppe über Routenparameter setzen (Deep-Link)
- **Auslöser:** Route `ordermatrix-view/:param;catalogId=…;catalogGroupId=…`. Aufrufer sind die Suche (K-F08/K-F09) und der Warenkorb ([basket.component.ts L102](../../app/ordermatrix/basket/basket.component.ts#L102)).
- **Ablauf ([catalogs.service.ts L322–L363](../../app/ordermatrix/shared/catalogs.service.ts#L322)):**
  1. Sind beide IDs > 0, werden der Katalog und im flachen Baum die Gruppe gesucht.
  2. Hat die Gruppe eine `parentId > 0`, wird **die Elterngruppe** gewählt, sonst die Gruppe selbst.
  3. Aufruf von `setCurrentCatalog`, `setCurrentCatalogGroup(parent)` und `findNextCatalog`.
  4. Sonst, also bei fehlenden IDs, wird der Zustand der jeweiligen Katalogart auf 0/`null` zurückgesetzt.
- **Geschäftsregeln:** Annahme: Die Elterngruppe wird gewählt, weil die Matrix eine Gruppe der 1. Ebene mit allen Untergruppen zeigt. Ein Suchtreffer in einer Untergruppe öffnet daher die übergeordnete Matrix. Der Suchbegriff filtert dann auf den Artikel (K-F08).

### K-F07 Nächste Gruppe ermitteln
- **Auslöser:** Jede Gruppenwahl (`setCurrentCatalogGroup`, `setCatalogGroupById`, `nextCatalog`) und `setMatrix` in der Matrix ([matrix.component.ts L426–L428](../../app/ordermatrix/matrix/matrix.component.ts#L426)).
- **Ablauf ([catalogs.service.ts L208–L264](../../app/ordermatrix/shared/catalogs.service.ts#L208)):**
  1. Der aktuelle Katalog wird gesucht. Der Vergleich ist lose (`==`).
  2. Die Elterngruppe der aktuellen Gruppe wird ermittelt. Ihre Kinder werden als `groupsInCatalog` gesendet und füllen die Gruppenauswahl der Matrix.
  3. Der Index der aktuellen Gruppe wird ermittelt: bei `showAllGroups` in allen Kindern, sonst nur in den aktiven Kindern.
  4. Die nächste Gruppe ist `index + 1`. Am Ende wird **zyklisch** auf die erste Gruppe gesprungen. Wird die aktuelle Gruppe nicht gefunden (Index −1), ist es ebenfalls die erste Gruppe.
  5. `nextCatalogGroup` wird gesendet. Die Matrix setzt diesen Wert als Vorauswahl im Gruppen-Dropdown ([matrix.component.ts L247–L249](../../app/ordermatrix/matrix/matrix.component.ts#L247)).
- **Geschäftsregeln:** `nextCatalog(group)` setzt die Gruppe und berechnet die nächste Gruppe neu ([L203–L206](../../app/ordermatrix/shared/catalogs.service.ts#L203)). Es wird von „Speichern und nächste Gruppe“ verwendet (M-F10).

### K-F08 Artikelsuche
- **Auslöser:** Absenden des Formulars „Suche nach Artikelnummer oder Bezeichnung“ oberhalb der Katalogliste ([catalogs.component.html L7–L9](../../app/ordermatrix/catalogs/catalogs.component.html#L7), [itemsearch.component.ts L12–L35](../../app/ordermatrix/itemsearch/itemsearch.component.ts#L12)).
- **Ablauf ([itemsearch.component.ts L59–L109](../../app/ordermatrix/itemsearch/itemsearch.component.ts#L59)):**
  1. Nur wenn der Suchbegriff ≠ '' ist. Es gibt keine Mindestlänge.
  2. `searchItemInCatalogs(addressKey, term)` wird aufgerufen. Während der Suche sind Eingabefeld und Button gesperrt und zeigen einen Spinner ([L23–L29](../../app/ordermatrix/itemsearch/itemsearch.component.ts#L23)).
  3. **Genau ein Treffer** (eine Gruppe mit genau einem Artikel): Ist der Katalog in den Bestellkatalogen enthalten, gilt `param = 1`, sonst `param = 2`. Fehlen die Bestellkataloge im Cache, werden sie vorher geladen. Danach folgen zwei Navigationen: erst nach `/ordermatrix/ordermatrix-view/` mit `replaceUrl`, dann zu `ordermatrix-view/{param};catalogId;catalogGroupId`. Anschließend wird `CATALOGSEARCH` mit dem **Suchbegriff** gesendet, der die Matrix filtert.
  4. **Sonst** wird nach `/ordermatrix/searchresult` navigiert (K-F09).
  5. Das Suchfeld wird geleert.
- **API:** `GET catalogs/getcatalogsbysearchterm/{addressId}/{searchTerm}` ([catalogs.service.ts L134–L146](../../app/ordermatrix/shared/catalogs.service.ts#L134)). Der Begriff wird **nicht URL-kodiert**.
- **Geschäftsregeln:** Das Ergebnis wird im Service als `searchResult` gespeichert ([L139](../../app/ordermatrix/shared/catalogs.service.ts#L139)) und von der Trefferliste gelesen.
- **Fehlerfälle:** Nur `isSearching = false` ([L142–L145](../../app/ordermatrix/shared/catalogs.service.ts#L142)). Es gibt keine Meldung.

### K-F09 Trefferliste
- **Auslöser:** Route `ordermatrix/searchresult`.
- **Ablauf ([catalogswithitems.component.ts L17–L76](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L17), [L99–L131](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L99)):**
  1. Ist `catalogService.searchResult` leer, wird zurück nach `/ordermatrix/` navigiert. Das passiert z. B. bei einem Reload.
  2. Die Liste ist gruppiert: Gruppenbezeichnung 1/2 und darunter je Artikel „`itemId` - `itemDesc`“. Der Klick auf die Gruppe ist auskommentiert ([L26–L27](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L26)).
  3. Ein Klick auf einen Artikel ruft `sendSearchResult(itemId, catalogId, groupId)` auf. Die Kataloge werden **immer neu geladen**, `param` wird wie in K-F08 bestimmt, dann wird zur Matrix navigiert und `CATALOGSEARCH` mit der **Artikelnummer** gesendet.
  4. `ngOnDestroy` leert `searchResult` ([L169–L177](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L169)).

### K-F10 Schnellbestellung aus der Trefferliste (`fastSearchIsActive`)
- **Auslöser:** Klick auf den Auf-/Zuklapp-Pfeil neben einem Artikel. Der Pfeil gibt es nur bei `fastSearchIsActive` ([catalogswithitems.component.ts L37–L49](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L37)).
- **Ablauf:**
  1. `resetAriaExpanded` klappt alle anderen Panels per DOM-Manipulation zu (Bootstrap-Collapse). Beim Öffnen wird `loadHead` aufgerufen ([L145–L162](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L145)).
  2. `loadHead` → `ordermatrixService.loadMatrix(false, catalogId, groupId, false, itemId)` lädt die Matrix für **einen Artikel** ([L133–L143](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L133), [ordermatrix.service.ts L156–L168](../../app/ordermatrix/shared/ordermatrix.service.ts#L156)).
  3. Die Mini-Matrix wird nur angezeigt, wenn die erste Gruppe bzw. der erste Artikel der Antwort zum Treffer passt ([catalogswithitems.component.ts L58–L65](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L58)).
  4. Die Mini-Matrix zeigt Kopfzeilen mit Tagesnamen („So.“…„Sa.“ hart codiert, [search-matrix.component.ts L71–L82](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L71)). Je Tag gilt: Ist die Zelle laut `itemSettings` nicht editierbar, werden die bestellten Mengen `orderItems` (Menge und „(Menge anderer Gruppen)“) angezeigt. Ist sie editierbar, gibt es ein Eingabefeld (Querformat) oder im Hochformat eine Auswahl 0–9/„+10“, die bei Werten > 9 in ein Textfeld wechselt ([search-matrix.component.html L38–L90](../../app/ordermatrix/itemsearch/search-matrix.component.html#L38)).
  5. **Speichern** ([search-matrix.component.ts L92–L136](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L92)): Für jede geänderte Angebotszelle (`offerItems[].hasChanged`) wird ein `OrderItem` gebildet (Datum wie in M-F11). **Nur Mengen > 0** werden übernommen ([L120](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L120)). Ohne Positionen erscheint die Fehlermeldung „Keine Mengen erfasst!“ ([L134](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L134)). Sonst folgt `saveMatrix`. Der Zustand wird per `saveOnChanged` an die Liste gemeldet und dort als „Änderungen werden gespeichert“ angezeigt ([catalogswithitems.component.ts L53–L57](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L53)).
- **API:** `GET ordermatrix/getordermatrixforitem/{addr}/{catalogId}/{groupId}/{itemId}/{yyyy-MM-dd}/{days}`, `POST ordermatrix/save?addressId=` (Details in [04-ordermatrix.md](./04-ordermatrix.md)).
- **Fehlerfälle:** Die Toasts aus `saveMatrix` gelten wie in der Matrix (M-F13). Das Feld `alert` wird nie gesetzt ([L28](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L28)).

### K-F11 Sichtbarkeit von Artikeln und Gruppen setzen
- **Auslöser:** Bearbeitungsmodus (Zahnrad) der Matrix: Klick auf eine Artikelzeile oder eine Gruppenüberschrift, siehe M-F20.
- **Ablauf:**
  1. Artikel: `setVisibility(addressId, item)` sendet `{itemId, visible: item.isActive, addressId}` ([catalogs.service.ts L153–L163](../../app/ordermatrix/shared/catalogs.service.ts#L153)).
  2. Gruppe: `setGroupVisibility` sendet ein Array über alle Artikel der Gruppe ([L166–L182](../../app/ordermatrix/shared/catalogs.service.ts#L166)).
  3. Das Ereignis `VISIBILITY_CHANGE` aktualisiert `CatalogItem.isActive` im geladenen Katalogbaum ([L103–L105](../../app/ordermatrix/shared/catalogs.service.ts#L103), [L569–L582](../../app/ordermatrix/shared/catalogs.service.ts#L569)). Damit stimmen „Eigene Gruppen“ und `isGroupActive` ohne Neuladen.
- **API:** `PUT catalogs/setvisibility/` (Body `Visibility`), `PUT catalogs/setvisibilitygroup/` (Body `Visibility[]`).
- **Fehlerfälle:** „Fire and forget“. Fehler werden **verschluckt** (leere Handler, [L159–L162](../../app/ordermatrix/shared/catalogs.service.ts#L159)). Der Client-Zustand kann deshalb vom Server abweichen.

### K-F12 Bestellschluss-Countdown in der Katalogliste
- **Auslöser:** `showMinOrderDate = true`.
- **Ablauf:** Über der Liste steht „Ihre Bestellung endet in“ (hart codiert). Je Katalog/Gruppe läuft der Countdown `minOrderDateTime | minorderdate | async`, sofern das Jahr > 1900 ist ([catalogs.component.html L34–L48](../../app/ordermatrix/catalogs/catalogs.component.html#L34), [L60–L64](../../app/ordermatrix/catalogs/catalogs.component.html#L60)).
- **Geschäftsregeln ([minorderdate.pipe.ts L11–L55](../../app/shared/minorderdate.pipe.ts#L11)):** Aktualisierung jede Sekunde. Das Format ist „`d`Tag(e) `HH` Std `mm` Min“ bei ≥ 24 h, sonst „`HH` Std `mm` Min“. Nach Ablauf erscheint „00 Std 00 Min“. Die Texte sind deutsch und hart codiert.

### K-F13 Adresswechsel
- **Auslöser:** Ereignis `address` ([address.component.ts L82](../../app/address/components/address.component.ts#L82)).
- **Ablauf:** Die View leert die Caches `orderCatalogs` und `catalogsWithCostCenter` ([ordermatrix-view.component.ts L49–L57](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L49)). Das Neuladen erfolgt über das weiter bestehende Abonnement auf `userAddressSubject` ([L70–L75](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L70)).

### K-F14 Lade- und Leerzustände
- Laden: Spinner und `LoadingCatalogue` („Produktkataloge werden geladen!“) ([catalogs.component.html L150–L153](../../app/ordermatrix/catalogs/catalogs.component.html#L150), [de_DE.json L603](../../assets/i18n/de_DE.json#L603)).
- Leer: „Kein Katalog gefunden“ (nicht übersetzt, [L155–L158](../../app/ordermatrix/catalogs/catalogs.component.html#L155)).
- Suche läuft: Spinner im Button ([itemsearch.component.ts L28](../../app/ordermatrix/itemsearch/itemsearch.component.ts#L28)).

## 4. Datenmodelle

**Catalog** ([catalog.model.ts](../../app/ordermatrix/shared/catalog.model.ts#L3))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `catalogKey` | number | Katalog-ID |
| `costCenter` | number | Kostenstelle (Sonderverkauf) |
| `minOrderDateTime` | Date | Bestellschluss des Katalogs |
| `rootNode` | CatalogGroup | Wurzelknoten. `description1/2` ist der Katalogname. |

**CatalogGroup** extends `Node<number, CatalogGroup>` ([cataloggroup.model.ts](../../app/ordermatrix/shared/cataloggroup.model.ts#L4), [node.model.ts](../../app/ordermatrix/shared/node.model.ts#L1))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `nodeId` | number | Gruppen-ID. Annahme: 0 für die Wurzel. |
| `parentId` | number | Eltern-ID |
| `isExpanded` | boolean | Baumzustand (im Modul ungenutzt) |
| `children` | CatalogGroup[] | Untergruppen |
| `catalogKey` | number | Katalog-ID |
| `description1`, `description2` | string | Bezeichnung (zweizeilig) |
| `minOrderDateTime` | Date | Bestellschluss der Gruppe |
| `itemCollection` | CatalogItem[] | Artikel (nur Blattgruppen) |
| `isGroupActive` | boolean (Getter) | Rekursiv aktiv, siehe K-F04 |

**CatalogItem** ([catalogitem.model.ts](../../app/ordermatrix/shared/catalogitem.model.ts#L1)): `catalogKey`, `catalogGroupKey`, `itemKey` (Artikel-ID), `isActive` (eigene Sichtbarkeit).

**CatalogSearchResult / CatalogItemSearchResult** ([catalogsearchresult.model.ts](../../app/ordermatrix/shared/catalogsearchresult.model.ts#L1))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `catalogId`, `catalogGroupId` | number | Fundort |
| `catalogGroupDesc`, `catalogGroupDesc2` | string | Gruppenbezeichnung |
| `items[].itemId` | number | Artikelnummer |
| `items[].itemDesc` | string | Artikelbezeichnung |

**Breadcrumb** ([breadcrumb.model.ts](../../app/ordermatrix/shared/breadcrumb.model.ts#L4)): `catalogId`, `catalogGroupId`, `description`, `isActive`, `catalogGroup`.

**Visibility** ([visibility.model.ts](../../app/ordermatrix/shared/visibility.model.ts#L1)): `addressId`, `itemId`, `visible`.

**CatalogsItemModel** ([catalogsItem.model.ts](../../app/ordermatrix/shared/catalogsItem.model.ts#L4)): `item: MatrixItem`, `catalogs: Catalog[]` (Ereignis-Payload).

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET | `catalogs/getcatalogs/{addressId}` | Adresse | `Catalog[]` | K-F01 ([L116](../../app/ordermatrix/shared/catalogs.service.ts#L116)) |
| GET | `catalogs/getallcatalogswithcostcenter/{addressId}` | Adresse | `Catalog[]` | K-F02 ([L186](../../app/ordermatrix/shared/catalogs.service.ts#L186)) |
| GET | `catalogs/getcatalogsbysearchterm/{addressId}/{searchTerm}` | Adresse, Suchbegriff (Pfadsegment) | `CatalogSearchResult[]` | K-F08 ([L137](../../app/ordermatrix/shared/catalogs.service.ts#L137)) |
| PUT | `catalogs/setvisibility/` | Body `Visibility` | ignoriert | K-F11 ([L159](../../app/ordermatrix/shared/catalogs.service.ts#L159)) |
| PUT | `catalogs/setvisibilitygroup/` | Body `Visibility[]` | ignoriert | K-F11 ([L178](../../app/ordermatrix/shared/catalogs.service.ts#L178)) |
| GET | `ordermatrix/getordermatrixforitem/{addr}/{cat}/{grp}/{itemId}/{yyyy-MM-dd}/{days}` | siehe M | `MatrixHead` | K-F10 ([ordermatrix.service.ts L168](../../app/ordermatrix/shared/ordermatrix.service.ts#L168)) |
| POST | `ordermatrix/save?addressId=` | Body `OrderItem[]` | `ImportResult` | K-F10 ([search-matrix.component.ts L128](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L128)) |

## 6. Zustände und Fehlerbehandlung

| Zustand | Ist | Soll |
|---------|-----|------|
| Laden Katalog | Spinner und Text ([L150](../../app/ordermatrix/catalogs/catalogs.component.html#L150)) | `MatProgressBar` bzw. Skeleton-Liste |
| Leer | „Kein Katalog gefunden“ (nicht übersetzt) | i18n-Text und Hinweis auf die gewählte Adresse |
| Fehler Laden/Suche | keine Meldung | `MatSnackBar` mit i18n-Text und Wiederholen-Aktion. Eine vorhandene Liste bleibt sichtbar (Specs 12.3). |
| Fehler Sichtbarkeit | verschluckt | Optimistisches Update mit Rollback und Snackbar bei Fehler |
| Suche ohne Treffer | Navigation auf leere Trefferliste, dann sofortiger Rücksprung (K-F09) | Hinweis „Keine Treffer“ in der Suchansicht |
| Offline (PWA) | – | Offline-Hinweis gemäß PWA-10. Katalogdaten werden **nicht** im Service Worker gecacht (PWA-9). |

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| K-D01 | M | Katalogliste und Gruppennavigation als Standalone-Komponenten (`CatalogListComponent`, `CatalogGroupListComponent`). Zustand in einem `CatalogStore` (Signals: `catalogs`, `currentCatalog`, `currentGroup`, `showAllGroups`, `catalogKind: 'order' \| 'costCenter'`). Kein doppelter Satz an Feldern je Katalogart. | K-1, K-F01–K-F03 |
| K-D02 | M | Liste mit `mat-nav-list`/`mat-list-item` (zweizeilig `description1/2`), Zurück über `mat-icon-button` mit `arrow_back` und Gruppenname als Titel. | K-1, K-F03 |
| K-D03 | M | Routen: `ordermatrix/catalogs/order` und `ordermatrix/catalogs/cost-center` (Alias auf die alten Pfade `ordermatrix-view/1` und `/2` für Deep-Links). Katalog und Gruppe als Pfad- oder Query-Parameter (`catalogId`, `catalogGroupId`, `date`), damit Reload und Deep-Link funktionieren (Specs 12.2 Akzeptanz). | K-F06, N |
| K-D04 | M | Filter „Eigene Gruppen“/„Alle Gruppen“ als `mat-button-toggle-group`. Logik `isGroupActive` als reine, getestete Funktion (rekursiv wie [cataloggroup.model.ts L11–L21](../../app/ordermatrix/shared/cataloggroup.model.ts#L11)). Die Auswahl wird pro Benutzer im Storage gespeichert (S, neu). | K-3, K-F04 |
| K-D05 | M | Breadcrumb als eigene Komponente (Material hat keine Breadcrumb, daher semantisches `<nav aria-label="Breadcrumb"><ol>` mit CSS). Der erste Eintrag ist übersetzt (`Catalog`). Die Pfadermittlung sucht **rekursiv mit der Ziel-ID** (Bug in [L374](../../app/ordermatrix/shared/catalogs.service.ts#L374) nicht übernehmen). Ein Wechsel mit ungespeicherten Änderungen fragt per `MatDialog` nach. | K-1, M-6, K-F05 |
| K-D06 | M | „Nächste Gruppe“ als reine Funktion `findNextGroup(siblings, currentId, showAll)` mit zyklischem Umlauf (Unit-Tests: letzter → erster, Index −1 → erster, nur aktive bei `showAll = false`). | M-4, K-F07 |
| K-D07 | M | Artikelsuche mit `mat-form-field`/`matInput`, Submit per Enter/Button, Suchbegriff mit `encodeURIComponent`. Bei genau einem Treffer direkt in die Matrix (Gruppe des Treffers, Filter auf den Begriff), sonst Trefferliste. Eine Mindestlänge (Specs: 2 Zeichen) wird validiert und als `mat-error` angezeigt. | K-2, K-F08 |
| K-D08 | M | Trefferliste als `mat-list` gruppiert nach Gruppe. Das Suchergebnis liegt im Store **und** in der URL (`?q=`), damit ein Reload die Suche wiederholt statt zurückzuspringen. | K-2, K-F09 |
| K-D09 | S | Schnellbestellung (`fastSearchIsActive`): `mat-expansion-panel` je Artikel (nur eines offen, `mat-accordion`). Darin die Einzelartikel-Matrix als wiederverwendete Matrix-Zeilenkomponente aus Modul M (kein eigener Code-Zweig). Ohne Bootstrap-Collapse und DOM-Zugriffe. | M-12, K-F10 |
| K-D10 | M | Sichtbarkeit setzen mit optimistischem Update im Store, `PUT setvisibility`/`setvisibilitygroup`, Fehler → Rollback und Snackbar. Kein globales Event-Bus-Ereignis (`EmitterService`), sondern Store-Methode. | K-3, K-F11 |
| K-D11 | S | Bestellschluss-Countdown (`showMinOrderDate`) über **ein** gemeinsames Signal `now` (Intervall 1 s bzw. 30 s), formatiert per i18n (`{days} Tag(e) {hh} Std {mm} Min`). Kein `setInterval` je Pipe-Instanz. | M-8, K-F12 |
| K-D12 | M | Adresswechsel setzt den Katalog-Store zurück und lädt neu. Laufende Requests werden mit `switchMap`/`takeUntilDestroyed` abgebrochen. | N-6, K-F13 |
| K-D13 | M | Große Kataloge: Listen ab 100 Einträgen mit `cdk-virtual-scroll-viewport`. | K-5 |
| K-D14 | M | Alle Texte über i18n-Keys (`ProductCatalogue`, `AllGroups`, `OwnGroups`, `SearchArticleCaption`, `SearchResults`, `LoadingCatalogue` …). Hart codierte Texte („Kein Katalog gefunden“, „Ihre Bestellung endet in“, „Katalog“, „Keine Mengen erfasst!“) bekommen neue Keys. | 3.4 |
| K-D15 | M | Styles ausschließlich als `.css` (auch für die bisherige `search-matrix.component.scss`). Layout mit CSS Grid/Flexbox, kein Bootstrap (`col-md-*`, `pull-right`, `float-right`). | 3.3 |
| K-D16 | M | Flags `showOverHangingRock`, `showMinOrderDate`, `fastSearchIsActive`, `showItemHostNo`, `hideBreadCrumbsInMatrix` werden aus `settings.json` gelesen (Typ boolean, Default `false` bei fehlendem Key). | 3.2, Abnahme 8 |

**Framework-Bausteine:** `@csb/ui/navigation` (`csb-breadcrumb`), `@csb/ui/forms` (`csb-search-field`), `@csb/ui/data` (`csb-virtual-list`, `csb-list`, `csb-paginator`), `@csb/ui/feedback` (`csb-loading`, `csb-empty-state`, `csb-error-state`), `@csb/core` (`featureFlagGuard`), `@csb/notifications`. Katalogmodelle und Endpunkte bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|---------------------|----------------------|-----------------------|
| Suchfeld | über der Liste, halbe Breite | volle Breite | eigene Suchansicht: Such-Icon in der Toolbar öffnet ein Vollbild-Suchfeld (K-2) |
| Katalog-/Gruppenliste | einspaltige Liste mit Countdown rechts | wie Desktop | Liste mit Countdown in zweiter Zeile (`matListItemLine`), Touch-Ziel ≥ 48 px |
| Filter Alle/Eigene | Button-Toggle rechts neben der Überschrift | dito | Button-Toggle unter der Überschrift, volle Breite |
| Breadcrumb | vollständig | vollständig, umbrechend | nur „Zurück“ und aktueller Gruppenname, vollständiger Pfad per Menü (`mat-menu`) |
| Trefferliste | Liste, Schnellbestellung inline | dito | Schnellbestellung im Expansion-Panel mit Tageskarten (siehe [04-ordermatrix.md](./04-ordermatrix.md) Abschnitt 8) |

## 9. Abnahmekriterien

1. Mit `ordermatrix-view/1` (bzw. neuer Route) werden die Bestellkataloge der gewählten Adresse geladen und angezeigt. Mit `/2` erscheinen die Kostenstellen-Kataloge, und nur bei `showOverHangingRock = true` gibt es einen Menüpunkt.
2. Eine Gruppe ohne aktive Artikel erscheint nur bei „Alle Gruppen“. Eine Elterngruppe ist aktiv, sobald ein Kind aktiv ist (Unit-Test).
3. Die Breadcrumb zeigt für jede Tiefe den vollständigen Pfad „Katalog > Katalog > … > Gruppe“ (Unit-Test mit 3 Ebenen).
4. „Nächste Gruppe“ springt nach der letzten Gruppe auf die erste und berücksichtigt den Filter (Unit-Test).
5. Eine Suche mit genau einem Treffer öffnet die Matrix der Gruppe und filtert auf den Begriff. Mehrere Treffer öffnen die Trefferliste. Suchbegriffe mit `/`, `#` oder `%` funktionieren.
6. Ein Reload der Trefferliste zeigt wieder die Treffer, statt zurückzuspringen.
7. Ein Fehler bei `setvisibility` setzt den Zustand zurück und zeigt eine Snackbar.
8. Der Countdown aktualisiert sich ohne Speicherleck (nach dem Verlassen der Seite laufen keine Intervalle mehr).
9. Ein Adresswechsel lädt die Kataloge neu und setzt die Navigation zurück.
10. Bei 360 px Breite sind Liste, Suche und Breadcrumb ohne horizontales Scrollen bedienbar (RS-1).

## 10. Auffälligkeiten im Altcode

1. **Breadcrumb-Bug:** `breadcrumbBuilder` übergibt beim rekursiven Abstieg `child.catalogKey` statt der gesuchten Gruppen-ID ([catalogs.service.ts L374](../../app/ordermatrix/shared/catalogs.service.ts#L374)). Gruppen ab der 2. Ebene werden nicht gefunden.
2. **Falscher Import** `IBrowser` aus `selenium-webdriver`-Typen im Produktivcode ([L19](../../app/ordermatrix/shared/catalogs.service.ts#L19)).
3. **Subjects werden bei jedem Laden neu erzeugt** (`ordercatalogsSubject = new Subject()` nach dem Subscribe-Zeitpunkt, [L124–L125](../../app/ordermatrix/shared/catalogs.service.ts#L124), [L194–L195](../../app/ordermatrix/shared/catalogs.service.ts#L194)). Bestehende Abonnenten von `getCatalogs()` erhalten dadurch nie Werte.
4. **Abonnement-Lecks:** `itemsearch` und `catalogswithitems` legen bei jeder Suche bzw. jedem Klick ein neues `flatMap`-Abonnement auf das `ReplaySubject` der Adresse an ([itemsearch.component.ts L65](../../app/ordermatrix/itemsearch/itemsearch.component.ts#L65), [catalogswithitems.component.ts L116](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L116)). Nur das letzte wird beendet. Ein späterer Adresswechsel löst alte Suchen bzw. Navigationen erneut aus. Auch `EmitterService.get('address')` und die Gruppen-Abonnements in der View werden nie beendet ([ordermatrix-view.component.ts L50](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L50), [L134–L139](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L134)).
5. **Suchbegriff nicht URL-kodiert** ([catalogs.service.ts L137](../../app/ordermatrix/shared/catalogs.service.ts#L137)).
6. **`search`-Pipe interpretiert Eingaben als regulären Ausdruck** ohne Escaping ([search.pipe.ts L67](../../app/shared/search.pipe.ts#L67)). Eingaben wie `(` führen zu einer Exception. Numerische Begriffe > 0 filtern exakt auf `itemId` ([L63–L64](../../app/shared/search.pipe.ts#L63)). Rund 50 Zeilen auskommentierter Altcode ([L19–L56](../../app/shared/search.pipe.ts#L19)).
7. **`minorderdate`-Pipe startet je Aufruf ein `setInterval`, das nie beendet wird** ([minorderdate.pipe.ts L17](../../app/shared/minorderdate.pipe.ts#L17)). Das ist ein Speicher- und CPU-Leck.
8. **Sichtbarkeits-Requests verschlucken Fehler** ([L159–L162](../../app/ordermatrix/shared/catalogs.service.ts#L159)).
9. **Toter Code:**
   - `ComboboxComponent` ist nur auskommentiert referenziert.
   - `countItemCollection`/`getItemHierarchy` in der Komponente sind ungenutzt ([catalogs.component.ts L65–L87](../../app/ordermatrix/catalogs/catalogs.component.ts#L65)), ebenso `countItemCollection` im Service ([L385](../../app/ordermatrix/shared/catalogs.service.ts#L385)) und der Getter `showAll` ([catalogs.component.ts L53](../../app/ordermatrix/catalogs/catalogs.component.ts#L53)).
   - `query` ist immer `undefined`, weil das Suchfeld auskommentiert ist ([catalogs.component.html L3–L5](../../app/ordermatrix/catalogs/catalogs.component.html#L3)).
   - `DELCATALOGSEARCH` wird nirgends ausgelöst.
   - `isExpanded` ist ungenutzt.
10. **Direkte DOM-Manipulation und Bootstrap-Collapse** in `resetAriaExpanded` ([catalogswithitems.component.ts L145–L162](../../app/ordermatrix/catalogs/catalogswithitems.component.ts#L145)).
11. **Doppelte Navigation** (`ordermatrix-view/` und danach das Ziel) als Workaround zum Neuladen derselben Route ([itemsearch.component.ts L79–L84](../../app/ordermatrix/itemsearch/itemsearch.component.ts#L79)). Die Zwischenroute `ordermatrix-view` ohne Parameter passt auf keine Route und landet auf der `**`-Umleitung ([ordermatrix-routing.module.ts L19–L26](../../app/ordermatrix/ordermatrix-routing.module.ts#L19)).
12. **Schnellbestellung kann keine Menge auf 0 reduzieren**, weil nur Mengen > 0 gesendet werden ([search-matrix.component.ts L120](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L120)). Außerdem wird `_addressSubscription` nicht beendet ([L67–L69](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L67)).
13. **Hart codierte deutsche Texte** und Tagesnamen ([search-matrix.component.ts L72](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L72), [catalogs.component.html L36](../../app/ordermatrix/catalogs/catalogs.component.html#L36), [L157](../../app/ordermatrix/catalogs/catalogs.component.html#L157), [catalogs.service.ts L309](../../app/ordermatrix/shared/catalogs.service.ts#L309)).
14. **Ganzer Katalogbaum wird bei jeder Gruppenwahl mehrfach flach kopiert** (`treeStructToArray` in `findNextCatalog`, `setCatalogGroupById`, `navigateBack`, `changeVisibility`). Bei großen Katalogen ist das unnötige Arbeit. Besser ist eine Map `nodeId → Group`.

## 11. Offene Fragen

1. **`fastSearchIsActive`:** Specs 12.3 beschreibt eine Live-Suche mit Entprellung. Der Code nutzt das Flag für die Schnellbestell-Matrix in der Trefferliste (K-F10). Welche Bedeutung gilt? Vorschlag: Das Flag behält die Ist-Bedeutung. Eine Live-Suche wird, falls gewünscht, über ein neues Flag gesteuert.
2. **Mindestlänge des Suchbegriffs:** Specs nennt 2 Zeichen, der Code prüft nur auf nicht leer. Soll das verbindlich eingeführt werden?
3. **Route `ordermatrix/catalogs`:** Wird sie extern verlinkt? Sonst entfällt sie.
4. **Schnellbestellung:** Soll eine Reduktion auf 0 möglich sein (Ist: nein)?
5. **Kostenstelle:** Soll `costCenter` im Sonderverkauf angezeigt werden?
6. **Sortierung:** Die Reihenfolge der Kataloge und Gruppen kommt unverändert von der API. Ist eine clientseitige Sortierung gewünscht?
