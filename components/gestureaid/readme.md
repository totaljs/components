---
name: GestureAid
description: Button alternatives for dragging and other hard gestures, a Move menu on every draggable item and a pan and zoom pad for maps and canvases
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-18 07:53
updated: 2026-12-18 07:53
jcomponent: v20
---

# GestureAid

Everything that needs a drag, a swipe or a pinch also needs a way with single taps or clicks (WCAG 2.2 [2.5.1 Pointer Gestures](https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures) and [2.5.7 Dragging Movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements)). People with a tremor, a head pointer, a switch or one finger on a phone cannot hold and move at the same time. GestureAid adds those single-pointer ways next to the drag library you already use. It has two modes, one per instance; the component has no model.

## mode:move — a Move menu on every item

Every element that matches `target` gets a small Move button (`aria-haspopup="menu"`, named `Move <item>`). It opens a menu with the possible moves of that item:

- `Move up`, `Move down`, `Move to top`, `Move to bottom` inside its list (only the moves that change something),
- `Move to <list>` for every other list that matches `lists` (the item goes to the end of that list).

The item is named by its `aria-label`, `data-name` or its text; a list by its `aria-label`, `aria-labelledby`, `data-name`, or its number.

The move itself belongs to the application: GestureAid calls the global function linked in `move` as `move(item, to, index, component)`:

- `item` the element of the item, `to` the element of the destination list (the same list for up and down), `index` the final position of the item in that list, counted from `0` among the items of the list after the move.
- The function changes the model and renders (or moves the element); it can return `false` when the move is not allowed, then screen readers hear `failed`.
- Without a function, GestureAid moves the element in the DOM itself, which is enough for static lists.

After the move the result is announced ("Fix login bug moved to Done, position 2 of 3") and the focus goes back to the Move button of the same item, also when the application renders the list again: the item is found by the attribute in `key` (`data-id`). Items rendered later get their button automatically (a `MutationObserver`).

Keyboard and screen readers: the Move button is a real button (`Enter`, `Space`; `ArrowDown` opens on the first move, `ArrowUp` on the last); in the menu (`role="menu"`) the arrows, `Home` and `End` move, `Enter` chooses, `Escape` and `Tab` close it and return the focus to the button. A press on the Move button never reaches the pointer listeners of its item, so it does not start a drag. The button is 32 px with a mouse and 44 px on touch screens.

```html
<ui-component name="gestureaid" config="mode:move;target:.card;lists:.cards;move:oncardmove"></ui-component>

<script>
	function oncardmove(item, to, index, component) {
		// e.g. find the card in the model by item.getAttribute('data-id'),
		// remove it from its column, insert it at "index" of the column of "to" and SET() both
	}
</script>
```

### With SortableList

SortableList already has its own keyboard moves (`Space` picks up, the arrows move). GestureAid adds what is left: a way with one tap or one click, for touch screens, head pointers and DwellClick users who cannot drag. The rows of SortableList are the control themselves (no buttons inside), so the Move button goes in the `<li>`, next to the row:

```html
<ui-component name="sortablelist" path="board.todo" config="group:board" aria-label="To do">To do</ui-component>
<ui-component name="sortablelist" path="board.done" config="group:board" aria-label="Done">Done</ui-component>
<ui-component name="gestureaid" config="mode:move;target:.ui-sortablelist-item;lists:ui-component[name='sortablelist'];key:;move:onsortmove"></ui-component>

<script>
	function onsortmove(item, to, index, component) {
		var from = item.closest('ui-component').getAttribute('path');
		var path = to.getAttribute('path');
		var source = GET(from).slice();
		var moved = source.splice(+item.getAttribute('data-index'), 1)[0];
		var target = from === path ? source : GET(path).slice();
		target.splice(index, 0, moved);
		SET(from, source);
		from !== path && SET(path, target);
	}
</script>
```

(`key:` is empty because SortableList renders the rows again with new indexes: the focus then goes to the list.)

## mode:pad — a pan and zoom pad

A small pad with four arrows and, for `keys` and `exec`, zoom in and out. A tap is one step; holding a button repeats the step (holding is only faster, never needed). The pad is a group named by the content of the tag; every button is 44 px with an accessible name.

