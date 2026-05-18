# Ecotek ERP — Public Test Link

Memorable short URL that redirects to the running Ecotek ERP instance.

**Public URL:** https://quangduong178.github.io/ecotek/

Redirects to: `https://quangduong-pc.tail4b83d5.ts.net` (Ecotek ERP via Tailscale Funnel)

## How it works

GitHub Pages serves a single `index.html` from this repo. The page:
1. Uses a `<meta http-equiv="refresh">` tag for instant browser-level redirect
2. Falls back to a small JS `window.location.replace()` if the meta is blocked
3. Renders a styled card with a manual "Mở Ecotek ERP" button as the last resort

## Updating the redirect target

If the upstream URL changes (e.g. swapped to a Cloudflare Tunnel domain),
edit two places in `index.html`:
- `<meta http-equiv="refresh" content="0; url=...">`
- the JS `window.location.replace('...')`

Push to `main` — GitHub Pages rebuilds in ~1 minute.

## Why this repo exists

The actual Ecotek ERP runs on a home server reachable via Tailscale Funnel.
The Tailscale-issued hostname (`quangduong-pc.tail4b83d5.ts.net`) is ugly
and impossible to remember. This repo provides a friendly URL anyone can
type or bookmark, without paying for a custom domain.

For real production with a custom domain (e.g. `erp.ecotek.com`), see
the Cloudflare Tunnel setup notes in the main Ecotek ERP repo under
`.planning/threads/public-domain-access.md`.

> Test credentials are distributed out-of-band to authorised testers,
> not published here.
