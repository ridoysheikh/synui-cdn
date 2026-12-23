# Extending — your own blocks

`defineBlock` registers a block kind. Once registered it renders in sites, appears in
the builder's Add panel with its fields, style controls and events, and is described
in `blockCatalog()`.

```tsx
import { defineBlock } from "@synui/renderer"

defineBlock<{ text?: string; tone?: string }>({
  type: "Notice",
  label: "Notice",
  kind: "Text",
  description: "A one-line notice, like “Free delivery in Dhaka today”.",
  style: "text",
  events: ["click"],
  fields: [
    { name: "text", label: "Says", kind: "text" },
    { name: "tone", label: "Tone", kind: "select", options: ["info", "sale"], optionLabels: { info: "Info", sale: "Sale" } },
  ],
  create: () => ({ props: { text: "Free delivery today", tone: "info" } }),
  render: ({ props, className, attrs, on }) => (
    <p className={className} {...attrs} onClick={() => on.click?.()}>{props.text}</p>
  ),
})
```

Register blocks before the first render (import the file at your entry) — in the site
**and** in the app hosting the builder, so the canvas knows them too. Ship custom blocks as
their own module importing only `@synui/renderer`.

SynUI's own blocks are loaded when a page uses them, so `getBlock("Button")` answers only after that:
`await loadBlocks(["Button"])` (or `loadAllBlocks()`) first. A block you define keeps its name — SynUI's own never
replaces it, whenever its code arrives.

## `BlockDef`

| Field | What |
| --- | --- |
| `type` | Unique name, written in site files (`"type": "Notice"`). |
| `label`, `description` | Plain words for people and AI: what it shows or does. |
| `kind` | One of `BLOCK_KINDS`: Layout, Text, Media, Actions, List, Data, Form, Overlay, Navigation, Commerce, Embed. |
| `fields` | `FieldSpec[]` — the Content tab; one with `group` is a part of the block's design and shows under Design in a section of that name. |
| `field` | `(props) => FormField \| null` — makes it a field: the Form around it checks and sends it. |
| `style` | The style set it offers: `section`, `stack`, `grid`, `box`, `list`, `panel`, `form`, `carousel`, `marquee`, `text`, `media`, `action`, `nav`, `card`, `price`, `icon`, `overlay`, `spacer`, `divider`, `none`. Only those controls show. |
| `container` | Holds child blocks (rendered as `children`). |
| `inner` | Its children sit in an inner element: layout settings go there (`innerClass`). |
| `events`, `eventLabels` | Events it fires, and their plain names ("When it opens"). |
| `data` | Can load its own data (default yes). |
| `reads` | `(props) => string[]` — what it reads from `scope` besides the bindings in its settings (see below). |
| `create` | Starting props / style / children when added. |
| `render` | The component. |

## `FieldSpec`

`{ name, label, kind, options?, optionLabels?, placeholder?, help?, when?, advanced?, logic? }`

`kind`: `text`, `textarea`, `number`, `select`, `boolean`, `image`, `href`, `icon`,
`nav`, `binding`, `code`, `api`, `params`, `block`, `data`, `state`, `source`, `dataset`.
`group: "Old price"` puts a look setting under Design, in that part's section.
`when: { field, is?, set? }` shows a field only when another one has one of those values (or is set).
`advanced: true` keeps a rarely changed field under the Content tab's **More options** until it's set.
`logic: true` marks a select, switch or number that changes what the block does (a data source, a range, site-wide
state), so it stays as it is inside a [locked part](../site/locked.md); look settings leave it out.

## `BlockRenderProps`

| Prop | What |
| --- | --- |
| `props` | The node's props, bindings already resolved. |
| `className` | Classes from its style settings and `class` — put on the root. |
| `attrs` | Spread on the root: editing hooks (`data-syn-node`) and its own colours. |
| `innerClass` | For `inner` blocks: the layout classes for the inner element. |
| `on` | `event → (payload?) => void`, running the node's steps. |
| `children` | Rendered child blocks (containers). |
| `scope` | Everything bindings can read (`product`, `item`, `global`…). |
| `node` | The raw node. |

Hooks: `useRevealed(id)` (is this block being worked on?), `useRuntime()` (site, `api`, `cart`, `editing`, state sites) and `usePage()` (the
page's forms, components and `run(steps)`). `NodeList` / `NodeView` render child nodes
with another scope (how List and Carousel repeat).

## When it's drawn again

A change draws again only the blocks that read it, and the blocks around them. SynUI sees the `{{ }}` bindings in a
block's settings, but not what your code takes from `scope`, so **a block of your own is drawn again on every change**
until it says what it reads:

```tsx
defineBlock<{ key?: string }>({
  type: "StockBadge", /* … */
  reads: (props) => [`global.${props.key}`, "cart.count"],   // () => [] when it reads only its settings
  render: ({ scope, props }) => …,
})
```

`props` are the settings as written, so a path built from a binding (`"{{ item.id }}"`) counts as unknown. Say
`reads` only when it's complete: a path left out leaves the block showing an old value.

## Rules a block follows

- No markup from data: text is text, icons are CSS masks, custom HTML goes through the `Html` block.
- Draw the same on the canvas as on the live site. `editing` only holds things still: no autoplay, no navigation. To
  open something up or show a placeholder while it is worked on, ask `useRevealed(node.id)` (true while the block, or one
  inside it, is selected; always false on a live site).
- Respect `prefers-reduced-motion`.
- Classes from style settings must exist in the CSS: use the style system, or add your
  classes to the host's Tailwind build.

## A field made with code

Give the block `field`, and read and write its value with `useFormField`:

```tsx
defineBlock<{ name?: string; label?: string }>({
  type: "StarsField", label: "Stars", kind: "Form", description: "Pick 1 to 5 stars.", style: "field",
  fields: [{ name: "name", label: "Sent as", kind: "text", logic: true }, { name: "label", label: "Label", kind: "text" }],
  field: (p) => ({ name: String(p.name ?? ""), label: String(p.label ?? "Rating"), type: "number", required: true }),
  render: function Stars({ props, className, attrs }) {
    const { value, error, set } = useFormField(String(props.name))
    return (
      <div {...attrs} data-syn-field={props.name} className={className}>
        {[1, 2, 3, 4, 5].map((n) => <button type="button" key={n} onClick={() => set(n)}>{Number(value) >= n ? "★" : "☆"}</button>)}
        {error ? <p>{error}</p> : null}
      </div>
    )
  },
})
```

`field` may also return `check: (value) => string | null` for its own rule.

## On a plain page (the CDN script)

`SynUI.defineBlock`, `SynUI.React` (use it — never a second copy), `SynUI.useFormField`, `SynUI.useForm`,
`SynUI.useRuntime`, `SynUI.usePage` and `SynUI.useRevealed` are on the script. Register in a script after `synui.js`; a `#syn-boot`
page waits for it.

A site using a code block that isn't loaded shows nothing there on the live site; the builder says which is unknown.
