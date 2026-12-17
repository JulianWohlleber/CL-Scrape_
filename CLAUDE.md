# Scrape_ — developer & agent handoff

Onboarding for anyone (human or Claude Code) picking this up. Read this first, then you can continue without re-deriving the design. Public-facing pitch lives in `README.md`; this file is the working map.

> **Repo:** `CL-Scrape_` (GitHub, public). Note the **trailing underscore** — URLs that drop it 404.
> **Local folder:** `~/Code/scrape-space` (folder name ≠ repo name; the git remote is the source of truth).

---

## What it is

A Flask tool that mirrors a website to a self-hosted HTML/CSS/JS bundle **and** auto-generates a design reference for it. Two modes:

- **Framer sites** — `FramerExporter`, search-index + ES-module-chain aware, preserves Framer Motion animations.
- **Other websites** — `GenericExporter`, a generic crawler + asset mirror.

Every export also runs the **style extractor**, which reads the downloaded CSS and emits `design.md` + `styleguide.html`.

## Run

```bash
pip install -r requirements.txt
python3 app.py                 # dev UI → http://localhost:4242
```

Production / server (single worker on purpose — see Invariants):

```bash
docker build -t scrape_ . && docker run -d -p 4242:4242 -v "$PWD/exports:/app/exports" scrape_
# or: gunicorn -w 1 --threads 8 --timeout 600 -b 0.0.0.0:4242 app:app
```

CLI (Framer only): `python3 framer_export.py <url> --single`

## File map

| File | Role | Key entry points |
|---|---|---|
| `app.py` (~600) | Flask web UI (inline HTML template) + JSON API + job orchestration | `run_export()` → `_run_framer`/`_run_generic` → `generate_style_docs` → zip |
| `framer_export.py` (~640) | `FramerExporter` base class — the whole download/rewrite/zip pipeline | `_discover_pages`, `_collect_and_download_assets` (+ `_scan_downloaded_assets_for_more`, `_resolve_dynamic_imports`), `_rewrite_all_urls`/`_rewrite_all_asset_files`, `_create_zip` |
| `generic_export.py` (~240) | `GenericExporter(FramerExporter)` — overrides discovery + asset extraction + rewriting for any site | `_discover_pages`, `_is_downloadable_generic`, `_rewrite_all` |
| `style_extractor.py` (~1370) | CSS/HTML → design profile → `design.md` + `styleguide.html` | `generate_style_docs` → `extract_profile` → `render_design_md` / `render_styleguide_html` |
| `design-system/` | Bundled fallback copy of the canonical **design_space** CSS/JS used to style the UI + generated styleguide | served by `app.py:/design-system.{css,js}` |

## HTTP API (`app.py`)

- `GET /` — the web UI (template is a string literal in `app.py`).
- `POST /api/export` — body `{url, mode: "framer"|"generic", max_pages, strip_analytics}` → `{job_id}`. Runs in a background thread.
- `GET /api/status/<job_id>` — `{status, stage, progress, log, pages, assets, design_md, styleguide_html, zip_path}`.
- `GET /api/download/<job_id>` — the ZIP.
- `GET /api/doc/<job_id>/{design,styleguide}` — preview the generated docs.
- `GET /api/doc/<job_id>/Website/<path>` — serves mirrored assets so the previewed styleguide's images/fonts resolve (traversal-guarded).
- `GET /design-system.{css,js}` — serves the canonical design system (see Invariants).

## Pipeline (both modes)

