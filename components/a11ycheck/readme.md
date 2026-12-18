---
name: A11yCheck
description: A developer panel that checks the page for common accessibility problems, with the WCAG criterion, the element and a button to show it
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-18 08:02
updated: 2026-12-18 08:08
jcomponent: v20
---

# A11yCheck

A panel for developers and testers that checks the current page (or a part of it) for common accessibility problems while you build it: each result has a severity, the WCAG criterion, the path of the element and a __Show__ button that scrolls to it, outlines it and focuses it when it can take the focus. It runs again by itself when the page changes.

__It does not replace a manual audit.__ Automatic checks find only a part of the problems (only some WCAG criteria can be tested by a machine at all) and they can be wrong in both directions. A page without results is not accessible or compliant because of it: test with the keyboard, a screen reader, zoom at 200 % and 400 %, and use dedicated tools such as axe or the accessibility panel of the browser. The panel says so in its own text and never reports compliance. Use it in development and testing; do not ship it to visitors.

The model is an `Array` of results, __written by the component__ after every run, so an application can log or send them (`change` is called with the same array). What you set to the path is replaced at the next run.

```js
[
	{
		rule: 'img-alt',            // the rule id, see below
		severity: 'error',          // 'error', 'warning' or 'notice'
		wcag: '1.1.1',              // the WCAG criterion
		criterion: 'Non-text Content',
		level: 'A',                 // 'A' or 'AA'
		message: 'Image without a text alternative: ...',
		path: 'main > div.card:nth-of-type(2) > img',
		html: '<img src="/photos/1.jpg" width="60">',   // the start tag, at most 140 characters
		manual: false               // true: the tool could not decide, check it by hand
	}
]
```

Errors come first, then warnings and notices, each in the order of the page. `error` is a failure of the criterion in almost every case; `warning` is a probable problem; `notice` is something to look at, or a best practice.

```html
<!-- A round button in the corner, for the whole page -->
<ui-component name="a11ycheck" path="dev.a11y" config="display:float;position:br"></ui-component>

<!-- In the page, for one part -->
<ui-component name="a11ycheck" path="dev.form" config="display:inline;target:#signup;change:log_a11y"></ui-component>
```

__Rules__:

| Rule | Severity | WCAG | What it finds |
| --- | --- | --- | --- |
| `img-alt` | error | 1.1.1 Non-text Content | `<img>`, `<area>`, `<input type="image">` without `alt` and without another name |
| `img-alt-file` | warning | 1.1.1 | an `alt` that is a file name (`photo_2024.jpg`) or a generic word (`image`, `logo`, `IMG_1234`) |
| `img-decorative` | notice | 1.1.1 | a large image (200 x 150 px or more) with `alt=""`: is it really decorative? |
| `svg-name` | error | 1.1.1 | `<svg role="img">` without `aria-label`, `aria-labelledby` or `<title>` |
| `field-name` | error | 4.1.2 Name, Role, Value | a form field (`input`, `select`, `textarea`, ARIA field roles) without a name |
| `field-placeholder` | warning | 3.3.2 Labels or Instructions | a field named only by its `placeholder` |
| `button-name` | error | 4.1.2 | a button (`<button>`, `role="button"`, `input type="button"`) without a name |
| `link-name` | error | 2.4.4 Link Purpose (In Context) | an empty link: `a[href]` without text or name |
| `link-text` | notice | 2.4.4 | link texts such as "click here", "read more", "more" |
| `link-button` | warning | 4.1.2 | `href="#"` or `javascript:` without a role: a button in disguise |
| `iframe-title` | error | 4.1.2 | an `<iframe>` without `title` or name |
| `id-duplicate` | error | 1.3.1 Info and Relationships | an id used more than once that a `label for` or an ARIA attribute points to |
| `id-repeated` | notice | 4.1.1 Parsing (WCAG 2.0 and 2.1) | an id used more than once that nothing points to |
| `id-missing` | error | 1.3.1 | `label for`, `aria-labelledby` or `aria-describedby` points to an id that does not exist |
| `heading-h1` | notice | 1.3.1 | the page has no `<h1>` (best practice; whole page only) |
| `heading-skip` | warning | 1.3.1 | a skipped level: `h4` after `h2` (also `role="heading"` with `aria-level`) |
| `heading-empty` | error | 2.4.6 Headings and Labels | a heading without text |
| `contrast` | error | 1.4.3 Contrast (Minimum) | text below 4.5:1, or 3:1 for large text (24 px, or 18.66 px bold) |
| `contrast-manual` | notice | 1.4.3 | text over a background image, a gradient, a filter, a blend mode, a video or a canvas: "check manually" |
| `html-lang` | error | 3.1.1 Language of Page | `<html>` without `lang` (whole page only) |
| `html-lang-invalid` | error | 3.1.1 | a `lang` that is not a language code (whole page only) |
| `page-title` | error | 2.4.2 Page Titled | no `<title>` or an empty one (whole page only) |
| `tabindex-positive` | warning | 2.4.3 Focus Order | `tabindex` greater than 0 |
| `hidden-focus` | error | 4.1.2 | a focusable element inside `aria-hidden="true"` |
| `role-invalid` | error | 4.1.2 | a `role` that is not an ARIA 1.2 role (`doc-*` and `graphics-*` are accepted) |
| `role-presentation` | warning | 4.1.2 | `role="none"` or `presentation` on a focusable element |
| `role-keyboard` | error | 2.1.1 Keyboard | an element with a widget role (`button`, `link`, `checkbox`, `tab`...) that cannot get the focus (no `tabindex`, not native, not inside `aria-activedescendant`) |
| `role-state` | error | 4.1.2 | `role="checkbox"`, `switch`, `radio` without `aria-checked`; `slider` without `aria-valuenow`; `combobox` without `aria-expanded` |
| `nested-interactive` | error | 4.1.2 | a link, a button or a field inside a link or a button |
| `target-size` | warning | 2.5.8 Target Size (Minimum) | a focusable target smaller than `minsize` with other targets inside the 24 px circle around its centre. Links inside a sentence and checkboxes or radios drawn by the browser are exceptions |
| `media-autoplay` | error | 1.4.2 Audio Control | `<video>` or `<audio>` that plays (or has `autoplay`) with sound |
| `media-moving` | warning | 2.2.2 Pause, Stop, Hide | a muted video that plays by itself without controls |

__The accessible name__ is computed with a subset of the W3C algorithm, in this order: `aria-labelledby` (the text of the referenced elements, hidden ones included), `aria-label`, `alt` (images), the `<label>` elements of a field (`for` and wrapping, through `el.labels`), the `value` of `input` buttons (and the default "Submit" and "Reset"), `<legend>`, `<figcaption>`, `<caption>` and the `<title>` of an SVG, the text content for the roles that take their name from it (buttons, links, headings, tabs, options, cells...), `title`, and the `placeholder` as a weak last source. The text content counts text nodes, the `alt` of images, the `aria-label` of children and the `<title>` of SVGs, and leaves out `aria-hidden="true"` and `display: none` children. __Not covered__: CSS generated content (`::before`, `::after`), the values of embedded controls, shadow DOM, and the full recursion of the specification. A name that comes from these sources can be reported as missing: check it in the accessibility panel of the browser.

__Limits of the other checks__:

- Contrast reads the computed colours of the element and of its parents (any CSS colour syntax, alpha blended); it does not see elements positioned over others, `opacity`, `text-shadow`, the colours of `::placeholder` and of values typed in fields, or text in images. Disabled controls are exempt. Hidden text (`display: none`, `visibility: hidden`, 1 px clipped boxes) is skipped.
- Target size measures the box of the element; it knows the inline exception only roughly (a link is skipped when its parent has more text) and it does not know targets that have an equivalent elsewhere.
- Elements not rendered or hidden from assistive technologies are skipped, except for `hidden-focus`, `tabindex-positive`, the role rules and `media-*`.

__Keyboard and screen readers__:

