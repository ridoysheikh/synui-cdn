# Site files

A site is a folder of small **public** files indexed by `manifest.json`. The manifest names every file
the site has, so a renderer given the folder's address needs nothing else. Nothing is packed into
one blob, so a 100-page site loads one page at a time, and people, the builder and
an AI can all read and edit the same files.

```
manifest.json       names every file · site info · routes · layouts · components · forms · nav · seo · state
styles/global.css   the site's CSS: every variable it draws with (:root), and any other CSS
theme.json          motion
layouts/main.json   header / footer around a Page slot (Outlet) block
blocks/x.json       a custom block (header, card, sign-in form): settings + view
pages/x.json        a page: view tree, data, initial state, seo
pages/x.js          that page's loaders and actions (optional ES module)
scripts/site.js     actions shared by every page (optional)
api/registry.json   servers · sign-in schemes · endpoints · shared actions · shared schemas
document.json       code items: SEO, meta, structured data, HTML, CSS, JS, functions — per page or path (optional)
icons.json          drawings of every icon the site uses
```

**What loads when:** the manifest, theme, CSS file, registry, `icons.json` and site scripts
up front; each page (JSON, script, custom blocks, data) when visited. One file
per dynamic route (`/products/:slug`) serves every URL.

## `manifest.json`

| Field | What |
| --- | --- |
| `version` | Always `2`. Another is refused with a plain message. |
| `name`, `locale` | Site name; language and region (`en-BD`) for dates and numbers. |
| `currency`, `timezone`, `logo` | Money for `\| money` and the price blocks (`BDT`); the time zone dates show in; the logo's URL. |
| `vars` | Anything else pages and the registry read as `{{ site.<name> }}` — an API's base URL, a phone number. The host's `vars` win ([../host/renderer.md](../host/renderer.md)). |
| `theme` | Theme file path (`theme.json`). |
| `css` | The CSS file (`styles/global.css`), loaded as it is on every page — [theme.md](theme.md). |
| `layout`, `layouts` | Default layout for every route; every layout file, used or not. |
| `routes` | Pages and sub-pages — [routes.md](routes.md). |
| `nav` | Named menus: `{ main: [{ label, href, children? }] }`, shown by Menu blocks. |
| `seo` | `titleTemplate` (`"%s · Nakshi"`, may bind), `description`, `image`, `siteUrl` (`{{ site.url }}`; the canonical address) — [page-html.md](page-html.md). |
| `redirects` | `[{ from, to, status? }]` (301 by default). |
| `state`, `persist`, `stateKeys` | Site-wide state — [states.md](states.md). |
| `blocks` | Custom block names (files in `blocks/`) — [custom-blocks.md](custom-blocks.md). |
| `formats` | `{ phone?, money? }` — how phone fields and money work ([forms.md](forms.md#phone-numbers), [views.md](views.md#money)). |
| `scripts` | Site-wide JS modules — [custom-code.md](custom-code.md). |
| `api` | Registry path (default `api/registry.json`) — the APIs the site calls at run time. |
| `icons` | Icon drawings (default `icons.json`). |
| `inject` | Deprecated: snippets the site adds in the browser — now `html` items in the page HTML file. Still read. |
| `document` | The page HTML file (`document.json`): the site's code items — SEO, meta, structured data, HTML, CSS, JS, scripts, crawler text, functions — for every page or chosen paths, in the page's HTML or the browser — [page-html.md](page-html.md). |
| `prefetch` | `hover` (default) · `visible` · `off` — [data.md](data.md#loading-ahead). |
| `files` | Published snapshots only: path → content hash. |
| `parts` | `parts.json` — what each page loads (below). Written by the builder. |

## Parts — what each page loads

Written by the builder on Save (`options.release`), or by a host with `buildParts(files, release, css)`
(`@synui/builder`). Never edited by hand.

```json
{ "synui": "<version>",
  "base": { "css": "parts/base.css?v=1x2y", "sum": "…", "fonts": ["latin"] },
  "views": {
    "layouts/main.json": { "sum": "…", "css": "parts/layouts-main.css?v=…", "blocks": ["Logo", "NavMenu"] },
    "pages/home.json": { "sum": "…", "css": "parts/pages-home.css?v=…", "blocks": ["ProductCard"], "fonts": ["bengali"] } } }
```

- `base` holds what every page shows with; a layout's file what its pages share; a page's file only its own. A
  style two pages use moves up to what they both sit in, so none is written or loaded twice.
- A page's `blocks` and `fonts` leave out its layout's.
- `sum` is of what the entry was cut from (the view, its script and custom blocks; for the base, the site's
  scripts and page HTML file). One that doesn't match, or a `synui` that isn't the renderer's version, makes the
  page load the release's whole stylesheet.

## A page file

```json
{
  "data": { "product": { "api": "products.get", "params": { "slug": "{{ params.slug }}" } } },
  "state": { "qty": 1 },
  "seo": { "title": "{{ product.name }}" },
  "view": [
    { "id": "title", "type": "Heading", "props": { "text": "{{ product.name }}", "level": 1 } }
  ]
}
```

| Field | What |
| --- | --- |
| `data` | Name → API call or script loader — [data.md](data.md). |
| `state` | The page's own values, `{{ state.x }}` — [states.md](states.md). |
| `script` | Another script path, or `false` for none (default: same name, `.js`). |
| `seo` | `title`, `description`, `image` — may bind. |
| `view` | The blocks — [views.md](views.md). |

A layout file has the same shape; its view holds an `Outlet` where the page shows.

## `theme.json`

See [theme.md](theme.md).
