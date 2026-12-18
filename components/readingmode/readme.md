---
name: ReadingMode
description: A reader view of the page, only the main text in a full screen dialog with adjustable size, width, spacing, font and theme
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-18 07:59
updated: 2026-12-18 07:59
jcomponent: v20
---

# ReadingMode

A button opens the main content of the page in a full screen dialog, without menus, side panels, forms or adverts, with clean typography: the visitor chooses the text size, the line width, the line spacing, the font, a light, sepia or dark theme, and whether images are shown. The estimated reading time is shown at the top. The label is the content of the tag.

The model is a `Boolean`: `true` opens the reader, `false` (or empty) closes it. The button and `Escape` set it, so the reader can also be opened from elsewhere with `SET(path, true)`.

```html
<ui-component name="readingmode" path="common.reader">Reading mode</ui-component>
<ui-component name="readingmode" path="common.reader2" config="button:false;source:.post-body"></ui-component>
```

__What goes into the reader__:

- The first element of `source` (default `main, article, [role=main]`, the first in the document order). It is read every time the reader opens, so it shows the current state of the page.
- The reader does not clone the page: it builds a new copy element by element and keeps only text and these elements: paragraphs, headings, lists, definition lists, quotes, code, inline text (`em`, `strong`, `mark`, `abbr`, `time`...), links, images, figures, tables, `br` and `hr`. Any other element (`div`-like containers, custom elements such as `<ui-component>`, `main`, `picture`, `label`) is unwrapped: its content stays, the element does not.
- Left out with their content: `script`, `style`, `noscript`, `template`, `iframe`, `object`, `embed`, `form` and its controls, `button`, `canvas`, `svg`, `audio`, `video`, `dialog`; also `nav`, `aside`, `footer`, the landmark and widget roles (`navigation`, `complementary`, `search`, `banner`, `contentinfo`, `dialog`, `toolbar`, `menu`, `tablist`, `tooltip`), `[hidden]`, `[aria-hidden=true]`, the usual advert classes (`.ad`, `.ads`, `.advert`, `.advertisement`, `.sponsored`, `[data-ad]`), anything with `data-noreader`, and every element that is not displayed on the page. `remove` adds more selectors.
- Attributes: only `lang`, `dir`, `title`, `href`, `alt`, `width`/`height` of images and the structural ones of lists, tables and dates. `on*` handlers, `style`, `class` and every other attribute are dropped, so __no script of the page runs again__ and no component starts again. Links keep only `http`, `https`, `mailto` and `tel` (and in-page `#` links); images keep `http(s)`, `data:image` and `blob:` sources, with their `alt`.
- __No duplicate ids__: ids get a prefix unique to the instance, and in-page links (`#loans`) and table `headers` point to the prefixed copies. A click on an in-page link scrolls the reader and moves the focus there without changing the address of the page.
- Terms of the Glossary component come back as plain words.
- Without an `h1` in the content, the title of the document is shown as the heading. With no text at all, `empty` is shown.
- The reading time is the number of words (`Intl.Segmenter`, so it also counts languages without spaces) divided by `wpm`, rounded and at least one minute, written with `Intl.NumberFormat` in the language of the content (`5 minutes`, `5 minutos`).

__Keyboard and screen readers__:

- A native modal `<dialog>` opened with `showModal()` and `aria-modal="true"`, named by the label: the rest of the page is inert, `Tab` stays inside, `Escape` or the close button closes it and the focus returns to the element that opened it (the button, or whatever had the focus when the model was set).
- On opening, the focus goes to the text (`tabindex="-1"`), so a screen reader starts reading it and the arrow keys scroll it.
- `Display` is a disclosure button (`aria-expanded`) with the settings: text size with `−` and `+` buttons and the current size in a polite live region, then radio groups in `fieldset`/`legend` for the width, spacing, font and theme, and a checkbox for images. Selected options show a tick and a thicker border, not only a colour. Buttons are 44 px high, and so are the options on touch screens (`pointer: coarse`). Below 560 px the bar shows only the icons; the buttons keep their names for screen readers and as a `title`.
- Print prints only the text (the bar and the settings are hidden).

__Preferences__:

| Preference | Values | Default |
| --- | --- | --- |
| Text size | `sizes`, in percent of 18 px (`1.125rem`) | `100` |
| Line width | narrow `50ch`, medium `66ch`, wide `85ch` | medium |
| Line spacing | normal `1.6`, relaxed `1.8`, loose `2.1` | normal |
| Font | sans serif (system), serif (Charter, Georgia), readable (Verdana, Tahoma) | sans serif |
| Theme | light, sepia, dark | dark when the page is in dark mode (`.ui-dark`) or the system prefers dark, else light |
| Images | shown or hidden | `images` |

