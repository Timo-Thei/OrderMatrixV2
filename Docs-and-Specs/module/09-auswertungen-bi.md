# Modul Auswertungen und BI (I)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.10 / 12.9.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.
>
> Hinweis zur Nummerierung: Für dieses Modul gilt das Präfix **I** (Specs.md 4.10 und 12.9).

## 1. Zweck

Das Modul öffnet externe Auswertungen:
1. Den **Analysis-Call**: einen BI-Report-Server (`reportUrl`), an den die Sitzungsdaten des Benutzers (Token, Ablaufzeit, Webpage, Benutzername, optional eine Artikelnummer) per `POST` übergeben werden. Die HTML-Antwort wird in einem neuen Fenster angezeigt.
2. Einen einfachen **BI-Link** im Header-Menü (`biUrl`), der in einem neuen Tab geöffnet wird.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [analysis-call.service.ts](../../app/analysis-call/services/analysis-call.service.ts#L9) | Service | `loadReport(itemKey?)` und Ladestatus-Ereignis `isLoadingLinkEventEmitter` ([L12](../../app/analysis-call/services/analysis-call.service.ts#L12)). In `AppModule` als Root-Provider registriert ([app.module.ts#L69](../../app/app.module.ts#L69)). Es gibt kein eigenes NgModule und keine Komponenten. |
| [home.component.ts](../../app/home/home.component.ts#L77-L82) / [.html](../../app/home/home.component.html#L3-L7) | Aufrufer | Methode `loadReport()` ohne Artikel und Ladeanzeige. |
| [matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L558-L562) / [divsmatrix.html](../../app/ordermatrix/matrix/divsmatrix.html#L240) | Aufrufer | Klick auf die Artikelnummer → `loadReport(item.itemId)`. Der Service-Aufruf ist auskommentiert. Ladeanzeige: [divsmatrix.html#L12-L16](../../app/ordermatrix/matrix/divsmatrix.html#L12-L16). |
| [header.component.ts](../../app/header/header.component.ts#L49-L50) / [.html](../../app/header/header.component.html#L77-L82) | Menü | BI-Link (`biUrl`). |
| [settings.model.ts](../../app/core/settings/settings.model.ts#L12-L18) | Model | Keys `biUrl`, `qmSettings`, `showReport`, `reportUrl`. |

Aufrufer von `loadReport` (vollständige Suche in `src/app`):

| Stelle | Aufruf | Wirksam? |
|--------|--------|----------|
| [home.component.ts#L80-L82](../../app/home/home.component.ts#L80-L82) | `analysisCallService.loadReport()` | **Nein:** Die Methode ist in [home.component.html](../../app/home/home.component.html#L1-L104) an kein Element gebunden. |
| [matrix.component.ts#L559-L562](../../app/ordermatrix/matrix/matrix.component.ts#L559-L562) | `// this.analysisCallService.loadReport(itemId);` | **Nein:** auskommentiert mit „TODO NEH 07.05.20 der Parameter muss noch auf dem BI Server angepasst werden“. Der Link in [divsmatrix.html#L240](../../app/ordermatrix/matrix/divsmatrix.html#L240) ist trotzdem klickbar und ohne Wirkung. |

Ergebnis: Der Analysis-Call ist im Altsystem implementiert, über die Oberfläche aber **nicht erreichbar**.

### 2.2 Routen und Guards

Das Modul hat keine eigenen Routen und keine Guards. Der Report öffnet sich außerhalb der Anwendung in einem neuen Fenster, der BI-Link in einem neuen Tab.

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `reportUrl` | string (absolute URL) | Ziel des `POST` im Analysis-Call ([analysis-call.service.ts#L66-L68](../../app/analysis-call/services/analysis-call.service.ts#L66-L68)). In `HomeComponent` gelesen, aber nicht verwendet ([home.component.ts#L49](../../app/home/home.component.ts#L49)). Wert: `"http://mz3198srv3:8892/biclient/analysis"` ([settings.json#L34](../../assets/settings.json#L34)). |
| `showReport` | boolean | Im Modell definiert ([settings.model.ts#L17](../../app/core/settings/settings.model.ts#L17)), Wert `true` ([settings.json#L33](../../assets/settings.json#L33)). Wird im Code **nirgends ausgewertet**. Laut I-1 soll das Flag den Einstiegspunkt steuern. |
| `biUrl` | string | Ist der Wert nicht `''`, erscheint im Header ein Link „BI“ mit `target="_blank"` ([header.component.html#L77-L82](../../app/header/header.component.html#L77-L82), [header.component.ts#L50](../../app/header/header.component.ts#L50)). Wert: `""` ([settings.json#L20](../../assets/settings.json#L20)). |
| `qmSettings` | Objekt `{ costCenter: number, testInstructions: number[] }` | Gehört **nicht** zum BI-Modul. `costCenter` wird nur im (deaktivierten) Reklamationsmodul für `claimsmanagement/getqmsamples/{addressId}/{itemId}/{costCenter}` verwendet ([claims.service.ts#L87-L99](../../app/claims/shared/claims.service.ts#L87-L99)). `testInstructions` wird nirgends gelesen. Wert: [settings.json#L22-L29](../../assets/settings.json#L22-L29). Der Key bleibt für die Kompatibilität erhalten (E-5) und ist Teil der Spezifikation Reklamationen (RK). |

Weitere Eingangsgrößen aus `localStorage` (keine settings-Keys):

| Key | Gesetzt in | Inhalt |
|-----|-----------|--------|
| `auth_token` | [authentication.service.ts#L57](../../app/authentication/shared/authentication.service.ts#L57), [L115](../../app/authentication/shared/authentication.service.ts#L115) | Bearer-Token |
| `expires` | [authentication.service.ts#L48](../../app/authentication/shared/authentication.service.ts#L48), aktualisiert in [app.component.ts#L95](../../app/app.component.ts#L95) | Ablaufzeitpunkt |
| `Webpage` | [authentication.service.ts#L52](../../app/authentication/shared/authentication.service.ts#L52) (Feld `Webpage` der Login-Antwort) | Webpage-Kennung des Benutzers |
| `userName` | [authentication.service.ts#L38](../../app/authentication/shared/authentication.service.ts#L38) (schon **vor** erfolgreichem Login) | Benutzername |

## 3. Funktionen

### I-F01 BI-Report über Analysis-Call öffnen (ohne Artikel)
- **Auslöser:** `analysisCallService.loadReport()` ohne Parameter. Vorgesehen für die Startseite ([home.component.ts#L77-L82](../../app/home/home.component.ts#L77-L82)), dort aber nicht erreichbar (siehe 2.1).
- **Ablauf** ([analysis-call.service.ts#L31-L92](../../app/analysis-call/services/analysis-call.service.ts#L31-L92)):
  1. `isLoadingLinkEventEmitter.next(true)` ([L33](../../app/analysis-call/services/analysis-call.service.ts#L33)).
  2. Header setzen: `Content-Type: application/json`, `If-Modified-Since: Mon, 26 Jul 1997 05:00:00 GMT`, `Cache-Control: no-cache`, `Pragma: no-cache`, `Access-Control-Allow-Origin: *` ([L36-L40](../../app/analysis-call/services/analysis-call.service.ts#L36-L40)).
  3. Aus `localStorage` werden `auth_token`, `expires`, `Webpage` und `userName` gelesen ([L42-L45](../../app/analysis-call/services/analysis-call.service.ts#L42-L45)).
  4. Ist ein Token vorhanden, wird der Header `Authorization: Bearer <token>` gesetzt ([L47-L49](../../app/analysis-call/services/analysis-call.service.ts#L47-L49)).
  5. Nur wenn **alle vier** Werte vorhanden sind, werden zusätzlich die Header `expires`, `Webpage` und `userName` gesetzt ([L51-L54](../../app/analysis-call/services/analysis-call.service.ts#L51-L54)).
  6. Body (JSON-String): `{ "Authorization": "Bearer <token>", "Webpage": <webpage>, "expires": <expires>, "userName": <userName> }` ([L63](../../app/analysis-call/services/analysis-call.service.ts#L63)).
  7. Settings laden, `reportUrl` merken, `POST reportUrl` mit Body und Headern über das **rohe** Angular-`Http` (nicht `CSBHttpClientService`, also ohne `apiUrl`-Präfix und ohne globale 401-Behandlung) ([L66-L68](../../app/analysis-call/services/analysis-call.service.ts#L66-L68)).
  8. Erfolg: `window.open()` öffnet ein leeres Fenster. Die HTML-Antwort wird per `document.write(response.text())` hineingeschrieben, danach `location.hash = reportUrl`. Zum Schluss `isLoadingLinkEventEmitter.next(false)` ([L69-L74](../../app/analysis-call/services/analysis-call.service.ts#L69-L74)).
- **API:** `POST {reportUrl}` (externer BI-Server, absolute URL). Header: siehe Schritte 2, 4, 5. Body: siehe Schritt 6. Antwort: HTML-Seite (Text).
- **Geschäftsregeln:** Die Token-Daten werden doppelt übertragen (Header und Body). Der Report-Server muss CORS mit den Custom-Headern `expires`, `Webpage`, `userName`, `Authorization` erlauben (Preflight).
- **Fehlerfälle:**
  - Ein Wert fehlt → Toast (Fehler) mit Titel „Fehlende Parameter“ und Text „Ein oder mehrere Parameter zum Laden des Links existieren nicht“, Ladeanzeige aus ([L84-L91](../../app/analysis-call/services/analysis-call.service.ts#L84-L91)).
  - HTTP-Fehler → Toast (Fehler) mit Titel „Verbindungsfehler“ und Text `error.statusText` bzw. „Verbindung zu dem Report konnte nicht hergestellt werden“, Ladeanzeige aus ([L75-L83](../../app/analysis-call/services/analysis-call.service.ts#L75-L83); im Code markiert mit „TODO Übersetzung“).
  - Popup-Blocker: Da `window.open()` asynchron nach dem HTTP-Request aufgerufen wird (außerhalb der Benutzergeste), liefert es typischerweise `null`. Annahme: `reportSite.document` wirft dann eine `TypeError`, und die Ladeanzeige bleibt dauerhaft sichtbar, weil `next(false)` nicht mehr erreicht wird.

### I-F02 Artikelbezogenen Report öffnen (mit `itemKey`)
- **Auslöser:** Klick auf die Artikelnummer in der Matrix ([divsmatrix.html#L239-L241](../../app/ordermatrix/matrix/divsmatrix.html#L239-L241)) → `MatrixComponent.loadReport(item.itemId)` ([matrix.component.ts#L558-L562](../../app/ordermatrix/matrix/matrix.component.ts#L558-L562)).
- **Ablauf (vorgesehen):** wie I-F01. Der Body enthält zusätzlich `"itemKey": <itemId>` ([analysis-call.service.ts#L60-L61](../../app/analysis-call/services/analysis-call.service.ts#L60-L61)).
- **Ist-Zustand:** Der Service-Aufruf ist auskommentiert; der Klick bewirkt nichts. Die Artikelnummer ist trotzdem als Link mit `cursor-pointer` gestaltet ([divsmatrix.html#L239](../../app/ordermatrix/matrix/divsmatrix.html#L239)).
- **Geschäftsregeln:** `if (itemKey)` behandelt `0` als „kein Artikel“.
- **Beleg:** siehe oben.

### I-F03 Ladeanzeige während des Analysis-Calls
- **Auslöser:** `isLoadingLinkEventEmitter` (`true`/`false`).
- **Ablauf:** Startseite und Matrix abonnieren das Ereignis ([home.component.ts#L54-L56](../../app/home/home.component.ts#L54-L56), [matrix.component.ts#L294-L296](../../app/ordermatrix/matrix/matrix.component.ts#L294-L296)). Sie zeigen ein `<h1>` mit Spinner und Übersetzungs-Key `'LoadingAnalysisLink'` ([home.component.html#L3-L7](../../app/home/home.component.html#L3-L7), [divsmatrix.html#L12-L16](../../app/ordermatrix/matrix/divsmatrix.html#L12-L16)).
- **Fehlerfälle:** Der Key `LoadingAnalysisLink` fehlt in allen Dateien `assets/i18n/*.json` (0 Treffer). Neben dem Spinner erscheint daher kein bzw. ein leerer Text. Die Startseite beendet ihr Abonnement in `ngOnDestroy` ([home.component.ts#L68-L70](../../app/home/home.component.ts#L68-L70)).

### I-F04 BI-Link im Header
- **Auslöser:** Menüklick auf „BI“.
- **Ablauf:** `<a [attr.href]="biUrl" target="_blank">` mit Icon `fa-table` und Text „BI“ (fest, nicht übersetzt), sichtbar bei `biUrl !== ''` ([header.component.html#L77-L82](../../app/header/header.component.html#L77-L82)).
- **Geschäftsregeln:** Es werden keine Benutzerdaten übergeben, die URL wird unverändert geöffnet. Der Link liegt im Block für angemeldete Benutzer ([header.component.html#L19-L21](../../app/header/header.component.html#L19-L21)).
- **Fehlerfälle:** Fehlt der Key in `settings.json` (`undefined`), ist `undefined !== ''` wahr. Annahme: Der Link wird dann ohne `href` angezeigt. Ein `rel="noopener"` ist nicht gesetzt.

### I-F05 Auswertungs-Einstieg über `showReport` (nur konfiguriert)
- **Ist-Zustand:** `showReport` ist in Modell und `settings.json` vorhanden, wird aber an keiner Stelle gelesen (Suche in `src/app`: nur [settings.model.ts#L17](../../app/core/settings/settings.model.ts#L17)). Einen sichtbaren Einstieg „Auswertung“ gibt es im Altsystem nicht.
- **Bezug:** I-1 fordert, dass `showReport` den Auswertungs-Link steuert.

## 4. Datenmodelle

**Request-Body Analysis-Call** (anonymes Objekt, [analysis-call.service.ts#L60-L64](../../app/analysis-call/services/analysis-call.service.ts#L60-L64))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `Authorization` | string | `"Bearer " + auth_token` |
| `Webpage` | string | Wert `Webpage` aus der Login-Antwort |
| `expires` | string | Ablaufzeitpunkt der Sitzung (aus `localStorage`) |
| `userName` | string | Benutzername |
| `itemKey` | number (optional) | Artikelnummer (nur bei I-F02) |

**Settings-Ausschnitt** ([settings.model.ts](../../app/core/settings/settings.model.ts#L12-L18), [L45-L48](../../app/core/settings/settings.model.ts#L45-L48))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `biUrl` | string | URL des BI-Links im Header; `""` = aus |
| `showReport` | boolean | Auswertungs-Einstieg anzeigen (Soll gemäß I-1) |
| `reportUrl` | string | Ziel des Analysis-Calls |
| `qmSettings.costCenter` | number | Kostenstelle für QM-Stichproben (Reklamationen) |
| `qmSettings.testInstructions` | number[] | Prüfanweisungen (ungenutzt) |

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| POST | `{reportUrl}` (extern, absolut; nicht `apiUrl`) | Header `Authorization: Bearer <token>`, `expires`, `Webpage`, `userName`, `Content-Type: application/json`, No-Cache-Header; Body siehe Abschnitt 4 | HTML (Text) | [analysis-call.service.ts#L68](../../app/analysis-call/services/analysis-call.service.ts#L68) |
| GET (Navigation) | `{biUrl}` | – | externe Seite | [header.component.html#L79](../../app/header/header.component.html#L79) |

Die Backend-API (`apiUrl`) wird von diesem Modul nicht genutzt.

## 6. Zustände und Fehlerbehandlung

| Zustand | Altsystem | Neu |
|---------|-----------|-----|
| Laden | `<h1>` mit Spinner, Key `LoadingAnalysisLink` (fehlt in i18n) | Button im Ladezustand (`mat-progress-spinner` im Button) bzw. `MatProgressBar`, übersetzter Text |
| Fehlende Sitzungsdaten | Toast „Fehlende Parameter“ | Snackbar (übersetzt); Einstieg nur bei aktiver Sitzung sichtbar |
| HTTP-Fehler | Toast „Verbindungsfehler“ | Snackbar (übersetzt), ohne Rohdaten (T-3) |
| Popup blockiert | Absturz/Spinner bleibt (Annahme) | Hinweis mit Link zum manuellen Öffnen (12.9 Akzeptanz) |
| Offline (PWA) | – | Einstieg deaktiviert mit Hinweis „Keine Verbindung“ |

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| I-D01 | M | Einstieg „Auswertung“ (Startseite als `mat-card`/Kachel und Menüeintrag) nur bei `showReport === true` **und** nicht leerer `reportUrl`. Die Keys `showReport`, `reportUrl`, `biUrl`, `qmSettings` bleiben unverändert lesbar (E-5). | I-1, I-F05 |
| I-D02 | M | BI-Link im Menü nur bei nicht leerer `biUrl` (auch `undefined`/`null` gilt als leer). Öffnen in neuem Tab mit `rel="noopener noreferrer"`; Beschriftung übersetzbar; Icon `mat-icon`. | I-2, I-F04 |
| I-D03 | M | Das Öffnen des Reports erfolgt **in der Benutzergeste**: Das Fenster wird synchron im Klick-Handler geöffnet, danach befüllt bzw. navigiert. Ist `window.open` blockiert (`null`), erscheint eine Snackbar/ein Dialog mit Link zum manuellen Öffnen. Die Ladeanzeige endet in jedem Fall (`finalize`). | 12.9 Akzeptanz, I-F01 |
| I-D04 | M | **Keine Zugangsdaten in der URL** (Query/Fragment). Kein `location.hash = reportUrl` mit Sitzungsdaten. | 12.9, I-F01 |
| I-D05 | M | Der Report-HTML-Text wird **nicht** per `document.write` in ein Fenster mit App-Origin geschrieben. Zielbild (Abstimmung mit BI-Server, Abschnitt 11): (a) Formular-POST (`<form method="post" target="_blank">`) direkt an `reportUrl`, sodass die Seite in der Origin des Report-Servers läuft, oder (b) der Server liefert eine kurzlebige Einmal-URL bzw. ein Einmal-Ticket statt des Sitzungstokens. Übergangsweise, falls der bestehende Vertrag zwingend ist: Anzeige der Antwort in einem `sandbox`-IFrame (ohne `allow-same-origin`) bzw. als `blob:`-Dokument ohne Zugriff auf `window.opener`. | 12.9, I-F01 |
| I-D06 | M | Die Übergabe des Bearer-Tokens an `reportUrl` ist nur über **HTTPS** zulässig. Bei `http:`-URLs in Produktion wird der Aufruf mit Hinweis verweigert (Konfigurationsfehler). Das Token wird nur einmal übertragen (Header **oder** Body gemäß Abstimmung, nicht doppelt). | 6.3, 7 Sicherheit, I-F01 |
| I-D07 | M | Vertragskompatibilität, solange keine Änderung vereinbart ist: Body-Felder `Authorization`, `Webpage`, `expires`, `userName`, optional `itemKey`. Die Werte kommen aus dem zentralen Auth-Store (Signals), nicht direkt aus `localStorage`. Der wirkungslose Request-Header `Access-Control-Allow-Origin` entfällt (Specs 2.3 Nr. 5). | I-1, I-F01 |
| I-D08 | S | Artikelbezogener Report (`itemKey`) aus der Matrix nur, wenn fachlich freigegeben (TODO im Altcode „Parameter muss noch auf dem BI Server angepasst werden“). Bis dahin wird die Artikelnummer **nicht** als Link dargestellt. `itemKey = 0` wird korrekt übertragen (Prüfung auf `!= null`). | I-F02 |
| I-D09 | M | Fehlermeldungen übersetzbar: „Fehlende Parameter“ / „Ein oder mehrere Parameter zum Laden des Links existieren nicht“, „Verbindungsfehler“ / „Verbindung zu dem Report konnte nicht hergestellt werden“, Ladetext `LoadingAnalysisLink` (Key in allen Sprachdateien ergänzen). | T-1, T-3, I-F01, I-F03 |
| I-D10 | M | `AnalysisCallService` als `providedIn: 'root'`; Ladezustand als `signal<boolean>` statt `EventEmitter`. | 3.1 |
| I-D11 | S | Abgelaufene Sitzung (`expires` in der Vergangenheit) wird vor dem Aufruf erkannt und führt zur Anmeldung, nicht zu einem Report-Fehler. | 12.1, I-F01 |
| I-D12 | M | `qmSettings` bleibt im Konfigurationsmodell mit Typ `{ costCenter: number; testInstructions: number[] }` erhalten. Die Verwendung ist im Modul Reklamationen (RK) spezifiziert. | E-5 |
| I-D13 | M | Report- und BI-Requests werden nicht vom Service Worker abgefangen bzw. gecacht (`dataGroups` ohne externe Report-URL; Navigation zu externer URL außerhalb `scope`). | PWA-9 |

**Framework-Bausteine:** `@csb/ui/navigation` (externe `NavItem`-Links), `@csb/ui/files` (`FileService` mit Popup-Blocker-Hinweis), `@csb/auth` (Token nur an `API_URL`, FW-AUTH-D10). Die Übergabe der Benutzerdaten an den Report bleibt in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|---------------------|----------------------|-----------------------|
| Einstieg „Auswertung“ | Kachel auf Startseite + Menüeintrag in der Toolbar | Kachel + Eintrag im einklappbaren Menü | Kachel (volle Breite) + Eintrag im Drawer bzw. „Mehr“-Menü der Bottom-Navigation |
| BI-Link | Toolbar-Eintrag mit Icon + Text | Icon mit Tooltip | Eintrag im Drawer |
| Report-Anzeige | neuer Browser-Tab | neuer Tab | neuer Tab. Im **PWA-Standalone-Modus** öffnet die externe URL im System-Browser bzw. in einer In-App-Browser-Ansicht, da sie außerhalb des Manifest-`scope` liegt. Der Rückweg in die App bleibt möglich. |
| Ladeanzeige | Spinner im Button/Kachel | wie Desktop | wie Desktop, Touch-Ziel ≥ 44 px |
| Popup-blockiert-Hinweis | Snackbar mit Aktion „Öffnen“ | wie Desktop | Snackbar oberhalb der Bottom-Navigation |

## 9. Abnahmekriterien

1. `showReport: false` oder leere `reportUrl` → kein Auswertungs-Einstieg sichtbar.
2. `biUrl: ""` oder fehlender Key → kein BI-Link; gesetzte `biUrl` öffnet in neuem Tab mit `rel="noopener noreferrer"`.
3. Ein Klick auf „Auswertung“ öffnet den Report in einem neuen Tab, ohne dass der Popup-Blocker von Chrome, Safari (macOS/iOS) oder Firefox eingreift. Ist er dennoch blockiert, erscheint ein Hinweis mit Link.
4. Im Netzwerkprotokoll enthält keine URL (Query/Fragment) Token, Benutzername oder Ablaufzeit.
5. Die Report-Seite hat keinen Zugriff auf `window.opener` bzw. den Storage der App (Prüfung im Browser über die Konsole des Report-Fensters).
6. Bei `http:`-`reportUrl` im Produktionsbuild wird der Aufruf mit Konfigurationshinweis abgelehnt.
7. Fehlende Sitzungsdaten bzw. ein HTTP-Fehler zeigen die übersetzten Meldungen; die Ladeanzeige endet immer.
8. Der Text `LoadingAnalysisLink` ist in allen aktiven Sprachen vorhanden.
9. Eine bestehende `settings.json` mit `showReport`, `reportUrl`, `biUrl`, `qmSettings` wird ohne Änderung geladen.

## 10. Auffälligkeiten im Altcode

1. **Token-Weitergabe an externen Server über HTTP:** Das Bearer-Token wird im Header **und** im JSON-Body an `reportUrl` gesendet ([analysis-call.service.ts#L48](../../app/analysis-call/services/analysis-call.service.ts#L48), [L61-L63](../../app/analysis-call/services/analysis-call.service.ts#L61-L63)). Die konfigurierte URL ist unverschlüsseltes `http://` mit internem Hostnamen ([settings.json#L34](../../assets/settings.json#L34)). Das Token ist damit im Netz mitlesbar und dem Report-Server vollständig ausgeliefert; er kann damit die gesamte Backend-API im Namen des Benutzers aufrufen.
2. **`document.write` fremden HTMLs in ein Fenster mit App-Origin:** `window.open()` ohne URL erzeugt `about:blank` mit der Origin der App. Die per `document.write` eingefügte Report-Antwort ([L70-L71](../../app/analysis-call/services/analysis-call.service.ts#L70-L71)) läuft damit **in der Origin der App** und hat Zugriff auf `window.opener` und `localStorage` (inkl. `auth_token`). Ein kompromittierter oder manipulierter Report-Server (Man-in-the-Middle bei HTTP) kann so XSS mit vollem Sitzungszugriff ausführen. Annahme: Relative Ressourcen-URLs der Report-Seite werden gegen die App-URL aufgelöst und schlagen fehl.
3. **`location.hash = reportUrl`** ([L72](../../app/analysis-call/services/analysis-call.service.ts#L72)) hat keine erkennbare fachliche Funktion. Annahme: Der Zweck war eine Anzeige der URL in der Adressleiste.
4. **Popup-Blocker/Absturz:** `window.open()` wird asynchron aufgerufen; der Rückgabewert wird nicht auf `null` geprüft ([L70](../../app/analysis-call/services/analysis-call.service.ts#L70)). Die Ladeanzeige kann hängen bleiben.
5. **Wirkungsloser bzw. schädlicher Header** `Access-Control-Allow-Origin: *` im Request ([L40](../../app/analysis-call/services/analysis-call.service.ts#L40)). Die Custom-Header `expires`/`Webpage`/`userName` erzwingen einen CORS-Preflight.
6. **Funktion nicht erreichbar:** `HomeComponent.loadReport()` ist nicht im Template gebunden. Der Matrix-Aufruf ist auskommentiert, der Link aber sichtbar ([matrix.component.ts#L560-L561](../../app/ordermatrix/matrix/matrix.component.ts#L560-L561), [divsmatrix.html#L240](../../app/ordermatrix/matrix/divsmatrix.html#L240)).
7. **`showReport` ungenutzt** ([settings.model.ts#L17](../../app/core/settings/settings.model.ts#L17)); `reportUrl` in `HomeComponent` gelesen, aber ungenutzt ([home.component.ts#L49](../../app/home/home.component.ts#L49)).
8. **Fehlender i18n-Key** `LoadingAnalysisLink` in allen Sprachdateien. Fest verdrahtete deutsche Meldungen („TODO Übersetzung“, [L78](../../app/analysis-call/services/analysis-call.service.ts#L78)) und Menütext „BI“.
9. **`userName` im Storage vor erfolgreichem Login** ([authentication.service.ts#L38](../../app/authentication/shared/authentication.service.ts#L38)). Nach einem Fehllogin kann ein falscher Benutzername übertragen werden.
10. **`if (itemKey)`** behandelt die Artikelnummer `0` als fehlend ([L60](../../app/analysis-call/services/analysis-call.service.ts#L60)).
11. **BI-Link ohne `rel="noopener"`** und mit Bedingung `biUrl !== ''`, die bei fehlendem Key `true` ergibt ([header.component.html#L77-L80](../../app/header/header.component.html#L77-L80)).
12. **Ladezustand über `EventEmitter` im Service** ([L12](../../app/analysis-call/services/analysis-call.service.ts#L12)). Jede Komponente muss selbst abonnieren und abmelden. Das geschieht korrekt in `HomeComponent` ([home.component.ts#L68-L70](../../app/home/home.component.ts#L68-L70)) und `MatrixComponent` ([matrix.component.ts#L141-L142](../../app/ordermatrix/matrix/matrix.component.ts#L141-L142)). Mit einem Signal (I-D10) entfällt das.

## 11. Offene Fragen

1. Welchen Vertrag erwartet der BI-Server (`/biclient/analysis`) verbindlich: Token im Header, im Body oder in beiden? Ist eine Umstellung auf Einmal-Ticket oder Formular-POST in neuem Fenster (Seite in Server-Origin) möglich?
2. Wird `reportUrl` in allen Kundenumgebungen per HTTPS bereitgestellt?
3. Soll der artikelbezogene Report (`itemKey`) aktiviert werden? Ist der BI-Server inzwischen angepasst (TODO vom 07.05.20)?
4. Wo soll der Einstieg „Auswertung“ erscheinen (Startseite, Menü, beides)? Im Altsystem gibt es keinen sichtbaren Einstieg.
5. Soll `biUrl` ebenfalls Sitzungsinformationen erhalten (SSO), oder bleibt es ein reiner Link?
6. Wie verhält sich der Report im PWA-Standalone-Modus auf iOS? Ist ein Öffnen im System-Browser akzeptabel?
