# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The Ultimate Star Wars Timeline — a React app that renders an interactive, scrollable timeline of Star Wars characters, movies, TV shows, and eras (High Republic Era through New Jedi Order, roughly -300 BBY to 50 ABY). Live at https://timeline.starwars.guide/.

## Brand position (read before changing anything user-facing)

This repo is a **satellite app** in the AurebeshFiles brand. The hub is **`../starwars-guide`** (starwars.guide) — the Jekyll landing site that introduces, cross-links, and indexes every app.

**`../starwars-guide/CLAUDE.md` is the source of truth for the brand as a whole**: the full sibling-repo map, branding, navigation, SEO conventions, social handles, and cross-app links are all decided there. Read it before any change that affects how this app is presented, named, or linked.

Division of ownership:

- **This repo owns**: the timeline app itself — data, interactions, visuals, its own deploy (GitHub Pages from `docs/`).
- **starwars-guide owns**: the product name in marketing copy, the `/star-wars-timeline` landing page, the home-page app card, nav placement, social handles, and the `WebApplication` JSON-LD for this product.

**This repo writes content into the hub.** `build_scripts/website.js` generates `character/*.md` plus images directly into `../starwars-guide` (sibling checkout required). Those files are **generated — never hand-edited in starwars-guide**; fixes belong here. What the generator emits:

- `social-desc` is a purpose-written meta description — Claude writes it *as* a description (the `socialDesc` field in `character_descriptions.json`), not by truncating the bio. Truncating meant the meta description restated the page's own opening sentence, often cut mid-word with an ellipsis, which Google discards; ~79 hub character pages sat in "Crawled — currently not indexed" partly on that. Falling back to the old truncate chain still happens for an entry with no `socialDesc`. `social-title` is `"Name — Star Wars Timeline & Story"`. Both feed `_includes/head.html` (meta description, OG/Twitter) and the character JSON-LD.
- A `character:` front-matter block (species, homeworld, birth/death year, wookieepedia, appearances) is emitted for future hub use. **Nothing in the hub reads it yet** — the same facts already render in the page body's `metadata` div, so don't duplicate them in the layout.
- `last_modified_at` is only re-stamped when the body or the rest of the front matter actually changed, so a re-run doesn't churn all ~80 hub pages.
- Timeline events are emitted as `<h3>` (were `<h4>`), matching the h1 → h2 outline the hub layout supplies.
- **Every emitted internal link must be the exact canonical URL — no redirect, no alternate form.** Two rules, both learned from Search Console: character pages have no `permalink`, so Jekyll emits `<slug>.html` and *that* is the canonical, but Netlify also serves the extensionless `/character/<slug>` with a 200 — linking the extensionless form made Google index the `.html` URL and file the linked one as "Alternate page with proper canonical tag" (fixed 2026-08-10). Use the `characterPageUrl()` helper, never hand-build the path. Separately, `/character` 301s to `/character/`, so the "Back to All Characters" links are written with the trailing slash. Slugs also stay lowercase — see the comment above `slug()`.

`build_scripts/moviePages.js` also writes into the hub: one `movie/<slug>.md` per movie (`permalink: /movie/<slug>/`, `layout: page`) plus `movie/index.md` at `/movie/`. Each page lists the age of everyone whose `seenIn` includes that movie, then every other character that year grouped as alive / fate unknown / already dead / not born yet. It reads `data.json` directly because `characters.json` drops `imageYears` and `endYearEvent`; the portrait is picked for the movie's year with the same rules as the app's `getCharacterImageForYear`, and copied into the hub's `assets/characters/` only if missing (the hub recompresses some by hand). Cards reuse the hub's `.character-index-*` styles plus `.movie-age*` rules in its `_sass/_character.scss`. Movies no character appears in are skipped. Shared page-writing helpers (`writePage`, `slug`, `characterPageUrl`, …) live in `build_scripts/hubUtils.js`.

Changing the shape of that generated output (front matter keys, heading levels, file naming) is a **cross-repo change** — check the hub's `_layouts/character.html` and `_includes/structured-data.html` before shipping it.

