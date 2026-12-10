# @csb/testing – Test-Hilfen

Präfix der Anforderungs-IDs: **FW-TST**. Übersicht: [README.md](./README.md).

## 1. Zweck

`@csb/testing` erleichtert Unit- und Komponententests in Apps, die `@csb`-Pakete verwenden. Es wird nur als `devDependency` installiert und nie im Produktions-Bundle verwendet.

## 2. Abhängigkeiten

| Art | Pakete |
|-----|--------|
| peerDependencies | `@angular/core`, `@angular/common/http/testing`, `@angular/router/testing` (^22) |
| `@csb`-Pakete | alle Laufzeitpakete (`core`, `auth`, `i18n`, `ui`, `notifications`, `pwa`, `print`) als `peerDependencies`; nicht installierte Pakete werden über sekundäre Einstiegspunkte getrennt (`@csb/testing/auth`, `@csb/testing/ui` …) |

## 3. Öffentliche API (Überblick)

| Export | Beschreibung |
|--------|--------------|
| `provideCsbTestingCore({ config })` | Stellt `ConfigService` mit fester Konfiguration bereit, In-Memory-Storage, Interceptors ohne Netz |
| `provideFakeAuth({ user, authenticated, token })` (`@csb/testing/auth`) | Fake-`AuthProvider` mit steuerbarem Zustand |
| `provideFakeI18n({ translations })` (`@csb/testing/i18n`) | Übersetzungen aus Objekt statt HTTP; Pipe liefert Schlüssel oder Text |
| `NotificationSpy` (`@csb/testing/notifications`) | Erfasst Meldungen zur Prüfung (`expectError('Key')`) |
| `FeatureFlagStub` | Setzt Flags je Test |
| `setViewport('handset' \| 'tablet' \| 'desktop')` (`@csb/testing/ui`) | Simuliert Breakpoints für `BreakpointService` |
| Harnesses (`@csb/testing/ui`) | Re-Export der Harnesses aus `@csb/ui/testing` (ein Harness je `csb-*`-Komponente, FW-UI-D26) |

## 4. Anforderungen

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-TST-D01 | M | Hilfen sind unabhängig vom gewählten Test-Runner nutzbar (keine Jasmine- oder Vitest-spezifischen APIs in der öffentlichen Schnittstelle). | Specs 10 Frage 3 |
| FW-TST-D02 | M | Fakes implementieren dieselben abstrakten Klassen/Tokens wie die echten Pakete, damit App-Code ohne Änderungen getestet werden kann. | – |
| FW-TST-D03 | M | Für jedes Feature-Flag einer App lassen sich mit `FeatureFlagStub` Tests „Flag an/aus“ ohne Konfigurationsdatei schreiben. | Specs 9 Nr. 8, E-D08 |
| FW-TST-D04 | S | Beispieltests im Paket-README (Guard, Interceptor, Komponente mit Breakpoint). | – |
