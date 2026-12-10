# Modul Mail-Postfach (P)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.9 / 12.8.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Das Mail-Postfach zeigt dem angemeldeten Kunden Nachrichten aus dem CSB-Mailmanager. Der Header zeigt die Anzahl ungelesener Mails. Ein Klick öffnet ein seitliches Listenpanel. Ein Klick auf eine Mail zeigt Absender, Datum, Betreff, HTML-Text und Anhänge in einem Dialog. Anhänge können heruntergeladen werden. Beim Laden ungelesener Mails erscheint zusätzlich eine Toast-Benachrichtigung.

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [mail.module.ts](../../app/mail/mail.module.ts#L14) | NgModule | Deklariert die vier Komponenten und stellt `MailService`, `MailTextService` und `EmitterService` bereit ([L21-L25](../../app/mail/mail.module.ts#L21-L25)). Exportiert `PopupMailComponent`, `MailListComponent`, `HeaderMailButtonComponent`. Eager in `AppModule` importiert ([app.module.ts](../../app/app.module.ts#L56)). |
| [header-mail-button.component.ts](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L15) / [.html](../../app/mail/components/header-mail-button/header-mail-button.component.html#L1) | Component | Zähler ungelesener Mails im Header, Umschalten des Listenpanels. |
| [mailsList.component.ts](../../app/mail/components/mailsList/mailsList.component.ts#L17) / [.html](../../app/mail/components/mailsList/mailsList.component.html#L1) / [.css](../../app/mail/components/mailsList/mailsList.component.css#L1) | Component | Seitliches Panel mit Mailliste, Öffnen des Dialogs, Auslösen der Benachrichtigung, Schließen bei Klick außerhalb. |
| [popupMail.component.ts](../../app/mail/components/popupMail/popupMail.component.ts#L17) / [.html](../../app/mail/components/popupMail/popupMail.component.html#L1) | Component (Dialog) | Detailansicht einer Mail. |
| [mail-attachement.component.ts](../../app/mail/components/mail-attachement/mail-attachement.component.ts#L28) (Inline-Template [L14-L25](../../app/mail/components/mail-attachement/mail-attachement.component.ts#L14-L25)) | Component | Buttons je Anhang, Download über FileSaver. |
| [mail.service.ts](../../app/mail/services/mail.service.ts#L8) | Service | Laden der Mailliste, Cache `mails`. |
| [mailText.service.ts](../../app/mail/services/mailText.service.ts#L9) | Service | Laden des Mail-Texts, Laden des Anhangs als Data-URL, MIME-Erkennung und Base64-Dekodierung. |
| [mail.model.ts](../../app/mail/models/mail.model.ts#L3), [mailText.model.ts](../../app/mail/models/mailText.model.ts#L3), [mailAttachement.ts](../../app/mail/models/mailAttachement.ts#L1) | Model | Datenmodelle. |
| Einbindung: [header.component.html](../../app/header/header.component.html#L84-L85), [app.component.html](../../app/app.component.html#L7-L10), [app.component.ts](../../app/app.component.ts#L42-L51), [toast-notifications.component.ts](../../app/toast-notifications/components/toast-notifications.component.ts#L33-L73) | – | Header-Button, Panel-Steuerung über Ereignis `state`, Toast für neue Mails. |

Die Kommunikation läuft über den Ereignisbus `EmitterService` ([emitter.service.ts](../../app/shared/services/emitter.service.ts#L4-L13)) mit den Kanälen:

| Kanal | Sender | Empfänger | Nutzlast |
|-------|--------|-----------|----------|
| `state` | Header-Button ([L52](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L52), [L89](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L89)) | `AppComponent` ([L43](../../app/app.component.ts#L43)), MailList ([L52](../../app/mail/components/mailsList/mailsList.component.ts#L52)) | `'in'` / `'out'` |
| `countMails` | MailList ([L114](../../app/mail/components/mailsList/mailsList.component.ts#L114), [L143](../../app/mail/components/mailsList/mailsList.component.ts#L143)) | Header-Button ([L44-L48](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L44-L48)) | Anzahl ungelesen |
| `closeMailMenu` | MailList ([L122](../../app/mail/components/mailsList/mailsList.component.ts#L122), [L158](../../app/mail/components/mailsList/mailsList.component.ts#L158)) | Header-Button ([L50-L53](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L50-L53)) | – |
| `popupmail` | MailList ([L147](../../app/mail/components/mailsList/mailsList.component.ts#L147)) | PopupMail ([L37](../../app/mail/components/popupMail/popupMail.component.ts#L37)) | `{ id, senderId, attachements }` |
| `mails` | MailList ([L79](../../app/mail/components/mailsList/mailsList.component.ts#L79)) | Toast ([toast-notifications.component.ts#L34](../../app/toast-notifications/components/toast-notifications.component.ts#L34)) | neue ungelesene Mails |

### 2.2 Routen und Guards

Das Modul hat **keine eigenen Routen**. Header-Button und Panel erscheinen nur, wenn der Benutzer angemeldet ist (`authenticationService.loginModel.isAuth`, [header.component.html#L84](../../app/header/header.component.html#L84), [app.component.html#L7](../../app/app.component.html#L7)). Der Header-Button erscheint zusätzlich nur bei `showMails`.

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `showMails` | boolean | Blendet den Header-Button ein ([header.component.ts#L53](../../app/header/header.component.ts#L53), [header.component.html#L84](../../app/header/header.component.html#L84)) und steuert, ob der Button beim Erzeugen Mails lädt ([header-mail-button.component.ts#L32-L36](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L32-L36)). Wert in [settings.json#L32](../../assets/settings.json#L32): `true`. |
| `apiUrl` | string | Basis-URL der Mail-Endpunkte ([csbhttpclient.service.ts#L41-L52](../../app/core/csbhttpclient.service.ts#L41-L52)). |

## 3. Funktionen

### P-F01 Anzahl ungelesener Mails im Header anzeigen
- **Auslöser:** Erzeugen des Header-Buttons nach dem Login (bei `showMails`).
- **Ablauf:**
  1. Settings laden. Bei `showMails` wird `loadMails()` aufgerufen ([header-mail-button.component.ts#L32-L36](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L32-L36)).
  2. `isLoading = true`. Angezeigt werden Spinner und „E-Mails werden geladen“ ([.html#L9](../../app/mail/components/header-mail-button/header-mail-button.component.html#L9)).
  3. `GET mailmanager/getmails/`. Alle Mails mit `status == 1` werden in `mails` übernommen, `count = mails.length` ([.ts#L58-L73](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L58-L73)).
  4. Anzeige: bei `count > 0` Icon `fa-envelope` und „E-Mails: {count}“; bei `count == 0` Icon `fa-envelope-open` und „Keine neuen Mails“ ([.html#L1-L8](../../app/mail/components/header-mail-button/header-mail-button.component.html#L1-L8)).
  5. Später aktualisiert der Kanal `countMails` den Zähler ([.ts#L44-L48](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L44-L48)).
- **API:** `GET {apiUrl}mailmanager/getmails/`.
- **Geschäftsregeln:** `status == 1` bedeutet ungelesen, `status == 3` bedeutet gelesen (abgeleitet aus Icons, [mailsList.component.html#L6-L8](../../app/mail/components/mailsList/mailsList.component.html#L6-L8)).
- **Fehlerfälle:** Der Fehler-Callback setzt nur `isLoading = false` ([.ts#L70-L72](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L70-L72)). `count` bleibt `undefined`: Es wird kein Icon gezeigt, aber der Text „Keine neuen Mails“.
- **Hinweis:** Ein Polling alle 5 s ist auskommentiert ([.ts#L40-L42](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L40-L42)). `loadCount()` ([L74-L81](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L74-L81)) wird nirgends aufgerufen.

### P-F02 Mail-Panel öffnen und schließen
- **Auslöser:** Klick auf den Header-Button; Klick außerhalb des Panels; Öffnen einer Mail.
- **Ablauf:**
  1. `setMenuState()` schaltet `menuState` zwischen `'in'` und `'out'` um und sendet `state` ([header-mail-button.component.ts#L82-L90](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L82-L90)).
  2. `AppComponent` setzt `menuState = (data === 'in')` ([app.component.ts#L42-L51](../../app/app.component.ts#L42-L51)). `<mail-list *ngIf="menuState">` erzeugt bzw. zerstört das Panel ([app.component.html#L9](../../app/app.component.html#L9)). Eine Slide-Animation ist auskommentiert ([L8](../../app/app.component.html#L8)).
  3. Die MailList merkt sich `isOpen` aus `state` mit 500 ms `debounceTime` ([mailsList.component.ts#L52-L58](../../app/mail/components/mailsList/mailsList.component.ts#L52-L58)).
  4. Klick außerhalb: `@HostListener('click')` setzt `thisElementClicked = true`. `@HostListener('document:click')` sendet `closeMailMenu`, wenn nicht im Panel geklickt wurde und das Panel offen ist. Danach wird das Flag zurückgesetzt ([L150-L161](../../app/mail/components/mailsList/mailsList.component.ts#L150-L161)).
  5. Der Header-Button setzt bei `closeMailMenu` den Wert `'out'` und sendet `state` ([header-mail-button.component.ts#L50-L53](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L50-L53)).
- **Geschäftsregeln:** Das Panel ist ein fest positionierter Bereich rechts, 18 % breit, mindestens 250 px; die Liste ist 600 px hoch und scrollbar ([mailsList.component.css#L1-L31](../../app/mail/components/mailsList/mailsList.component.css#L1-L31)).

### P-F03 Mailliste anzeigen
- **Auslöser:** Erzeugen der MailList (Panel öffnet).
- **Ablauf:**
  1. `loadMails()`: Ist `mailService.mails` gefüllt, wird der **Cache** verwendet, sonst `getMails()` ([mailsList.component.ts#L85-L97](../../app/mail/components/mailsList/mailsList.component.ts#L85-L97)). Der Header-Button hat den Cache bereits gefüllt ([mail.service.ts#L14-L24](../../app/mail/services/mail.service.ts#L14-L24)). Deshalb wird die Liste beim Öffnen praktisch **nicht** neu vom Server geladen.
  2. `filterMails()` ermittelt die ungelesenen Mails (`status === 1`), löst ggf. die Benachrichtigung aus (P-F04) und sendet `countMails` ([L99-L116](../../app/mail/components/mailsList/mailsList.component.ts#L99-L116)).
  3. Darstellung: Titel „E-Mails ({Anzahl aller Mails})“. Pro Mail: Icon ungelesen/gelesen, Büroklammer bei `hasAttachements`, fetter Betreff, `date` **unformatiert**, „Absender: {sender}“ ([mailsList.component.html#L1-L16](../../app/mail/components/mailsList/mailsList.component.html#L1-L16)).
- **API:** `GET {apiUrl}mailmanager/getmails/` (nur ohne Cache).
- **Geschäftsregeln:** Die Reihenfolge entspricht der Serverantwort. Annahme: Sie ist absteigend nach `id` sortiert, weil `noReadMails[0]` bzw. `lastMails[0]` als neueste Mail behandelt werden.
- **Fehlerfälle:** Kein Fehler-Handler in der MailList ([L90-L94](../../app/mail/components/mailsList/mailsList.component.ts#L90-L94)).

### P-F04 Benachrichtigung über neue Mails (`sendMailToNofication`)
- **Auslöser:** `filterMails()`, wenn die ID der ersten ungelesenen Mail (`tempMailId`) größer als `lastMailId` ist ([mailsList.component.ts#L106-L112](../../app/mail/components/mailsList/mailsList.component.ts#L106-L112)).
- **Ablauf:**
  1. Alle übergebenen Mails mit `id > lastMailId` werden in `lastMails` gesammelt ([L69-L74](../../app/mail/components/mailsList/mailsList.component.ts#L69-L74)).
  2. `lastMailId = lastMails[0].id`. Ist die Liste nicht leer, wird `mails` gesendet ([L76-L82](../../app/mail/components/mailsList/mailsList.component.ts#L76-L82)).
  3. Die Toast-Komponente filtert die Liste (ID-Vergleiche, [toast-notifications.component.ts#L33-L59](../../app/toast-notifications/components/toast-notifications.component.ts#L33-L59)) und zeigt einen Info-Toast mit Titel „`{n} Neue E-Mail(s)`“ und Text „Neue ungelesene E-Mail(s)“ ([L62-L73](../../app/toast-notifications/components/toast-notifications.component.ts#L62-L73)). Eine Aktion „Anzeigen“ ist auskommentiert.
- **Geschäftsregeln:** `lastMailId` und `tempMailId` sind Instanzfelder mit Startwert 0 ([L49-L50](../../app/mail/components/mailsList/mailsList.component.ts#L49-L50)). Da die Komponente bei jedem Öffnen neu erzeugt wird, erscheint der Toast bei **jedem Öffnen** des Panels, solange ungelesene Mails existieren. Beim Login erscheint kein Toast, da der Header-Button `filterMails` nicht nutzt.
- **Hinweis:** Ein Polling alle 60 s ist auskommentiert ([L63-L67](../../app/mail/components/mailsList/mailsList.component.ts#L63-L67)).

### P-F05 Mail öffnen (Dialog)
- **Auslöser:** Klick auf einen Listeneintrag ([mailsList.component.html#L5](../../app/mail/components/mailsList/mailsList.component.html#L5)).
- **Ablauf** ([mailsList.component.ts#L118-L148](../../app/mail/components/mailsList/mailsList.component.ts#L118-L148)):
  1. `closeMailMenu` wird gesendet; das Panel schließt.
  2. `config.data = { id, senderId, attachements }` wird aufgebaut, aber **nicht** an `dialog.open` übergeben.
  3. Größe: Höhe `500px` bzw. `550px` bei Anhängen, Breite `650px`.
  4. Die geöffnete Mail wird **lokal** auf `status = 3` gesetzt. `countMails` sendet `noReadMails.length`. Dieser Wert ist zu diesem Zeitpunkt immer `0`, da `noReadMails` in `filterMails` geleert wurde ([L115](../../app/mail/components/mailsList/mailsList.component.ts#L115)).
  5. Die Daten werden **nach** `dialog.open` über `popupmail` gesendet. Die `PopupMailComponent` hat sich im Konstruktor darauf abonniert ([popupMail.component.ts#L37](../../app/mail/components/popupMail/popupMail.component.ts#L37)).
  6. `ngOnInit` → `getText()` → `GET mailmanager/getmailtext/{senderId}/{id}` ([popupMail.component.ts#L40-L49](../../app/mail/components/popupMail/popupMail.component.ts#L40-L49), [mailText.service.ts#L14-L22](../../app/mail/services/mailText.service.ts#L14-L22)).
  7. Anzeige ([popupMail.component.html#L1-L12](../../app/mail/components/popupMail/popupMail.component.html#L1-L12)): „Absender: {senderName}“, „Datum: {mailDate | date:'medium'}“, „Betreff: {subject}“, Anhangsleiste, Text über `[innerHTML]` in einem scrollbaren Bereich von 250 px Höhe ([popupMail.component.css#L4-L9](../../app/mail/components/popupMail/popupMail.component.css#L4-L9)), Button „Schließen“.
- **API:** `GET {apiUrl}mailmanager/getmailtext/{senderId}/{mailId}` → `MailTextModel`.
- **Geschäftsregeln:** Im Client gibt es keinen eigenen Request zum Markieren als gelesen. Annahme: Der Server setzt den Status beim Abruf von `getmailtext`.
- **Fehlerfälle:** Kein Fehler-Handler; der Dialog bleibt mit leerem Modell offen.

### P-F06 Anhang herunterladen
- **Auslöser:** Klick auf einen Anhang-Button im Dialog ([mail-attachement.component.ts#L15-L24](../../app/mail/components/mail-attachement/mail-attachement.component.ts#L15-L24)).
- **Ablauf:**
  1. `getAttachement(mailId, fileName)` ([mail-attachement.component.ts#L39-L43](../../app/mail/components/mail-attachement/mail-attachement.component.ts#L39-L43)).
  2. `GET mailmanager/getmailattachement/{mailId}/{fileName}/` ([mailText.service.ts#L24-L34](../../app/mail/services/mailText.service.ts#L24-L34)). Die Antwort ist ein JSON-String mit einer Data-URL (`data:<mime>;base64,<daten>`).
  3. MIME-Erkennung `getMimeType`: Split am ersten `,`. Beginnt der erste Teil mit `data:`, wird ab Position nach `data:` zurückgegeben, sonst `application/octet-stream` ([L50-L61](../../app/mail/services/mailText.service.ts#L50-L61)). Ergebnis enthält den Suffix `;base64` (z. B. `application/pdf;base64`).
  4. `base64ToUint8Array`: Daten ab `;base64,` per `atob` dekodieren ([L36-L48](../../app/mail/services/mailText.service.ts#L36-L48)).
  5. `FileSaver.saveAs(blob, fileName)`.
- **API:** `GET {apiUrl}mailmanager/getmailattachement/{mailId}/{fileName}/` (mit abschließendem `/`; Dateiname **nicht** URL-kodiert).
- **Fehlerfälle:** Kein Fehler-Handler. Fehlt `;base64,`, ergibt `indexOf` −1 + 8 = 7 und es werden falsche Daten dekodiert oder `atob` wirft eine Ausnahme.

## 4. Datenmodelle

**MailModel** ([mail.model.ts](../../app/mail/models/mail.model.ts#L3-L13))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `$id` | string | Referenz-ID der JSON-Serialisierung (Annahme: Json.NET `PreserveReferencesHandling`). |
| `id` | number | Mail-ID. |
| `subject` | string | Betreff. |
| `sender` | string | Absendername. |
| `date` | Date | Datum (als Rohwert angezeigt). |
| `status` | number | `1` = ungelesen, `3` = gelesen. |
| `senderId` | number | Absender-ID, für `getmailtext`. |
| `hasAttachements` | boolean | Hat Anhänge. |
| `attachements` | MailAttachement[] | Anhänge (wird an den Dialog übergeben, dort aber nicht genutzt). |

**MailTextModel** ([mailText.model.ts](../../app/mail/models/mailText.model.ts#L3-L12))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `$id` | string | Serialisierungs-ID. |
| `id` | number | Mail-ID (für Anhang-Download). |
| `subject` | string | Betreff. |
| `status` | number | Status. |
| `mailDate` | Date | Datum. |
| `senderName` | string | Absender. |
| `text` | string | Mail-Text (HTML). |
| `attachements` | MailAttachement[] | Anhänge. |

**MailAttachement** ([mailAttachement.ts](../../app/mail/models/mailAttachement.ts#L1-L3)): `fileName: string`.

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET | `mailmanager/getmails/` | – (Benutzer aus Token) | `MailModel[]` | [mail.service.ts#L15](../../app/mail/services/mail.service.ts#L15) |
| GET | `mailmanager/getmailtext/{senderId}/{mailId}` | `senderId`, `mailId` | `MailTextModel` | [mailText.service.ts#L15](../../app/mail/services/mailText.service.ts#L15) |
| GET | `mailmanager/getmailattachement/{mailId}/{fileName}/` | `mailId`, `fileName` (unkodiert), abschließender `/` | JSON-String `data:<mime>;base64,<daten>` | [mailText.service.ts#L25](../../app/mail/services/mailText.service.ts#L25) |

## 6. Zustände und Fehlerbehandlung

| Zustand | Altsystem | Neu |
|---------|-----------|-----|
| Laden Zähler | Spinner + „E-Mails werden geladen“ | `mat-progress-spinner` (klein) am Badge-Icon |
| Laden Liste/Text | keiner | `MatProgressBar` im Panel bzw. Dialog |
| Leer | Titel „E-Mails (0)“, leere Liste | Hinweistext „Keine E-Mails vorhanden“ |
| Fehler | stumm | Snackbar (übersetzt), Zähler zeigt „–“ statt „Keine neuen Mails“ |
| Offline (PWA) | – | Hinweis; keine Mail-Daten im Service-Worker-Cache (PWA-9) |

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| P-D01 | M | Header-Button nur bei `isAuth && showMails`, als `mat-icon-button` mit `matBadge` (Anzahl ungelesen, `status == 1`). Badge ausgeblendet bei 0. `aria-label` „E-Mails, {n} ungelesen“. | P-1, P-F01 |
| P-D02 | M | Zentraler `MailStore` (Service mit Signals: `mails`, `unreadCount = computed(...)`, `loading`, `error`) statt `EmitterService`-Kanälen. Zähler, Liste und Dialog lesen denselben Zustand. | P-1, P-F01–P-F05 |
| P-D03 | M | Die Mailliste wird bei jedem Öffnen des Postfachs **neu vom Server geladen** (kein veralteter Cache); der Zähler aktualisiert sich daraus. | P-5, P-F03 |
| P-D04 | M | Kein automatisches Polling (nur auf Freigabe; offene Frage 7). Die Architektur erlaubt ein späteres Intervall/Web Push über einen einzigen Refresh-Mechanismus. | P-5 |
| P-D05 | M | Liste mit Betreff, Absender, **formatiertem Datum** (DatePipe, UI-Sprache), Ungelesen-Hervorhebung (fett + Icon `mail`/`drafts`) und Anhangsicon (`attach_file`). Umsetzung als `mat-nav-list`/`mat-list` (Panel) bzw. `mat-table` (Desktop-Seite, optional). | P-1, P-F03 |
| P-D06 | M | Detailansicht mit Absender, Datum (`medium`), Betreff, Anhängen und Text. Daten werden über `MAT_DIALOG_DATA` bzw. Route übergeben, nicht über einen Ereignisbus. | P-2, P-F05 |
| P-D07 | M | Mail-HTML wird **sicher** dargestellt: Bereinigung über Angulars `DomSanitizer` (Standard-`[innerHTML]`-Sanitizing, **kein** `bypassSecurityTrustHtml`). Zusätzlich serverseitig oder clientseitig (z. B. DOMPurify) Entfernen von `<script>`, Event-Handlern, `javascript:`-URLs. Links erhalten `target="_blank" rel="noopener noreferrer"`. Externe Bilder werden optional blockiert (Tracking). CSP aus Hosting greift. | 12.8 Akzeptanz, P-F05 |
| P-D08 | M | Nach dem Öffnen wird die Mail im Zustand als gelesen markiert (`status = 3`) und der Zähler um eins reduziert (`computed`), sodass nicht wie im Altsystem fälschlich 0 angezeigt wird. | P-1, 12.8 „Status“, P-F05 |
| P-D09 | M | Anhang-Download über `GET mailmanager/getmailattachement/{mailId}/{encodeURIComponent(fileName)}/`. Der abschließende `/` bleibt für API-Kompatibilität. | P-3, 12.8, P-F06 |
| P-D10 | M | Data-URL-Parsing robust: MIME-Typ = Teil zwischen `data:` und `;`/`,` (ohne `;base64`), Fallback `application/octet-stream`. Ohne `;base64,`-Marker wird der Inhalt als reines Base64 behandelt. Fehler → Snackbar. Download über `<a download>` + Blob-URL mit anschließendem `revokeObjectURL` (FileSaver entfällt). | P-3, P-F06 |
| P-D11 | M | Toast „{n} Neue E-Mail(s)“ / „Neue ungelesene E-Mail(s)“ (übersetzbar) über `MatSnackBar` nur dann, wenn seit der letzten Prüfung **neue** ungelesene Mails hinzugekommen sind. Die zuletzt gemeldete höchste ID wird im Store gehalten und nicht pro Panelöffnung zurückgesetzt. | T-1, P-F04 |
| P-D12 | S | Panel schließt bei Klick außerhalb, Escape und nach Auswahl einer Mail. Umsetzung über `MatSidenav` (`mode="over"`, `position="end"`) bzw. CDK-Overlay mit Backdrop, ohne `document:click`-HostListener. | P-4, P-F02 |
| P-D13 | M | Alle festen Texte („E-Mails“, „Keine neuen Mails“, „E-Mails werden geladen“, „Absender“, „Datum“, „Betreff“, „Schließen“) werden über i18n-Keys übersetzt. | 3.4 |
| P-D14 | M | Abonnements werden mit `takeUntilDestroyed`/`DestroyRef` beendet; keine Leaks bei wiederholtem Öffnen. | P-F02, P-F05 |
| P-D15 | M | Nur CSS-Dateien; Farben aus Material-Theme (keine festen RGB-Werte wie `rgb(182,0,20)`), keine festen Pixelhöhen für Textcontainer (RS-9). | 3.3 |
| P-D16 | S | Tastaturbedienung: Liste mit Pfeiltasten navigierbar, Enter öffnet; Fokus kehrt nach Schließen des Dialogs zum Listeneintrag zurück. | 7 Barrierefreiheit |

**Framework-Bausteine:** `@csb/ui/data` (`csb-list`), `@csb/ui/layout` (`csb-split-view`), `@csb/ui/display` (`csb-html-content`, `csb-status-chip`, `csbBadge`), `@csb/ui/files` (`FileService`, `csb-file-list`), `@csb/core` (`featureFlagGuard`), `@csb/notifications`. Mail-Store, Badge-Wert und Endpunkte bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|---------------------|----------------------|-----------------------|
| Header-Button | Icon + Badge + Text „E-Mails: n“ | Icon + Badge | Icon + Badge (in Toolbar bzw. Bottom-Navigation) |
| Mailliste | **Seitenpanel rechts** (`MatSidenav` ~360 px) mit Liste; alternativ eigene Seite mit `mat-table` (Spalten: Status, Anhang, Betreff, Absender, Datum) | Seitenpanel über Inhalt (`mode="over"`, ~50 % Breite) | **Vollbild-Liste** (eigene Route oder Vollbild-Overlay) als zweizeilige Listeneinträge/Karten: Zeile 1 Betreff (fett bei ungelesen), Zeile 2 Absender · Datum; Anhangsicon rechts; Einträge ≥ 48 px hoch |
| Mail-Detail | `MatDialog` ca. 650 px breit, max. 80 vh, Text scrollt im Inhalt | Dialog 80–90 % Breite | **Vollbild-Dialog** (`maxWidth: 100vw`, `height: 100%`) mit Zurück-Pfeil in Toolbar (RS-5) |
| Anhänge | Chips/Buttons in einer Zeile, umbrechend | wie Desktop | Liste untereinander, volle Breite, Touch-Ziel ≥ 44 px |
| Mail-HTML | Breite begrenzt, Bilder `max-width: 100%` | wie Desktop | Tabellen/Bilder skaliert (`max-width: 100%`, `overflow-x: auto` nur im Textcontainer) |

## 9. Abnahmekriterien

1. Bei `showMails: false` ist kein Mail-Button sichtbar und es wird kein `getmails`-Request gesendet.
2. Nach dem Login zeigt der Badge die Anzahl der Mails mit `status == 1`.
3. Öffnen des Postfachs sendet `GET mailmanager/getmails/` und zeigt die aktuelle Liste mit formatiertem Datum.
4. Öffnen einer ungelesenen Mail sendet `GET mailmanager/getmailtext/{senderId}/{id}`, zeigt Absender/Datum/Betreff/Text und reduziert den Zähler um genau 1.
5. Eine Mail mit `<script>alert(1)</script>`, `<img onerror=…>` und `<a href="javascript:…">` führt keinen Code aus; der restliche Text ist sichtbar.
6. Ein Anhang mit Leerzeichen/Umlauten im Namen wird mit URL-kodiertem Namen angefordert und mit korrektem Namen und MIME-Typ (ohne `;base64`) gespeichert.
7. Ein Toast zu neuen Mails erscheint nur bei tatsächlich neuen ungelesenen Mails, nicht bei jedem Öffnen des Panels.
8. Auf 360 px Breite erscheinen Liste und Detail als Vollbild; das Panel schließt über Zurück/Escape/Backdrop.
9. API-Fehler zeigen eine Snackbar; der Zähler bleibt bedienbar.
10. Mail-Antworten werden nicht vom Service Worker gecacht.

## 10. Auffälligkeiten im Altcode

1. **HTML-Darstellung:** `[innerHTML]="mailTextModel.text"` ([popupMail.component.html#L7](../../app/mail/components/popupMail/popupMail.component.html#L7)). Angular sanitisiert standardmäßig (Skripte und Event-Handler werden entfernt); ein Bypass ist im Code nicht vorhanden. Externe Bilder/Links (Tracking, Phishing) bleiben aber möglich. Die Neuentwicklung darf **keinen** `bypassSecurityTrustHtml` einführen (P-D07).
2. **Zähler falsch nach Öffnen:** `countMails` sendet `noReadMails.length`, das zuvor auf `[]` gesetzt wurde. Nach dem Öffnen einer Mail zeigt der Header daher immer „Keine neuen Mails“ ([mailsList.component.ts#L115](../../app/mail/components/mailsList/mailsList.component.ts#L115), [L143](../../app/mail/components/mailsList/mailsList.component.ts#L143)). Der Status wird nur lokal geändert.
3. **Keine Aktualisierung beim Öffnen:** Die MailList nutzt den vom Header gefüllten Cache `mailService.mails` ([mailsList.component.ts#L86-L88](../../app/mail/components/mailsList/mailsList.component.ts#L86-L88)). Neue Mails erscheinen erst nach einem Neuladen der Seite (widerspricht P-5).
4. **Toast bei jedem Öffnen:** `lastMailId` beginnt bei jeder Instanz mit 0 ([mailsList.component.ts#L50](../../app/mail/components/mailsList/mailsList.component.ts#L50)); das Panel wird per `*ngIf` neu erzeugt.
5. **Fragile Datenübergabe an den Dialog:** `config.data` wird erzeugt, aber nicht an `dialog.open` übergeben. Die Übergabe läuft über `popupmail` nach dem Öffnen ([mailsList.component.ts#L124-L147](../../app/mail/components/mailsList/mailsList.component.ts#L124-L147)). Sie funktioniert nur, weil die Dialogkomponente synchron erzeugt wird.
6. **Speicherlecks:** Abonnements auf `state`, `popupmail`, `countMails`, `closeMailMenu` werden nie beendet ([mailsList.component.ts#L52](../../app/mail/components/mailsList/mailsList.component.ts#L52), [popupMail.component.ts#L37](../../app/mail/components/popupMail/popupMail.component.ts#L37), [header-mail-button.component.ts#L44-L53](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L44-L53)). Mit jedem Öffnen kommen weitere hinzu.
7. **MIME-Typ fehlerhaft:** `getMimeType` liefert z. B. `application/pdf;base64` ([mailText.service.ts#L54-L57](../../app/mail/services/mailText.service.ts#L54-L57)). `base64ToUint8Array` ohne Marker-Prüfung ([L39](../../app/mail/services/mailText.service.ts#L39)).
8. **Dateiname nicht URL-kodiert** im Anhang-Request ([mailText.service.ts#L25](../../app/mail/services/mailText.service.ts#L25)). Bei `/`, `#`, `?`, `%` im Namen schlägt der Request fehl oder trifft eine falsche Ressource.
9. **Toter/auskommentierter Code:** Polling 5 s ([header-mail-button.component.ts#L40-L42](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L40-L42)) und 60 s ([mailsList.component.ts#L64-L66](../../app/mail/components/mailsList/mailsList.component.ts#L64-L66)), `loadCount()`, Slide-Animation, Toast-Aktion „Anzeigen“, unbenutzter Import `import { type } from 'os'` ([mailText.service.ts#L5](../../app/mail/services/mailText.service.ts#L5)), veraltetes Attribut `md-raised-button` ([mail-attachement.component.ts#L18](../../app/mail/components/mail-attachement/mail-attachement.component.ts#L18)), `@Input() mailTextModel` im Header-Button ungenutzt ([L22](../../app/mail/components/header-mail-button/header-mail-button.component.ts#L22)).
10. **Mögliche Laufzeitausnahme:** `this.lastMails[0].id` wird vor der Längenprüfung gelesen ([mailsList.component.ts#L76](../../app/mail/components/mailsList/mailsList.component.ts#L76)).
11. **Feste Größen und Farben:** Dialog 650 × 500/550 px, Liste 600 px, Textbereich 250 px, `position: fixed; width: 18%` ([mailsList.component.css#L1-L31](../../app/mail/components/mailsList/mailsList.component.css#L1-L31), [popupMail.component.css#L4-L9](../../app/mail/components/popupMail/popupMail.component.css#L4-L9)). Auf Smartphones nicht nutzbar.
12. **Fehlerbehandlung fehlt** bei allen drei Endpunkten (nur `Observable.throw`).
13. **Fest verdrahtete deutsche Texte** in allen Templates.
14. `EmitterService` wird im `MailModule` erneut bereitgestellt ([mail.module.ts#L24](../../app/mail/mail.module.ts#L24)). Annahme: Da das Modul eager importiert wird, entsteht keine zweite Instanz; bei Lazy Loading gäbe es aber eine.

## 11. Offene Fragen

1. Setzt der Server den Gelesen-Status beim Aufruf von `getmailtext`, oder fehlt ein eigener Endpunkt?
2. Ist die Antwort von `getmails` nach `id` absteigend sortiert? Soll der Client sortieren (Datum absteigend)?
3. Soll das Polling (5 s/60 s im Altcode auskommentiert) oder Web Push eingeführt werden (Specs Frage 7)?
4. Darf Mail-HTML externe Bilder nachladen, oder sollen diese standardmäßig blockiert werden?
5. Soll das Postfach auf dem Desktop als Seitenpanel (wie bisher) oder als eigene Route `/mail` umgesetzt werden? Eine eigene Route ermöglicht Deep-Links, auch für die Smartphone-Vollbildansicht.
6. Liefert `getmailattachement` immer eine Data-URL mit `;base64,`-Marker?
7. Ist eine Lösch- oder Archivierungsfunktion gewünscht? Sie ist im Altsystem nicht vorhanden.