## Brand ecosystem — all apps

Every repo is checked out beside this one under `/Volumes/T9/git/`. The canonical table (with sync/dispatch details) lives in `../starwars-guide/CLAUDE.md` — update there first, then mirror here.

| Repo | What it is | Live at |
|---|---|---|
| `starwars-guide` | Jekyll hub site — landing pages, character pages, blog, SEO | starwars.guide |
| `starwars-timeline` **(this repo)** | React interactive timeline; generates hub `character/*.md` | timeline.starwars.guide |
| `swordle` | React Wordle game front end | wordle.starwars.guide |
| `swordle-data` | SWordle word-list source of truth; generates hub `swordle-word-list.md` | — |
| `hyperpanels/search` | Next.js comic-panel search FE + admin | hyperpanels.starwars.guide |
| `hyperpanels/data` | Python ingestion pipeline (panels → OpenAI Vision → Typesense) | — |
| `hyperpanels/keyboard` | iOS app + custom keyboard over the same Typesense catalog | App Store (in progress) |
| `hyperpanels/app` | Electron Mac menu bar app: search panels, copy image or link | unsigned dmg (not shipped yet) |
| `clone-defense` | Canvas 2D tower-defense game (Jedi Defense); ships as a subdirectory of the hub | starwars.guide/clone-defense/ (live) |

## Commands

Run from the repo root (`starwars-timeline/`):

- `npm start` — Vite dev server on port 3000
- `npm run lint` — ESLint over `src/**/*.{js,jsx}`
- `npm run build` — production build (Vite, output to `build/`)
- `npm run preview` — serve the built `build/` locally to sanity-check a production bundle
- `npm test` — Vitest, single run (scope to one file with `npm test -- utils.test.js`)
- `npm run test:watch` — Vitest in watch mode

Tests run on **Vitest** (config lives in the `test` block of `vite.config.js`), with `globals: true` so `describe`/`it`/`expect` need no imports — but mocking uses `vi.*`, not `jest.*`. `src/setupTests.js` pulls in `@testing-library/jest-dom` matchers. CI does not currently run tests.

When mocking `molecules/modal`, mirror its real structure: the backdrop takes `onClickBg`, but children sit inside an inner wrapper that calls `e.stopPropagation()`. A flat mock makes every click on a child also register as a backdrop click.

Never call `render()` inside a `waitFor()` callback — `waitFor` re-invokes on a poll, so each tick mounts another React tree and the run dies with a heap OOM rather than a useful failure.

### Build tooling (Vite)

`vite.config.js` is deliberately small, but two things matter:

- **`build.outDir` is `build`**, not Vite's default `dist`, so CI's `cp -r ./build/* ./docs` and the `/build` entry in `.gitignore` keep working.
- **`index.html` lives at the repo root**, not in `public/` — Vite treats it as the app entry point and build template. It ends with `<script type="module" src="/src/index.jsx">`. `public/` is still the static-asset directory and is copied to the build root verbatim.

Any file containing JSX **must** use a `.jsx` extension. esbuild only parses `.jsx`/`.tsx` as JSX, and for production builds `@vitejs/plugin-react` hands the transform to esbuild — a `.js` file with JSX in it fails the build with `Expression expected`. This includes `*.styles.jsx` files, several of which wrap elements (e.g. `styled((props) => <div {...props} />)`).

SVGs are imported two ways: `import X from './x.svg'` gives a URL (inlined as a data URI under 4 kB), and `import X from './x.svg?react'` gives a React component via `vite-plugin-svgr`. The `?react` suffix replaces CRA's `import { ReactComponent as X }`.

CI (`.github/workflows/node.js.yml`) runs, in order: `npm ci` → `npm run lint` → `npm test` → `node prepJson.js` (from `build_scripts/`) → `npm run build` → `node prerenderCharacters.js` (from `build_scripts/`) → copies `build/*` into `docs/` and commits. `docs/` is the actual GitHub Pages output directory — it's checked in and regenerated by CI, not built locally as part of normal dev.

