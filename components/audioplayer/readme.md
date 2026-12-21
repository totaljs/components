---
name: AudioPlayer
description: Audio player with its own controls over the native audio, seek bar with chapters, back and forward, speed, volume, download, remembered position and full keyboard control
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-18 07:50
updated: 2026-12-18 08:25
jcomponent: v20
---

# AudioPlayer

Plays an audio (a podcast, a lesson, a recording) with controls of its own over the `<audio>` of the browser, the same in every browser: play and pause, a seek bar with the buffered part, the chapters and the time under the pointer, the current time and the duration, back and forward by `skip` seconds, speed, volume and mute, an optional download link and an optional list of chapters. Everything works with the keyboard and with a screen reader. The label is the content of the tag.

The model is a URL `String` or an `Object`:

```js
{
	src: '/podcast/episode-12.mp3',
	title: 'Episode 12: Making the web readable',
	artist: 'The Open Web Show',
	chapters: [
		{ start: 0, title: 'Welcome' },
		{ start: 95, title: 'Why transcripts matter' },
		{ start: '12:40', title: 'Keyboard first' }
	]
}
```

- `chapters[].start` is seconds (`Number`) or a time (`'12:40'`, `'1:02:03'`). The chapters are sorted by `start`.
- Without `src` the controls are disabled and the `empty` text is shown. A file that cannot be played shows the `error` text.
- A change of `title`, `artist` or `chapters` with the same `src` does not stop the audio.
- The component never writes the model. With `progress` it writes the current time to another path.

__Controls__:

- The round button plays and pauses (`aria-pressed`). The skip buttons show their seconds over the arrow.
- The seek bar follows the pointer (also by dragging, with a finger too) and shows the time and the chapter under the pointer. It is a `slider` for screen readers with the time in words ("1 minute, 5 seconds / 2 minutes" with `Intl.DurationFormat`, digits where the browser does not have it) and the current chapter.
- The chapters are marks (gaps) on the seek bar and, with `chapters`, a list of buttons under the controls; the chapter being played has `aria-current="true"`. A click on a chapter plays it from its start.
- In a player narrower than 340 px the volume slider is not shown (the mute button, `M` and the arrows stay).

__Keyboard__ (when the focus is in the player):

- `Space` or `K` play/pause (`Space` on a button presses the button)
- `J` / `L` back and forward by `skip` seconds; `←` / `→` by 5 seconds
- `↑` / `↓` volume by 10 % (on the seek bar they move by 5 seconds)
- `M` mute
- `N` / `P` next and previous chapter (`P` in a chapter after its first 3 seconds goes to its start)
- `0`–`9` jump to 0–90 %; `Home` / `End` to the start and the end
- `PageUp` / `PageDown` on the seek bar move by `skip` seconds

__Configuration__:

- `skip {Number}` seconds of the back and forward buttons, `J`, `L`, `PageUp` and `PageDown` (default: `10`)
- `speeds {String}` the speeds of the speed menu, separated by commas (default: `0.75,1,1.25,1.5,1.75,2`)
- `loop {Boolean}` plays the audio again at the end (default: `false`)
- `muted {Boolean}` starts muted (default: `false`)
- `remember {Boolean}` remembers the position of each `src` in `localStorage` (key `ui-audioplayer`, the 50 newest) and goes on from there next time; not near the start or the end, and never for `data:` URLs (default: `false`)
- `download {Boolean}` shows a link to download the file, named after `title` (default: `false`)
- `chapters {Boolean}` shows the list of chapters under the controls; the marks on the seek bar are always shown (default: `true`)
- `locale {String}` a language for the times and numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `normal {String}` the name of the speed `1` (default: `Normal`)
- `play {String}` the accessible name of the play button (default: `Play`)
- `pause {String}` the accessible name of the button while playing (default: `Pause`)
- `back {String}` the accessible name of the back button, `{0}` is the seconds (default: `Back {0} seconds`)
- `forward {String}` the accessible name of the forward button, `{0}` is the seconds (default: `Forward {0} seconds`)
- `mute {String}` the accessible name of the mute button (default: `Mute`)
- `unmute {String}` the accessible name of the button while muted (default: `Unmute`)
- `volume {String}` the accessible name of the volume slider (default: `Volume`)
- `seek {String}` the accessible name of the seek bar (default: `Seek`)
- `speed {String}` the accessible name of the speed menu (default: `Speed`)
- `chapterslabel {String}` the title of the list of chapters (default: `Chapters`)
- `chapter {String}` the word announced before the title of a chapter after `N` / `P` (default: `Chapter`)
- `downloadlabel {String}` the accessible name of the download link (default: `Download`)
- `error {String}` the text when the audio cannot be played (default: `The audio cannot be played.`)
- `empty {String}` the text without an audio (default: `No audio`)

__Callbacks__:

- `ended {String}` link to a global `function(src, component)`, executed when the audio ends (not with `loop`)
- `progress {String}` a path where the current time in seconds (one decimal) is written while the audio plays and after a seek, for example `progress:form.heard`

__With a Transcript__:

The [Transcript](https://componentator.com/components/transcript/) follows the `<audio>` inside the player: give the player a class and point `target` to it.

```html
<ui-component name="audioplayer" path="episode" class="episode-player">Morning podcast</ui-component>
<ui-component name="transcript" path="episode.cues" config="target:.episode-player">Transcript</ui-component>
```

The model of the player ignores keys it does not know, so `cues` can live in the same object.

__Good to know__:

- **Media Session**: when it plays, the player gives the system the title, the artist and the label (lock screen, media keys, headphones) and handles play, pause, seek back, seek forward, seek to and, with chapters, previous and next track (the chapters). The page has one Media Session: the last player that played owns it, and it is cleared when that player is removed.
- Files of `MediaRecorder` (WebM without a duration) are read to the end once to know their duration, so the seek bar works with them too.
- The configuration can be changed in runtime: `SETTER('audioplayer/reconfigure', 'skip:15')`.
- The example makes its audio in the page (WAV files as Blob URLs), so it works offline.
- The component supports dark mode (`.ui-dark`), forced colours (high contrast), reduced motion and 44 px buttons on touch screens.
- jComponent v20, no dependencies.
