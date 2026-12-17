---
name: Loading
description: Singleton loading indicator with a spinner or a top line, shown and hidden through SETTER calls with an optional text
author: Peter Širka
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2016-02-19 14:24
updated: 2026-12-17 09:32
jcomponent: v19,v20
---

# Loading

- it automatically assigns flags `@showloading` and `@hideloading`

__Configuration__:

- __NEW__: `style {Number}` a loading style (default: `1`)
	- `1`: animated spinner in the center of window with the text below it
	- `2`: a line at the top of window
- the color is taken from the CSS variable `--color`

__Usage__:

- `SETTER('loading/show', [text])` - shows loading (`text` optional)
- `SETTER('loading/hide', [sleep])` - hides loading (`sleep` optional and in milliseconds)
