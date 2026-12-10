# Modul Benachrichtigungen (T)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.11 / 12.10.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Das Modul zeigt kurze Rückmeldungen (Erfolg, Hinweis, Warnung, Fehler) als „Toast“ an, blendet sie automatisch aus und sammelt ausgeblendete Meldungen in einem Verlauf (Journal), der in einer Benachrichtigungszentrale angezeigt werden kann. Zusätzlich meldet es neue ungelesene Mails aus dem Mail-Postfach (Modul P).

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [toast-notifications.module.ts](../../app/toast-notifications/toast-notifications.module.ts) | NgModule | Deklarationen, Route `notifications`, Singleton-Schutz |
| [index.ts](../../app/toast-notifications/index.ts) | Barrel | Exportiert Modul, Modelle, Services |
| [toast-notifications.service.ts](../../app/toast-notifications/services/toast-notifications.service.ts) | Service | Live-Liste, Journal, Deduplizierung, Cleanup-Timer |
| [toast-notification-push.service.ts](../../app/toast-notifications/services/toast-notification-push.service.ts) | Service | Öffentliche Fassade `pushNotification()` |
| [toast-icon.pipe.ts](../../app/toast-notifications/services/toast-icon.pipe.ts) | Pipe | Typ → Icon-Pfad |
| [toast-color.directive.ts](../../app/toast-notifications/directives/toast-color.directive.ts) | Directive | Typ → Titelfarbe |
| [toast-notifications.component.ts](../../app/toast-notifications/components/toast-notifications.component.ts) / [.html](../../app/toast-notifications/components/toast-notifications.component.html) | Component | Container der Live-Toasts, Mail-Benachrichtigung |
| [toast-notification.component.ts](../../app/toast-notifications/components/toast-notification.component.ts) / [.html](../../app/toast-notifications/components/toast-notification.component.html) | Component | Einzelner Toast mit Fade-in und Aktionen |
| [notification-center.component.ts](../../app/toast-notifications/components/notification-center.component.ts) / [.html](../../app/toast-notifications/components/notification-center.component.html) | Component | Benachrichtigungszentrale (Journal) |
| [toast-notifications.css](../../app/toast-notifications/components/toast-notifications.css) | Styles | Position und Aussehen |
| Modelle: [toast-notification.ts](../../app/toast-notifications/models/toast-notification.ts), [toast-notification-parameter.ts](../../app/toast-notifications/models/toast-notification-parameter.ts), [toast-notification-action.ts](../../app/toast-notifications/models/toast-notification-action.ts), [toast-notification-type.ts](../../app/toast-notifications/models/toast-notification-type.ts) | Model | Datenstrukturen |

