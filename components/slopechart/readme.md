---
name: SlopeChart
description: Slope chart that compares items between two or a few points in time, with labels on both sides that never overlap, up and down told apart by colour, line style and marker, an optional percentage change, a legend that hides directions, a tooltip and keyboard access
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:41
updated: 2026-12-15 12:41
jcomponent: v20
---

# SlopeChart

Compares the same items at two moments (or a few): visits by channel last year and this year, prices in January and December, the score of each team in every quarter. Every item is a line from the first column to the last one, so what went up, what went down and what changed the most is seen at once. It reads best with up to 12 items. It re-renders on every change of the model, and the lines move from their old positions to the new ones.

The model is an `Object`:

```js
{
	columns: ['2024', '2025'],                                     // or [{ id: 'jan', name: 'January' }, ...], 2 to 8
	items: [
		{ id: 'search', name: 'Search', values: [5200, 6900] },    // in the order of the columns
		{ id: 'direct', name: 'Direct', values: { 2024: 3100, 2025: 2400 }, color: '#0072B2' } // or by the id of the column; color is optional
	]
}
```

- At least 2 columns are needed (up to 8); a column can be a string. The columns are spread evenly from left to right; the middle ones have markers and no labels.
- `values` is an `Array` in the order of the columns or an `Object` keyed by the `id` of the columns. A missing value (`null`) breaks the line; an item without any value is not drawn (it is still in the table).
- The direction of an item compares its first value with its last one: up, down or the same. Up is violet with a solid line and a triangle up, down is orange with a dashed line and a triangle down, the same is grey with a dotted line and a circle, so the direction is never told by the colour only (both hues are from the colour-blind safe palette, with steps for dark mode). A `color` of the item replaces only the colour.
- The vertical scale goes from the lowest to the highest value of the visible items.
- The left labels have the name and the first value, the right labels the last value, the name and the change in percent (`change`). Labels that would overlap are pushed apart and joined to their point with a short line. When the chart is narrow, the left labels keep only the value and long names are cut with `…`.
- The legend has one button for each direction with its count; it hides or shows those items (`aria-pressed`). Its texts are the `up`, `down` and `flat` options, so they can be translated; empty, they are the arrows `↑` `↓` `→`. The legend is shown when the items go in 2 or more directions.
- Hovering a line or a label highlights the item and shows its value in every column and the change, absolute and in percent.
- The chart has one tab stop: `↑` `↓` go through the items from the top of the last column down, `←` `→` through the columns, `Home`/`End` to the first and last item, `Enter`/`Space` run `click` and `Escape` hides the tooltip. A screen reader announces each item, and a hidden table has all the values and the changes.
- The empty state shows the `empty` text, so it can be translated. The label is the content of the tag, so it can contain markup and `@(...)` translations: `<ui-component name="slopechart" path="stats.channels">@(Visits by channel)</ui-component>`.
- Numbers are formatted with `Intl.NumberFormat` in the language of the page (`<html lang>`) or the `locale` option. The change in percent is relative to the first value (with `format:percent` too) and is left out when the first value is `0`. The animation is skipped with `prefers-reduced-motion`.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `height {Number}` the height of the chart in pixels (default: `240`)
- `change {Boolean}` shows the change in percent after the right labels (default: `true`)
- `legend {Boolean}` shows the legend of the directions (default: `true`)
- `up {String}` the text of the legend for the items that went up, example: `@(Up)`; empty is `↑` (default: `''`)
- `down {String}` the text of the legend for the items that went down, example: `@(Down)`; empty is `↓` (default: `''`)
- `flat {String}` the text of the legend for the items without a change, example: `@(Same)`; empty is `→` (default: `''`)
- `format {String}` `number`, `percent` (the values are in percent, `38.4` is `38.4 %`) or `currency` (default: `number`)
- `decimals {Number}` the maximum count of decimals (default: `0`)
- `compact {Boolean}` values from 10,000 are shortened: `12.9K` (default: `true`)
- `currency {String}` the currency code for `format:currency` (default: `EUR`)
- `locale {String}` a language for the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `empty {String}` a text shown when there is no data, example: `@(No data yet)` (default: `''`)

__Callbacks__:

- `click {String}` link to a global `function(item, component)`, executed when the user clicks a line or a label or presses `Enter`/`Space` on an item; `item` is `{ id, name, values, from, to, change, percent, direction, column, item }` where `from` and `to` are the first and last values, `change` is `to - from`, `percent` the relative change (`0.12` is 12 %, `null` when `from` is `0`), `direction` is `up`, `down` or `flat`, `column` the id of the nearest column and `item` the item of the model

__Runtime__: jComponent v20, no dependencies.