### Prerendered character pages (SEO — don't break this)

GitHub Pages is a plain static file server: with no file behind `/character/<Name>` it answers **HTTP 404**, and `public/404.html` (the spa-github-pages shim) only papers over that for humans — Googlebot logged every character URL as "Not found". So `build_scripts/prerenderCharacters.js` writes one **flat** `build/character/<Title>.html` per character *after* `npm run build` (it reuses the built `index.html`, so the hashed asset refs stay correct). `npm run build:full` does both locally.

Relies on three verified GitHub Pages behaviors: it serves `<path>.html` for an extensionless request with a **200 and no redirect**; it **404s** trailing-slash requests (so `<Title>/index.html` would *not* work); and it percent-decodes the path before the filesystem lookup, so `Luke%20Skywalker` and `Padm%C3%A9…` resolve to the literal filenames.

Rules when touching this:

- The script has **zero dependencies** — CI only runs `npm ci` at the repo root and never installs `build_scripts/node_modules`.
- `index.html` must keep its `<!-- PRERENDER:BODY:START/END -->` markers and its `<link rel="canonical" href="https://timeline.starwars.guide/" />` line; both `prepJson.js` and the prerenderer anchor on them and throw if they're gone.
- Injected `<meta>` tags carry `data-react-helmet="true"` so react-helmet **replaces** rather than duplicates them on mount; the canonical `<link>` deliberately does not (helmet emits no link tags here). Head tags in `src/pages/Home/index.jsx` and in the prerenderer must stay in sync — both read the `metaDescription` that `prepJson.js` precomputes into `characters.json`.
- Character URLs are canonical **without** query params. `?year=` links are fine for humans (same file, canonical dedupes them); `&show=true` is gone.
- `src/index.jsx` uses `ReactDOM.render`, which wipes the container — moving to `createRoot`/`hydrateRoot` would turn the prerendered body into a hydration mismatch.

There is a **separate** Node project in `build_scripts/` with its own `package.json`/`package-lock.json` (type: module, ESM). Install its deps separately (`cd build_scripts && npm install`) if running its scripts locally. It needs `ANTHROPIC_API_KEY` in a `.env` file there (see `.env.sample`) for the description-generation scripts.

## Data pipeline (important — read before editing timeline content)

The app does **not** hand-author `src/data/*.json`. Those files are generated:

1. `build_scripts/data.json` is the source of truth — a flat array of entries with `type` (`character`, `movie`, `tv`, `era`), `startYear`/`endYear`, `metadata`, `seenIn`, etc.
2. `build_scripts/prepJson.js` reads `data.json` plus `build_scripts/character_descriptions.json` (AI-generated bios/timelines, produced separately by `build_scripts/description.js` using Claude) and computes derived, denormalized output:
   - `src/data/years.json` — one entry per year with `yearIndex` and the events happening that year (used to position everything vertically)
   - `src/data/characters.json` — characters with resolved `seenIn` (grouped by year, cross-referenced against movies/TV), `yearIndex`, `deathEvent`, filter metadata
   - `src/data/filters.json` — aggregated filter facets (species, homeworld, etc.) with counts, derived from character `metadata`
   - `src/data/seenIn.json` — aggregated "seen in" facet (movies/shows) with counts
   - `src/data/hubLinks.json` — **not** from `prepJson.js`: staged by `swkg stage timeline` in the archives repo (2026-10-26). Maps a metadata name and value (`Homeworld` → `Tatooine`) to that page on starwars.guide. `src/molecules/HubValue` links the value in the detail modal and focus panel, and `prerenderCharacters.js` does the same in the static pages. A value links only when the graph target's name matches exactly and the hub publishes a page, so to refresh it, run `swkg stage hub` and then `swkg stage timeline`.
   - It also regenerates the SEO content block in the root `index.html` (the `<div id="content">` inside `<div id="root">`, which React replaces on mount), plus `public/starwars_movies.html`, `public/starwars_tvshows.html`, `public/starwars_characters.html`, and `public/sitemap.xml`.
