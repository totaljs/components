---
name: ImageCompare
description: Before and after image comparison with a draggable divider, horizontal or vertical, labels on both sides and keyboard control, bound to the position in percent
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:38
updated: 2026-12-18 08:28
jcomponent: v20
---

# ImageCompare

Shows two images on top of each other and a divider that reveals one or the other: a photo before and after the edit, two versions of a design, a place years apart. The divider follows a drag with the mouse, a pen or a finger, a press anywhere in the image moves it there, and the keyboard moves it too.

The model is a `Number`: the position of the divider in percent, `0`–`100` (with one decimal). `0` shows only the `after` image, `100` only the `before` image. An empty model shows the divider in the middle (`50`) and is not written until the user moves it.

- The `before` image is on the left (or on top in the vertical orientation), the `after` image on the right (or below).
- Without `height` the frame takes the proportions of the `after` image and the `before` image covers it; with `height` both cover a frame of that height.
- The label is the content of the tag (it can contain markup and `@(...)` translations) and is the accessible name of the divider; the two tags in the corners are `beforelabel` and `afterlabel`, also used as the `alt` of the images.
- Keyboard: the divider is a `slider` in the `Tab` order; the arrows move it by `step`, `PageUp`/`PageDown` by 10, `Home`/`End` to 0 and 100. In the vertical orientation `ArrowUp` moves it up. Screen readers hear both parts, for example "Before: 42 %, After: 58 %".
- Touch: a horizontal divider lets the page scroll vertically and the other way round.
- A `:` in a value of the `config` attribute is escaped as `\:` (`before:https\://example.com/a.jpg`); long URLs and data URLs are easier from the code: name the instance with `$id:photo` in `config` and call `CONFIG('#photo', { before: url, after: url })` when the page is ready (`ON('ready', fn)`), as the example does.

__Configuration__:

- `before {String}` the URL of the image before (default: `''`)
- `after {String}` the URL of the image after (default: `''`)
- `beforelabel {String}` the tag of the image before; empty hides it (default: `Before`)
- `afterlabel {String}` the tag of the image after; empty hides it (default: `After`)
- `vertical {Boolean}` the divider is horizontal and moves up and down (default: `false`)
- `height {Number}` the height of the frame in pixels; `0` uses the proportions of the `after` image (default: `0`)
- `step {Number}` the step of the arrow keys in percent (default: `1`)
- `disabled {Boolean}` the divider does not move (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after a change by the user: once at the end of a drag and after each key; `value` is the position. During a drag the model changes continuously, so other components bound to the path follow it.

__Good to know__:

- The component supports dark mode (`.ui-dark`) and forced colours (high contrast).
- jComponent v20, no dependencies.
