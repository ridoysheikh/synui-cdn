# The renderer on a CDN

The same renderer as the npm package, as two files any HTML page can load — no npm, no bundler, no build
on your side. They are published to the public repo **[ridoysheikh/synui-cdn](https://github.com/ridoysheikh/synui-cdn)**
(only the built files and these docs — the source stays private) and served by jsDelivr:

```
https://cdn.jsdelivr.net/gh/ridoysheikh/synui-cdn@<version>/dist/synui.js
https://cdn.jsdelivr.net/gh/ridoysheikh/synui-cdn@<version>/dist/synui.css
```

- `synui.js` — a small classic script (about 1 KB): it puts `SynUI` on `window` at once and fetches the renderer
- `app.js` + `chunks/` — React and the renderer, and each block's code in files of its own
- `synui.css` — the whole stylesheet; `fonts.css` and the fonts (`*.woff2`) beside it
- `release.json` — what each block needs; the builder and a host's server read it

A page links **no stylesheet**: the renderer loads the styles itself, from the release folder and the site.

## What loads, and when

| When | What |
| --- | --- |
| First page | `synui.js`, the renderer, the code of the blocks that page and its layout use, their styles and fonts |
| A later page | Only the blocks and styles not loaded yet — often nothing |
| On first use | A menu's list, a dialog or sheet, a picture's full-screen view, toasts — and the libraries behind them |

A site's styles come as **parts** (`parts.json` + `parts/*.css` in the site's folder, written by the builder —
[../site/files.md](../site/files.md#parts--what-each-page-loads)): a base, one file per layout and one per page,
no rule in two of them. A site without parts, cut with another SynUI version, or changed since they were cut,
loads `synui.css` instead — it looks the same, only heavier.

## Use it in any page

```html
<div id="app"></div>

<script src="https://cdn.jsdelivr.net/gh/ridoysheikh/synui-cdn@5.4.0/dist/synui.js"></script>
<script>
  SynUI({ target: document.getElementById("app"), baseURL: "https://cdn.example.com/sites/acme/v3/" }).render()
</script>
```

`SynUI(config)` is the npm package's function, with the same three params ([renderer.md](renderer.md#config--synuiconfig)):
`target` — the element (or a list of them; never a string); `baseURL` — the
site's folder; `manifest` — its name or path when it isn't `manifest.json` there. Anything else goes in
`options`. `SynUI.version` is the renderer's version.

The calls work at once; the renderer runs them when it lands. `await SynUI.ready` gives the whole `SynUI` — needed
only to get a React element (`render()` with no `target`). Linking `synui.css` yourself still works: the page then
has every style and no parts are loaded.

Or with no script of your own — a boot block, read when the page has loaded. It is the same config as JSON,
without `target` (JSON can't hold an element): it always renders into `#root`.

```html
<div id="root"></div>
<script type="application/json" id="syn-boot">{"baseURL": "https://cdn.example.com/sites/acme/v3/", "manifest": "site.json", "options": {"vars": {"api": "https://api.example.com"}}}</script>
<script src="https://cdn.jsdelivr.net/gh/ridoysheikh/synui-cdn@5.4.0/dist/synui.js"></script>
```

A server that already read the manifest and this page's file for the HTML (`pageDocument`'s `files`) passes them
along as `"options": {"files": {"manifest.json": "…", "pages/home.json": "…"}}` — they aren't fetched again.

## Code blocks on a plain page

`SynUI.defineBlock` registers a block written in code before `render()`; build it with `SynUI.React` (never a
second copy of React). A field block also uses `SynUI.useFormField`. See
[extending.md](extending.md#on-a-plain-page-the-cdn-script).

## In the page's head

A server that builds the page's HTML names this page's files in the head, so the browser asks for them at once:
`pageDocument({ …, release: "https://cdn.jsdelivr.net/gh/ridoysheikh/synui-cdn@<version>/dist/" })` adds the
stylesheet links (the site's parts, or `synui.css`), font preloads and `modulepreload` for the scripts
([renderer.md](renderer.md#every-pages-html)). A host in another language reads `release.json` and `parts.json`:
each view's entry lists its stylesheet, fonts and blocks; `release.json`'s `blocks` says which of its `files` each
block type is in.

## Prerendering

When the site has settled and nothing has loaded for 300 ms, `window.__synReady` turns `true` — a headless
browser waits for it, then saves the target's HTML. Put that HTML inside the target on the next request and
the page shows before the script runs. Capture with `"options": {"injections": false}`, so injected code stays off.

## Releasing to the CDN

`npm run release` publishes the current version to [ridoysheikh/synui-cdn](https://github.com/ridoysheikh/synui-cdn)
(`gh` signed in on the machine):

```bash
npm run release              # build, then push README.md + docs/ + dist/ to synui-cdn as one commit, tagged <version>
npm run release -- --dry-run # build and prepare it in a temp folder; push nothing
```

- The CDN repo holds **only** `README.md` (from `scripts/cdn-readme.md`), `docs/` (the renderer's — the
  builder's pages left out) and `dist/` (the built files and fonts). Nothing else ever goes there.
- Each version is one tag, **never replaced**: the script refuses a version already there — bump it.
- Always pin the version in the URL (`@5.4.0`): the files never change and are cached forever. A page moves to
  a new renderer by changing the version in its two URLs.
- The repo is made once: `gh repo create ridoysheikh/synui-cdn --public`.

The script is a classic script, so it loads from any origin; jsDelivr sends the fonts with
`Access-Control-Allow-Origin`, so the renderer's modules and fonts load on any domain. Serving the folder yourself:
send that header, and keep the folder as it is. The site's own files are read with plain GETs from `baseURL` — public, like the script.

Locally, `npm run cdn` serves the built files on `http://localhost:5190/` (after `npm run build:renderer`).
