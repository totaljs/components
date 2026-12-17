---
name: A11yPanel
description: Accessibility preferences for visitors (text size, contrast, spacing, links, cursor, animations, font), saved in the browser and applied to the page
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-17 11:57
updated: 2026-12-17 12:01
jcomponent: v20
---

# A11yPanel

A panel where visitors choose how they want to read the page: a bigger text size, higher contrast, readable spacing, underlined links, a larger cursor, no animations and a readable font. It opens from a floating button in a corner, from a normal button, or it sits in the page (a settings page). The label is the content of the tag.

__It complements accessible markup, it does not replace it.__ It is not an "overlay that fixes the site": it does not repair missing labels, headings, alternative texts, contrast or keyboard support, and it does not make a page conform to WCAG or any law. Build the page accessible first; this panel only offers a few personal preferences on top. Browsers and systems already have most of these settings (zoom, high contrast, reduced motion): the panel does not replace them either.

The model is an `Object` with the preferences, or `null` when the visitor has not chosen anything:

```js
{ text: 125, contrast: false, spacing: true, links: true, cursor: false, motion: false, font: false, guide: false }
```

- `text {Number}` text size in percent, `100` is the normal size.
- `contrast`, `spacing`, `links`, `cursor`, `motion`, `font`, `guide` `{Boolean}`.
- `null` (or a missing key) follows the system: `contrast` is on when the system asks for more contrast (`prefers-contrast: more`) and `motion` is on when it asks for reduced motion (`prefers-reduced-motion: reduce`). While the model is `null` the panel follows the changes of the system.
- Every change by the visitor writes a complete object, so the model can be stored on the server for a signed-in user and set back with `SET(path, prefs)`.

__What each preference does on the page__ (classes and a variable on `<html>`, all prefixed `ui-a11ypanel-`):

| Preference | On `<html>` | Effect |
| --- | --- | --- |
| `text` with `scale:font` | `ui-a11ypanel-text` + `--ui-a11ypanel-text: 1.25` | `font-size` of `<html>` multiplied: it only enlarges what is sized in `rem` or `em` |
| `text` with `scale:zoom` | `ui-a11ypanel-zoom` + `--ui-a11ypanel-text` | CSS `zoom` of the whole page: it also enlarges pages sized in `px` |
| `contrast` | `ui-a11ypanel-contrast` | `filter: contrast(1.35)` on `<html>`; off in Windows high contrast (`forced-colors`) |
| `spacing` | `ui-a11ypanel-spacing` | WCAG 1.4.12 text spacing: line height 1.5, letter spacing 0.12em, word spacing 0.16em, 2em after paragraphs |
| `links` | `ui-a11ypanel-links` | every `a[href]` underlined |
| `cursor` | `ui-a11ypanel-cursor` | a 40 px arrow, hand and text cursor (SVG) with a white outline |
| `motion` | `ui-a11ypanel-motion` | CSS animations and transitions end at once, smooth scrolling off |
| `font` | `ui-a11ypanel-font` | a plain sans-serif font (`Verdana, Tahoma, Segoe UI, system-ui`) except icons and code |
| `guide` | nothing | only a value in the model, for ReadingGuide (below) |

The classes are hooks too: your CSS can react to them (`html.ui-a11ypanel-contrast .card { border-color: #000; }`). Variables you can set on `<html>`: `--ui-a11ypanel-base` (the base `font-size` of your page when it is not `100%`, example `62.5%`), `--ui-a11ypanel-contrast` (the filter amount, default `1.35`) and `--ui-a11ypanel-font` (the font of `font`).

__Keyboard and screen readers__:

- The panel opens in a modal `<dialog>` named by the label: focus goes to the first option, `Tab` stays inside while it is open, `Escape`, the close button or a click outside closes it and the focus returns to the button. The button has `aria-haspopup="dialog"` and `aria-expanded`.
- The text size is a `radiogroup`: arrows move and select, `Home`/`End` go to the ends. The other options are `switch` buttons with `aria-checked`. Selected states are shown by shape too (a tick, the thumb position, a thicker border), not only by colour.
- The texts of the panel grow with the chosen text size and wrap; the dialog scrolls when it does not fit (checked at 200 % on a 375 px screen).
- With `display:embed` the panel is a `group` in the page, without a button.

__Saving and restoring__:

- With `storage` (default `ui-a11y`) the preferences are saved in `localStorage` of the browser after every change and restored when the page loads, if the application did not set the model. `Reset` removes them and sets the model to `null`.
- The component applies them when it starts. To apply them before the first paint (no flash of the normal page), add this in `<head>`, after the CSS of the component, with the same key:

