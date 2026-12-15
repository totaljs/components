---
name: Segmented
description: Segmented control with a sliding selected pill, items from a string or a data-source, optional icons, two sizes and a full width option
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:33
updated: 2026-12-15 11:33
jcomponent: v20
---

# Segmented

A segmented control in the style of iOS: two to five short, exclusive options in one row (a period, a view, a mode) where a white pill slides to the selected one. Use it to switch something at once; for a list of answers in a form use `radiobutton`, for navigation between pages use `tabmenu`.

The model is the `id` of the selected item (a `String`, or the type of the id in the data-source). An empty value or an id that is not in the items selects nothing and hides the pill.

- The label is the content of the tag (it can contain markup and `@(...)` translations); without it the group has no visible label.
- Items: `items:Day|Week|Month` (the id is the name), `items:Day=day|Week=week` (the id after `=`), or a path to an array of `{ id, name, icon }` (or of strings), which is watched. An item with an icon and an empty `name` shows only the icon and uses its `id` as the accessible name.
- Keyboard: one item is in the `Tab` order (the selected one); the arrows move and select (they wrap), `Home` and `End` select the first and the last item. It is a `radiogroup` of `radio` buttons with `aria-checked`.
- The small size keeps a 44px touch target; the motion of the pill follows `prefers-reduced-motion`.

__Configuration__:

- `items {String}` the items separated with `|` (`Name` or `Name=id`), or a path to an array of `{ id, name, icon }` (default: `''`)
- `size {String}` `normal` or `small` (default: `normal`)
- `full {Boolean}` fills the width of the parent with items of the same width (default: `false`)
- `disabled {Boolean}` disables the control (default: `false`)
- `required {Boolean}` an item must be selected (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after a change by the user; `value` is the id of the selected item

__Good to know__:

- The configuration can be changed in runtime: `SETTER('segmented/reconfigure', 'size:small')`.
- The colour of the focus ring is the colour of the library (`--color`).
- The component supports dark mode (`.ui-dark`) and forced colours (high contrast).
- jComponent v20, no dependencies.
