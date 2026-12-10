# Modul Archiv (R)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.8 / 12.7.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Das Archiv stellt dem angemeldeten Kunden Dokumente aus dem CSB-Archiv (z. B. Rechnungen, Lieferscheine) bereit. Der Benutzer wählt eine „Auswertung“ (vordefinierte Archivabfrage), grenzt den Zeitraum ein, durchsucht die Trefferliste clientseitig und zeigt einzelne Dokumente im Browser an oder lädt sie herunter. Die Dokumente werden immer für die aktuell gewählte Kundenadresse abgefragt.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [archive.module.ts](../../app/archive/archive.module.ts#L17) | NgModule | Deklariert die drei Komponenten, stellt `ArchiveService` als Modul-Provider bereit ([L40-L42](../../app/archive/archive.module.ts#L40)), importiert `MatDialogModule`, `MatPaginatorModule`, `MatProgressSpinnerModule` ([L29-L31](../../app/archive/archive.module.ts#L29)). Das Modul wird eager in `AppModule` geladen ([app.module.ts](../../app/app.module.ts#L52)). |
| [archive.routing.ts](../../app/archive/archive.routing.ts#L7) | Routing | Routen `archive/menu` und `archive/archive/:param`. |
| [archive-menu.component.ts](../../app/archive/components/archive-menu.component.ts#L11) / [.html](../../app/archive/components/archive-menu.component.html#L10) | Component | Kachelmenü der verfügbaren Auswertungen. |
| [archive.component.ts](../../app/archive/components/archive.component.ts#L16) / [.html](../../app/archive/components/archive.component.html#L1) | Component | Zeitraumfilter, Suche, Dokumenttabelle, Paging, Download/Anzeige. |
| [dialog.component.ts](../../app/archive/components/dialog.component.ts#L14) / [.html](../../app/archive/components/dialog.component.html#L1) | Component (Dialog) | Anzeige eines Dokuments in einem `<iframe>` mit Download-Button. |
| [archive.service.ts](../../app/archive/services/archive.service.ts#L9) | Service | API-Aufrufe, Zustand (Dokumentlisten, Spalten, Ladeflag), Suche, Datumsformatierung, MIME-Mapping, Base64-Konvertierung, Download. |
| [evaluations.model.ts](../../app/archive/models/evaluations.model.ts#L1) | Model | Auswertung. |
| [document.model.ts](../../app/archive/models/document.model.ts#L3) | Model | Archivdokument. |
| [descriptor.model.ts](../../app/archive/models/descriptor.model.ts#L1) | Model | Indexwert (Deskriptor) eines Dokuments. |
| [document-group.model.ts](../../app/archive/models/document-group.model.ts#L1) | Model | Dokumentgruppe – im Code nirgends verwendet. |

### 2.2 Routen und Guards

| Route | Komponente | Guard | Beleg |
|-------|-----------|-------|-------|
| `/archive` | – (Redirect auf `archive`) | `AuthGuard` | [archive.routing.ts](../../app/archive/archive.routing.ts#L9-L12) |
| `/archive/menu` | `ArchiveMenuComponent` | `AuthGuard` | [L13](../../app/archive/archive.routing.ts#L13) |
| `/archive/archive/:param` (`param` = Auswertungsnummer) | `ArchiveComponent` | `AuthGuard` | [L14](../../app/archive/archive.routing.ts#L14) |
| `/archive/**` | Redirect auf `''` | – | [L15](../../app/archive/archive.routing.ts#L15) |

Einstiegspunkte: Header-Menü „Archiv“ ([header.component.html](../../app/header/header.component.html#L70-L76)) und Kachel auf der Startseite ([home.component.html](../../app/home/home.component.html#L78-L93)), jeweils nur bei `showArchive`. Die Routen selbst prüfen das Flag **nicht** (kein Feature-Guard).

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `showArchive` | boolean | Blendet Menüpunkt ([header.component.ts](../../app/header/header.component.ts#L56), [header.component.html](../../app/header/header.component.html#L71)) und Startseitenkachel ([home.component.ts](../../app/home/home.component.ts#L48), [home.component.html](../../app/home/home.component.html#L78)) ein. Wert in [settings.json](../../assets/settings.json#L50): `true`. |
| `apiUrl` | string | Basis-URL aller Archiv-Requests über `CSBHttpClientService` ([csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L41-L52)). |

Weitere Eingangsgröße (kein settings-Key): `localStorage['address']` (Adressschlüssel der gewählten Kundenadresse, gesetzt in [address.component.ts](../../app/address/components/address.component.ts#L80) bzw. [address.service.ts](../../app/address/services/address.service.ts#L50)), gelesen in [archive.service.ts](../../app/archive/services/archive.service.ts#L56). Die Keys müssen kompatibel bleiben.

## 3. Funktionen

### R-F01 Auswertungen laden und als Menü anzeigen
- **Auslöser:** Aufruf der Route `/archive/menu` (`ngOnInit`).
- **Ablauf:**
  1. `ArchiveMenuComponent.ngOnInit` ruft `archiveService.loadEvaluations()` ([archive-menu.component.ts](../../app/archive/components/archive-menu.component.ts#L17-L20)).
  2. Der Service ruft `GET archive/getEvaluations` ([archive.service.ts](../../app/archive/services/archive.service.ts#L36-L39)).
  3. Die Antwort wird in `_evaluations` übernommen, wenn sie nicht leer ist, sonst `[]` ([L43-L50](../../app/archive/services/archive.service.ts#L43-L50)).
  4. Pro Auswertung wird eine Kachel mit Icon und `evaluationDesc` angezeigt; Klick navigiert per `routerLink` nach `/archive/archive/<evaluationId>` ([archive-menu.component.html](../../app/archive/components/archive-menu.component.html#L10-L24)).
- **API:** `GET {apiUrl}archive/getEvaluations` – keine Parameter.
- **Geschäftsregeln:** Keine Gruppierung nach Dokumentgruppen (anders als in R-1 gefordert; `DocumentGroupModel` ist ungenutzt). Eine alternative Button-Variante ist auskommentiert ([L1-L8](../../app/archive/components/archive-menu.component.html#L1-L8)); `btnClick` ([archive-menu.component.ts](../../app/archive/components/archive-menu.component.ts#L22-L25)) wird nur von dieser auskommentierten Variante genutzt.
- **Fehlerfälle:** Kein Fehler-Handler, keine Meldung, kein Leerhinweis. Bei 401/403 greift die globale Logout-Logik ([csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L67-L78)).
- **Beleg:** siehe oben.

### R-F02 Dokumentliste zu einer Auswertung laden (Standardzeitraum 90 Tage)
- **Auslöser:** Aufruf der Route `/archive/archive/:param`.
- **Ablauf:**
  1. `loading = true`, `evaluationNo` = Routenparameter `param` ([archive.component.ts](../../app/archive/components/archive.component.ts#L44-L46)).
  2. `setDateFields()`: `dateFrom` = jetzt − 90 Tage, `dateTill` = jetzt, jeweils als `toISOString()` im Service gespeichert und als `YYYY-MM-DD` direkt per DOM in die Eingabefelder `#dateFrom`/`#dateTill` geschrieben ([L57-L64](../../app/archive/components/archive.component.ts#L57-L64)).
  3. `loadDocuments()` liest `localStorage['address']` und ruft den Endpunkt ([archive.service.ts](../../app/archive/services/archive.service.ts#L53-L57)).
  4. Ist die Liste nicht leer, werden `_documentsForShow` und `_documentsAll` gesetzt und die Spalten erzeugt (R-F03) ([L58-L64](../../app/archive/services/archive.service.ts#L58-L64)).
  5. Eine Seitenliste `pageCountArray` wird berechnet ([L65-L66](../../app/archive/services/archive.service.ts#L65-L66)) – im Template nicht verwendet.
  6. `displayTable()` zeigt die ersten 10 Dokumente (`pageCount = 10`) und setzt `loading = false` ([archive.component.ts](../../app/archive/components/archive.component.ts#L121-L124), [L18](../../app/archive/components/archive.component.ts#L18)).
- **API:** `GET {apiUrl}archive/documentsbyevaluation/{evaluationNo}/{dateFrom}/{dateTill}/{addressKey}`; Datumswerte als `YYYY-MM-DD` (Teil vor `T`, [archive.service.ts](../../app/archive/services/archive.service.ts#L240-L242)), Aufbau in [L26-L30](../../app/archive/services/archive.service.ts#L26-L30). Antwort: `DocumentModel[]`.
- **Geschäftsregeln:**
  - Zeitraum-Vorbelegung: 90 Tage zurück bis heute. Die Umrechnung erfolgt über `toISOString()` (UTC). Annahme: Zwischen 0:00 und 1:00/2:00 Uhr Ortszeit wird dadurch der Vortag vorbelegt.
  - Der Adressschlüssel stammt ausschließlich aus `localStorage`. Fehlt er, wird `null` als Text in die URL eingesetzt.
- **Fehlerfälle:** `catch` setzt nur `loading = false` und reicht den Fehler weiter ([L67-L70](../../app/archive/services/archive.service.ts#L67-L70)); die Komponente abonniert ohne Fehler-Callback ([archive.component.ts](../../app/archive/components/archive.component.ts#L48)). Es wird keine Meldung angezeigt.
- **Leerer Treffer:** Text `'NoDataExist'` („Es sind keine Daten vorhanden!“, [archive.component.html](../../app/archive/components/archive.component.html#L51-L53)). Er erscheint nur, wenn `columnArray` ein leeres Array ist, nicht bei `undefined` (siehe Abschnitt 10).
- **Beleg:** siehe oben.

### R-F03 Tabellenspalten dynamisch aus Deskriptoren aufbauen
- **Auslöser:** Erfolgreiches Laden einer nicht leeren Dokumentliste (R-F02).
- **Ablauf** ([archive.service.ts](../../app/archive/services/archive.service.ts#L215-L238)):
  1. `columnArray` wird geleert. Die erste Spalte ist `"Dokumentennr."` (fest, nicht übersetzt) ([L218](../../app/archive/services/archive.service.ts#L218)).
  2. Für jeden Deskriptor des **ersten** Dokuments wird eine Spalte mit `descriptor.name` angelegt ([L219-L221](../../app/archive/services/archive.service.ts#L219-L221)).
  3. Hat der Deskriptor `hasDescription = true`, folgt eine zusätzliche Spalte ohne Überschrift (`""`) für die Beschreibung ([L222-L226](../../app/archive/services/archive.service.ts#L222-L226)).
  4. `columnsCreated = true` (nirgends gelesen).
- **Darstellung:** Kopfzeile „Download“ (fest) + Spalten ([archive.component.html](../../app/archive/components/archive.component.html#L55-L60)). Je Zeile: Download-Icon, `documentKey`, danach je Deskriptor der Wert und optional die Beschreibung ([L62-L77](../../app/archive/components/archive.component.html#L62-L77)).
- **Geschäftsregeln:** Alle Dokumente einer Auswertung haben laut Annahme dieselbe Deskriptorstruktur. Der Code prüft das nicht. Deskriptoren mit `type == 2` werden als Datum formatiert (R-F04).
- **Beleg:** siehe oben.

### R-F04 Datumswerte von Deskriptoren formatieren
- **Auslöser:** Rendering einer Zelle mit `list.type == 2` ([archive.component.html](../../app/archive/components/archive.component.html#L71-L73)).
- **Ablauf** ([archive.service.ts](../../app/archive/services/archive.service.ts#L89-L102)):
  1. Enthält der Wert 8 Ziffern in Folge (Regex `/[0-9]{8}/i`, nicht verankert), wird an Position 4 und 7 ein Leerzeichen eingefügt (`YYYYMMDD` → `YYYY MM DD`).
  2. `new Date("YYYY MM DD")` wird mit `toLocaleDateString` in der aktuellen UI-Sprache (`de_DE` → `de-DE`) formatiert.
  3. Sonst wird der Wert unverändert zurückgegeben.
- **Geschäftsregeln:** Datumsformat des Backends für Typ 2: `YYYYMMDD` (Annahme aus der Regex).
- **Fehlerfälle:** Das Parsen von `"YYYY MM DD"` ist nicht standardisiert. Annahme: Safari/Firefox liefern „Invalid Date“. Die Funktion wird bei jedem Change-Detection-Lauf aus dem Template aufgerufen.

### R-F05 Zeitraum ändern und neu laden
- **Auslöser:** Button „Neu Laden“ (`'Reload'`) ([archive.component.html](../../app/archive/components/archive.component.html#L26-L28)).
- **Ablauf** ([archive.component.ts](../../app/archive/components/archive.component.ts#L66-L73)): `loading = true`, Spalten und Seite leeren, `dateFrom`/`dateTill` per `document.getElementById(...).value` lesen und `loadDocuments()` erneut aufrufen.
- **API:** wie R-F02.
- **Geschäftsregeln:** Keine Validierung (leere Felder, Von > Bis). Native `<input type="date">` ([L11-L24](../../app/archive/components/archive.component.html#L11-L24)).
- **Fehlerfälle:** Bei leerem Feld entsteht ein leeres Pfadsegment (`…//…`). Annahme: Die API antwortet dann mit 404. Es gibt keine Meldung.

### R-F06 Clientseitige Volltextsuche
- **Auslöser:** Button „Suche“ (`'Search'`, Platzhalter `'SearchTerm'`) ruft im Template direkt `archiveService.search(searchInput.value)` auf ([archive.component.html](../../app/archive/components/archive.component.html#L29-L40)).
- **Ablauf** ([archive.service.ts](../../app/archive/services/archive.service.ts#L104-L141)):
  1. Ausgangsmenge ist `_documentsAll`.
  2. Für jedes Dokument werden alle Felder außer `documentKeyEncrypted` und `descriptorList` geprüft (case-insensitive `includes`). Wegen der Bedingung `indexOf(document) !== -1` ([L113](../../app/archive/services/archive.service.ts#L113)) wird ein Treffer dort **nie** übernommen (Bug).
  3. In `descriptorList` werden die Felder `value` und `description` geprüft. Bei Treffer wird das Dokument hinzugefügt, auch mehrfach (keine Duplikatprüfung, [L118-L131](../../app/archive/services/archive.service.ts#L118-L131)).
  4. Bei leerem Suchbegriff wird wieder die Gesamtliste gezeigt ([L137-L140](../../app/archive/services/archive.service.ts#L137-L140)).
- **Geschäftsregeln:** Rein clientseitig, kein API-Aufruf. Die Datumswerte werden im Rohformat (`YYYYMMDD`) durchsucht, nicht im angezeigten Format.
- **Fehlerfälle:** Die Komponente aktualisiert `paginatedDocs` nicht, da das Template die Service-Methode direkt aufruft. Die sichtbare Tabelle ändert sich erst nach einem Paging-Ereignis, nur die Paginator-Länge passt sich an. Die Komponentenmethode `search()` ([archive.component.ts](../../app/archive/components/archive.component.ts#L75-L79)) liest das nicht existierende Element `#searchField` und ist toter Code.

### R-F07 Paging
- **Auslöser:** `mat-paginator` `(page)` ([archive.component.html](../../app/archive/components/archive.component.html#L80-L85)).
- **Ablauf:** `handlePageEvent` schneidet `_documentsForShow` auf `[pageIndex*pageSize, +pageSize)` zu ([archive.component.ts](../../app/archive/components/archive.component.ts#L112-L119)).
- **Geschäftsregeln:** Startgröße 10, Optionen `[25, 50, 75, 100]` (10 ist keine Option). Die Paginator-Beschriftung `'ElementsPerPage'` („Elemente pro Seite“) wird über `MatPaginatorIntl` gesetzt ([L35-L39](../../app/archive/components/archive.component.ts#L35-L39)). Bei Sprachwechsel wird sie per direkter DOM-Manipulation (`innerHTML`) aktualisiert ([L51-L54](../../app/archive/components/archive.component.ts#L51-L54)).

### R-F08 Dokument abrufen, anzeigen oder herunterladen
- **Auslöser:** Klick auf das Download-Icon einer Zeile ([archive.component.html](../../app/archive/components/archive.component.html#L63-L64)).
- **Ablauf:**
  1. `GET archive/getdocument/{documentKeyEncrypted}` ([archive.service.ts](../../app/archive/services/archive.service.ts#L32-L34)).
  2. `documentName` und `documentContent` (Base64) aus der Antwort werden in die Zeile übernommen; ein fehlender Name wird zu `""` ([archive.component.ts](../../app/archive/components/archive.component.ts#L81-L95)).
  3. `getURL()`: MIME-Typ aus `documentExtension` (getrimmt), sonst aus der Endung von `documentName`. Base64 wird per `atob` in ein `Uint8Array` gewandelt, als `Blob` verpackt und als `blob:`-URL zurückgegeben ([archive.service.ts](../../app/archive/services/archive.service.ts#L143-L159)).
  4. `openIFrame()`: Ist die Endung des **Dateinamens** in `supportedFiles` = `pdf, jpg, jpeg, gif, png` ([archive.component.ts](../../app/archive/components/archive.component.ts#L19-L25)) und der Name nicht leer, öffnet ein `MatDialog` (`height: '90%'`, `width: '70%'`) die `DialogComponent` ([L97-L110](../../app/archive/components/archive.component.ts#L97-L110)). Sonst startet ein direkter Download (R-F09).
  5. Der Dialog setzt `iframe#showBlob.src = blobUrl` per DOM ([dialog.component.ts](../../app/archive/components/dialog.component.ts#L20-L22)). Er bietet ein Schließen-Icon und den Button „Download“ ([dialog.component.html](../../app/archive/components/dialog.component.html#L1-L13)).
- **API:** `GET {apiUrl}archive/getdocument/{documentKeyEncrypted}` → `{ documentName, documentContent (Base64), … }`.
- **Geschäftsregeln:** MIME-Mapping ([archive.service.ts](../../app/archive/services/archive.service.ts#L161-L213)):

  | Endung | MIME |
  |--------|------|
  | gif | image/gif |
  | jpeg, jpg | image/jpeg |
  | png | image/png |
  | svg | image/svg+xml |
  | tif, tiff | image/tiff |
  | pdf | application/pdf |
  | txt | text/plain |
  | xls | application/vnd.ms-excel |
  | xlsb | application/vnd.ms-excel.sheet.binary.macroenabled.12 |
  | xlsm | application/vnd.ms-excel.sheet.macroenabled.12 |
  | pptx | application/vnd.openxmlformats-officedocument.presentationml.presentation |
  | sldx | application/vnd.openxmlformats-officedocument.presentationml.slide |
  | ppsx | application/vnd.openxmlformats-officedocument.presentationml.slideshow |
  | potx | application/vnd.openxmlformats-officedocument.presentationml.template |
  | xlsx | application/vnd.openxmlformats-officedocument.spreadsheetml.sheet |
  | xltx | application/vnd.openxmlformats-officedocument.spreadsheetml.template |
  | docx | application/vnd.openxmlformats-officedocument.wordprocessingml.document |
  | *(sonst)* | application/pdf |

  Die Endung des Dateinamens wird klein geschrieben. `documentExtension` wird nur getrimmt, nicht klein geschrieben ([L145-L147](../../app/archive/services/archive.service.ts#L145-L147)).
- **Fehlerfälle:** Kein Fehler-Handler, kein Ladeindikator während des Abrufs. Bei leerer Antwort passiert nichts ([archive.component.ts](../../app/archive/components/archive.component.ts#L84)).

### R-F09 Datei herunterladen
- **Auslöser:** Nicht unterstützter Dateityp in R-F08 oder Button „Download“ im Dialog ([dialog.component.ts](../../app/archive/components/dialog.component.ts#L28-L31)).
- **Ablauf:** Ein temporäres `<a href=blobUrl download=fileName>` wird erzeugt und geklickt. Danach wird die URL sofort mit `URL.revokeObjectURL` freigegeben ([archive.service.ts](../../app/archive/services/archive.service.ts#L76-L82)).
- **Fehlerfälle:** Nach einem Download aus dem Dialog ist die Blob-URL widerrufen; ein zweiter Klick schlägt fehl. Beim Schließen des Dialogs wird die URL nicht freigegeben (Speicherleck). Bei leerem Dateinamen heißt die Datei je nach Browser „download“.

### R-F10 Zurück zum Menü / Aufräumen
- **Auslöser:** Button „Zurück“ (`'Back'`) ([archive.component.html](../../app/archive/components/archive.component.html#L3-L5)); Verlassen der Komponente.
- **Ablauf:** Navigation nach `archive/menu` ([archive.component.ts](../../app/archive/components/archive.component.ts#L126-L128)). `ngOnDestroy` leert nur `columnArray` ([L41-L43](../../app/archive/components/archive.component.ts#L41-L43)); `_documentsAll`/`_documentsForShow` bleiben im Service erhalten.

## 4. Datenmodelle

**EvaluationsModel** ([evaluations.model.ts](../../app/archive/models/evaluations.model.ts#L1-L4))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `EvaluationId` | number | Nummer der Auswertung (Routenparameter). Das Template verwendet `evaluationId`. |
| `EvaluationDesc` | string | Bezeichnung. Das Template verwendet `evaluationDesc`. |

Annahme: Die API liefert camelCase (`evaluationId`, `evaluationDesc`), da das Template sonst nicht funktionieren würde. Das Modell ist falsch typisiert.

**DocumentModel** ([document.model.ts](../../app/archive/models/document.model.ts#L3-L19))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `documentKey` | number | Dokumentnummer (erste Datenspalte). |
| `documentKeyEncrypted` | string | Verschlüsselter Schlüssel für `getdocument`. Von der Suche ausgeschlossen. |
| `documentName` | string | Dateiname. Wird erst durch `getdocument` gefüllt. |
| `documentExtension` | string | Endung, bevorzugt für MIME-Ermittlung. |
| `documentGroup` | number | Dokumentgruppe (nicht angezeigt). |
| `documentGroupName` | string | Name der Gruppe (nicht angezeigt, aber durchsucht). |
| `documentContent` | string | Base64-Inhalt (nur aus `getdocument`). |
| `documentDate` | Date | Dokumentdatum (nicht angezeigt). |
| `eCMDatabase` | boolean | Kennzeichen ECM-Datenbank (nicht verwendet). |
| `bookmark` | string? | optional, nicht verwendet. |
| `documentType` | string | nicht angezeigt. |
| `projectKey` | string | nicht angezeigt. |
| `projectName` | string | nicht angezeigt. |
| `descriptorList` | Descriptor[] | Indexwerte, bilden die dynamischen Spalten. |

**Descriptor** ([descriptor.model.ts](../../app/archive/models/descriptor.model.ts#L1-L8))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `descriptor` | number | ID des Deskriptors. |
| `name` | string | Spaltenüberschrift. |
| `value` | any | Wert; bei `type == 2` Datum `YYYYMMDD`. |
| `type` | number | Datentyp; nur `2` (Datum) wird ausgewertet. |
| `hasDescription` | boolean | Zusätzliche Beschreibungsspalte vorhanden. |
| `description` | string | Beschreibungstext. |

**DocumentGroupModel** ([document-group.model.ts](../../app/archive/models/document-group.model.ts#L1-L4)): `DocumentGroupId: number`, `DocumentGroupCaption: string`. Das Modell ist ungenutzt.

**DialogData** ([dialog.component.ts](../../app/archive/components/dialog.component.ts#L5-L8)): `fileName: string`, `blobUrl: string`.

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET | `archive/getEvaluations` | – | `EvaluationsModel[]` | [archive.service.ts#L38](../../app/archive/services/archive.service.ts#L38) |
| GET | `archive/documentsbyevaluation/{evaluationNo}/{dateFrom}/{dateTill}/{addressKey}` | `evaluationNo` (Routenparameter), `dateFrom`/`dateTill` als `YYYY-MM-DD`, `addressKey` aus `localStorage['address']` | `DocumentModel[]` (ohne Inhalt) | [archive.service.ts#L26-L30](../../app/archive/services/archive.service.ts#L26-L30) |
| GET | `archive/getdocument/{documentKeyEncrypted}` | verschlüsselter Dokumentschlüssel | `DocumentModel` mit `documentName`, `documentContent` (Base64) | [archive.service.ts#L32-L34](../../app/archive/services/archive.service.ts#L32-L34) |

Alle Requests laufen über `CSBHttpClientService` mit `Authorization: Bearer <token>` ([csbhttpclient.service.ts](../../app/core/csbhttpclient.service.ts#L57-L61)).

## 6. Zustände und Fehlerbehandlung

| Zustand | Altsystem | Neu |
|---------|-----------|-----|
| Laden Liste | Spinner bei `archiveService.loading` ([archive.component.html](../../app/archive/components/archive.component.html#L47-L50)) | `MatProgressBar` über der Liste |
| Laden Dokument | keiner | Spinner/Overlay an der Zeile, Button gesperrt |
| Leer | „Es sind keine Daten vorhanden!“ (`NoDataExist`), nur wenn `columnArray` ein leeres Array ist | Leerhinweis immer, wenn 0 Treffer (auch nach Suche) |
| Fehler | keine Meldung; Spinner endet | Snackbar mit übersetztem Text, Wiederholen-Option |
| Offline (PWA) | – | Hinweis „Keine Verbindung“. Dokumente und Listen werden **nicht** im Service Worker gecacht (PWA-9). |

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| R-D01 | M | Lazy-geladene Routen `archive/menu` und `archive/archive/:param` (Pfade kompatibel), geschützt durch `authGuard` **und** einen Feature-Guard auf `showArchive`. | R-1, R-F01, N (Menü) |
| R-D02 | M | Auswertungsliste aus `archive/getEvaluations` als Material-`mat-nav-list` oder Karten (`mat-card`). Das Modell akzeptiert camelCase und PascalCase (`evaluationId`/`EvaluationId`). | R-1, R-F01 |
| R-D03 | S | Gruppierung nach Dokumentgruppe (`documentGroup`/`documentGroupName`), sofern die Daten vorhanden sind. Im Altsystem ist das nicht umgesetzt. Klärung siehe Abschnitt 11. | R-1 |
| R-D04 | M | Zeitraumfilter mit `mat-date-range-input` + `MatDatepicker`. Vorbelegung: heute − 90 Tage bis heute, berechnet in **lokaler** Zeit. Pflichtfelder, Von ≤ Bis; ungültige Eingaben werden vor dem Request abgelehnt (Formularvalidierung mit Fehlermeldung). | R-2, 12.7, R-F02, R-F05 |
| R-D05 | M | Request `archive/documentsbyevaluation/{eval}/{YYYY-MM-DD}/{YYYY-MM-DD}/{addressKey}` unverändert. Der Adressschlüssel kommt aus dem zentralen Adress-Signal (Fallback `localStorage['address']`). Ohne Adresse wird kein Request gesendet; es erscheint ein Hinweis. | R-2, R-F02 |
| R-D06 | M | Dynamische Spalten wie R-F03: „Dokumentennr.“ (übersetzbar), je Deskriptor `name`, optional eine Beschreibungsspalte. Umsetzung mit `mat-table` und dynamischen `matColumnDef`. Pro Zeile wird über `descriptor`-ID zugeordnet, nicht über den Index. | R-2, R-F03 |
| R-D07 | M | Datumsdeskriptoren (`type == 2`, `YYYYMMDD`) werden robust geparst (explizit Jahr/Monat/Tag) und über eine **reine Pipe** in der UI-Sprache formatiert. Kein Parsen über `new Date(string)`. | R-F04 |
| R-D08 | M | Clientseitige Suche korrekt umsetzen: Treffer in Stammfeldern **und** Deskriptorwerten/-beschreibungen, ohne Duplikate, case-insensitive. Datumsdeskriptoren werden zusätzlich im angezeigten Format durchsucht. Die Ergebnisliste aktualisiert sofort (Signal `filteredDocs` als `computed`), Paging springt auf Seite 1. Suche mit Entprellung (300 ms) zusätzlich zum Button. | R-F06, 12.7 „filterbar“ |
| R-D09 | S | Sortierung per `MatSort` auf allen Spalten (Datum chronologisch). | 12.7 „sortierbar“ |
| R-D10 | M | Paging mit `MatPaginator`. Startgröße ist in den Optionen enthalten (z. B. `[10, 25, 50, 100]`). Beschriftungen über eine eigene `MatPaginatorIntl`-Implementierung mit i18n (`ElementsPerPage`), ohne DOM-Manipulation. | R-F07 |
| R-D11 | M | Dokumentabruf `archive/getdocument/{documentKeyEncrypted}` mit Ladeanzeige je Zeile und Fehler-Snackbar. | R-3, R-F08 |
| R-D12 | M | MIME-Mapping gemäß Tabelle in R-F08 übernehmen; Standard `application/pdf`. Die Endung wird normalisiert (trim, lowercase, ohne Punkt). | R-4, R-F08 |
| R-D13 | M | Inline-Anzeige **nur** für die Whitelist `pdf, jpg, jpeg, gif, png` und nur, wenn MIME **und** Dateiendung übereinstimmend zur Whitelist gehören. Alle anderen Typen (insbesondere `svg`, `txt`, Office) werden ausschließlich heruntergeladen. | R-3, R-F08, Abschnitt 10 |
| R-D14 | M | Anzeige im `MatDialog` (Desktop/Tablet). PDF in `<iframe>`/`<object>` mit `sandbox` (ohne `allow-scripts`, ohne `allow-same-origin`), soweit der PDF-Viewer des Browsers das zulässt; sonst Öffnen in neuem Tab. Bilder als `<img>`. Bindung über `DomSanitizer.bypassSecurityTrustResourceUrl` nur für selbst erzeugte `blob:`-URLs, keine DOM-Zugriffe per `getElementById`. | R-3, R-F08 |
| R-D15 | M | Auf Smartphones und iOS/Android-Geräten wird **kein IFrame** verwendet. PDFs werden per Download bzw. Öffnen im nativen Viewer bereitgestellt (`<a download>` bzw. `window.open(blobUrl)` im Klick-Kontext). iOS: Web Share API / `navigator.share({ files })` als Option. Dialoge sind auf Smartphone Vollbild (RS-5). | R-3, RS-5 |
| R-D16 | M | Blob-URLs werden erst nach Abschluss des Downloads bzw. beim Schließen des Dialogs freigegeben (`revokeObjectURL` in `afterClosed`/`DestroyRef`). Mehrfacher Download aus dem Dialog funktioniert. | R-F09 |
| R-D17 | M | Base64-Dekodierung robust (Fehler → Snackbar „Dokument konnte nicht geöffnet werden“). Leerer Dateiname → Fallback `Dokument_<documentKey>.<ext>`. | R-F08, R-F09 |
| R-D18 | M | Zustand pro Komponente bzw. route-scoped Store mit Signals (`documents`, `columns`, `loading`, `error`). Kein Zustand bleibt beim Wechsel der Auswertung oder Adresse erhalten; ein leeres Ergebnis leert die Liste. | R-F02, R-F10 |
| R-D19 | M | Alle Texte übersetzbar (vorhandene Keys `Back`, `DateFrom`, `DateUntil`, `Reload`, `SearchTerm`, `Search`, `NoDataExist`, `ElementsPerPage`, `Download`, `Archive` weiterverwenden). | 3.4 |
| R-D20 | M | Styles ausschließlich in `.css`-Dateien; keine Bootstrap-/Font-Awesome-Klassen; Icons über `mat-icon`. | 3.3 |
| R-D21 | S | Adresswechsel im Header lädt eine geöffnete Dokumentliste neu. | N, R-2 |

**Framework-Bausteine:** `@csb/ui/forms` (`csb-date-range`, `csb-select`), `@csb/ui/data` (`csb-responsive-table`, `csb-filter-bar`), `@csb/ui/files` (`FileService`, `csb-document-viewer`), `@csb/core` (`featureFlagGuard`), `@csb/notifications`. Archivmodelle und Endpunkte bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|---------------------|----------------------|-----------------------|
| Auswertungsmenü | Kachelraster 3–4 Spalten (`mat-card`) | 2 Spalten | einspaltige `mat-nav-list` |
| Filterleiste (Von/Bis, Neu laden, Suche) | eine Zeile | zwei Zeilen (Zeitraum / Suche) | gestapelt, volle Breite; Filter optional in einklappbarem `mat-expansion-panel` |
| Dokumentliste | `mat-table` mit allen dynamischen Spalten, sortierbar | `mat-table`, horizontal scrollbar innerhalb des Containers, erste Spalte (Aktion + Dokumentnr.) fixiert (`sticky`) | **Karten-/Listenansicht**: je Dokument eine Karte mit Dokumentnr. als Titel und den Deskriptoren als Name-Wert-Paare. Die ganze Karte ist tippbar (≥ 44 px). |
| Paginator | volle Variante | volle Variante | kompakt (`hidePageSize` optional) |
| Dokumentanzeige PDF | Dialog ~70 % × 90 %, eingebetteter Viewer | Dialog Vollbild oder 90 %; auf iPadOS/Android: Öffnen im neuen Tab/nativen Viewer | **kein IFrame**: direkter Download bzw. Öffnen im nativen PDF-Viewer (iOS/Android) |
| Dokumentanzeige Bild | Dialog mit `<img>` (skaliert) | Dialog Vollbild | Vollbild-Dialog mit `<img>`, Pinch-Zoom |
| Andere Formate | Download | Download | Download |

## 9. Abnahmekriterien

1. Ohne `showArchive` ist weder Menüpunkt noch Kachel sichtbar; der Direktaufruf von `/archive/menu` leitet auf die Startseite.
2. `/archive/menu` listet alle Auswertungen aus `archive/getEvaluations`; Klick öffnet `/archive/archive/{id}`.
3. Beim Öffnen ist der Zeitraum heute − 90 Tage bis heute (lokale Zeit) vorbelegt; der Request enthält exakt `{eval}/{YYYY-MM-DD}/{YYYY-MM-DD}/{addressKey}`.
4. Von > Bis oder leere Felder verhindern den Request und zeigen eine Validierungsmeldung.
5. Die Tabellenspalten entsprechen „Dokumentennr.“ + Deskriptornamen (+ Beschreibungsspalten); Datumsdeskriptoren `20240131` werden in `de-DE` als `31.1.2024` bzw. lokalisiert angezeigt, in allen Zielbrowsern inkl. Safari.
6. Die Suche nach einem Wert aus einem Stammfeld **oder** einem Deskriptor liefert jedes passende Dokument genau einmal; die Tabelle aktualisiert sofort; leerer Suchbegriff zeigt alle.
7. 0 Treffer zeigt „Es sind keine Daten vorhanden!“ (übersetzt).
8. PDF/JPG/PNG/GIF öffnen auf Desktop im Dialog; „Download“ funktioniert beliebig oft; Office-/TXT-/SVG-Dateien werden nur heruntergeladen.
9. Auf iPhone (Safari) und Android (Chrome) öffnet ein PDF im nativen Viewer bzw. wird heruntergeladen; es wird kein IFrame verwendet.
10. API-Fehler bei Liste und Dokument zeigen eine Snackbar; der Ladeindikator verschwindet.
11. Auf 360 px Breite erscheint die Liste als Karten ohne horizontales Seiten-Scrollen.
12. Archivantworten werden nicht vom Service Worker gecacht.

## 10. Auffälligkeiten im Altcode

1. **Suche defekt:** Die Bedingung `docsContainingSearchTerm.indexOf(document) !== -1` verhindert Treffer in Stammfeldern. Deskriptortreffer werden ohne Duplikatprüfung mehrfach eingefügt ([archive.service.ts#L113](../../app/archive/services/archive.service.ts#L113), [L127](../../app/archive/services/archive.service.ts#L127)).
2. **Suche aktualisiert die Tabelle nicht:** Das Template ruft den Service direkt ([archive.component.html#L37](../../app/archive/components/archive.component.html#L37)); `paginatedDocs` bleibt unverändert. `ArchiveComponent.search()` greift auf das nicht existierende `#searchField` zu ([archive.component.ts#L76](../../app/archive/components/archive.component.ts#L76)).
3. **Veralteter Zustand im Singleton-Service:** `_documentsAll`/`_documentsForShow` werden bei leerer Antwort nicht zurückgesetzt (`_documentsAll` nur bei `list.length > 0`, [archive.service.ts#L59-L63](../../app/archive/services/archive.service.ts#L59-L63)). Nach einem Wechsel der Auswertung oder Adresse kann die Suche Dokumente der vorherigen Abfrage liefern. Annahme: Das kann auch Dokumente einer anderen Adresse betreffen.
4. **Leerhinweis fehlt beim ersten Laden:** `columnArray` ist anfangs `undefined`, daher ist `columnArray?.length == 0` falsch und „Es sind keine Daten vorhanden!“ erscheint nicht ([archive.component.html#L52](../../app/archive/components/archive.component.html#L52)).
5. **Blob-URL/IFrame:** `revokeObjectURL` direkt nach `a.click()` ([archive.service.ts#L81](../../app/archive/services/archive.service.ts#L81)) macht einen zweiten Download im Dialog unmöglich. Beim Schließen des Dialogs wird nicht freigegeben (Leck). Das IFrame ist **nicht** sandboxed und hat über die `blob:`-URL dieselbe Origin wie die App ([dialog.component.ts#L21](../../app/archive/components/dialog.component.ts#L21)). Inline-Anzeige ist zwar auf PDF/Bilder beschränkt, die Prüfung erfolgt aber über die Endung des **Dateinamens**, der MIME-Typ dagegen über `documentExtension` ([archive.service.ts#L145-L147](../../app/archive/services/archive.service.ts#L145-L147) vs. [archive.component.ts#L99](../../app/archive/components/archive.component.ts#L99)). In der Neuentwicklung sind beide zu prüfen und das Element ist zu sandboxen (R-D13/R-D14). Ein `image/svg+xml`-Blob darf nie inline angezeigt werden, weil er Skripte mit der App-Origin ausführen könnte.
6. **Unbekannte Endungen werden als `application/pdf` deklariert** ([archive.service.ts#L210](../../app/archive/services/archive.service.ts#L210)). Das führt bei Download zu falschem Typ. Die Vorgabe R-4 bleibt erhalten, sollte aber für reinen Download unkritisch sein.
7. **Datumsparsing nicht portabel:** `new Date("YYYY MM DD")` ([archive.service.ts#L98](../../app/archive/services/archive.service.ts#L98)); die Regex ist nicht verankert. Methodenaufruf im Template bei jeder Change Detection.
8. **UTC-Vorbelegung:** `toISOString()` für lokale Datumsfelder ([archive.component.ts#L60-L63](../../app/archive/components/archive.component.ts#L60-L63)).
9. **Keine Validierung des Zeitraums**, kein Fehler-Feedback bei allen drei Endpunkten.
10. **Direkte DOM-Zugriffe** (`document.getElementById`, `innerHTML` am Paginator, [archive.component.ts#L53](../../app/archive/components/archive.component.ts#L53), [L62-L71](../../app/archive/components/archive.component.ts#L62-L71)). Stray-Attribut `value="tillValue"` ([archive.component.html#L24](../../app/archive/components/archive.component.html#L24)).
11. **Paginator inkonsistent:** `pageSize` 10 ist nicht in `pageSizeOptions` ([archive.component.html#L82-L83](../../app/archive/components/archive.component.html#L82-L83)).
12. **Toter Code:** `pageCountArray`, `columnsCreated`, `btnClick` im Menü, auskommentiertes Menü-Markup, `DocumentGroupModel`, ungenutzte Module-Imports (`NgxMyDatePickerModule`, `AccordionModule`, `CollapseModule`, `CustomFormsModule`, [archive.module.ts#L24-L27](../../app/archive/archive.module.ts#L24-L27)).
13. **Routing:** `/archive` leitet auf das nicht existierende Kind `archive` um. `**` leitet auf `''` um, das wieder auf `archive` umleitet ([archive.routing.ts#L12-L15](../../app/archive/archive.routing.ts#L12-L15)). Annahme: Das führt zu einer Redirect-Schleife bzw. einem Router-Fehler. Kein Feature-Guard für `showArchive`.
14. **Modell-Casing:** `EvaluationsModel` ist PascalCase, das Template nutzt camelCase ([evaluations.model.ts](../../app/archive/models/evaluations.model.ts#L2-L3) vs. [archive-menu.component.html#L13](../../app/archive/components/archive-menu.component.html#L13)).
15. Fest verdrahtete deutsche Texte „Dokumentennr.“ ([archive.service.ts#L218](../../app/archive/services/archive.service.ts#L218)) und „Download“ ([archive.component.html#L57](../../app/archive/components/archive.component.html#L57)).

## 11. Offene Fragen

1. Liefert `archive/getEvaluations` camelCase (`evaluationId`) oder PascalCase (`EvaluationId`, so in Specs 12.7)? Bitte mit Echtdaten verifizieren.
2. Ist die in R-1 geforderte Gruppierung nach Dokumentgruppen gewünscht? Im Altsystem existiert sie nicht. Liefert `getEvaluations` Gruppeninformationen?
3. Haben alle Dokumente einer Auswertung immer dieselbe Deskriptorstruktur (Reihenfolge, Anzahl)?
4. Welche weiteren `Descriptor.type`-Werte gibt es (z. B. Zahl, Betrag), und sollen sie formatiert werden?
5. Gibt es eine Obergrenze für den Zeitraum bzw. die Trefferzahl (serverseitiges Paging)?
6. Sollen Office-Dateien auf Mobilgeräten über die Web Share API an andere Apps übergeben werden können?
7. Sollen `documentDate`, `documentGroupName`, `projectName` als feste Spalten angezeigt werden (Specs 12.7 nennt „Datum, Projekt“ als Metadaten)?
