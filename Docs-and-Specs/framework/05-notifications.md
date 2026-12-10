# @csb/notifications – Meldungen und Benachrichtigungszentrale

Präfix der Anforderungs-IDs: **FW-NOTI**. Übersicht: [README.md](./README.md).

## 1. Zweck

`@csb/notifications` zeigt Erfolgs-, Info-, Warn- und Fehlermeldungen einheitlich als Material-Snackbar an, verwaltet eine Warteschlange und optional einen Verlauf (Benachrichtigungszentrale). API-Fehler aus `@csb/core` werden als verständliche Meldungen dargestellt.

## 2. Abhängigkeiten

| Art | Pakete |
|-----|--------|
| peerDependencies | `@angular/core`, `@angular/common`, `@angular/material`, `@angular/cdk` (^22) |
| `@csb`-Pakete | `@csb/core` (`CsbHttpError`, `SESSION_CLEANUP`), `@csb/i18n` (Texte) |

## 3. Öffentliche API (Überblick)

| Export | Art | Beschreibung |
|--------|-----|--------------|
| `provideCsbNotifications(options?)` | Provider-Funktion | Dauern je Typ, Position, Verlaufsgröße, Zusammenfassen gleicher Meldungen |
| `NotificationService` | Service | `success()`, `info()`, `warning()`, `error()`, `fromHttpError(err)`; Parameter: Titel-/Text-Schlüssel, Parameter, optionale Aktion |
| `NotificationCenterStore` | Service | Signals `items`, `unreadCount`; `markAllRead()`, `clear()` |
| `csb-notification-center` | Komponente | Verlauf als Panel/Menü (`MatSidenav`/`MatMenu`) |
| `notifyHttpErrors()` | Interceptor-Feature | Zeigt normalisierte HTTP-Fehler automatisch an (abschaltbar je Request über `HttpContextToken`) |

## 4. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-NOTI-D01 | M | Zentraler `NotificationService` mit typisierten Methoden je Meldungstyp. | T-D01, T-1 |
| FW-NOTI-D02 | M | Anzeige über `MatSnackBar` mit eigener Komponente (Icon, Titel, Text, optional eine Aktion, Schließen-Button). | T-D02 |
| FW-NOTI-D03 | M | Anzeigedauer je Typ konfigurierbar; Defaults: success/info 5 s, warning 8 s, error bleibt länger bzw. bis zum Schließen (Wert konfigurierbar). | T-D03, Specs 12.10 |
| FW-NOTI-D04 | M | Warteschlange: Meldungen erscheinen nacheinander; identische Meldungen (Typ, Titel, Text) in der Warteschlange werden zusammengefasst und gezählt. | T-D04 |
| FW-NOTI-D05 | M | Farbe und Icon je Typ über CSS-Klassen und CSS-Custom-Properties; Farbe ist nie der einzige Informationsträger. Kontrast WCAG AA. Keine Inline-Styles. | T-D05, T-D12 |
| FW-NOTI-D06 | M | Alle Texte als i18n-Schlüssel mit Parametern; Rohtexte (z. B. vom Server) nur als Zusatz. | T-D06 |
| FW-NOTI-D07 | M | `fromHttpError` nutzt den i18n-Schlüssel aus `CsbHttpError` (FW-CORE-D13); unbekannter Status → allgemeiner, nicht leerer Text. | T-D07, T-3 |
| FW-NOTI-D08 | S | Benachrichtigungszentrale mit Verlauf (Default max. 50 Einträge), Ungelesen-Zähler und „alle gelesen“. Beim Sitzungsende geleert (`SESSION_CLEANUP`). | T-D08, T-2 |
| FW-NOTI-D09 | M | Position: Desktop/Tablet unten rechts; Smartphone unten zentriert oberhalb einer Bottom-Navigation und der Safe Area (`env(safe-area-inset-bottom)`). Abstand über CSS-Custom-Property, die `csb-shell` setzt. | T-D10, RS-8 |
| FW-NOTI-D10 | M | Barrierefreiheit: `politeness` `assertive` für Fehler, `polite` sonst. | T-D11 |

## 5. Tests und Abnahme

- Unit-Tests: Dauer je Typ, Warteschlange und Zusammenfassen, HTTP-Fehler-Abbildung, Verlauf (Begrenzung, Ungelesen, Leeren bei Sitzungsende), Politeness.

## 6. Offene Fragen

1. Sollen Dauern über die Laufzeitkonfiguration der App überschreibbar sein (Modul 10, T-D03)? Das Paket unterstützt dies über Optionen als Funktion.
