---
name: ChordChart
description: Chord diagram of the flows between groups in a circle, such as moves between teams, trade between regions or visits between pages, with arcs sized by what each group sends, directed ribbons, a legend that hides groups, a tooltip with both directions and keyboard access
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:41
updated: 2026-12-15 12:41
jcomponent: v20
---

# ChordChart

Shows how much flows between a few groups and in which direction: people who move between teams, trade between regions, visitors who go from one page to another, money between accounts. Every group is an arc around the circle; every pair of groups with a flow is a ribbon between their arcs. It reads best with 3 to 12 groups. It re-renders on every change of the model, and the arcs and ribbons move from the old sizes to the new ones.

The model is an `Object` with the groups and a matrix, or with a list of links:

```js
{
	groups: [{ id: 'web', name: 'Web' }, { id: 'app', name: 'App', color: '#6250D6' }], // color is optional
	matrix: [
		[2, 5],    // web → web, web → app
		[4, 1]     // app → web, app → app
	]
}

{
	groups: ['Europe', 'Asia'],                          // optional with links
	links: [{ from: 'Europe', to: 'Asia', value: 410 }, { from: 'Asia', to: 'Europe', value: 620 }]
}
```

- `matrix[i][j]` is the flow from the group `i` to the group `j`, in the order of `groups`. A group can be a string. With `links`, `from` and `to` are the `id` (or the name) of a group; a group that is not in `groups` is added in the order it appears. Links between the same groups are added up. Values that are not positive numbers are ignored.
- The flows are directed. The arc of a group is what it sends (the sum of its row). A ribbon joins two groups and its width at each end is what that group sends to the other one, so a flow that only goes one way ends in a point. A ribbon takes the colour of the group that sends more. A flow from a group to itself is a loop on its own arc.
- The ribbons are ordered inside each arc so they cross as little as possible. The names go outside of the arcs; a name that has no room or would cover another one is left out (it is still in the legend, the tooltip and the table).
- Up to 8 groups have their own colour (the first is the primary colour of the app, the others a colour-blind safe palette, with steps for dark mode). Groups are named on the chart, in the legend and in the tooltip, so they are never told apart by colour only.
- With 2 or more groups there is a legend; each item is a button that hides or shows its group with all its flows (`aria-pressed`). Hovering or focusing an item highlights the group and its ribbons.
- Hovering a group fades the rest and shows what it sends (`Web →`) and what it receives (`→ Web`). Hovering a ribbon shows both directions: `Web → App: 5` and `App → Web: 4`.
- The chart has one tab stop: `←` `→` go through the groups, `↓` `↑` through the ribbons of the group (the biggest first), `Home`/`End` to the first and last group, `Enter`/`Space` run `click` and `Escape` hides the tooltip. A screen reader announces each group and ribbon, and a hidden table has the whole matrix.
- The empty state shows the `empty` text, so it can be translated. The label is the content of the tag, so it can contain markup and `@(...)` translations: `<ui-component name="chordchart" path="stats.moves">@(Moves)</ui-component>`.
- Numbers are formatted with `Intl.NumberFormat` in the language of the page (`<html lang>`) or the `locale` option. The animation is skipped with `prefers-reduced-motion`.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `height {Number}` the height of the chart in pixels; the circle fits the width and the height (default: `260`)
- `legend {Boolean}` shows the legend when there are 2 or more groups (default: `true`)
- `format {String}` `number`, `percent` (the values are in percent, `38.4` is `38.4 %`) or `currency` (default: `number`)
- `decimals {Number}` the maximum count of decimals (default: `0`)
- `compact {Boolean}` values from 10,000 are shortened: `12.9K` (default: `true`)
- `currency {String}` the currency code for `format:currency` (default: `EUR`)
- `locale {String}` a language for the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `empty {String}` a text shown when there is no data, example: `@(No data yet)` (default: `''`)

__Callbacks__:

- `click {String}` link to a global `function(target, component)`, executed when the user clicks a group or a ribbon or presses `Enter`/`Space` on it; `target` is `{ type: 'group', id, name, sent, received, item }` for a group (`item` is the group of the model) or `{ type: 'flow', from, to, fromname, toname, value, back }` for a ribbon (`value` is the flow from `from` to `to`, `back` the other way)

__Runtime__: jComponent v20, no dependencies.
