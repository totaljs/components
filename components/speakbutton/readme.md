---
name: SpeakButton
description: Reads a part of the page or a text aloud with the voices of the browser, with pause, stop, speed, voice and the word being read highlighted
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-17 11:58
updated: 2026-12-18 08:25
jcomponent: v20
---

# SpeakButton

A "Listen" button that reads text aloud with `speechSynthesis` of the browser. No external service: the voices are the ones of the system and of the browser. The label is the content of the tag.

It reads the element of `target` (a CSS selector) or, without `target`, the text of the model.

The model is a `String` (the text to read) and is only read, never written. With `target` the model is not used and `path` can be left out.

- The button plays and pauses (`aria-pressed="true"` while it reads, the icon changes from play to pause). A **Stop** button appears while it reads or is paused. `Escape` inside the component stops it too.
- The state is announced in a live region (`role="status"`) that is also visible next to the button: `Reading aloud`, `Paused`, `Stopped`, `Finished`. The end messages disappear after 5 seconds.
- The text is cut into sentences (`Intl.Segmenter` when the browser has it, punctuation otherwise) and long sentences into pieces of 200 characters at most, because Chrome stops a long utterance after about 15 seconds.
- **Pause** remembers the current word and **resume** continues from it (from the start of the sentence when the browser gives no word positions). It does not use the native `pause()`, which does not work on Android and stops with some network voices.
- **The word being read** is highlighted in the target when the browser sends `boundary` events (Chrome and Safari do it with most voices; Firefox and some voices do not, then there is no highlight). The DOM of the target is never changed: the component uses the CSS Custom Highlight API when `window.CSS.highlights` is there, otherwise it draws boxes over the word, outside of the target. Note: the Total.js UI library replaces `window.CSS` by its own function, so on a normal page the boxes are used.
- The target text skips `script`, `style`, `[hidden]`, `[aria-hidden="true"]`, invisible elements and the component itself, and puts a pause between block elements.
- Voices are loaded later by some browsers (`voiceschanged`): the list is refreshed when they come. Only the voices of the language of the reading are listed (`en` lists `en-US`, `en-GB`...). With `Default voice` the browser chooses one for the language.
- The speed and the voice chosen by the user are kept in `localStorage` (key `ui-speakbutton`, the voice per language) and win over `rate` and `voice`.
- There is one speech for the whole page: when one instance starts, the one that was reading stops. Reading stops when the component is removed and on `pagehide` (leaving the page).
- Browser without `speechSynthesis`: the button is disabled with the text of `unsupported` next to it, or the whole component is hidden with `hide:true`.

__Configuration__:

- `label {String}` the text of the button when the tag has no content (default: `Listen`)
- `target {String}` CSS selector of the element to read, example: `.article`; empty reads the model (default: `''`)
- `lang {String}` language of the reading, example: `en-GB`; empty takes `<html lang>` or the language of the browser (default: `''`)
- `rate {Number}` the speed, from `0.5` to `2` (default: `1`)
- `pitch {Number}` the pitch, from `0` to `2` (default: `1`)
- `voice {String}` the preferred voice, its `name` or `voiceURI`; empty is the default voice of the language (default: `''`)
- `controls {Boolean}` shows the speed and the voice under the button (default: `false`)
- `highlight {Boolean}` highlights the word being read in the target (default: `true`)
- `remember {Boolean}` keeps the speed and the voice chosen by the user in `localStorage` (default: `true`)
- `hide {Boolean}` hides the component when the browser cannot speak, instead of showing it disabled with a text (default: `false`)
- `stop {String}` the accessible name of the stop button (default: `Stop`)
- `speed {String}` the label of the speed (default: `Speed`)
- `voicelabel {String}` the label of the voice (default: `Voice`)
- `defaultvoice {String}` the first option of the voices (default: `Default voice`)
- `reading {String}` status while reading (default: `Reading aloud`)
- `paused {String}` status when paused (default: `Paused`)
- `stopped {String}` status after a stop (default: `Stopped`)
- `finished {String}` status at the end of the text (default: `Finished`)
- `empty {String}` status when there is no text (default: `There is nothing to read`)
- `unsupported {String}` text when the browser cannot speak (default: `Reading aloud is not supported in this browser`)
- `disabled {Boolean}` disables the component (default: `false`)

__Callbacks__:

- `start {String}` link to a global `function(component)`, executed when the reading starts (not on resume)
- `end {String}` link to a global `function(finished, component)`, executed when the reading ends; `finished` is `true` when the whole text was read, `false` when it was stopped, interrupted by another instance or failed

__Methods__:

- `component.play()` starts or resumes the reading
- `component.pause()` pauses it
- `component.resume()` resumes it
- `component.toggle()` play or pause, like the button
- `component.stop()` stops it

Example: `SETTER('speakbutton/stop')`.

__Good to know__:

- Browsers: Chrome, Edge, Safari (macOS and iOS) and Firefox have `speechSynthesis`; the voices and their quality depend on the system. Firefox and some voices send no word positions (no highlight, resume from the start of the sentence). On iOS the first reading must start from a tap (the button does it).
- Some voices of Chrome ("Google ...") are network voices: the text is sent to Google to be spoken. The local voices of the system do not send anything.
- The configuration can be changed in runtime: `SETTER('speakbutton/reconfigure', 'lang:es-ES')`.
- The component supports dark mode (`.ui-dark`), `prefers-reduced-motion`, `forced-colors` and 44 px buttons on touch screens.
- jComponent v20, no dependencies.
