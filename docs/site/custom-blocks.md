# Custom blocks

Blocks saved as one — a header, a card, a sign-in form. Edit it once and every use follows.
It is the one way to reuse things in SynUI: nothing else is a separate kind.

```json
// blocks/promo-card.json   (listed in manifest.blocks as "promo-card")
{
  "name": "Promo card",
  "description": "A picture with a title and a button",
  "category": "Cards",
  "tags": ["card"],
  "settings": [
    { "name": "title", "label": "Title", "kind": "text", "default": "Season sale" },
    { "name": "image", "label": "Picture", "kind": "image" }
  ],
  "view": [
    { "id": "t", "type": "Heading", "props": { "text": "{{ props.title }}" } },
    { "id": "body", "type": "Slot" }
  ]
}
```

A `Custom` block uses it:

```json
{ "id": "sale", "type": "Custom", "props": { "block": "promo-card", "title": "Up to 40% off" },
  "children": [{ "id": "x", "type": "Text", "props": { "text": "This week only" } }] }
```

- Inside, `{{ props.x }}` reads what the use set, or the setting's `default`.
- A `Slot` block shows the blocks put inside that use.
- **`settings` are all a use can change** — the builder shows nothing else for it. Kinds: `text` · `textarea` ·
  `image` · `href` · `boolean` · `number` · `icon` · `select` (`options`: strings or `{ label, value }`) ·
  `color` · `range` (`min`, `max`, `step`) · `pick` (one record of a list endpoint `api`, shown by `labelAt`,
  kept as `valueAt`, else its `id`). `help` is a line under the setting.
- `data` loads per use; `{{ loading.name }}` / `{{ failed.name }}` as for pages.
- `tags` say what it can stand in for: **Swap** on a `header` offers other headers.
- A use with no style of its own adds no box, so its blocks sit straight in the parent.
- Field blocks inside a custom block belong to the Form around the use ([forms.md](forms.md)).

## Making one

In the builder: right-click a block → **Save as custom block**, or Add → Your blocks → **+**. **Detach** turns
one use back into plain blocks.

## What it needs

`needs` carries what the block can't work without. Adding or swapping it from a library brings in whatever the site
lacks, in one undo step. **The site's own always wins.**

| `needs.` | Brought in |
| --- | --- |
| `vars` | CSS variables it draws with, into the site's CSS file. |
| `actions`, `endpoints`, `servers` | Shared actions and the API calls they make, into the registry. |
| `state` | Page state it reads, onto the page it lands on. |
| `scripts` | Site scripts, carried in the library beside it. |
| `datasets` | Data sets it reads, carried beside it. |

## An app's own blocks

SynUI ships only general blocks. An app adds its own in one of two ways; with neither there is nothing extra.

- **Made of blocks** (the usual way): list them in a library as `kind: "block"` ([libraries.md](libraries.md)), or
  pass them to the builder — `SynUIBuilder({ blocks: [{ id: "store-questions", name: "Store questions", view: […] }] })`.
  Using one copies its file into the site, so the live site needs nothing from the app. An app that fills a block
  differently per site writes that block's file when it serves the site.
- **Made with code**, for what blocks can't do — [../host/extending.md](../host/extending.md).
