---
name: ChatThread
description: Message thread with bubbles, avatars or initials, grouped messages, day separators, delivery ticks, files, replies, reactions, actions per message, a new messages line, older messages, a typing indicator, a new messages pill and a composer, updated in real time
author: Gera G. Güiles
version: 2
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:30
updated: 2026-12-16 11:39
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
- `html` is used instead of `text` when the app renders the content itself (Markdown, mentions). **The component inserts it as it is: the app must sanitize it** (allowed tags and attributes only, safe links). Never put what a user typed into `html` without that.
- `files` is an `Array` of `{ name, url, size, type, image, thumbnail }`: images (by `image: true`, the `type` or the extension) are shown as thumbnails, the other files as a link with the name and the size. `url` and `thumbnail` must be `http(s)://`, a path starting with `/` or `data:image/`, other files are left out.
- `tags` is an `Array` of short labels shown before the time, a `String` or `{ text, icon }`, e.g. `[{ text: 'edited', icon: 'ti ti-pencil' }]`.
- `highlight: true` marks the message (a mention of the current user): a coloured edge, and screen readers hear `highlighted` after the name.
- `reply` is the message it answers, `{ id, name, text }` (plain text, shortened by the app): a quote at the top of the bubble; a click goes to that message (see `goto`).
- `preview` is the preview of a link, `{ url, title, description, site, image }`: a card in the bubble that opens `url` in a new tab. The app makes it (a server reads the page, not the browser of the reader); `image` is an address of the app or `https`.
- `thread` is the thread of answers of the message, `{ count, text, title }`, e.g. `{ count: 3, text: '3 replies', title: 'last today 10:20' }`: a button under the bubble that executes `thread` (the app opens the thread somewhere else). Screen readers hear `text` and `title`.
- `reactions` is an `Array` of `{ emoji, count, mine, title }` shown under the bubble: `mine` marks the reaction of the current user (pressed), `title` says who reacted (a tooltip, and screen readers hear it). A click executes `react`.
- `actions` is an `Array` of action ids allowed for this message (see the `actions` configuration); without it every action is shown.
- `status` (only for `me`): `sending` (a clock), `sent` (one tick) or `read` (two ticks); the shape tells it, not only the colour, and screen readers hear `sending`, `sent` or `read`.
- `seen` (only for `me`) says who has read the message, e.g. `Seen by Ana and Marek`: the tooltip of the ticks, and screen readers hear it instead of the status.
- The view follows new messages only when the user is already at the bottom or has just sent one; otherwise a "New messages" pill counts them and scrolls down on click. Older messages added at the beginning (history) keep the scroll position.
- The list has the role `log` (`aria-live="polite"`) and can be focused to scroll with the keyboard.

__The composer__ is shown when `send` is set. `Enter` sends, `Shift+Enter` adds a new line (an IME composition is never interrupted). **The component does not add the message itself**: `send` receives the text and the app pushes the message into the model (with `status: 'sending'`, then `sent` when the server confirms):

```js
function onsend(text, component) {
	var list = GET('chat.messages').concat([{ id: Date.now(), user: 'ana', name: 'Ana', text: text, date: new Date(), status: 'sending' }]);
	SET('chat.messages', list);
}
```

__Actions of a message__: `actions` lists the buttons, `action` receives the click. They appear on hover, when the message has the focus and on a tap (touch screens). With the keyboard: focus the list, the arrows move between the messages (`Home`, `End` to the first and the last), `Tab` reaches the actions of the focused message and `Escape` goes back to the message.

```html
<ui-component name="chatthread" path="chat.messages" config="me:ana;actions:like|ti ti-thumbs-up|Like,edit|ti ti-pencil|Edit;action:onaction"></ui-component>
```

```js
function onaction(action, message, component) {
	// action: "like" or "edit", message: the object of the model
}
```

__Replies and reactions__: the app keeps them in the model. To reply, add an action (e.g. `reply|ti ti-reply|Reply`), show the quoted message in its composer and send the new message with `reply`. To react, add an action that opens an emoji picker (the 4th argument of `action` is the button, to place the picker) and a `react` callback that adds or takes away the reaction of the current user.