They are saved in `localStorage` under `storage` after every change and used the next time on any page with the same key. `storage:` (empty) keeps them only while the page is open.

__With A11yPanel__ (the classes it puts on `<html>`):

- `ui-a11ypanel-font`: the font is `readable` (the font of A11yPanel, `--ui-a11ypanel-font`) and the font group is disabled with the text of `forced`.
- `ui-a11ypanel-spacing`: the spacing is `loose` and the spacing group is disabled the same way (A11yPanel's text spacing applies inside the reader too).
- `ui-a11ypanel-contrast`: the themes use pure black and white text.
- `ui-a11ypanel-text` / `ui-a11ypanel-zoom`: the reader is sized in `rem` and keeps the size of the screen, so the text size of A11yPanel multiplies the size of the reader. `ui-a11ypanel-motion` and `ui-a11ypanel-links` apply as on the rest of the page.

__Configuration__:

- `source {String}` CSS selector of the main content, the first match is used (default: `main, article, [role=main]`)
- `remove {String}` more CSS selectors left out of the reader, added to the built-in list (default: `''`)
- `button {Boolean}` shows the button that opens the reader; `false` renders nothing and the reader is opened with the model (default: `true`)
- `icon {String}` Total.js icon of the button (default: `ti ti-book-open`)
- `print {Boolean}` shows the print button in the reader (default: `true`)
- `images {Boolean}` images are shown until the visitor chooses (default: `true`)
- `sizes {String}` the text sizes in percent, from 50 to 400, separated by commas; `100` is always added (default: `87,100,112,125,150,175,200`)
- `wpm {Number}` words per minute for the reading time (default: `220`)
- `storage {String}` the `localStorage` key of the preferences, empty does not save them (default: `ui-readingmode`)
- `locale {String}` a language for the reading time and the percentages, example `es-ES`; empty is the `lang` of the content, of the page or of the browser (default: `''`)
- `label {String}` the text of the button and the name of the dialog when the tag has no content (default: `Reading mode`)
- `settings {String}` the button that shows the settings (default: `Display`)
- `printtext {String}` the print button (default: `Print`)
- `close {String}` the accessible name of the close button (default: `Close`)
- `readtime {String}` the text before the reading time (default: `Reading time`)
- `sizetext {String}` the name of the text size group (default: `Text size`)
- `smaller {String}` the accessible name of `−` (default: `Smaller text`)
- `larger {String}` the accessible name of `+` (default: `Larger text`)
- `widthtext {String}` the name of the line width group (default: `Line width`)
- `narrow {String}` (default: `Narrow`)
- `medium {String}` (default: `Medium`)
- `wide {String}` (default: `Wide`)
- `linetext {String}` the name of the line spacing group (default: `Line spacing`)
- `normal {String}` (default: `Normal`)
- `relaxed {String}` (default: `Relaxed`)
- `loose {String}` (default: `Loose`)
- `fonttext {String}` the name of the font group (default: `Font`)
- `sans {String}` (default: `Sans serif`)
- `serif {String}` (default: `Serif`)
- `readable {String}` (default: `Readable`)
- `themetext {String}` the name of the theme group (default: `Theme`)
- `light {String}` (default: `Light`)
- `sepia {String}` (default: `Sepia`)
- `dark {String}` (default: `Dark`)
- `imagestext {String}` the images checkbox (default: `Show images`)
- `forced {String}` the note under a group that A11yPanel controls (default: `Set in the accessibility preferences`)
- `empty {String}` shown when the source has no text (default: `There is no text to show.`)

__Callbacks__:

- `change {String}` link to a global `function(open, component)`, executed when the visitor opens (`true`) or closes (`false`) the reader

__Good to know__:

- The dialog is added at the end of `<body>` when the reader opens for the first time and removed with the component; its content is emptied on closing.
- Mark parts of the content that make no sense in the reader (share buttons, "related posts") with `data-noreader`.
- The images of the copy load from the same addresses as the page (`currentSrc` of responsive images), lazily.
- Two instances with different paths and sources are independent; instances with the same `storage` share the preferences.
- Texts changed with `reconfigure` are used the next time the reader opens.
- Dark mode (`.ui-dark`) for the button, its own three themes for the reader, `forced-colors`, `prefers-reduced-motion` for in-page scrolling. Uses `<dialog>.showModal()` (Chrome 37, Firefox 98, Safari 15.4) and `:has()` for the styles of the selected options (Chrome 105, Firefox 121, Safari 15.4).
- jComponent v20, no dependencies.
