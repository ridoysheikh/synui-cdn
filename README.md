# SynUI renderer — CDN &nbsp;`v5.5.1`

The built files of `@synui/renderer`: render a SynUI site in any HTML page — no npm, no bundler. This repo holds
only the released files (`dist/`) and the docs; each version is a tag.

| File | What |
| --- | --- |
| `dist/synui.js` | A small classic script: puts `SynUI` on `window` and fetches the renderer |
| `dist/app.js`, `dist/chunks/` | React and the renderer; each block's code in files of its own, fetched when used |
| `dist/synui.css`, `dist/fonts.css` | The whole stylesheet; the fonts' rules (`*.woff2` beside them) |
| `dist/release.json` | What each block needs, for the builder and a host's server |

A page links no stylesheet: the renderer loads it — the site's own parts, page by page, where it has them.

```html
<div id="app"></div>

<script src="https://cdn.jsdelivr.net/gh/ridoysheikh/synui-cdn@5.5.1/dist/synui.js"></script>
<script>
  SynUI({ target: document.getElementById("app"), baseURL: "https://s3.example.com/bucket/site-id/" }).render()
</script>
```

`baseURL` is the site's own public folder (its `manifest.json` names every file). Or, with no script of your
own, a boot block — the same config as JSON, rendered into `#root`:

```html
<div id="root"></div>
<script type="application/json" id="syn-boot">{"baseURL": "https://s3.example.com/bucket/site-id/"}</script>
<script src="https://cdn.jsdelivr.net/gh/ridoysheikh/synui-cdn@5.5.1/dist/synui.js"></script>
```

Always pin the version in the URL (`@5.5.1`): a released version never changes, so it can be cached
forever. Move a page to a new renderer by changing the version in its two URLs.

Docs: [docs/INDEX.md](docs/INDEX.md) — start with [docs/host/cdn.md](docs/host/cdn.md) and
[docs/host/renderer.md](docs/host/renderer.md).
