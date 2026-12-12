# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

- Huggingsite: a bare personal Hugo **theme** (Hugo module `github.com/irkode/huggingsite`), not a site
- No `content/` here; there is no demo site in this repo (demo: https://irkode.github.io/huggingsite/)
- Requires Hugo >= 0.172.1 (see `[module.hugoVersion]` in `hugo.toml`); uses css.Build, js.Build and image filters; works with the standard edition
- Hugo version is pinned by hvm in `.hvm` (`v0.172.1/standard`); bump `.hvm` and `[module.hugoVersion] min` in `hugo.toml` together

## Commands

- No build/test/lint scripts. To render the theme, use it from a site (module import or `themes/`)
- Format: `npx prettier --write <file>` (prettier + prettier-plugin-toml; run `npm install` first)
- Prettier: 3-space indent, width 100, LF; TOML entries are aligned (keep this style)
- HTML templates: formatted with the `gohugoio.gotmplfmt` VS Code formatter

## Architecture

- `hugo.toml`: theme defaults only (markup highlight, `lastmod` from git, imaging, `cascade` that hides `/error-404`)
- `config/_default/params.toml`: all theme settings, under `[huggingsite]` (not top level `params`)
   - `layoutImages.<type>` defines image + overlay + scale per usage (default, logo, home, page, section, about, og, error)
   - `browserLocalStorageKey` is the theme-toggle storage key, shared between `head/js.html` and `theme-toggle.js`
- Layouts (`layouts/`): `baseof.html` plus `home`, `page`, `section`, `about`, `404`
   - `baseof.html` adds body class `no-headline-image` for all kinds except home and 404
   - Footer parts are `block`s (`footer-left/center/right`) that layouts can override
- Partials (`layouts/_partials/`):
   - `head/css.html`: builds `assets/css/huggingsite.css` with `css.Build`; it imports the numbered CSS files in order and the generated `chroma.css`
   - Chroma mode comes from `huggingsite.markup.highlight.schemeMode`: `light`, `dark`, `follow` (via `html[data-theme]`) or `toggle` (inverted)
   - `head/js.html`: inline script sets `data-theme` / `data-theme-auto` before paint (avoids flash); then builds `assets/js/theme-toggle.js` with `js.Build` and passes params via `@params`
   - `img/overlay.html`: entry point for images. Merges `default` + `layoutImages.<type>` + call args, then resizes and applies an overlay. Call: `partial "img/overlay.html" (dict "type" "home")`
   - `img/get-resized-image.html` is called by `overlay.html`; call it with `(slice path scale)`. Both use `return`, so use `with partial ...`
   - `head/opengraph.html` and `img/og-image.html`: OpenGraph tags and image
- Assets (`assets/`): CSS files are prefixed with numbers (`000-reset`, `005-*`, `020-layout`, ...) and the order is set by the `@import` list in `huggingsite.css`. A new file must be added there
- Theme state has 3 modes: auto (follows OS), forced opposite, forced same-as-OS. Logic is in `theme-toggle.js`
- Search: `site.SearchClient` + `assets/js/search.js`; API of Hugo's generated search client is documented in `docs/search/`

## Site contract

- `[params] caption` in front matter: headline text in home, page and section layouts (falls back to `title`)
- `<!--more-->` split: home, about and 404 show `.Summary` in the headline block and `.ContentWithoutSummary` below
- 404: `404.html` uses the site page `/error-404` if it exists, else `huggingsite.error404.title` / `summary`
- `huggingsite.printModificationDateWithTime`: read by `f/print-page-date.html` (date only when false)

## Conventions

- Commit messages: conventional commits (`feat(deps):`, `fix(js):`, `chore(style):`, `feat(config):`)
- Template whitespace: layouts use tabs and `{{-` trimming; keep the existing style
- Image errors use ids like `HUGIMG_NOTFOUND` / `HUGIMG_CONFIG` with `warnidf` / `errorf`
