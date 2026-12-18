---
name: Announcer
description: Screen reader announcements from any script, with polite and assertive live regions, a queue and an optional visible toast
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-17 11:52
updated: 2026-12-17 11:52
jcomponent: v20
---

# Announcer

Tells screen reader users what just happened when nothing visible receives the focus: "Saved", "3 results", "Payment failed". Put it **once per page, directly in `<body>`** (not inside a hidden panel or a modal): it creates one polite region (`role="status"`, `aria-live="polite"`) and one assertive region (`role="alert"`, `aria-live="assertive"`), both `aria-atomic="true"`. A second `<ui-component name="announcer">` is ignored (singleton).

How to announce:

- `ANNOUNCE('Saved')` or `ANNOUNCE('Payment failed', 'assertive')`: a global helper for any script or component. It exists once the announcer is ready.
- `SETTER('announcer/say', 'Saved')` or `SETTER('announcer/say', 'Payment failed', { priority: 'assertive', delay: 500 })`: the usual way to call a component method. `SETTER(true, 'announcer/say', ...)` waits until the component is ready, use it in code that runs while the page loads.
- The model: every change of the bound `path` is announced. The value is a `String` or an `Object` `{ text, priority, delay }`. The value when the page loads is not announced, only its changes; an empty value is ignored.

Behaviour:

- **Priority**: `polite` (default) waits until the screen reader is quiet; `assertive` interrupts, use it only for errors and urgent things. Each priority has its own region and its own queue.
- **Queue**: messages are read one after another; the next one waits `interval` ms so the previous one is not cut.
- **Repeated messages**: the region is emptied and filled again after `delay` ms, and the same text twice in a row gets a no-break space at the end, so "Saved" said twice is announced twice. The same text that is still waiting to be read is added only once.
- **Clean regions**: the text is removed after `duration` ms, so a screen reader user who browses the page does not find old messages.
- **Toast** (`toast:true`): the same regions are shown as small boxes for sighted users, with an icon (information or warning: shape and colour), a dismiss button (`Escape` too) and no focus stealing. While the pointer or the focus is on a box it stays (WCAG 2.2.1); when it is dismissed with the focus inside, the focus goes back where it was.
- Whitespace is collapsed; the text is written with `textContent` (never HTML).

__Configuration__:

- `delay {Number}` ms between emptying the region and writing the message, at least `50`; a message can have its own `delay` (default: `150`)
- `interval {Number}` ms after a message before the next one of the same priority (default: `1000`)
- `duration {Number}` ms after which the message is removed from the region and the toast is hidden; `0` keeps it until the next message (default: `6000`)
- `toast {Boolean}` shows the messages also as visible toasts (default: `false`)
- `position {String}` place of the toasts: `bottom` or `top` (default: `bottom`)
- `close {String}` accessible name of the dismiss button of a toast (default: `Dismiss`)

__Callbacks__:

- `exec {String}` link to a global `function(text, priority, component)`, executed when a message is written to its region (e.g. for a visible log or analytics)

__Methods__:

- `say(text, [options])` adds a message; `options` is `'polite'`, `'assertive'` or `{ priority, delay }`. It returns `false` for an empty text or a duplicate that is still waiting. Call it with `SETTER('announcer/say', ...)` or `ANNOUNCE(...)`.
- `clear([priority])` empties the queues and the regions, or only those of `priority`: `SETTER('announcer/clear')`.

__Good to know__:

- The configuration can be changed in runtime: `SETTER('announcer/reconfigure', 'toast:true;position:top')`.
- Do not announce what already gets the focus or is already read (a focused field, an open dialog with a title): it is read twice.
- Screen readers decide how live regions are read; the queue, the delay and the repeat trick follow the common behaviour of NVDA, JAWS, VoiceOver and TalkBack, but the exact timing is not guaranteed.
- The text is written in the language of the page; messages are passed already translated (e.g. `ANNOUNCE('@(Saved)')` in a view of Total.js).
- Dark mode (`.ui-dark`), `prefers-reduced-motion` (no slide-in), `forced-colors` and 44 px dismiss buttons on touch screens.
- jComponent v20, no dependencies.
