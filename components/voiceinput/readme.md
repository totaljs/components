---
name: VoiceInput
description: Dictation into a text field with a microphone button, with the speech recognition of the browser or with your own service
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-17 11:59
updated: 2026-12-17 11:59
jcomponent: v20
---

# VoiceInput

A microphone button that writes what you say into a text field. The label is the content of the tag.

Two ways to use it:

- **Own field** (without `target`): the component has its label, a `textarea` (or an `input` with `multiline:false`) and the button inside it. The model is a `String`, the text of the field (`''` when empty); typing and dictation change it.
- **An existing field** (`target`, a CSS selector of an `input` or a `textarea`): the component is only the button with its status. The text goes to that field and `input` and `change` events are fired on it, so its own binding sees the change. The model is not used.

How it works:

- The button toggles listening: `aria-pressed="true"`, a red button with a stop icon and the visible status `Listening, press Escape to stop` (also announced in a live region, `role="status"`). `Escape` in the field or on the button stops it. With `continuous:false` it also stops by itself after a pause in the speech.
- Interim results (`interim:true`) are shown in grey italics under the field while you speak; they are not in the field yet and are not announced. Each final result is inserted at the caret of the field (at the end when the field was not used), with spaces around it and a capital letter at the start of a sentence. `maxlength` of the field is respected.
- Errors are shown under the field and announced: microphone denied, no microphone, no speech, network, language not supported, on-device not available, not supported, failed.
- There is one microphone: when an instance starts to listen, the one that was listening stops.

__Where the audio goes__:

- **Chrome and Edge** send the audio to the speech servers of Google (Chrome) or Microsoft (Edge) by default: dictation does not work offline and the audio leaves the device. **Safari** uses the recognition of Apple, on the device or on Apple's servers depending on the system and the language. Tell your users.
- **On-device recognition** (`local:true`): the Web Speech API has `processLocally`, `SpeechRecognition.available()` and `SpeechRecognition.install()` (see the [specification](https://webaudio.github.io/web-speech-api/) and [MDN](https://developer.mozilla.org/docs/Web/API/SpeechRecognition/processLocally)). With `local:true` the component asks `available({ langs: [lang], processLocally: true })`; when the language pack is not on the device, it calls `install()` (from the click of the button) and shows `Downloading the on-device language`; then it listens with `processLocally = true`. When the browser does not have this API or the language is not available on the device, it shows `nolocal` and **does not** fall back to the servers. Checked in desktop Chrome 159 (the API is there, English is `downloadable`); the real download and the recognition on the device were not tested.
- **Your own service** (`recognize`): the name of a global `function(blob, lang, next)`. The component records the microphone with `MediaRecorder` (no interim results), and when you stop (or after `maxtime` seconds) calls it with the audio `Blob` (`audio/webm` in Chrome and Firefox, `audio/mp4` in Safari), the language and `next(err, text)`. Send the audio to your server (e.g. Whisper) and call `next(null, text)`. With `recognize` the speech recognition of the browser is not used at all, so it also works in Firefox.
- **Firefox** has no `SpeechRecognition`: without `recognize` the button is disabled with the text of `unsupported` (the own field can still be typed), or hidden with `hide:true`.
- The page must be served over `https` (or `localhost`) to use the microphone.

__Configuration__:

- `label {String}` the label when the tag has no content: of the field, or the text of the button with `target` (default: `''`)
- `mic {String}` the accessible name and tooltip of the button in the own field, and the text of the button with `target` when there is no label (default: `Dictate`)
- `target {String}` CSS selector of an existing `input` or `textarea`; empty creates an own field (default: `''`)
- `multiline {Boolean}` the own field is a `textarea`; `false` is an `input` (default: `true`)
- `rows {Number}` rows of the `textarea` (default: `3`)
- `placeholder {String}` placeholder of the own field (default: `''`)
- `lang {String}` language of the speech, example: `en-US`; empty takes `<html lang>` or the language of the browser (default: `''`)
- `continuous {Boolean}` keeps listening until it is stopped; `false` stops after a phrase (default: `false`)
- `interim {Boolean}` shows the interim results in grey (default: `true`)
- `local {Boolean}` on-device recognition only, see above (default: `false`)
- `recognize {String}` link to a global `function(blob, lang, next)` of your own recognition service, see above (default: `''`)
- `maxtime {Number}` with `recognize`, the recording stops after these seconds; `0` is no limit (default: `60`)
- `hide {Boolean}` hides the button (with `target`, the whole component) when dictation is not possible, instead of showing it disabled with a text (default: `false`)
- `listening {String}` status while listening (default: `Listening, press Escape to stop`)
- `recording {String}` status while recording for `recognize` (default: `Recording, press Escape to stop`)
- `processing {String}` status while `recognize` works (default: `Transcribing`)
- `downloading {String}` status while the on-device language is installed (default: `Downloading the on-device language`)
- `stopped {String}` status after the end (default: `Dictation stopped`)
- `denied {String}` error: the microphone is not allowed (default: `Microphone access was denied. Allow it in the settings of the browser.`)
- `nomic {String}` error: there is no microphone (default: `No microphone was found.`)
- `nospeech {String}` error: nothing was heard (default: `No speech was detected. Try again.`)
- `network {String}` error: the service was not reached (default: `The speech service could not be reached. Check the connection.`)
- `language {String}` error: the language is not supported (default: `This language is not supported for dictation.`)
- `nolocal {String}` error: on-device recognition is not available (default: `On-device dictation is not available for this language in this browser.`)
- `unsupported {String}` the browser cannot dictate (default: `Dictation is not supported in this browser.`)
- `failed {String}` any other error (default: `Dictation failed. Try again.`)
- `disabled {Boolean}` disables the field and the button (default: `false`)
- `required {Boolean}` the own field must not be empty (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after a change of the own field by the user (typing or dictation); `value` is the model
- `result {String}` link to a global `function(text, component)`, executed after each final text was inserted
- `error {String}` link to a global `function(code, component, detail)`; `code` is `denied`, `nomic`, `nospeech`, `network`, `language`, `nolocal` or `failed`; `detail` is the original error when there is one

__Methods__:

- `component.start()` starts listening
- `component.stop()` stops listening (the last results still come)
- `component.toggle()` start or stop, like the button

__Good to know__:

- Browsers: `SpeechRecognition` is in Chrome and Edge (desktop and Android) and in Safari 14.1+ (as `webkitSpeechRecognition`); not in Firefox. `MediaRecorder` (for `recognize`) is in all of them.
- The configuration can be changed in runtime: `SETTER('voiceinput/reconfigure', 'lang:de-DE;continuous:true')`.
- The component supports dark mode (`.ui-dark`), `prefers-reduced-motion` (no pulse), `forced-colors` and 44 px buttons on touch screens.
- jComponent v20, no dependencies.
