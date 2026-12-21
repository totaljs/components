---
name: SessionTimer
description: Warns before the session expires, with a countdown and a button to stay signed in, and keeps the page and its typed data when it ends
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-18 07:52
updated: 2026-12-18 08:08
jcomponent: v20
---

# SessionTimer

Warns the user before the session of the application expires and lets them extend it, as WCAG asks in 2.2.1 Timing Adjustable (warn and offer at least 20 seconds to extend with a simple action). It also helps with 2.2.5 Re-authenticating (the data typed on the page is not lost when the session ends) and 2.2.6 Timeouts (the user is told how long the session lasts without activity: say it in your own page, for example next to the sign-in form).

The model is the moment the session expires:

- a `Date`, a timestamp in milliseconds or an ISO string: `SET('session.expires', new Date(Date.now() + 30 * 60000))`;
- or a `Number` below `1e9`: the __seconds left__, counted from the moment it is set: `SET('session.expires', 1800)`. Use it when the server sends the remaining time, so a browser clock that differs from the server clock does not matter.
- `null` (or empty): no session, nothing is shown.

The application updates the model after every request that extends the session on the server (for example in the callback of every `AJAX()`), and the component counts on the real clock: it reads `Date.now()` on every tick, never counts intervals, so a tab in the background, a throttled timer or a computer that slept show the right time when the page is visible again (`visibilitychange`, `pageshow`, `focus` and `online` check it at once). The component writes the model only when another tab sends a new expiry (see below) and with the value of `extend`.

The title of the warning is the content of the tag, else `title`:

```html
<ui-component name="sessiontimer" path="session.expires" config="extend:session_extend;logout:/logout/;login:/login/">Your session is about to end</ui-component>
```

```js
// The server returns the new expiry (or the seconds left)
function session_extend(next) {
	AJAX('POST /api/session/extend/', function(response) {
		next(response && response.expires);
	});
}
```

__Warning__ (`warn` seconds before the end):

- A modal `<dialog>` with `role="alertdialog"`, named by its title and described by the message (`aria-labelledby` and `aria-describedby`). The focus goes to __Stay signed in__; when the dialog closes, it goes back where it was.
- A large countdown (`m:ss`) changes every second, but it is hidden from screen readers (`aria-hidden`, `role="timer"` with `aria-live="off"`). Screen readers hear the time left only at the steps: every whole minute and at the seconds of `steps` (30 and 10 by default), in words ("1 minute", "30 seconds"), polite and assertive from 10 seconds. The message in `aria-describedby` is updated at the same steps, so the time read with the dialog is never stale by more than a step.
- __Stay signed in__ calls `extend`; while it waits, the button is `aria-disabled` and the dialog `aria-busy`. On success the dialog closes and "You are still signed in." is announced. On failure (`next()` with nothing, or with a past time) an error is shown and announced and the dialog stays.
- __Sign out__ tells the other tabs, closes the dialog and opens `logout`.
- `Escape` does not close the warning: it would end the session without a word. If the browser closes it anyway (a repeated `Escape`), it opens again.

__After the end__:

- The same dialog says that the session has ended, with __Sign in again__ (focused) and __Close__. `Escape` or __Close__ hide the dialog and leave a small bar at the bottom of the page with the same button, so the user can read and copy what they typed.
- __The page is never cleared, reloaded or navigated by the component.__ Forms keep what the user typed. __Sign in again__ opens `login` in a new tab by default (`newtab`), or runs your function (your own sign-in dialog). Without `login` it opens the current address in a new tab. When the session starts again in any tab, the new expiry reaches this tab, the dialog or the bar disappear and "You are signed in again." is announced; then the user can save.
- Do your part on the server too: do not throw away a form sent with an expired session without telling, and keep the draft if you can.

__Several tabs__:

