# AGENTS.md

> **Nur Regeln, keine Entscheidungen:** Diese Datei enthält ausschließlich Regeln — Anweisungen, die
> für jede Arbeit in diesem Repo gelten. Dauerhafte Entscheidungen, Begründungen, Messwerte und
> Historie gehören nicht hierher, sondern in `docs/`/`features/` bzw. die Projekt-Doku; offene Punkte
> nach `AGENTS.todo.md`; Erledigtes in die Git-Historie.

## Projektüberblick

Preis-Tracking für Command Code (commandcode.ai): ein täglicher Scrape speist eine statische
SolidJS-Seite mit Plan-Tabs, Plan-Vergleich, Deals, Free-Models und Changelog.

- Repo (remote): `all-the-rest/cc-price-tracker`; Custom Domain `cc-pricing.all-the.rest` (CNAME)
- Upstream: `all-the-rest/ocgo-price-tracker` — eigenständiges Projekt, Fixes werden **manuell** übernommen

## Stack

- SolidJS 1.9 + Vite 8 (`vite-plugin-solid`), TypeScript 7 (`tsc --noEmit`)
- Tailwind CSS 4 + daisyUI 5 — lokal gebündelt, keine externen Fonts/Libs via URL
- Scraper: Node ≥22, `scripts/scrape.mjs` mit cheerio + `@opencode-ai/models` (nur devDependencies)
- Paketmanager: pnpm — die `packageManager`-Version in `package.json` ist maßgeblich
- Deployment: GitHub Pages (`upload-pages-artifact` + `deploy-pages`), CNAME im `public/`

## Befehle

```bash
pnpm install          # Lockfile versioniert (lockfileVersion 9)
pnpm scrape           # holt Daten → data/latest.json, data/history.json, CHANGELOG.json, src/data/changelog.json
pnpm test             # node --test tests/**/*.test.mjs (Scraper + SSR-Sortierung + SEO-/Prerender-Vertrag; SEO-Test skippt ohne dist/)
pnpm dev              # Dev-Server
pnpm build            # Typecheck + Prerender (scripts/prerender.mjs) → dist/ (HTML je Route×Sprache, robots.txt, sitemap.xml, dist/data/latest.json)
pnpm smoke            # Smoke-Test auf dist/: Artefakte + Assets + Preview-HTTP (/ , /de/ , /allowances/ , /de/allowances/ , robots.txt, sitemap.xml, /data/latest.json) — ohne Browser
pnpm test:hydration   # Playwright gegen dist/ (vite preview): Hydration, Interaktivität, Sprachwechsel (baut zuerst)
pnpm test:screenshots # Playwright-Screenshots (playwright.screenshots.config.ts)
pnpm test:contrast    # Playwright-Kontrast-Matrix (playwright.contrast.config.ts)
pnpm preview          # dist/ lokal serven
pnpm typecheck        # nur tsc --noEmit
```

> **Changelog-Git-History:** `CHANGELOG.json` wird bei Änderungen vom CI committet und gepusht
> (`git add CHANGELOG.json data src/data`). Lauf ohne Änderungen erzeugt keinen Commit.

## Referenzen (on demand lesen)

| Aufgabe | Zuerst lesen |
|---|---|
| Datenquellen-Tabelle, `data/latest.json`-Beispiel/Feldregeln, Scraper-Details, Changelog-Bremse | `docs/agents/data-scraper.md` |
| UI-Seiten im Detail, Prerender/Hydration, Head-SEO, Test-Inventar | `docs/agents/ui-seo.md` |

## Datenmodell & Rechnung (Kurzregeln)