Einbindung: `ToastNotificationsModule` im `AppModule` ([app.module.ts](../../app/app.module.ts#L55)); Container `<app-toast-notifications>` im Header ([header.component.html](../../app/header/header.component.html#L122)).

### 2.2 Routen und Guards

| Route | Komponente | Guards | Beleg |
|-------|-----------|--------|-------|
| `/notifications` | `NotificationCenterComponent` | keine | [toast-notifications.module.ts](../../app/toast-notifications/toast-notifications.module.ts#L17-L19) |

- Es gibt **keinen Link** auf `/notifications` im Code (Suche nach `notifications`-Routen ohne Treffer außerhalb des Moduls).
- Das `AppRoutingModule` (mit Wildcard `**` → `home`, [app-routing.module.ts](../../app/app-routing.module.ts#L25)) wird **vor** dem `ToastNotificationsModule` importiert ([app.module.ts](../../app/app.module.ts#L53-L55)). Annahme: Die Wildcard greift zuerst, die Zentrale ist daher praktisch nicht erreichbar.
- Die Route hat keinen `AuthGuard`.

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| `showMails` | boolean | Indirekt: Nur mit aktivem Mail-Modul ([header.component.html](../../app/header/header.component.html#L84)) werden Mails geladen und „Neue E-Mail(s)“-Toasts erzeugt ([settings.json](../../assets/settings.json#L32), [settings.model.ts](../../app/core/settings/settings.model.ts#L16)). |

Keine eigenen Keys. Neue Keys (z. B. Anzeigedauer) dürfen nur optional ergänzt werden (Specs 3.2).

## 3. Funktionen

### T-F01 Meldung auslösen (`pushNotification`)
- **Auslöser:** Aufruf durch Fachmodule (Tabelle T-F09).
- **Ablauf:** `ToastNotificationPushService.pushNotification(parameter)` ruft `ToastNotificationsService.addNotification(parameter)` ([toast-notification-push.service.ts](../../app/toast-notifications/services/toast-notification-push.service.ts#L10-L12)).
- **Parameter:** `type`, `title`, `message`, optional `actions` ([toast-notification-parameter.ts](../../app/toast-notifications/models/toast-notification-parameter.ts)).
- **Geschäftsregeln:** Ein Aufrufer (Passwort-Admin) nutzt direkt `ToastNotificationsService.addNotification` ([password-admin.component.ts](../../app/authentication/password-admin/password-admin.component.ts#L63-L67)).
- **Beleg:** siehe oben.

### T-F02 Deduplizierung gleicher Meldungen
- **Auslöser:** `addNotification`.
- **Ablauf:**
  1. Suche in `liveNotifications` nach Eintrag mit gleichem `type`, `title` und `message` (lose Gleichheit `==`) ([toast-notifications.service.ts](../../app/toast-notifications/services/toast-notifications.service.ts#L32)).
  2. Gefunden: `timeStamp = Date.now()` (Anzeigedauer startet neu), `count++` ([#L34-L37](../../app/toast-notifications/services/toast-notifications.service.ts#L34-L37)).
  3. Nicht gefunden: neuer Eintrag mit `timeStamp = Date.now()`, `count = 0`, `isNew = true` wird angehängt ([#L38-L50](../../app/toast-notifications/services/toast-notifications.service.ts#L38-L50)).
- **Geschäftsregeln:** Dedupliziert wird nur gegen **sichtbare** Toasts, nicht gegen das Journal. `count` beginnt bei 0, d. h. `count` = Anzahl Wiederholungen.
- **Beleg:** siehe oben.

### T-F03 Toast anzeigen
- **Auslöser:** Eintrag in `liveNotifications`.
- **Ablauf:**
  1. `ToastNotificationsComponent` bindet `notifications` direkt an `liveNotifications` und rendert je Eintrag `<app-toast-notification>` ([toast-notifications.component.ts](../../app/toast-notifications/components/toast-notifications.component.ts#L14), [.html](../../app/toast-notifications/components/toast-notifications.component.html#L1-L3)).
  2. Ein Toast zeigt Icon (T-F05), farbigen Titel (T-F05), Nachricht und ggf. Aktions-Buttons ([toast-notification.component.html](../../app/toast-notifications/components/toast-notification.component.html#L1-L15)).
  3. Einblenden per Animation `loaded`: `void => *` 400 ms Opacity 0→1, Ausblenden 10 ms ([toast-notification.component.ts](../../app/toast-notifications/components/toast-notification.component.ts#L10-L17)).
  4. Container: `position: fixed`, `right: 4px`, `max-width: 25em`, `max-height: 100vh`, `z-index: 10`, vertikal scrollbar mit ausgeblendeter Scrollbar ([toast-notifications.css](../../app/toast-notifications/components/toast-notifications.css#L1-L12)); Karte mit Rahmen, Radius 4 px, Schatten ([#L14-L22](../../app/toast-notifications/components/toast-notifications.css#L14-L22)).
- **Geschäftsregeln:** Mehrere Toasts werden **untereinander gestapelt** (neueste unten). Ein manuelles Schließen ist auskommentiert ([toast-notification.component.html](../../app/toast-notifications/components/toast-notification.component.html#L5-L7)); `close()` existiert, wird aber nicht aufgerufen ([toast-notification.component.ts](../../app/toast-notifications/components/toast-notification.component.ts#L25-L27)). Der Wiederholungszähler wird im Toast nicht angezeigt.
- **Beleg:** siehe oben.

### T-F04 Automatisches Ausblenden und Journal (Cleanup)
- **Auslöser:** Intervall `cleanupInterval = 1000` ms, gestartet im Service-Konstruktor ([toast-notifications.service.ts](../../app/toast-notifications/services/toast-notifications.service.ts#L9-L12), [#L25-L27](../../app/toast-notifications/services/toast-notifications.service.ts#L25-L27)).
- **Ablauf:** Für jeden Live-Eintrag mit `Date.now() - timeStamp >= popupDuration (5000 ms)` → in `notificationJournal` verschieben und aus `liveNotifications` entfernen ([#L73-L84](../../app/toast-notifications/services/toast-notifications.service.ts#L73-L84)).
- **Geschäftsregeln:** Anzeigedauer **einheitlich 5 s** für alle Typen (effektiv 5–6 s wegen 1-s-Raster). Das Journal ist unbegrenzt und nur im Speicher (nach Reload leer).
- **Fehlerfälle:** `splice` innerhalb der aufsteigenden `for`-Schleife überspringt den Folgeeintrag; dieser wird erst im nächsten Tick entfernt.
- **Beleg:** siehe oben.

### T-F05 Typen, Farben und Icons
- **Typen** ([toast-notification-type.ts](../../app/toast-notifications/models/toast-notification-type.ts)): `info = 0`, `warning = 1`, `error = 2`, `success = 3`.
- **Farben** (Titel, per Directive `appToastColor` als Inline-Style, [toast-color.directive.ts](../../app/toast-notifications/directives/toast-color.directive.ts#L25-L43)):

| Typ | Farbe | Icon ([toast-icon.pipe.ts](../../app/toast-notifications/services/toast-icon.pipe.ts#L9-L21)) |
|-----|-------|------|
| info | `#0075bf` | `assets/images/information.svg` (auch Standard) |
| warning | `darkorange` | `assets/images/sign_warning.svg` |
| error | `red` | `assets/images/error.svg` |
| success | `green` | `assets/images/check_color.svg` |
| sonst | `black` | `information.svg` |

- **Geschäftsregeln:** Icon-Pfade relativ (`../../assets/images/...`), Größe 22 × 22 px ([toast-notification.component.html](../../app/toast-notifications/components/toast-notification.component.html#L3)).

### T-F06 Aktionen in Meldungen
- **Auslöser:** Meldung mit `actions` ([toast-notification-action.ts](../../app/toast-notifications/models/toast-notification-action.ts): `caption`, `action: () => void`).
- **Ablauf:** Je Aktion ein Button mit `caption`; Klick ruft `action.action()` ([toast-notification.component.html](../../app/toast-notifications/components/toast-notification.component.html#L10-L14), [toast-notification.component.ts](../../app/toast-notifications/components/toast-notification.component.ts#L29-L31)). Gleiches im Journal ([notification-center.component.html](../../app/toast-notifications/components/notification-center.component.html#L15-L19), [.ts](../../app/toast-notifications/components/notification-center.component.ts#L64-L66)).
- **Geschäftsregeln:** Die Meldung bleibt nach Ausführung bestehen. Produktiv nutzt **kein** Aufrufer Aktionen (nur die Demo in T-F07; die Mail-Aktion ist auskommentiert, [toast-notifications.component.ts](../../app/toast-notifications/components/toast-notifications.component.ts#L68-L71)).

### T-F07 Benachrichtigungszentrale (Journal)
- **Auslöser:** Route `/notifications` (siehe 2.2).
- **Ablauf:**
  1. Überschrift „Benachrichtigungen“, Liste aller Journal-Einträge mit Icon, farbigem Titel, Badge `count` (nur wenn `count > 1`), Nachricht, Aktionen ([notification-center.component.html](../../app/toast-notifications/components/notification-center.component.html#L1-L23)).
  2. Beim Öffnen werden alle Einträge `isNew = false` gesetzt ([notification-center.component.ts](../../app/toast-notifications/components/notification-center.component.ts#L27-L32)).
  3. „Löschen“ (nur bei Einträgen) leert das Journal (`clearJournal`) ([.html](../../app/toast-notifications/components/notification-center.component.html#L3), [.ts](../../app/toast-notifications/components/notification-center.component.ts#L56-L58), [service](../../app/toast-notifications/services/toast-notifications.service.ts#L69-L71)).
  4. Löschsymbol je Eintrag entfernt ihn aus dem Journal ([.html](../../app/toast-notifications/components/notification-center.component.html#L10-L12), [service](../../app/toast-notifications/services/toast-notifications.service.ts#L61-L67)).
  5. Bei **jedem Öffnen** wird eine Demo-Meldung „Test Notifications“ erzeugt („nur zu Demo-Zwecken!!!“) ([.ts](../../app/toast-notifications/components/notification-center.component.ts#L33-L52)).
- **Geschäftsregeln:** Zähler ungelesener Journal-Einträge `newJournalEntriesCount` existiert, wird aber nirgends angezeigt ([toast-notifications.service.ts](../../app/toast-notifications/services/toast-notifications.service.ts#L21-L23)).

### T-F08 Benachrichtigung über neue Mails (`loadMails`)
- **Auslöser:** Ereignis `mails` des `EmitterService` (shared) ([toast-notifications.component.ts](../../app/toast-notifications/components/toast-notifications.component.ts#L29-L34)).
- **Quelle:** Die Mail-Liste (`<mail-list>`, nur gerendert bei geöffnetem Mail-Menü `menuState`, [app.component.html](../../app/app.component.html#L9)) lädt Mails (`mailmanager/getmails/`, [mail.service.ts](../../app/mail/services/mail.service.ts#L14-L15)), sammelt ungelesene (`status === 1`) ([mailsList.component.ts](../../app/mail/components/mailsList/mailsList.component.ts#L99-L116)) und sendet Mails mit `id > lastMailId` als `mails`-Ereignis ([#L69-L83](../../app/mail/components/mailsList/mailsList.component.ts#L69-L83)). `lastMailId` wird im Konstruktor auf 0 gesetzt ([#L50](../../app/mail/components/mailsList/mailsList.component.ts#L50)).
- **Ablauf in `loadMails`:**
  1. Für jede empfangene Mail: erste immer übernehmen; zweite nur, wenn `id < mails[0].id`; weitere, wenn `id` kleiner als die einer bereits übernommenen ist ([toast-notifications.component.ts](../../app/toast-notifications/components/toast-notifications.component.ts#L36-L51)). Bei absteigend sortierter Liste (Annahme: neueste zuerst) werden damit alle Mails übernommen.
  2. Sind Mails übernommen → `loadNotification` ([#L52-L54](../../app/toast-notifications/components/toast-notifications.component.ts#L52-L54)); danach Liste leeren ([#L55](../../app/toast-notifications/components/toast-notifications.component.ts#L55)).
  3. `loadNotification` erzeugt Info-Toast „{n} Neue E-Mail(s)“ / „Neue ungelesene E-Mail(s)“ ([#L62-L73](../../app/toast-notifications/components/toast-notifications.component.ts#L62-L73)).
- **Geschäftsregeln:** Da `<mail-list>` bei jedem Öffnen des Menüs neu erzeugt wird und `lastMailId` dann 0 ist, erscheint der Toast bei jedem Öffnen erneut, solange ungelesene Mails existieren (abgeleitet aus [app.component.html](../../app/app.component.html#L9) und [mailsList.component.ts](../../app/mail/components/mailsList/mailsList.component.ts#L49-L60)).
- **Beleg:** siehe oben.

### T-F09 Aufrufer und Meldungstexte (vollständig)

Ergebnis der Suche nach `pushNotification` und `addNotification` in `src/app`:

| # | Aufrufer | Anlass | Titel | Text | Typ |
|---|----------|--------|-------|------|-----|
| 1 | [ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L320-L334) | Speichern Matrix/Warenkorb, `state 0` | „Speichern“ | „Speichern war erfolgreich“ | success |
| 2 | dto. [#L324](../../app/ordermatrix/shared/ordermatrix.service.ts#L324) | `state 1` | „Speichern“ | „Der Bestellzeitpunkt für Artikel {errorText} ist abgelaufen:“ | error |
| 3 | dto. [#L327](../../app/ordermatrix/shared/ordermatrix.service.ts#L327) | `state 2` | „Speichern“ | `{errorText}` (Rohtext vom Server) | error |
| 4 | dto. [#L340-L341](../../app/ordermatrix/shared/ordermatrix.service.ts#L340-L341) | HTTP 400 | „Speichern“ | „Verfügbare Menge ist nicht ausreichend“ | error |
| 5 | dto. [#L342-L343](../../app/ordermatrix/shared/ordermatrix.service.ts#L342-L343) | HTTP 500 | „Speichern“ | „Verbindungsproblem, bitte prüfen Sie Ihre Verbindung zu dem Server“ | error |
| 6 | dto. [#L345-L355](../../app/ordermatrix/shared/ordermatrix.service.ts#L345-L355) | HTTP 405 | „Speichern“ | „Der Bestellzeitpunkt für folgende Artikel ist abgelaufen: “ + Artikel kommagetrennt | error |
| 7 | dto. [#L359-L363](../../app/ordermatrix/shared/ordermatrix.service.ts#L359-L363) | anderer HTTP-Status | „Speichern“ | leer (`undefined`) | error |
| 8 | [analysis-call.service.ts](../../app/analysis-call/services/analysis-call.service.ts#L77-L82) | Report-Aufruf fehlgeschlagen | „Verbindungsfehler“ | `error.statusText` oder „Verbindung zu dem Report konnte nicht hergestellt werden“ | error |
| 9 | [analysis-call.service.ts](../../app/analysis-call/services/analysis-call.service.ts#L86-L90) | Parameter fehlen | „Fehlende Parameter“ | „Ein oder mehrere Parameter zum Laden des Links existieren nicht“ | error |
| 10 | [password-admin.component.ts](../../app/authentication/password-admin/password-admin.component.ts#L63-L67) | Passwort-Admin-Link ungültig | `ErrorOccurs` = „Es ist ein Fehler aufgetreten!“ | `LinkNotValid` = „Eventuell ist der Link nicht gültig.“ ([de_DE.json](../../assets/i18n/de_DE.json#L469), [#L1216](../../assets/i18n/de_DE.json#L1216)) | error |
| 11 | [toast-notifications.component.ts](../../app/toast-notifications/components/toast-notifications.component.ts#L64-L72) | neue ungelesene Mails | „{n} Neue E-Mail(s)“ | „Neue ungelesene E-Mail(s)“ | info |
| 12 | [notification-center.component.ts](../../app/toast-notifications/components/notification-center.component.ts#L34-L52) | Demo beim Öffnen der Zentrale | „Test Notifications“ | „Dies dient nur zum Testen und Anzeige diverser Notifications!“ (Aktion „new info“) | info |
| 13 | dto. [#L41-L49](../../app/toast-notifications/components/notification-center.component.ts#L41-L49) | Demo-Aktion „new info“ | „Neue E-Mail(s)“ | „Neue ungelesene E-Mail(s)“ (Aktion „anzeigen“ → `alert("E-Mail wird geladen")`) | info |
| – | [basket.component.ts](../../app/ordermatrix/basket/basket.component.ts#L166-L171) | auskommentiert | „Speichern“ | „Änderung erfolgreich gespeichert“ | success |
| – | [matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L794-L798) | auskommentiert | „Bestellzeitpunkt abgelaufen“ | „Der Bestellzeitpunkt für folgende Artikel ist abgelaufen: …“ | error |

Nur Nr. 10 ist übersetzt; alle anderen Texte sind hart codiert auf Deutsch. Der Typ `warning` wird von keinem Aufrufer verwendet.

## 4. Datenmodelle

**ToastNotificationParameter** ([toast-notification-parameter.ts](../../app/toast-notifications/models/toast-notification-parameter.ts))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `type` | ToastNotificationType | info/warning/error/success |
| `title` | string | Titel |
| `message` | string | Text |
| `actions?` | ToastNotificationAction[] | optionale Aktionen |

**ToastNotification** ([toast-notification.ts](../../app/toast-notifications/models/toast-notification.ts)) – zusätzlich:

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `timeStamp` | number | Zeitpunkt der (letzten) Auslösung in ms |
| `count` | number | Anzahl Wiederholungen (Start 0) |
| `isNew` | boolean | ungelesen im Journal |

**ToastNotificationAction** ([toast-notification-action.ts](../../app/toast-notifications/models/toast-notification-action.ts)): `caption: string`, `action: () => void`.

**ToastNotificationType** ([toast-notification-type.ts](../../app/toast-notifications/models/toast-notification-type.ts)): `info`, `warning`, `error`, `success`.

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| – | keine eigenen | – | – | – |
| GET | `mailmanager/getmails/` (indirekt, Modul P) | – | `MailModel[]` | [mail.service.ts](../../app/mail/services/mail.service.ts#L15) → T-F08 |

## 6. Zustände und Fehlerbehandlung

| Zustand | Altsystem | Neu |
|---------|-----------|-----|
| Keine Meldung | leerer Container | keine Snackbar |
| Mehrere Meldungen | gleichzeitig gestapelt | nacheinander (Queue), siehe 12.10 |
| Wiederholung | Dedup gegen sichtbare Toasts, Zeit neu | Dedup gegen Queue/aktive Snackbar, Zähler im Center |
| Journal | unbegrenzt, im Speicher | begrenzt (z. B. 50 Einträge), im Speicher, beim Logout geleert |
| API-Fehler | Rohtexte (`errorText`, `statusText`) | übersetzte Texte je Statuscode, Rohtext höchstens als Detail (T-3) |
| Offline (PWA) | – | Info-Snackbar „Keine Verbindung“ einmalig bei `offline`-Event |

## 7. Anforderungen an die Neuentwicklung

**Umsetzungskonzept:**
- `NotificationService` (`providedIn: 'root'`) mit API `success()`, `info()`, `warning()`, `error(title, message, options?)` und kompatibler Methode `push(parameter)` (gleiche Parameterstruktur wie `ToastNotificationParameter`).
- Anzeige über **`MatSnackBar`** mit eigener Komponente (`openFromComponent`) für Icon, Titel, Text und max. eine Aktion. Eine interne Queue sorgt dafür, dass Meldungen **nacheinander** erscheinen (`afterDismissed()` öffnet die nächste).
- Typ → `panelClass` (`toast-info`, `toast-success`, `toast-warning`, `toast-error`) mit Farben als CSS-Custom-Properties; Material Icons (`info`, `check_circle`, `warning`, `error`).
- Verlauf als `signal<ToastNotification[]>`; ungelesen-Zähler als `computed`.
- **Optionales Benachrichtigungs-Center:** Glocken-Icon im Header mit `matBadge` (ungelesen). Desktop/Tablet: `MatMenu` oder rechte `MatSidenav` (`mode="over"`) mit `mat-list`; Smartphone: Vollbild-`MatSidenav` oder `MatBottomSheet`. Öffnen setzt alle auf gelesen; Einträge einzeln und gesamt löschbar.

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| T-D01 | M | Zentraler `NotificationService` mit typisierten Methoden; alle Aufrufer aus T-F09 werden darauf umgestellt. | T-1, T-F01 |
| T-D02 | M | Anzeige über `MatSnackBar` mit eigener Snackbar-Komponente (Icon, Titel, Text, optional eine Aktion, Schließen-Button). | T-1, T-F03, T-F06 |
| T-D03 | M | Anzeigedauer je Typ: success/info 5 s (wie Altsystem), warning 8 s, error 10 s oder bis zum Schließen; Werte als Konstanten, optional über neue Konfiguration überschreibbar. | 12.10, T-F04 |
| T-D04 | M | Queue: Meldungen erscheinen nacheinander, nicht übereinander; identische Meldungen (Typ+Titel+Text) in der Queue werden zusammengefasst und gezählt. | 12.10, T-F02 |
| T-D05 | M | Farben/Icons je Typ über CSS-Klassen (`panelClass`) und Material Icons; Farbe nicht einziger Informationsträger (Icon + Text). Kontrast WCAG AA. | T-F05 |
| T-D06 | M | Alle Texte über i18n-Schlüssel; die Texte aus T-F09 werden als Schlüssel angelegt (Deutsch = Originaltext). | 3.4, T-F09 |
| T-D07 | M | API-Fehler werden über einen HTTP-Interceptor bzw. Fehler-Mapper in verständliche Meldungen übersetzt (400/405/500/unbekannt); kein leerer Text bei unbekanntem Status, Rohtexte nur als Zusatz. | T-3, Nr. 3/7/8 |
| T-D08 | S | Benachrichtigungs-Center (MatSidenav/MatMenu) mit Verlauf, Ungelesen-Badge, „Alle löschen“ und Einzel-Löschen; Verlauf auf 50 Einträge begrenzt, beim Logout geleert. Keine Demo-Meldungen. | T-2, T-F07 |
| T-D09 | S | Mail-Hinweis „{n} Neue E-Mail(s)“ nur bei tatsächlich neuen ungelesenen Mails seit der letzten Meldung (letzte gemeldete Mail-ID im Mail-Service halten, nicht in einer Komponente); Aktion „Anzeigen“ öffnet das Postfach. | T-F08, P-1 |
| T-D10 | M | Snackbar-Position: Desktop/Tablet unten rechts; Smartphone unten zentriert oberhalb der Bottom-Navigation und Safe-Area (`env(safe-area-inset-bottom)`). | 12.10, RS-8 |
| T-D11 | M | Barrierefreiheit: `politeness` `assertive` für Fehler, `polite` sonst (Live-Region von `MatSnackBar`). | 7 |
| T-D12 | M | Reines CSS, keine Inline-Styles/Directive für Farben. | 3.3 |

**Framework-Bausteine:** `@csb/notifications` (`NotificationService`, Warteschlange, `NotificationCenterStore`, `csb-notification-center`), `@csb/core` (`CsbHttpError`, `HttpErrorMapper`), `@csb/ui/feedback` (`csb-alert` für dauerhafte Hinweise). App-spezifische Fehlercodes und der Mail-Hinweis (T-D09) bleiben in der App. Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|--------------------|----------------------|-----------------------|
| Snackbar | unten rechts, max. 480 px breit | unten rechts | unten, volle Breite, oberhalb Bottom-Navigation |
| Aktion/Schließen | Text-Button | Text-Button | Icon-/Text-Button ≥ 44 × 44 px |
| Benachrichtigungs-Center | `MatMenu` bzw. Sidenav rechts (360 px) | Sidenav rechts, `over` | Vollbild-Sidenav oder Bottom-Sheet |
| Glocke mit Badge | im Header | im Header | im Header bzw. Drawer |

## 9. Abnahmekriterien

1. Jeder Aufruf aus T-F09 erzeugt eine Snackbar mit passendem Typ, Icon und übersetztem Text.
2. Drei schnell nacheinander ausgelöste unterschiedliche Meldungen erscheinen nacheinander, nicht überlagert.
3. Eine identische Meldung, die während der Anzeige erneut ausgelöst wird, erscheint nicht doppelt; der Zähler im Center steht auf 2.
4. Erfolgsmeldungen verschwinden nach 5 s, Fehlermeldungen bleiben länger (≥ 10 s) bzw. bis zum Schließen.
5. Ein HTTP-Fehler mit unbekanntem Status zeigt eine verständliche Standardmeldung, keinen leeren Text.
6. Das Center zeigt ausgeblendete Meldungen, der Badge zeigt die Anzahl ungelesener; Öffnen setzt ihn auf 0; „Alle löschen“ leert den Verlauf.
7. Nach Logout ist der Verlauf leer.
8. Der Mail-Hinweis erscheint pro neuer Mail genau einmal, nicht bei jedem Öffnen des Postfachs.
9. Auf 360 px Breite verdeckt die Snackbar keine Navigation und respektiert die Safe-Area.

## 10. Auffälligkeiten im Altcode

- **Demo-Code in Produktion:** Jedes Öffnen der Zentrale erzeugt „Test Notifications“ inkl. `alert()` ([notification-center.component.ts](../../app/toast-notifications/components/notification-center.component.ts#L33-L52)).
- **Zentrale nicht erreichbar:** kein Link, Route vermutlich durch Wildcard verdeckt, kein `AuthGuard` ([toast-notifications.module.ts](../../app/toast-notifications/toast-notifications.module.ts#L17-L19), [app.module.ts](../../app/app.module.ts#L53-L55), [app-routing.module.ts](../../app/app-routing.module.ts#L25)).
- **Fehlende Assets:** `garbage_can.svg` und `delete.svg` existieren nicht in `src/assets/images` ([notification-center.component.html](../../app/toast-notifications/components/notification-center.component.html#L3), [#L11](../../app/toast-notifications/components/notification-center.component.html#L11)).
- **Off-by-one beim Zähler:** `count` startet bei 0, Badge erst bei `count > 1` → sichtbar erst beim dritten Auftreten ([toast-notifications.service.ts](../../app/toast-notifications/services/toast-notifications.service.ts#L46), [notification-center.component.html](../../app/toast-notifications/components/notification-center.component.html#L9)).
- **Fehlerhafte Cleanup-Schleife:** `splice` in aufsteigender Schleife überspringt Einträge ([toast-notifications.service.ts](../../app/toast-notifications/services/toast-notifications.service.ts#L75-L81)).
- **Unbegrenztes Journal, Intervall ohne Abmeldung** (Speicherwachstum) ([toast-notifications.service.ts](../../app/toast-notifications/services/toast-notifications.service.ts#L26), [#L79](../../app/toast-notifications/services/toast-notifications.service.ts#L79)).
- **Kein manuelles Schließen** der Toasts (auskommentiert) ([toast-notification.component.html](../../app/toast-notifications/components/toast-notification.component.html#L5-L7)).
- **Mail-Toast bei jedem Öffnen des Mail-Menüs** wegen Komponentenzustand `lastMailId = 0` ([mailsList.component.ts](../../app/mail/components/mailsList/mailsList.component.ts#L50), [app.component.html](../../app/app.component.html#L9)); unübersichtliche Vergleichslogik in `loadMails` ([toast-notifications.component.ts](../../app/toast-notifications/components/toast-notifications.component.ts#L36-L51)); Subscription ohne Abmeldung.
- **Leere Fehlermeldung** bei unbekanntem HTTP-Status bzw. unbekanntem `state` ([ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L320-L329), [#L339-L363](../../app/ordermatrix/shared/ordermatrix.service.ts#L339-L363)); Rohtexte vom Server (`errorText`, `statusText`).
- **`JSON.parse(error._body)`** auf internem Feld bei 405 – bricht bei unerwartetem Body ([ordermatrix.service.ts](../../app/ordermatrix/shared/ordermatrix.service.ts#L347)).
- **Hart codierte deutsche Texte** in fast allen Aufrufern und im Center („Benachrichtigungen“, „Löschen“).
- **Inline-Styles** per Directive statt CSS-Klassen ([toast-color.directive.ts](../../app/toast-notifications/directives/toast-color.directive.ts#L28-L40)); `javascript:void(0)`-Links ([notification-center.component.html](../../app/toast-notifications/components/notification-center.component.html#L10)).
- **Ungenutzt:** `newJournalEntriesCount` ([toast-notifications.service.ts](../../app/toast-notifications/services/toast-notifications.service.ts#L21-L23)), `close()` im Toast, Typ `warning`, `pushService` in `MatrixComponent`/`BasketComponent` nur in auskommentiertem Code.

## 11. Offene Fragen

1. Wird das Benachrichtigungs-Center (T-2, Soll) fachlich benötigt, da es im Altsystem praktisch nicht erreichbar war?
2. Sollen Fehlermeldungen bis zum manuellen Schließen stehen bleiben oder nach einer festen Zeit verschwinden?
3. Soll der Verlauf über einen Reload hinaus (z. B. `sessionStorage`) erhalten bleiben?
4. Mail-Hinweis: weiter nur beim Öffnen des Postfachs oder per Polling/Web Push (Specs Frage 7)?
5. Sollen Server-Rohtexte (`errorText` bei `state 2`) angezeigt werden oder nur übersetzte Standardtexte?
