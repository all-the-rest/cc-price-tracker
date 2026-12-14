# CC Price Tracker — UI, SEO, Prerender (Details)

Nur lesen, wenn du UI-Seiten/Komponenten, Prerender/Hydration, Sprach-Routing oder
Head-SEO änderst. Die verbindlichen Kurzregeln stehen in `AGENTS.md`.

## UI-Regeln (daisyUI 5 / Tailwind 4)

- Nur daisyUI-/Tailwind-Klassen; Semantic-Colors (`base-*`, `primary`, `badge-*`),
  kein `dark:`.
- Kein `tailwind.config.js` — Tailwind 4: `@import "tailwindcss";` +
  `@plugin "daisyui";` in `src/index.css`.
- Sprache: localStorage `lang`, sonst Browser-Locale; Default `en` (Quelle ist
  englisch), Theme via `theme-controller`.
- **Query-Params:** `plan=go|goat|pro|max10|max20|team-pro` (Default `goat`),
  `allowancePlan` (Sortierkontext der Nutzung-je-Modell-Seite),
  `basis=list|full|paid`, `sort=…`, `fsort=…` (Free), `lang`, `cap`/`fcap` —
  URL > localStorage, `history.replaceState`.
- **PlanTabs:** Go | GOAT | Pro | Max 10× | Max 20× | Team Pro; Tab = inkludierte
  Modelle mit Allowance (`usage`), Deals-Spalte (Was/Now), Context-Window,
  Capability-Badges (Text/Vision/Reasoning/Tool-Call), Drag-Scroll.
- **PlanComparison:** alle Pläne nebeneinander — Preis, Credits, ~Requests,
  5h/Weekly/Monthly, API-Zugang (mit Link auf `apiAccessSourceUrl`), Modell-Scope,
  aktive Deals.
- **Nutzung je Modell** (`/allowances/`, `/de/allowances/`): nur die gelisteten
  bezahlten Pläne werden verglichen; Provider/Pay-as-you-go ist ausgeschlossen.
  GOAT/Pro zeigen Modell-Allowances (bzw. Plan-Default); sämtliche Werte greifen
  auf einen gemeinsamen Monats-Pool zu. Go/Max/Team Pro zeigen Schätzungen unter
  der Annahme, das ganze Monatsguthaben auf ein Modell zu verwenden — kein
  Modell-Limit. Team Pro Planwert stammt aus der Quelle; Team-Modellzugang bleibt
  aus `availability.team`. Sortierkontext ist die wiederverwendete
  `PlanTabs`-Komponente, Auswahl teilbar via `allowancePlan`;
  ungültige/unbezahlte IDs werden ignoriert. Balkenlänge ist relativ zum höchsten
  Request-Wert des Modells; Balkenfarben und Badges teilen die Allowance-Werteskala.
- **ZDR-Info-Karte:** „Command Code trainiert nicht auf deinem Code", `CMD_ZDR=1`.
- **Heading-Anker (`src/anchors.ts`):** alle `id`-Attribute/URL-Hashes (`#prices`,
  `#comparison`, Plan-Tabs `#plan-*`, Changelog-Einträge) kommen aus der zentralen,
  en-basierten Anker-Quelle — identische `id` in EN und DE, stabil über
  Sprachwechsel. Abschnitts-Slugs (`SECTION_ANCHORS`) werden nie umbenannt
  (Deep-Links, JSON-LD, Tests); neue Abschnitte bekommen ihren Slug aus dem
  englischen Heading (`slugifyEn`). Keine doppelten IDs (SEO-Test prüft EN≡DE +
  Eindeutigkeit).
- **Free-Models-Tabelle** mit „Verfügbar seit/bis". **Changelog** rendert
  plan-aware Events mit Richtungs-Badges; jeder Run-Eintrag zeigt die Uhrzeit
  (MEZ/MESZ, aus `entry.id`) und ist per `#<entry.id>` direkt verlinkbar
  (Altschema-Links `#<date>` bleiben gültig).
- Quellen-Links (pricing-limits, models.dev), RSS (`releases.atom`) und
  Watch-Hinweis im Footer.

## SEO / Prerender & Sprachen

- **Statisches Pre-Rendering:** `pnpm build` = `tsc --noEmit && node
  scripts/prerender.mjs`. Das Skript baut zuerst den Client (Repo-Config), dann die
  App als SSR-Bundle (`.ssr-build/`, gitignored, `src/ssr-entry.tsx`, Solid
  `renderToString`) und ersetzt den leeren `<div id="root"></div>` in
  `dist/index.html` durch das vorgerenderte Markup. Crawler/AI-Bots ohne JS sehen
  damit Preise, Ranking und Modell-Übersicht.
