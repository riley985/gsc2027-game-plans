# gsc2027-game-plans

Game plan pages for GSC 2027 sponsor prospects. Private repository. Owned for TMSFirst, LLC (GSC 2027).

## How it publishes

- Cloudflare Pages builds this repository on every push to `main`.
- Only the `public/` folder is served. Nothing outside it is public.
- One page per lead: `public/<slug>.html`, served at `/<slug>`.
- `public/_headers` tells search engines not to index any page. `public/robots.txt` says the same.
- `public/_redirects` sends the bare address to gscevent.com. There is no list of pages on the site, and none is ever added.
- `public/404.html` is what a mistyped address shows.

## Rules

- No page list, no index of leads, no internal notes inside `public/`.
- A page's address is made once and kept. A changed page is pushed again under the same name.
- No keys, tokens or passwords in this repository.
