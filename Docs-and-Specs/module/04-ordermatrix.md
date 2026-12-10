# Modul Ordermatrix – Erfassung (M)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.4 / 12.4.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Die Ordermatrix ist das Herzstück der Anwendung. Für die gewählte Katalog-Gruppe (bzw. alle Aktionsartikel) zeigt sie je Artikel eine Zeile und je Liefertag eines Zeitraums (eine oder mehrere Kalenderwochen) eine Spalte. Der Benutzer erfasst Bestellmengen, sieht bereits bestellte Mengen, Bestellfristen („letzte Chance“), Aktionen/Sonderpreise und Preisinformationen, speichert die Änderungen und springt zur nächsten Gruppe oder Woche. Zusätzlich steuert er im Bearbeitungsmodus, welche Artikel zu seinem Sortiment („Eigene Artikel“) gehören.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L33) | Component | Matrix-Logik: Laden, Paging, Tastaturnavigation, Speichern, Gruppen-/Wochenwechsel, Bearbeitungsmodus. Template ist **`divsmatrix.html`** ([L35](../../app/ordermatrix/matrix/matrix.component.ts#L35)) |
| [divsmatrix.html](../../app/ordermatrix/matrix/divsmatrix.html#L1) | Template | Aktives Matrix-Template (DIV-Raster) |
| [matrix.component.html](../../app/ordermatrix/matrix/matrix.component.html#L1), [matrix.component.scss](../../app/ordermatrix/matrix/matrix.component.scss#L1), [mtxtest.component.html](../../app/ordermatrix/matrix/mtxtest.component.html#L1) | Template/Stil | **Nicht referenziert** (toter Code) |
| [matrix.component.css](../../app/ordermatrix/matrix/matrix.component.css#L1) | Stil | Matrix-Styles (auch von `matrix-wolf` genutzt) |
| [matrix-wolf.component.ts](../../app/ordermatrix/matrix/matrix-wolf.component.ts#L10) / [.html](../../app/ordermatrix/matrix/matrix-wolf.component.html#L1) | Component | Kompaktmatrix (Flag `showCompactMatrix`) |
| [save-mode-enum.ts](../../app/ordermatrix/matrix/save-mode-enum.ts#L1) | Enum | `SaveOnly = 0`, `SaveAndNext = 1`, `SaveAndExit = 2` |
| [ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L21) | Service | Laden/Mapping der Matrix, Speichern, Kalenderwochen, DWH-Check, Bestellschluss, Tage/Datum, Hilfsfunktionen `findItem`, `isSpecialPrice`, `isToday` |
| [ordermatrix-view.component.ts](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L15) / [.html](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.html#L1) | Component | Container: Routenparameter, Katalog **oder** Matrix |
| [ordermatrix.component.ts](../../app/ordermatrix/ordermatrix.component.ts#L3) | Component | Nur `<router-outlet>` ([html](../../app/ordermatrix/ordermatrix.component.html#L1)) |
| [matrix-week-selection-dropdown.component.ts](../../app/ordermatrix/matrix-week-selection-dropdown/matrix-week-selection-dropdown.component.ts#L6) / [.html](../../app/ordermatrix/matrix-week-selection-dropdown/matrix-week-selection-dropdown.component.html#L1) | Component | Kalenderwochen-Auswahl (Flag `showCalendarWeekCombobox`) |
| [matrix-week-fomat.pipe.ts](../../app/shared/matrix-week-fomat.pipe.ts#L8) | Pipe (shared) | Text „KW n: Datum–Datum“ |
| [savedata.component.ts](../../app/ordermatrix/savedata/savedata.component.ts#L3) / [.html](../../app/ordermatrix/savedata/savedata.component.html#L1) | Component | Modaler Hinweis „Daten werden gespeichert...“ |
| [matrix-navigation.component.ts](../../app/ordermatrix/matrix-navigation/matrix-navigation.component.ts#L6) | Component | Deklariert, aber **nirgends verwendet** (toter Code) |
| [matrixinput.component.ts](../../app/ordermatrix/matrixinput/matrixinput.component.ts#L10) | Component | Deklariert, aber **nirgends verwendet**; Konstruktor würde auf `undefined` zugreifen ([L26](../../app/ordermatrix/matrixinput/matrixinput.component.ts#L26)) |
| [ordermatrix.guard.ts](../../app/ordermatrix/ordermatrix.guard.ts#L7) | Guard | `OrderMatrixCanDeactivateGuard` für Route `matrix` (Aktionsartikel) |
| [matrixcandeactivate.guard.ts](../../app/ordermatrix/matrixcandeactivate.guard.ts#L7) | Guard | `MatrixCanDeactivateGuard` für Route `ordermatrix-view/:param` |
| [matrixhead.model.ts](../../app/ordermatrix/shared/matrixhead.model.ts#L4), [matrixgroup.model.ts](../../app/ordermatrix/shared/matrixgroup.model.ts#L3), [matrixitem.model.ts](../../app/ordermatrix/shared/matrixitem.model.ts#L3), [matrixdayitem.model.ts](../../app/ordermatrix/shared/matrixdayitem.model.ts#L1), [matrixday.model.ts](../../app/ordermatrix/shared/matrixday.model.ts#L1), [matrixweeks.model.ts](../../app/ordermatrix/shared/matrixweeks.model.ts#L1), [orderitem.model.ts](../../app/ordermatrix/shared/orderitem.model.ts#L1), [import-result.model.ts](../../app/ordermatrix/shared/import-result.model.ts#L1), [promotion.model.ts](../../app/ordermatrix/shared/promotion.model.ts#L8) | Models | siehe Abschnitt 4 |
| [colorDirective.ts](../../app/ordermatrix/shared/colorDirective.ts#L12) | Directive `borderColorDirective` | Farbbalken (Gradient) für Aktionen unter einer Tageszelle |
| [textColorDirective.ts](../../app/ordermatrix/shared/textColorDirective.ts#L7) | Directive `textColorDirective` | Farbiger Punkt (8 px) in der Aktionslegende |
| [limitTo.pipe.ts](../../app/ordermatrix/shared/limitTo.pipe.ts#L7), [startfrom.pipe.ts](../../app/ordermatrix/shared/startfrom.pipe.ts#L7) | Pipes (programmatisch) | Paging-Hilfen |
| [groupisactive.filter.ts](../../app/ordermatrix/groupisactive.filter.ts#L8), [itemisactive.filter.ts](../../app/ordermatrix/itemisactive.filter.ts#L8), [search.pipe.ts](../../app/shared/search.pipe.ts#L17) | Pipes | Filter „Eigene Artikel“ und Suchfilter |
| [ordermatrix.module.ts](../../app/ordermatrix/ordermatrix.module.ts#L45) | NgModule | Importiert u. a. `ModalModule` (ngx-bootstrap), `ChartsModule`, `VirtualScrollerModule` (in Templates ungenutzt), `MatDialogModule`, `MatSliderModule` ([L46–L58](../../app/ordermatrix/ordermatrix.module.ts#L46)) |

### 2.2 Routen und Guards

Routen ([ordermatrix-routing.module.ts L15–L28](../../app/ordermatrix/ordermatrix-routing.module.ts#L15)):

| Route | Komponente | Guards | Bedeutung |
|-------|-----------|--------|-----------|
| `ordermatrix` → `''` | Redirect auf `ordermatrix-view` ([L19](../../app/ordermatrix/ordermatrix-routing.module.ts#L19)) | – | Annahme: Läuft ohne `:param` in die `**`-Regel ([L26](../../app/ordermatrix/ordermatrix-routing.module.ts#L26)) |
| `ordermatrix/ordermatrix-view/:param` (Matrix-Parameter `catalogId`, `catalogGroupId`, `date`) | `OrderMatrixViewComponent` | `AuthGuard`, `MaintenanceGuard`, `MatrixCanDeactivateGuard` ([L20](../../app/ordermatrix/ordermatrix-routing.module.ts#L20)) | `param = 1` Bestellkataloge, `param = 2` Sonderverkauf/Kostenstellen-Kataloge |
| `ordermatrix/matrix;commercialMode=true` | `MatrixComponent` direkt | `AuthGuard`, `MaintenanceGuard`, `OrderMatrixCanDeactivateGuard` ([L21](../../app/ordermatrix/ordermatrix-routing.module.ts#L21)) | Aktionsartikel („Werbeartikel“), Menü nur bei `showPromotionItems` ([header.component.html L41–L47](../../app/header/header.component.html#L41)) |

**OrderMatrixViewComponent** ([ordermatrix-view.component.ts L47–L141](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L47)):
1. Liest `param`, `catalogId`, `catalogGroupId` (per `+` in Zahl, [L60–L62](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L60)), lädt Kataloge und setzt die Gruppe (siehe [03-katalog.md](./03-katalog.md) K-F01/K-F02/K-F06).
2. Sind `catalogId`/`catalogGroupId` > 0, wird das optionale Datum `date` im Format **`dd.MM.yyyy`** geparst ([L143–L149](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L143)); bei Fehler heute. Beim nächsten Eintreffen der Wochennavigation wird die Woche gesucht, in der das Datum liegt (`startDate` bis `startDate + weeksToShow*7 − 1`) und per `setDateAndDays(n.startDate, n.daysToShow)` angesprungen ([L105–L116](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L105)).
3. Ohne IDs: Katalogzustand der jeweiligen Art auf 0/`null` ([L117–L131](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L117)).
4. `ngOnDestroy` setzt den Matrix-Service zurück (`intiMatrixService`, [L37–L38](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L37)).
5. Template: Katalog sichtbar, solange keine Gruppe (`nodeId != 0`) und kein Katalog (`actCatalogId != 0`) aktiv ist, sonst Matrix (beide per `[hidden]` gleichzeitig im DOM, [ordermatrix-view.component.html L1–L8](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.html#L1)).

**Guards:**
- `MatrixCanDeactivateGuard`: Nur wenn `catalogsService.currentCatalogGroup.nodeId !== 0 && actCatalogId != 0` und `matrixComponent.hasChanges()` → `window.confirm(UnsavedChanges)`; Exceptions werden verschluckt → `true` ([matrixcandeactivate.guard.ts L11–L22](../../app/ordermatrix/matrixcandeactivate.guard.ts#L11)). Prüft **immer die Bestellkatalog-Felder**, auch im Sonderverkauf (`param = 2`).
- `OrderMatrixCanDeactivateGuard`: `hasChanges()` → `confirm` ([ordermatrix.guard.ts L10–L20](../../app/ordermatrix/ordermatrix.guard.ts#L10)).
- Text `UnsavedChanges` (de): „Aktuelle Seite wurde nicht gespeichert! Sollen die erfassten Daten verworfen werden?“ ([de_DE.json L1275](../../assets/i18n/de_DE.json#L1275)).

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `showCompactMatrix` | boolean | `true`: Endpunkt `getordermatrix2` ([ordermatrix.service.ts L170–L171](../../app/ordermatrix/shared/ordermatrix.service.ts#L170)) und Kompaktmatrix `matrix-wolf` statt Standardraster ([divsmatrix.html L178](../../app/ordermatrix/matrix/divsmatrix.html#L178), [L418](../../app/ordermatrix/matrix/divsmatrix.html#L418)) |
| `pagedMatrixMaxItems` | number | > 0: Paging nach Artikelanzahl (M-F16), Seitenauswahl im Aktionsmodus ([divsmatrix.html L76–L93](../../app/ordermatrix/matrix/divsmatrix.html#L76)) |
| `showLastRow` | boolean | Dritte Zeile je Artikel (Marge, EK, VK, Merkmal, Aktionslegende) und Aktions-Farbbalken ([divsmatrix.html L270](../../app/ordermatrix/matrix/divsmatrix.html#L270), [L283](../../app/ordermatrix/matrix/divsmatrix.html#L283), [L369](../../app/ordermatrix/matrix/divsmatrix.html#L369)) |
| `saveWithoutShowingNextGroup` | boolean | Zusätzlicher Button „Speichern“ (SaveOnly) ([divsmatrix.html L61–L65](../../app/ordermatrix/matrix/divsmatrix.html#L61)) |
| `showCalendarWeekCombobox` | boolean | Kalenderwochen-Dropdown neben den Wochen-Buttons ([L42–L44](../../app/ordermatrix/matrix/divsmatrix.html#L42)) |
| `showSetDeadlineButton` | boolean | Button „Bestellung abschließen“ (M-F15) ([L167–L173](../../app/ordermatrix/matrix/divsmatrix.html#L167)) |
| `showMinOrderDate` | boolean | Countdown „Ihre Bestellung endet in“ ([L148–L166](../../app/ordermatrix/matrix/divsmatrix.html#L148)) |
| `hideBottomMatrixNavigation` | boolean | Blendet die untere (duplizierte) Navigationsleiste aus ([L432–L435](../../app/ordermatrix/matrix/divsmatrix.html#L432)) |
| `hideBreadCrumbsInMatrix` | boolean | Breadcrumb aus, stattdessen Button „Zurück“ ([L5–L8](../../app/ordermatrix/matrix/divsmatrix.html#L5), [L23–L27](../../app/ordermatrix/matrix/divsmatrix.html#L23)) |
| `showItemHostNo` | boolean | Host-Artikelnummer unter der Bezeichnung ([L247](../../app/ordermatrix/matrix/divsmatrix.html#L247)) |
| `showBasketButton` | boolean | Ziel von „Speichern und verlassen“: Warenkorb statt Katalog ([matrix.component.ts L690–L694](../../app/ordermatrix/matrix/matrix.component.ts#L690)) |
| `showPromotionItems` | boolean | Menüpunkt Aktionsartikel (`matrix;commercialMode=true`) |
| `showOverHangingRock` | boolean | Menüpunkt Sonderverkauf (`ordermatrix-view/2`) |

Quelle der Typen: [settings.model.ts L14–L36](../../app/core/settings/settings.model.ts#L14); Beispielwerte: [settings.json L30–L52](../../assets/settings.json#L30). Keys, Typen und Bedeutung bleiben unverändert.

## 3. Funktionen

### M-F01 Matrix laden
- **Auslöser (mehrere Wege):**
  - Katalog ohne Untergruppen oder Gruppe mit `nodeId ≠ 0` wird gewählt → Abonnements im Service-Konstruktor laden die Matrix für Bestell- bzw. Kostenstellen-Kataloge ([ordermatrix.service.ts L53–L102](../../app/ordermatrix/shared/ordermatrix.service.ts#L53)).
  - Wochenwechsel über den `startDate`-Setter ([L485–L508](../../app/ordermatrix/shared/ordermatrix.service.ts#L485)).
  - Aktionsmodus (`commercialMode=true`) beim Routenwechsel ([matrix.component.ts L277–L286](../../app/ordermatrix/matrix/matrix.component.ts#L277)).
  - Neuladen nach Speichern/Fehler über `loadMatrix(reload, commercialMode, isOneGroup)` der Komponente ([L366–L401](../../app/ordermatrix/matrix/matrix.component.ts#L366)).
- **Ablauf ([ordermatrix.service.ts L119–L305](../../app/ordermatrix/shared/ordermatrix.service.ts#L119)):**
  1. `isLoading = true`, `itemsForDeadline = []`.
  2. Adresse wird aus `localStorage.getItem('address')` gelesen ([L125](../../app/ordermatrix/shared/ordermatrix.service.ts#L125)).
  3. Pfadparameter: `{address}/{catalogId}/{groupId}/{yyyy-MM-dd}/{daysToShow}`; im Aktionsmodus `{address}/0/0/{yyyy-MM-dd}/{daysToShow}` und Suchbegriff wird geleert ([L130–L149](../../app/ordermatrix/shared/ordermatrix.service.ts#L130)).
  4. Nur wenn `catalogId > 0 && groupId > 0` oder Aktionsmodus; sonst `Observable.throw('Parameters not valid!')` ([L151](../../app/ordermatrix/shared/ordermatrix.service.ts#L151), [L301–L304](../../app/ordermatrix/shared/ordermatrix.service.ts#L301)).
  5. Endpunkt: mit `itemId` → `getordermatrixforitem`; sonst `showCompactMatrix` ? `getordermatrix2` : `getordermatrix` ([L156–L175](../../app/ordermatrix/shared/ordermatrix.service.ts#L156)).
  6. Mapping der Antwort in Klasseninstanzen (`MatrixGroup`, `MatrixItem`, `MatrixDayItem`, `Promotion`), Datumsfelder per `new Date(...)` ([L204–L279](../../app/ordermatrix/shared/ordermatrix.service.ts#L204)). `itemSettings` werden **roh** übernommen ([L222](../../app/ordermatrix/shared/ordermatrix.service.ts#L222)); `offerItems` übernehmen `firstQuantity`, `orderItems` übernehmen `otherGroupQuantity` ([L250–L274](../../app/ordermatrix/shared/ordermatrix.service.ts#L250)).
  7. Ohne `isOneGroup`: Startdatum des Services = `startDate` der Antwort, Tage neu aufbauen; mit `isOneGroup`: bisheriges Startdatum behalten ([L188–L195](../../app/ordermatrix/shared/ordermatrix.service.ts#L188)). `daysToShow = obj.days` ([L197–L198](../../app/ordermatrix/shared/ordermatrix.service.ts#L197)).
  8. Ergebnis wird über `matrix` und `matrixNavigation` (Wochenliste der Antwort) verteilt ([L280–L286](../../app/ordermatrix/shared/ordermatrix.service.ts#L280)). Leere Antwort → `null` ([L288–L293](../../app/ordermatrix/shared/ordermatrix.service.ts#L288)).
  9. Komponente: `setMatrix` übernimmt den Kopf, erzeugt die Spaltenköpfe „Mo.<br/>5.1“ (Tagesnamen hart codiert) und ermittelt die nächste Gruppe; `showAllItems` und `editMode` werden zurückgesetzt ([matrix.component.ts L408–L433](../../app/ordermatrix/matrix/matrix.component.ts#L408)).
  10. Erste Woche: Ist noch keine Woche gewählt, wird `matrixNavigation[1]` (falls mehr als ein Eintrag) sonst `[0]` als aktive Woche markiert; ist bereits eine Woche gewählt, wird deren Startdatum gesetzt (lädt ggf. neu) ([L259–L268](../../app/ordermatrix/matrix/matrix.component.ts#L259)). Annahme: Index 1 entspricht der aktuellen Bestellwoche.
- **API:** `GET ordermatrix/getordermatrix/{addr}/{cat}/{grp}/{yyyy-MM-dd}/{days}`, `GET ordermatrix/getordermatrix2/…` (gleiche Parameter), `GET ordermatrix/getordermatrixforitem/{addr}/{cat}/{grp}/{itemId}/{yyyy-MM-dd}/{days}`.
- **Geschäftsregeln (Datum für die API):** `new Date(startDate.getTime() − startDate.getTimezoneOffset()·60000).toISOString().slice(0, 10)` – d. h. das **lokale Kalenderdatum** als `yyyy-MM-dd` ohne Zeitzonenversatz ([L135–L136](../../app/ordermatrix/shared/ordermatrix.service.ts#L135)). `daysToShow = 0` beim ersten Aufruf nach `intiMatrixService` ([L105–L115](../../app/ordermatrix/shared/ordermatrix.service.ts#L105)); Annahme: Server liefert dann Standardzeitraum und `days`.
- **Fehlerfälle:** `catch` setzt `isLoading = false`, sendet `matrix.next(null)` und gibt `null` zurück ([L295–L300](../../app/ordermatrix/shared/ordermatrix.service.ts#L295)). Die Komponente reagiert auf `null`/Fehler mit `nextOrExit(SaveAndNext)` – **springt also automatisch zur nächsten Gruppe** ([matrix.component.ts L269–L274](../../app/ordermatrix/matrix/matrix.component.ts#L269), [L396–L399](../../app/ordermatrix/matrix/matrix.component.ts#L396)). Keine Fehlermeldung.

### M-F02 Tagesspalten und Kopfzeile
- **Ablauf:** `buildMatrixDays` erzeugt `daysToShow` Tage ab `_startDate`, je Tag `dayIndex`, `date`, `isWeekend` (Sa/So) ([ordermatrix.service.ts L510–L528](../../app/ordermatrix/shared/ordermatrix.service.ts#L510)). Wird bei Änderung von `daysToShow` und `startDate` aufgerufen ([L472–L479](../../app/ordermatrix/shared/ordermatrix.service.ts#L472), [L507](../../app/ordermatrix/shared/ordermatrix.service.ts#L507)).
- **Darstellung:** Kopf mit Zahnrad (Bearbeitungsmodus), Spaltenköpfe „Artikelnummer / PLU / Marge“, „Artikel / Preis“, „Einheit / Belastungs-VK“, Dispo-Spalte (leer) und Tagesköpfen per `innerHTML` ([divsmatrix.html L179–L210](../../app/ordermatrix/matrix/divsmatrix.html#L179)).
- **Geschäftsregeln:** Wochenende → Klasse `isWeekend` (Hintergrund `#FF9696`, [matrix.component.css L115–L117](../../app/ordermatrix/matrix/matrix.component.css#L115)). Heute → Klasse `isToday` über `isToday(date)` ([ordermatrix.service.ts L463–L466](../../app/ordermatrix/shared/ordermatrix.service.ts#L463), [divsmatrix.html L256](../../app/ordermatrix/matrix/divsmatrix.html#L256)) – **für `isToday` existiert keine CSS-Regel**, der Tag ist im Altsystem also nicht sichtbar hervorgehoben. `oneWeek = days <= 7` steuert Breitenklassen der Gruppenüberschrift ([ordermatrix.service.ts L417–L421](../../app/ordermatrix/shared/ordermatrix.service.ts#L417), [divsmatrix.html L215](../../app/ordermatrix/matrix/divsmatrix.html#L215)).

### M-F03 Artikelzeile (Inhalt je Artikel)
Jeder Artikel belegt bis zu drei Zeilen ([divsmatrix.html L218–L414](../../app/ordermatrix/matrix/divsmatrix.html#L218)):

| Zeile | Linker Block | Tageszellen | Beleg |
|-------|--------------|-------------|-------|
| 1 | laufende Nummer (bzw. ✓/✗ im Bearbeitungsmodus), Artikelnummer (Link → `loadReport`, ohne Funktion), `desc1`–`desc5`, optional `itemHostNo`, Dispo (`inventoryQuantity`, nur Sonderverkauf `!isOrderCatalog`) | **bereits bestellte Mengen** aus `orderItems`: nur nicht editierbare Einträge, Anzeige `mtxQuantity` und `(otherGroupQuantity)` | [L222–L266](../../app/ordermatrix/matrix/divsmatrix.html#L222) |
| 2 | `desc5` (PLU) – gelb hinterlegt bei `hasMiscFlag` ([css L25–L27](../../app/ordermatrix/matrix/matrix.component.css#L25)), Einheit | **Erfassungszellen** aus `offerItems`; editierbar, wenn `itemSettings[day].isEditable && !editMode`, sonst Anzeige `mtxQuantity` | [L269–L367](../../app/ordermatrix/matrix/divsmatrix.html#L269) |
| 3 (nur `showLastRow` und mind. ein Wert vorhanden) | Marge, Einkaufspreis, Verkaufspreis, Merkmal (`featureDesc`) | Legende der Aktionen: farbiger Punkt + Text je `promotion` | [L368–L410](../../app/ordermatrix/matrix/divsmatrix.html#L368) |

- **Zellen-Klassen (Zeile 2):** `isWeekend`, `isToday`, `lastChance` (aus `itemSettings[day].isLastChance`, grün `#9ACD32`, [css L687–L691](../../app/ordermatrix/matrix/matrix.component.css#L687)) und Aktions-Farbbalken (M-F21) ([divsmatrix.html L278–L283](../../app/ordermatrix/matrix/divsmatrix.html#L278)).
- **`findItem(index, dayItems, matrixItem)`** liefert den Tageseintrag mit `dayIndex === index`; fehlt er, wird ein leerer `MatrixDayItem` **erzeugt und in das Array eingefügt** ([ordermatrix.service.ts L442–L461](../../app/ordermatrix/shared/ordermatrix.service.ts#L442)). Nebeneffekt: ist der Eintrag editierbar und der Tag heute oder morgen (Vergleich nur über Tag des Monats), wird der Artikel in `itemsForDeadline` gemerkt (für M-F15) ([L453–L458](../../app/ordermatrix/shared/ordermatrix.service.ts#L453)).
- **Nicht verwendet:** `hasSpecialPrice`, `specialPriceDateFrom/Till`, `texts` (nur in der Bedingung für Zeile 3) werden geladen, aber nicht angezeigt ([ordermatrix.service.ts L228–L232](../../app/ordermatrix/shared/ordermatrix.service.ts#L228)); `mtxFirstQty` liefert immer `''` ([matrixdayitem.model.ts L54–L61](../../app/ordermatrix/shared/matrixdayitem.model.ts#L54)).

### M-F04 Mengenerfassung und Mengenlogik
- **Auslöser:** Eingabe in eine editierbare Tageszelle.
- **Eingabeelemente ([divsmatrix.html L292–L362](../../app/ordermatrix/matrix/divsmatrix.html#L292)):**
  - Tabletmodus **aus** (`isChecked` falsch): Breite > 1024 px → Textfeld (`landscape-display`); ≤ 1024 px → Auswahlliste (`portrait-display`) ([css L541–L547](../../app/ordermatrix/matrix/matrix.component.css#L541), [L677–L685](../../app/ordermatrix/matrix/matrix.component.css#L677)).
  - Tabletmodus **an**: immer Auswahlliste ([divsmatrix.html L332–L357](../../app/ordermatrix/matrix/divsmatrix.html#L332)).
  - Auswahlliste: Werte 0–9 und „+10“ (`id 10`) ([matrix.component.ts L91–L102](../../app/ordermatrix/matrix/matrix.component.ts#L91)). Bei Wert > 9 setzt `onChangeState` `selectState = true` → die Zelle wechselt dauerhaft auf ein Textfeld ([L565–L571](../../app/ordermatrix/matrix/matrix.component.ts#L565), [divsmatrix.html L307](../../app/ordermatrix/matrix/divsmatrix.html#L307)).
  - Textfeld: `type="text"`, `pattern="^[0-9]{1,5}$"`, `autocomplete="off"`; bei ungültiger Eingabe rötlicher Hintergrund und Text „Eingabe ist ungültig“ (nur CSS `:invalid`, [css L660–L672](../../app/ordermatrix/matrix/matrix.component.css#L660)) – **das Speichern wird dadurch nicht verhindert**.
  - Warnung: Klasse `mtxwarn` (gelb) wenn `newQuantity > 9` ([divsmatrix.html L300](../../app/ordermatrix/matrix/divsmatrix.html#L300), [css L29–L31](../../app/ordermatrix/matrix/matrix.component.css#L29)).
  - Druckansicht: statt Eingabe nur Wert (`.print`) ([L358–L361](../../app/ordermatrix/matrix/divsmatrix.html#L358)).
  - Tabletmodus-Schalter „Tabletmodus“, gespeichert in `localStorage['matrix-combobox']` ([divsmatrix.html L121–L131](../../app/ordermatrix/matrix/divsmatrix.html#L121), [matrix.component.ts L117–L119](../../app/ordermatrix/matrix/matrix.component.ts#L117), [L805–L807](../../app/ordermatrix/matrix/matrix.component.ts#L805)).
- **Mengenlogik `MatrixDayItem.mtxQuantity` ([matrixdayitem.model.ts L24–L44](../../app/ordermatrix/shared/matrixdayitem.model.ts#L24)) – exakt:**
  - Getter: wenn `quantity === 0 && newQuantity == 0` (lose, also auch `''`/`'0'`) → `null` (leere Zelle); sonst `hasChanged ? newQuantity : quantity`.
  - Setter (`value` kommt aus dem Formular als **String**):
    1. Wenn `quantity === value` (strikt, greift bei String-Eingabe praktisch nie) **oder** (`value == null` und `quantity === 0`) → `value = 0`.
    2. `newQuantity = value`.
    3. `hasChanged = (quantity !== newQuantity)` (strikt). Folge: Jede Texteingabe – auch die Wiedereingabe des bisherigen Werts `"5"` bei `quantity = 5` – gilt als Änderung; ein geleertes Feld ergibt `newQuantity = ''` und `hasChanged = true`.
  - `mtxOtherGroupQty`: `''` wenn `otherGroupQuantity <= 0` oder `undefined`, sonst `"(n)"` ([L46–L52](../../app/ordermatrix/shared/matrixdayitem.model.ts#L46)).
- **Geschäftsregeln (was gilt als geändert):** Eine Zelle ist geändert, wenn `offerItems[].hasChanged === true`. Zum Speichern werden **nur Gruppen in `changedGroups`** berücksichtigt; eine Gruppe kommt dort hinein, wenn in ihr `ngModelChange` feuert (`pushToChangedGroups`, [matrix.component.ts L551–L556](../../app/ordermatrix/matrix/matrix.component.ts#L551)). Beim Speichern wird `quantity = parseInt(newQuantity, 10)` gebildet ([L760](../../app/ordermatrix/matrix/matrix.component.ts#L760)); nur `saveAndNext` ersetzt `NaN`/0/leer durch `0` ([L603](../../app/ordermatrix/matrix/matrix.component.ts#L603)).

### M-F05 Tastaturnavigation
- **Auslöser:** `keydown` global auf `document`, registriert per jQuery in `ngOnInit`; vorher werden **alle** anderen `keydown`-Handler am Dokument entfernt (`$(document).unbind('keydown')`) ([matrix.component.ts L159–L216](../../app/ordermatrix/matrix/matrix.component.ts#L159)).
- **Ablauf:**
  1. Nicht in `textarea`/`contenteditable` ([L170](../../app/ordermatrix/matrix/matrix.component.ts#L170)).
  2. Ist der Fokus auf `a` oder `button`, wird `preventDefault()` aufgerufen (Bedingung `$.inArray(...)` ist praktisch immer wahr) ([L171–L173](../../app/ordermatrix/matrix/matrix.component.ts#L171)).
  3. **Enter (13):** sucht ab der aktuellen Zeile (`div.row-container`, 6 Ebenen über dem Input) die nächsten Zeilen und fokussiert das **erste sichtbare Mengenfeld** der nächsten Zeile, die eines hat ([L175–L203](../../app/ordermatrix/matrix/matrix.component.ts#L175)).
  4. **Pfeiltasten (37–40):** `cursorNavigation` vergleicht die Bildschirmpositionen (`getBoundingClientRect`) aller sichtbaren Mengenfelder der Zeile bzw. Matrix: rechts/links → nächstes Feld auf gleicher Höhe; oben/unten → nächstes Feld mit **exakt gleicher linker Kante** in kleinstem vertikalen Abstand ([L300–L356](../../app/ordermatrix/matrix/matrix.component.ts#L300)).
- **Fehlerfälle:** Kein `preventDefault` für Pfeiltasten → Seite/Feld scrollt mit (Annahme aus Code). Handler wird in `ngOnDestroy` nicht entfernt ([L125–L154](../../app/ordermatrix/matrix/matrix.component.ts#L125)).

### M-F06 Wochennavigation (Buttons) mit automatischem Speichern
- **Auslöser:** Klick auf einen KW-Button der Navigationsleiste (oben; unten nur ohne `hideBottomMatrixNavigation`) ([divsmatrix.html L33–L41](../../app/ordermatrix/matrix/divsmatrix.html#L33), [L443–L451](../../app/ordermatrix/matrix/divsmatrix.html#L443)).
- **Ablauf:**
  1. Buttons aus `matrixNavigation` (Bestandteil der Matrix-Antwort), Beschriftung `calendarWeek`, aktive Woche mit Klasse `activeWeek`; im Bearbeitungsmodus gesperrt.
  2. `setSelectedWeek(week)` → `saveAndNextWeek(week.startDate, week.daysToShow, commercialMode)` ([matrix.component.ts L403–L406](../../app/ordermatrix/matrix/matrix.component.ts#L403)).
  3. Gibt es Änderungen, werden sie **ohne Rückfrage gespeichert**; danach `changedGroups = []`, `setDateAndDays(...)` und Warenkorb neu laden ([L576–L594](../../app/ordermatrix/matrix/matrix.component.ts#L576)). Ohne Änderungen direkt `setDateAndDays`.
  4. `setDateAndDays` setzt `daysToShow`, `oneWeek` und über den `startDate`-Setter das neue Startdatum; ist das Datum verschieden, wird die Matrix neu geladen ([ordermatrix.service.ts L410–L422](../../app/ordermatrix/shared/ordermatrix.service.ts#L410), [L485–L508](../../app/ordermatrix/shared/ordermatrix.service.ts#L485)).
- **Geschäftsregeln:** Der Aktionsmodus wird nur für die Dauer des Setter-Aufrufs gesetzt (`commercialMode = commercialMode; startDate = …; commercialMode = false`, [L413–L415](../../app/ordermatrix/shared/ordermatrix.service.ts#L413)).
- **Fehlerfälle:** Speicherfehler → Toast (M-F13), nach 2 s Neuladen der aktuellen Matrix (`loadMatrix(true, false)`), wobei `changedGroups` geleert wird – **erfasste, nicht gespeicherte Werte gehen verloren** ([L585–L590](../../app/ordermatrix/matrix/matrix.component.ts#L585), [L381–L383](../../app/ordermatrix/matrix/matrix.component.ts#L381)). Bei Antwort mit `state ≠ 0` (kein HTTP-Fehler) wird die Woche **trotzdem** gewechselt.

### M-F07 Kalenderwochen-Dropdown (`showCalendarWeekCombobox`)
- **Ablauf ([matrix-week-selection-dropdown.component.ts L27–L75](../../app/ordermatrix/matrix-week-selection-dropdown/matrix-week-selection-dropdown.component.ts#L27)):**
  1. Bei jeder Adresse `GET ordermatrix/calendarweeks/{addressId}`; Status ≠ 200 → leere Liste; `startDate` → `Date` ([ordermatrix.service.ts L368–L372](../../app/ordermatrix/shared/ordermatrix.service.ts#L368)).
  2. Sortierung nach `parseInt(calendarWeek)` ([L36](../../app/ordermatrix/matrix-week-selection-dropdown/matrix-week-selection-dropdown.component.ts#L36)).
  3. Platzhalter „Kalenderwoche auswählen“ (`ChooseCalendarWeek`); Optionstext über Pipe `matrixWeekFomat`: „KW {n}: {Start}–{Ende}“ mit `Intl.DateTimeFormat(...).formatRange`, Ende = Start + `daysToShow − 1`, reagiert auf Sprachwechsel ([matrix-week-fomat.pipe.ts L21–L36](../../app/shared/matrix-week-fomat.pipe.ts#L21), [html L1–L16](../../app/ordermatrix/matrix-week-selection-dropdown/matrix-week-selection-dropdown.component.html#L1)).
  4. Auswahl → `selectedMatrixWeekChanged` → `setSelectedWeek` (wie M-F06, inkl. Auto-Speichern) ([divsmatrix.html L42–L44](../../app/ordermatrix/matrix/divsmatrix.html#L42)).
- **API:** `GET ordermatrix/calendarweeks/{addressId}` → `MatrixWeeks[]`.

### M-F08 Gruppenauswahl
- **Auslöser:** Dropdown neben der Wochennavigation (nur außerhalb des Aktionsmodus, im Bearbeitungsmodus gesperrt) ([divsmatrix.html L46–L55](../../app/ordermatrix/matrix/divsmatrix.html#L46)).
- **Geschäftsregeln:** Optionen = Geschwistergruppen der aktuellen Gruppe (`groupsInCatalog`), gefiltert auf aktive Gruppen, außer `showAllGroups` ([matrix.component.ts L251–L257](../../app/ordermatrix/matrix/matrix.component.ts#L251)). Vorbelegt wird die **nächste** Gruppe (`nextCatalogGroup`, [L247–L249](../../app/ordermatrix/matrix/matrix.component.ts#L247); Ermittlung siehe [03-katalog.md](./03-katalog.md) K-F07). Die Auswahl wirkt erst beim Klick auf „Speichern und nächste Gruppe“ (M-F09). Das Dropdown ist **nicht** an ein Flag gebunden (abweichend von Specs M-4).

### M-F09 Speichern und nächste Gruppe (`SaveMode.SaveAndNext = 1`)
- **Auslöser:** Button „Speichern und nächste Gruppe anzeigen“ (`SaveAndGroup`) ([divsmatrix.html L66–L71](../../app/ordermatrix/matrix/divsmatrix.html#L66); de: [de_DE.json L1043](../../assets/i18n/de_DE.json#L1043)).
- **Ablauf `saveAndNext(1)` ([matrix.component.ts L596–L669](../../app/ordermatrix/matrix/matrix.component.ts#L596)):**
  1. Abbruch, wenn `isSaving` (Komponentenfeld; wird in diesem Pfad nicht gesetzt).
  2. `GetChangedItems()` (M-F11), leere/ungültige Mengen → 0.
  3. Paging: aktuelle Seite anwenden, Seitenzähler +1 bzw. auf 1 (M-F16).
  4. **Mit Änderungen:** `saveMatrix`; nur bei `state === ImportState.Ok` → `nextOrExit(SaveAndNext)`; HTTP-Fehler → nach 2 s Neuladen. Danach Rückkehr.
  5. **Ohne Änderungen** (und nicht Aktionsmodus): Zielgruppe = im Dropdown gewählte Gruppe. Ist sie die aktuelle Gruppe → Matrix leeren, DWH-Check (M-F14), nach 1 s Suchbegriff leeren und `loadMatrix(false, false, true)`. Sonst Suchbegriff leeren und `catalogService.nextCatalog(next)` → lädt die neue Gruppe.
- **`nextOrExit(SaveAndNext)` ([L672–L740](../../app/ordermatrix/matrix/matrix.component.ts#L672)):** Warenkorb neu laden ([L673](../../app/ordermatrix/matrix/matrix.component.ts#L673)); im Aktionsmodus nur `changedGroups = []`; sonst wie Schritt 5 (gleiche Gruppe → DWH-Check + Neuladen, andere Gruppe → `nextCatalog`).
- **Fehlerfälle:** Ist `searchOptions` leer bzw. die Auswahl nicht enthalten, ist `next` `undefined` → Laufzeitfehler bei `next.nodeId` ([L631–L634](../../app/ordermatrix/matrix/matrix.component.ts#L631)).

### M-F10 Speichern ohne Gruppenwechsel (`SaveMode.SaveOnly = 0`) und Speichern und verlassen (`SaveMode.SaveAndExit = 2`)
- **SaveOnly:** Button „Speichern“ nur bei `saveWithoutShowingNextGroup` ([divsmatrix.html L61–L65](../../app/ordermatrix/matrix/divsmatrix.html#L61)). Nach erfolgreichem Speichern: Warenkorb laden, `exit = true`, DWH-Check, nach 1 s `loadMatrix(true, false, true)` (gleiche Gruppe, gleiches Startdatum, Änderungsliste leeren) ([matrix.component.ts L675–L685](../../app/ordermatrix/matrix/matrix.component.ts#L675)). Ohne Änderungen: Pfad aus M-F09 Schritt 5, aber `nextCatalog` nur bei `SaveAndNext` ([L646–L648](../../app/ordermatrix/matrix/matrix.component.ts#L646)) – bei gleicher Gruppe wird trotzdem neu geladen.
- **SaveAndExit:** Button „Speichern und verlassen“ (`SaveAndLeave`) nur im Aktionsmodus und nur ohne Paging ([divsmatrix.html L84–L94](../../app/ordermatrix/matrix/divsmatrix.html#L84), [L486–L490](../../app/ordermatrix/matrix/divsmatrix.html#L486)). Nach erfolgreichem Speichern: `exit = true`, Woche zurücksetzen, Navigation zu `/ordermatrix/basket` bei `showBasketButton`, sonst `/ordermatrix/ordermatrix-view/1` ([matrix.component.ts L687–L694](../../app/ordermatrix/matrix/matrix.component.ts#L687)). **Ohne Änderungen passiert nichts** (Rückkehr in [L627–L629](../../app/ordermatrix/matrix/matrix.component.ts#L627)).

### M-F11 Geänderte Positionen ermitteln
- **Ablauf `GetChangedItems()` ([matrix.component.ts L741–L774](../../app/ordermatrix/matrix/matrix.component.ts#L741)):** für jede Gruppe in `changedGroups`, jeden Artikel, jede `offerItems`-Zelle mit `hasChanged`:
  - `itemId = item.itemId`, `catalogId = group.catalogId`, `catalogGroupId = item.catalogGroupId` (Gruppe **des Artikels**),
  - `date`: `new Date(Date.UTC(start.getFullYear(), start.getMonth(), start.getDate()))`, dann `setUTCDate(tmpDate.getDate() + dayIndex)` → Mitternacht UTC des Liefertags; per `JSON.stringify` als `"yyyy-MM-ddT00:00:00.000Z"` gesendet,
  - `quantity = parseInt(newQuantity.toString(), 10)`,
  - Dublettenprüfung über `itemId`, `catalogId` und `date ===` (Objektvergleich, greift nie).
- **Geschäftsregel:** Es werden nur geänderte Zellen gesendet, auch Mengen 0 (= Bestellung löschen/zurücknehmen). Annahme: Der Server interpretiert die Menge als absoluten Sollwert je Artikel/Tag.

### M-F12 Ungespeicherte Änderungen erkennen
- **`hasChanges()` ([matrix.component.ts L809–L832](../../app/ordermatrix/matrix/matrix.component.ts#L809)):** `false`, wenn `comModeSaveAndExit` (wird nie gesetzt) oder `exit` (nach SaveOnly/SaveAndExit gesetzt, erst im nächsten `ngOnInit` zurückgesetzt); sonst `true`, wenn **irgendeine** `offerItems`-Zelle aller Gruppen `hasChanged` hat.
- **Verwendung:** Guards (Abschnitt 2.2), Breadcrumb-Wechsel ([L224–L236](../../app/ordermatrix/matrix/matrix.component.ts#L224)), Zurück-Button ([L949–L964](../../app/ordermatrix/matrix/matrix.component.ts#L949)); jeweils `window.confirm(UnsavedChanges)`.

### M-F13 Speichern – API und Antwortbehandlung
- **API:** `POST ordermatrix/save?addressId={addressId}` mit Body `OrderItem[]` (JSON) ([ordermatrix.service.ts L307–L312](../../app/ordermatrix/shared/ordermatrix.service.ts#L307)). Während des Speicherns `isSaving = true` → Modal „Daten werden gespeichert...“ ([divsmatrix.html L506–L508](../../app/ordermatrix/matrix/divsmatrix.html#L506), [savedata.component.html L12](../../app/ordermatrix/savedata/savedata.component.html#L12)).
- **Antwort `ImportResult.state` → Toast (Titel jeweils „Speichern“) ([L320–L334](../../app/ordermatrix/shared/ordermatrix.service.ts#L320)):**

| `state` | Enum | Typ | Originaltext |
|---------|------|-----|--------------|
| 0 | `Ok` | success | „Speichern war erfolgreich“ |
| 1 | `OrderRhythmError` | error | „Der Bestellzeitpunkt für Artikel `{errorText}` ist abgelaufen:“ |
| 2 | `ImportError` | error | `{errorText}` (Text vom Server) |

- **HTTP-Fehler → Toast (Typ error, Titel „Speichern“) ([L337–L365](../../app/ordermatrix/shared/ordermatrix.service.ts#L337)):**

| Status | Originaltext |
|--------|--------------|
| 400 | „Verfügbare Menge ist nicht ausreichend“ |
| 405 | „Der Bestellzeitpunkt für folgende Artikel ist abgelaufen: “ + Liste aus `JSON.parse(error._body).split(',')`, getrennt durch „, “ |
| 500 | „Verbindungsproblem, bitte prüfen Sie Ihre Verbindung zu dem Server“ |
| andere | Toast **ohne Text** (`message` bleibt `undefined`) |

- Danach wird der Fehler weitergereicht; die Komponente lädt nach 2 s neu (M-F06/M-F09).

### M-F14 DWH-Abgleich (GUID-Check) vor dem Neuladen
- **Auslöser:** Neuladen derselben Gruppe nach dem Speichern (SaveOnly, SaveAndNext auf gleiche Gruppe) ([matrix.component.ts L638–L643](../../app/ordermatrix/matrix/matrix.component.ts#L638), [L678–L683](../../app/ordermatrix/matrix/matrix.component.ts#L678), [L707–L713](../../app/ordermatrix/matrix/matrix.component.ts#L707)).
- **Ablauf `createGUID()` ([L358–L364](../../app/ordermatrix/matrix/matrix.component.ts#L358)):**
  1. `GET admin/dwhcheck/createGuid/` – „generiert eine GUID und schreibt diese in das Aktionslog“ ([ordermatrix.service.ts L374–L379](../../app/ordermatrix/shared/ordermatrix.service.ts#L374)); bei Fehler Wiederholung jede Sekunde.
  2. `GET admin/dwhcheck/checkAndDeleteGuid?guid={guid}` – „prüft, ob eine GUID im DWH existiert und löscht diese anschließend“ ([L381–L387](../../app/ordermatrix/shared/ordermatrix.service.ts#L381)); bei Fehler (Annahme: GUID noch nicht im DWH) Wiederholung jede Sekunde – **ohne Obergrenze**.
  3. Danach 1 s warten, Suchbegriff leeren, Matrix neu laden. Während der ganzen Zeit `isLoading = true` (Ladeanzeige).
- **Geschäftsregel (Annahme):** Die Matrixdaten werden aus einem DWH gelesen, das gespeicherte Bestellungen asynchron übernimmt; der GUID-Marker stellt sicher, dass die gespeicherten Mengen beim Neuladen bereits sichtbar sind.

### M-F15 Bestellung abschließen (`showSetDeadlineButton`)
- **Auslöser:** Button „Bestellung abschließen“ (`CompleteOrder`; Key fehlt in [de_DE.json](../../assets/i18n/de_DE.json)), deaktiviert solange `itemsForDeadline` leer ist ([divsmatrix.html L167–L173](../../app/ordermatrix/matrix/divsmatrix.html#L167)).
- **Ablauf `setOrdermatrixdeadline()` ([matrix.component.ts L498–L541](../../app/ordermatrix/matrix/matrix.component.ts#L498)):**
  1. `itemsForDeadline` (aus `findItem`: editierbare Zellen heute/morgen, M-F03) nach Tag des Monats sortieren; je `catalogGroupId` der früheste Eintrag.
  2. Je Gruppe `PUT ordermatrix/setorderdeadline/{addressId}/{catalogId}/{groupId}/{yyyy-MM-dd}` (Datum lokal ohne Zeitzonenversatz, Body `null`) ([ordermatrix.service.ts L395–L400](../../app/ordermatrix/shared/ordermatrix.service.ts#L395)).
  3. Gibt es Änderungen, wird vorher gespeichert (`saveMatrix`), danach alle PUTs parallel (`zip`).
  4. Erfolg → `nextOrExit(SaveAndNext)`; Fehler → nach 2 s Neuladen.
- **Geschäftsregel:** Kommentar „Schließt für jede Kataloggruppe in der Matrix die Bestellung mit Datum von heute oder morgen ab“ ([L497](../../app/ordermatrix/matrix/matrix.component.ts#L497)).

### M-F16 Paging (`pagedMatrixMaxItems`)
- **Auslöser:** `loadMatrix(false, …)` der Komponente (Aktionsmodus, Neuladen einer Einzelgruppe) bei `pagedMatrixMaxItems > 0` ([matrix.component.ts L385–L393](../../app/ordermatrix/matrix/matrix.component.ts#L385)). Seitenauswahl „Seite n“ nur im Aktionsmodus sichtbar ([divsmatrix.html L76–L83](../../app/ordermatrix/matrix/divsmatrix.html#L76)).
- **Geschäftsregeln:**
  - Seitengröße (`setElementsPerPage`): Gruppen werden der Reihe nach übernommen, solange die Zahl der bisher gesammelten **aktiven** Artikel `<= pagedMatrixMaxItems` ist; die Gruppe, die die Grenze überschreitet, zählt noch mit. Ergebnis = Anzahl dieser Gruppen ([L479–L495](../../app/ordermatrix/matrix/matrix.component.ts#L479)). Die Seitengröße ist damit **eine feste Gruppenanzahl**, berechnet aus den ersten Gruppen.
  - Seitenanzahl = `ceil(Gruppen / Seitengröße)`; Seitenliste `pages` wird ergänzt (nicht geleert) ([L436–L448](../../app/ordermatrix/matrix/matrix.component.ts#L436)).
  - Initial wird Seite 1 angezeigt, das Dropdown steht bei mehreren Seiten aber auf „Seite 2“ (`currentPage = 2`, `setPageCollection(init = true)` nutzt `currentPage − 2`) ([L443–L447](../../app/ordermatrix/matrix/matrix.component.ts#L443), [L459–L476](../../app/ordermatrix/matrix/matrix.component.ts#L459)).
  - Bei „Speichern und nächste Gruppe“ wird die im Dropdown gewählte Seite angezeigt und das Dropdown auf die Folgeseite (zyklisch) gestellt ([L605–L613](../../app/ordermatrix/matrix/matrix.component.ts#L605)).
  - Ausschnitt per `StartFromPipe` / `LimitToPipe` ([startfrom.pipe.ts L8–L25](../../app/ordermatrix/shared/startfrom.pipe.ts#L8), [limitTo.pipe.ts L8–L31](../../app/ordermatrix/shared/limitTo.pipe.ts#L8)).
- **Hinweis:** Im Normalmodus kommt die Matrix über das Service-Subject (`setMatrix` → alle Gruppen, [L413](../../app/ordermatrix/matrix/matrix.component.ts#L413)); Paging greift dort praktisch nicht. Die Kompaktmatrix nutzt `matrixHead.groups` und ignoriert Paging ([matrix-wolf.component.html L24](../../app/ordermatrix/matrix/matrix-wolf.component.html#L24)).

### M-F17 Aktionsartikel (`commercialMode`)
- **Auslöser:** Route `ordermatrix/matrix;commercialMode=true` (Menü „Werbeartikel“ bei `showPromotionItems`; [header.component.html L41–L47](../../app/header/header.component.html#L41)).
- **Ablauf:** `commercialMode = params['commercialMode'] === 'true'` → `loadMatrix(false, true)` → API mit Katalog 0 / Gruppe 0 ([matrix.component.ts L277–L286](../../app/ordermatrix/matrix/matrix.component.ts#L277), [ordermatrix.service.ts L140–L149](../../app/ordermatrix/shared/ordermatrix.service.ts#L140)).
- **Unterschiede:** keine Breadcrumb, kein Gruppen-Dropdown, Buttons „Speichern und verlassen“ bzw. bei Paging „Speichern und nächste Gruppe“ + Seitenauswahl ([divsmatrix.html L73–L95](../../app/ordermatrix/matrix/divsmatrix.html#L73)); keine Katalogliste (`catalogs` ist `undefined`), daher keine Ermittlung der nächsten Gruppe ([matrix.component.ts L426–L428](../../app/ordermatrix/matrix/matrix.component.ts#L426)).

### M-F18 Sonderverkauf (Kostenstellen-Kataloge)
- **Auslöser:** `ordermatrix-view/2` (siehe [03-katalog.md](./03-katalog.md) K-F02).
- **Unterschiede:** IDs aus `actCatalogWithCostCentergId`/`actCatalogWithCostCenterGroupId` ([matrix.component.ts L374–L377](../../app/ordermatrix/matrix/matrix.component.ts#L374)); Spalte Dispo zeigt `inventoryQuantity` (verfügbare Menge) ([divsmatrix.html L249–L251](../../app/ordermatrix/matrix/divsmatrix.html#L249)). Annahme: HTTP 400 „Verfügbare Menge ist nicht ausreichend“ betrifft vor allem diesen Modus.

### M-F19 Filter „Eigene/Alle Artikel“ und Suche in der Matrix
- **Eigene/Alle Artikel:** Links „Alle Artikel(n)“ / „Eigene Artikel(n)“ (hart codiert), nur sichtbar, wenn sich die Zahlen unterscheiden und nicht im Bearbeitungsmodus ([divsmatrix.html L132–L140](../../app/ordermatrix/matrix/divsmatrix.html#L132)). Zähler: alle Artikel bzw. Artikel mit `isActive` ([matrix.component.ts L900–L920](../../app/ordermatrix/matrix/matrix.component.ts#L900)).
- **`showAll` = Bearbeitungsmodus ODER „Alle Artikel“ ODER Suchbegriff nicht leer** ([L922–L925](../../app/ordermatrix/matrix/matrix.component.ts#L922)); damit filtern `groupIsActiveFilter` (Gruppe nur mit mind. einem aktiven Artikel) und `itemIsActiveFilter` ([divsmatrix.html L213](../../app/ordermatrix/matrix/divsmatrix.html#L213), [L219](../../app/ordermatrix/matrix/divsmatrix.html#L219)).
- **Suche:** Feld + Button „Suche“; Enter oder Klick setzt `catalogService.searchString` ([L103–L120](../../app/ordermatrix/matrix/divsmatrix.html#L103), [matrix.component.ts L572–L574](../../app/ordermatrix/matrix/matrix.component.ts#L572)). Filter über `search`-Pipe auf `itemId`, `desc1`–`desc5`: numerischer Begriff > 0 → exakte Artikelnummer, sonst Regex (Groß-/Kleinschreibung egal) ([search.pipe.ts L57–L81](../../app/shared/search.pipe.ts#L57)). Der Suchbegriff wird auch von außen gesetzt (`CATALOGSEARCH` aus Suche/Warenkorb) und bei Gruppenwechsel geleert.

### M-F20 Bearbeitungsmodus (Sortiment/Sichtbarkeit)
- **Auslöser:** Zahnrad-Symbol im Tabellenkopf ([divsmatrix.html L181–L185](../../app/ordermatrix/matrix/divsmatrix.html#L181)).
- **Ablauf:** Im Bearbeitungsmodus werden alle Artikel gezeigt (`showAll`), Eingabefelder durch Anzeige ersetzt ([L287](../../app/ordermatrix/matrix/divsmatrix.html#L287)), Wochen-/Gruppenauswahl gesperrt und Speichern/Suche-Umschalter ausgeblendet; erste Spalte zeigt ✓ (aktiv) bzw. ✗ ([L226–L233](../../app/ordermatrix/matrix/divsmatrix.html#L226)); inaktive Zeilen erhalten `itemInactive`.
  - Klick auf Zeile → `toggleActive`: `isActive` umschalten, Katalogbaum aktualisieren (`VISIBILITY_CHANGE`), `PUT catalogs/setvisibility/` ([matrix.component.ts L857–L866](../../app/ordermatrix/matrix/matrix.component.ts#L857)).
  - Klick auf Gruppenüberschrift → `toggleGroup`: ist mind. ein Artikel aktiv → alle inaktiv, sonst alle aktiv; `PUT catalogs/setvisibilitygroup/` ([L872–L894](../../app/ordermatrix/matrix/matrix.component.ts#L872)).
- Details zu API und Fehlerbehandlung: [03-katalog.md](./03-katalog.md) K-F11.

### M-F21 Aktionen / Sonderpreise und letzte Zeile
- **`isSpecialPrice(day, item)`** liefert die Farben (`colour`) aller Aktionen mit `from <= Tag <= until` (Vergleich nach `setHours(0,0,0)`) ([ordermatrix.service.ts L424–L440](../../app/ordermatrix/shared/ordermatrix.service.ts#L424)).
- **`borderColorDirective`** zeichnet bei `showLastRow` einen 4 px hohen Farbbalken am unteren Zellrand; bei mehreren Aktionen als Gradient mit gleich großen Farbanteilen ([colorDirective.ts L22–L54](../../app/ordermatrix/shared/colorDirective.ts#L22)). Wird nur in `ngOnInit` berechnet.
- **Legende** in Zeile 3: farbiger Punkt (`textColorDirective`, 8 × 8 px, rund, [textColorDirective.ts L15–L22](../../app/ordermatrix/shared/textColorDirective.ts#L15)) + `promotion.text` ([divsmatrix.html L381–L391](../../app/ordermatrix/matrix/divsmatrix.html#L381)). Breite = `daysToShow · 38 px` (Bildschirm) bzw. `· 23 pt` (Druck) ([L380](../../app/ordermatrix/matrix/divsmatrix.html#L380), [L396](../../app/ordermatrix/matrix/divsmatrix.html#L396)).
- Enum `PromotionColour` (Green/Yellow/Blue/Red) ist definiert, aber ungenutzt – `colour` ist ein CSS-Farbwert-String ([promotion.model.ts L1–L13](../../app/ordermatrix/shared/promotion.model.ts#L1)).

### M-F22 Bestellfrist: „letzte Chance“ und Countdown
- **Letzte Chance:** Zelle grün bei `itemSettings[day].isLastChance` (M-F03). `orderDateTimeTill` wird geladen ([ordermatrix.service.ts L258](../../app/ordermatrix/shared/ordermatrix.service.ts#L258)), im aktiven Template aber **nicht** angezeigt (nur in ungenutzter `matrixinput`, [matrixinput.component.ts L26–L29](../../app/ordermatrix/matrixinput/matrixinput.component.ts#L26)).
- **Countdown (`showMinOrderDate`):** „Ihre Bestellung endet in“ + `minOrderDateTime` der aktuellen Gruppe über Pipe `minorderdate` (Format siehe [03-katalog.md](./03-katalog.md) K-F12) ([divsmatrix.html L148–L166](../../app/ordermatrix/matrix/divsmatrix.html#L148)).

### M-F23 Kompaktmatrix (`showCompactMatrix`, `matrix-wolf`)
- **Ablauf:** Laden über `getordermatrix2` (Annahme: reduzierte Datenmenge); Darstellung mit **einer** Zeile je Artikel: Nummer, Bezeichnung (+ Host-Nr.), Einheit; Tageszellen: editierbar → Eingabe/Auswahl wie M-F04, sonst bestellte Mengen aus `orderItems` inkl. `(andere Gruppen)` ([matrix-wolf.component.html L42–L138](../../app/ordermatrix/matrix/matrix-wolf.component.html#L42)). Keine Preise, Aktionen, Dispo, letzte Zeile.
- Ereignisse an die Matrix: `currentItemChanged` → `toggleActiveChanged`, `toggleGroupChanged`; `changedGroups` wird als Referenz übergeben und direkt befüllt ([matrix-wolf.component.ts L18–L61](../../app/ordermatrix/matrix/matrix-wolf.component.ts#L18), [divsmatrix.html L418–L428](../../app/ordermatrix/matrix/divsmatrix.html#L418)).

### M-F24 Zurück-Navigation
- **Auslöser:** Button „Zurück“ (hart codiert, nur bei `hideBreadCrumbsInMatrix`) ([divsmatrix.html L23–L27](../../app/ordermatrix/matrix/divsmatrix.html#L23)).
- **Ablauf:** ohne Änderungen → `catalogService.navigateBack`; sonst Rückfrage `UnsavedChanges`, bei OK verwerfen und zurück ([matrix.component.ts L949–L964](../../app/ordermatrix/matrix/matrix.component.ts#L949)).

### M-F25 Druck
- **Auslöser:** Komponente `<print [section]="'matrixtable'">` in der Navigationsleiste ([divsmatrix.html L96–L97](../../app/ordermatrix/matrix/divsmatrix.html#L96)); `sectionChange` ist ein No-Op ([matrix.component.ts L547–L549](../../app/ordermatrix/matrix/matrix.component.ts#L547)).
- Druck-CSS: Eingaben ausgeblendet, Werte als Text (`.print`/`.noprint`), Seitenumbruchregeln ([matrix.component.css L693–L723](../../app/ordermatrix/matrix/matrix.component.css#L693)). Details: Druckmodul (Specs 4.13).

### M-F26 BI-/Statistik-Aufruf je Artikel (deaktiviert)
- Die Artikelnummer ist als Link gestaltet und ruft `loadReport(itemId)` auf ([divsmatrix.html L239–L241](../../app/ordermatrix/matrix/divsmatrix.html#L239)); die Methode ist leer, der Aufruf von `analysisCallService.loadReport` auskommentiert („TODO NEH 07.05.20 der Parameter muss noch auf dem BI Server angepasst werden“) ([matrix.component.ts L558–L562](../../app/ordermatrix/matrix/matrix.component.ts#L558)). Ladeanzeige `isLoadingLink` (Key `LoadingAnalysisLink` fehlt in i18n) ist noch verdrahtet ([L294–L296](../../app/ordermatrix/matrix/matrix.component.ts#L294), [divsmatrix.html L12–L16](../../app/ordermatrix/matrix/divsmatrix.html#L12)). Die Statistik-Ansicht (`openStatisticView`) ist auskommentiert ([L935–L946](../../app/ordermatrix/matrix/matrix.component.ts#L935)), siehe [06-statistik.md](./06-statistik.md).

### M-F27 Lade-, Speicher- und Leeranzeigen
- Laden: Spinner + „Daten werden geladen!“ (`LoadingData`) ([divsmatrix.html L501–L504](../../app/ordermatrix/matrix/divsmatrix.html#L501)); Matrix ist währenddessen ausgeblendet ([L1–L2](../../app/ordermatrix/matrix/divsmatrix.html#L1)).
- Speichern: Bootstrap-Modal „Daten werden gespeichert...“ ([L506–L508](../../app/ordermatrix/matrix/divsmatrix.html#L506)).
- Keine Daten: „Keine Daten gefunden“ (hart codiert), nur wenn weder Kataloge noch Matrix vorhanden ([L513–L516](../../app/ordermatrix/matrix/divsmatrix.html#L513)).
- Feld `error` wird angezeigt ([L143–L146](../../app/ordermatrix/matrix/divsmatrix.html#L143)), aber nur zurückgesetzt, nie gesetzt (die Fehlerausgabe `showError` ist auskommentiert, [matrix.component.ts L776–L804](../../app/ordermatrix/matrix/matrix.component.ts#L776)).

## 4. Datenmodelle

**MatrixHead** ([matrixhead.model.ts](../../app/ordermatrix/shared/matrixhead.model.ts#L4))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `startDate` | Date | erster angezeigter Tag |
| `days` | number | Anzahl Tagesspalten |
| `matrixNavigation` | MatrixWeeks[] | Wochen-Buttons |
| `groups` | MatrixGroup[] | Gruppenblöcke |

**MatrixGroup** ([matrixgroup.model.ts](../../app/ordermatrix/shared/matrixgroup.model.ts#L3)): `catalogId`, `catalogGroupId`, `catalogGroupDescription`, `catalogGroupDescription2`, `items: MatrixItem[]`, `costCenterId` (nicht gemappt).

**MatrixItem** ([matrixitem.model.ts](../../app/ordermatrix/shared/matrixitem.model.ts#L3))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `itemId` | number | Artikelnummer |
| `desc1`–`desc5` | string | Bezeichnungszeilen (`desc5` = PLU in Zeile 2) |
| `itemHostNo` | string | Host-Artikelnummer (`showItemHostNo`) |
| `unit` | string | Einheit |
| `margin`, `procurementPrice`, `salesPrice` | string | Marge, EK, VK (Zeile 3, vom Server formatiert) |
| `featureDesc` | string | Merkmal (Zeile 3) |
| `hasMiscFlag` | boolean | gelbe Markierung PLU |
| `hasSpecialPrice`, `specialPriceDateFrom/Till` | boolean / Date | geladen, ungenutzt |
| `catalogGroupId` | number | Gruppe des Artikels (für Speichern) |
| `isActive` | boolean | gehört zum eigenen Sortiment |
| `inventoryQuantity` | number | Dispo/verfügbare Menge (Sonderverkauf) |
| `itemSettings` | MatrixDayItem[] (roh) | je Tag `isEditable`, `isLastChance` – steuert Editierbarkeit |
| `offerItems` | MatrixDayItem[] | Erfassungszellen (`quantity`, `firstQuantity`) |
| `orderItems` | MatrixDayItem[] | bereits bestellte Mengen (`quantity`, `otherGroupQuantity`) |
| `promotions` | Promotion[] | Aktionen |
| `texts` | string[] | nur in Bedingung genutzt |
| `itemDesc` | string[] | ungenutzt |

**MatrixDayItem** ([matrixdayitem.model.ts](../../app/ordermatrix/shared/matrixdayitem.model.ts#L1))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `dayIndex` | number | 0-basierter Tagesindex ab `startDate` |
| `quantity` | number | gespeicherte Menge (Server) |
| `newQuantity` | number \| string | erfasste Menge (Client) |
| `firstQuantity` | number | Erstmenge (Anzeige deaktiviert) |
| `otherGroupQuantity` | number | Menge in anderen Gruppen |
| `isEditable`, `isLastChance` | boolean | Editierbarkeit, letzte Bestellmöglichkeit |
| `orderDateTimeTill` | Date | Bestellfrist (ungenutzt) |
| `hasChanged` | boolean | Zelle geändert |
| `selectState` | boolean | Auswahlliste → Textfeld (nach „+10“) |
| `isSpecialPrice` | boolean | ungenutzt |
| `mtxQuantity` | Getter/Setter | Mengenlogik, siehe M-F04 |

**MatrixDay** ([matrixday.model.ts](../../app/ordermatrix/shared/matrixday.model.ts#L1)): `dayIndex`, `isWeekend`, `date`.

**MatrixWeeks** ([matrixweeks.model.ts](../../app/ordermatrix/shared/matrixweeks.model.ts#L1)): `calendarWeek` (string), `startDate`, `weeksToShow`, `daysToShow`.

**OrderItem** (Speicher-Body, [orderitem.model.ts](../../app/ordermatrix/shared/orderitem.model.ts#L1)): `itemId`, `quantity`, `date` (UTC-Mitternacht des Liefertags), `catalogId`, `catalogGroupId`.

**ImportResult** ([import-result.model.ts](../../app/ordermatrix/shared/import-result.model.ts#L1)): `state: ImportState` (`Ok = 0`, `OrderRhythmError = 1`, `ImportError = 2`), `errorText`. Hinweis: `ImportState` ist das **Ergebnis des Speicherns**, keine eigenständige Importfunktion (vgl. Specs M-13).

**Promotion** ([promotion.model.ts](../../app/ordermatrix/shared/promotion.model.ts#L8)): `from`, `until`, `textKey` (nicht gemappt), `text`, `colour`.

**SaveMode** ([save-mode-enum.ts](../../app/ordermatrix/matrix/save-mode-enum.ts#L1)): `SaveOnly = 0`, `SaveAndNext = 1`, `SaveAndExit = 2`.

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET | `ordermatrix/getordermatrix/{addr}/{catalogId}/{groupId}/{yyyy-MM-dd}/{days}` | Aktionsmodus: Katalog/Gruppe = 0 | `MatrixHead` (roh) | M-F01 ([L173](../../app/ordermatrix/shared/ordermatrix.service.ts#L173)) |
| GET | `ordermatrix/getordermatrix2/{…gleich…}` | bei `showCompactMatrix` | `MatrixHead` | M-F01, M-F23 ([L171](../../app/ordermatrix/shared/ordermatrix.service.ts#L171)) |
| GET | `ordermatrix/getordermatrixforitem/{addr}/{cat}/{grp}/{itemId}/{yyyy-MM-dd}/{days}` | Einzelartikel | `MatrixHead` | K-F10 ([L168](../../app/ordermatrix/shared/ordermatrix.service.ts#L168)) |
| POST | `ordermatrix/save?addressId={addr}` | Body `OrderItem[]` | `ImportResult` | M-F09–M-F15 ([L312](../../app/ordermatrix/shared/ordermatrix.service.ts#L312)) |
| GET | `ordermatrix/calendarweeks/{addr}` | – | `MatrixWeeks[]` | M-F07 ([L369](../../app/ordermatrix/shared/ordermatrix.service.ts#L369)) |
| PUT | `ordermatrix/setorderdeadline/{addr}/{cat}/{grp}/{yyyy-MM-dd}` | Body `null` | – | M-F15 ([L399](../../app/ordermatrix/shared/ordermatrix.service.ts#L399)) |
| GET | `admin/dwhcheck/createGuid/` | – | GUID (JSON-String) | M-F14 ([L378](../../app/ordermatrix/shared/ordermatrix.service.ts#L378)) |
| GET | `admin/dwhcheck/checkAndDeleteGuid?guid={guid}` | GUID | 2xx wenn im DWH | M-F14 ([L386](../../app/ordermatrix/shared/ordermatrix.service.ts#L386)) |
| PUT | `catalogs/setvisibility/`, `catalogs/setvisibilitygroup/` | `Visibility`/`Visibility[]` | – | M-F20 (siehe K) |
| GET | Warenkorb laden (`BasketService.loadBasket`) | Adresse | – | nach Speichern ([matrix.component.ts L584](../../app/ordermatrix/matrix/matrix.component.ts#L584), [L673](../../app/ordermatrix/matrix/matrix.component.ts#L673)); siehe Modul W |

## 6. Zustände und Fehlerbehandlung

| Zustand | Ist | Soll (Neuentwicklung) |
|---------|-----|------------------------|
| Laden | Matrix ausgeblendet, Spinner-Text | `MatProgressBar` über der Tabelle; vorherige Matrix bleibt sichtbar (abgedimmt), um Layoutsprünge zu vermeiden |
| Leer / keine Matrix | automatischer Sprung zur nächsten Gruppe (M-F01) | Hinweis „Für diese Gruppe sind keine Artikel bestellbar“ mit Button „Nächste Gruppe“; **kein** automatischer Sprung |
| Ladefehler | wie leer (Sprung) | Snackbar + Wiederholen; kein Sprung |
| Speichern | Modal „Daten werden gespeichert...“ | Buttons deaktiviert + Fortschrittsanzeige; Eingaben gesperrt (`inert`) |
| Speichern erfolgreich | Toast „Speichern war erfolgreich“, DWH-Check, Neuladen | Snackbar; Zellen unmarkiert; DWH-Check mit Timeout (z. B. 30 s) und Hinweis bei Überschreitung |
| Speichern `state` 1/2 | Toast mit Text; bei Wochenwechsel wird trotzdem gewechselt | Snackbar (persistent bis Schließen); Änderungen bleiben markiert; **kein** Wechsel |
| HTTP 400/405/500 | Toast, nach 2 s Neuladen (Eingaben verloren) | Snackbar mit Originaltext (i18n); betroffene Artikel bei 405 markieren; Eingaben bleiben erhalten, Neuladen nur auf Benutzerwunsch |
| Ungespeicherte Änderungen | `window.confirm` | `MatDialog` (Verwerfen / Speichern / Abbrechen) über funktionalen `CanDeactivateFn` |
| Offline (PWA) | – | Speichern-Button deaktiviert, Banner „Offline – Änderungen können nicht gespeichert werden“; erfasste Werte bleiben im Speicher (keine Offline-Persistenz, PWA-9) |

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| M-D01 | M | `MatrixStore` (Injectable, Signals): `head`, `days` (computed aus `startDate`/`days`), `cells` als normalisierte Map `itemId:dayIndex → {quantity, newQuantity, editable, lastChance, ordered, otherGroupQty}`, `changedCells` (computed), `hasChanges` (computed), `selectedWeek`, `selectedNextGroupId`, `editMode`, `showAll`, `searchTerm`, `tabletMode`. Kein Zustand im Template, keine Nebeneffekte in Getter-/Template-Funktionen (`findItem`). | M-1, M-F01–M-F04 |
| M-D02 | M | Mapping der API-Antwort in einer reinen Funktion `mapMatrixHead(json)` (Unit-Tests); fehlende Tageseinträge werden beim Mapping einmalig ergänzt. | M-1, M-F01 |
| M-D03 | M | Datumsfunktionen zentral: `toApiDate(d) = yyyy-MM-dd` des lokalen Kalendertags (Pfadparameter), `toOrderDate(start, dayIndex)` = UTC-Mitternacht des Liefertags als ISO-String (kompatibel zu `OrderItem.date`). Berechnung ausschließlich mit Datumsteilen, unabhängig von der Browser-Zeitzone (Tests für UTC−5, UTC+1, UTC+14 und Monats-/Jahreswechsel). | M-F01, M-F11 |
| M-D04 | M | Mengenlogik als reine Funktion mit identischer Semantik zum Altsystem bezüglich gespeicherter Werte: leer/0 bei `quantity = 0` → keine Änderung; Eingabe = gespeicherte Menge → **keine** Änderung (Abweichung zum Altsystem, dort Änderung); leer bei `quantity > 0` → Änderung auf 0. Nur ganze Zahlen 0–99999 (`^[0-9]{1,5}$`); ungültige Eingabe → `mat-error`, Speichern gesperrt bis korrigiert (M-16). | M-2, M-16, M-F04 |
| M-D05 | M | Erfassungszelle als eigene Komponente mit `<input matInput type="text" inputmode="numeric" pattern="[0-9]*" enterkeyhint="next" autocomplete="off">`, Mindestgröße 44 × 44 px auf Touch (`@media (pointer: coarse)`), Warnhervorhebung > 9 (`mtxwarn`-Äquivalent, Farbe aus Theme). | M-2, RS-3, RS-4 |
| M-D06 | S | „Tabletmodus“ (bisher Auswahlliste 0–9/+10) wird ersetzt durch Stepper-Buttons (−/+) neben dem Feld; Einstellung bleibt pro Gerät in `localStorage['matrix-combobox']` gespeichert (Kompatibilität). | M-2, M-F04 |
| M-D07 | M | Tastaturbedienung ohne jQuery als ARIA-Grid (`role="grid"`, Roving-Tabindex): Pfeiltasten bewegen den Fokus zellweise (mit `preventDefault`), Enter → gleiche Spalte nächste Zeile (bzw. erste editierbare Zelle der nächsten Zeile wie Ist), Tab verlässt das Grid. Handler nur am Grid-Element, keine globalen Listener. | M-F05, WCAG |
| M-D08 | M | Wochennavigation als `mat-button-toggle-group` (Wochen aus `matrixNavigation`), Kalenderwochen-Auswahl als `mat-select` (bei `showCalendarWeekCombobox`) mit Label „KW n: Datum–Datum“ (Intl `formatRange`), Sortierung nach `startDate` statt KW-Nummer. | M-3, M-F06, M-F07 |
| M-D09 | M | Wochenwechsel mit Änderungen: Verhalten wie Ist = automatisches Speichern; bei `state ≠ 0` oder HTTP-Fehler **kein** Wechsel und Eingaben bleiben erhalten. | M-3, M-5, M-F06 |
| M-D10 | M | Gruppenauswahl als `mat-select` (Optionen = Geschwistergruppen gemäß Filter, Vorbelegung nächste Gruppe), Button „Speichern und nächste Gruppe“; „Speichern“ bei `saveWithoutShowingNextGroup`; „Speichern und verlassen“ im Aktionsmodus mit Ziel Warenkorb bzw. Katalog (`showBasketButton`). Doppelklick-Schutz über `saving`-Signal. | M-4, M-5, M-F08–M-F10 |
| M-D11 | M | Speichern sendet nur geänderte Zellen (`OrderItem[]`); Antwort-/Fehlerbehandlung exakt nach Tabelle M-F13 mit übersetzbaren Texten (neue i18n-Keys, deutsche Originaltexte als `de_DE`). Unbekannte Statuscodes → generischer Fehlertext. | M-5, M-16, M-F13 |
| M-D12 | M | DWH-Abgleich (`createGuid` → `checkAndDeleteGuid`) als Polling mit Intervall 1 s und Timeout (konfigurierbar, Default 30 s); danach Neuladen. Bei Timeout Snackbar „Daten werden noch verarbeitet“ + Button „Neu laden“. | M-5, M-F14 |
| M-D13 | M | `CanDeactivateFn` für alle Matrix-Routen (Bestell-, Sonderverkauf- und Aktionsmodus) auf Basis `store.hasChanges()`; zusätzlich `beforeunload`-Hinweis bei Reload/Tab schließen; Rückfrage per `MatDialog`. Gleiche Prüfung bei Breadcrumb, Zurück, Gruppen- und Adresswechsel. | M-6, M-F12 |
| M-D14 | M | Heute-Hervorhebung (Klasse + Theme-Farbe + `aria-current="date"` im Spaltenkopf); Wochenende, letzte Chance (`isLastChance`) und Aktionen farblich **und** per Symbol/Tooltip unterscheidbar (nicht nur Farbe). `orderDateTimeTill` als Tooltip (`matTooltip`) bzw. Langdruck auf Touch. | M-7, M-F02, M-F21, M-F22 |
| M-D15 | M | Countdown „Ihre Bestellung endet in“ (`showMinOrderDate`) und Button „Bestellung abschließen“ (`showSetDeadlineButton`) gemäß M-F15; Ermittlung heute/morgen über echtes Datum (nicht Tag des Monats). | M-8, M-F15, M-F22 |
| M-D16 | M | Anzeige `itemHostNo` bei `showItemHostNo`; Zeile 3 (Marge, EK, VK, Merkmal, Aktionslegende) bei `showLastRow`; Dispo (`inventoryQuantity`) im Sonderverkauf. | M-10, M-F03, M-F18 |
| M-D17 | S | Kompaktmatrix (`showCompactMatrix`) als Variante derselben Grid-Komponente (Input `compact`), nicht als Kopie; Endpunkt `getordermatrix2`. | M-11, M-F23 |
| M-D18 | S | Suche in der Matrix (`mat-form-field` mit Such-Icon, Filter bei Eingabe mit 300 ms Entprellung), Escaping des Suchbegriffs; Artikelnummer exakt, Text enthält. | M-12, M-F19 |
| M-D19 | M | Filter „Eigene/Alle Artikel“ als `mat-button-toggle-group` mit Zählern; Bearbeitungsmodus als `mat-slide-toggle` „Sortiment bearbeiten“ (statt Zahnrad), Zeilen dann mit `mat-checkbox`. | K-3, M-F19, M-F20 |
| M-D20 | M | Aktionsartikel (`commercialMode`, Katalog/Gruppe 0) und Sonderverkauf (`isOrderCatalog = false`) als Routen-Daten derselben Matrix-Komponente; alte URLs (`matrix;commercialMode=true`, `ordermatrix-view/2`) leiten weiter. | M-14, M-F17, M-F18 |
| M-D21 | S | Paging (`pagedMatrixMaxItems > 0`) mit `mat-paginator`-ähnlicher Seitenauswahl; Seiten werden nach aktiven Artikeln gebildet, ganze Gruppen bleiben zusammen; Seitenliste wird bei jedem Laden neu berechnet. Für große Matrizen zusätzlich `cdk-virtual-scroll-viewport` (≥ 500 Artikel flüssig, Specs 7). | K-5, M-F16 |
| M-D22 | S | Druckansicht über `@media print` (CSS): Eingaben als Werte, Kopfzeile je Seite wiederholen; auf Smartphone druckbare Liste. | M-15, M-F25 |
| M-D23 | K | BI-Report je Artikel (Artikelnummer-Link) nur, wenn freigegeben; bis dahin kein Link-Styling. | M-F26 |
| M-D24 | M | Deep-Link `?catalogId&catalogGroupId&date` (Datum ISO `yyyy-MM-dd`; zusätzlich Altformat `dd.MM.yyyy` akzeptieren) öffnet Gruppe und passende Woche. | M-F01, Abschnitt 2.2 |
| M-D25 | M | Nur CSS (aus `matrix.component.css` übernehmen, SCSS-Dateien entfallen); Layout per CSS Grid mit `position: sticky` für Kopfzeile und Artikelspalte. | 3.3, RS-4 |
| M-D26 | M | Unit-Tests: Mengenlogik, `GetChangedItems`-Äquivalent, Datumsfunktionen, `isSpecialPrice`, Paging-Berechnung, Speicher-Antwortzuordnung, Guards. | Specs 9.9 |

**Framework-Bausteine:** `@csb/ui/data` (`csb-sticky-grid`), `@csb/ui/forms` (`csbNumericInput`, `csb-week-field`, `csb-select`), `@csb/ui/actions` (`csb-action-bar` für die Speichermodi), `@csb/ui/overlay` (`ConfirmDialogService`), `@csb/ui/display` (`csb-status-chip`), `@csb/ui/layout` (`csb-page`), `@csb/core` (`unsavedChangesGuard`, `UnsavedChangesService`), `@csb/i18n` (`csbDate`, Datum ohne Zeitzonenversatz), `@csb/notifications`, `@csb/print`. Matrixlogik, Berechnungen und Speicherergebnis-Auswertung bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|---------------------|----------------------|-----------------------|
| Werkzeugleiste (Woche, Gruppe, Speichern) | eine Zeile über der Matrix, Buttons mit Text | zwei Zeilen; Wochen als scrollbare Toggle-Leiste | Woche und Gruppe als `mat-select` im Kopf; Speichern-Aktionen in einer **fixierten unteren Aktionsleiste** (`position: sticky; bottom: 0`, Safe-Area-Insets) mit Primärbutton „Speichern & weiter“ und Menü (⋮) für „Speichern“, „Bestellung abschließen“, „Drucken“ |
| Matrix-Kopf | sticky oben | sticky oben | sticky oben, Tagesköpfe kompakt („Mo 5.1.“) |
| Artikelspalte | vollständige Bezeichnung (desc1–5), Nr., Einheit, Dispo | sticky links, Breite ≈ 40 %, Bezeichnung zweizeilig gekürzt (`line-clamp`) | sticky links, Breite ≈ 45 %, Nr. + desc1 + Einheit; Details (desc2–5, Host-Nr., Preise, Aktionen) per Tippen in `MatBottomSheet` |
| Tagesspalten | alle Tage sichtbar | horizontal scrollbar innerhalb der Matrix (`overflow-x: auto`, `scroll-snap-type: x mandatory`) | **Tagesansicht** als Standard: Tagesumschalter (Chips/Tabs „Mo 5.1.“ … mit Wischgeste) zeigt 1 Tag (Hochformat) bzw. 3 Tage (Querformat); Umschaltung „Woche“ zeigt alle Tage horizontal scrollbar wie Tablet |
| Zeile 1 (bestellte Mengen) | eigene Zeile | eigene Zeile | als kleine Zusatzinfo unter dem Eingabefeld („bestellt: 5 (2)“) |
| Zeile 3 (Preise/Aktionen) | bei `showLastRow` sichtbar | sichtbar, kompakt | nur im Detail-Sheet; Aktionsfarbe als Balken am Zellrand bleibt |
| Eingabefeld | 38 px breit (wie Ist), Tastatur-Grid | ≥ 44 × 44 px, `inputmode="numeric"` | ≥ 48 × 48 px, `inputmode="numeric"`, `enterkeyhint="next"`; optional Stepper −/+ (Tabletmodus) |
| Filter/Suche | Suchfeld + Toggle in einer Zeile | dito | Suche über Such-Icon (ausklappbar), Filter als Chip-Leiste |
| Bearbeitungsmodus | Zahnrad → Slide-Toggle | dito | Slide-Toggle im Menü; Zeilen mit großer Checkbox |
| Dialoge (ungespeicherte Änderungen) | `MatDialog` zentriert | dito | Vollbild (RS-5) |

Zusätzliche Regeln:
- Kein horizontales Scrollen der Seite, nur innerhalb des Matrix-Containers (RS-1).
- Bei geöffneter Bildschirmtastatur bleibt die fokussierte Zelle sichtbar (`scrollIntoView({block: 'nearest'})`), die Aktionsleiste wird ausgeblendet (`visualViewport`).
- Die Tagesansicht nutzt dieselben Store-Daten; Wechsel der Ansicht verwirft keine Eingaben.
- Breakpoint-Ermittlung über `BreakpointObserver` (CDK) als Signal (`toSignal`).

## 9. Abnahmekriterien

1. Matrix lädt für Bestellkatalog, Sonderverkauf und Aktionsartikel mit den Endpunkten aus Abschnitt 5; das Startdatum wird als lokales `yyyy-MM-dd` gesendet (Test mit Browser-Zeitzone UTC−5 und UTC+1).
2. Nur geänderte Zellen werden gesendet; `OrderItem.date` entspricht dem Liefertag (UTC-Mitternacht) auch über Monats- und Jahresgrenzen.
3. Wiedereingabe der gespeicherten Menge erzeugt keine Änderung; Leeren einer gespeicherten Menge sendet `quantity = 0`.
4. Ungültige Eingaben (Buchstaben, negativ, Dezimal, > 5 Stellen) werden markiert und verhindern das Speichern.
5. Jeder Fall aus M-F13 (`state` 0/1/2, HTTP 400/405/500, sonstige) erzeugt die zugeordnete Meldung; nach erfolgreichem Speichern sind alle Zellen unmarkiert.
6. Bei `state ≠ 0` oder HTTP-Fehler bleiben die Eingaben erhalten und es erfolgt kein Wochen-/Gruppenwechsel.
7. „Speichern und nächste Gruppe“ öffnet die im Dropdown gewählte Gruppe; nach der letzten Gruppe die erste; „Speichern“ bleibt in der Gruppe; „Speichern und verlassen“ führt zum Warenkorb bzw. Katalog gemäß `showBasketButton`.
8. Verlassen der Matrix (Route, Breadcrumb, Zurück, Adresswechsel, Reload) mit ungespeicherten Änderungen fragt nach – auch im Sonderverkauf.
9. Heutiger Tag, Wochenende, letzte Chance und Aktionen sind visuell und für Screenreader unterscheidbar.
10. Tastatur: Pfeiltasten und Enter bewegen den Fokus wie in M-D07; Buttons außerhalb der Matrix bleiben per Enter/Leertaste bedienbar.
11. Alle Flags aus Abschnitt 2.3 wirken wie beschrieben (je Flag ein Test).
12. Smartphone (360 px): Tagesansicht, Zahlentastatur, sticky Artikelspalte und Aktionsleiste funktionieren; keine horizontale Seiten-Scrollbar.
13. Matrix mit 500 Artikeln × 14 Tagen scrollt flüssig (INP < 200 ms).
14. DWH-Abgleich bricht nach Timeout ab und zeigt einen Hinweis.

## 10. Auffälligkeiten im Altcode

**Bugs**
1. **`exit` wird nie zurückgesetzt:** Nach einmaligem „Speichern“ (SaveOnly) bzw. „Speichern und verlassen“ liefert `hasChanges()` bis zum nächsten `ngOnInit` immer `false` – spätere Änderungen werden beim Verlassen **nicht** mehr abgefragt ([matrix.component.ts L676](../../app/ordermatrix/matrix/matrix.component.ts#L676), [L816–L818](../../app/ordermatrix/matrix/matrix.component.ts#L816)).
2. **Guard im Sonderverkauf wirkungslos:** `MatrixCanDeactivateGuard` prüft `currentCatalogGroup`/`actCatalogId` der Bestellkataloge, nicht der Kostenstellen-Kataloge ([matrixcandeactivate.guard.ts L13](../../app/ordermatrix/matrixcandeactivate.guard.ts#L13)).
3. **Globaler Keydown-Handler:** `$(document).unbind('keydown')` entfernt fremde Handler; `preventDefault()` auf allen fokussierten `a`/`button` blockiert die Tastaturbedienung von Buttons **anwendungsweit**, auch nach Verlassen der Matrix (kein Abmelden in `ngOnDestroy`) ([L159–L173](../../app/ordermatrix/matrix/matrix.component.ts#L159)).
4. **Mengen-Setter:** strikter Vergleich Zahl vs. String → jede Eingabe gilt als Änderung; geleertes Feld ergibt `parseInt('') = NaN`, das nur in `saveAndNext` zu 0 korrigiert wird – `saveAndNextWeek` und `setOrdermatrixdeadline` senden `NaN` (→ `null` im JSON) ([matrixdayitem.model.ts L32–L44](../../app/ordermatrix/shared/matrixdayitem.model.ts#L32), [matrix.component.ts L603](../../app/ordermatrix/matrix/matrix.component.ts#L603), [L577](../../app/ordermatrix/matrix/matrix.component.ts#L577), [L520](../../app/ordermatrix/matrix/matrix.component.ts#L520)).
5. **Zeitzonenfehler beim Speicherdatum:** `setUTCDate(tmpDate.getDate() + dayIndex)` mischt lokales `getDate()` mit UTC – westlich von UTC (z. B. Amerika) wird ein Tag zu früh gespeichert ([L753–L757](../../app/ordermatrix/matrix/matrix.component.ts#L753); gleich in [search-matrix.component.ts L107–L111](../../app/ordermatrix/itemsearch/search-matrix.component.ts#L107)).
6. **Heute/Morgen nur über Tag des Monats:** `findItem` und `compareDates` vergleichen `getDate()`; am Monatsende wird „morgen“ nie erkannt, Sortierung über Monatsgrenzen falsch ([ordermatrix.service.ts L454](../../app/ordermatrix/shared/ordermatrix.service.ts#L454), [matrix.component.ts L543–L546](../../app/ordermatrix/matrix/matrix.component.ts#L543)).
7. **Wochenwechsel trotz Speicherfehler (`state` 1/2)** und Verlust der Eingaben durch automatisches Neuladen nach 2 s bei HTTP-Fehlern ([L580–L590](../../app/ordermatrix/matrix/matrix.component.ts#L580)).
8. **Fehler beim Laden → automatischer Sprung zur nächsten Gruppe** ohne Meldung; bei dauerhaftem Serverfehler Endlosschleife über alle Gruppen möglich ([L269–L274](../../app/ordermatrix/matrix/matrix.component.ts#L269)). `catch` gibt `null` statt Observable zurück ([ordermatrix.service.ts L295–L300](../../app/ordermatrix/shared/ordermatrix.service.ts#L295)).
9. **DWH-Polling ohne Abbruch** (`retryWhen(errors => errors.delay(1000))`) – bei Backend-Problemen bleibt die Ladeanzeige dauerhaft ([L358–L364](../../app/ordermatrix/matrix/matrix.component.ts#L358)).
10. **Doppelklick-Schutz wirkungslos:** `saveAndNext` prüft `this.isSaving`, setzt es aber nicht ([L597](../../app/ordermatrix/matrix/matrix.component.ts#L597)).
11. **Paging:** `pages` wird nie geleert (doppelte Seiten nach erneutem Laden, [L440](../../app/ordermatrix/matrix/matrix.component.ts#L440)); `setCurrentPage(undefined)` im Normalmodus erzeugt `NaN`-Startindex und eine leere Gruppenliste, wenn die Gruppen die Seitengröße überschreiten ([L606](../../app/ordermatrix/matrix/matrix.component.ts#L606), [L464–L471](../../app/ordermatrix/matrix/matrix.component.ts#L464)); `StartFromPipe` mit `undefined` dupliziert Einträge ([startfrom.pipe.ts L12–L20](../../app/ordermatrix/shared/startfrom.pipe.ts#L12)).
12. **Kompaktmatrix:** Zahnrad ändert nur die lokale `@Input`-Kopie `editMode`; die Sichtbarkeitspflege ist dort funktionslos ([matrix-wolf.component.html L5](../../app/ordermatrix/matrix/matrix-wolf.component.html#L5), [matrix.component.ts L857–L858](../../app/ordermatrix/matrix/matrix.component.ts#L857)).
13. **Heute-Markierung ohne Stil:** Klasse `isToday` hat keine CSS-Regel (M-F02).
14. **Datum-Deep-Link:** `getDate` erwartet `dd.MM.yyyy`; der Warenkorb übergibt `offerDate` (Annahme: Date/ISO-Wert) → ungültiges Datum, Woche wird nicht gesetzt; das Navigations-Abonnement bleibt dann offen ([ordermatrix-view.component.ts L105–L116](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L105), [L143–L149](../../app/ordermatrix/ordermatrix-view/ordermatrix-view.component.ts#L143), [basket.component.ts L102](../../app/ordermatrix/basket/basket.component.ts#L102)).
15. **Week-Dropdown:** Sortierung nach KW-Nummer bricht am Jahreswechsel (KW 1 vor KW 52); Template nutzt nicht existierende Felder `editMode` und `week.id` ([matrix-week-selection-dropdown.component.ts L36](../../app/ordermatrix/matrix-week-selection-dropdown/matrix-week-selection-dropdown.component.ts#L36), [html L6](../../app/ordermatrix/matrix-week-selection-dropdown/matrix-week-selection-dropdown.component.html#L6), [L14](../../app/ordermatrix/matrix-week-selection-dropdown/matrix-week-selection-dropdown.component.html#L14)).
16. **Aktionsbalken veralten:** `borderColorDirective` rechnet nur in `ngOnInit`; durch `trackBy: dayIndex` werden Zellen beim Wochenwechsel wiederverwendet und behalten alte Farben (Annahme aus Code, [colorDirective.ts L22](../../app/ordermatrix/shared/colorDirective.ts#L22), [divsmatrix.html L278](../../app/ordermatrix/matrix/divsmatrix.html#L278)).
17. **Unbekannter HTTP-Status** beim Speichern → Toast ohne Text ([ordermatrix.service.ts L339–L363](../../app/ordermatrix/shared/ordermatrix.service.ts#L339)); 405-Parsing über internes `error._body`.

**Performance**
18. Template ruft je Zelle mehrfach `findItem` (lineare Suche + Array-Mutation + Deadline-Liste), `isSpecialPrice` (mutiert Datumsobjekte per `setHours`) und `isToday` (mutiert `day.date`) bei **jedem** Change-Detection-Lauf auf ([divsmatrix.html L256–L287](../../app/ordermatrix/matrix/divsmatrix.html#L256), [ordermatrix.service.ts L424–L466](../../app/ordermatrix/shared/ordermatrix.service.ts#L424)).
19. Matrix wird mehrfach geladen/verarbeitet: Service-Konstruktor-Abonnements + Komponenten-Aufruf + doppeltes `matrix.next` ([ordermatrix.service.ts L57–L60](../../app/ordermatrix/shared/ordermatrix.service.ts#L57), [L280](../../app/ordermatrix/shared/ordermatrix.service.ts#L280)); `hasChanges()` iteriert bei jedem Aufruf über alle Zellen.
20. Abonnements ohne Abmeldung (`nextCatalogGroup`, `groupsInCatalog`, Settings) ([matrix.component.ts L247–L257](../../app/ordermatrix/matrix/matrix.component.ts#L247), [L289](../../app/ordermatrix/matrix/matrix.component.ts#L289)).

**Toter Code / Sonstiges**
21. Unbenutzt: `matrix.component.html`, `matrix.component.scss`, `mtxtest.component.html`, `MatrixNavigationComponent`, `MatrixinputComponent`, `ComboboxComponent`, `getTicks` ([ordermatrix.service.ts L531–L536](../../app/ordermatrix/shared/ordermatrix.service.ts#L531)), `comModeSaveAndExit`, `maxValue`, `query`, `currentItem`, `sectionChange`, `createDummyData`, auskommentierte `showError`/`openStatisticView`, `PromotionColour`, `VirtualScrollerModule`, `ChartsModule`.
22. Adresse für das Laden aus `localStorage` statt aus `AddressService` ([ordermatrix.service.ts L125](../../app/ordermatrix/shared/ordermatrix.service.ts#L125)); `import { setTimeout } from 'timers'` (Node-Modul) ([matrix.component.ts L23](../../app/ordermatrix/matrix/matrix.component.ts#L23)).
23. Hart codierte deutsche Texte („Zurück“, „Alle Artikel“, „Eigene Artikel“, „Ihre Bestellung endet in“, „Keine Daten gefunden“, „Eingabe ist ungültig“, Tagesnamen, alle Speicher-Meldungen); fehlende i18n-Keys `CompleteOrder`, `LoadingAnalysisLink`.
24. Doppelte Navigationsleiste (oben/unten) als kopiertes Markup ([divsmatrix.html L19–L101](../../app/ordermatrix/matrix/divsmatrix.html#L19), [L434–L497](../../app/ordermatrix/matrix/divsmatrix.html#L434)); dreifach kopiertes Eingabe-Markup ([L294–L357](../../app/ordermatrix/matrix/divsmatrix.html#L294)).
25. `innerHTML` für Tagesköpfe ([L203](../../app/ordermatrix/matrix/divsmatrix.html#L203)) – in der Neuentwicklung per Interpolation.

## 11. Offene Fragen

1. **Mengen-Semantik:** Ist `quantity` im Speicher-Request ein absoluter Sollwert je Artikel/Tag (Annahme) oder ein Delta? Bestätigung durch Backend.
2. **Specs M-13 „Import“:** `ImportState` ist nur das Speicherergebnis. Gibt es eine separate Importfunktion (Datei-Upload)? Im Code nicht vorhanden – Anforderung streichen?
3. **Specs M-9 „Bestellstatus-Spalte“:** Im Matrix-Code nicht vorhanden (nur im deaktivierten Modul `orders`). Was ist gemeint?
4. **Specs M-4:** `showCalendarWeekCombobox` steuert die Kalenderwochen-Auswahl, nicht die Gruppenauswahl. Specs-Text anpassen?
5. **Automatisches Speichern beim Wochenwechsel:** beibehalten oder Rückfrage einführen?
6. **Leere Gruppen:** Soll der automatische Sprung zur nächsten Gruppe erhalten bleiben (Ist) oder durch einen Hinweis ersetzt werden (Vorschlag)?
7. **DWH-Abgleich:** Timeout-Wert und Verhalten bei Überschreitung? Ist der Check auch nach Gruppenwechsel nötig (Ist: nur bei gleicher Gruppe)?
8. **Vorauswahl der Woche:** Ist `matrixNavigation[1]` fachlich „aktuelle Bestellwoche“ (Annahme)?
9. **`orderDateTimeTill`:** Soll die Bestellfrist je Zelle angezeigt werden (bisher nicht)?
10. **Kompaktmatrix:** Soll der Bearbeitungsmodus dort funktionieren (bisher defekt)?
11. **BI-Link je Artikel (M-F26):** Wird er reaktiviert? Welcher Parameter auf dem BI-Server?
12. **Paging im Normalmodus:** Soll `pagedMatrixMaxItems` auch für Bestellkataloge gelten (bisher faktisch nur Aktionsmodus)?
