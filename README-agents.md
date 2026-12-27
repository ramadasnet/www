# Ramadas.net — agent briefing

Personal landing page: a single static `index.html` (all CSS/JS inline, Geist fonts) plus `favicon.svg`/`favicon.png`, served as Cloudflare Workers static assets on `ramadas.net` and `www.ramadas.net`.

`caldash/` is a second static site, the Caldash Android app landing page, served by its own Worker (`wrangler.caldash.jsonc`, name `caldash-ramadas-net`) on `caldash.ramadas.net`: `index.html`, `privacy.html` (`/privacy`), `terms.html` (`/terms`), `404.html`, shared `style.css`, self-hosted Geist fonts in `fonts/` (no Google Fonts: the privacy policy says the site loads no third-party resources), and WebP screenshots in `img/` (800w + 1600w, taken on the `Caldash_Tablet` emulator AVD).

`aiglances/` is a third static site, the AI Glances landing page, served by its own Worker (`wrangler.aiglances.jsonc`, name `aiglances-ramadas-net`) on `aiglances.ramadas.net`. It was moved here from `ramadasnet/aiglances` so all landing pages are centralised in this repo. Pages: `index.html`, `privacy.html` (`/privacy`).

## Stack

- No build step, no `package.json`, no tests — edit `index.html` directly
- `wrangler.jsonc`: `assets.directory: "."`, `workers_dev: false`, custom-domain routes only
- `wrangler.caldash.jsonc`: `assets.directory: "./caldash"`, `not_found_handling: "404-page"`, default html_handling (so `/privacy` serves `privacy.html`)
- `wrangler.aiglances.jsonc`: `assets.directory: "./aiglances"`, strict CSP in `aiglances/_headers`

## Commands

- deploy: push to `master` → `.github/workflows/deploy.yml` runs `cloudflare/wrangler-action` (wrangler 4.152.0) for the root, Caldash and AI Glances Workers; manual deploy: `bunx wrangler deploy` / `bunx wrangler deploy -c wrangler.caldash.jsonc` / `bunx wrangler deploy -c wrangler.aiglances.jsonc`
- local preview: `bunx wrangler dev` (serves the assets dir) / `bunx wrangler dev -c wrangler.caldash.jsonc` / `bunx wrangler dev -c wrangler.aiglances.jsonc`

## Conventions

- Every file at the repo root becomes a public asset except paths listed in `.assetsignore` — update it before adding dotfiles, notes or configs that shouldn't be published. It excludes `caldash/`, `aiglances/` and their wrangler configs from ramadas.net
- The root, Caldash and AI Glances sites each need their own copy of `umami-before-send.js` because they are separate Workers static asset roots; keep those copies in sync
- Caldash pages share the header, footer (with the Impressum card) and `style.css`; keep the markup in sync across all pages. The privacy policy describes the apps' real data flows (Android: calendar provider, Google Tasks, weather.ramadas.net behind Cloudflare, Play Billing, backup; iPhone and iPad: EventKit, WeatherKit, StoreKit, device backup), the terms only the Android app: update them and their "Last updated" date when the app's data handling changes
- The AI Glances privacy policy describes the apps, the relay and the website, like `PRIVACY.md` in `ramadasnet/aiglances`: keep the two in step. Both sites and ramadas.net share one Umami website ID, so the Umami text in both policies must match
- The Google Play badge on the Caldash landing page links to the Play Store listing, labelled "Early access" while the app is in testing; the HTML comment above it says what to change at public launch

## Pointers

- `AGENTS.md` + `.agents/` — shared rules (the Nuxt/TypeScript sections don't apply to this repo) · `REVIEW.md` — PR review-bot instructions
