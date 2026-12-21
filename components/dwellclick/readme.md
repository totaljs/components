---
name: DwellClick
description: Dwell clicking for head and eye pointers or hands with tremor, resting the pointer on a control clicks it after a filling ring
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-18 07:53
updated: 2026-12-18 07:53
jcomponent: v20
---

# DwellClick

Clicking without pressing a button. People who move the pointer with the head, the eyes or a joystick, or whose hands shake, rest the pointer still on a button, a link or any control: a ring fills around the pointer and, after `delay` ms, the control is clicked.

The model is a `Boolean`: `true` turns dwell clicking on. The tag shows a toggle button (`aria-pressed`) whose text is the content of the tag; it works with the keyboard and can itself be dwelt on, so a head pointer user can switch it on (`wake:true`) and off without a click. Put the component **once per page** (singleton); other buttons can switch it with `SET(path, true)`.

How a dwell works:

- __Still pointer__: the countdown starts where the pointer rests. Small moves inside `radius` px (tremor, the jitter of an eye tracker) do not restart it; leaving the radius does.
- __What is clicked__: buttons, links, `input`, `select`, `label`, `summary`, ARIA widgets (`role="button"`, `link`, `menuitem`, `option`, `tab`, `checkbox`, `radio`, `switch`, `treeitem`, `gridcell`), elements with `tabindex` and anything matching `selector`. Disabled controls (`disabled`, `aria-disabled="true"`, a disabled `fieldset`) and everything inside `[data-nodwell]` are skipped. The ring shows only over something to click.
- __Text fields__ (`input` of text, number, date and similar types, `textarea`, `contenteditable`, `select`) are **focused, never clicked**, so the caret is not moved and nothing is selected; a focused field is left alone. A `select` also opens its list where the browser allows it (`showPicker`).
- __Real events__: the element under the pointer receives `pointerdown`, `mousedown`, the focus, `pointerup`, `mouseup` and `click`, with the coordinates of the pointer, so handlers of jComponent, jQuery and plain listeners run as with a mouse. Links navigate, checkboxes toggle, labels activate their field.
- __Once__ (`once:true`): after a click the pointer must leave the radius before the next one. With `once:false` it clicks again every `delay` + `cooldown` while it rests (for steppers and scrolling buttons).
- __Cooldown__: no new countdown starts until `cooldown` ms after a click.
- __Stops__: `Escape` stops the countdown (and a drag); the pointer leaving the window, the window losing the focus and any touch input stop it too (a touch already clicks). A real press of a mouse button means the user clicks alone: the countdown stops until the pointer moves away.
- If the page changes under the resting pointer (a scroll, a menu that opens), the countdown starts again on what is there now.

__Toolbar__ (`toolbar:true`): while dwell clicking is on, a small floating bar (`role="toolbar"`, 52 px buttons that can be dwelt on) chooses the kind of the next click and the time:

- `Click` (default), `Double` (two clicks and `dblclick`), `Right` (`contextmenu`: the handlers of the page run, the native menu of the browser does not open) and `Drag`. A kind other than `Click` is used once and the bar goes back to `Click`.
- `Drag` takes two dwells: the first presses the button on the item (`pointerdown`, `mousedown`), then the real moves of the pointer move it (the component adds `pointermove` and `mousemove` with the button pressed), the second dwell, anywhere, releases it (`pointerup`, `mouseup`). Screen readers hear `dragging` and `dropped`. `Escape` or `Drag` again cancels it (`pointercancel`). It works with libraries built on pointer or mouse events, such as SortableList; native HTML5 drag and drop (`draggable="true"`) cannot be started by a script, use the keyboard or a button alternative there (see GestureAid).
- `Slower` and `Faster` change the delay by 250 ms, between 250 and 5,000 ms.

__Ring__: it never takes a click (`pointer-events: none`), is hidden from screen readers and is shown in the top layer (popover) so it stays visible over modal dialogs. With `prefers-reduced-motion` it does not fill: a static ring shows the remaining seconds instead. In Windows high contrast (`forced-colors`) it uses the system colours.

__Remembered__: with `storage` the on/off state and the delay chosen in the toolbar are saved in `localStorage` and restored when the page loads (if the application did not set the model).

__Configuration__:

- `label {String}` the text of the toggle and the name of the toolbar when the tag has no content (default: `Dwell click`)
- `icon {String}` Total.js icon of the toggle (default: `ti ti-bullseye`)
- `delay {Number}` ms of rest before the click, 250 to 5000; a delay saved by the visitor wins (default: `1000`)
- `radius {Number}` px the pointer may move without restarting the countdown (default: `12`)
- `once {Boolean}` after a click the pointer must move out of the radius before the next one; `false` repeats while resting (default: `true`)
- `cooldown {Number}` ms after a click before a new countdown starts (default: `500`)
- `size {Number}` the diameter of the ring in px (default: `48`)
- `color {String}` the colour of the ring; empty is the primary colour (default: `''`)
- `selector {String}` more elements to click, a CSS selector added to the built-in list, e.g. `.card,.tile` (default: `''`)
- `toolbar {Boolean}` shows the floating toolbar while it is on (default: `true`)
- `position {String}` the corner of the toolbar: `bottom-right`, `bottom-left`, `top-right` or `top-left` (default: `bottom-right`)
- `wake {Boolean}` dwelling on the toggle switches it on also while it is off (default: `true`)
- `storage {String}` the `localStorage` key; empty saves nothing (default: `ui-dwellclick`)
- `announce {Boolean}` screen readers hear the changes (default: `true`)
- `on {String}` announced when it is switched on (default: `Dwell click on`)
- `off {String}` announced when it is switched off (default: `Dwell click off`)
- `single {String}` the text of the click button of the toolbar (default: `Click`)
- `double {String}` the text of the double click button (default: `Double`)
- `right {String}` the text of the right click button (default: `Right`)
- `drag {String}` the text of the drag button (default: `Drag`)
- `slower {String}` the text of the button that makes the delay longer (default: `Slower`)
- `faster {String}` the text of the button that makes the delay shorter (default: `Faster`)
- `dragging {String}` announced when a drag starts (default: `Drag started, dwell where to drop`)
- `dropped {String}` announced after a drop (default: `Dropped`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed when the visitor switches it with the toggle; `value` is the new `Boolean`

__Methods__:

- `cancel()` stops the countdown and a drag in progress: `SETTER('dwellclick/cancel')`

__Good to know__:

- Announcements go through the Announcer component (`ANNOUNCE`) when it is on the page, through an own polite live region otherwise.
- Operating systems have their own dwell tools (macOS Dwell Control, Windows Eye Control); this component helps on any computer, and the visitor does not need to install anything. Do not switch it on for people who did not ask for it.
- Inside an open modal dialog the toolbar is inert (only single clicks there); the ring still shows.
- The synthetic events are not "trusted": things that need a real user gesture (opening a file picker, full screen, copying to the clipboard, pop-up windows) may be refused by the browser.
- The configuration can be changed in runtime: `SETTER('dwellclick/reconfigure', 'delay:1500;radius:20')`.
- Dark mode (`.ui-dark`), `forced-colors`, `prefers-reduced-motion`, 48 px toggle.
- jComponent v20, no dependencies.
