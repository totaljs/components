---
name: FlowChart
description: Sankey diagram of flows between steps, such as where visitors come from and where they go, or how AI agents move through a site, with bands as wide as the flows, nodes placed by iterative relaxation, a legend that hides nodes, a tooltip and keyboard access
author: Gera G. Güiles
version: 2
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-11-22 20:42
updated: 2026-12-15 12:31
jcomponent: v20
---

# FlowChart

A Sankey diagram: nodes in columns and bands between them as wide as the flow. It shows journeys (source → landing page → pricing → purchase or exit), how AI agents read a site (agent → llms.txt, MCP or HTML → answer), budgets, energy... The columns come from the links, the nodes are placed by iterative relaxation (each node moves towards the weighted centre of the nodes it is linked to, several passes in both directions, without overlapping), so the bands cross as little as possible. It re-renders on every change of the model, and nodes and bands move from where they were to their new place.

The model is an `Object` with the links, and optionally the nodes:

```js
{
	nodes: [{ id: 'gpt', name: 'ChatGPT', color: '#10A37F' }],   // optional: names and colours
	links: [{ source: 'gpt', target: 'mcp', value: 600 }, { source: 'Search', target: 'Home', value: 9200 }]
}
```

- Without `nodes`, the ids of the links are the names. `from`/`to` are accepted instead of `source`/`target`, and the model can be the `Array` of links alone.
- Links without a positive value, and links from a node to itself, are skipped. Nodes that are in no link are left out.
- __Loops__ (pairs such as Home → Blog and Blog → Home, or longer cycles): the links are taken in the order of the model, and a link whose target already reaches its source through the links taken before it closes a loop. With `loops:true` (default) it is kept as a __link back__: it does not change the columns, it leaves its source to the right, runs in a lane under the nodes and comes back into its target from the left. A link back is a lighter band with a dashed line in the middle (and `↩` in the tooltip and the table), so it is told apart without its colour. It is as wide as its value and it counts in the totals, the tooltip, the keyboard and the hidden table like any other link. Links back whose columns do not overlap share a lane. With `loops:false` it is ignored instead (not drawn and not in the totals). Put the main flows first.
- A node goes one column after the deepest node that sends to it through the links forward. With `align:justify` the nodes without outputs go to the last column, so the ends line up; `align:left` leaves them next to their source.
- The value of a node is the bigger of what comes in and what goes out; the label shows the name and the value. When the columns are close only the name is shown, and a name too long for the space is cut with `…` (the tooltip and the table always have everything).
- The nodes take the colours of a colour-blind safe palette in a fixed order (the first is the primary colour of the app); a node keeps its colour when the model changes. A band has the colour of its source. The labels have a halo, so they stay readable over the bands.
- Hovering or focusing a node highlights its flows and its neighbours and lists what comes in and its main outputs with their shares; hovering a band shows "source → target" (`↩` for a link back), the value and its share of the source.
- `legend:true` adds a legend with a button for every node: it hides or shows the node with its flows (`aria-pressed`), and the diagram is computed again without it.
- The chart has one tab stop: `←` `→` go to the nearest node of the previous or next column, `↑` `↓` through the column, `Home`/`End` to its first and last node, and a screen reader announces each node with what comes in and what goes out; `Enter`/`Space` run `click` and `Escape` hides the tooltip. A hidden table has every flow.
- The empty state shows the `empty` text, so it can be translated. The label is the content of the tag, so it can contain markup and `@(...)` translations.
- Numbers are formatted with `Intl.NumberFormat` in the language of the page (`<html lang>`) or the `locale` option. The animation is skipped with `prefers-reduced-motion`.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `height {Number}` the height of the diagram in pixels (default: `320`)
- `nodewidth {Number}` the width of the nodes in pixels (default: `12`)
- `gap {Number}` the space between the nodes of a column in pixels (default: `12`)
- `align {String}` `justify` (the nodes without outputs in the last column) or `left` (default: `justify`)
- `loops {Boolean}` keeps the links that close a loop as links back under the nodes; `false` ignores them (default: `true`)
- `legend {Boolean}` shows a legend with a button for every node that hides or shows it (default: `false`)
- `format {String}` `number` or `currency` (default: `number`)
- `decimals {Number}` the maximum count of decimals (default: `0`)
- `compact {Boolean}` values from 10,000 are shortened: `16.6K` (default: `true`)
- `currency {String}` the currency code for `format:currency` (default: `EUR`)
- `locale {String}` a language for the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `empty {String}` a text shown when there is no data, example: `@(No data yet)` (default: `''`)

__Callbacks__:

- `click {String}` link to a global `function(node, component)`, executed when the user clicks a node or presses `Enter`/`Space` on it; `node` is `{ id, name, value, inputs, outputs, item }` where `inputs` and `outputs` are the totals in and out and `item` is the node of the model

__Runtime__: jComponent v20, no dependencies.