- Every new expiry set by the application (a request in any tab, __Stay signed in__, an automatic extension) is sent to the other tabs of the same site with a `BroadcastChannel` (or the `storage` event in old browsers), on the channel `channel`. The other tabs write it to their model, so a warning open in a tab closes when the user works in another one.
- __Sign out__ in a tab ends the session at once in the others (`expired` gets `'logout'`).
- Instances on the same channel in the same page also share it. Use a different channel for each kind of session, or an empty `channel` to turn it off.

__Configuration__:

- `warn {Number}` seconds before the end when the warning opens; WCAG asks for at least 20 (default: `120`)
- `extend {String}` link to a global `function(next, component)` that extends the session on the server and calls `next(expiry)` with the new expiry (`Date`, timestamp, ISO string or seconds left), or `next()` when it failed. Needed for __Stay signed in__ and `activity` (default: `''`)
- `expired {String}` link to a global `function(reason, component)`, executed once when the session ends; `reason` is `'timeout'` or `'logout'` (the user signed out here or in another tab) (default: `''`)
- `logout {String}` a URL to open (same tab) or a link to a global `function(component)` for __Sign out__; a value with `/`, `:` or a dot that is not a property path is a URL. Empty shows the end state (default: `''`)
- `login {String}` a URL or a link to a global `function(component)` for __Sign in again__ (default: `''`)
- `newtab {Boolean}` the `login` URL opens in a new tab, so this page and its data stay (default: `true`)
- `activity {Boolean}` the user's activity on the page (pointer, keys, wheel, touch) extends the session through `extend`, at most once every `throttle` seconds and never while the warning is open (default: `false`)
- `throttle {Number}` seconds between two automatic extensions; a request of the application counts as one (default: `60`)
- `steps {String}` seconds, separated by commas, when screen readers hear the time left, in addition to every whole minute (default: `30,10`)
- `channel {String}` the name of the channel between tabs; empty turns the sync off (default: `ui-sessiontimer`)
- `inline {Boolean}` the warning is a panel in the page (`role="group"`) instead of a modal dialog: it does not take the focus and has no end bar. For documentation, a status pane and the preview; the steps are still announced (default: `false`)
- `locale {String}` the locale of the time in words (`Intl.NumberFormat`), empty is the `lang` of the page or of the browser (default: `''`)
- `title {String}` the title of the warning when the tag has no content (default: `Your session is about to end`)
- `message {String}` the message of the warning, `{0}` is the time left in words (default: `For your security, you will be signed out in {0}.`)
- `stay {String}` the text of the button that extends the session (default: `Stay signed in`)
- `signout {String}` the text of the sign-out button (default: `Sign out`)
- `endtitle {String}` the title after the end (default: `Your session has ended`)
- `endmessage {String}` the message after the end (default: `For your security, you were signed out. What you typed is still on this page: sign in again in a new tab, then come back here and save it.`)
- `signin {String}` the text of the sign-in button (default: `Sign in again`)
- `close {String}` the text of the button that hides the dialog after the end (default: `Close`)
- `extending {String}` announced while the session is extended (default: `Extending the session`)
- `error {String}` shown and announced when the extension fails (default: `The session could not be extended. Try again or save your work.`)
- `extended {String}` announced after the extension (default: `You are still signed in.`)
- `restored {String}` announced when the session starts again after the end (default: `You are signed in again.`)

__Good to know__:

- The component only shows the time; the server decides. Send the real expiry (or the seconds left) after every request, also when the server shortens it.
- A tab in the background runs its timer rarely (browsers throttle it), but the time is read from the clock, so the state is right as soon as it runs or the tab becomes visible. The countdown keeps going in a hidden tab; the session ends there too.
- The texts can contain the `@(...)` markers of the application. Changing them in runtime: `SETTER('sessiontimer/reconfigure', 'warn:60')`.
- When the component is removed, its timers, listeners and channel are closed and an open dialog returns the focus.
- Supported in current Chrome, Edge, Firefox and Safari (`<dialog>`, `BroadcastChannel`, `Intl.NumberFormat` with units; English words as fallback).
- jComponent v20, no dependencies.
