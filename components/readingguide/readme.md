---
name: ReadingGuide
description: Reading guide for dyslexia and low vision, a band or a mask that follows the pointer, the keyboard focus and the caret
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-17 11:57
updated: 2026-12-18 08:25
jcomponent: v20
---

# ReadingGuide

A reading guide over the whole page, like a ruler held under the line you read. It helps people with dyslexia, low vision or attention difficulties keep their place in long texts.

- `mode:line` a tinted band with a line under it.
- `mode:mask` the page is dimmed except a band.

The model is a `Boolean`: `true` shows the guide, `false` or empty hides it. Any button or another component can switch it with `SET(path, true)`.

- __Pointer__: the band follows the mouse or the pen vertically.
- __Keyboard__: the band moves to the focused element (`Tab`), and to the caret in an editable text (`contenteditable`). In `input` and `textarea` it goes to the field, the browser does not give the position of the caret there. A focus right after a click is ignored, so a click does not make the band jump.
- __Touch__: with `touch:true` the band goes to the place you touch (a tap on a line moves the guide there); scrolling does not move it, it stays at the same height of the screen. With `touch:false` touches are ignored and only the keyboard moves it.
- __Escape__ turns the guide off (and announces it with `off`), unless a dialog is open: then `Escape` closes the dialog first.
- The guide never takes a click: it has `pointer-events: none`, it is hidden from screen readers (`aria-hidden`) and it lives in `<body>`.
- Low CPU: the listeners exist only while the guide is on, they are passive, and the band moves with one `transform` per animation frame.
- Windows high contrast (`forced-colors`): the tint and the dimming would be painted opaque by the system, so both modes become two lines in the system highlight colour above and below the band.
- Pages zoomed with CSS `zoom` (A11yPanel with `scale:zoom`) are handled.

With `button:true` the tag shows a toggle button (`aria-pressed`) whose text is the content of the tag.

__Configuration__:

- `label {String}` the text of the button when the tag has no content (default: `Reading guide`)
- `mode {String}` `line` a tinted band, `mask` everything dimmed except the band (default: `line`)
- `height {Number}` the height of the band in pixels, 8 to 400 (default: `44`)
- `color {String}` the colour of the band (`line`) or of the dimming (`mask`); empty is `#FFD54F` for `line` and `#000` for `mask` (default: `''`)
- `opacity {Number}` from `0.05` to `1`; empty is `0.35` for `line` and `0.55` for `mask` (default: `''`)
- `button {Boolean}` shows a toggle button in the place of the tag (default: `false`)
- `icon {String}` Total.js icon of the button (default: `ti ti-ruler`)
- `touch {Boolean}` the band follows touches too (default: `true`)
- `announce {Boolean}` screen readers hear `on` and `off` when the visitor switches the guide (default: `true`)
- `on {String}` the announcement when the guide is turned on (default: `Reading guide on`)
- `off {String}` the announcement when the guide is turned off (default: `Reading guide off`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed when the visitor switches the guide with the button or `Escape`; `value` is the new `Boolean`

## Use it with A11yPanel

The two components do not depend on each other. A11yPanel has a `guide` option: add it to its `options` and bind this component to the `guide` key of the panel's model. The panel's switch turns the guide on and off, `Escape` here updates the switch, and the choice is saved with the other preferences.

```html
<ui-component name="a11ypanel" path="common.a11y" config="options:text,contrast,spacing,links,guide"></ui-component>
<ui-component name="readingguide" path="common.a11y.guide"></ui-component>
```

Without A11yPanel, use its own button (`button:true`) or any button of the page:

```html
<ui-component name="readingguide" path="common.guide"></ui-component>
<button type="button" onclick="SET('common.guide', !GET('common.guide'))">Reading guide</button>
```

(Your own button should also show its state, for example with `aria-pressed`.)

__Good to know__:

- The guide is a help for some readers, it does not make a page accessible; WCAG does not require it.
- It does not remember the choice by itself: bind it to A11yPanel or store the model yourself.
- Several instances are independent; each one draws its own band.
- In dark mode the band keeps its colour; choose a `color` and `opacity` that suit your page.
- The configuration can be changed in runtime: `SETTER('readingguide/reconfigure', 'mode:mask;height:60')`.
- Dark mode (`.ui-dark`), `forced-colors`, 44 px button. The band does not animate, so `prefers-reduced-motion` needs nothing.
- jComponent v20, no dependencies.
