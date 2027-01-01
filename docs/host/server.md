# Drawing pages on a server

A page can arrive already showing its content: the host draws it with the renderer itself, writes the HTML, the
data it was drawn with and the renderer's code into one response, and the browser takes the HTML over without
drawing it again.

## `server.mjs`
In the release folder (`release.json` → `server`): self-contained ESM for Node 22 or newer.

```js
import { renderPage, createPageCache } from "./server.mjs"

const page = await renderPage({
  source: { read: (path) => readSiteFile(path) }, // data files only are read
  url: "https://shop.example/products/tea",
  vars: { api: "https://shop.example/api" },      // the same the browser is given
  fetcher: (url, init) => allowed(url, init),     // every API call goes through this
})
// { status, html, head, data, redirect?, problems }
```

- **No site script runs on the server**, ever: not `manifest.scripts`, not a page's or layout's `.js`. What they
  load or do comes in the browser.
- The draw waits for page data, site-wide keys an API fills, blocks' own data and API lists, `wait: false` too.
- It rejects when a page's data can't be had or a block throws: serve the page the browser draws instead.
- `status` is 404 when a page's record isn't there.
- `fetcher` is the host's: a site's registry can name any address, so allow only what the site may reach.
- SEO tags are not written here; use `pageDocument` (`renderer.md`), which marks them `data-syn-seo`.
- Run it where a site's data can do no harm: its own process, no secrets, a time limit.

### `createPageCache({ maxBytes, freshMs, staleMs, size })`
`get(key, tags, make)` answers the kept value while fresh, the old one while a new one is made, and makes it once
for everyone asking at once. `drop(tag)` forgets every value with that tag.

## The page to write
```html
<link rel="modulepreload" href="<release>app.js">        <!-- and the rest of this page's scripts -->
<link rel="preload" …>                                   <!-- page.head -->
<style data-href="<release>synui.css">…</style>          <!-- or the site's parts, each under its own address -->
<div id="root" data-syn-ssr>…page.html…</div>             <!-- nothing else inside, not a space -->
<script id="syn-boot" type="application/json">{ "baseURL": "…", "options": {
  "release": "<release>", "files": { … }, "vars": { … }, "server": { "data": …, "at": 1790000000000 } } }</script>
<script src="<release>synui.js" defer></script>
```
- The script is the same one every page loads (`cdn.md`): cached, and only the blocks a page uses. Preload them from
  `release.json`: `app`, and `files[blocks[type]].js` for each block type on the page. Don't write it into the HTML:
  the browser can't cache it there and runs it as one long task.
- `files`: every file `source` was asked for, so nothing is fetched before the page is taken over.
- The npm package does the same: `SynUI(config).render()` on a target marked `data-syn-ssr` hydrates it.

## What the first draw shows
The visitor is nobody yet: an empty cart, signed out, saved state at its start; these come in right after.
Entrance movements are off for what is on screen. A carousel is sized by CSS; other blocks that depend on the screen's width start as on a phone.
A page for one visitor (a cart, an account) is better left to the browser. Data older than 60 s (`at`) is asked for
again after the takeover.