- **Hydration:** `src/index.tsx` ruft `hydrate()` (Fallback `render`, z. B. im
  Dev-Server). Der `generateHydrationScript()` (Solid, `window._$HY`) wird pro
  HTML-Datei in den `<head>` injiziert. Server- und Client-Erstrender nutzen
  identische Defaults (helles Theme, keine Query-Parameter); gespeicherte
  Sprache/Theme, `?lang=…` und Query-Parameter wendet der Client erst nach der
  Hydration an (kein Hydration-Mismatch durch Sprache/Theme/Zeitstempel).
- **Sprach-Subrouten:** Englisch ist Default unter `/`, Deutsch als echte Subroute
  unter `/de/` (`src/routes.ts`, `src/router.tsx`). Je Route × Sprache eine eigene
  vorgerenderte Datei (`dist/index.html`, `dist/de/index.html`,
  `dist/allowances/index.html`, `dist/de/allowances/index.html`,
  `dist/impressum/index.html`, `dist/de/impressum/index.html`,
  `dist/datenschutz/index.html`, `dist/de/datenschutz/index.html`); `<html lang>`
  und Canonical je Datei. `base: "/"`, damit die Assets auch unter `/de/…` und den
  Rechtsseiten laden. Der Pfad ist die Quelle der Wahrheit; `?lang=de|en` bleibt
  als Legacy-Alias erhalten und wird nach der Hydration per `replaceState` auf die
  kanonische Pfadform gebracht. Der Sprachumschalter lädt dieselbe Route in der
  Zielsprache und übernimmt Query-Parameter (außer `lang`) und Hash. Rechtsseiten
  sind `noindex,follow`.
- **Build-Stempel:** `scripts/prerender.mjs` setzt einmalig
  `process.env.BUILD_STAMP`; `vite.config.ts` nutzt ihn für den
  `stamp-build-time`-Transform und `dist/data/latest.json`, der SSR-Build stempelt
  dasselbe JSON — Client und SSR zeigen denselben Footer-„Stand"
  (hydration-stabil).
- **Head-SEO (build-generiert in `scripts/prerender.mjs`):**
  Title/Description/Canonical/`og:locale` je Sprache, hreflang
  (`en`/`de`/`x-default`), RSS-Autodiscovery (`releases.atom`) und JSON-LD
  (`WebSite` + `ItemList` aller Modelle). Zusätzlich `dist/robots.txt` (mit
  Sitemap-Link) und `dist/sitemap.xml` (indexierbare Routen beider Sprachen,
  Rechtsseiten nur `noindex`). Die SEO-Logik liegt in `src/seo.ts` und wird über
  den SSR-Entry (gleiche Daten/Sprache wie der Body) aufgerufen.
- **Inhaltsabschnitte (SSR-sichtbar):** `ModelRanking` (Top-Modelle nach
  `requestsPerMonth` bei vollem Guthaben) und `AllModels` (alle Modelle mit
  Anbieter/Fähigkeiten/Kontext). Tabellen mit `<caption>` und `<th scope>`.
- **Tests:** `tests/seo.test.mjs` prüft `dist/` (h1, gefüllter `#root`, parsebares
  JSON-LD, alle Modellnamen, robots/sitemap, Sprachdateien) und **überspringt**
  ohne `dist/`. `scripts/smoke.mjs` prüft zusätzlich `/`, `/de/`, `robots.txt`,
  `sitemap.xml`, `<h1>`, JSON-LD und vorgerendertes Markup (Modellname) per HTTP
  sowie `/allowances/` + `/de/allowances/`. Da `pnpm test` in CI vor dem Build
  läuft (auf `push`/`pull_request`), übernimmt der Smoke-Test die
  Post-Build-Absicherung.

## Test-Inventar

- `pnpm test` = `tests/scrape.test.mjs` (Parser/Deals/Allowances/deprecated/Free/
  Pläne/API-Access + Peak-Regel-Parsing/zod-Invarianten gegen Fixtures)
  + `tests/peak.test.mjs` (Auswertungslogik `evaluatePeak`: Werktag im/außerhalb
  Fenster, Wochenende, Feiertag nur als inerte optionale Verzweigung, vor
  `effectiveFrom`, Zonenrand; `peakKey`; generierte Wochentags-Labels;
  `parseHolidays`)
  + `tests/sorting.test.mjs` (echte `PriceTable`-Komponente per SolidJS-SSR,
  `tests/.ssr/` gitignored)
  + `tests/allowance.test.mjs`, `tests/og.test.mjs`, `tests/seo.test.mjs`,
  `tests/release-notes.test.mjs`, `tests/release-api.test.mjs` (Release-Rendering
  und Release-API-Verhalten).
- Fixtures in `tests/fixtures/` sind fixiert — Tests müssen deterministisch gegen
  sie laufen.
