---
name: VideoPlayer
description: Video player with its own controls over the native video, seek bar with buffered part and hover time, volume, speed, subtitles, picture in picture, full screen and full keyboard control
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:53
updated: 2026-12-15 14:59
jcomponent: v20
---

# VideoPlayer

Plays a video with controls of its own over the `<video>` of the browser, the same in every browser: play and pause, a seek bar with the buffered part and the time under the pointer, the current time and the duration, volume and mute, speed, subtitles or captions in several languages with an on/off button, picture in picture and full screen. Everything works with the keyboard and with a screen reader.

The model is a URL `String` or an `Object`:

```js
{
	src: '/videos/lesson-1.mp4',
	poster: '/videos/lesson-1.jpg',
	tracks: [
		{ src: '/videos/lesson-1.en.vtt', srclang: 'en', label: 'English', default: true },
		{ src: '/videos/lesson-1.es.vtt', srclang: 'es', label: 'Español' }
	]
}
```

- `tracks` are WebVTT files. `kind` is `subtitles` (default) or `captions`. The track with `default: true` is shown at the start; without one the captions start off and the button turns on the first track.
- Without `src` the player shows the poster (or the `empty` text) and the controls are disabled. A change of `poster` alone does not reload the video.
- A file that cannot be played shows the `error` text.
- The component never writes the model. With `progress` it writes the current time to another path.

__Controls__:

- A click on the video plays or pauses it, a double click switches full screen. The big button in the middle plays it.
- The seek bar follows the pointer (also by dragging, with a finger too), shows the time under the pointer and the buffered part. It is a `slider` for screen readers with the time in words ("1 minute, 5 seconds" with `Intl.DurationFormat`).
- The controls hide after 2.5 seconds of playing without moving the pointer, and come back with the pointer or the focus. They never hide while the focus is inside them or in forced colours.
- **Settings** (the cog) has the speed, the language of the subtitles and, in a narrow player, picture in picture. `Escape` or a click outside closes it.
- In a player narrower than 440 px the volume slider is not shown (the mute button, `M` and the arrows stay) and picture in picture moves to the settings.
- The subtitles are drawn by the component (the native ones are hidden) so they move above the controls while they are visible; the tags of the cues (`<v>`, `<i>`...) are removed and the text is escaped.
- Picture in picture and full screen are hidden where the browser does not have them; on iPhone full screen uses the system player.

__Keyboard__ (when the focus is in the player):

- `Space` or `K` play/pause (`Space` on a button presses the button)
- `J` / `L` back and forward by `skip` seconds; `←` / `→` by 5 seconds
- `↑` / `↓` volume by 10 % (on the seek bar they move by 5 seconds)
- `M` mute, `F` full screen, `C` subtitles on/off
- `0`–`9` jump to 0–90 % of the video; `Home` / `End` to the start and the end
- `PageUp` / `PageDown` on the seek bar move by `skip` seconds
- `Escape` closes the settings

__Configuration__:

- `poster {String}` the poster for a model without one (a `String` model, for example) (default: `''`)
- `aspect {String}` the proportions of the player before and while the video plays, `width/height` or a number (default: `16/9`)
- `loop {Boolean}` plays the video again at the end (default: `false`)
- `muted {Boolean}` starts muted (default: `false`)
- `speeds {String}` the speeds of the settings, separated by commas (default: `0.5,0.75,1,1.25,1.5,2`)
- `skip {Number}` seconds of `J`, `L`, `PageUp` and `PageDown` (default: `10`)
- `locale {String}` a language for the times and numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `normal {String}` the name of the speed `1` (default: `Normal`)
- `play {String}` the accessible name of the play button (default: `Play`)
- `pause {String}` the accessible name of the button while playing (default: `Pause`)
- `mute {String}` the accessible name of the mute button (default: `Mute`)
- `unmute {String}` the accessible name of the button while muted (default: `Unmute`)
- `volume {String}` the accessible name of the volume slider (default: `Volume`)
- `seek {String}` the accessible name of the seek bar (default: `Seek`)
- `settings {String}` the accessible name of the settings button (default: `Settings`)
- `speed {String}` the label of the speed field (default: `Speed`)
- `captions {String}` the accessible name of the subtitles button and the label of the language field (default: `Captions`)
- `off {String}` the option without subtitles (default: `Off`)
- `pip {String}` the accessible name of the picture in picture button (default: `Picture in picture`)
- `fullscreen {String}` the accessible name of the full screen button (default: `Full screen`)
- `exitfullscreen {String}` the accessible name of the button in full screen (default: `Exit full screen`)
- `error {String}` the text when the video cannot be played (default: `The video cannot be played.`)
- `empty {String}` the text without a video and without a poster (default: `No video`)

__Callbacks__:

- `ended {String}` link to a global `function(src, component)`, executed when the video ends (not with `loop`)
- `progress {String}` a path where the current time in seconds (one decimal) is written while the video plays and after a seek, for example `progress:form.watched`

__Good to know__:

- The label is the content of the tag (it can contain markup and `@(...)` translations): it is shown above the player and is the accessible name of the player.
- Files of `MediaRecorder` (WebM without a duration) are read to the end once to know their duration, so the seek bar works with them too.
- The component supports dark mode (`.ui-dark`), forced colours (high contrast) and reduced motion. The player itself is black in both modes.
- The example makes its video in the page (a canvas encoded with WebCodecs, or recorded with `MediaRecorder` where WebCodecs is missing) and its subtitles as Blob URLs, so it works offline.
- jComponent v20, no dependencies.