- **`peakRules`:** Schlüssel `peakKey(name)` (lowercase, alle Nicht-Alphanumerika entfernt; identisch Scraper/UI); `Asia/Shanghai`; ISO-Tage 1=Mo…7=So disjunkt = `{1..7}`; `windowsUtc` aufsteigend/nicht überlappend; vor `effectiveFrom` kein Peak. **Strikt quellenbindend — keine Feiertagsdaten:** Scraper schreibt weder `holidays` noch `holidayCalendars` (Typ/zod bleiben optional; `parseHolidays` bleibt Parser-Beleg, live `undefined`). Peak-Änderungen = **stille Daten-Updates** (Daten+History schreiben, kein Changelog-Event, kein Release).
- **Peak-Auswertung** nur in `src/config/peakPricing.ts` (`evaluatePeak`): Feiertag+`off-peak` → Off-Peak (**inert**, Quelle nennt keine Feiertage); Tag ∈ `peak.days` (Zone der Regel) + UTC-Stunde ∈ Fenster → Peak; sonst Off-Peak. Anzeige aus Daten generieren (`peakCoverageLabel`/`weekdayScopeLabel`), nie Prosa pflegen.
- **Effektivpreise (`weighted.ts`):** `usage = allowances[plan] ?? defaultAllowance ?? creditsMonthly`; `full = list × creditsMonthly/usage`, `paid = list × actualPaid(plan)/usage` (Go/Max ohne Allowances → `usage = creditsMonthly`; `actualPaid` enthält die Stripe-Gebühr). `planValue` (Hero/PlanComparison „Wert") = Credits ÷ `actualPaid` (Fallback `creditsMonthly`); `advertisedValue` („Beworben") = Credits ÷ Preis **ohne** Gebühr.
- **Guthaben-Farben (`allowanceClass`):** dunkelrot unter `actualPaid`; sonst ≤25% rot, <100% gelb, 100% grün, >100% dunkelgrün (Claim aus `src/plan-baselines.json`, Fallback `creditsMonthly`; null/0 = dunkelgrün).

- Feldregeln (Details + JSON-Beispiel: Referenz): `input/output/cachedRead/cachedWrite` = Deal-Now, `list*` = Was-Preise (nur bei Deals, sonst null; `rates`/`listRates` aus `tiers[0]`, String-Referenz → null). `deal.expires` normalisiert `YYYY-MM-DD`, `endsWhen` Freitext.
- `availability` aus `individual-go/goat/pro/provider/max/ultra/teams-pro` (+`all`); `max` deckt Max 10×/20× ab. Team Pro = echter `plans[]`-Eintrag (`team-pro`); `availability.team` nur Modellzugang. `allowances` nur GOAT/Pro (`planAllowanceUsd`), andere null. `pattern` global 800/50.000/162 für alle Modelle.
- Capabilities ohne models.dev-Treffer aus CC-`caps` bauen (`toolCall: false`). Free-Models: `deal.free === true` oder vorhandenes `tiers[0].rates` mit Input/Output/Cache-Read jeweils 0 (fehlende Rate-Felder zählen als 0), plus mindestens eine verfügbare Plan-Entitlement; `cacheWrite` zählt nicht. `availableFrom` über Läufe erhalten. `history.json = {snapshots:[…]}`; `CHANGELOG.json` minified (eine Zeile).

## Scraper-Regeln (Kurzregeln, Details in `docs/agents/data-scraper.md`)

- **RSC-Payload:** alle `__next_f`-Chunks parsen + konkatenieren, `rows`/`models` per `extractArray` (Klammer-Tiefenscan); unbekannte Struktur → `process.exit(1)`. Plan-Tabellen über Header-Zeile finden (nicht nth-child); `~75K` → 75000. Angebote ohne inkludierte Nutzung wie `Pay as you go` kommen in `otherPlans` als `{name, sourceUrl}`, nicht in `plans[]`.
- **Baseline/API:** `validatePlanBaselines` verlangt je Plan eine Baseline (`src/plan-baselines.json` oder ableitbar), sonst Exit 1. API-Zugang wird für Plan-Seiten aus der Negativaussage auf bereinigtem Text ermittelt (Go aktuell `false`, sonst true); `provider` und `team-pro` werden direkt als `true` mit `PRICING_URL` gesetzt, nicht aus einer Plan-Seite gelesen. HTTP-Fehler bei abgerufenen Seiten → rot.
- **Events:** `price_changed` nur bei Now-Änderung (Toleranz 1e-9; kein `deal_changed`), `allowance_changed` einmal pro Modell mit `plans:[{plan,from,to}]` nur für numerisch-zu-numerisch geänderte goat/pro-Werte, `planAllowanceUsd` maßgeblich; `capabilities_changed` unterdrückt in den ersten **72h** nach Hinzufügen, `model_removed`/`free_removed` (`availableFrom` übernehmen, until = heute), Plan-Events `plan_added`/`plan_removed`/`plan_pricing_changed`/`api_access_changed` mit Payload wie in der Referenz. Erstlauf ohne `latest.json`: `text` „Initial version".
- **zod/Peak:** `validateSnapshot` (jedes Modell **muss** `pattern` haben) + `validateChangelog` (keine leeren Einträge); ungültig → Exit 1. `buildPeakRule`: **fehlender Wochentag-Scope → `ScrapeError`** (CI rot statt raten, Scope-Aliase de/en in der Referenz), Komplement → `offPeak.days`, keine Feiertage scrapen.
- **Changelog minified, Bremse max. 1 Eintrag/Stunde:** neuester Eintrag <60 Min alt (`parseRunTime`, `YYYY-MM-DDTHH-MM-SSZ`) → Changes dort mergen (Dedupe `${type}:${model}:${plan}`, neueste Version gewinnt, erste `id` bleibt); sonst neuer Eintrag. Gleiche Run-ID idempotent, leere Einträge entfernen.

