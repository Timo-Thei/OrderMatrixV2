# @csb/pwa – Installation, Updates und Offline-Verhalten

Präfix der Anforderungs-IDs: **FW-PWA**. Übersicht: [README.md](./README.md).

## 1. Zweck

`@csb/pwa` ergänzt `@angular/service-worker` um die Bausteine, die jede installierbare App braucht: Update-Hinweis, Installationshinweis, Offline-Erkennung und -Seite, Bereinigung bei Logout sowie Vorlagen für Service-Worker-Konfiguration und Manifest. Fachdaten werden nicht offline gespeichert.

## 2. Abhängigkeiten

| Art | Pakete |
|-----|--------|
| peerDependencies | `@angular/core`, `@angular/common`, `@angular/service-worker` (^22) |
| `@csb`-Pakete | `@csb/core` (`SESSION_CLEANUP`, Config), `@csb/i18n`, `@csb/notifications` (Update-Hinweis), `@csb/ui` (`csb-status-page`) |

## 3. Öffentliche API (Überblick)

| Export | Art | Beschreibung |
|--------|-----|--------------|
| `provideCsbPwa(options)` | Provider-Funktion | Aktiviert Service Worker (`enabled`), Update-Prüfintervall, Install-Hinweis |
| `PwaUpdateService` | Service | Erkennt neue Versionen (`SwUpdate.versionUpdates`), zeigt Hinweis mit Aktion „Aktualisieren“ |
| `InstallPromptService` | Service | Fängt `beforeinstallprompt` ab, Signal `canInstall`, `prompt()`; erkennt iOS und Standalone-Modus |
| `csb-install-button` / `csb-ios-install-hint` | Komponenten | Button „App installieren“ bzw. Anleitung für iOS |
| `NetworkStatusService` | Service | Signal `online` |
| `csb-offline-page` | Komponente | Offline-Seite mit Hinweis und „Erneut versuchen“ |
| `ngsw-config.template.json` | Datei (Asset) | Vorlage für die Service-Worker-Konfiguration |
| `manifest.template.webmanifest` | Datei (Asset) | Vorlage mit Platzhaltern für Branding |
| `applyManifestBranding(branding)` | Funktion | Setzt Titel/Theme-Color zur Laufzeit; Build-Skript ersetzt Manifest-Platzhalter |

## 4. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-PWA-D01 | M | Service Worker über `@angular/service-worker`; Registrierung nur bei `enabled` und nur unter HTTPS bzw. `localhost`. | PWA-7, Specs 6.3 |
| FW-PWA-D02 | M | Die Vorlage `ngsw-config.template.json` cacht App-Shell und statische Assets (JS, CSS, Bilder, Fonts, i18n-JSON). Sie enthält **keine** `dataGroups` für API- oder IdP-URLs (Discovery, Token, JWKS). | PWA-8, PWA-9, Specs 6.3 |
| FW-PWA-D03 | M | `PwaUpdateService` meldet neue Versionen über `@csb/notifications` mit Aktion „Aktualisieren“ (aktiviert die neue Version und lädt neu). Bei `unrecoverable`-Zustand wird ein Neuladen angeboten. | PWA-11 |
| FW-PWA-D04 | M | `NetworkStatusService` und `csb-offline-page`: ohne Netz eine verständliche Offline-Seite bzw. ein Hinweis mit „Erneut versuchen“. Die Seite und ihre Icons sind über den Service Worker verfügbar. | PWA-10, PWA-13 |
| FW-PWA-D05 | S | Install-Hinweis über `beforeinstallprompt` (Android/Desktop); auf iOS eine Anleitung („Teilen → Zum Home-Bildschirm“). Nicht anzeigen im Standalone-Modus. | PWA-4 |
| FW-PWA-D06 | S | Beim Sitzungsende (`SESSION_CLEANUP`) werden benutzerbezogene Cache-Einträge und Storage gelöscht; App-Shell-Caches bleiben. | PWA-12 |
| FW-PWA-D07 | M | Manifest-Vorlage mit `name`, `short_name`, `start_url`, `scope`, `display: standalone`, `theme_color`, `background_color`, `lang`; Platzhalter für Branding. Ein Build-/Deploy-Skript (im Paket unter `bin/`) ersetzt die Platzhalter aus der Konfiguration. | PWA-1, E-D07 |
| FW-PWA-D08 | M | Checkliste und Skript zur Icon-Erzeugung (192, 512, maskable 512, Apple Touch 180) im Paket-README; Icons selbst liefert die App. | PWA-2 |
| FW-PWA-D09 | M | Routing und Login funktionieren im Standalone-Modus (Pfad-Routing, korrekte `base href`, OIDC per Redirect). Die Showcase-App testet dies. | PWA-5, Specs 6.3 |

## 5. Tests und Abnahme

- Unit-Tests: Update-Erkennung und Aktion, Install-Prompt-Zustände, iOS-Erkennung, Online/Offline-Wechsel, Bereinigung bei Sitzungsende.
- Lighthouse-PWA-Prüfung der Showcase-App (installierbar, Manifest, Service Worker, Icons).

## 6. Offene Fragen

1. Dynamisches Manifest zur Laufzeit (je Mandant) oder Platzhalter-Ersetzung beim Deployment (Modul 11, E-D07)?
2. Offline-Funktionen über den Hinweis hinaus (Specs.md Abschnitt 10, Frage 6) – derzeit nicht im Umfang.
