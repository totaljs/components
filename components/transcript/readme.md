---
name: Transcript
description: Interactive transcript of a video or an audio that highlights the line being played, jumps to a line on click, and can be searched, copied and downloaded
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-18 07:50
updated: 2026-12-18 07:50
jcomponent: v20
---

# Transcript

Shows the transcript of a video or an audio as a list of lines with their time and speaker. It follows the media of `target`: the line being played is highlighted (`aria-current="true"`) and kept in view, and a click (or `Enter`) on a line moves the media there. It has a search box, a "follow" button, copy and download as a text file. Without `target` it is a static transcript (plain text, no buttons). The label is the content of the tag.

The model is only read, never written. It is an `Array` of cues or a WebVTT `String`:

```js
[
	{ start: 0, end: 4, text: 'Welcome back to the show.', speaker: 'Anna' },
	{ start: 4, end: 8.5, text: 'Why should every video have one?', speaker: 'Anna' },
	{ start: '00:08.5', text: 'Because not everybody can hear it.', speaker: 'Ben' }
]
```

- `start` and `end` are seconds (`Number`) or times (`'01:05'`, `'00:01:05.500'`). Without `end` a cue lasts until the next one (5 seconds the last one). The cues are sorted by `start`. `text` is plain text (new lines are kept); `speaker` is optional.
- **WebVTT**: the header, `NOTE`, `STYLE` and `REGION` blocks and the identifiers of the cues are skipped; times with or without hours; the settings after the times (`align:start`) are ignored; cues of several lines keep their lines. `<v Speaker>` (also `<v.class Speaker>`) gives the speaker; a later line of another voice keeps the name in its text (`Ana: It opens in March.`). Other tags (`<i>`, `<b>`, `<c>`, timestamps) are removed and the entities (`&amp;`, `&#233;`...) are decoded.
- With `src` the WebVTT file is loaded from that URL and the model is not used (`path` can be left out). While it loads the list shows `loading`; when it fails, `error`.

__The media__:

- `target` is a CSS selector of a `<video>` or an `<audio>`, or of an element that has one inside, for example a [VideoPlayer](https://componentator.com/components/videoplayer/) or an [AudioPlayer](https://componentator.com/components/audioplayer/): `target:.lesson-player`. The media is looked for every second while it is missing or when it was replaced, so the order of the components on the page does not matter.
- The highlight follows `timeupdate` and `seeked` of the media. The list scrolls (never the page) so the current line is in its upper third, smoothly unless the user prefers reduced motion.
- When the user scrolls the list (wheel, touch, keyboard), the list stops following for `followdelay` seconds. The **Follow** button (`aria-pressed`) turns the following off and on; turning it on scrolls to the current line at once.
- A click on a line sets the time of the media to its start and, with `autoplay`, plays it if it was paused.

__Search__:

- The box finds the text in every line without caring about upper case or accents (`cafe` finds `café`). The matches are marked with `<mark>`. With `filter` the lines without a match are hidden; without `filter` they stay and only the matches are marked.
- The number of matches is shown under the toolbar and announced (`role="status"`). `Enter` goes to the first match, `Escape` or the × button clears the search.

__Keyboard__:

- The lines are buttons in a list with one tab stop: `↑` / `↓` move to the previous and next visible line, `PageUp` / `PageDown` by a page, `Home` / `End` to the first and the last. `Enter` or `Space` plays from that line.
- While the focus is not in the list, the tab stop moves with the line being played.
- The name of each line is its time in words ("1 minute, 5 seconds" with `Intl.DurationFormat`), the speaker and the text. The visible time is `mm:ss` (`h:mm:ss` when the transcript is longer than an hour).

__Configuration__:

- `label {String}` the accessible name of the transcript when the tag has no content (default: `Transcript`)
- `target {String}` CSS selector of the `<video>`/`<audio>` or of an element with one inside; empty is a static transcript (default: `''`)
- `src {String}` URL of a WebVTT file to load instead of the model (default: `''`)
- `follow {Boolean}` keeps the current line in view (default: `true`)
- `followdelay {Number}` seconds without following after the user scrolled the list (default: `5`)
- `autoplay {Boolean}` a click on a line plays the media when it is paused (default: `true`)
- `search {Boolean}` shows the search box (default: `true`)
- `filter {Boolean}` hides the lines without a match; `false` only marks the matches (default: `true`)
- `speakers {Boolean}` shows the speakers, the name once when the speaker changes (default: `true`)
- `copy {Boolean}` shows the copy button (default: `true`)
- `download {Boolean}` shows the download button (default: `true`)
- `filename {String}` the name of the downloaded file (default: `transcript.txt`)
- `height {Number}` the maximum height of the list in px, it scrolls inside; `0` is no limit and no following (default: `360`)
- `locale {String}` a language for the times, example: `es-ES`; empty is the language of the page (default: `''`)
- `placeholder {String}` the placeholder and accessible name of the search box (default: `Search`)
- `clear {String}` the accessible name of the button that clears the search (default: `Clear the search`)
- `followlabel {String}` the accessible name of the follow button (default: `Follow the media`)
- `copylabel {String}` the accessible name of the copy button (default: `Copy the transcript`)
- `downloadlabel {String}` the accessible name of the download button (default: `Download as text`)
- `copied {String}` the status after a copy (default: `The transcript was copied`)
- `matches {String}` the status with several matches, `{0}` is the number (default: `{0} matches`)
- `match {String}` the status with one match (default: `1 match`)
- `nomatch {String}` the status without matches (default: `No matches`)
- `empty {String}` the text without cues (default: `No transcript`)
- `loading {String}` the text while `src` loads (default: `Loading the transcript…`)
- `error {String}` the text when `src` cannot be loaded (default: `The transcript cannot be loaded.`)

__Callbacks__:

- `select {String}` link to a global `function(cue, component)`, executed when the user chooses a line; `cue` is `{ start, end, text, speaker }` with the times in seconds

__Good to know__:

- Without cues the search box, copy and download are disabled.
- Copy and download make the same text, one line per cue: `[01:05] Anna: Welcome back to the show.`
- With a VideoPlayer: `<ui-component name="videoplayer" path="lesson" class="lesson-player"></ui-component>` and `<ui-component name="transcript" path="lesson.cues" config="target:.lesson-player"></ui-component>`. With an AudioPlayer it is the same (`target` to the AudioPlayer element).
- The configuration can be changed in runtime: `SETTER('transcript/reconfigure', 'filter:false')`.
- The example makes its audio in the page (a WAV file as a Blob URL), so it works offline.
- The component supports dark mode (`.ui-dark`), forced colours (high contrast), reduced motion and 44 px buttons on touch screens.
- jComponent v20, no dependencies.