3. **To add/edit timeline content (a character, movie, era, etc.), edit `build_scripts/data.json`, then run `node prepJson.js` from `build_scripts/` to regenerate everything in `src/data/`.** Do not hand-edit `src/data/*.json` directly — it will be overwritten. While `npm start` is running, a dev-only Vite plugin in `vite.config.js` (`prepJsonOnEdit`) reruns `prepJson.js` automatically on every save of `data.json` or `character_descriptions.json`; a failed run (usually a half-edited, invalid `data.json`) is logged in the dev-server output and retried on the next save.
4. **Adding a new character**: after adding its entry to `data.json` (with a `wookiepedia` URL), also run `node description.js` from `build_scripts/` to generate its bio/timeline into `character_descriptions.json` before running `prepJson.js`. It needs `ANTHROPIC_API_KEY` in `build_scripts/.env` (see `.env.sample`).
   - `description.js` runs **Claude Opus 5.5** (`claude-opus-5-5`; override per run with `DESCRIPTION_MODEL=…`). Wookieepedia answers the model's own fetches with HTTP 402/403, so the script fetches each article itself through `api.php` (raw revision via `action=query&prop=revisions` — `action=parse` times out on huge articles like Anakin — one request a second, honest user agent — `/wiki/` HTML is blocked), strips `<ref>`s, caps it at 40,000 characters and puts it in the prompt; web search stays available for gaps. It sends the character's **whole `data.json` entry** plus a field guide explaining our conventions (negative years are BBY, `startYear` vs `birthYear`, what `startYearUnknown` / `endYearUnknown` actually mean, and that A New Hope and Rogue One sit at **1 BBY (-1)** per Wookieepedia's current Galactic Atlas dating), and asks Claude to verify the dates — especially the ones we present as known — before writing anything. With the article in the prompt a character takes ~30–60s and ~$0.25.
   - Local `--via-claude-code` runs go through `@anthropic-ai/claude-agent-sdk`, which bundles its own Claude Code build. A new model needs a new enough SDK: Opus 5.5 needs 0.3.280+, and an older one fails every character with "result was not valid JSON", hiding the real `API Error: 400 … does not support this model`.
   - Output per character: `description`, `socialDesc` (the ~150-character meta description), `timeline`, a `dates` block (`birth` / `death`, each with `year` in timeline convention, a `confidence` of confirmed/estimated/unknown, and a `source`), and `notes` — corrections, additions, and canon ambiguities for you to act on. The script **also** cross-checks the returned years against `data.json` itself and prepends an `auto: true` correction note on any disagreement, so drift can't hide in prose. Notes are printed at the end of the run and stored in `character_descriptions.json`; `prepJson.js` and `website.js` read `description` / `socialDesc` / `timeline`, so the remaining keys are inert. **Nothing writes back to `data.json`** — acting on a note is a manual edit.
   - Selection: bare `node description.js` processes only characters missing from `character_descriptions.json` (safe/incremental, never refreshes an existing entry). `--all` regenerates everything; `node description.js "Ahsoka Tano" "Grogu"` regenerates just those; `--dry-run` prints the prompts and calls nothing. Results are written after each character, so an interrupted run keeps its work.
   - `--social-only` is a separate, cheap pass that rewrites the **stored** `description` into `socialDesc` — no web tools, one turn on `SOCIAL_MODEL` (Sonnet 5) instead of minutes on Opus. It takes the same `--all` / named-character / `--dry-run` selection, defaulting to entries missing `socialDesc` **or** `socialDescHasAge`. Use it to backfill after a `SOCIAL_RULES` change, and **run it after adding a character**: the research pass emits a `socialDesc` without the age line, and this pass adds it. An answer over the limit is re-asked once and only truncated if the retry also overruns — the run warns when that happens, since a truncated line is the exact failure this field exists to remove.
   - **Every `socialDesc` opens with an age line** — "Mace Windu is 40 in The Phantom Menace." — because Search Console showed people search "<name> age" / "how old is <name> in <movie>" and the pages ranked 5–10 with 0 clicks. `ageLineFor()` in `description.js` writes it from `data.json` (the model never produces the number); Claude writes only the sentence after it, in the remaining budget of the 155-character `MAX_DESC`, and must not repeat the name. The film is the character's **earliest in-universe** movie/show by `startYear` (not the best-known one); a TV show spanning years says "at the start of"; a guessed birth year (`startYearUnknown`) says "about N"; a character born in that very work says "is born in"; an age over 150 (Yoda, Maz, Huyang, Jabba, Chewbacca) gets no age line. `socialDescHasAge` marks entries that carry it. Local runs use `--via-claude-code` (API credits ran out once).
   - **`metaTitle`** (`prepJson.js`) is the page `<title>` / `og:title` / `twitter:title`: "<Name>: Age, Timeline & Appearances | Star Wars", dropping "& Appearances" past 60 characters. `prerenderCharacters.js` and react-helmet in `src/pages/Home` both read it, so keep them in sync.
5. `src/data/timelineData.js` is unrelated sample/demo data used only by the experimental `/hyperspace` route (`HyperspaceTimeline.jsx`) — not part of the real data pipeline.

**Social cards**: `build_scripts/socialCards.js` (local only — needs `sharp`, which CI never installs) composites each character's default `imageUrl` into the magenta `#FF00FF` box of `build_scripts/social-template.png` and writes the name in the A New Hope face (`build_scripts/fonts/ANewHope.ttf`, converted from the woff2; no accented glyphs, so names are de-accented). Output is `public/social/social_<Title_with_underscores>.jpg`, committed. The name band's width comes from the box and its size is capped at what "Tobias Beckett" renders at, so short names never outgrow it; only `NAME_LEFT` / `NAME_CENTER_Y` are tied to the template's lettering. `prepJson.js` sets each character's `socialImage` when its card exists, and both `prerenderCharacters.js` and react-helmet in `src/pages/Home` use it, falling back to `/social.png`. Rerun `node socialCards.js ["Name" …]` after changing a portrait, adding a character, or editing the template.

Other `build_scripts/*.js` are one-off/utility scripts, not part of the standard build: `social.js` (generates tweet copy), `website.js` (exports character data for a separate companion site), `getWords.js` (extracts words for a Wordle-style spinoff app).

## Architecture

- **Rendering model**: `Home` (`src/pages/Home/index.jsx`) is the entire app for `/` and `/character/:character`. It's a single large component that positions everything (years, eras, movies, character columns, "seen in" pips, death markers) absolutely using rem-based coordinates computed from `theme.layout` (see `src/themes/jedi.js` / `sith.js`). Year → pixel position is driven by each year's precomputed `yearIndex`, not the literal year value (years with more simultaneous events consume more vertical space).
- **Viewport culling**: `isCharacterInView` in `Home` manually checks each character's computed position against `window.visualViewport` before rendering its column/pills/death marker — an intentional perf optimization, not dead code. If you change character layout math, this check must stay in sync with `Styled.getCharacterLeft/getCharacterTop/getCharacterHeight`.
- **State/context**: `AppContext.jsx` holds global filters, the active theme (Jedi/Sith), zoom `scale`, and the `scrollTo(year, character)` helper. Filtering logic itself lives in `Home`'s effects, reading `filters` from context and re-deriving `filteredCharacters` from the raw `charactersData` import.
- **Routing**: React Router v5 (`Switch`/`Route`, `useHistory`/`useParams`, not v6 APIs). Year and character selection are synced to the URL (`?year=`) and path (`/character/:character`) — treat the URL as part of the app's state, not just navigation.
- **Theming**: styled-components `ThemeProvider`, themes are plain JS objects (`palette`, `layout`, `elements`) in `src/themes/`, switched via `AppContext.setTheme`. Colors are stored as unwrapped `"r,g,b"` strings so they can be interpolated into `rgb(${...})`/`rgba(${...})` at any opacity.
- **Component layers**: `molecules/` (generic, theme-agnostic UI: dropdown, modal, listview), `organisms/` (feature-specific composites: Filter, MainMenu, CharacterDetailModal/Pill, SeenIn, Death, Minimap, ThemeSwitcher, OnboardingGuide), `components/` (currently only used by the experimental hyperspace page). Each organism/molecule typically pairs `index.jsx` with `index.styles.jsx`.
- **Onboarding**: guide visibility is persisted to `localStorage` via `getOnboardingState`/`setOnboardingState` in `src/utils.js`; it's lazy-loaded (`React.lazy`) and shown on first visit or on demand from the main menu.
- **Analytics**: `src/analytics/index.js` exports `analytics.event(...)` and an `ACTIONS` enum; call sites fire events on theme change, character open, etc.
- **Header wordmark**: the `<h1>` in `src/pages/Home/index.jsx` wears the hub's two-script wordmark treatment (`../starwars-guide/_includes/header.html`) with this app's own words — "Ultimate Star Wars Timeline" in the `A New Hope` face, repeated beside it in `AurebeshAF` grey. The Aurebesh twin sits on the line below (the h1 is a `flex-direction: column`) and is a `h1::after` reading `content: attr(data-aurebesh)`, **not** a second span: the h1 must keep exactly one text node, or the page's only heading hands Googlebot a visible duplicate of its own title (and `App.test.jsx`'s `getByText` would match two elements). The heading carries no `text-shadow` — the old pill-bezel glow reads as puffy under a display face. Styles live in both themes' `elements.header` (`src/themes/jedi.js`, `sith.js`); keep them in sync.
- **Brand webfonts**: `public/fonts/ANewHope.woff2` and `AurebeshAF-Canon.woff2`, copied from the hub's `assets/fonts/`. Both `@font-face` blocks sit in the root `index.html` `<style>` — deliberately **not** scoped to `html.booting` like the rest of that block, and not in styled-components, since a `<link rel=preload>` whose face is only declared once the bundle parses is dropped and warned about. Both are `font-display: block` and preloaded, the same three-part fix the hub made: without it the wordmark flashes a fallback, and the Aurebesh face has no sane fallback at all (it renders plain latin letters). Filenames aren't content-hashed, so replace a face by renaming the file and updating the preload and the `@font-face` together.
- **The "Created By" menu item is the hub credit, not a social link** (hub convention — see `../starwars-guide/CLAUDE.md`). `src/organisms/MainMenu/index.jsx`, the `note` item at the bottom of the main menu: the app is what gets shared and bookmarked, not its landing page, so it is the only path from the timeline back to the brand. It must point at `https://starwars.guide/?utm_source=timeline&utm_medium=app&utm_campaign=credit` — UTM-tagged because it leaves the app, which is the one exception to the hub's no-UTMs-on-internal-links rule. It pointed at `twitter.com/aurebeshfiles` until 2026-09-18: wrong destination, and a handle dead since X moved to `starwars_77_af` on 2026-08-18. Don't repoint it at a social account.
- **Hub links must be the exact canonical URL.** Every top-level hub page canonicalises to a trailing slash (`/games/`, `/support-aurebesh-files/`, `/star-wars-timeline/`); the bare and `.html` forms 301. Same rule the character generator follows, and it applies to hand-written links in the app UI too — three in `MainMenu` were hopping until 2026-09-18.

## Code style

- ESLint config (`.eslintrc.json`): single quotes, required semicolons, 2-space indent, `react/prop-types` off, `no-unused-vars` off. Run `npm run lint` before considering JS changes done — CI fails the build on lint errors.

## Also read `src/AGENTS.md`

`.cursor/rules/requirements.mdc` requires every agent to also consult `src/AGENTS.md`, which accumulates learnings over time. Check it for the latest notes; as of this writing it stresses: prefer concise responses and direct implementation over step-by-step narration, check for shared functions before changing them (avoid breaking other call sites), and ask before making product decisions rather than assuming.
