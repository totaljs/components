---
name: Stepper
description: Progress steps of a process, horizontal or vertical, with done, current, upcoming and error states shown with shape and colour, optional descriptions and going back to done steps
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:43
updated: 2026-12-15 11:43
jcomponent: v20
---

# Stepper

Shows where the user is in a process: a checkout, a sign up, the status of an order, the setup of an account. The steps before the current one are done, the steps after it are upcoming, and any step can be marked as an error. Every state has its own shape and colour, so it does not depend on colour alone:

| State | Marker | Name |
| --- | --- | --- |
| done | filled circle with a check | normal |
| current | thick ring with the number and a halo | bold |
| upcoming | dashed circle with the number | grey |
| error | red rounded square with a warning sign | red |

The model is the current step: a `Number` (the index, from `0`) or a `String` (the `id` of a step). The empty value (`null`, `undefined`, `''`) means that no step has started; an index after the last step means that all of them are done.

The steps come from `steps` (names separated with `|`) or, with `datasource`, from an array at another path:

```js
[
	{ id: 'placed', name: 'Placed', description: '12 Dec, 10:24' },
	{ id: 'paid', name: 'Paid' },
	{ id: 'shipped', name: 'Shipped', description: 'Address not found', error: true },
	{ id: 'delivered', name: 'Delivered', icon: 'ti ti-home' }
]
```

- `id {String}` identifies the step when the model is a `String` (default: the index)
- `name {String}` the name of the step
- `description {String}` a second line under the name (optional)
- `icon {String}` a Total.js icon instead of the number of an upcoming or current step (optional)
- `error {Boolean}` the step failed (optional)

Notes:

- With `clickable:true` the done steps are buttons: clicking one (or `Enter`/`Space` on it) goes back to it. The component writes the model in the same type it read: the `id` when the model is a `String`, the index when it is a `Number`. The upcoming steps are never clickable, so the user cannot skip ahead; the focus moves to the new current step.
- The list is a `<nav>` named by the label with an ordered list; the current step has `aria-current="step"` and the other steps tell their state to screen readers ("Completed", "Error", "Not started").
- Horizontal steppers collapse when a name does not fit: only the markers remain, with the current step in one line below ("Step 2 of 4 · Profile"). The vertical stepper never collapses and suits long descriptions.
- The label is the content of the tag (it can contain markup and `@(...)` translations); it is the accessible name of the navigation and it is not shown.
- The numbers are formatted with `Intl` in the language of the page.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `steps {String}` the names of the steps separated with `|`, example: `Cart|Shipping|Payment|Done` (default: `''`)
- `datasource {String}` a path to the array of the steps; it replaces `steps` (default: `''`)
- `vertical {Boolean}` the steps go down, with the text on the right (default: `false`)
- `clickable {Boolean}` the user can go back to a done step (default: `false`)
- `textdone {String}` the state of a done step for screen readers (default: `Completed`)
- `texterror {String}` the state of a failed step for screen readers (default: `Error`)
- `textupcoming {String}` the state of an upcoming step for screen readers (default: `Not started`)
- `textstep {String}` the line of the collapsed stepper, `{0}` is the current step and `{1}` the count (default: `Step {0} of {1}`)
- `disabled {Boolean}` the steps are not clickable (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed when the user goes back to a step; `value` is the new model (index or id)

__Runtime__: jComponent v20, no dependencies.
