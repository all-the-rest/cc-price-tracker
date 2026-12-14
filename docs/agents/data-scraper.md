# CC Price Tracker — Datenquellen, Datenmodell, Scraper (Details)

Nur lesen, wenn du `scripts/scrape.mjs`, das Datenmodell (`data/latest.json`),
Peak-Preisdaten, Changelog-/Release-Logik oder die UI-Rechnung
(`src/weighted.ts`, `src/config/peakPricing.ts`) änderst. Die verbindlichen
Kurzregeln stehen in `AGENTS.md`.

## Datenquellen

| Quelle | Inhalt | Technik |
|---|---|---|
| `https://commandcode.ai/docs/resources/pricing-limits` | Model-Katalog `rows` (`rates`/`listRates`/`deal`/`availability`/`caps`/`contextWindow`/`deprecated`) + Billing-`models` (`planAllowanceUsd{goat,pro}`) | RSC-Flight-Payload (`self.__next_f.push([1,"…"])`, konkatenieren, `extractArray`) |
| dito | Plan-Tabellen (Preis/Credits/Requests, 5h-/Weekly-Limits) | server-gerendertes HTML (cheerio), Tabellen über Header-Zeile |
| `https://commandcode.ai/docs/plans/{go,goat,pro,max}` | API-Zugang je Plan | HTML-Text (Tags entfernt), Negativaussage `only plan without API access` oder `does not include Provider API access` |
| `https://models.dev/api.json` | Capabilities (`modalities`, `reasoning`, `tool_call`) | `@opencode-ai/models` Client, Live→Snapshot-Fallback |

## Datenmodell (`data/latest.json`)

```jsonc
{
  "fetchedAt": "…", "sourceUrl": "…/pricing-limits", "plansSourceUrl": "…/pricing-limits",
  "capabilitiesSourceUrl": "https://models.dev/api.json", "sourceLang": "en",
  "plans": [{ "id": "goat", "name": "GOAT", "priceMonthly": 10, "creditsMonthly": 100,
    "requestEstimate": 75000, "apiAccess": true, "apiAccessSourceUrl": "…/docs/plans/goat",
    "limits": { "h5": 20, "weekly": 50, "monthly": 100 }, "defaultAllowance": 20,
    "modelsIncluded": "…", "sourceUrl": "…" }],
  "models": [{ "id": "minimax-m3", "name": "MiniMax M3", "provider": "MiniMax",
    "category": "opensource", "tier": "Standard / Long context", "contextWindow": 1000000,
    "input": 0.3, "output": 1.2, "cachedRead": 0.06, "cachedWrite": null,
    "listInput": 0.6, "listOutput": 2.4, "listCachedRead": 0.12, "listCachedWrite": null,
    "deal": { "id": "minimax-m3-2x-usage", "discountPercent": 50, "free": false,
      "expires": null, "endsWhen": null, "revertNote": null },
    "deprecated": false,
    "availability": { "go": true, "goat": true, "pro": true, "provider": true, "max": true, "team": true },
    "allowances": { "goat": 47, "pro": 57 },
    "capabilities": { "input": ["text","image"], "output": ["text"], "reasoning": true, "toolCall": true },
    "pattern": { "input": 800, "cachedRead": 50000, "output": 162 }, "tip": "…" }],
  "freeModels": [{ "id": "…", "name": "…", "availableFrom": "…", "until": null, "capabilities": {…}, "note": "…" }],
  "peakRules": { "deepseekv41flash": { "timezone": "Asia/Shanghai",
    "effectiveFrom": "2026-08-16T16:00:00Z",
    "peak": { "days": [1,2,3,4,5], "windowsUtc": [[1,4],[6,10]] },
    "offPeak": { "days": [6,7], "allDay": true } } }
}
```

- **`peakRules`:** Schlüssel = `peakKey(name)` (Kleinschreibung, **alle**
  Nicht-Alphanumerika entfernt) — identisch in Scraper und UI. `timezone` =
  `Asia/Shanghai`; `peak.days`/`offPeak.days` sind ISO-Wochentage (1=Mo … 7=So),
  disjunkt mit Vereinigung `{1..7}`; `windowsUtc` = `[s,e]`, `0 ≤ s < e ≤ 24`,
  aufsteigend, nicht überlappend. `effectiveFrom` kommt aus `tod.effective`
  (bzw. englischer Prosa); davor gilt **kein** Peak (Vorlaufzeit). **Strikt
  quellenbindend, keine Feiertagsdaten:** der Scraper schreibt weder `holidays`
  noch `holidayCalendars` (die Quelle nennt keine Feiertage);
  `holidays`/`holidayCalendars` bleiben **optional** in Typ/zod, damit die
  Datenform nicht künstlich verengt wird. `parseHolidays` bleibt als Parser
  (Beleg, dass die Quelle geprüft wurde) und liefert im Live-Lauf `undefined`.
  Alle Invarianten sind in `validateSnapshot` (zod) erzwungen. Änderungen an
  Peak-Daten sind **stille Daten-Updates**: `data/latest.json` und
  `history.json` werden geschrieben, **kein** Changelog-Event, **kein** Release.
