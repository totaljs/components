---
name: LogViewer
description: Viewer of large logs with virtualized rows for 100,000 lines and more, level filters, search with next and previous, follow mode, line wrapping, copy of a line and times formatted in the language of the page
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:30
updated: 2026-12-15 11:30
jcomponent: v20
---

# LogViewer

A log of a server, a build, an import job or a device, as long as it gets. Only the visible rows are in the page (virtualized), so 100,000 lines scroll as smoothly as 100. The levels can be filtered with chips that show their counts, the search marks every match and jumps between them, the follow mode keeps the end in view while new lines arrive, long lines can wrap and every line can be copied.

The model is an `Array` of lines, the oldest first. A line is a `String` or an `Object`:

```js
['2026-12-15T10:42:07.120Z ERROR Payment provider timeout', 'plain line']
[{ date: new Date(), level: 'warn', message: 'Slow query (812 ms)' }]
```

- In a `String` an ISO date at the beginning (`2026-12-15T10:42:07Z`, `2026-12-15 10:42:07,120`, optionally in `[...]`) and a level right after it (`ERROR`, `[warn]`, `info:`) are read and removed from the message; otherwise a level word in the first 80 characters is used. A line without a level is `info`.
- `level` is `debug` (also `trace`), `info` (also `notice`), `warn` (`warning`) or `error` (`err`, `fatal`, `critical`), or a number `0`–`3`. Each level has an icon of its own shape (bug, circle, triangle, cross) and a colour, and screen readers hear its name from `levels`.
- **Append-friendly**: when the new array starts with the same lines as the previous one (the same array after `push()` + `UPD()`, or `concat()` + `SET()`), only the new lines are read. A ring buffer that drops the oldest lines and adds new ones at the end is also detected; any other change reads the whole array again.
- Times are formatted with `Intl.DateTimeFormat` (hours, minutes, seconds, milliseconds) in the language of the page or `locale`; the day is added when the log spans more than one day. The full ISO date is in the tooltip.
- Follow mode: new lines scroll the view to the end. Scrolling up pauses it, scrolling to the end (or the button) resumes it.
- Search: case insensitive, every match is marked and the current one has a strong outline. `Enter` and `Shift+Enter` in the field (or the arrows) go to the next and previous match, `Escape` clears it. The counter is announced politely.
- The view can be focused and scrolled with the keyboard (arrows, `Page Up`/`Page Down`, `Home`/`End`). The copy button of a row copies the original line (with the date and the level for objects).
- Every value is escaped; tabs become 4 spaces and line breaks inside a message are shown as `⏎`, so one entry is one row.

__Configuration__:

- `label {String}` the title when the content of the tag is empty; it is the accessible name of the view (default: `''`)
- `height {Number}` the height of the view in pixels (default: `400`)
- `follow {Boolean}` the follow mode at the start (default: `true`)
- `wrap {Boolean}` long lines wrap at the start (default: `false`)
- `locale {String}` a language for the times, example: `es-ES`; empty is the language of the page (default: `''`)
- `levels {String}` the names of the levels `debug,info,warn,error`, separated by commas (default: `Debug,Info,Warning,Error`)
- `search {String}` the placeholder and accessible name of the search (default: `Search`)
- `previous {String}` the accessible name of the previous match button (default: `Previous match`)
- `next {String}` the accessible name of the next match button (default: `Next match`)
- `followlabel {String}` the text of the follow button (default: `Follow`)
- `wraplabel {String}` the text of the wrap button (default: `Wrap`)
- `copy {String}` the accessible name of the copy button (default: `Copy line`)
- `copied {String}` announced after a copy (default: `Copied`)
- `empty {String}` the text when there are no lines (default: `No lines`)

__Runtime__: jComponent v20, no dependencies.