## UI-Regeln (daisyUI 5 / Tailwind 4)

- Nur daisyUI-/Tailwind-Klassen; Semantic-Colors (`base-*`, `primary`, `badge-*`), kein `dark:`.
- Kein `tailwind.config.js` — Tailwind 4: `@import "tailwindcss";` + `@plugin "daisyui";` in `src/index.css`.
- Sprache: localStorage `lang`, sonst Browser-Locale; Default `en` (Quelle ist englisch), Theme via `theme-controller`.
- **Query-Params:** `plan=go|goat|pro|max10|max20|team-pro` (Default `goat`), `allowancePlan` (Sortierkontext der Nutzung-je-Modell-Seite), `basis=list|full|paid`, `sort=…`,
  `fsort=…` (Free), `lang`, `cap`/`fcap` — URL > localStorage, `history.replaceState`.
- **PlanTabs:** Go | GOAT | Pro | Max 10× | Max 20× | Team Pro; Tab = inkludierte Modelle mit Allowance (`usage`), Deals-Spalte
  (Was/Now), Context-Window, Capability-Badges (Text/Vision/Reasoning/Tool-Call), Drag-Scroll.
- **PlanComparison:** alle Pläne nebeneinander — Preis, Credits, ~Requests, 5h/Weekly/Monthly, API-Zugang (mit Link auf
  `apiAccessSourceUrl`), Modell-Scope, aktive Deals.
- **Nutzung je Modell** (`/allowances/`, `/de/allowances/`): nur gelistete bezahlte Pläne vergleichen (Provider/Pay-as-you-go ausgeschlossen). GOAT/Pro: Modell-Allowances bzw. Plan-Default auf gemeinsamen Monats-Pool; Go/Max/Team Pro: Schätzung „ganzes Monatsguthaben auf ein Modell" (kein Modell-Limit). Team-Pro-Planwert aus der Quelle, Modellzugang aus `availability.team`. Sortierkontext = wiederverwendete `PlanTabs`, teilbar via `allowancePlan`; ungültige/unbezahlte IDs ignorieren. Balkenlänge relativ zum höchsten Request-Wert des Modells; Farben/Badges = Allowance-Skala.
- **ZDR-Info-Karte:** „Command Code trainiert nicht auf deinem Code", `CMD_ZDR=1`.
- **Heading-Anker (`src/anchors.ts`):** alle `id`-Attribute/URL-Hashes (`#prices`, `#comparison`,
  Plan-Tabs `#plan-*`, Changelog-Einträge) kommen aus der zentralen,
  en-basierten Anker-Quelle — identische `id` in EN und DE, stabil über Sprachwechsel. Abschnitts-Slugs
  (`SECTION_ANCHORS`) werden nie umbenannt (Deep-Links, JSON-LD, Tests); neue Abschnitte bekommen ihren
  Slug aus dem englischen Heading (`slugifyEn`). Keine doppelten IDs (SEO-Test prüft EN≡DE + Eindeutigkeit).
- **Free-Models-Tabelle** mit „Verfügbar seit/bis". **Changelog** rendert plan-aware Events mit Richtungs-Badges; jeder
  Run-Eintrag zeigt die Uhrzeit (MEZ/MESZ, aus `entry.id`) und ist per `#<entry.id>` direkt verlinkbar (Altschema-Links
  `#<date>` bleiben gültig).
- Quellen-Links (pricing-limits, models.dev), RSS (`releases.atom`) und Watch-Hinweis im Footer.

## CI/CD (`.github/workflows/price-tracker.yml`)

