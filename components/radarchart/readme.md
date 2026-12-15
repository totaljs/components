---
name: RadarChart
description: Radar (spider) chart that compares several series over 3 to 24 axes, with a common or per-axis maximum, grid rings with values, a marker shape per series, a legend that hides series, a tooltip and keyboard access
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:09
updated: 2026-12-15 12:09
jcomponent: v20
---

# RadarChart

Compares a few things over the same measures: the scores of two pages (speed, accessibility, SEO...), the skills of a team, a product against its competitors, sales by channel this quarter and the last one. Every measure is an axis from the centre; every series is a polygon. It reads best with 5 to 12 axes and up to 4 or 5 series. It re-renders on every change of the model, and the polygons move from the old values to the new ones.

The model is an `Object`:

```js
{
	axes: [
		{ id: 'perf', name: 'Speed' },
		{ id: 'seo', name: 'SEO', max: 100 }           // max is optional
	],
	series: [
		{ id: 'home', name: 'Home', values: [92, 100] },                  // in the order of the axes
		{ id: 'shop', name: 'Shop', values: { perf: 64, seo: 90 }, color: '#6250D6' } // or by the id of the axis; color is optional
	]
}
```

- At least 3 axes are needed (up to 24). An axis can be a string: `axes: ['Speed', 'SEO', 'Access']`.
- `values` is an `Array` in the order of the axes or an `Object` keyed by the `id` of the axes. A missing value (`null`) has no marker and is drawn at the centre.
- The scale of an axis is its `max`, or the `max` of the configuration, or a round value over the data (`1`, `2`, `2.5` or `5` times a power of ten). Values below `0` are drawn at the centre and values over the maximum on the outer ring; the tooltip and the table always have the real value.
- The rings show their values along the first axis. When the axes have different maxima the rings show the share of each maximum (`33 %`, `67 %`...) and the tooltip shows the maximum of the axis.
- Up to 8 series have their own colour (the first is the primary colour of the app, the others a colour-blind safe palette, with steps for dark mode), their own marker shape (circle, square, triangle, diamond...) and their own line pattern, so they are never told apart by colour only. A series keeps its colour and shape when another one is hidden.
- With 2 or more series there is a legend; each item is a button that hides or shows its series (`aria-pressed`). Hovering or focusing an item highlights its series.
- Hovering near a vertex shows the axis with the values of every series, the nearest one in bold.
- The chart has one tab stop: `←` `→` go through the axes, `↑` `↓` through the series, `Home`/`End` to the first and last axis, `Enter`/`Space` run `click` and `Escape` hides the tooltip. A screen reader announces each value, and a hidden table has all of them.
- The empty state shows the `empty` text, so it can be translated. The label is the content of the tag, so it can contain markup and `@(...)` translations: `<ui-component name="radarchart" path="radar.team">@(Skills)</ui-component>`.
- Numbers are formatted with `Intl.NumberFormat` in the language of the page (`<html lang>`) or the `locale` option. The animation is skipped with `prefers-reduced-motion`.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `height {Number}` the height of the chart in pixels; the radius fits the width and the height (default: `280`)
- `max {Number}` a common maximum for the axes without their own `max`; empty is a round value over the data (default: `''`)
- `rings {Number}` the count of grid rings, from 1 to 10 (default: `4`)
- `fill {Boolean}` fills the polygons with a light colour (default: `true`)
- `legend {Boolean}` shows the legend when there are 2 or more series (default: `true`)
- `format {String}` `number`, `percent` (the values are in percent, `38.4` is `38.4 %`) or `currency` (default: `number`)
- `decimals {Number}` the maximum count of decimals (default: `0`)
- `compact {Boolean}` values from 10,000 are shortened: `12.9K` (default: `true`)
- `currency {String}` the currency code for `format:currency` (default: `EUR`)
- `locale {String}` a language for the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `empty {String}` a text shown when there is no data, example: `@(No data yet)` (default: `''`)

__Callbacks__:

- `click {String}` link to a global `function(point, component)`, executed when the user clicks a vertex or presses `Enter`/`Space` on it; `point` is `{ series, name, axis, axisname, value, max, item }` where `series` and `axis` are the ids, `max` the maximum of the axis and `item` the series of the model

__Runtime__: jComponent v20, no dependencies.
