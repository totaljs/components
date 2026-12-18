---
name: ShortcutsHelp
description: The "?" dialog with the keyboard shortcuts of the app, grouped, with keys for Mac or Windows/Linux and a filter
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-17 11:52
updated: 2026-12-17 11:52
jcomponent: v20
---

# ShortcutsHelp

Lists the keyboard shortcuts of the app in a modal dialog that opens with `?` (as in Gmail, GitHub or Slack). The shortcuts are grouped, the keys are drawn as `<kbd>` with the labels of the platform (`⌘ ⌥ ⇧ ⌃` on a Mac, `Ctrl Alt Shift` elsewhere) and a filter box finds a shortcut by its description, group or keys. The title is the content of the tag (`config.title` when it is empty).

The model is an `Array` of objects:

```js
SET('help.shortcuts', [
	{ keys: 'mod+s', description: 'Save', group: 'File' },
	{ keys: 'g i', description: 'Go to inbox', group: 'Navigation' },
	{ keys: ['/', 'mod+k'], description: 'Search', group: 'Navigation' }
]);
```

- `keys {String|Array}`: keys joined by `+` (`ctrl+shift+p`), a sequence separated by spaces (`g i`: press `G`, then `I`), and alternatives separated by commas (`j, down`) or given as an array.
- `description {String}`: what the shortcut does.
- `group {String}`: optional. Groups keep the order of their first item; items without a group are shown first, without a heading.

Names of keys: `mod` (`⌘` on a Mac, `Ctrl` elsewhere), `cmd`/`meta`/`win` (`⌘` on a Mac, `Win` elsewhere), `ctrl`, `alt`/`option`, `shift`, `enter`, `esc`, `tab`, `space`, `backspace`, `del`/`delete`, `ins`, `up`, `down`, `left`, `right`, `plus` (the `+` key), `comma`, `f1`…`f12` and any single character. Other words are shown as written, with a capital letter. On a Mac the modifiers are put in the order of Apple (`⌃ ⌥ ⇧ ⌘`) and shown without `+`. The aliases of `j-Shortcuts` are understood too: `save`, `selectall`, `copy`, `clone`, `undo`, `redo`, `remove` and `refresh`.

- `?` (`Shift+/` on a US keyboard; the component compares `event.key`, so it works on any layout) opens the dialog when the focus is not in a text field, a `select` or an editable element.
- The dialog is a native `<dialog>` opened with `showModal()`: the page behind is inert, `Tab` stays in the dialog (and may reach the browser toolbar, as the browser decides), `Escape` closes it. The focus starts in the filter box and goes back to the element that had it when the dialog closes. A click on the backdrop closes it too.
- In the filter box, the first `Escape` clears the text and the next one closes the dialog; `PageUp` and `PageDown` scroll the list.
- Screen readers: the dialog is named by the title; every shortcut is read in words (`Command + S`, `G then I`, `J or Down arrow`), the drawn keys are hidden from them; when nothing matches the filter, `empty` is announced (`role="status"`).
- `inline: true` shows the list in the page, without the dialog, the `?` key or the close button (for a help page).

__Configuration__:

