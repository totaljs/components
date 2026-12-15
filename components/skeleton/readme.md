---
name: Skeleton
description: Loading placeholders with a shimmer (text, list, card, table, avatar, form) that are shown while the data of a path is not loaded and hide themselves when it arrives
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:45
updated: 2026-12-15 11:45
jcomponent: v20
---

# Skeleton

Grey shapes with a soft shimmer that stand in for content while it loads: lines of text, a list with avatars, a card, a table, a profile or a form. Put the skeleton next to the content it replaces and bind it to the same path: it is shown while the data is not there and hides itself when it arrives.

The contract is the model at the `path`:

- `null` or `undefined`: the data is loading, the placeholder is shown.
- Any other value (an object, an array, a string, also `[]` or `''`): the data arrived, the placeholder is hidden. An empty list is a valid answer, so it is not "loading" any more.
- To show it again (a reload), set the path back to `null`.

The component does not write the model and has no callbacks.

Presets:

| Preset | Shape | Counts |
| --- | --- | --- |
| `text` | lines of text, the last one shorter | `lines` |
| `list` | rows with a round avatar and two lines | `rows` |
| `card` | an image, a title and lines | `lines` |
| `table` | a header and rows of cells | `rows`, `columns` |
| `avatar` | one round avatar with a name and a line | — |
| `form` | labels with fields and a button | `rows` |

Notes:

- The shimmer moves only when the user has not asked for reduced motion (`prefers-reduced-motion`); otherwise the shapes are still and flat.
- For screen readers the element is a `role="status"` region with `aria-busy="true"` while loading and a hidden text; the shapes are `aria-hidden`. The text is the content of the tag (`<ui-component ...>Loading orders</ui-component>`, it can contain `@(...)` translations) or `loading`. When the data arrives the text is removed and `aria-busy` is `false`.
- The width follows the parent; place it where the content will be. The colours follow dark mode.

__Configuration__:

- `preset {String}` the shape: `text`, `list`, `card`, `table`, `avatar` or `form` (default: `text`)
- `lines {Number}` the lines of `text` and `card`, from `1` to `50` (default: `3`)
- `rows {Number}` the rows of `list`, `table` and `form`, from `1` to `50` (default: `3`)
- `columns {Number}` the columns of `table`, from `1` to `12` (default: `4`)
- `loading {String}` the text for screen readers when the content of the tag is empty (default: `Loading`)

__Runtime__: jComponent v20, no dependencies.
