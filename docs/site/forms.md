# Forms

A `Form` is a block that holds other blocks. Its **field blocks** are checked and sent together; any other block
(a heading between two fields, a note, a picture) can sit among them.

```json
{ "id": "order", "type": "Form", "props": { "name": "order", "columns": 2, "success": "Thanks!" },
  "on": { "submit": [ { "do": "call", "api": "orders.create", "body": "{{ values }}" } ] },
  "children": [
    { "id": "n", "type": "TextField", "props": { "name": "name", "label": "Your name", "required": true, "max": 25 } },
    { "id": "pay", "type": "ChoiceField", "props": { "name": "payment", "label": "Payment", "look": "list",
      "options": "Cash = cash\nBank transfer = bank", "default": "cash" } },
    { "id": "ref", "type": "TextField", "if": "values.payment == 'bank'",
      "props": { "name": "reference", "label": "Transfer number" } },
    { "id": "go", "type": "Button", "props": { "label": "Place order", "submit": true } }
  ] }
```

## The Form block

| Setting | What |
| --- | --- |
| `name` | Used as `{{ forms.<name>.sent }}`. Default: the block's id. |
| `on.submit` | Steps run with `{{ values }}` ([steps.md](steps.md)), or a script function's name. |
| `success`, `redirect` | What it says after sending, and where it goes. |
| `load` | `{ api, params? }` — fills the fields first (an edit form): each takes the answer's value of its name. |
| `columns` | `1` or `2`. In two, long text, addresses and `full` fields take the whole row; other blocks do too. |
| `fieldSize`, `fieldLook`, `labels` | The default look of its fields. A field may set its own size and look. |

The send button is an ordinary `Button` with `submit: true`.

## Field blocks

| Block | Its own settings |
| --- | --- |
| `TextField` | `inputType`: `text` · `email` · `phone` · `number` · `password` · `search`; `min`, `max`, `pattern` |
| `TextAreaField` | `rows`, `min`, `max` |
| `ChoiceField` | `look`: `dropdown` · `find` · `buttons` · `list`; `options` (one per line, `Label = value`); `optionsFrom`; `free` (with `find`) |
| `CheckboxField` | `default: true` ticks it |
| `AddressField` | `places`, `areaRequired`, `areaFree`, `country`, `districtLabel`, `areaLabel`, `lineLabel`, `linePlaceholder`, `lineMaxLength`, `areaMaxLength` |

Every field has `name`, `label`, `required`, `placeholder`, `help`, `default`, `full`, `fieldSize`, `fieldLook`.
For text, `max` also stops typing at that length.

`optionsFrom` is `{ api, params?, label, value }` or `{ dataset, label, value }`, naming each item's fields.
`where: { field, is }` keeps the items whose `field` equals the form's field `is` (the areas of the picked
district); picking another value there empties this one.

## What is sent

- `{{ values.* }}` is readable by every block inside the Form, so `if` works on fields and anything else.
- **A field hidden by an `if` (its own, or on a block around it) is not checked and not sent.** A field only out of
  sight — a closed tab or accordion, hidden on one screen size — still is.
- A field inside a custom block inside the Form belongs to that Form.
- A phone is sent in one spelling, a number as a number, an unticked box as `false`.

Checks report: a field outside a Form, two fields with one name (a tip when both have an `if`), a Form inside a
Form, a field in a repeated block, a Form with no send button or nothing to run, and a call that leaves out what its
endpoint requires. In the builder, **Make it from an API** builds the fields from an endpoint's body schema.

## Phone numbers

`manifest.formats.phone` (or `options.vars.formats`) sets what a phone field accepts:

| Value | Accepts | Sends |
| --- | --- | --- |
| `international` (default) | `+` and 8 to 15 digits | `+14155550132` |
| `bd` | a Bangladeshi mobile in any common spelling | `+8801XXXXXXXXX` |

Digits of any script count (`০১৭…`). Only digits, spaces, `-`, `.`, brackets and a leading `+` make a number.

## Address

`AddressField` is one value, `{ address, area, district }`. With `places` (a data set of
`{ name, division?, areas?: [] }`) the district is picked and the area offered; without it both are typed.
`areaFree: false` allows only the listed areas — a saved value that isn't listed is kept and shown.

## Data sets

Fixed lists the site carries — districts, sizes, delivery slots — one file each in `data/`: an array, or
`{ name, description, items: [...] }`. The manifest lists them (`datasets`; the builder keeps it). They're a library
kind (`kind: "data"`), and a block that names one brings it along.

## Field colours

The **field variables** set colours, edges, corners and the focus ring — the Theme's *Form fields* for every form,
a Form's Design → *Field colours* for one (`style.vars`).

| Variable | Default | What |
| --- | --- | --- |
| `--field` | `transparent` | Background. |
| `--field-hover`, `--field-focus` | follow `--field` | Background on hover / in focus. |
| `--field-fill` | 6% of the text colour | Background of the `flat` and `faded` looks. |
| `--field-text`, `--field-label` | the text colour around | Typed text; labels. |
| `--field-placeholder` | that, fainter | Hint text, a select's chevron. |
| `--field-border`, `--field-border-hover` | slate | The edge. |
| `--field-border-focus` | `var(--primary)` | The edge in focus. |
| `--field-border-width` | `1px` | |
| `--field-radius` | `--radius` less 2px | Corners. |
| `--field-ring`, `--field-ring-width` | a glow of the focus edge, `3px` | The ring in focus. |
| `--field-check`, `--field-check-mark` | brand, text on brand | A ticked checkbox. |

## Status

`{{ forms.name.submitting }}`, `{{ forms.name.sent }}`, `{{ forms.name.error }}`; `loading.forms.name` /
`failed.forms.name` while `load` runs. Fields shimmer while loading.