- Trigger (`price-tracker.yml`): `workflow_dispatch` (extern per Server-Cron via `scripts/install-cron.sh`: Mo–Fr alle 2h 06:00–20:00 MEZ/MESZ, Sa/So 06:00+14:00, plus 0–600s Zufallsdelay in `dispatch-cron.sh`) + Safety-Net-Cron (`schedule: "28 20 * * *"` = 20:28 UTC), `push` auf `main`, `pull_request` auf `main` (CI-Validierung: testet/scrapt/baut/smokt, committet/deployt/release-t **nicht** — per `if`-Guards gesperrt).
- Pipeline: install (`--frozen-lockfile`) → `pnpm test` (**nur** `push`/`pull_request`) → `pnpm scrape` → `pnpm build` → `pnpm smoke` (bricht rot ab, bevor kaputte Bundles auf Pages landen) → Commit (CHANGELOG.json + data + src/data, `github-actions[bot]`, nur bei Änderungen, nie auf PR) → Release (`node scripts/ensure-release.mjs --all`, Tag = Eintrags-id, RSS via `releases.atom`) → Sync-Check (`node scripts/check-release-sync.mjs`, rot bei Divergenz) → `upload-pages-artifact` (dist) + `upload-artifact` → `deploy-pages`.
- `scripts/release-notes.mjs` rendert plan-aware, rein englische Notizen — exakt der Changelog-Eintrag inkl. Usage-Limit
  (Allowances) je Modell-Pricing, Plan-Labels und Tagen bei entfernten Modellen (Tests: `tests/release-notes.test.mjs`).
  Fehlgeschlagenes `pnpm scrape` bricht ab.
- Nach einem Daten-Commit (`changed=true`) wartet der Deploy-Job, bis Pages die neuen Daten serviert (Timeout → Dispatch-Abbruch/rot), und benachrichtigt dann `all-the-rest/ai-10-usd` per `repository_dispatch` (`event_type=source-updated`). Secret: `AI10USD_DISPATCH_TOKEN` (PAT mit `repo`-Scope bzw. fine-grained Contents read/write auf `ai-10-usd`). Fehlt das Secret → Step übersprungen (grün); vorhanden → HTTP-Status prüfen, ≠ 2xx → **rot**. Daneben: `agent-gates.yml` (push/PR) und `automerge.yml` (`pull_request_target`, nur `dependabot[bot]`).
- **Lokale Daten-Commits (Push statt CI-Commit):** Wird eine Datenänderung lokal committet und per Push auf `main` gebracht — statt vom CI-Job (der `changed=true` erzeugt und committet) —, feuert der automatische Dispatch **nicht**: Der Scrape im CI findet dann keine Diffs (`changed=false`), der Notify-Step wird übersprungen. Das Vergleichs-Projekt dann manuell triggern:
  ```bash
  gh api -X POST repos/all-the-rest/ai-10-usd/dispatches --input - <<'EOF'
  {"event_type":"source-updated","client_payload":{"source":"all-the-rest/cc-price-tracker","sha":"<SHA>"}}
  EOF
  ```
  `<SHA>` = committeter Datenstand (z. B. `git rev-parse HEAD`). Verifikation: `gh run list -R all-the-rest/ai-10-usd` → neuer `repository_dispatch`-Lauf (`source-updated`) wird grün.

## SEO / Prerender & Sprachen (Kurzregeln, Details in `docs/agents/ui-seo.md`)