- `title {String}` the title when the tag has no content (default: `Keyboard shortcuts`)
- `key {String}` the key that opens the dialog, compared with `event.key` and without `Ctrl`, `Alt` or `Cmd`; empty turns it off (default: `?`)
- `filter {Boolean}` shows the filter box (default: `true`)
- `inline {Boolean}` shows the list in the page instead of a dialog (default: `false`)
- `platform {String}` the labels of the keys: `auto` (from the browser), `mac` or `other` (default: `auto`)
- `search {String}` the accessible name and the placeholder of the filter box (default: `Filter shortcuts`)
- `empty {String}` the text when no shortcut matches (default: `No shortcuts found`)
- `close {String}` the accessible name of the close button (default: `Close`)
- `or {String}` the word between alternatives (default: `or`)
- `then {String}` the word between the keys of a sequence (default: `then`)
- `ctrl {String}` the name of Control: label outside a Mac, spoken everywhere (default: `Ctrl`)
- `alt {String}` the name of Alt outside a Mac (default: `Alt`)
- `option {String}` the spoken name of `⌥` on a Mac (default: `Option`)
- `shift {String}` the name of Shift: label outside a Mac, spoken everywhere (default: `Shift`)
- `cmd {String}` the spoken name of `⌘` on a Mac (default: `Command`)
- `win {String}` the name of `cmd`/`meta`/`win` outside a Mac (default: `Win`)
- `enter {String}` the name of Enter (default: `Enter`)
- `esc {String}` the name of Escape (default: `Esc`)
- `backspace {String}` the name of Backspace (default: `Backspace`)
- `delete {String}` the name of Delete (default: `Delete`)
- `insert {String}` the name of Insert (default: `Insert`)
- `tab {String}` the name of Tab (default: `Tab`)
- `space {String}` the name of the space bar (default: `Space`)
- `up {String}` the spoken name of `↑` (default: `Up arrow`)
- `down {String}` the spoken name of `↓` (default: `Down arrow`)
- `left {String}` the spoken name of `←` (default: `Left arrow`)
- `right {String}` the spoken name of `→` (default: `Right arrow`)

__Callbacks__:

- `opened {String}` link to a global `function(opened, component)`, executed when the dialog opens (`true`) or closes (`false`)

__Methods__:

- `SETTER('shortcutshelp/show')` opens the dialog
- `SETTER('shortcutshelp/hide')` closes it
- `SETTER('shortcutshelp/toggle')` opens or closes it

`SETTER` calls every instance: use one dialog per page.

__With j-Shortcuts__:

ShortcutsHelp only lists and explains the shortcuts; it does not run them. Bind them with `j-Shortcuts` (a singleton) and keep both in one array, so the list and the bindings can't drift apart:

```js
var SHORTCUTS = [
	{ keys: 'save', description: 'Save', group: 'File', exec: () => EXEC('editor/save') },
	{ keys: 'alt+n', description: 'New document', group: 'File', exec: () => EXEC('editor/create') },
	{ keys: 'undo', description: 'Undo', group: 'Editing', exec: () => EXEC('editor/undo') }
];

SET('help.shortcuts', SHORTCUTS);

SHORTCUTS.forEach(function(item) {
	SETTER(true, 'shortcuts/register', item.keys, item.exec, true);
});
```

```html
<ui-component name="shortcuts"></ui-component>
<ui-component name="shortcutshelp" path="help.shortcuts"></ui-component>
```

The extra `exec` field is ignored by ShortcutsHelp. For the same string to work in both, use what `j-Shortcuts` understands: its aliases (`save`, `undo`, `redo`, `selectall`, `copy`, `clone`, `remove`), modifiers with `+`, alternatives with commas (`cmd+enter, ctrl+enter`). `mod` and sequences (`g i`) exist only in ShortcutsHelp: register those keys in `j-Shortcuts` in its own way (for example `cmd+k, ctrl+k` there and `mod+k` here). In `j-Shortcuts`, `cmd` is the `metaKey` (the Windows key on Windows); ShortcutsHelp shows it as `Win` there.

__Good to know__:

- When a `j-FocusTrap` with `inert: true` is active, the page around it (and this component) is inert and `?` does nothing until the trap ends.
- Browsers without `showModal()` (Safari before 15.4) open the dialog without the modal behaviour.
- The labels are written for a US layout (`?` is drawn as `?`); the component does not translate keys between keyboard layouts.
- The configuration can be changed in runtime: `SETTER('shortcutshelp/reconfigure', 'platform:mac')`.
- The component supports dark mode (`.ui-dark`), `prefers-reduced-motion`, forced colors (Windows high contrast) and 44 px targets on touch screens.
- jComponent v20, no dependencies.
