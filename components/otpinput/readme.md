---
name: OtpInput
description: One-time code in separate boxes, digits or letters, with paste of the whole code, the autofill of the phone and a callback when it is complete
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:40
updated: 2026-12-15 11:40
jcomponent: v20
---

# OtpInput

Boxes for a verification code, one character in each: the code of an SMS, an e-mail or an authenticator app. The label is the content of the tag.

The model is a `String` with the characters typed so far, `''` when empty (`'4821'`, then `'482156'` when complete). Letters are written in upper case.

- Typing fills the box and moves to the next one. The boxes have no gaps: the focus goes at most to the first empty box.
- Pasting the whole code (anywhere) fills all the boxes; a part of it is pasted from the box with the focus. Other characters (spaces, dashes) are ignored.
- The first box has `autocomplete="one-time-code"`, so the phone offers the code of the SMS; `inputmode` opens the numeric keyboard with `type:numeric`.
- Keyboard: `Backspace` deletes the character of the box (or the one before when the box is empty), `Delete` deletes the character of the box, `ArrowLeft`/`ArrowRight` move, `Home`/`End` go to the first and last box. Only one box is in the tab order.
- Screen readers: the boxes are a group with the name of the label, each box says its position ("Character 2 of 6", see `box`).
- A wrong code: clear the model (`SET('path', '')`) and the focus goes back to the first box when the user clicks it.

__Configuration__:

- `label {String}` the label when the tag has no content (default: `''`)
- `length {Number}` count of characters, 1 to 12 (default: `6`)
- `type {String}` `numeric` (digits) or `alphanumeric` (digits and letters A-Z) (default: `numeric`)
- `box {String}` accessible name of each box, `{0}` is the position and `{1}` the length (default: `Character {0} of {1}`)
- `disabled {Boolean}` disables the boxes (default: `false`)
- `required {Boolean}` the code must be complete (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after each change by the user; `value` is the model
- `done {String}` link to a global `function(value, component)`, executed when the user completes the code (after `change`)

__Good to know__:

- Six or more boxes (an even count) are shown in two halves, `482 156`.
- The configuration can be changed in runtime: `SETTER('otpinput/reconfigure', 'length:4')`.
- The component supports dark mode (`.ui-dark`) and `prefers-reduced-motion`.
- jComponent v20, no dependencies.
