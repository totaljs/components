---
name: BoxPlot
description: Box plot to compare how values are spread in several groups, from raw values or given five numbers, with Tukey whiskers, outliers, the mean, jittered points, a tooltip and keyboard access, updated in real time
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:23
updated: 2026-12-18 08:24
jcomponent: v20
---

# BoxPlot

Compares the spread of values between groups: load times by page, order values by country, salaries by team, response times by endpoint. Each group is one box from the first to the third quartile with a line at the median, whiskers to the last values inside the fences and the values beyond them as outliers. It re-renders on every change of the model, so a live chart only needs a `SET()` with the new values.

The model is an `Array` of groups. A group has raw values, or its five numbers already computed:

```js
[
	{ name: 'Home', values: [1.2, 1.6, 0.9, 2.4, ...] },                 // raw values
	{ name: 'Design', min: 26000, q1: 31000, median: 35500, q3: 41000, max: 52000,
		mean: 36900, n: 9, outliers: [64000], color: '#6250D6' }      // given numbers
]
```

- Quartiles of raw values use linear interpolation between the closest ranks (R type 7, the same as Excel `QUARTILE.INC`).
- Whiskers follow Tukey: they end at the last value within `whisker` × IQR (the height of the box) of the box; the values beyond are outliers, drawn as hollow circles. `whisker:0` draws the whiskers to the minimum and the maximum and shows no outliers.
- With given numbers, `min` and `max` are the ends of the whiskers; `mean`, `n` (the count of values), `outliers` and `color` are optional. A group with no valid values keeps its place and shows `—`.
- The mean is a diamond and the median a thick line, so they are told apart by shape. `points:true` adds the values inside the whiskers as jittered dots (up to 600 per group, evenly sampled); their place is stable between redraws.
- Up to 8 groups take the colour-blind safe palette of TimeChart (the first one the primary colour of the app); a group keeps its colour by position. The palette has its own steps for dark mode.
- The chart is focusable: the arrow keys, `Home` and `End` go through the groups and show the tooltip, a screen reader announces the median, the quartiles, the extremes, the mean, the outliers and the count, and `Escape` hides it. A hidden table has all the numbers.
- The label is the content of the tag and `texts` and `empty` are texts of the configuration, so all of them can be `@(...)` translations. It redraws itself when its container changes size.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `height {Number}` height of the chart in pixels (default: `240`)
- `horizontal {Boolean}` horizontal boxes with the names on the left (default: `false`)
- `whisker {Number}` the fences in times the IQR; `0` draws the whiskers to the minimum and the maximum (default: `1.5`)
- `mean {Boolean}` shows the mean as a diamond (default: `true`)
- `points {Boolean}` shows the raw values as jittered dots (default: `false`)
- `grid {Boolean}` grid lines (default: `true`)
- `min {Number}` the start of the value axis; empty is automatic (default: `''`)
- `max {Number}` the end of the value axis; empty is automatic (default: `''`)
- `format {String}` `number`, `percent` (the values are in percent, `38.4` is `38.4 %`), `currency` or `duration` (the values are in seconds) (default: `number`)
- `decimals {Number}` the maximum count of decimals (default: `0`)
- `compact {Boolean}` the axis shortens big numbers (`12K`) and the tooltip shortens values from 10,000 (default: `true`)
- `currency {String}` the currency code for `format:currency` (default: `EUR`)
- `unit {String}` a unit after numbers of `format:number`, example: `ms` (default: `''`)
- `locale {String}` a language for the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `texts {String}` the names of the numbers separated with `|`, in this order: count, minimum, Q1, median, Q3, maximum, mean, outliers (default: `Count|Minimum|Q1|Median|Q3|Maximum|Mean|Outliers`)
- `empty {String}` the text when there is no data (default: `No data`)

__Callbacks__:

- `click {String}` link to a global `function(group, component)`, executed when the user clicks a group or presses `Enter`/`Space` on it; `group` is `{ index, name, n, min, low, q1, median, q3, high, max, mean, outliers }`, where `low` and `high` are the ends of the whiskers

__Runtime__: jComponent v20, no dependencies.