- **Peak-Auswertung (UI, `src/config/peakPricing.ts` — eine Quelle der Wahrheit):**
  `evaluatePeak(rule, calendars, now)`: (1) Feiertag in `rule.timezone` +
  `policy: "off-peak"` → Off-Peak (**inert** — die Quelle nennt keine Feiertage,
  keine Regel trägt `holidays`); (2) Wochentag (in `rule.timezone`) ∈ `peak.days`
  UND UTC-Stunde in `windowsUtc` → Peak; (3) sonst Off-Peak. `localDateKey`
  (Intl, `en-CA`) und `isoWeekday` sind SSR-sicher. Die Anzeige
  (Countdown/Tooltip, Share-Coverage, Wochentags-Label) wird aus den Daten
  generiert (`peakCoverageLabel`/`weekdayScopeLabel`), nie als Prosa gepflegt.
- **Effektivpreis-Berechnung (UI, `weighted.ts`):**
  `usage = model.allowances[plan] ?? plan.defaultAllowance ?? plan.creditsMonthly`;
  `full = list × plan.creditsMonthly/usage`, `paid = list × actualPaid(plan)/usage`
  (`actualPaid` inkl. Stripe-Gebühr).
  Go/Max haben keine Allowances → `usage = creditsMonthly` (full = 1×,
  paid = actualPaid/credits).
- **Plan-Wert (`weighted.ts` `planValue`):** speist Hero „Wert" und PlanComparison
  „Wert"; berechnet aus „credits included" ÷ tatsächlich gezahltem Preis
  (`actualPaid`, inkl. Stripe-Gebühr). Fallback: `creditsMonthly`.
- **Guthaben-Farben (`PriceTable.allowanceClass`):** dunkelrot unter `actualPaid`;
  danach nach Anteil am Credit-Claim: ≤ 25 % rot, < 100 % gelb, 100 % grün,
  > 100 % dunkelgrün. Claim = `creditsIncluded` aus `src/plan-baselines.json`,
  Fallback `creditsMonthly` (`null`/0 bleibt dunkelgrün).
- **Beworbenes Verhältnis (`weighted.ts` `advertisedValue`):** „credits included"
  ÷ „advertised price" (OHNE Stripe-Gebühr) — Kontrast zu `planValue` (Hero
  „Wert"-Stat + PlanComparison-Zeile „Beworben").
- `input/output/cachedRead/cachedWrite` = **Deal-Now**-Preise (was man zahlt);
  `list*` = Was-Preise (nur bei Deals, sonst null). `rates`/`listRates` aus
  `tiers[0]`; `listRates` kann String-Referenz sein → null.
