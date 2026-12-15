---
name: VennDiagram
description: Venn diagram of 2 or 3 sets with circles sized by area, counts in every region, a tooltip with the members of a region, a fallback for impossible numbers, a legend that hides sets and keyboard access
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:41
updated: 2026-12-15 12:41
jcomponent: v20
---

# VennDiagram

Shows how 2 or 3 groups overlap: customers who buy on the web, in the shop and by phone; the skills of a team; the readers of two newsletters. Every set is a circle whose area is proportional to its size, and every region shows how many are in exactly those sets. It re-renders on every change of the model, and the circles move and grow from their old place to the new one.

The model is an `Object` with the sizes, or with the members:

```js
{
	sets: [{ id: 'web', name: 'Web', size: 1240 }, { id: 'shop', name: 'Shop', size: 860, color: '#6250D6' }], // color is optional
	overlaps: [
		{ sets: ['web', 'shop'], size: 310 }       // the size of the whole intersection, also for 3 sets
	]
}

{
	sets: [
		{ id: 'js', name: 'JavaScript', members: ['Ana', 'Luis', 'Marta'] },
		{ id: 'sql', name: 'SQL', members: ['Marta', 'Jon'] }
	]
}
```

- Up to 3 sets are read; a set can be a string. `overlaps` refers to the sets by their `id` (or name) and gives the size of the whole intersection: `web ∩ shop` counts also the ones that are in a third set. A missing overlap is `0`.
- With `members` the sizes and the overlaps come from the members (each one counted once) and `overlaps` is ignored; the tooltip can then list the members of each region.
- Each region shows the count of the ones that are in exactly those sets and in no other visible set (`Web ∩ Shop ∖ Phone`), the usual way to read a Venn diagram. A count that does not fit in its region is left out; it is still in the tooltip and the table.
- For 2 sets the layout is exact: the circles have the areas of the sets and the lens has the area of the overlap. For 3 sets every pair is exact on its own, and the three distances are fitted together, so the areas can be a little off when the three pairs cannot be met at once, and the region in the middle is approximate; the counts are always the real ones.
- __Impossible numbers__: when a size is `0` or negative, an overlap is bigger than a set, or the numbers give a negative region (`a ∩ b` smaller than `a ∩ b ∩ c`, for example), the circles cannot be proportional. The diagram then falls back to the classic layout of equal circles where every region is shown, and a region whose count would be negative shows `—`. The same layout is used with `proportional:false`.
- Up to 3 sets have their own colour (the first is the primary colour of the app, then orange and green from the colour-blind safe palette, with steps for dark mode) and their own outline (solid, dashed, dotted), and every circle has its name and size next to it, so they are never told apart by colour only.
- With 2 or 3 sets there is a legend; each item is a button that hides or shows its set (`aria-pressed`), and the counts follow the visible sets.
- Hovering a region outlines it and shows its name, its count and, with `list` and members, up to 8 of them (`+12` for the rest). The names of the regions use `∩` and `∖`, so they need no translation.
- The chart has one tab stop: the arrows go through the regions (the single sets first, then the overlaps), `Home`/`End` to the first and last one, `Enter`/`Space` run `click` and `Escape` hides the tooltip. A screen reader announces each region, and a hidden table has the sizes and the counts of every region.
- The empty state shows the `empty` text, so it can be translated. The label is the content of the tag, so it can contain markup and `@(...)` translations: `<ui-component name="venndiagram" path="stats.channels">@(Customers by channel)</ui-component>`.
- Numbers are formatted with `Intl.NumberFormat` in the language of the page (`<html lang>`) or the `locale` option. The animation is skipped with `prefers-reduced-motion`.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `height {Number}` the height of the chart in pixels; the circles fit the width and the height (default: `240`)
- `proportional {Boolean}` circles with areas proportional to the sizes; `false` is the classic layout of equal circles (default: `true`)
- `counts {Boolean}` shows the count in every region (default: `true`)
- `list {Boolean}` lists the members of a region in the tooltip when the sets have `members` (default: `true`)
- `legend {Boolean}` shows the legend when there are 2 or 3 sets (default: `true`)
- `format {String}` `number`, `percent` (the values are in percent, `38.4` is `38.4 %`) or `currency` (default: `number`)
- `decimals {Number}` the maximum count of decimals (default: `0`)
- `compact {Boolean}` values from 10,000 are shortened: `12.9K` (default: `true`)
- `currency {String}` the currency code for `format:currency` (default: `EUR`)
- `locale {String}` a language for the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `empty {String}` a text shown when there is no data, example: `@(No data yet)` (default: `''`)

__Callbacks__:

- `click {String}` link to a global `function(region, component)`, executed when the user clicks a region or presses `Enter`/`Space` on it; `region` is `{ sets, names, size, total, members }` where `sets` are the ids of the sets of the region, `size` the count of the region (only those sets), `total` the size of the whole intersection and `members` the members of the region or `null`

__Runtime__: jComponent v20, no dependencies.
