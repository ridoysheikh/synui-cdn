# Custom code

Steps cover most needs. When they don't, there is code. What every page gets is in the builder's **Code** panel: the
site's CSS file ([theme.md](theme.md)), its script and its HTML. What one page gets is in that page's **Code** tab.

## Page and site scripts

`pages/x.js` sits beside `pages/x.json` (or `script` names another file); `manifest.scripts`
lists site-wide ones. They are ES modules; exported functions are callable by name.

```js
// pages/product.js
export async function related({ params, api }) {          // a data loader: "data": { "related": "related" }
  const { data: p } = await api.call("products.get", { params: { slug: params.slug } })
  const { data } = await api.call("products.list", { params: { collection: p.collections?.[0], limit: 4 } })
  return data.items
}

export async function addBoth({ cart, toast, item }) {      // a step: { "do": "run", "fn": "addBoth" }
  await cart.add(item)
  await cart.add(item.pair)
  toast.success("Both added")
}
```

**Action `ctx`** — the step's scope plus:

| Name | What |
| --- | --- |
| `params`, `query`, `data`, `site`, `item`, `scope`, `session`, `global` | What bindings see |
| `state`, `set(key, value)`, `merge(patch)` | The page's state |
| `setGlobal(key, value)` | A site-wide key |
| `props` | The settings of the block that ran the action. In a custom block its own settings are `scope.props` |
| `api` | The site's API registry: `await api.call(name, { params, body })` → `{ data, status }` |
| `cart` | The built-in cart — [data.md](data.md#the-cart) |
| `navigate(to)`, `toast`, `reload()` | Go, tell, load the page's data again |
| `open(id)`, `close(id?)` | Overlays |

Change state with `set`, `merge` or `setGlobal`. Only the blocks that read what changed are drawn again
([states.md](states.md#what-a-change-draws-again)), so a value changed in place shows once it's set; setting the
same object again counts as a change to all of it.

**Loader `ctx`**: `params`, `query`, `site`, `session`, `api`, `cart`.

### `start(ctx)` — when the site opens

A site script may export `start`: it runs once when the site opens, to keep a site-wide value current from a
socket, a timer or another tab, and is stopped when the site goes away. Blocks then bind to the value
(`{{ global.chat.messages }}`) and steps run the script's other exports (`{ "do": "run", "fn": "send" }`).

```js
// scripts/site.js (listed in manifest.scripts)
export function start({ setGlobal, onStop }) {
  const ws = new WebSocket("wss://live.example.com/feed")
  ws.onmessage = (e) => setGlobal("feed", JSON.parse(e.data))
  onStop(() => ws.close())
}
```

| Name | What |
| --- | --- |
| `site` | The site's values (`{{ site.* }}`) |
| `session()`, `global()` | The signed-in customer and the site-wide values, now |
| `setGlobal(key, value)` | Set a site-wide value; does nothing once the site has stopped |
| `api` | The site's API registry: `await api.call(name, { params, body })` |
| `onSession(fn)` | Called on sign-in and sign-out, in this tab or another; returns a function that stops it |
| `onStop(fn)` | Called when the site stops (its files reloaded, the renderer unmounted): close sockets, clear timers |

A start that throws (or whose promise fails) is reported in the console; the others still run. In the builder it runs
only while **Try it** is on — on the canvas a key keeps the value set in States, so the design can be tried with
example values. `StartCtx` is exported from `@synui/renderer/core`.

Scripts run in the page as blob modules (a Worker sandbox is not built yet), so the
site must live on its own domain. Checks flag a step or form naming a function the
script doesn't export.

## When code fails

One mistake never takes the site down:

- **A script that can't be read or that throws while loading** is left out, and the others still run. Its functions are
  missing, so a button that runs one does nothing. While editing, the last version that worked stays in use.
- **A block that fails while drawing** disappears on the live site; the rest of the page stays. The builder's canvas shows a
  card in its place with the reason.
- Checks names the file and line of a script the browser can't read, and Publish waits for it. The host hears of everything
  else through `onProblem`.

## Custom HTML block

`Html` renders `html` in a sandboxed iframe (`height`, `title`) — embeds, widgets.

## Code in the pages — snippets, CSS, JS, tags

Code the site puts into its pages — pasted snippets (analytics, pixels, widgets), CSS, JS, script files, meta
tags, structured data, text for crawlers, and functions that work values out — is one list of typed **code
items** in the page HTML file (`document.json`). Each is for every page or chosen paths, maybe only when a
condition holds, with API data of its own; each runs in the page's HTML (written by the host's server) or in the
browser — once, or on every page view. See [page-html.md](page-html.md).

The older `manifest.inject` snippets still work, read as `html` items (every page: `once`; chosen pages:
`visit`); the builder moves them into the file the first time you change one.
