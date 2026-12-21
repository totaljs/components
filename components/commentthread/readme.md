---
name: CommentThread
description: Comment threads with nested replies, avatars or initials, relative times, an edited mark, reactions, resolved threads, collapsible replies and a reply box under every comment
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:46
updated: 2026-12-18 08:28
jcomponent: v20
---

# CommentThread

The comments of a document, a task, a design or a pull request. Each comment shows the avatar (or the initials on a colour picked from the user id), the name, a relative time ("5 min. ago", the full date in the tooltip) and an "(edited)" mark. Replies are nested under their comment; every comment has a **Reply** button that opens a reply box right under it, and a box at the bottom starts a new thread.

The model is a flat `Array` of comments; the component builds the tree from `parentid`:

```js
[
	{ id: 1, user: 'lucia', name: 'Lucía Gómez', avatar: '/img/lucia.jpg', text: 'Shorter title? @[Marek Novák](marek)', date: new Date(), reactions: { '👍': ['marek'] } },
	{ id: 2, parentid: 1, user: 'marek', name: 'Marek Novák', text: 'Yes, under 40 characters.', date: new Date(), edited: new Date() }
]
```

- `id` is required. `parentid` is the `id` of the comment it answers; a comment without it (or with an unknown parent, or in a cycle) starts a thread. Threads and replies are sorted by `date`, the oldest first.
- `user` is compared with `me`; `name` is shown (default: the `user`); `avatar` is the URL of an image (`http(s)://`, a path starting with `/` or `data:image/`).
- `text` is plain text: line breaks are kept, `http(s)://` links become links (new tab, `rel="noopener noreferrer nofollow"`) and everything else is escaped. The tokens of [MentionInput](../mentioninput/) are shown as names: `@[Name](id)` as a mention (highlighted more when `id` is `me`) and `#[name](id)` as a tag.
- `edited` is `true` or the date of the edit (shown in the tooltip). `resolved: true` on the first comment of a thread marks the thread as resolved: a "Resolved" badge (a tick and the word, not only a colour), muted text and the replies folded until the user opens them.
- `reactions` is an object `{ emoji: [user ids] }`; each emoji is a chip with the count, pressed (`aria-pressed`) when `me` is in the list.
- Replies deeper than `depth` are not indented any more: they follow their thread at the last level with "Reply to Name".
- A comment with replies has a "Replies (3)" button with a chevron and `aria-expanded` that folds and opens them; this is a state of the view, it does not change the model.

**The component never changes the model**: `send`, `edit`, `remove`, `resolve` and `react` tell the app what the user did, and the app updates the array (and the server) and `SET()`s it again. The open reply or edit box keeps its text and the focus when the model changes meanwhile. A confirmation before deleting is up to the app.

```js
function oncommentsend(text, parentid, component) {
	var list = GET('task.comments').concat([{ id: Date.now(), parentid: parentid, user: 'marek', name: 'Marek', text: text, date: new Date() }]);
	SET('task.comments', list);
}
```

__Keyboard and screen readers__:

- Every action is a button. Edit, delete and resolve show only an icon, their name (`edittext`, `removetext`, `resolvetext`/`reopentext`) is the `aria-label` and the tooltip. In a box, `Ctrl+Enter` (`Cmd+Enter` on a Mac) sends, `Enter` is a new line and `Escape` closes a reply or an edit and returns the focus to its button.
- The reaction picker (the smile button) is a group of emoji buttons; `Escape` closes it.
- Each comment is an `article` named by the author and the time; new comments of other people are announced ("New comment from Ana") in a polite live region.
- When editing, the mentions are shown as `@Name`; the names that are still in the text get their tokens back on save.

__Configuration__:

- `label {String}` the title when the content of the tag is empty; it is the accessible name of the list (default: `''`)
- `me {String}` the `user` of the current user: only their comments can be edited and deleted (default: `''`)
- `depth {Number}` the levels of indented replies, at least `1`; deeper replies are shown at the last level (default: `2`)
- `reactions {String}` the emojis the user can add, separated by commas, example: `👍,🎉,👀`; empty shows the existing reactions without the picker (default: `''`)
- `height {Number}` the maximum height of the comments in pixels, they scroll; `0` is no limit (default: `0`)
- `locale {String}` a language for the dates, example: `es-ES`; empty is the language of the page (default: `''`)
- `maxlength {Number}` the maximum length of a comment, `0` is no limit (default: `4000`)
- `disabled {Boolean}` read only: no boxes and no actions, the replies can still be folded (default: `false`)
- `placeholder {String}` the placeholder and accessible name of the box at the bottom (default: `Write a comment`)
- `replyplaceholder {String}` the placeholder of a reply box (default: `Write a reply`)
- `sendtext {String}` the send button (default: `Send`)
- `replytext {String}` the reply button (default: `Reply`)
- `edittext {String}` the edit button and the accessible name of the edit box (default: `Edit`)
- `removetext {String}` the delete button (default: `Delete`)
- `savetext {String}` the save button of an edit (default: `Save`)
- `canceltext {String}` the cancel button (default: `Cancel`)
- `resolvetext {String}` the resolve button (default: `Resolve`)
- `reopentext {String}` the button of a resolved thread (default: `Reopen`)
- `resolvedtext {String}` the badge of a resolved thread (default: `Resolved`)
- `editedtext {String}` the edited mark, shown in parentheses (default: `edited`)
- `repliestext {String}` the button that folds and opens the replies, `{0}` is the count (default: `Replies ({0})`)
- `replyingto {String}` the mark of a reply deeper than `depth` and the accessible name of a reply box, `{0}` is the name (default: `Reply to {0}`)
- `reacttext {String}` the accessible name of the reaction picker (default: `Add a reaction`)
- `newtext {String}` announced for a new comment of another person, `{0}` is the name (default: `New comment from {0}`)
- `empty {String}` the text when there are no comments (default: `No comments yet`)

__Callbacks__:

- `send {String}` link to a global `function(text, parentid, component)`, executed when the user sends a comment; `text` is trimmed and never empty, `parentid` is the `id` of the answered comment or `null` for a new thread; without `send` there are no boxes and no reply buttons
- `edit {String}` link to a global `function(comment, text, component)`, executed when the user saves a changed text of their own comment; `comment` is the item of the model
- `remove {String}` link to a global `function(comment, component)`, executed when the user deletes their own comment
- `resolve {String}` link to a global `function(comment, resolved, component)`, executed when the user resolves (`true`) or reopens (`false`) a thread; `comment` is its first comment
- `react {String}` link to a global `function(comment, emoji, component)`, executed when the user clicks a reaction chip or an emoji of the picker; the app adds or removes `me` from `reactions[emoji]`

__Runtime__: jComponent v20, no dependencies. Dark mode (`.ui-dark`), forced colours and `prefers-reduced-motion` are supported.