1. **Discover** pages — sitemap, Framer search-index (Framer mode), same-domain `<a>` crawl.
2. **Download assets, multi-pass** — from HTML, then rescan downloaded CSS/JS (`url()`, `@import`, and Framer's relative `import()` chain), fetching cross-origin fonts/CDN images too.
3. **Rewrite** URLs → local; internal links → directory-relative; pages saved as `Website/<path>/index.html`.
4. **Extract** style profile and render `design.md` + `styleguide.html` into the export root.
5. **Zip**.

## Output contract (the ZIP)

```
Website/                 mirrored site (pages as dir/index.html + assets/)
<name>-design.md         design reference, at the ZIP root
<name>-styleguide.html   live styleguide, at the ZIP root
```
`<name>` = `style_extractor.page_name_for(base_url)`. On disk during a job this is `exports/<job_id>/{Website,<name>-design.md,<name>-styleguide.html}`.

## Invariants & gotchas (don't trip over these)

- **Single process only.** `jobs` is an in-memory dict and exports run in background **threads**, so the server must run with **one worker** (`gunicorn -w 1`). Multiple workers → a status poll can hit a worker that doesn't know the job. The `Dockerfile` already pins this.
- **Jobs are ephemeral** — never evicted (memory grows over long runs) and lost on restart; the UI handles the resulting `404` gracefully (`pollStatus` in the template).
- **Page layout is directory-based** — `dir/index.html`, never `dir.html`, so client-side routers *and* dumb static servers both resolve clean URLs.
- **URL-rewriting strategy differs by file type** (Framer path): HTML → depth-relative `../assets/…`, CSS → relative to the CSS file, JS/JSON → root-relative `/assets/…`. The generic path resolves each reference against its own page/stylesheet URL instead.
- **Path-traversal is contained** — `_url_to_local_path` strips `..` segments and `_download_single_asset` re-checks the resolved path stays under the assets dir. Keep this when touching asset writing; Tab 2 mirrors arbitrary hosts.
- **design_space is served from one of three places, in order** (`app.py:DESIGN_SYSTEM_DIRS`): `~/design-space-studio/` (local dev), else the bundled `./design-system/`. The generated `styleguide.html` links the same system via CDN so the ZIP is portable.
- **Repo name quirk** — `CL-Scrape_` ends in `_`; always use the full name in links.

## Security posture (already hardened — keep it)

The generated `styleguide.html` embeds values parsed from arbitrary mirrored sites, so `style_extractor.py` sanitizes: `_css_font_name` / `_css_safe` whitelists for any value going into `<style>`/`style=`, exact-host check before emitting a Google-Fonts `<link>`, and `@font-face` synthesized only for local font files. Two adversarial self-reviews (multi-agent) have been run; their findings are fixed. If you add anything that renders scraped data into HTML/CSS, run it through those sanitizers.

## Known limitation

**Client-rendered SPAs don't re-hydrate.** A Nuxt/Next/Vue app that fetches a runtime manifest or data from its own origin keeps its shell + styles but not its JS-driven content/animations. Verified against `fantasy.co` (Nuxt + smooth-scroll + video bg): header/styles came through, hero stayed blank, console showed the Nuxt build-manifest `404`. Framer and SSR/static sites reconstruct faithfully. The design docs are read from static CSS, so they work for any site regardless. **Open roadmap idea:** an optional headless-browser (Playwright) pre-render pass to capture the hydrated DOM + runtime requests.

## How to extend

- **New export mode:** subclass `FramerExporter` (as `GenericExporter` does), add a `_run_<mode>` in `app.py`, a tab in the template, and a branch in `run_export`'s `mode` dispatch + `api_export` validation.
- **New style-doc section:** add fields in `style_extractor.extract_profile` (returns one dict) and render them in **both** `render_design_md` and `render_styleguide_html`.

## Verifying a change

No automated test suite yet. Smoke-test end-to-end: start `app.py`, `POST /api/export` (use `--single`/`max_pages:1`), poll `/api/status`, confirm the ZIP has `Website/` + the two docs and that `/api/doc/<job>/styleguide` renders. Good test targets: a small Framer site (`*.framer.website`) for Tab 1, any lightweight static site for Tab 2.

## Conventions (inherited from the global `~/.claude/CLAUDE.md`)

- **Design system:** style any UI with **design_space** (`--ds-*` tokens, `.ds-*` classes). Don't hardcode its values.
- **GitHub naming:** repos are `CL-<name>`, descriptions `CL — …`.

## Current state

Shipped and deploy-ready. `README.md` is a finished portfolio piece (hero shot + liquid-glass app icon in `docs/`). `Dockerfile` + `requirements.txt` cover deployment. Nothing is mid-refactor.
