---
name: NumberStepper
description: Number field with minus and plus buttons, limits, decimals, a unit, the arrow keys and a long press that repeats
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:40
updated: 2026-12-15 11:40
jcomponent: v20
---

# NumberStepper

A number between `−` and `+` buttons: guests, quantities, weights, nights. The number can also be typed. The label is the content of the tag.

The model is a `Number`, or `null` when the field is empty.

- The value is rounded to `decimals` and kept between `min` and `max`; a button is disabled at its limit.
- The number is written with the decimal separator of the language (`2,5` in Spanish, `2.5` in English); typing accepts the comma and the dot. A text that is not a number goes back to the value.
- Keyboard in the field: `ArrowUp`/`ArrowDown` one step, `PageUp`/`PageDown` ten steps, `Home`/`End` the minimum and the maximum (when they are set), `Enter` takes the typed number, `Escape` discards it.
- Holding a button repeats the step (after 450 ms, every 70 ms); `change` is executed once when it is released.
- From an empty field, a step starts at `0` (kept between the limits).
- Screen readers: the field is a `spinbutton` with `aria-valuenow`, `aria-valuemin`, `aria-valuemax` and the value with the unit in `aria-valuetext`. The buttons are out of the tab order (the arrows do the same) and have the names of `decrease` and `increase`.

__Configuration__:

- `label {String}` the label when the tag has no content (default: `''`)
- `min {Number}` the minimum, empty is no limit (default: `''`)
- `max {Number}` the maximum, empty is no limit (default: `''`)
- `step {Number}` the value added or subtracted by one step (default: `1`)
- `decimals {Number}` count of decimals, empty takes the decimals of `step` (default: `''`)
- `unit {String}` a unit after the number, example: `kg` (default: `''`)
- `locale {String}` a language for the decimal separator, example: `es-ES`; empty is the language of the page or of the browser (default: `''`)
- `decrease {String}` accessible name of the `−` button (default: `Decrease`)
- `increase {String}` accessible name of the `+` button (default: `Increase`)
- `disabled {Boolean}` disables the field and the buttons (default: `false`)
- `required {Boolean}` the value must not be empty (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after a change by the user; `value` is the model

__Good to know__:

- The configuration can be changed in runtime: `SETTER('numberstepper/reconfigure', 'max:20')`.
- The component supports dark mode (`.ui-dark`) and `prefers-reduced-motion`.
- jComponent v20, no dependencies.
