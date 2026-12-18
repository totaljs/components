---
name: ImageAnnotate
description: Annotations over an image with rectangles, ellipses, arrows, freehand lines and text, with colour and line width, select, move, resize, undo and redo, full keyboard control, a read-only mode and export to PNG
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 13:00
updated: 2026-12-18 08:28
jcomponent: v20
---

# ImageAnnotate

Draws notes over an image: feedback on a screenshot of a design, a mark on a photo of a damage, a place on a plan. The tools are rectangle, ellipse, arrow, freehand and text, each with a colour and a line width. Annotations can be selected, moved, resized and deleted, every change can be undone and redone, and everything works with the keyboard. With `readonly` it only shows the annotations. `self.export()` makes a PNG of the image with the annotations.

The image is the `src` of the configuration; the model is an `Array` of annotations. The positions are **relative to the image** (`0`–`1` of its width and height), so they stay in place at any size of the image. The widths and the text sizes are in **pixels of the image** (at its natural size), so the drawing keeps its proportions too.

```js
[
	{ type: 'rect', x: 0.05, y: 0.7, w: 0.15, h: 0.13, color: '#E53935', width: 6 },
	{ type: 'ellipse', x: 0.6, y: 0.4, w: 0.2, h: 0.4, color: '#FFD60A', width: 6 },
	{ type: 'arrow', x1: 0.32, y1: 0.88, x2: 0.2, y2: 0.8, color: '#E53935', width: 6 },
	{ type: 'pen', points: [[0.1, 0.5], [0.12, 0.52], [0.15, 0.5]], color: '#1E66F5', width: 5 },
	{ type: 'text', x: 0.33, y: 0.8, text: 'Bigger button', color: '#E53935', size: 34 }
]
```

- `rect` and `ellipse`: `x`, `y` the top left corner, `w`, `h` the size (the ellipse fills that box).
- `arrow`: from `x1`, `y1` to the head at `x2`, `y2`.
- `pen`: `points` is an array of `[x, y]`.
- `text`: `x`, `y` the top left corner, `text` (up to 500 characters), `size` the size of the letters.
- `color` is a CSS colour (`#RRGGBB`, `rgb()`, `hsl()`, a name); `width` is the width of the line.
- Numbers are rounded to 4 decimals. An annotation without a known `type` (or a text without `text`) is dropped. An empty model is `[]`; the component writes a new array after every change.
- A new value of the model from outside (`SET`) starts a new history.

__Drawing__:

- **Rectangle**, **Ellipse**, **Arrow**: drag over the image. With `Shift` the rectangle is a square and the ellipse a circle.
- **Freehand**: draw with the mouse, a pen or a finger.
- **Text**: click where it goes, type and press `Enter` (`Escape` cancels). With **Select**, a double click on a text (or `Enter`) edits it; an empty text deletes it.
- **Select**: click an annotation to select it and drag it to move it. The corners resize it (the ends of an arrow move them). Click the image to select nothing.
- The colour and the width of the toolbar are used for the next annotations and change the selected one. The width of the toolbar is in pixels of the screen and is stored in pixels of the image.
- An annotation is always kept inside the image.

__Keyboard__ (when the focus is on the image):

- `V` select, `R` rectangle, `E` ellipse, `A` arrow, `P` freehand, `T` text
- `Enter` with a shape tool adds a shape in the middle of the image and selects it; with the text tool it opens the text field; with a selected text it edits it
- `N` / `Shift+N` select the next / previous annotation (it is announced, for example "Arrow (2/5)")
- arrows move the selected annotation by 1 % (`Shift` 5 %), `Alt` + arrows change its size (the head of an arrow, the size of a text); a series of keys is one undo step
- `Delete` or `Backspace` deletes it, `Escape` selects nothing
- `Ctrl+Z` / `Cmd+Z` undo, `Ctrl+Shift+Z` / `Cmd+Shift+Z` / `Ctrl+Y` redo
- freehand lines are drawn with a pointer only

__Accessibility__:

- The image is an `application` named by the label (the content of the tag) and a summary of the annotations ("3 annotations: Ellipse, Text: The house, Arrow"); in `readonly` it is an `img` with the same name.
- The tools are toggle buttons with `aria-pressed`, a tooltip with the shortcut and `aria-keyshortcuts`; the current tool is filled and has a bar under it, so it is not shown only by colour.
- New, selected and deleted annotations and the tool changes are announced politely. Focus is visible on every control; buttons and fields are 44 px.
- Texts are drawn with a halo of the opposite lightness so they can be read over any image.
- Dark mode and forced colours (high contrast) are supported; the annotations keep their own colours.

__Configuration__:

- `src {String}` the URL of the image (default: `''`)
- `alt {String}` the alternative text of the image (default: `''`)
- `height {Number}` the maximal height of the image in pixels; `0` is the width of the component (default: `0`)
- `readonly {Boolean}` shows the annotations only, without the toolbar (default: `false`)
- `tool {String}` the tool at the start: `select`, `rect`, `ellipse`, `arrow`, `pen` or `text` (default: `rect`)
- `color {String}` the colour at the start; also the colour of annotations of the model without one (default: `#E53935`)
- `width {Number}` the line width at the start in pixels of the screen; also the width in pixels of the image of annotations without one (default: `4`)
- `widths {String}` the line widths of the toolbar in pixels, separated by commas (default: `2,4,6,8`)
- `fontsize {Number}` the size of a new text in pixels of the screen; also the size of texts without one (default: `18`)
- `select {String}` the name of the select tool (default: `Select`)
- `rect {String}` the name of the rectangle tool and of a rectangle (default: `Rectangle`)
- `ellipse {String}` the name of the ellipse tool and of an ellipse (default: `Ellipse`)
- `arrow {String}` the name of the arrow tool and of an arrow (default: `Arrow`)
- `pen {String}` the name of the freehand tool and of a freehand line (default: `Freehand`)
- `text {String}` the name of the text tool and of a text (default: `Text`)
- `colour {String}` the accessible name of the colour field (default: `Colour`)
- `linewidth {String}` the accessible name of the width field (default: `Line width`)
- `undo {String}` the accessible name of the undo button (default: `Undo`)
- `redo {String}` the accessible name of the redo button (default: `Redo`)
- `remove {String}` the accessible name of the delete button, also announced after a deletion (default: `Delete`)
- `placeholder {String}` the placeholder and accessible name of the text field (default: `Type and press Enter`)
- `empty {String}` the text without an image (default: `No image`)
- `count {String}` the number of annotations in the accessible name, `{0}` is the number (default: `{0} annotations`)
- `locale {String}` a language for the numbers, example: `es-ES`; empty is the language of the page (default: `''`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed once after each change by the user (a drawing, a move, a resize, a deletion, a colour, an undo...); `value` is the new array

__Methods__:

- `component.export(callback, [type])` makes an image of the image with the annotations at the natural size of the image and calls `callback(dataurl)`; `type` is `image/png` (default), `image/jpeg` or `image/webp`. It calls `callback(null)` without an image or when the image comes from another origin without CORS (the browser does not let the page read it). Example: `FIND('#notes').export(function(url) { ... })` with `$id:notes` in `config`.

__Good to know__:

- A `:` in a value of the `config` attribute is escaped as `\:` (`src:https\://example.com/a.jpg`); long URLs and data URLs are easier from the code: name the instance with `$id:notes` in `config` and call `CONFIG('#notes', { src: url })` when the page is ready (`ON('ready', fn)`), as the example does.
- The image can be any URL the page can show; only `export()` needs the same origin or CORS.
- The example makes its images as SVG data URLs in the page, so it works offline.
- jComponent v20, no dependencies.
