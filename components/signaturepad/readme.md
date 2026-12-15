---
name: SignaturePad
description: Signature field drawn with a mouse, a pen (with pressure) or a finger, smooth strokes, undo and clear, an optional typed name, stored as a PNG data URL
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:34
updated: 2026-12-15 11:34
jcomponent: v20
---

# SignaturePad

A pad to sign a form, an order or a delivery. It takes pointer events, so it works with a mouse, a pen (its pressure changes the width of the line) and a finger; the strokes are smoothed with curves and get thinner when the hand moves fast. With `typed:true` the person can type the name instead, written in a handwriting font of the system.

The model is a `String`: a PNG data URL (`data:image/png;base64,...`) of the whole pad, or `''` without a signature.

- The image has a **transparent background and the ink colour** (`color`), so it prints well on any paper. `background` fills the image with a colour instead.
- The size of the image is the size of the pad multiplied by the pixel ratio of the screen (at most 2).
- A model set from the code (any image URL or data URL) is shown in the pad; new strokes are drawn over it. `Undo` removes the last stroke (or the typed name), `Clear` removes everything.
- Drawing replaces a typed name and typing replaces the drawing.
- The label is the content of the tag (it can contain markup and `@(...)` translations).
- Keyboard and screen readers: the pad is an image named with the label and its state (the `placeholder` text, or the typed name when there is one); the typed name, `Undo` and `Clear` are reachable with `Tab`. Use `typed:true` when people without a pointer must be able to sign.
- Dark mode changes only the pad: the strokes are shown light on the dark pad, the stored image stays dark ink on transparent. With `background` the pad looks like that paper in both modes.

__Configuration__:

- `placeholder {String}` the hint in the empty pad and its accessible description (default: `Sign here`)
- `undo {String}` the accessible name of the undo button (default: `Undo`)
- `clear {String}` the accessible name of the clear button (default: `Clear`)
- `typed {Boolean}` shows a field to type the name instead of drawing it (default: `false`)
- `name {String}` the placeholder and the accessible name of the typed name field (default: `Or type your name`)
- `color {String}` the colour of the ink (default: `#1B1F3B`)
- `width {Number}` the base width of the line in pixels (default: `2.5`)
- `background {String}` a colour of the pad and of the stored image, example: `#FFFFFF`; empty is a transparent image and a pad in the colours of the theme (default: `''`)
- `height {Number}` the height of the pad in pixels; the width is the width of the parent (default: `160`)
- `disabled {Boolean}` disables drawing, typing and the buttons (default: `false`)
- `required {Boolean}` a signature is required (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after each change by the user (a stroke, undo, clear, the typed name after a short pause); `value` is the data URL or `''`

__Good to know__:

- A resize of the pad keeps the strokes in their place (they are not scaled).
- The component supports dark mode (`.ui-dark`) and forced colours (high contrast).
- jComponent v20, no dependencies.
