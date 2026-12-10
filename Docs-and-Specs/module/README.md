# Fachliche Module – Detailspezifikationen

Dieses Verzeichnis enthält je fachlichem Modul eine eigene Spezifikation. Grundlage ist eine Analyse des bestehenden Angular-4.4-Clients. Die übergeordneten Anforderungen stehen in [Specs.md](../Specs.md).

Jede Moduldatei hat denselben Aufbau:

1. Zweck
2. Ist-Analyse (Bestandteile, Routen, Guards, steuernde `settings.json`-Keys)
3. Funktionen (`<Präfix>-Fnn`) mit Auslöser, Ablauf, API, Geschäftsregeln, Fehlerfällen und Codebeleg
4. Datenmodelle
5. API-Endpunkte
6. Zustände und Fehlerbehandlung
7. Anforderungen an die Neuentwicklung (`<Präfix>-Dnn`)
8. Responsive Verhalten (Desktop, Tablet, Smartphone)
9. Abnahmekriterien
10. Auffälligkeiten im Altcode
11. Offene Fragen

## Übersicht

| Nr. | Modul | Präfix | Datei | Specs.md | Status |
|-----|-------|--------|-------|----------|--------|
| 01 | Authentifizierung und Sitzung | A | [01-authentifizierung.md](./01-authentifizierung.md) | 4.1, 12.1 | im Umfang |
| 02 | Startseite, Navigation, Adressauswahl | N | [02-navigation-adresse.md](./02-navigation-adresse.md) | 4.2, 12.2 | im Umfang |
| 03 | Katalog | K | [03-katalog.md](./03-katalog.md) | 4.3, 12.3 | im Umfang |
| 04 | Ordermatrix – Erfassung | M | [04-ordermatrix.md](./04-ordermatrix.md) | 4.4, 12.4 | im Umfang |
| 05 | Warenkorb | W | [05-warenkorb.md](./05-warenkorb.md) | 4.5, 12.5 | im Umfang |
| 06 | Statistik | S | [06-statistik.md](./06-statistik.md) | 4.6, 12.6 | im Umfang |
| 07 | Archiv | R | [07-archiv.md](./07-archiv.md) | 4.8, 12.7 | im Umfang |
| 08 | Mail-Postfach | P | [08-mail.md](./08-mail.md) | 4.9, 12.8 | im Umfang |
| 09 | Auswertungen und BI | I | [09-auswertungen-bi.md](./09-auswertungen-bi.md) | 4.10, 12.9 | im Umfang |
| 10 | Benachrichtigungen | T | [10-benachrichtigungen.md](./10-benachrichtigungen.md) | 4.11, 12.10 | im Umfang |
| 11 | Einstellungen, Mandanten, Sprache | E | [11-einstellungen-mandanten-sprache.md](./11-einstellungen-mandanten-sprache.md) | 3.2, 3.4, 4.12, 12.11 | im Umfang |
| 12 | Druck | D | [12-druck.md](./12-druck.md) | 4.13, 12.12 | im Umfang |
| 13 | Bestellungen | BE | [13-bestellungen.md](./13-bestellungen.md) | 4.7, 12.13 | offen (Routen im Altsystem deaktiviert) |
| 14 | Reklamationen | RK | [14-reklamationen.md](./14-reklamationen.md) | 4.7, 12.13 | offen (Routen im Altsystem deaktiviert) |

## Konventionen

- **Funktions-IDs** `<Präfix>-Fnn` beschreiben den Ist-Stand im Altsystem.
- **Anforderungs-IDs** `<Präfix>-Dnn` sind Detailanforderungen an die Neuentwicklung. Sie verfeinern die IDs in [Specs.md](../Specs.md), z. B. `M-3`.
- **Priorität:** M = Muss, S = Soll, K = Kann.
- **Codebelege** verlinken relativ in den Altcode unter `src/app`.
- **Konfiguration:** Alle Keys aus `assets/settings.json` bleiben kompatibel (siehe [Specs.md](../Specs.md), Abschnitt 3.2 und E-5).
- **Framework-Bausteine:** Am Ende von Abschnitt 7 jedes Moduls stehen die genutzten Pakete des Frameworks `@csb` (siehe [framework/README.md](../framework/README.md) und [Specs.md](../Specs.md), Abschnitt 3.6). Querschnittsanforderungen werden dort als `FW-<Kürzel>-Dnn` verfeinert.
