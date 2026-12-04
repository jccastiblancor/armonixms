# Armonix Music Studio Website — Developer Notes

## What this project is

`index.html`, `styles.css`, and `script.js` form a static landing page for **Armonix**, Bogotá's intimate composition, recording, and post-production studio built by Mónica. No build step; push to GitHub Pages deploys it verbatim.

## Build / Deploy

No npm/node/webpack/tailwind/etc. The site is pure static HTML/CSS/JS.

To ship:

```sh
git add .
git commit -m "message"
git push origin main
# Enable GitHub Pages (Settings → Pages → Branch: main)
# or use `gh-pages` branch via gh-pages-action
```

That's it. Copy `.gitignore`, `.nojekyll` for GitHub Pages, CNAME file if a custom domain is configured (`CNAME` already present in repo root).

## Directory layout / key files

| Path | Purpose |
|------|---------|
| `./index.html` | Main entry; contains most of the HTML. Read-only copy exists at `/home/maju/pg/armonixms/hidden.html`. |
| `./styles.css` | All CSS, design tokens defined early in file. |
| `./header.css` / `./hero.css` / `./soon.css` / `./player.css` | Section-specific styles. |
| `./script.js` | Vanilla JS: mobile nav, hero carousel, track player, contact form (Web3Forms). |

No vendor libraries or framework code.

## Architecture highlights / conventions that matter

1. **Design tokens**: CSS vars at the top of `styles.css`. Don't add/remove from there without intent—tokens are shared across section files.
2. **Hero carousel**: Uncontrolled, auto-loop every 10s (`interval: 10000`), no manual controls in DOM. Image paths are inline styles on `.hero-slide`.
3. **External assets**: Images and audio live at `https://storage.armonixms.com/...`. If links break, they're not in the repo—update URLs instead of copying content.
4. **Contact form**: Uses Web3Forms API (`access_key`). Keep the key secret; don't commit `.env` here—no env files exist. Update endpoint or key as needed.
5. **Track player**: Single `Audio()` instance reused across `.track` items. Click toggles play/pause; no autoplay.

## How to add a new track

1. Append `<li class="track" data-title="Title" data-src="URL">...</li>` inside `./hidden.html` (or main HTML).
2. Ensure the track has:
   - `.track-name`, `.track-duration`, `.track-tags` visible in DOM.
   - Button with `class="track-play"` and label like "▶".
3. The player will pick it up automatically.

## Testing / linting

No automated tests or linters configured. Manual proof:

- Open `index.html` in a fresh browser; verify nav/hero/tracks/forms.
- Check external URLs load from `storage.armonixms.com`.
- Run `git add . && git push`; open Pages URL; smoke test the whole experience.

## Gotchas / known issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| Mobile nav stays open after jump link click | JS missing on page load or order issue | Ensure `<script src="script.js"></script>` is in head or before close body. |
| Hero images not showing | External URL 404s | Replace image URLs to valid host; do not assume they'll persist forever. |
| Contact form not sending | Web3Forms key revoked/expired | Rotate key and update `script.js` inline. Do not store key in env files. |

For future maintainers: this project trusts you know vanilla HTML semantics, CSS basics, and simple JS events. Keep it that way—no framework bloat.
