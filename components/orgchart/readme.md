---
name: OrgChart
description: Organisation chart with cards (photo or initials, name, role, badge), a compact tidy layout, connectors, collapsible branches, pan and zoom, search and full keyboard navigation
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:51
updated: 2026-12-15 13:04
jcomponent: v20
---

# OrgChart

The chart of a company, a school, a club or a public body: who reports to whom. Every person is a card with a photo (or the initials), the name, the role and an optional badge. The layout is computed in the browser: the branches are packed as close as they fit (a tidy tree), and a person whose reports have nobody under them gets them stacked in a column, so a wide team does not make the chart wide. Branches open and close with the button under the card, and the chart can be moved, zoomed and searched.

The model is a flat `Array` of people:

```js
[
	{ id: 'ceo', name: 'Laura Gómez', role: 'CEO', avatar: '/photos/laura.jpg', badge: 'Founder', group: 'Board' },
	{ id: 'cto', parentid: 'ceo', name: 'Ivan Novak', role: 'CTO', group: 'Tech' },
	{ id: 'd1', parentid: 'cto', name: 'Ana Ruiz', role: 'Developer', group: 'Tech' }
]
```

- `id {String}` the identifier (a repeated `id` is ignored)
- `parentid {String}` the `id` of the boss; empty, unknown or a cycle makes the person a root. Several roots are shown side by side.
- `name {String}` and `role {String}` the texts of the card
- `avatar {String}` a URL of the photo (`http(s)://`, relative or `data:image/...`); without it, or when it fails to load, the initials are shown
- `badge {String}` a short text on the corner of the card, example: `New`
- `group {String}` a department: the colour of the edge of the card and of the initials (the colour-blind safe palette of the set, slot 1 is the primary colour of the app); without groups the colour comes from the name

Notes:

- The button under a card shows the count of direct reports and opens or closes the branch. The person whose branch changes stays on the same place of the screen, and the other cards move to their new places (without motion when the system asks for reduced motion). The open branches are kept by `id` when the model changes.
- Drag to move the chart, wheel or two fingers to zoom, and the buttons in the corner zoom in, zoom out and fit the whole chart. The chart fits the box until the user moves or zooms it.
- The search looks in the name, the role and the badge. The matching cards get a thick border and an underlined name; the arrows next to the search (or `Enter` and `Shift+Enter`) go through them, open their branches and move the chart to them; a screen reader hears the person and the position (`2/5`).
- The chart is an ARIA `tree` with one tab stop: `↑` goes to the boss, `↓` to the first report (it opens the branch), `←`/`→` to the previous and next colleague, `Home` to the first root, `End` to the last colleague, `Space` opens or closes the branch, `Enter` runs `click`, `+`/`-` zoom and `0` fits. The focused card is moved into view. Cards have `aria-level`, `aria-posinset`, `aria-setsize` and `aria-expanded`.
- The label is the content of the tag, so it can contain markup and `@(...)` translations; it is the accessible name of the tree too. The texts of the buttons are configuration keys.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `height {Number}` the height of the chart in pixels, minimum `160` (default: `420`)
- `expand {Number}` the count of levels open at the start, `99` opens everything (default: `2`)
- `stack {Number}` a person with at least this count of reports who have nobody under them gets them stacked in a column; `0` never stacks (default: `3`)
- `search {String}` the placeholder of the search, example: `Search people`; empty hides the search (default: `''`)
- `zoom {Boolean}` zoom with the wheel, two fingers and the buttons (default: `true`)
- `zoomin {String}` the accessible name of the zoom in button (default: `Zoom in`)
- `zoomout {String}` the accessible name of the zoom out button (default: `Zoom out`)
- `fit {String}` the accessible name of the button that fits the chart (default: `Fit`)
- `prev {String}` the accessible name of the button to the previous result of the search (default: `Previous`)
- `next {String}` the accessible name of the button to the next result of the search (default: `Next`)

__Callbacks__:

- `click {String}` link to a global `function(person, component)`, executed when the user clicks a card or presses `Enter` on it; `person` is the item of the model

__Methods__:

- `SETTER('orgchart/fit')` fits the whole chart in the box
- `SETTER('orgchart/show', id)` opens the branch of the person, moves the chart to the card and makes it the focused card

__Runtime__: jComponent v20, no dependencies.
