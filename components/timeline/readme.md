---
name: Timeline
description: Vertical activity timeline grouped by day, with sticky day headers, relative times in the language of the page, typed icons told by shape and colour, a compact mode and live updates
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:30
updated: 2026-12-15 11:30
jcomponent: v20
---

# Timeline

The history of something: deploys, the steps of an order, the changes of a document, incidents. The items are grouped by day under sticky headers ("Today", "Yesterday", "Monday, 7 December"), recent items show a relative time ("now", "5 min. ago") and older ones the time of the day. The relative times are updated every 30 seconds and the headers after midnight.

The model is an `Array` of items, in any order (the component sorts them by `date`):

```js
[{ id: 1, date: new Date(), title: 'Deployed v2.14.0', body: 'Production, 3 servers', type: 'success', user: 'Lucía', icon: 'ti ti-rocket' }]
```

- `id` keeps the identity of an item between updates. Only new or changed items are created, the others keep their element (and the focus), so pushing an item into the model and `SET()`ting it again is cheap. New items slide in (not with `prefers-reduced-motion`).
- `date` is a `Date`, a timestamp or an ISO string; `title` is required, `body` (line breaks are kept) and `user` are optional.
- `type` is `info`, `success`, `warning` or `error`. Each type has its own colour **and** shape of the node (circle, rounded square, diamond, octagon) and a default glyph, so it is not told by colour only; screen readers hear the name of the type from `types`. Without a type the node is a small grey dot. `icon` (a Total.js icon) replaces the glyph.
- Every value of the model is escaped.
- With `click` every item is a button: `Enter`/`Space` runs it and the arrows, `Home` and `End` move between items.
- The dates are formatted with `Intl` in the language of the page (`<html lang>`) or `locale`.
- The label is the content of the tag, so it can contain markup and `@(...)` translations; it is also the accessible name of the list.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `newest {Boolean}` the newest item first; `false` is the oldest first (default: `true`)
- `compact {Boolean}` one line per item, without `body` and `user` (default: `false`)
- `height {Number}` the maximum height in pixels, the list scrolls and the day headers stick; `0` is no limit (default: `0`)
- `locale {String}` a language for the dates, example: `es-ES`; empty is the language of the page (default: `''`)
- `types {String}` the names of the types `info,success,warning,error` for screen readers, separated by commas (default: `Info,Success,Warning,Error`)
- `empty {String}` the text when there are no items (default: `No activity yet`)

__Callbacks__:

- `click {String}` link to a global `function(item, component)`, executed when the user clicks an item; `item` is the item of the model

__Runtime__: jComponent v20, no dependencies.
