---
name: MentionInput
description: Auto-growing text field where @ mentions people and # tags topics from a list or a search function, stored as plain tokens and shown as readable names
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:37
updated: 2026-12-18 08:28
jcomponent: v20
---

# MentionInput

A comment or note field that grows with the text. Typing `@` at the start of a word opens the people of `source`; typing `#` opens the tags of `tags`. The chosen item is written as `@Name` (or `#name`) and highlighted in the field.

The model is a `String` where each mention is a token:

```text
Thanks @[Anna Novak](u1), the #[release](release) notes are ready.
```

- `@[Name](id)` is a mention and `#[Name](id)` a tag. In the name a `]` and a `\` are written as `\]` and `\\`; in the id a `)` and a `\` as `\)` and `\\`. Everything else is the text as typed; `''` is the empty value.
- To show the comment elsewhere, replace the tokens with your own markup (encode the text first): `/([@#])\[((?:\\.|[^\]\\])*)\]\(((?:\\.|[^)\\])*)\)/g`.
- Editing inside a mention turns it into plain text; deleting it removes it.
- `source` and `tags` are a path to an array of `{ id, name, avatar }` (filtered by the name, without accents and case) or a link to a global `function(query, next, component)` that calls `next(array)`, also later (a request to the server; an older answer is ignored). Without `id` the name is the id. `avatar` is an image URL; without it the initials are shown.
- Keyboard: `ArrowDown`/`ArrowUp` move in the suggestions, `Enter` or `Tab` choose, `Escape` closes. The field is an ARIA `combobox` with a `listbox` (`aria-activedescendant`), so screen readers read the highlighted name.
- The label is the content of the tag (it can contain markup and `@(...)` translations).
- Every name and text is encoded, nothing from the data is inserted as HTML.

__Configuration__:

- `placeholder {String}` the placeholder of the field (default: `''`)
- `source {String}` people for `@`: a path to an array or a link to a global search function; empty disables `@` (default: `''`)
- `tags {String}` tags for `#`: a path to an array or a link to a global search function; empty disables `#` (default: `''`)
- `limit {Number}` the maximum number of suggestions (default: `8`)
- `rows {Number}` the minimum height in lines (default: `2`)
- `mentions {String}` a path where the component writes the array of the ids mentioned with `@` (unique, in order) after each change by the user (default: `''`)
- `disabled {Boolean}` disables the field (default: `false`)
- `required {Boolean}` the text must not be empty (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after each change by the user (typing or choosing a suggestion); `value` is the model with the tokens

__Good to know__:

- `mentions` is written only by the user's changes, not when the model is set from the code.
- The component supports dark mode (`.ui-dark`) and forced colours (high contrast).
- jComponent v20, no dependencies.