- `display:float`: a round button (named by `title`, with the number of errors in the name, `aria-expanded`, `aria-controls`) opens a panel that is not modal. `Escape` inside the panel or the close button close it and return the focus to the button.
- The panel is a `<section>` named by its title. The severity filter is a group of toggle buttons (`aria-pressed`) with the counts. Each result shows its severity with an icon, a word and a colour; each __Show__ button is described by the message of its result (`aria-describedby`). A results line (`role="status"`) is announced when the numbers change or after __Run again__, not after every run.
- __Show__ scrolls the element to the centre (no smooth scroll with reduced motion), draws an outline over it for 4 seconds and focuses the element when it can take the focus; otherwise the focus stays on the button. Results without a visible element (the page title, `lang`) have no Show button.

__Configuration__:

- `target {String}` a CSS selector of the part of the page to check; empty is the whole page, and only then the page rules (`html-lang`, `page-title`, `heading-h1`) run (default: `''`)
- `exclude {String}` a CSS selector of elements to leave out (with their content); the component's own UI, its outline and other instances of A11yCheck are always left out (default: `''`)
- `display {String}` `float` a round button in a corner that opens the panel, or `inline` the panel in the page (default: `float`)
- `position {String}` the corner of `float`: `br`, `bl`, `tr` or `tl` (default: `br`)
- `open {Boolean}` the panel of `float` is open at the start (default: `false`)
- `live {Boolean}` runs again by itself when the page changes (a `MutationObserver` on the document; changes inside the component do not count) (default: `true`)
- `delay {Number}` milliseconds of quiet after the last change before the live run (default: `1000`)
- `skip {String}` rule ids to turn off, separated by commas, example: `link-text,heading-h1` (default: `''`)
- `minsize {Number}` the minimum size of a target in CSS pixels; 24 is WCAG 2.5.8 (AA), 44 is 2.5.5 (AAA) (default: `24`)
- `max {Number}` the maximum number of results of one run (default: `300`)
- `messages {String}` link to a global object with your own messages by rule id, for another language, with the same `{0}` placeholders as the English ones (default: `''`)
- `title {String}` the title of the panel and the name of the button (default: `Accessibility check`)
- `note {String}` the warning always shown at the bottom of the panel (it stays visible while the list scrolls) and read as the description of the panel (default: `Finds only some problems and can be wrong. Not a compliance report: also test by hand, with a screen reader and with tools like axe.`)
- `all {String}` the filter for all results (default: `All`)
- `errors {String}` the filter for errors (default: `Errors`)
- `warnings {String}` the filter for warnings (default: `Warnings`)
- `notices {String}` the filter for notices (default: `Notices`)
- `error {String}` the label of an error (default: `Error`)
- `warning {String}` the label of a warning (default: `Warning`)
- `notice {String}` the label of a notice (default: `Notice`)
- `rerun {String}` the name of the button that runs the checks again (default: `Run again`)
- `export {String}` the name of the button that downloads the results as JSON (default: `Export JSON`)
- `show {String}` the text of the Show button (default: `Show`)
- `close {String}` the name of the close button of `float` (default: `Close`)
- `manual {String}` the mark of the results that need a manual check (default: `Check manually`)
- `empty {String}` the text when nothing was found (default: `These checks found nothing. Check the rest by hand.`)
- `summary {String}` the results line, `{0}` errors, `{1}` warnings, `{2}` notices (default: `Errors: {0}, warnings: {1}, notices: {2}`)
- `severity {String}` the name of the group of filters (default: `Severity`)

__Callbacks__:

- `change {String}` link to a global `function(results, component)`, executed after every run with the array of the model

__Good to know__:

- __Export JSON__ downloads `a11ycheck-yyyyMMdd-HHmm.json` with the address, the title, the date, the `target`, the `note` and the results.
- Every check reads computed styles: on a page with thousands of elements a run takes some time. Narrow it with `target`, raise `delay`, or set `live:false` and use __Run again__.
- `SETTER('a11ycheck/reconfigure', 'skip:target-size')` changes the configuration at runtime and runs again.
- When the component is removed, the observer, the timers and the outline are removed.
- Supported in current Chrome, Edge, Firefox and Safari. jComponent v20, no dependencies.
