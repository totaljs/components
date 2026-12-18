---
name: DiffViewer
description: Difference of two texts side by side or unified, with line numbers, word level marks inside changed lines, folded unchanged blocks and a JSON mode, computed in the browser
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:30
updated: 2026-12-18 08:28
jcomponent: v20
---

# DiffViewer

Shows what changed between two texts: two versions of a file, of a configuration, of a contract, of a translation. Side by side or unified (a toggle in the header), with line numbers, the changed words marked inside changed lines, the count of added and removed lines, and long unchanged blocks folded into a "Show N lines" button.

The model is an `Object` with the two texts:

```js
{ before: 'old text', after: 'new text' }
```

- The diff is a Myers O(ND) line diff in linear space (the middle snake method of diff-match-patch), written in the component, no libraries. Two files of 5,000 lines with hundreds of changes take a few milliseconds; two blocks with nothing in common are shown as a replacement without searching.
- In a block of changes the removed and added lines are paired, and each pair is diffed again by words: removed words are struck through, added words underlined (and coloured). Pairs with little in common are shown whole.
- Added lines have a `+` sign and removed lines a `−` sign, not only a colour; screen readers hear `added` and `removed` before the line.
- Unchanged lines farther than `context` lines from a change are folded; the button shows them and moves the focus to the first of them.
- With `json:true` both sides are parsed and pretty printed (2 spaces) before the diff, so a minified JSON and a formatted one compare by content. `before` and `after` can also be objects then. A text that is not valid JSON is compared as it is.
- `null` or two equal texts show the `same` text. Every line is escaped.
- The view mode is a state of the view (it does not change the model); `mode` sets the first one.

__Configuration__:

- `label {String}` the title when the content of the tag is empty (default: `''`)
- `mode {String}` `split` (side by side) or `unified` (default: `split`)
- `json {Boolean}` pretty print both sides as JSON before the diff (default: `false`)
- `context {Number}` the count of unchanged lines shown around a change (default: `3`)
- `height {Number}` the maximum height of the diff in pixels, it scrolls; `0` is no limit (default: `0`)
- `split {String}` the text of the side by side button (default: `Side by side`)
- `unified {String}` the text of the unified button (default: `Unified`)
- `expand {String}` the text of the fold button, `{0}` is the count of lines (default: `Show {0} lines`)
- `same {String}` the text when there is no difference (default: `No differences`)
- `before {String}` the header of the left side (default: `Before`)
- `after {String}` the header of the right side (default: `After`)
- `added {String}` added lines, for screen readers and the counter (default: `Added`)
- `removed {String}` removed lines, for screen readers and the counter (default: `Removed`)

__Runtime__: jComponent v20, no dependencies.