```html
<script>
(function(){try{var p=JSON.parse(localStorage.getItem('ui-a11y'));if(!p)return;var h=document.documentElement;['contrast','spacing','links','cursor','motion','font'].forEach(function(k){p[k]&&h.classList.add('ui-a11ypanel-'+k);});if(p.text&&p.text!=100){h.classList.add('ui-a11ypanel-zoom');h.style.setProperty('--ui-a11ypanel-text',p.text/100);}}catch(e){}})();
</script>
```

  With `scale:font` change `ui-a11ypanel-zoom` to `ui-a11ypanel-text` in the snippet.

__Configuration__:

- `label {String}` the name of the panel and of the button when the tag has no content (default: `Accessibility`)
- `display {String}` `float` a round button fixed in a corner, `button` a normal button where the tag is, `embed` the panel in the page without a button (default: `float`)
- `position {String}` the corner of `float`: `br`, `bl`, `tr` or `tl` (default: `br`)
- `icon {String}` Total.js icon of the button (default: `ti ti-sliders-h`)
- `options {String}` the options shown, in this order, separated by commas: `text`, `contrast`, `spacing`, `links`, `cursor`, `motion`, `font`, `guide` (default: `text,contrast,spacing,links,cursor,motion`)
- `sizes {String}` the text sizes in percent, from 50 to 400 (default: `100,125,150,200`)
- `scale {String}` how `text` enlarges the page: `font` (the `font-size` of `<html>`, for pages in `rem`/`em`) or `zoom` (CSS `zoom`, for pages in `px`, like most Total.js UI components) (default: `zoom`)
- `storage {String}` the `localStorage` key, empty does not save anything in the browser (default: `ui-a11y`)
- `locale {String}` a language for the percentages, example `es-ES`; empty is the language of the page or of the browser (default: `''`)
- `textsize {String}` the name of the text size group (default: `Text size`)
- `contrast {String}` the name of the contrast switch (default: `Higher contrast`)
- `spacing {String}` the name of the spacing switch (default: `Readable spacing`)
- `links {String}` the name of the links switch (default: `Underline links`)
- `cursor {String}` the name of the cursor switch (default: `Larger cursor`)
- `motion {String}` the name of the animations switch (default: `Stop animations`)
- `font {String}` the name of the font switch (default: `Readable font`)
- `guide {String}` the name of the reading guide switch (default: `Reading guide`)
- `reset {String}` the text of the reset button (default: `Reset`)
- `close {String}` the accessible name of the close button (default: `Close`)

__Callbacks__:

- `change {String}` link to a global `function(prefs, component)`, executed after a change by the visitor; `prefs` is the new model (`null` after `Reset`)

## Use it with ReadingGuide

The two components do not depend on each other. Add `guide` to `options` and bind ReadingGuide to the `guide` key of the same model: the switch of the panel turns the guide on and off, and `Escape` or the button of the guide updates the panel. The choice is saved with the other preferences.

```html
<ui-component name="a11ypanel" path="common.a11y" config="options:text,contrast,spacing,links,cursor,motion,guide"></ui-component>
<ui-component name="readingguide" path="common.a11y.guide"></ui-component>
```

__Good to know__:

- One model for the page: instances bound to the same path (a floating button and a settings page) stay in sync. Instances with different paths would overwrite each other's classes on `<html>`.
- `text` with `scale:font` does nothing on pages sized only in `px` (like most Total.js UI components), that is why `zoom` is the default; in both cases you can also tell visitors about the zoom of the browser (`Ctrl` / `Cmd` and `+`), which is always the better tool. CSS `zoom` does not change media queries, so a wide layout stays wide.
- `motion` stops CSS animations and transitions only, not animations driven by JavaScript, videos or GIFs. Your scripts can check `document.documentElement.classList.contains('ui-a11ypanel-motion')`.
- `contrast` is a filter on the whole page: it darkens greys and saturates colours; it is not a replacement for real contrast in your design.
- The cursor is a custom SVG cursor (40 px); some systems limit the size of custom cursors and the operating system's own cursor setting is larger and works everywhere.
- When the component is removed, the preferences stay on `<html>` (they are the visitor's choice); the next instance takes over.
- `localStorage` can be unavailable (private mode, blocked storage): then the preferences last until the page is closed.
- The configuration can be changed in runtime: `SETTER('a11ypanel/reconfigure', 'options:text,links')`.
- Dark mode (`.ui-dark`), `prefers-reduced-motion`, `forced-colors`, 44 px targets. Uses `<dialog>.showModal()` (Chrome 37, Firefox 98, Safari 15.4) and CSS `zoom` for `scale:zoom` (Firefox 126).
- jComponent v20, no dependencies.
