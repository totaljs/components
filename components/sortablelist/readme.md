---
name: SortableList
description: List reordered by dragging or with the keyboard, with spoken announcements, locked items, an optional drag handle, an item template and moves between lists of the same group
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:55
updated: 2026-12-15 13:04
jcomponent: v20
---

# SortableList

A list whose order the user changes: priorities, the steps of a process, the columns of a table, the cards of a small kanban. Items are dragged with the mouse, a finger or a pen (pointer events) or moved with the keyboard, and with the same `group` they move between lists. Unlike `movable` and `draggable`, which add HTML5 drag and drop to elements you render yourself, SortableList renders the list from its model, works with touch and the keyboard, announces every step to screen readers and writes the new order to the model.

The model is an `Array`; its order is the order of the list:

```js
[{ id: 1, name: 'Welcome screen', icon: 'ti ti-home', locked: true }, { id: 2, name: 'Checkout' }, 'A plain text item']
```

- Without a template an item shows `icon` (a Total.js icon) and `name`; a `String` or `Number` item is its own name. Every value is escaped.
- `locked: true` keeps the item at its index: it cannot be picked up, and the other items of the list move around it. It shows a lock instead of the grip and screen readers hear `lockedtext`.
- **Template**: a `<script type="text/html">` in the content of the tag is a [Tangular](https://github.com/totaljs/Tangular) template of the item: `{{ name }}` (escaped), `{{ $.index }}` (the index from 0) and `{{ $.locked }}`. A text item is `{ name: text }` in the template. The template must not contain buttons or links: the whole row is the control. The rest of the content is the label.
- On a drop, the component writes a new array (a copy, the items are the same objects) with `self.modify()` and executes `change` once. Dropping an item at its own place changes nothing. Between two lists both models change and `change` runs for each list.
- A change of the model during a move cancels the move.

__Pointer__: the row stays in the list as a dashed placeholder and a copy follows the pointer; other lists of the group are outlined while the item is over them. With `handle: true` a drag starts only on the grip, so the rest of the row can be scrolled on a touch screen and its text selected. A scrolling list (`height`) scrolls when the pointer is near its edge. `Escape` cancels.

__Keyboard__: the list is one tab stop; `ArrowUp`/`ArrowDown`, `Home` and `End` move the focus. `Space` or `Enter` picks the item up (`aria-pressed`), the arrows move it (`ArrowLeft`/`ArrowRight` to the previous or next list of the group), `Space` or `Enter` drops it and `Escape` puts it back; `Tab` cancels too. Each step is announced in an assertive live region ("Checkout picked up, position 2 of 4"). The rows have the instructions as `aria-description`.

__Configuration__:

- `label {String}` the title when the content of the tag is empty; it is the accessible name of the list and the name of the list in `movedto` (default: `''`)
- `handle {Boolean}` a drag starts only on the grip (default: `false`)
- `group {String}` lists with the same group exchange items; empty keeps the items in the list (default: `''`)
- `height {Number}` the maximum height of the list in pixels, it scrolls; `0` is no limit (default: `0`)
- `disabled {Boolean}` the list cannot be reordered and does not accept items of its group (default: `false`)
- `empty {String}` the text of an empty list (default: `No items`)
- `instructions {String}` the description of the rows for screen readers (default: `Press Space to pick up, the arrows to move, Space to drop, Escape to cancel`)
- `grabbed {String}` announced when an item is picked up, `{0}` the name, `{1}` the position, `{2}` the count (default: `{0} picked up, position {1} of {2}`)
- `moved {String}` announced after a move (default: `{0}, position {1} of {2}`)
- `movedto {String}` announced after a move to another list, `{3}` is its label (default: `{0} moved to {3}, position {1} of {2}`)
- `dropped {String}` announced after a drop (default: `{0} dropped, position {1} of {2}`)
- `cancelled {String}` announced after `Escape`, `{1}` is the original position (default: `{0} back at position {1}`)
- `lockedtext {String}` read after the name of a locked item (default: `Locked`)

__Callbacks__:

- `change {String}` link to a global `function(items, moved, component)`, executed after a drop that changed the list; `items` is the new array of this list and `moved` the item

__Runtime__: jComponent v20, no dependencies. Dark mode (`.ui-dark`), forced colours and `prefers-reduced-motion` are supported. The texts are taken from the list where the move started.
