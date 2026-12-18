---
name: FocusTrap
description: Keeps the keyboard focus inside a modal, a side menu or a panel while it is open and gives it back when it closes
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-17 11:52
updated: 2026-12-18 08:25
jcomponent: v20
---

# FocusTrap

Keeps the keyboard focus inside a container while it is active: `Tab` on the last element goes to the first one and `Shift+Tab` on the first goes to the last. When it is deactivated, the focus goes back to the element that had it before. Use it for custom modals, side menus, drawers and full screen panels (a native `<dialog>` opened with `showModal()` does not need it).

The model is a `Boolean`: `true` activates the trap, `false` (or empty) deactivates it. Bind it to the same path that shows the modal, for example `path="ui.modal"` together with `<ui-bind path="ui.modal" config="show:value">`.

The container is the component element, so the component wraps the content:

```html
<ui-component name="focustrap" path="ui.modal" config="target:.modal;inert:true;escape:true">
	<ui-bind path="ui.modal" config="show:value" class="block">
		<div class="overlay">
			<div class="modal" role="dialog" aria-modal="true" aria-label="Rename file">...</div>
		</div>
	</ui-bind>
</ui-component>
```

or `target` points to an element elsewhere in the page (a side menu): `<ui-component name="focustrap" path="ui.menu" config="target:.menu;inert:true;escape:true;outside:true"></ui-component>`.

- On activation the focus goes to the element of `initial`, else to the first element with `autofocus`, else to the first element in the tab order, else to the container itself (it gets `tabindex="-1"` for that and loses it again on deactivation). If the focus is already inside, it stays where it is.
- The tab order is read on every key press, so elements added, removed, hidden (`display: none`, `visibility: hidden`, a closed `<details>`), disabled (also inside a disabled `<fieldset>`) or `inert` are handled. Positive `tabindex` goes first, and only the checked radio of a group (or the first one) is counted.
- If the focused element is removed, disabled or hidden, the focus goes to the first element.
- If the focus leaves the container in any other way (a click on the page, `Tab` out of an `<iframe>` inside the container, a script), it is brought back: to the last focused element after a click, otherwise to the first or the last element depending on the direction.
- Nested traps: every active trap goes on a stack and only the top one reacts. When the top one is deactivated, the one below works again and the focus goes back to the element that opened the top one.
- A native modal `<dialog>` opened over the trap (for example `j-ShortcutsHelp`) keeps the keyboard until it closes.
- The container gets the class `ui-focustrap-active` while the trap is active.

__Configuration__:

- `target {String}` a CSS selector of the container, searched inside the component first and then in the whole page, at the moment of the activation; empty is the component element (default: `''`)
- `initial {String}` a CSS selector of the element that gets the focus first, inside the container (default: `''`)
- `inert {Boolean}` makes the rest of the page `inert` while the trap is active: the siblings of the container and of each of its parents up to `<body>`. Elements that were already `inert` are left alone, and only the attributes added by the trap are removed at the end (default: `false`)
- `escape {Boolean}` `Escape` deactivates the trap: the model is set to `false` (default: `false`)
- `outside {Boolean}` a click or a touch outside the container deactivates the trap: the model is set to `false` (default: `false`)
- `restore {Boolean}` the focus goes back to the element that had it before the activation, if it is still in the page; it is not moved if the user has already put the focus somewhere else (default: `true`)
- `allow {String}` a CSS selector of elements outside the container that may get the focus and that `inert` does not touch, example: `.ui-datepicker` for a picker appended to `<body>` (default: `''`)
- `delay {Number}` milliseconds before the first focus, for a container that appears with an animation (default: `0`)

__Callbacks__:

- `close {String}` link to a global `function(reason, component)`, executed when the user presses `Escape` (`reason` is `'escape'`) or clicks outside the container (`'outside'`) while the trap is on top. It runs after `escape` or `outside` has set the model to `false`; without these options the trap stays active and the function decides.

__Good to know__:

- The trap only manages the focus. The roles are yours: give the modal `role="dialog"` (or `alertdialog`), `aria-modal="true"` and a name (`aria-label`), and a side menu `<nav aria-label="...">`.
- With `escape` and nested traps, `Escape` closes only the top one. A component inside the container that handles `Escape` or `Tab` itself and calls `preventDefault()` keeps it.
- `inert` covers the elements that exist when the trap is activated; an element appended to the page later is not made inert (the focus is still kept inside). Without `inert`, the page behind still answers to the mouse and screen readers can read it in their browse mode.
- When the component is removed while the trap is active, the trap is deactivated: the `inert` attributes are removed and the focus is returned.
- Supported in current Chrome, Edge, Firefox and Safari: the `inert` attribute needs Chrome/Edge 102, Firefox 112 or Safari 15.5. Focus inside shadow DOM is not handled.
- The configuration can be changed in runtime: `SETTER('focustrap/reconfigure', 'inert:true')`.
- jComponent v20, no dependencies.