- `deal.expires` ist `YYYY-MM-DD` (normalisiert), `endsWhen` freier Text
  (z. B. „while capacity lasts").
- `availability`: gemappt aus `individual-go/goat/pro/provider/max/ultra/teams-pro`
  (+`all`); `max` deckt Max 10×/20× ab. Team Pro ist ein echter Eintrag in
  `plans[]` (`id: "team-pro"`), aus Team-Pläne- und Usage-Limits-Tabellen;
  `availability.team` bleibt ausschließlich Entitlement für Modellzugang.
- `allowances` nur GOAT/Pro (aus `planAllowanceUsd`); andere Pläne null.
- `pattern` = globales dokumentiertes Standard-Anfragemuster, wie vom Scraper
  emittiert: 800 Input / 50.000 Cached / 162 Output pro Anfrage für alle Modelle.
- Capabilities-Fallback: wenn models.dev keinen Treffer hat, aus CC-`caps`
  (`text`/`vision`/`reasoning`) bauen, `toolCall: false`.
- Free-Models: `deal.free === true` oder ein vorhandenes `tiers[0].rates`-Objekt
  hat Input, Output und Cache-Read jeweils 0 (fehlende Rate-Felder zählen als 0;
  `cacheWrite` wird ignoriert),
  UND mindestens ein Availability-Key ist true. `availableFrom` bleibt über
  Läufe erhalten.
- `data/history.json` = `{ "snapshots": [ … ] }`; `CHANGELOG.json` minified
  (`JSON.stringify`, eine Zeile).

## Scraper-Regeln (`scripts/scrape.mjs`)

- **RSC-Payload:** alle `self.__next_f.push([1,"…"])`-Chunks `JSON.parse`-en und
  konkatenieren; `"rows":[…]` und `"models":[…]` per Klammer-Tiefenscan
  (`extractArray`) extrahieren. Unbekannte/changed Struktur →
  `process.exit(1)`.
- **Plan-Tabellen** über Header-Zeile identifizieren („Price/mo" + „Credits/mo";
  „5-hour limit" + „Weekly limit") — nicht nth-child. `~75K requests` → 75000.
  Angebote ohne inkludierte Nutzung wie `Pay as you go` landen in `otherPlans`
  als `{name, sourceUrl}` und werden nicht als Eintrag in `plans[]` geführt.
- **Baseline-Validierung:** `validatePlanBaselines` prüft je Plan, dass eine
  Baseline existiert (persistierte Config `src/plan-baselines.json` oder aus
  gescrapten Preisen ableitbar). Neuer Plan (nicht in Config) mit nicht
  scrapbarer Baseline (Credits oder Preis fehlen) → `process.exit(1)`.
- **API-Zugang:** Bei Plan-Seiten ergibt die bereinigte Negativaussage (`only
  plan without API access`, aktuell `Go does not include Provider API access`,
  auch mit typografischem Apostroph) `apiAccess: false` für Go; sonst true. Da
  „Provider API" im HTML ein Link ist, wird der Text nach Entfernen der Tags
  abgeglichen. `provider` und `team-pro` werden direkt mit `apiAccess: true`
  und `PRICING_URL` gesetzt, nicht aus einer Plan-Seite gelesen. HTTP-Fehler bei
  abgerufenen Seiten → rot.
- **Deals/Preise:** `rates` = Now, `listRates` = Was. `price_changed` bei
  Now-Änderung; Deal-/`listRates`-Änderungen ohne Now-Änderung erzeugen kein
  separates Event (kein `deal_changed`-Typ). Float-Toleranz 1e-9. `expires` auf
  `YYYY-MM-DD` normalisieren.
- **Allowances:** `allowance_changed` ist ein Event pro Modell mit
  `plans: [{ plan, from, to }]`; es enthält nur Änderungen von numerischem Wert
  zu numerischem Wert. Ändern sich GOAT und Pro zugleich, bleiben beide
  Planänderungen in diesem einen Event. `planAllowanceUsd` ist maßgeblich.
- **Capabilities-Erstbefüllung:** `capabilities_changed` wird unterdrückt,
  solange das Modell erst innerhalb der letzten **72h** hinzugefügt wurde
  (`firstSeen` aus `data/history.json`).
- **Deprecated/unverfügbar:** Modelle ohne availability-Key auf mindestens einem
  Plan → `model_removed` (wenn vorher da), sonst aus dem Snapshot ausgeschlossen.
- **Free-Models:** `availableFrom` aus vorherigem Lauf übernehmen; Modell nicht
  mehr free → `free_removed` (until = heute).
- **Plan-Events:** `plan_added`/`plan_removed` (mit
  `{ priceMonthly, creditsMonthly, requestEstimate, apiAccess }`),
  `plan_pricing_changed` (Preis/Credits/Requests), `api_access_changed`
  (boolean).
- **zod-Validierung:** `validateSnapshot` (jedes Modell MUSS `pattern` haben),
  `validateChangelog` (keine leeren Einträge). Ungültig → `process.exit(1)`.
- **Peak-Regeln scrapen:** `buildPeakRule` zieht `windowsUtc` (`parsePeakWindows`)
  + Wochentags-Scope (`parsePeakDays`: `Mon–Fri`/`Monday to Friday`/`weekdays`,
  de `Mo–Fr`/`montags bis freitags`/`werktags`) aus `tod.windows`; **fehlender
  Wochentags-Scope → `ScrapeError`** (lieber CI rot als geraten). Komplement wird
  zu `offPeak.days`. `effectiveFrom` aus `tod.effective` (Fallback englische
  Prosa). Keine Feiertage (`parseHolidays` bleibt als Parser, liefert live
  `undefined`).
- **Erstlauf:** ohne `data/latest.json` Daten + History schreiben und
  `text`-Event „Initial version" anlegen.
- `CHANGELOG.json` minified; `mergeChanges`-Dedupe-Key
  `${type}:${model ?? ""}:${plan ?? ""}`. **Changelog-Bremse (max. 1
  Eintrag/Stunde):** ist der neueste nicht-leere Eintrag anhand seines
  Run-Zeitstempels (`parseRunTime`, git-tag-sicheres `YYYY-MM-DDTHH-MM-SSZ`)
  weniger als 60 Minuten älter als der aktuelle Lauf, werden die Changes dort
  hinein gemerged (neueste Version pro Dedupe-Key gewinnt, `id` des ersten Laufs
  bleibt); bei fehlendem/unparsebarem Zeitstempel oder Alter ≥ 60 Minuten gibt
  es einen neuen Eintrag. Gleiche Run-ID bleibt idempotent, leere Einträge
  werden entfernt.
