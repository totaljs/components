---
name: Glossary
description: Explains difficult words and abbreviations of a text with a toggletip next to each term and an optional glossary list
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-18 07:59
updated: 2026-12-18 07:59
jcomponent: v20
---

# Glossary

Finds the terms of a glossary in a text and turns each one into a small button: a click, a tap, `Enter` or `Space` shows the definition next to the word, and the mouse shows it on hover. Optionally, the whole glossary is listed at the end as a `<dl>`. It helps with **WCAG 3.1.3 Unusual Words** (a way to find the meaning of words used in an unusual or restricted way, jargon included) and **WCAG 3.1.4 Abbreviations** (a way to find the expanded form of abbreviations).

The model is an `Array` of terms, or an `Object` `term → definition`:

```js
[
	{ term: 'API', definition: 'Application programming interface: a way for programs to talk to each other.', aliases: ['APIs'], url: 'https://...' },
	{ term: 'VAT', definition: 'Value added tax.' }
]

{ 'PDF': 'Portable Document Format.', 'QR code': 'A square barcode that phones can read.' }
```

- `term {String}` the word or words to find; `definition {String}` plain text (it is escaped, never HTML).
- `aliases {Array|String}` other forms of the term (plurals, other spellings), an array or a comma separated string. They show the definition of their term.
- `url {String}` optional link to read more (`http`, `https`, `mailto` or a relative address; other schemes are ignored). In the object form a value can also be `{ definition, aliases, url }`.
- An empty model wraps nothing. Every change of the model unwraps the text and scans it again.

The text is the content of the tag, or the elements of `target` anywhere in the page:

```html
<ui-component name="glossary" path="common.glossary">
	<p>Our API returns every invoice as JSON.</p>
</ui-component>

<ui-component name="glossary" path="common.glossary" config="target:.article-body;mode:all"></ui-component>
```

__How terms are found__:

- Whole words only, case-insensitive and Unicode-aware: `café`, `façades` and `Ärzte` work, `API` is not found inside `rAPId` or `xAPI`. Punctuation around a term is fine (`(API).`, `API-first`).
- A term written in capitals with two or more letters (`API`, `US`, `IT`) is an abbreviation: it only matches in capitals, so `us` and `it` in normal text are left alone.
- Spaces inside a term match any white space, line breaks included (`CI pipeline`). The longest term wins (`machine learning` before `machine`).
- A term is found inside one text node: inline markup around the whole term is fine (`<strong>API</strong>`, `<em>CI pipeline</em>`), a term split by markup (`machine <em>learning</em>`) is not.
- With `mode:first` only the first occurrence of each term in the text is marked (aliases count as the term); `mode:all` marks every one.
- Never inside `a, button, input, select, textarea, label, option, summary, code, pre, kbd, samp, var, script, style, noscript, template, svg, math, h1–h6, abbr, dfn`, editable content (`[contenteditable]`) or `[aria-hidden="true"]`; `skip` adds more selectors (`skip:.price,.legal`).

__Markup and the original page__:

- Only text nodes change: each text node with a term is replaced by text + `<button type="button" class="ui-glossary-term">` + text. Elements, attributes and event listeners of the page are not touched.
- The original text nodes are kept and put back when the model or the configuration changes and when the component is removed, so the HTML is exactly as before (the same nodes, not a copy). If the application replaced the text meanwhile, nothing is restored there.
- A click on a term bubbles like any click: a click handler on a parent (a clickable card) also receives it.
- After the application changes the text, scan it again with `SETTER('glossary/rescan')`.

__The accessible pattern: a toggletip__

Each term is a real `<button>` inside the sentence, named by the word itself and with `aria-expanded`. Its definition appears in a popover inserted **right after the button** with `role="status"`: the region is created empty and filled a moment later, so screen readers announce the definition when it opens, and it is also next in the reading order. A toggletip was chosen over a tooltip (`role="tooltip"` + `aria-describedby`, shown on focus) because:

- a text can have many terms: opening each one on focus while tabbing through the page would be noise; a toggletip only opens when asked for;
- it works the same with a mouse, a keyboard, a touch screen and a screen reader, and it needs no ids (`aria-describedby` would);
- the popover can contain a link ("Read more"), which `Tab` reaches because it follows the button in the document.

The content shown on hover and on click follows **WCAG 1.4.13 Content on Hover or Focus**:

- __Dismissable__: `Escape` closes it from anywhere without moving the pointer or the focus (the focus goes back to the term if it was in the popover); a click or tap outside, another click on the term, or moving the focus away also close it.
- __Hoverable__: the pointer can move from the term onto the popover (it waits 300 ms) and the popover stays.
- __Persistent__: it stays until one of the above happens; there is no timeout. Opened with a click, it does not close when the pointer leaves.

The popover is placed below the term (`position: fixed`), above it when there is no room below, and inside the screen horizontally; it follows scrolling and resizing. Hover is only for a mouse: on a touch screen a tap opens and closes it.

__Configuration__:

- `target {String}` CSS selector of the elements to scan (all matches); empty scans the content of the component (default: `''`)
- `mode {String}` `first` marks the first occurrence of each term, `all` every occurrence (default: `first`)
- `skip {String}` more CSS selectors whose text is never scanned, added to the built-in list (default: `''`)
- `list {Boolean}` shows the glossary at the end of the component as a `<dl>`, sorted alphabetically, with the aliases in brackets (default: `false`)
- `title {String}` the heading of the list (default: `Glossary`)
- `level {Number}` the level of that heading, `1`–`6`; `0` renders no heading and names the list section with `title` (default: `2`)
- `more {String}` the text of the link to `url` (default: `Read more`)
- `locale {String}` the language for sorting the list, example `es-ES`; empty is the language of the page (default: `''`)

__Methods__:

- `SETTER('glossary/rescan')` unwraps and scans the text again (after the application changed it).

__Good to know__:

- The list is added inside the component element, also when `target` points elsewhere: place the tag where the list should be.
- Text inside the popover and the list is never scanned again.
- The popover takes the font of the text around it, at 14 px, and resets italics, bold and spacing.
- Dark mode (`.ui-dark`), `forced-colors` and visible focus. No animations. Unicode property escapes (`\p{L}`) need Chrome 64, Firefox 78, Safari 11.1; older browsers fall back to Latin, Greek and Cyrillic letters.
- jComponent v20, no dependencies.