__New messages__: `newfrom` is the id of the first unread message. A line with the text of `newmessages` is shown before it and the thread opens there instead of at the bottom. When the app shows another conversation in the same thread it calls `component.reset()` first, so the new messages start at the bottom (or at the line) again.

__Methods__:

- `component.goto(id)` scrolls to a message, marks it for a moment and gives it the focus; returns `false` when the message is not in the list.
- `component.reset()` the next messages are rendered like the first time: the view goes to the bottom or to `newfrom`.

__Older messages__: with `more` and `hasmore: true` a button at the top of the list asks for older messages. The app adds them at the beginning of the model (the scroll position is kept) and sets `hasmore` to `false` when there are no more: `component.reconfigure({ hasmore: false })` or `SETTER('chatthread/reconfigure', { hasmore: false })`.

__Typing indicator__: `typing` is the path of a `String` (a name), an `Array` of names or `true`; an empty value hides it. Example: `SET('chat.typing', ['Marta', 'Iván'])` shows "Marta and Iván are typing" (the names are joined with `Intl.ListFormat` in the language of the page).

__Configuration__:

- `label {String}` the title when the content of the tag is empty; it is the accessible name of the log (default: `''`)
- `me {String}` the `user` of the current user, its messages are on the right (default: `''`)
- `height {Number}` the height of the message list in pixels; `0` fills the height of the parent (default: `360`)
- `group {Number}` consecutive messages of one user within this count of minutes are grouped; `0` groups only messages with the same time (default: `5`)
- `typing {String}` the path of the typing indicator, see above (default: `''`)
- `locale {String}` a language for the dates, example: `es-ES`; empty is the language of the page (default: `''`)
- `placeholder {String}` the placeholder and accessible name of the text field (default: `Write a message`)
- `button {String}` the accessible name of the send button (default: `Send`)
- `newmessages {String}` the text of the pill and of the line before the unread messages (default: `New messages`)
- `typingtext {String}` the text of the typing indicator for one person, `{0}` is the name (default: `{0} is typing`)
- `typingmany {String}` the text of the typing indicator for several people, `{0}` is the names (default: `{0} are typing`)
- `sending {String}` the status for screen readers (default: `Sending`)
- `sent {String}` the status for screen readers (default: `Sent`)
- `read {String}` the status for screen readers (default: `Read`)
- `empty {String}` the text when there are no messages (default: `No messages yet`)
- `maxlength {Number}` the maximum length of a message, `0` is no limit (default: `4000`)
- `disabled {Boolean}` disables the composer (default: `false`)
- `actions {String}` the actions of the messages, `id|icon|label` separated by commas, e.g. `copy|ti ti-copy|Copy,edit|ti ti-pencil|Edit` (default: `''`)
- `hasmore {Boolean}` shows the button for older messages, needs `more` (default: `false`)
- `moretext {String}` the text of the button for older messages (default: `Older messages`)
- `highlighted {String}` what screen readers hear for a highlighted message (default: `Mentions you`)
- `newfrom {String}` the id of the first unread message, see above (default: `''`)
- `replyto {String}` what screen readers hear for the quote of a reply, `{0}` is the name (default: `Reply to {0}`)

__Callbacks__:

- `send {String}` link to a global `function(text, component)`, executed when the user sends a message; `text` is trimmed and never empty
- `action {String}` link to a global `function(action, message, component, button)`, executed on the click of an action; `message` is the object of the model, `button` the element that was pressed
- `react {String}` link to a global `function(emoji, message, component)`, executed on the click of a reaction
- `thread {String}` link to a global `function(message, component)`, executed on the click of the replies of a thread
- `goto {String}` link to a global `function(id, component)`, executed on the click of a quote whose message is not in the list (e.g. to load it)
- `open {String}` link to a global `function(file, message, component)`, executed on the click of a file or an image instead of opening its link (with Ctrl, Cmd or Shift the link opens as usual); without it the link opens in a new tab
- `more {String}` link to a global `function(component)`, executed on the click of the button for older messages

__Runtime__: jComponent v20, no dependencies.
