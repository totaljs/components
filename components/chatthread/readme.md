---
name: ChatThread
description: Message thread with bubbles, avatars or initials, grouped messages, day separators, delivery ticks, a typing indicator, a new messages pill and a composer, updated in real time
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:30
updated: 2026-12-15 11:30
jcomponent: v20
---

# ChatThread

A conversation: support chat, team channel, comments of a ticket. The messages of the current user (`me`) are on the right in the colour of the app, the others on the left with an avatar or the initials of the name. Consecutive messages of the same person within `group` minutes form one group (one avatar, one name), days are separated by "Today", "Yesterday" or the date, and every message shows its time.

The model is an `Array` of messages, the oldest first:

```js
[{ id: 5, user: 'ana', name: 'Ana', avatar: '/img/ana.jpg', text: 'It arrives today', date: new Date(), status: 'read' }]
```

- `id` keeps the identity of a message. Only new or edited messages are created; the status and the grouping change in place, so pushing a message and `SET()`ting the array again is cheap and a screen reader hears only the new message.
- `user` is the id of the author and is compared with `me`; `name` is shown (default: the `user`); `avatar` is the URL of an image (`http(s)://`, a path starting with `/` or `data:image/`), without it the initials are shown on a colour picked from the user id.
- `text` is plain text: line breaks are kept, `http(s)://` links become links (opened in a new tab with `rel="noopener noreferrer nofollow"`) and everything else is escaped.
- `status` (only for `me`): `sending` (a clock), `sent` (one tick) or `read` (two ticks); the shape tells it, not only the colour, and screen readers hear `sending`, `sent` or `read`.
- The view follows new messages only when the user is already at the bottom or has just sent one; otherwise a "New messages" pill counts them and scrolls down on click. Older messages added at the beginning (history) keep the scroll position.
- The list has the role `log` (`aria-live="polite"`) and can be focused to scroll with the keyboard.

__The composer__ is shown when `send` is set. `Enter` sends, `Shift+Enter` adds a new line (an IME composition is never interrupted). **The component does not add the message itself**: `send` receives the text and the app pushes the message into the model (with `status: 'sending'`, then `sent` when the server confirms):

```js
function onsend(text, component) {
	var list = GET('chat.messages').concat([{ id: Date.now(), user: 'ana', name: 'Ana', text: text, date: new Date(), status: 'sending' }]);
	SET('chat.messages', list);
}
```

__Typing indicator__: `typing` is the path of a `String` (a name), an `Array` of names or `true`; an empty value hides it. Example: `SET('chat.typing', ['Marta', 'Iván'])` shows "Marta and Iván are typing" (the names are joined with `Intl.ListFormat` in the language of the page).

__Configuration__:

- `label {String}` the title when the content of the tag is empty; it is the accessible name of the log (default: `''`)
- `me {String}` the `user` of the current user, its messages are on the right (default: `''`)
- `height {Number}` the height of the message list in pixels (default: `360`)
- `group {Number}` consecutive messages of one user within this count of minutes are grouped; `0` groups only messages with the same time (default: `5`)
- `typing {String}` the path of the typing indicator, see above (default: `''`)
- `locale {String}` a language for the dates, example: `es-ES`; empty is the language of the page (default: `''`)
- `placeholder {String}` the placeholder and accessible name of the text field (default: `Write a message`)
- `button {String}` the accessible name of the send button (default: `Send`)
- `newmessages {String}` the text of the pill (default: `New messages`)
- `typingtext {String}` the text of the typing indicator for one person, `{0}` is the name (default: `{0} is typing`)
- `typingmany {String}` the text of the typing indicator for several people, `{0}` is the names (default: `{0} are typing`)
- `sending {String}` the status for screen readers (default: `Sending`)
- `sent {String}` the status for screen readers (default: `Sent`)
- `read {String}` the status for screen readers (default: `Read`)
- `empty {String}` the text when there are no messages (default: `No messages yet`)
- `maxlength {Number}` the maximum length of a message, `0` is no limit (default: `4000`)
- `disabled {Boolean}` disables the composer (default: `false`)

__Callbacks__:

- `send {String}` link to a global `function(text, component)`, executed when the user sends a message; `text` is trimmed and never empty

__Runtime__: jComponent v20, no dependencies.
