---
name: Sunburst
description: Sunburst chart of a hierarchy as rings, such as visits by section and page or costs by department, with zoom into a segment, a breadcrumb and a centre to go back, labels when they fit, a legend that hides branches, a tooltip and keyboard access
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:15
updated: 2026-12-15 12:15
jcomponent: v20
---

# Sunburst

Shows a hierarchy as rings around a centre: the first level is the inner ring, its children the next one, and so on. Every segment takes an angle proportional to its value, so the parts of every level can be compared at a glance: visits by section and by page, costs by department and team, disk use by folder. Clicking a segment with children zooms into it (it becomes the centre); the centre and the breadcrumb go back. It re-renders on every change of the model, the segments move from their old angles to the new ones, and the zoom is kept when the same groups still exist.

The model is a tree, or an `Array` of nodes for the first level:

```js
{
	name: 'Total',
	children: [
		{ name: 'Staff', children: [{ name: 'Engineering', value: 257000 }, { name: 'Support', value: 44000 }] },
		{ name: 'Cloud', value: 53000 }
	]
}
```

- The value of a node with children is the sum of its children (its own `value` is ignored); nodes without a positive value are skipped. Up to 12 levels are read.
- The rings show `depth` levels below the centre; zoom in to see deeper ones.
- The branches of the first level take the colours of a colour-blind safe palette in the order of the model (the first is the primary colour of the app, with steps for dark mode); their children are lighter shades of the branch, and neighbours alternate a little so they stay apart. The labels are white or near-black, whichever has more contrast, also after switching the theme.
- A segment shows its name when it fits: along the radius in a narrow segment, along the ring in a wide one, cut with `…` when it is a bit too long. Names that do not fit are in the tooltip and the table, so nothing depends on the colour only.
- The centre shows the total and the name of the current node; when zoomed in, clicking it goes one level up.
- The legend lists the branches of the first level with their values; each item is a button that hides or shows the branch (`aria-pressed`), and the total follows.
- Hovering or focusing a segment highlights it with its parents and shows its path, value, share of the centre and share of its parent.
- The chart has one tab stop: `←` `→` go around the ring through the segments of the same parent, `↓` out to the first child, `↑` in to the parent, `Home`/`End` to the first and last sibling, `Enter`/`Space` zoom into a segment with children or run `click` for one without, `Escape`/`Backspace` go one level up. A screen reader announces every segment and every zoom, and a hidden table has the whole tree of the current view with the shares.
- The empty state shows the `empty` text, so it can be translated. The label is the content of the tag, so it can contain markup and `@(...)` translations.
- Numbers are formatted with `Intl.NumberFormat` in the language of the page (`<html lang>`) or the `locale` option. The animation is skipped with `prefers-reduced-motion`.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `size {Number}` the diameter of the chart in pixels (default: `260`)
- `depth {Number}` the count of rings shown at once, from 1 to 8 (default: `3`)
- `legend {Boolean}` shows the legend with the branches of the first level (default: `true`)
- `format {String}` `number` or `currency` (default: `number`)
- `decimals {Number}` the maximum count of decimals (default: `0`)
- `compact {Boolean}` values from 10,000 are shortened: `33.4K` (default: `true`)
- `currency {String}` the currency code for `format:currency` (default: `EUR`)
- `locale {String}` a language for the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `empty {String}` a text shown when there is no data, example: `@(No data yet)` (default: `''`)

__Callbacks__:

- `click {String}` link to a global `function(node, component)`, executed when the user clicks a segment without children (or presses `Enter`/`Space` on it); `node` is `{ name, value, path, item }` where `path` is the array of names from the root and `item` the node of the model

__Runtime__: jComponent v20, no dependencies.
