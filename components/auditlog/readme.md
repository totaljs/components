---
name: AuditLog
description: Audit trail of who changed what and when, grouped by day, with action badges told by shape and colour, a field by field before and after diff, filters by user, action and text, and pages for long lists
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:51
updated: 2026-12-15 12:51
jcomponent: v20
---

# AuditLog

The history of changes of an app: who created, updated or deleted which record, who signed in. The entries are sorted from the newest, grouped by day under sticky headers ("Today", "Yesterday", "Monday, 7 December") and each row shows the entity, the time, the action, the user and the changed fields. A row with changes opens a diff field by field: the value before (struck through, with a `−`) and the value after (with a `+`).

The model is an `Array` of entries, in any order:

```js
[{ id: 1, date: new Date(), user: 'Ana', action: 'update', entity: 'Invoice #1042', changes: { total: [1200, 1350.5], status: ['draft', 'sent'] } }]
```

- `date` is a `Date`, a timestamp or an ISO string. `user` and `entity` are texts; without `entity` the row shows the name of the action.
- `action` `create`, `update`, `delete`, `login` and `logout` have their own colour, shape (circle, rounded square, octagon, diamond, hollow diamond) and glyph, and the name from `actions`; any other action is shown as it is with a grey dot.
- `changes` is an object `{ field: [before, after] }`. For `create` only the values after are shown, for `delete` only the values before.
- Values are formatted in the language of the page: numbers with `Intl.NumberFormat`, `Date` objects and ISO strings as dates (`2026-12-20` as a date only), `true`/`false` as a tick or a cross with `yes`/`no`, `null`/`''` as `emptyvalue`, objects and arrays as indented JSON. Everything is escaped.
- The filters are a state of the view, built from the data: a text search (in the user, action, entity, field names and values, without accents and case, every word must match; `Escape` clears it), a user and an action. The count of results is announced to screen readers.
- Only `limit` rows are in the DOM; "Show more (9,950 left)" adds the next page and moves the focus to its first row, so 10,000 entries open and filter at once. A new model keeps the filters, the open rows, the count of shown rows and the focus.
- Keyboard: every row with changes is a button with `aria-expanded`; `Enter`/`Space` opens it, `ArrowDown`/`ArrowUp`, `Home` and `End` move between rows. The before and after values are announced as "Before:" and "After:" (`<del>` and `<ins>`).
- The component only shows the model; it has no callbacks.

__Configuration__:

- `label {String}` the title when the content of the tag is empty; it is the accessible name of the list (default: `''`)
- `filters {Boolean}` shows the search and the user and action filters (default: `true`)
- `limit {Number}` the count of rows shown at first and added by "Show more" (default: `50`)
- `height {Number}` the maximum height of the list in pixels, it scrolls and the day headers stick; `0` is no limit (default: `0`)
- `locale {String}` a language for the dates and numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `search {String}` the placeholder and accessible name of the search (default: `Search`)
- `allusers {String}` the first option of the user filter and its accessible name (default: `All users`)
- `allactions {String}` the first option of the action filter and its accessible name (default: `All actions`)
- `actions {String}` the names of `create,update,delete,login,logout`, separated by commas (default: `Created,Updated,Deleted,Signed in,Signed out`)
- `more {String}` the button of the next page, `{0}` is the count of rows left (default: `Show more ({0} left)`)
- `results {String}` announced after a change of the filters, `{0}` is the count (default: `Results: {0}`)
- `empty {String}` the text when the model is empty (default: `No entries yet`)
- `nomatch {String}` the text when no entry matches the filters (default: `No entries match the filters`)
- `before {String}` the value before, for screen readers (default: `Before`)
- `after {String}` the value after, for screen readers (default: `After`)
- `yes {String}` the text of `true` (default: `Yes`)
- `no {String}` the text of `false` (default: `No`)
- `emptyvalue {String}` the text of an empty value (default: `empty`)

__Runtime__: jComponent v20, no dependencies. Dark mode (`.ui-dark`), forced colours and `prefers-reduced-motion` are supported.
