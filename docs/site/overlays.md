# Dialogs, sheets and menus

Dialogs and sheets are designed like any block — Radix underneath, not a fixed look.

```json
{ "id": "menuSheet", "type": "Sheet",
  "props": { "title": "Menu", "side": "left", "size": "sm", "header": "title", "closeIcon": "lucide:x",
             "scrim": "blur", "state": "menuOpen", "closeOnLink": true },
  "style": { "padding": "lg", "gap": "md", "surface": "card" },
  "on": { "link": [{ "do": "toast", "text": "Going to {{ payload.text }}" }] },
  "children": [{ "id": "nav", "type": "NavMenu", "props": { "menu": "main", "vertical": true } }] }
```

## Design

- **Design tab** (style set `overlay`): the panel's padding, gap, alignment, surface,
  text colour, border, corners, shadow, and where it sits — `position`, `anchor`, `offset`, `layer` (a panel is
  `overlay`, a header may be `popup` to stay above it) — like any block; **More styles** has the rest. Its backdrop
  follows its layer. The inner pieces are [parts](blocks.md#parts).
- **Fields**:

  | Field | Values |
  | --- | --- |
  | `size` | `sm` · `md` · `lg` · `xl` · `full` (dialog width, sheet width or height) |
  | `place` (dialog) | `center` · `top` · `bottom` |
  | `side` (sheet) | `right` · `left` · `bottom` · `top` |
  | `header` | `title` · `line` (title and a line) · `none` |
  | `close`, `closeIcon` | `icon` · `none`; any icon name |
  | `scrim` | `dim` · `dark` · `blur` · `light` · `none` |
  | `below` | The id of a block, usually the header: the panel and its backdrop start under that block's bottom edge, so it stays in view. The edge is measured while the panel is open and follows resizing, so it fits every screen. A sheet from the left or right ends at the bottom of the screen as before; from the bottom, and a dialog, only the backdrop moves. |
  | `title`, `description` | The title row's text (also read by screen readers) |

- On the canvas one shows open while it or a block inside is selected (the page behind
  stays clickable) and nothing when closed, as on the live site: pick it in Layers or under **N not shown** to open it.
  "Try it" runs it for real.

## In place: asides and the like

A sheet needn't be an overlay. `inline` makes it part of the page on every screen (`always`), from a tablet up or from
a desktop up: the same blocks, drawn where the sheet sits, as an `<aside>` (or a `nav`, `section`, `article`, `div` — `tag`).
Below that width it slides in as usual, so hide its open button on the wide screens. In place it shows no title unless
`header` is `title` or `line`; `title` is its accessible name either way. A `Section` is the other way to an aside:
its `tag` also takes `nav`, `main` and `article`.

## Opening and closing

- `open` / `close` steps by id ([steps.md](steps.md)); `CloseButton` inside; Esc; the close icon.
- A click outside closes it, unless **`keepOpen`** ("Ignore outside") — Esc and the close
  control still work.
- **`closeOnLink`** ("Links close it"): a link or button inside closes it after doing its
  own job — the phone menu, a cart's Checkout.
- A `navigate` step closes every overlay.

## Tied to a site-wide key

`state` ("Open while") names a key in `manifest.state` (the builder's + makes `<id>Open`,
false at the start). The key is true exactly while it's open:

- `{{ global.menuOpen }}` works in any condition;
- a `set` step on the key opens or closes it;
- `open` / `close` steps aimed at its id write the key.

## Events

| Event | When | `payload` |
| --- | --- | --- |
| `open` / `close` | It opened / closed | — |
| `click` | A click anywhere inside | — |
| `outside` | A click outside (also with `keepOpen`) | — |
| `link` | A link or button among its blocks | `{ text, href }` |

Dropdowns take `state` too, with `open` / `close` events; their items are `MenuItem`s.
