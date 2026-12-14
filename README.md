# cheqout-marketing

Public marketing site at `getcheqout.com`. Static site on Vercel.

## How it works

`index.html` plus `assets/`, served as static files. There is no access gate:
the passcode lock (middleware, lock page, `/api/auth`) was removed on
2026-12-13 when the site went live, and search engines may index it.

The `ACCESS_PASSWORD` and `ACCESS_TOKEN` environment variables in Vercel are no
longer read by anything and can be deleted.

## Files

- `index.html`: the marketing page
- `assets/`: images used by the page
- `vercel.json`: global security headers

## Local dev

Open `index.html` in a browser, or run `npx vercel dev`.
