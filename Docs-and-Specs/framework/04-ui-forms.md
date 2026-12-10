# @csb/ui/forms – Eingabe-Komponenten

Präfix der Anforderungs-IDs: **FW-UI-FRM**. Übergeordnet: [04-ui.md](./04-ui.md) (Theme, Material-Standardisierung, gemeinsame Regeln).

## 1. Zweck

Einheitliche Eingabe-Komponenten auf Basis von `mat-form-field` und den Material-Formularkomponenten. Sie legen Darstellung, Validierungsanzeige, Lesemodus, Responsive- und Touch-Verhalten zentral fest, sodass Formulare in allen Apps gleich aussehen und sich gleich verhalten.

## 2. Gemeinsame Eingabe-API

Alle Eingabe-Komponenten implementieren `ControlValueAccessor` und funktionieren mit Reactive Forms (`formControl`, `formControlName`) und Template-Driven Forms (`ngModel`). Ohne Formular-API ist eine Bindung über `model()` (`[(value)]`) möglich.

| Input/Output | Typ | Beschreibung |
|--------------|-----|--------------|
| `label` | `string` (i18n-Schlüssel oder Text) | Sichtbares Label; Pflicht, sofern kein `ariaLabel` |
| `hint` | `string` | Hilfetext unter dem Feld |
| `placeholder` | `string` | Platzhalter (ersetzt nie das Label) |
| `required` | `boolean` | Pflichtfeld; Kennzeichnung `*` mit Screenreader-Text |
| `disabled` | `boolean` | Über Formular-API oder Input |
| `readonly` | `boolean` | **Lesemodus:** Darstellung als Ausgabe (`csb-value`, siehe [04-ui-display.md](./04-ui-display.md)) statt deaktiviertem Feld |
| `errorMessages` | `Record<string, string>` | Überschreibt Meldungen je Validator-Schlüssel |
| `size` | `'sm' \| 'md' \| 'lg'` | Höhe/Dichte; auf Touch-Geräten mindestens 44 px |
| `ariaLabel`, `ariaDescribedBy` | `string` | Barrierefreiheit |
| `value` | `model<T>()` | Zweiwege-Bindung ohne Formular |
| `blurred`, `focused` | Output | Fokus-Ereignisse |
| Slots | `csbPrefix`, `csbSuffix`, `csbHint` | Icons, Einheiten, Aktionen, eigene Hinweise |

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-FRM-D01 | M | Alle Eingabe-Komponenten implementieren `ControlValueAccessor` bzw. `MatFormFieldControl` und unterstützen Reactive und Template-Driven Forms. | – |
| FW-UI-FRM-D02 | M | Einheitliche Inputs gemäß Tabelle oben; IDs für Label/Hint/Fehler werden automatisch erzeugt und per `aria-describedby` verknüpft. | FW-UI-D21, Specs 7 |
| FW-UI-FRM-D03 | M | **Zentrale Fehlermeldungen:** Validator-Schlüssel (`required`, `minlength`, `maxlength`, `min`, `max`, `pattern`, `email`, `matDatepickerParse`, `matDatepickerMin` …) werden über die Registry `CSB_VALIDATION_MESSAGES` auf i18n-Schlüssel mit Parametern abgebildet (z. B. `{ requiredLength }`). Apps erweitern die Registry um eigene Validatoren (z. B. `passwordPolicy` aus `@csb/auth`). | A-D08, T-D06 |
| FW-UI-FRM-D04 | M | Fehler werden nach `touched` oder nach Absenden angezeigt (`CsbErrorStateMatcher`), immer nur die erste Meldung je Feld, mit `role="alert"` bzw. Live-Region. | FW-UI 5.2 |
| FW-UI-FRM-D05 | M | `readonly` stellt den Wert formatiert als Ausgabe dar (gleiches Layout, keine Eingabeoptik); Screenreader lesen Label und Wert. | – |
| FW-UI-FRM-D06 | M | Auf Smartphone haben Felder volle Breite, Touch-Ziele mindestens 44 × 44 px und passende Tastaturen (`inputmode`, `autocomplete`, `enterkeyhint`). | RS-1, RS-3, M-2 |
| FW-UI-FRM-D07 | S | Unterstützung von Angular Signal Forms, sobald diese stabil sind; bis dahin keine API, die das verhindert (siehe [04-ui.md](./04-ui.md#7-offene-fragen), Frage 5). | – |

## 3. Textfelder

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-text-field` | M | Einzeiliges Textfeld. `type`: `text`, `email`, `tel`, `url`. Optionen: `maxLength` mit Zeichenzähler, `clearable` (Löschen-Button), `autocomplete`, `trim` (Leerzeichen am Rand entfernen, Default an). | A-D01 |
| `csb-password-field` | M | Passwortfeld mit Sichtbarkeits-Umschalter (`aria-pressed`, übersetztes Label), `autocomplete` `current-password`/`new-password`, optional Anzeige der Passwortregeln mit Erfüllungsstatus. | A-D01, A-D08 |
| `csb-textarea` | M | Mehrzeilig mit `cdkTextareaAutosize` (`minRows`, `maxRows`), Zeichenzähler. | B-2 |
| `csb-search-field` | M | Suchfeld mit Absenden (Enter/Button), optional Entprellung (`debounce`), Löschen-Button, `enterkeyhint="search"`. Auf Smartphone optional als Vollbild-Suchansicht (`expandOnHandset`). | K-2 |

## 4. Zahlenfelder

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-number-field` | M | Zahleneingabe mit `mode`: `integer`, `decimal`, `currency`, `percent`. Locale-abhängiges Parsen und Formatieren (Dezimal- und Tausendertrennzeichen aus `@csb/i18n`), `min`, `max`, `step`, `decimals`, `allowNegative` (Default `false`), Einheit als Suffix (`unit`). `inputmode` passend (`numeric`/`decimal`). Wert im Modell immer `number \| null`. | M-2, W-2 |
| `csb-number-field` mit `stepper` | S | Plus/Minus-Buttons (je 44 px) für Mengeneingaben auf Touch-Geräten; lange Taste wiederholt. | M-2, RS-3 |
| `csbNumericInput` | M | Leichtgewichtige **Direktive** für native `<input>` ohne `mat-form-field` (z. B. Zellen in `csb-sticky-grid`): `inputmode="numeric"`, nur nicht-negative Ganzzahlen (konfigurierbar), Auswahl des Inhalts bei Fokus, Touch-Ziel 44 px. | M-2, RS-4 |

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-FRM-D10 | M | Ungültige Zeichen werden bei der Eingabe nicht übernommen; Einfügen (Paste) wird bereinigt oder als Fehler gemeldet, nicht still verfälscht. | M-16 |
| FW-UI-FRM-D11 | M | Leere Eingabe ergibt `null` (nicht `0`); die App entscheidet über die Bedeutung. | Specs 12.4 |

## 5. Auswahl

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-select` | M | Einfach- oder Mehrfachauswahl (`multiple`). Optionen als `CsbOption<T>[]` (`value`, `label`, `disabled`, `group`, `icon`) oder über `optionLabel`/`optionValue`-Funktionen. Optional `searchable` (Filterfeld im Panel ab konfigurierbarer Anzahl), `clearable`, Gruppierung, Vergleichsfunktion `compareWith`. Ein einzelner Eintrag kann automatisch gewählt und ausgeblendet werden (`autoSelectSingle`). | A-D02, M-4 |
| `csb-autocomplete` | M | Freitext mit Vorschlägen; Optionen statisch oder asynchron (`search: (term) => Observable<CsbOption[]>`), Entprellung, Mindestzeichen, Ladeanzeige, „Keine Treffer“. `requireSelection` erzwingt gültige Auswahl. | N-D09 |
| `csb-select-dialog` (aus overlay) | S | Auswahl aus langer Liste mit Suchfeld; Desktop als Autocomplete, Smartphone als Vollbild-Dialog/Bottom-Sheet. Beschreibung in [04-ui-overlay.md](./04-ui-overlay.md). | N-D09 |
| `csb-chips-field` | S | Mehrere Werte als Chips (freie Eingabe mit Trennzeichen oder Auswahl aus Vorschlägen), Entfernen per Tastatur. | – |
| `csb-checkbox` | M | Einzelne Checkbox, optional `indeterminate`. | – |
| `csb-checkbox-group` | S | Mehrfachauswahl aus `CsbOption[]` als Checkbox-Liste, Wert `T[]`, Layout `vertical`/`horizontal`, optional „Alle auswählen“. | – |
| `csb-radio-group` | M | Einfachauswahl aus `CsbOption[]`, Layout `vertical`/`horizontal`, auf Smartphone immer vertikal. | – |
| `csb-toggle` | M | Ein/Aus-Schalter (`mat-slide-toggle`) mit Label und optionalem Beschreibungstext. | E-D14 |
| `csb-button-toggle-group` | S | Segmentierte Auswahl (einfach/mehrfach) für wenige Optionen, z. B. Zeitraum 7/14/28 Tage; auf Smartphone umbrechend oder als `csb-select` (`collapseOnHandset`). | S-D04 |
| `csb-slider`, `csb-range-slider` | K | Schieberegler (einzeln/Bereich) mit Wertanzeige und Tastaturschritten. | – |

## 6. Datum und Zeit

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-date-field` | M | Datumseingabe mit `mat-datepicker`; Locale und Format aus `@csb/i18n`; `min`, `max`, `dateFilter`; auf Smartphone Kalender als Touch-UI (`touchUi`). Modellwert `Date \| null` ohne Zeitanteil. | Specs 12.7 |
| `csb-date-range` | M | Datumsbereich (`mat-date-range-input`) mit Pflichtfeldern und Validierung „Von ≤ Bis“ (`dateRangeOrder`), optionale Vorgaben (Heute, letzte 7 Tage, aktueller Monat). | Specs 12.7 |
| `csb-time-field` | S | Uhrzeit (`mat-timepicker`), Intervall konfigurierbar. | – |
| `csb-datetime-field` | K | Kombination aus Datum und Uhrzeit. | – |
| `csb-week-field` | S | Auswahl einer ISO-Kalenderwoche (`KW nn / yyyy`) mit Vor/Zurück-Buttons; liefert Startdatum (Montag) und Wochennummer. Optional mit vorgegebener Liste erlaubter Wochen (`weeks: CsbWeek[]`). | M-3 |

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-FRM-D20 | M | Datumswerte werden ohne Zeitzonenversatz behandelt; Hilfsfunktion für `yyyy-MM-dd` aus `@csb/i18n` (FW-I18N-D08). | Specs 12.4 |
| FW-UI-FRM-D21 | M | Manuelle Eingabe im Locale-Format ist möglich; ungültige Eingaben erzeugen den Fehler `matDatepickerParse` mit verständlicher Meldung. | – |

## 7. Formular-Bausteine

| Komponente | Prio | Beschreibung | Bezug |
|------------|------|--------------|-------|
| `csb-form` | M | Formular-Container: Absenden per Enter, `submitted`-Zustand für Fehleranzeige, Fokus auf das erste ungültige Feld nach Absenden, Schutz gegen doppeltes Absenden (`busy`). | A-D01 |
| `csb-form-section` | M | Abschnitt mit Überschrift und optionaler Beschreibung (`fieldset`/`legend`). | – |
| `csb-form-grid` | M | Responsives Feldraster: Spaltenzahl je Breakpoint (Default 1/2/3), Felder können Spalten überspannen (`csbSpan`). | RS-1 |
| `csb-form-actions` | M | Aktionszeile (Primär rechts, Sekundär links); auf Smartphone gestapelt bzw. fixiert am unteren Rand mit Safe Area (`sticky`). | RS-8 |
| `csb-field-error` | M | Einzelne Fehlermeldung für eigene Felder außerhalb der Wrapper, nutzt dieselbe Registry. | FW-UI-FRM-D03 |
| `csb-form-error-summary` | S | Zusammenfassung aller Fehler oben im Formular mit Sprunglinks (für lange Formulare, Barrierefreiheit). | Specs 7 |
| `csbAutofocus` | S | Setzt den Fokus nach dem Rendern (nicht auf Touch-Geräten, um die Tastatur nicht ungefragt zu öffnen). | – |

| ID | Prio | Anforderung | Bezug |
|----|------|-------------|-------|
| FW-UI-FRM-D30 | M | Ungespeicherte Änderungen: `csb-form` meldet `dirty` an `UnsavedChangesService` (FW-CORE-D60), sofern `trackUnsavedChanges` gesetzt ist. | M-6 |
| FW-UI-FRM-D31 | S | Allgemeine Validatoren im Paket: `dateRangeOrder`, `minDate`, `maxDate`, `integer`, `decimals(n)`, `notBlank`. | – |

## 8. Tests und Abnahme

- Harness je Komponente (`CsbTextFieldHarness`, `CsbSelectHarness` …) mit `getValue`, `setValue`, `getError`, `isRequired`, `isReadonly`.
- Tests: CVA-Verhalten (Reactive, Template-Driven, `model`), Fehleranzeige und Registry, Lesemodus, Locale-Wechsel bei Zahl und Datum, Touch-Größen im Smartphone-Viewport, Tastaturbedienung, axe-Prüfung.
