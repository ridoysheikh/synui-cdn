# Checks

`lintSite(files)` (`@synui/builder`) reads every site file and returns suggestions — the
builder's Checks panel. Run it before publishing.

```ts
import { lintSite } from "@synui/builder"
const problems = lintSite(files).filter((s) => s.level === "error")
```

```ts
type Suggestion = {
  id: string
  level: "error" | "warning" | "tip"
  area: "seo" | "links" | "forms" | "logic" | "content" | "performance"
  message: string                 // a plain sentence saying what's wrong and what to do
  file?: string; route?: string; nodeId?: string
  fix?: { label: string; writes: Record<string, string> }   // one-click fix: files to write
}
```

## What it checks

| Area | Examples |
| --- | --- |
| logic | A step calls an API or shared action not in the registry, opens an id no overlay has, runs a function the script doesn't export; a value read from `global` that nothing sets; a States block without data; a Case or Slot outside its parent; an endpoint on an undefined server or auth scheme; a page or layout whose `script` is neither `false` nor a file of the site |
| links | A link or `navigate` to an address with no route; a page nothing links to; a missing not-found route; a path declared twice; a route whose page file is missing |
| forms | A field outside a Form, two fields with one name, a Form inside a Form, a field in a repeated block, a Form with no send button or nothing to run, an unknown data set, a call missing what its endpoint requires, a text field allowing more than the endpoint takes (tip) |
| content | No level-1 heading, images without alt text, an icon not saved in `icons.json`, a custom block the site doesn't have, sub-pages without a Page slot, a dynamic page that loads no data, a `class` the live site's styles don't have (in the builder with `options.release`; `lintSite(files, { classes })` with the release's class names) |
| seo | Missing or too long titles (60) and descriptions (160), duplicate titles, no share image, no `siteUrl` |
| performance | A page file over 24 KB |

The test app's `test-preview/__tests__/sites.test.ts` runs it on the demo site and every
catalog shop and fails on any error.

`lintSite(files, { serverFunctions: false })` is for a host whose server runs no `function` code items: one set to run in
the page HTML is then an error.
