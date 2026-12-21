---
name: WaterfallChart
description: Waterfall chart that shows how a start value becomes an end value through increases and decreases, with subtotals, totals, connectors, signed labels, a tooltip and keyboard access, updated in real time
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:23
updated: 2026-12-18 08:24
jcomponent: v20
---

# WaterfallChart

Explains how one value turns into another: from sales to profit, from last month's costs to this month's, from the visitors before to the visitors now. Every step is a floating bar that starts where the previous one ended; totals and subtotals stand on the baseline. It re-renders on every change of the model, so a live chart only needs a `SET()` with the new steps.

The model is an `Array` of items:

```js
[
	{ name: 'Sales', value: 4200, type: 'total' },   // a total with a value: the start value
	{ name: 'Costs', value: -1650 },                 // a step: a change of the running total
	{ name: 'Gross', type: 'subtotal' },             // a subtotal without a value: the sum so far
	{ name: 'Staff', value: -1100 },
	{ name: 'Other', value: 260 },
	{ name: 'Net', type: 'total' }                   // the end value
]
```

- `type` is optional: no type is a step. A `total` or `subtotal` with a `value` sets the running total to it (an opening balance), without a `value` it shows the running total. A subtotal is a lighter bar than a total.
- When the first item is a step, the chart starts at `0`. A step with no valid value keeps its place and shows `—`.
- An increase and a decrease are never told by colour alone: an increase is a solid bar, a decrease a hollow one, the labels have a `+` or `−` sign and the legend and the tooltip a `▲` or `▼`.
- With `goodup:true` increases are green and decreases orange (colours of the colour-blind safe palette of TimeChart, with their own steps for dark mode); `goodup:false` swaps the colours for costs, times and other values where less is better. The shapes stay.
- The labels on the bars are shortened (`+1.2K`) and hidden when the bars are too narrow; the tooltip always has the full change and the running total.
- The chart is focusable: the arrow keys, `Home` and `End` go through the bars and show the tooltip, a screen reader announces the change and the running total, and `Escape` hides it. A hidden table has all the items.
- The label is the content of the tag and `texts` and `empty` are texts of the configuration, so all of them can be `@(...)` translations. It redraws itself when its container changes size.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `height {Number}` height of the chart in pixels (default: `260`)
- `goodup {Boolean}` an increase is good; `false` swaps the colours (default: `true`)
- `connectors {Boolean}` dashed lines between the bars at the level of the running total (default: `true`)
- `values {Boolean}` labels with the change or the total on the bars (default: `true`)
- `legend {Boolean}` shows the legend of increase, decrease and total (default: `true`)
- `grid {Boolean}` horizontal grid lines (default: `true`)
- `min {Number}` the minimum of the y axis; empty is `0` or the lowest running total when it is negative (default: `''`)
- `max {Number}` the maximum of the y axis; empty is automatic (default: `''`)
- `format {String}` `number`, `percent` (the values are in percent, `38.4` is `38.4 %`) or `currency` (default: `number`)
- `decimals {Number}` the maximum count of decimals (default: `0`)
- `compact {Boolean}` the axis and the labels shorten big numbers (`12K`) and the tooltip shortens values from 10,000 (default: `true`)
- `currency {String}` the currency code for `format:currency` (default: `EUR`)
- `unit {String}` a unit after numbers of `format:number`, example: `visitors` (default: `''`)
- `locale {String}` a language for the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `texts {String}` the texts separated with `|`, in this order: change, increase, decrease, total (default: `Change|Increase|Decrease|Total`)
- `empty {String}` the text when there is no data (default: `No data`)

__Callbacks__:

- `click {String}` link to a global `function(item, component)`, executed when the user clicks a bar or presses `Enter`/`Space` on it; `item` is `{ index, name, type, value, start, end }`, where `type` is `step`, `subtotal` or `total` and `start` and `end` are the running totals before and after the bar

__Runtime__: jComponent v20, no dependencies.