`action` chooses what a step does:

- `scroll` scrolls the element `target` (or the page when empty) by `step` px; at the end screen readers hear `edge`. The zoom buttons are hidden.
- `keys` sends the keys of the step (`ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`, `+`, `-`) as `keydown` and `keyup` to `target`, as if it had the focus. Any widget that moves with the keyboard works without code, for example the map of **OsmMap** (its arrows pan by 80 px, `+` and `-` zoom): `target:.ui-osmmap-viewport`. With two maps on the page, give the map a class and use `target:.shopsmap .ui-osmmap-viewport`.
- `exec` calls the global function in `exec` as `function(direction, step, component)`; `direction` is `up`, `down`, `left`, `right`, `in` or `out`. Use it for canvases and your own engines.

```html
<ui-component name="osmmap" path="shops" class="shopsmap">Our shops</ui-component>
<ui-component name="gestureaid" config="mode:pad;target:.shopsmap .ui-osmmap-viewport;action:keys">Move the map</ui-component>
```

__Configuration__:

- `mode {String}` `move` adds Move menus to the items, `pad` shows the pad (default: `move`)
- `label {String}` the name of the pad when the tag has no content (default: `''`)
- `target {String}` CSS selector: the draggable items (`move`), the element to scroll or to send the keys to (`pad`) (default: `''`)
- `lists {String}` CSS selector of the lists the items move between; empty moves only inside the parent element (default: `''`)
- `place {String}` where the Move button goes in the item: `append` or `prepend` (default: `append`)
- `key {String}` the attribute that identifies an item after the application renders it again (default: `data-id`)
- `move {String}` link to a global `function(item, to, index, component)` that moves the item; empty moves the element in the DOM (default: `''`)
- `icon {String}` Total.js icon of the Move button (default: `ti ti-sort`)
- `movelabel {String}` the accessible name of the Move button, `{0}` is the item (default: `Move {0}`)
- `up {String}` menu text (default: `Move up`)
- `down {String}` menu text (default: `Move down`)
- `first {String}` menu text (default: `Move to top`)
- `last {String}` menu text (default: `Move to bottom`)
- `to {String}` menu text, `{0}` is the list (default: `Move to {0}`)
- `moved {String}` announced after a move in the same list: `{0}` item, `{1}` position, `{2}` count (default: `{0} moved to position {1} of {2}`)
- `movedto {String}` announced after a move to another list, `{3}` is the list (default: `{0} moved to {3}, position {1} of {2}`)
- `failed {String}` announced when `move` returns `false` or there is nowhere to move (default: `{0} could not be moved`)
- `action {String}` what the pad does: `scroll`, `keys` or `exec` (default: `scroll`)
- `step {Number}` px of a scroll step; also passed to `exec` (default: `80`)
- `zoom {Boolean}` shows zoom in and out with `keys` and `exec` (default: `true`)
- `exec {String}` link to a global `function(direction, step, component)` for `action:exec` (default: `''`)
- `panup {String}` the name of the up button (default: `Up`)
- `pandown {String}` the name of the down button (default: `Down`)
- `panleft {String}` the name of the left button (default: `Left`)
- `panright {String}` the name of the right button (default: `Right`)
- `zoomin {String}` the name of the zoom in button (default: `Zoom in`)
- `zoomout {String}` the name of the zoom out button (default: `Zoom out`)
- `edge {String}` announced when a scroll cannot go further (default: `Edge reached`)

__Good to know__:

- Announcements go through the Announcer component (`ANNOUNCE`) when it is on the page, through an own polite live region otherwise.
- Keep your drag and drop for those who can use it; GestureAid is the alternative, not a replacement. The demo keeps the drag and drop of the browser next to the Move menus.
- Several instances are independent: each one owns its Move buttons (`data-owner`) and its menu.
- `keys` sends synthetic events: they reach `keydown` listeners, but the browser does not scroll or type with them.
- The configuration can be changed in runtime: `SETTER('gestureaid/reconfigure', 'step:120')` (with several instances use `$id`).
- Dark mode (`.ui-dark`), `forced-colors`, 44 px targets on touch screens; smooth scrolling is off with `prefers-reduced-motion`.
- jComponent v20, no dependencies.
