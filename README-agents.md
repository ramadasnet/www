# Ramadas.net — agent briefing

Personal landing page: a single static `index.html` (all CSS/JS inline, Geist fonts) plus `favicon.svg`/`favicon.png`, served as Cloudflare Workers static assets on `ramadas.net` and `www.ramadas.net`.

`caldash/` is a second static site, the Caldash Android app landing page, served by its own Worker (`wrangler.caldash.jsonc`, name `caldash-ramadas-net`) on `caldash.ramadas.net`: `index.html`, `privacy.html` (`/privacy`), `terms.html` (`/terms`), `404.html`, shared `style.css`, self-hosted Geist fonts in `fonts/` (no Google Fonts: the privacy policy says the site loads no third-party resources), and WebP screenshots in `img/` (800w + 1600w, taken on the `Caldash_Tablet` emulator AVD).

## Stack

- No build step, no `package.json`, no tests — edit `index.html` directly
- `wrangler.jsonc`: `assets.directory: "."`, `workers_dev: false`, custom-domain routes only
- `wrangler.caldash.jsonc`: `assets.directory: "./caldash"`, `not_found_handling: "404-page"`, default html_handling (so `/privacy` serves `privacy.html`)

## Commands

- deploy: push to `master` → `.github/workflows/deploy.yml` runs `cloudflare/wrangler-action` (wrangler 4.152.0); the same workflow deploys Caldash with `deploy -c wrangler.caldash.jsonc`; manual deploy: `bunx wrangler deploy` / `bunx wrangler deploy -c wrangler.caldash.jsonc`
- local preview: `bunx wrangler dev` (serves the assets dir) / `bunx wrangler dev -c wrangler.caldash.jsonc`

## Conventions

- Every file at the repo root becomes a public asset except paths listed in `.assetsignore` — update it before adding dotfiles, notes or configs that shouldn't be published. It excludes `caldash/` and `wrangler.caldash.jsonc` from ramadas.net
- Caldash pages share the header, footer (with the Impressum card) and `style.css`; keep the markup in sync across all pages. The privacy policy and terms describe the app's real data flows (calendar provider, Google Tasks, weather.ramadas.net behind Cloudflare, Play Billing, Android backup): update them and their "Last updated" date when the app's data handling changes
- The Google Play badge on the Caldash landing page links to the Play Store listing, labelled "Early access" while the app is in testing; the HTML comment above it says what to change at public launch

## Pointers

- `AGENTS.md` + `.agents/` — shared rules (the Nuxt/TypeScript sections don't apply to this repo) · `REVIEW.md` — PR review-bot instructions
