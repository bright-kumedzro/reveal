# Reveal (@brightkumedzro/reveal)

A scroll-effects library with no dependencies: WebGL2 reveals between two images (elemental, shinobi and paper packs) plus scroll effects for your own content (words, count, lines, mask, steps, scrub, zoom, chrome). Also the demo and docs site. For web developers and designers.

- **Live:** https://reveal.brightkumedzro.com (old elemental-reveal.vercel.app and weather-the-draft.vercel.app redirect here; burn-the-draft.vercel.app redirects to /fire). npm: https://www.npmjs.com/package/@brightkumedzro/reveal
- **Code:** https://github.com/bright-kumedzro/reveal.git
- **Status:** Live · last updated 2026-12-12 (package 1.5.0)

## Run it
- No build step. Serve the folder: `python -m http.server 5179` (or `npm run serve`), open http://127.0.0.1:5179. `/sound-lab` tunes sounds by ear.
- After editing page copy: `node scripts/pages.mjs` (`npm run pages`). Most HTML pages are generated; edit `scripts/copy-*.mjs` and `scripts/scroll-demos/*.html`, not the HTML. Per-effect entries in `js/entry/` come from `scripts/entries.mjs`.
- Capture one frame: open a page with `?capture=<effect>&p=<progress>&t=<ms>`; `window.__capture.prime/frame` renders frame by frame (used for covers and card loops). Headless swiftshader is slow; judge visuals on a real GPU.
- Deploy the site: `vercel deploy --prod` (Vercel project `reveal`).
- Release the package: Bright picks the version number. Push a tag `vX.Y.Z` (or `elemental-reveal-vX.Y.Z` for the compat package). `.github/workflows/publish.yml` stages it on npm with Trusted Publishing; Bright approves it on npmjs.com or with `npm stage approve <id>`. Do not run `npm publish`.
- Env var names (Vercel project env, `.env.local`): `DATABASE_URL` (Neon Postgres), `STATS_TOKEN` (approves showcase entries at `/stats#owner`).

## Where things live
- `js/lib.js`: package entry. `js/core.js`, `js/reveal.js`, `js/gpu.js` (shared WebGL context budget), `js/sound.js`.
- `js/elemental/`, `js/shinobi/`, `js/paper/`: the packs, one file per effect, plus `sfx*.js` sound recipes. `js/scroll/`: scroll effects. `js/entry/`: single-effect entries.
- `js/main.js`, `js/*/lab.js`: site code and sound lab (not in the npm package).
- `*.html` at the root: one page per effect and pack, plus `/use` (docs), `/scroll`, `/stats`, `/perf`.
- `scripts/`: page generator and copy. `api/`: stats server (visits, signals, showcase), not in the npm package.
- `compat/elemental-reveal/`: the last `@brightkumedzro/elemental-reveal`, which re-exports the elemental pack.
- `og/`: share images. `demo/`: sample images.

## Rules for this project
- No network code or URLs inside the npm package. Telemetry was removed in 1.1.
- Patch releases carry no new features. Never publish to npm for Bright.
- Keep effect names generic (Shadow Clone, Spiral Sphere, Sand Vortex); never franchise names or characters. Sounds are synthesised, never ripped.
- Keep the site styled like brightkumedzro.com (tokens, grain, two-tone headlines). It has light and dark mode with a sun/moon toggle, and the feedback widget runs on every page.

House rules (apply to everything Bright builds):
- Plain language everywhere: UI text, docs, commit messages. No jargon or AI-sounding phrases.
- Light and dark themes using the portfolio's colour tokens (see portfolio/src/app/globals.css); follow the system setting until the visitor toggles; remember the choice in localStorage key `theme`.
- No native browser dropdowns (`<select>`) and no `alert()` / `confirm()` / `prompt()`. Use custom, keyboard-accessible components.
- Style scrollbars (thin, themed, light and dark). Keep native scrolling; no scroll hijacking.
- Empty and error states use Storyset illustrations recoloured to the accent, with an "Illustrations by Storyset" credit link.
- Security first: escape user content, validate input, check auth and ownership on every route, secrets only on the server, keep dependencies patched. Get an independent security review before shipping anything that holds user data.
- Never commit secrets (.env files, tokens).

## Progress
### Done
- 1.5.0 published: 26 effects across three packs and eight scroll effects. Site live with /use, /scroll, /perf, /stats ("Made with Reveal" list).
- Light and dark mode and the feedback widget on every page (latest commit).
- Used on the portfolio (`count()` and `words()`).

### Next
- Split `js/elemental/sfx.js` per effect (the fire entry is 14.6 kB).
- The blade's crackle sound is still untuned; a hand-sign charge-up idea for the shinobi pack.

### Known issues
- Adaptive quality step-up and real-device performance are unverified.
- The README intro says "two packs"; the library has three (elemental, shinobi, paper).

## Keep this file current
When you finish a piece of work here, update **Progress** and the date in **Status**. Keep it short; old detail belongs in git history.