- **Pre-Rendering:** `pnpm build` = `tsc --noEmit && node scripts/prerender.mjs` (Client, dann SSR-Bundle `.ssr-build/`/`src/ssr-entry.tsx`, ersetzt leeren `#root`); Crawler ohne JS sehen Preise/Ranking/Übersicht. `generateHydrationScript()` (`window._$HY`) pro HTML in den `<head>`; Erstrender identisch (hell, keine Query-Params), Gespeichertes/`?lang=` erst **nach** der Hydration.
- **Subrouten:** en Default `/`, de `/de/` (`src/routes.ts`/`src/router.tsx`); je Route×Sprache eine Datei (Home, `/allowances/`, Legal `impressum`/`datenschutz` = `noindex,follow`); `base: "/"`; Pfad ist Wahrheit, `?lang=` Legacy-Alias → nach Hydration per `replaceState` kanonisieren; Sprachwechsel übernimmt Query (außer `lang`) + Hash.
- **Build-Stempel:** einmalig `process.env.BUILD_STAMP` in `prerender.mjs` → `stamp-build-time`-Transform + `dist/data/latest.json` (SSR stempelt dasselbe JSON; Footer „Stand" hydration-stabil).
- **Head-SEO** (in `prerender.mjs`, Logik `src/seo.ts` via SSR-Entry): Title/Description/Canonical/`og:locale`, hreflang en/de/x-default, RSS `releases.atom`, JSON-LD (`WebSite`+`ItemList`); `robots.txt` (Sitemap-Link) + `sitemap.xml` (indexierbare Routen, Legal nur `noindex`). SSR-sichtbar: `ModelRanking` + `AllModels`, Tabellen mit `<caption>`/`<th scope>`.
- **Tests:** `tests/seo.test.mjs` (skip ohne `dist/`); `smoke.mjs` prüft `/`, `/de/`, `/allowances/`×2, `robots.txt`, `sitemap.xml`, `<h1>`, JSON-LD, Modellname per HTTP — Post-Build-Absicherung, da `pnpm test` in CI vor dem Build läuft.

## Tests

- `pnpm test` = `tests/scrape.test.mjs` (Parser/Deals/Allowances/deprecated/Free/Pläne/API-Access + Peak-Regel-Parsing/zod-Invarianten gegen Fixtures)
  + `tests/peak.test.mjs` (Auswertungslogik `evaluatePeak`: Werktag im/außerhalb Fenster, Wochenende,
  Feiertag nur als inerte optionale Verzweigung, vor `effectiveFrom`, Zonenrand; `peakKey`; generierte
  Wochentags-Labels; `parseHolidays`)
  + `tests/sorting.test.mjs` (echte `PriceTable`-Komponente per SolidJS-SSR, `tests/.ssr/` gitignored)
  + `tests/allowance.test.mjs`, `tests/og.test.mjs`, `tests/seo.test.mjs`, `tests/release-notes.test.mjs`, `tests/release-api.test.mjs`.
- Fixtures in `tests/fixtures/` sind fixiert — Tests müssen deterministisch gegen sie laufen.
- **Screenshot-Tests sind permanent:** neue UI-Features (insb. Share-Cards) bekommen Playwright-Tests in
  `tests/screenshots/` (Suite `playwright.screenshots.config.ts`, `pnpm test:screenshots`) — alle Size-Varianten
  + Mobile + beide Sprachen (de/en). Keine Einmal-Screenshots: die Tests bleiben im Repo und müssen bei jeder
  Umsetzung grün laufen.

## Verifikation

Der Build-/Verify-Flow steht im Skill `build-verify` (`~/dev/agents-skills/.agents/skills/build-verify/SKILL.md`;
Kernregel `~/dev/agents-skills/.agents/rules/build-verify.md`) — pullen, delegieren, unabhängiger
Verify-Lauf, Commit je Runde, Push + CI beobachten. Hier steht nur, **was** in diesem Repo geprüft wird:

- `pnpm scrape` (exit 0, korrekte Daten), `pnpm test` grün, `pnpm build` grün
- `dist/` enthält `data/latest.json` + `CNAME`, Workflow-YAML valide
- `pnpm preview` liefert 200 und `/data/latest.json` antwortet
- Aktuelle Tool-Versionen (`pnpm outdated`), Node ≥22, pnpm aus `packageManager`

## Schwester-Projekte (Git-Remotes)

| Remote | Repo |
|---|---|
| `origin` | `all-the-rest/cc-price-tracker` (dieses Repo) |
| `ai-10-usd` | `all-the-rest/ai-10-usd` (Vergleichs-Projekt, wird per `repository_dispatch` benachrichtigt) |
| `provider-plans` | `all-the-rest/provider-plans` |
| `ocgo-price-tracker` | `all-the-rest/ocgo-price-tracker` (Spiegel von `upstream`, historische Basis — `upstream` bleibt unverändert) |

```bash
git remote add ai-10-usd https://github.com/all-the-rest/ai-10-usd.git
git remote add provider-plans https://github.com/all-the-rest/provider-plans.git
git remote add ocgo-price-tracker https://github.com/all-the-rest/ocgo-price-tracker.git
```

Vergleichsbeispiele (read-only, erst `git fetch --all`):

```bash
git log --oneline origin/main..ocgo-price-tracker/main --no-decorate | head
git log --oneline origin/main..ai-10-usd/main --no-decorate | head
```

## Delegation & Parallelisierung (Subagenten)

Der Flow steht im Skill `build-verify` (Pfade siehe Verifikation): Orchestrator delegiert,
Implementierung und Verifikation laufen in **getrennten** Subagenten, ein Commit pro Task,
Verifikationsläufe **sequenziell**. Rollen: `explore` (Recherche), `general` (Implementierung). Screenshots analysiert der Agent selbst — das konfigurierte Modell ist vision-fähig, ein Vision-Subagent existiert nicht.

## Gates

Regeln dieser Ebene. Was nur ein Verzeichnis betrifft, gehört in die
`AGENTS.md` **dieses** Verzeichnisses — sie wird geladen, wenn eine Datei
daraus gelesen wird.

Ein Plan in `docs/plans/` beginnt mit `**Status:** Plan | In Arbeit | Done |
Empfehlung, nicht implementiert`.

Die kanonischen Agent-Regeln laufen über `ratchet` (Preset `agent-rules`):
`ratchet check` vor jedem Commit und in der CI.
