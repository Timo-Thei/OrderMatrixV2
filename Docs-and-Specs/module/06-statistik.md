# Modul Statistik (S)

> Teil der Spezifikation [Specs.md](../Specs.md), Abschnitt 4.6 / 12.6.
> Zielplattform: Angular 22 (Standalone Components, Signals), Angular Material, reines CSS, responsive (Desktop/Tablet/Smartphone), PWA.

## 1. Zweck

Die Statistik soll zu einem Artikel die Absatzzahlen der vergangenen Wochen als Diagramm zeigen. Das hilft dem Benutzer, die Bestellmenge in der Ordermatrix festzulegen. Im Altsystem gibt es dafür nur noch den Datenzugriff (Service und Modelle) und die eingebundene Chart-Bibliothek. Die Anzeige (`ItemChartComponent`) und ihr Aufruf aus der Matrix sind **auskommentiert bzw. entfernt**. Die Funktion ist im Altsystem also **nicht erreichbar**. Diese Datei beschreibt deshalb den belegbaren Restbestand und leitet daraus die Anforderungen für die Neuentwicklung ab (Specs S-1, S-2).

## 2. Ist-Analyse (Altsystem)

### 2.1 Bestandteile

| Datei | Typ | Aufgabe |
|-------|-----|---------|
| [statistic.service.ts](../../app/ordermatrix/shared/statistic.service.ts#L11) | Service | `getStatisticsData(addressId, itemId, days, calWeekBack)` ruft die Statistikdaten ab ([L18–L32](../../app/ordermatrix/shared/statistic.service.ts#L18)). |
| [statistic-data.model.ts](../../app/ordermatrix/shared/statistic-data.model.ts#L1) | Model | Datenreihe `data: number[]` und `label: string` |
| [statistic-graph.model.ts](../../app/ordermatrix/shared/statistic-graph.model.ts#L3) | Model | Container `chartData: StatisticData[]` (Format von ng2-charts `datasets`) |
| [ordermatrix.module.ts](../../app/ordermatrix/ordermatrix.module.ts#L5) | NgModule | Importiert `ChartsModule` aus `ng2-charts` ([L5](../../app/ordermatrix/ordermatrix.module.ts#L5), [L55](../../app/ordermatrix/ordermatrix.module.ts#L55)) und stellt `StatisticService` bereit ([L32](../../app/ordermatrix/ordermatrix.module.ts#L32), [L65](../../app/ordermatrix/ordermatrix.module.ts#L65)). `ItemChartComponent` ist im Import, in `declarations` und in `entryComponents` auskommentiert ([L28](../../app/ordermatrix/ordermatrix.module.ts#L28), [L90](../../app/ordermatrix/ordermatrix.module.ts#L90), [L94](../../app/ordermatrix/ordermatrix.module.ts#L94)). |
| [matrix.component.ts](../../app/ordermatrix/matrix/matrix.component.ts#L14) | Component | Import und `dialogRef` der `ItemChartComponent` sind auskommentiert ([L14](../../app/ordermatrix/matrix/matrix.component.ts#L14), [L40](../../app/ordermatrix/matrix/matrix.component.ts#L40)). Auch `openStatisticView(itemId)` ist auskommentiert ([L935–L946](../../app/ordermatrix/matrix/matrix.component.ts#L935)). |
| `src/app/ordermatrix/itemchart/` | – | **Nicht vorhanden.** Der Ordner fehlt im Repository, und die Git-Historie enthält ihn nicht. |
| `package.json` | Abhängigkeiten | `chart.js ^2.7.0`, `ng2-charts ^1.6.0` ([package.json L36](../../../package.json#L36), [L43](../../../package.json#L43)) |
| i18n | Texte | `Statistics` „Statistik“, `SalesStatistics` „Absatzstatistik“, `SalesStatisticsCompare` „Vergleichsstatistik Absatz“ ([de_DE.json L172](../../assets/i18n/de_DE.json#L172), [L866–L867](../../assets/i18n/de_DE.json#L866)) |

Ein Suchlauf über `src/app` nach `statistic`, `chart` und `baseChart` findet **keine** Verwendung in einem Template. `StatisticService` wird nirgends injiziert. `StatisticGraph` wird nur im Service importiert ([statistic.service.ts L8](../../app/ordermatrix/shared/statistic.service.ts#L8)) und nicht genutzt.

### 2.2 Routen und Guards

Es gibt keine eigene Route. Die Statistik war als Dialog aus der Matrix gedacht. Belegt ist das durch die auskommentierte Konfiguration `viewContainerRef`, `height: '800px'`, `width: '1000px'`, `data: { itemId }` und `this.dialog.open(ItemChartComponent, config)` ([matrix.component.ts L935–L946](../../app/ordermatrix/matrix/matrix.component.ts#L935)). Es gelten die Guards der Matrix-Route (siehe [04-ordermatrix.md](./04-ordermatrix.md), Abschnitt 2.2).

### 2.3 Steuernde Konfiguration (settings.json)

| Key | Typ | Wirkung im Modul |
|-----|-----|------------------|
| – | – | Kein Flag steuert die Statistik. `showReport`/`reportUrl` gehören zum BI-Modul (Specs 4.10). Der BI-Aufruf je Artikel aus der Matrix ist ebenfalls deaktiviert ([matrix.component.ts L558–L562](../../app/ordermatrix/matrix/matrix.component.ts#L558)). |

Vorschlag: Ein neues optionales Flag `showItemStatistics` (boolean, Default `false`). Ist der Key nicht vorhanden, gilt `false`. Damit bleibt `settings.json` kompatibel (siehe S-D01).

## 3. Funktionen

### S-F01 Statistikdaten abrufen
- **Auslöser:** Im Altsystem keiner. Der Service wird nicht aufgerufen.
- **Ablauf ([statistic.service.ts L18–L32](../../app/ordermatrix/shared/statistic.service.ts#L18)):**
  1. `isLoading = true`.
  2. Pfad `addressId/itemId/days/calWeekBack` bilden.
  3. Bei Erfolg `isLoading = false` und die JSON-Antwort zurückgeben.
  4. Bei Fehler `isLoading = false` und den Fehler weiterreichen.
- **API:** `GET salesorders/getstatisticdata/{addressId}/{itemId}/{days}/{calWeekBack}`.
- **Geschäftsregeln:**
  - Der Rückgabetyp ist als `Observable<StatisticData>` deklariert, also **eine** Reihe. Das Modell `StatisticGraph.chartData` erwartet dagegen eine Liste von Reihen. Annahme: Der Server liefert ein Array von `{data, label}`, z. B. eine Reihe je Vergleichszeitraum. Darauf deutet auch der Key `SalesStatisticsCompare` hin.
  - `days` und `calWeekBack` sind Annahmen: `days` steht für den Zeitraum in Tagen, `calWeekBack` für die Zahl der Kalenderwochen im Rückblick. Specs 12.6 nennt dieselbe Deutung, der Code enthält dazu keine Doku.
- **Fehlerfälle:** keine Meldung im Service.
- **Beleg:** siehe oben.

### S-F02 Diagrammanzeige (entfernt)
- **Auslöser (vorgesehen):** Dialog zu einem Artikel.
- **Ablauf:** Nicht im Code vorhanden. Belegt sind nur `ChartsModule` ([ordermatrix.module.ts L55](../../app/ordermatrix/ordermatrix.module.ts#L55)) und das Datenformat `chartData: StatisticData[]` ([statistic-graph.model.ts L4](../../app/ordermatrix/shared/statistic-graph.model.ts#L4)). Das Format entspricht `datasets` von ng2-charts mit `data` und `label`.
- **Annahme:** Die Darstellung war ein Linien- oder Balkendiagramm mit einer Reihe je Zeitraum. Die X-Achsen-Beschriftung (Tage oder Wochen) ist im Code nicht belegt.

### S-F03 Aufruf aus der Matrix (deaktiviert)
- **Auslöser (vorgesehen):** Klick auf die Artikelnummer in der Matrix.
- **Ist:** Die Artikelnummer ist ein Link `<a (click)="loadReport(item.itemId)">` ([divsmatrix.html L239–L241](../../app/ordermatrix/matrix/divsmatrix.html#L239)). `loadReport` ist leer. Der Kommentar lautet „TODO NEH 07.05.20 der Parameter muss noch auf dem BI Server angepasst werden“ ([matrix.component.ts L558–L562](../../app/ordermatrix/matrix/matrix.component.ts#L558)). `openStatisticView` ist auskommentiert ([L935–L946](../../app/ordermatrix/matrix/matrix.component.ts#L935)).
- **Annahme:** Der Klick auf die Artikelnummer sollte früher die Statistik öffnen und wurde später auf einen BI-Report umgestellt. Beide Varianten sind heute ohne Funktion.

## 4. Datenmodelle

**StatisticData** ([statistic-data.model.ts](../../app/ordermatrix/shared/statistic-data.model.ts#L1))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `data` | number[] | Werte der Reihe (Absatzmengen; Annahme: je Tag bzw. je Woche) |
| `label` | string | Bezeichnung der Reihe (z. B. Zeitraum) |

**StatisticGraph** ([statistic-graph.model.ts](../../app/ordermatrix/shared/statistic-graph.model.ts#L3))

| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `chartData` | StatisticData[] | Reihen des Diagramms, Default `[]` |

## 5. API-Endpunkte

| Methode | Endpunkt | Parameter | Antwort | Verwendet in |
|---------|----------|-----------|---------|--------------|
| GET | `salesorders/getstatisticdata/{addressId}/{itemId}/{days}/{calWeekBack}` | Adresse, Artikel, Zeitraum in Tagen, Rückblick in KW | `StatisticData` bzw. Annahme `StatisticData[]` | S-F01 ([statistic.service.ts L21](../../app/ordermatrix/shared/statistic.service.ts#L21)), im Altsystem ungenutzt |

## 6. Zustände und Fehlerbehandlung

| Zustand | Ist | Soll |
|---------|-----|------|
| Laden | `isLoading` im Service, keine Anzeige | `MatProgressSpinner` im Dialog bzw. Panel |
| Leer (keine Daten) | – | Hinweis „Keine Absatzdaten im gewählten Zeitraum“ statt leerem Diagramm |
| Fehler | Fehler wird weitergereicht | Snackbar und Wiederholen-Button im Dialog. Die Matrix bleibt bedienbar. |
| Offline (PWA) | – | Button deaktiviert, Hinweis „Offline“. Es gibt kein Caching der Statistikdaten (PWA-9). |

## 7. Anforderungen an die Neuentwicklung

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| S-D01 | S | Die Statistik wird nur angeboten, wenn sie fachlich freigegeben ist. Gesteuert wird das über ein neues optionales Flag (Vorschlag `showItemStatistics`, Default `false`). Bestehende `settings.json`-Dateien ohne Key funktionieren unverändert. | S-1, Specs 3.2 |
| S-D02 | S | Einstieg aus der Matrix über ein Symbol bzw. Menü je Artikelzeile („Statistik“, i18n `Statistics`). Die Artikelnummer selbst ist kein toter Link mehr. Die Darstellung ist auf Desktop und Tablet ein `MatDialog`, auf dem Smartphone Vollbild. Ungespeicherte Matrixeingaben bleiben erhalten. | S-1, M-F26, RS-5 |
| S-D03 | S | `StatisticService` als `providedIn: 'root'` mit `HttpClient`. Methode `getStatistics(addressId, itemId, days, calWeekBack): Observable<StatisticData[]>` normalisiert die Antwort auf ein Array, egal ob Objekt oder Array geliefert wird. Zustand im Dialog als Signals (`loading`, `error`, `series`). | S-1, S-F01 |
| S-D04 | S | Parameter `days` und `calWeekBack` per `mat-button-toggle-group` oder `mat-select` (z. B. 7/14/28 Tage; 4/8/12/52 KW zurück). Jeder Wechsel lädt neu, laufende Requests werden mit `switchMap` abgebrochen. Defaults werden mit dem Fachbereich festgelegt. | 12.6, S-F01 |
| S-D05 | S | Liniendiagramm (Alternative Balken) mit Tooltip, Legende und einer Reihe je `StatisticData`. Die Bibliothek ist offen (Specs 10.4). Empfehlung: `chart.js` ≥ 4 direkt bzw. über `ng2-charts` in einer zu Angular 22 passenden Version. Das Diagramm wird lazy geladen und gehört nicht ins Initial-Bundle. | S-1, Specs 7 |
| S-D06 | S | Barrierefreiheit: Zu jedem Diagramm gibt es eine umschaltbare Datentabelle (`mat-table`, „Als Tabelle anzeigen“) und `aria-label` bzw. `role="img"` mit Zusammenfassung. Farben sind unterscheidbar, Reihen tragen zusätzlich Linienstile. | S-2, WCAG |
| S-D07 | S | Responsiv: Das Diagramm füllt die Containerbreite (`responsive: true`, `maintainAspectRatio: false` mit CSS-Höhe). Auf dem Smartphone steht die Legende unter dem Diagramm und bricht um. Achsenbeschriftungen werden ausgedünnt. | S-2, 12.6 |
| S-D08 | S | Styles nur als CSS. Die Theme-Farben für die Reihen kommen aus CSS Custom Properties des Material-Themes. | 3.3 |
| S-D09 | M | Toten Code nicht übernehmen: `StatisticGraph` (wird durch Typ `StatisticData[]` ersetzt), `ChartsModule`-Import im Matrixmodul. | Abschnitt 10 |
| S-D10 | S | Unit-Tests: Service (URL-Aufbau, Normalisierung), Dialog (Laden, Leer, Fehler, Parameterwechsel), Tabellenalternative. | Specs 3.5 |

**Framework-Bausteine:** `@csb/ui/overlay` (`DialogService`, `csb-dialog`), `@csb/ui/forms` (`csb-button-toggle-group`, `csb-select`), `@csb/ui/feedback` (`csb-loading`, `csb-empty-state`, `csb-error-state`), `@csb/ui/data` (Tabellenalternative über `csb-responsive-table`), `@csb/i18n`. Die Chart-Komponente ist im Framework noch nicht spezifiziert (Chart-Bibliothek offen, siehe [framework/04-ui.md](../framework/04-ui.md#7-offene-fragen)). Übersicht: [framework/README.md](../framework/README.md).

## 8. Responsive Verhalten

| Element | Desktop (≥ 960 px) | Tablet (600–959 px) | Smartphone (< 600 px) |
|---------|---------------------|----------------------|-----------------------|
| Container | `MatDialog` ca. 900 × 600 px | `MatDialog` 90 vw × 80 vh | Vollbild-Dialog mit Toolbar „Zurück“ |
| Parameterauswahl | Button-Toggles über dem Diagramm | dito | `mat-select` (zwei Felder untereinander) |
| Diagramm | volle Breite, Legende rechts | volle Breite, Legende oben | volle Breite, Höhe ca. 50 vh, Legende unten und umbrechend, Querformat empfohlen |
| Tabellenalternative | Umschalter „Tabelle“ | dito | Tabelle horizontal scrollbar mit fixierter erster Spalte |

## 9. Abnahmekriterien

1. Ist das Flag aus bzw. fehlt der Key, gibt es keinen Statistik-Einstieg, und `settings.json` lädt fehlerfrei.
2. Ist das Flag an, öffnet der Einstieg in einer Matrixzeile die Statistik des Artikels für die aktuelle Adresse. Der Request lautet `GET salesorders/getstatisticdata/{addressId}/{itemId}/{days}/{calWeekBack}`.
3. Ein Wechsel von Zeitraum oder Rückblick lädt die Daten neu. Ein vorheriger Request wird abgebrochen.
4. Leere Daten zeigen einen Hinweis, Fehler eine Snackbar mit Wiederholen. Die Matrixeingaben bleiben erhalten.
5. Die Tabellenalternative enthält dieselben Werte wie das Diagramm und ist per Screenreader lesbar.
6. Bei 360 px Breite ist das Diagramm lesbar: Legende umbrochen, keine horizontale Seiten-Scrollbar (RS-1, 12.6 Akzeptanz).
7. Die Chart-Bibliothek ist nicht im Initial-Bundle (Lazy Chunk).

## 10. Auffälligkeiten im Altcode

1. **Funktion nicht erreichbar:** `ItemChartComponent` fehlt. Import, Deklaration und Aufruf sind auskommentiert ([ordermatrix.module.ts L28](../../app/ordermatrix/ordermatrix.module.ts#L28), [matrix.component.ts L935–L946](../../app/ordermatrix/matrix/matrix.component.ts#L935)).
2. **Ungenutzte Abhängigkeiten:** `ChartsModule` (ng2-charts/chart.js 2.x) wird ins Matrixmodul geladen, ohne dass ein `baseChart` existiert ([ordermatrix.module.ts L55](../../app/ordermatrix/ordermatrix.module.ts#L55)). Das vergrößert das Bundle unnötig.
3. **`StatisticService` wird bereitgestellt, aber nie injiziert** ([L65](../../app/ordermatrix/ordermatrix.module.ts#L65)). `StatisticGraph` wird importiert, aber nicht genutzt ([statistic.service.ts L8](../../app/ordermatrix/shared/statistic.service.ts#L8)). `ReplaySubject` und `Subject` werden importiert, aber nicht genutzt ([L3](../../app/ordermatrix/shared/statistic.service.ts#L3)).
4. **Typen inkonsistent:** Der Service liefert `Observable<StatisticData>`, das Diagramm-Modell erwartet `StatisticData[]` ([statistic.service.ts L18](../../app/ordermatrix/shared/statistic.service.ts#L18), [statistic-graph.model.ts L4](../../app/ordermatrix/shared/statistic-graph.model.ts#L4)).
5. **Ladezustand im Singleton-Service** (`isLoading`): Parallele Aufrufe würden sich gegenseitig überschreiben ([statistic.service.ts L13–L22](../../app/ordermatrix/shared/statistic.service.ts#L13)).
6. **Toter Link:** Die Artikelnummer in der Matrix ist als Link gestaltet, löst aber nichts aus ([divsmatrix.html L240](../../app/ordermatrix/matrix/divsmatrix.html#L240), [matrix.component.ts L559–L562](../../app/ordermatrix/matrix/matrix.component.ts#L559)).
7. **Feste Dialoggröße** 1000 × 800 px in der auskommentierten Konfiguration ([matrix.component.ts L938–L939](../../app/ordermatrix/matrix/matrix.component.ts#L938)). Auf Tablet und Smartphone wäre das unbrauchbar.

## 11. Offene Fragen

1. **Freigabe:** Soll die Statistik in der Neuentwicklung überhaupt angeboten werden? Sie ist im Altsystem nicht erreichbar, Specs S-1/S-2 haben Prio S.
2. **API-Vertrag:** Liefert `salesorders/getstatisticdata` ein Objekt oder ein Array von `{data, label}`? Wie lauten die X-Achsen-Beschriftungen (Tage/Wochen), und wie sind `days`/`calWeekBack` genau definiert? Ist der Endpunkt im Backend noch aktiv?
3. **Vergleichsstatistik:** Ist mit `SalesStatisticsCompare` ein Vorjahresvergleich gemeint, also zwei Reihen?
4. **Einstieg:** Statistik und BI-Report je Artikel hängen beide an der Artikelnummer (M-F26). Welcher Einstieg ist gewünscht, oder beide über ein Menü?
5. **Chart-Bibliothek** (Specs 10.4): chart.js 4 bzw. ng2-charts oder eine Alternative wie ECharts oder ngx-charts?
6. **Flag-Name:** Ist das neue Flag `showItemStatistics` in Ordnung, oder soll ein bestehendes Flag (z. B. `showReport`) wiederverwendet werden?
