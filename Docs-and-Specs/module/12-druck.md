# Modul Druck (D)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.13 / 12.12.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Der Benutzer kann die Bestellmatrix und den Warenkorb (im Altsystem zusätzlich die deaktivierte Bestellliste) als Papierausdruck bzw. PDF ausgeben. Der Ausdruck soll nur die Fachdaten enthalten: ohne Navigation, Buttons und Eingabefelder, Mengen als Text.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [print.module.ts](../../app/print/print.module.ts) | NgModule | Deklariert/exportiert `PrintComponent`; importiert in `AppModule`, `OrderMatrixModule`, `OrdersModule` ([app.module.ts](../../app/app.module.ts#L54), [ordermatrix.module.ts](../../app/ordermatrix/ordermatrix.module.ts#L52), [orders.module.ts](../../app/orders/orders.module.ts#L20)) |
| [print.component.ts](../../app/print/print.component.ts) | Component | `<print [section]>`: kopiert `innerHTML` eines Elements in ein Pop-up und druckt es |
| [print.component.html](../../app/print/print.component.html) | Template | Button „Drucken“ (`Print`), leeres `#printpage` |
| [print.component.css](../../app/print/print.component.css) | Styles | `ViewEncapsulation.None` → global wirksam |
| [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L185-L266) | Component | Eigene Kopie der Drucklogik für den Warenkorb |
| [styles.scss](../../styles.scss#L472-L506) | Global Styles | `.print`/`.noprint`, Tabellenregeln für Druck |
| [matrix.component.css](../../app/ordermatrix/matrix/matrix.component.css#L693-L887) | Styles | `@media print` für Matrix (Tabellen- und Div-Matrix) |
| [matrix.component.scss](../../app/ordermatrix/matrix/matrix.component.scss#L557) | Styles | Ältere Variante von `@media print`; nicht eingebunden (Komponenten verwenden `.css`, [matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L36), [matrix-wolf.component.ts](../../app/ordermatrix/matrix/matrix-wolf.component.ts#L13)) |

### 2.2 Routen und Guards

Keine eigenen Routen. Druck ist in folgende Ansichten eingebettet:

| Ansicht | Druckmittel | Bereich | Beleg |
|---------|-------------|---------|-------|
| Matrix (`divsmatrix.html`, aktives Template von `MatrixComponent`) | `<print [section]="'matrixtable'">` oben und in der unteren Navigation | `div#matrixtable` | [divsmatrix.html](../../app/ordermatrix/matrix/divsmatrix.html#L96-L97), [#L492-L493](../../app/ordermatrix/matrix/divsmatrix.html#L492-L493), [#L177](../../app/ordermatrix/matrix/divsmatrix.html#L177) |
| Warenkorb | eigene Methoden `printSection`/`printAllSections` | `.ordertable` | [basket.component.html](../../app/ordermatrix/basket/basket.component.html#L15-L16), [#L32-L34](../../app/ordermatrix/basket/basket.component.html#L32-L34) |
| Bestellliste (Modul deaktiviert) | `<print [section]="'ordertable'">` | `#ordertable` | [orderlist.component.html](../../app/orders/orderlist/orderlist.component.html#L12-L14), Route auskommentiert [app-routing.module.ts](../../app/app-routing.module.ts#L20) |
| `matrix.component.html` (nicht verwendetes Template) | `<print>` | `matrixtable` | [matrix.component.html](../../app/ordermatrix/matrix/matrix.component.html#L60-L61), [#L298-L299](../../app/ordermatrix/matrix/matrix.component.html#L298-L299) |
| `matrix-navigation` (nicht eingebunden, kein `<matrix-navigation>` im Code) | Link `href="#"` ohne Funktion | – | [matrix-navigation.component.html](../../app/ordermatrix/matrix-navigation/matrix-navigation.component.html#L16-L18) |
| Reklamationen (Modul deaktiviert) | serverseitig `POST claimsmanagement/print` | – | [claims.service.ts](../../app/claims/shared/claims.service.ts#L134-L135) |

Die untere Matrix-Navigation (mit zweitem Druck-Button) ist nur bei `!settings.hideBottomMatrixNavigation` sichtbar ([divsmatrix.html](../../app/ordermatrix/matrix/divsmatrix.html#L434-L435)); beide Druck-Buttons der Matrix nur außerhalb des Bearbeitungsmodus (`!editMode`, [#L57](../../app/ordermatrix/matrix/divsmatrix.html#L57), [#L468](../../app/ordermatrix/matrix/divsmatrix.html#L468)).

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `hideBottomMatrixNavigation` | boolean | Blendet den unteren Druck-Button der Matrix aus ([divsmatrix.html](../../app/ordermatrix/matrix/divsmatrix.html#L435), [settings.model.ts](../../app/core/settings/settings.model.ts#L31)) |
| `showCompactMatrix` | boolean | Bestimmt, welche Matrix-Darstellung in `#matrixtable` gedruckt wird (Div-Matrix oder `matrix-wolf`) ([divsmatrix.html](../../app/ordermatrix/matrix/divsmatrix.html#L178), [#L418](../../app/ordermatrix/matrix/divsmatrix.html#L418)) |
| `editQuantityInBasket` | boolean | Im Warenkorb: Menge als `span.print` statt Eingabefeld ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L105-L112)) |
| `showBasketButton` | boolean | Indirekt: Zugang zum Warenkorb (siehe [05-warenkorb.md](./05-warenkorb.md)) |

Keine eigenen Keys. Alle Keys bleiben kompatibel.

## 3. Funktionen

### D-F01 Bereich drucken über `<print>`-Komponente
- **Auslöser:** Klick auf „Drucken“ ([print.component.html](../../app/print/print.component.html#L1-L5)).
- **Ablauf (`printDiv`):**
  1. Nur wenn `section` gesetzt: `document.getElementById(section).innerHTML` lesen ([print.component.ts](../../app/print/print.component.ts#L43-L45)). `originalContents = document.body.innerHTML` wird gelesen, aber nicht verwendet ([#L46](../../app/print/print.component.ts#L46)).
  2. Browser-Weiche über `navigator.userAgent` enthält `chrome` ([#L51](../../app/print/print.component.ts#L51)):
     - Chrome: `window.open('', '', 'width=800,scrollbars=no,…')`, `focus()`, `document.write` mit Titel „Druckansicht“, `div.reward-body`, Uhrzeit `H:mm:ss` und Inhalt; Style-Media `screen,print` ([#L52-L62](../../app/print/print.component.ts#L52-L62)).
     - Sonst: `window.open('', '_blank', 'width=800')`, `document.open()`, `document.write` mit `<p>{Uhrzeit}</p>` und Inhalt; Style-Media `all` ([#L64-L71](../../app/print/print.component.ts#L64-L71)).
  3. Alle Stylesheets der Seite werden kopiert: je `document.styleSheets[i]` neues `<style>` mit `ownerNode.innerHTML` ([#L73-L79](../../app/print/print.component.ts#L73-L79)). Annahme: Funktioniert nur, weil der Build CSS inline als `<style>` ausliefert (`--extract-css=false`, Specs 2.1); kopierte `_ngcontent`-Attribute im HTML lassen die Komponenten-Styles greifen.
  4. Zusätzlich `<link>` auf `/assets/custom/print.css` (Datei existiert nicht, Ordner `src/assets/custom` fehlt) und Bootstrap 3.3.7 vom CDN `maxcdn.bootstrapcdn.com` ([#L82-L91](../../app/print/print.component.ts#L82-L91)).
  5. Nach 2000 ms: `document.close()`, `popup.print()`, danach `popup.close()` ([#L93-L98](../../app/print/print.component.ts#L93-L98)).
- **Geschäftsregeln:** Zeitstempel ist nur die Uhrzeit (`H:mm:ss`, über `DatexPipe`/moment, [datex.pipe.ts](../../app/shared/datex.pipe.ts#L11-L14)); `this.date` wird per `setInterval` jede Sekunde aktualisiert ([print.component.ts](../../app/print/print.component.ts#L24-L26)). Keine Adresse, kein Datum, kein Zeitraum im Kopf.
- **Fehlerfälle:** Pop-up-Blocker → `popup` ist `null` → Laufzeitfehler, keine Meldung. Klick in der ersten Sekunde → `this.date` undefiniert → Fehler bei `toString()`.
- **Beleg:** [print.component.ts](../../app/print/print.component.ts#L43-L102).

### D-F02 Warenkorb drucken (einzeln / alle)
- **Auslöser:** „Drucken“ je Katalog bzw. „Alle Kataloge drucken“ ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L32-L34), [#L15-L16](../../app/ordermatrix/basket/basket.component.html#L15-L16)).
- **Ablauf:**
  1. Einzeln: Geschwisterelement mit `id="ordertable"` des Buttons suchen, `innerHTML` nehmen ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L185-L199)). Die ID `ordertable` ist mehrfach im DOM vorhanden (je Katalog) ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L44)).
  2. Alle: `innerHTML` aller `.ordertable` konkatenieren ([basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L201-L209)).
  3. `print()`: identisch zu D-F01 Schritte 2–5, jedoch ohne Zeitstempel und mit `print.css` im `<head>` ([#L212-L266](../../app/ordermatrix/basket/basket.component.ts#L212-L266)).
  4. Druckinhalt: Überschrift `h3.print` „{id} - {description}“ (nur im Druck), Menge als `span.print`, Eingabefeld und Spalte Kataloggruppe `noprint` ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L46), [#L65](../../app/ordermatrix/basket/basket.component.html#L65), [#L107-L111](../../app/ordermatrix/basket/basket.component.html#L107-L111), [#L118](../../app/ordermatrix/basket/basket.component.html#L118)).
- **Geschäftsregeln:** Weil `innerHTML` nur Attribute, nicht den aktuellen `value` von Eingabefeldern kopiert, wird die Menge zusätzlich als Text (`span.print`) gerendert.
- **Beleg:** siehe oben.

### D-F03 Druck-/Bildschirm-Sichtbarkeit (`.print` / `.noprint`)
- **Auslöser:** CSS-Medientyp.
- **Regeln** ([styles.scss](../../styles.scss#L472-L506)):
  - Bildschirm (`@media only screen`): `.print { display: none !important }`.
  - Druck (`@media print`): `.noprint { display: none !important }`, `.print { display: table-cell }`, `td.visible-xs` ausblenden, `td.hidden-xs` als `table-cell` einblenden, `thead` als `table-header-group` (Kopf auf jeder Seite), `tbody` als `table-row-group`, `table { height: auto }`.
- **Verwendung:** Matrix-Eingaben in `div.noprint` (Quer-/Hochformat), Mengen als `div.print > p.inputprint` ([divsmatrix.html](../../app/ordermatrix/matrix/divsmatrix.html#L294), [#L305](../../app/ordermatrix/matrix/divsmatrix.html#L305), [#L358-L361](../../app/ordermatrix/matrix/divsmatrix.html#L358-L361)), Spalte `lastCol noprint` ([#L378](../../app/ordermatrix/matrix/divsmatrix.html#L378)); kompakte Matrix analog ([matrix-wolf.component.html](../../app/ordermatrix/matrix/matrix-wolf.component.html#L72), [#L83](../../app/ordermatrix/matrix/matrix-wolf.component.html#L83), [#L132](../../app/ordermatrix/matrix/matrix-wolf.component.html#L132)); Artikelsuche-Matrix ([search-matrix.component.html](../../app/ordermatrix/itemsearch/search-matrix.component.html#L53), [#L63](../../app/ordermatrix/itemsearch/search-matrix.component.html#L63), [#L86](../../app/ordermatrix/itemsearch/search-matrix.component.html#L86)).
- **Beleg:** siehe oben.

### D-F04 Druck-Layout der Matrix
- **Auslöser:** `@media print` in [matrix.component.css](../../app/ordermatrix/matrix/matrix.component.css#L693-L887).
- **Regeln:**
  - Tabellen: `page-break-inside: auto`, `width: 100%`, `zoom: 95%`, schwarze Rahmen ([#L695-L707](../../app/ordermatrix/matrix/matrix.component.css#L695-L707)).
  - Zeilenumbruch: `.mtxfirstrow` kein Umbruch danach, `.mtxrow` kein Umbruch innerhalb/davor/danach, `.mtxlastrow` Umbruch danach erlaubt (Gruppen bleiben zusammen) ([#L709-L726](../../app/ordermatrix/matrix/matrix.component.css#L709-L726)); `.dummyrow` ausgeblendet ([#L728-L730](../../app/ordermatrix/matrix/matrix.component.css#L728-L730)).
  - Feste Spaltenbreiten: Tag 34 px, Artikel 85 px, Bezeichnung 225 px, Preis 100 px, Einheit 125 px, Zähler 24 px ([#L732-L763](../../app/ordermatrix/matrix/matrix.component.css#L732-L763)).
  - Mengen-Felder: gestrichelter Rahmen, 26 px bzw. 20 pt breit, 9–11 pt Schrift ([#L765-L792](../../app/ordermatrix/matrix/matrix.component.css#L765-L792), [#L835-L845](../../app/ordermatrix/matrix/matrix.component.css#L835-L845)).
  - Scrollbereiche ohne Höhenbegrenzung (`max-height: 100%`, `overflow: visible`) ([#L796-L802](../../app/ordermatrix/matrix/matrix.component.css#L796-L802)).
  - Sonderpreis unterstrichen grün ([#L818-L820](../../app/ordermatrix/matrix/matrix.component.css#L818-L820)).
  - Breiten je Zeitraum: 21 Tage `794.89pt`, 9 Tage `519.6pt`, 7 Tage `474pt` ([#L863-L882](../../app/ordermatrix/matrix/matrix.component.css#L863-L882)).
- **Geschäftsregeln:** Keine `@page`-Regel (Format/Ausrichtung dem Browser überlassen). 21 Tage = 794,89 pt übersteigt A4 hoch (≈ 595 pt) → Annahme: Querformat notwendig.

### D-F05 Globaler Druck-Button-Stil und Platzhalter
- `print.component.css` setzt wegen `ViewEncapsulation.None` global `.btn { font-size: 12px; height: 28px }` und blendet `#printpage` auf dem Bildschirm aus ([print.component.css](../../app/print/print.component.css#L1-L10), [print.component.ts](../../app/print/print.component.ts#L8)). `#printpage` ist leer und wird nicht befüllt ([print.component.html](../../app/print/print.component.html#L8-L10)).
- `afterPrint()` (leert Inhalt, emittiert `sectionChange('')`) wird nie aufgerufen ([print.component.ts](../../app/print/print.component.ts#L35-L40)); `sectionChange` in der Matrix ist ein leerer Handler ([matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L547-L549)); `ngOnChanges` ist leer ([print.component.ts](../../app/print/print.component.ts#L29-L33)).

## 4. Datenmodelle

Keine eigenen Datenmodelle. Eingaben der `PrintComponent`:

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `section` (`@Input`) | string | ID des zu druckenden Elements ([print.component.ts](../../app/print/print.component.ts#L14)) |
| `sectionChange` (`@Output`) | EventEmitter | Nur in `afterPrint` (tot) ([#L15](../../app/print/print.component.ts#L15)) |
| `date` | Date | Uhrzeit für den Druckkopf ([#L17](../../app/print/print.component.ts#L17)) |

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| – | keine (rein clientseitig) | – | – | – |
| POST | `claimsmanagement/print` (Modul Reklamationen, deaktiviert) | `ClaimHeader` | boolean | [claims.service.ts](../../app/claims/shared/claims.service.ts#L134-L135) – außerhalb des Umfangs |

## 6. Zustände und Fehlerbehandlung

| Zustand | Altsystem | Neu |
|---------|-----------|-----|
| Vorbereitung | 2 s Wartezeit im Pop-up | keine; `window.print()` direkt |
| Pop-up blockiert | Laufzeitfehler, keine Meldung | entfällt (kein Pop-up) |
| Daten laden noch | Druck des aktuellen DOM | Druck-Button deaktiviert, solange `loading()` |
| Mobil/PWA | Pop-up im Standalone-Modus problematisch (Annahme) | `window.print()` funktioniert in Standalone-PWA (iOS/Android Druckdialog bzw. „Als PDF speichern“) |
| Offline | – | Drucken der bereits geladenen Ansicht möglich |

## 7. Anforderungen an die Neuentwicklung

**Umsetzungskonzept (reines CSS):**
- Kein neues Fenster, kein `document.write`, keine `innerHTML`-Kopie. Der Druck erfolgt über **`window.print()` auf der aktuellen Seite**; das Layout wird ausschließlich über `@media print` in CSS gesteuert.
- Globale Datei `src/print.css` (in `angular.json` → `styles`) mit Basisregeln: App-Shell (Toolbar, Sidenav, Bottom-Navigation, Snackbar, FABs) ausblenden, `.no-print`/`.print-only`-Utility-Klassen, `@page { size: A4; margin: 10mm }`, schwarze Schrift auf Weiß, keine Schatten, Links ohne Unterstreichung.
- Komponenten liefern eigene `@media print`-Regeln in ihrer `.css`-Datei (z. B. Matrix: fixierte Spalten aufheben, Scrollbereiche entfalten, `break-inside: avoid` je Artikelgruppe).
- `PrintService` (`providedIn: 'root'`): `print(options?: { scope?: string; landscape?: boolean })` setzt vor dem Druck per `Renderer2` eine Klasse am `<body>` (z. B. `print-scope-<id>` / `print-landscape`), ruft `window.print()` und entfernt die Klasse im `afterprint`-Event. Damit können einzelne Abschnitte (z. B. ein Warenkorb-Katalog) gedruckt werden, ohne DOM zu kopieren.
- Druckkopf als Komponente `<app-print-header>` (`.print-only`): Branding-Name, Adresse (Name + `addressKey`), Druckdatum/-uhrzeit (Locale), Zeitraum/Kalenderwoche bzw. Katalog. Daten aus Signals der jeweiligen Seite.
- Eingabefelder werden im Druck durch Textwerte ersetzt: Matrix-/Warenkorb-Templates rendern den Wert zusätzlich in `<span class="print-only">` (Signal-Wert), `input` erhält `.no-print`.

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| D-D01 | S | Drucken über `window.print()` mit reinem CSS `@media print`; kein Pop-up, kein `document.write`, keine `innerHTML`-Kopie, kein externes CDN. | D-1, 12.12, D-F01, D-F02 |
| D-D02 | S | Globale `print.css` mit Utility-Klassen `.no-print` und `.print-only` (Ersatz für `.noprint`/`.print`), App-Shell und Material-Overlays ausgeblendet. | 12.12, D-F03 |
| D-D03 | S | `@page { size: A4 }`; Matrix mit mehr als 7 Tagen im Querformat (`@page matrix { size: A4 landscape }` über benannte Seite oder Klasse `print-landscape`). | 12.12, D-F04 |
| D-D04 | S | Druckkopf mit Branding, Adresse, Druckdatum und Zeitraum/Kalenderwoche bzw. Katalog. | 12.12 |
| D-D05 | S | Matrix-Druck: alle Tage und Artikel ohne Scrollbegrenzung, Artikelgruppen nicht über Seiten getrennt (`break-inside: avoid`), Tabellenkopf auf jeder Seite (`display: table-header-group` bzw. wiederholter Kopf), Mengen als Text, geänderte Zellen erkennbar (z. B. fett). | M-15, D-F04 |
| D-D06 | S | Warenkorb-Druck: „Alles drucken“ und „Katalog drucken“ (Scope-Klasse), ohne Filterfeld, Aktionsspalte und Eingabefelder; Bestellwert/Konditionen werden mitgedruckt. | W-D16, D-F02 |
| D-D07 | S | Druck-Button als `mat-icon-button`/`mat-button` mit Icon `print` in der jeweiligen Toolbar; auf Smartphone im Overflow-Menü (`MatMenu`). Kein globaler `.btn`-Stil. | D-F05 |
| D-D08 | S | Druck-Button deaktiviert, solange Daten laden oder ungespeicherte Änderungen bestehen (Hinweis „Bitte zuerst speichern“), damit der Ausdruck den gespeicherten Stand zeigt. | Annahme, M-15 |
| D-D09 | M | Druckfarben über CSS-Custom-Properties; Hintergrundfarben nur mit `print-color-adjust: exact`, wo fachlich nötig (z. B. Status Bestellwert). | 3.3 |
| D-D10 | K | Smartphone: Druck der Kartenansicht als lesbare Liste (gleiche CSS-Regeln, einspaltig). | M-15 |

**Framework-Bausteine:** `@csb/print` (`print.css` mit `.no-print`/`.print-only`, `PrintService`, `csb-print-header`, `csb-print-button`). Druckinhalte und Kontextzeilen bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|--------------------|----------------------|-----------------------|
| Druck-Button | Toolbar, Icon + Text | Toolbar, Icon | Overflow-Menü |
| Druckausgabe | unabhängig von Bildschirmbreite: A4 nach `@media print`-Regeln | wie Desktop | wie Desktop; Karten werden im Druck als Tabelle/Liste ausgegeben |
| Systemdialog | Browser-Druckdialog | Browser-/OS-Druckdialog | OS-Teilen/Drucken bzw. „Als PDF speichern“ |

## 9. Abnahmekriterien

1. Klick auf „Drucken“ öffnet den Druckdialog des Browsers ohne neues Fenster/Tab, auch in der installierten PWA.
2. Im Ausdruck sind Header, Navigation, Buttons, Snackbars und Eingabefelder nicht sichtbar; Mengen erscheinen als Text.
3. Eine Matrix mit 7 Tagen ist auf A4 hoch, eine mit 21 Tagen auf A4 quer vollständig lesbar; Artikelgruppen werden nicht zerrissen; der Tabellenkopf wiederholt sich je Seite.
4. Der Druckkopf enthält Adresse, Druckdatum und Zeitraum bzw. Katalog.
5. „Katalog drucken“ im Warenkorb gibt nur diesen Katalog aus, „Alles drucken“ alle.
6. Es wird kein externes Stylesheet geladen und kein `document.write`/`innerHTML` verwendet (Code-Review, CSP ohne `unsafe-inline` für Skripte).
7. Es existieren keine `.scss`-Dateien; alle Druckregeln liegen in `.css`.

## 10. Auffälligkeiten im Altcode

- **`document.write` mit `innerHTML`-Kopie** in Pop-up ([print.component.ts](../../app/print/print.component.ts#L57-L68), [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L222-L233)): umgeht Angular-Sanitizing-Kontext, inkompatibel mit strikter CSP, blockierbar durch Pop-up-Blocker (`null`-Zugriff ohne Prüfung).
- **Externes CDN ohne SRI:** Bootstrap 3.3.7 von `maxcdn.bootstrapcdn.com` ([print.component.ts](../../app/print/print.component.ts#L86-L88), [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L252-L254)) – Supply-Chain-Risiko, offline nicht verfügbar.
- **Fehlende Datei:** `/assets/custom/print.css` existiert nicht ([print.component.ts](../../app/print/print.component.ts#L84), [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L250)).
- **Doppelte Implementierung** der Drucklogik (Komponente und Warenkorb) mit Abweichungen (`print.css` einmal in `body`, einmal in `head`; Zeitstempel nur in der Komponente).
- **Ungültiges HTML** im Chrome-Zweig: schließendes `</p>` ohne öffnendes ([print.component.ts](../../app/print/print.component.ts#L58)); mehrfache `id="ordertable"` im Warenkorb ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L44)).
- **Browser-Erkennung per User-Agent** (`chrome` trifft auch Edge/Opera) ([print.component.ts](../../app/print/print.component.ts#L51)).
- **Speicherleck:** `setInterval` je `PrintComponent`-Instanz ohne Abmeldung ([print.component.ts](../../app/print/print.component.ts#L24-L26)); Fehler, wenn innerhalb der ersten Sekunde gedruckt wird (`this.date` undefiniert).
- **Fester 2-s-Timeout** statt `load`/`afterprint`-Ereignis ([print.component.ts](../../app/print/print.component.ts#L93-L98)); `onPrintFinished(popup.print())` wertet keinen Rückgabewert aus.
- **Global wirkender `.btn`-Stil** durch `ViewEncapsulation.None` ([print.component.css](../../app/print/print.component.css#L7-L10)).
- **Toter Code:** `originalContents`, `afterPrint`, leeres `ngOnChanges`, `#printpage`, `Renderer2` ungenutzt ([print.component.ts](../../app/print/print.component.ts#L19-L46)); leerer Handler `sectionChange` ([matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L547-L549)); nicht eingebundene `matrix-navigation` mit funktionslosem Druck-Link `href="#"` ([matrix-navigation.component.html](../../app/ordermatrix/matrix-navigation/matrix-navigation.component.html#L16-L18)); nicht verwendetes Template `matrix.component.html` und nicht eingebundene `matrix.component.scss` ([matrix.component.scss](../../app/ordermatrix/matrix/matrix.component.scss#L557)); auskommentierte `<print>` im Warenkorb ([basket.component.html](../../app/ordermatrix/basket/basket.component.html#L31)).
- **Fragile CSS-Regeln:** Doppelte `.mtxinputprint`-Definition ([matrix.component.css](../../app/ordermatrix/matrix/matrix.component.css#L765-L792)), Tippfehler `max-width: 1250px` bei `.colunit` ([#L756](../../app/ordermatrix/matrix/matrix.component.css#L756)), nicht standardisiertes `zoom` und `-webkit-region-break-inside` ([#L699](../../app/ordermatrix/matrix/matrix.component.css#L699), [#L716](../../app/ordermatrix/matrix/matrix.component.css#L716)), Bootstrap-Klassen `visible-xs`/`hidden-xs` im Druck-CSS ([styles.scss](../../styles.scss#L487-L493)).
- **Kein Druckkopf** mit Adresse/Datum/Zeitraum (nur Uhrzeit) – Specs 12.12 fordert dies.

## 11. Offene Fragen

1. Soll ein Druck mit ungespeicherten Matrix-Änderungen erlaubt sein (Ausdruck als Erfassungsvorlage) oder erst nach dem Speichern?
2. Ist die Matrix-Druckausgabe als „Bestellformular“ mit leeren Kästchen (gestrichelte Rahmen wie im Altsystem) gewünscht oder nur als Übersicht der erfassten Mengen?
3. Wird der Druck der Bestellliste (Modul `orders`, deaktiviert) benötigt?
4. Ist ein serverseitiger PDF-Export (analog `claimsmanagement/print`) für Matrix/Warenkorb gewünscht, oder reicht „Als PDF speichern“ des Browsers?
5. Welche Inhalte genau gehören in den Druckkopf (Logo, Kundennummer, Lieferadresse)?
