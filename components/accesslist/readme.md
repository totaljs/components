---
name: AccessList
description: Access of a group or a role to apps and their permissions in two columns, the apps with a switch on the left and the permissions of the chosen app on the right, with search and keyboard
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 14:52
updated: 2026-12-15 14:52
jcomponent: v20
---

# AccessList

Chooses what a group, a role or a user may use: the apps (or modules, sections, projects) and the permissions of each one. The left column lists the apps with a switch and the count of chosen permissions; the right column shows the permissions of the chosen app as a list of checkboxes. The height is fixed, so a long app does not push the others down and nothing moves when a permission changes.

The model is an `Array` of ids: the id of every app with access, with `prefix`, and the id of every chosen permission:

```js
['_crm', 'contactsread', 'contactsedit', '_invoices', 'invoicecreate']
```

- Switching an app off removes its permissions from the model too. Checking a permission of an app without access switches the app on.
- Ids of the model that are not in the data-source stay in the model untouched.
- The search filters the apps by their name and by the names of their permissions. The chosen app follows the filter.
- Keyboard: the list of apps is one tab stop (`tablist`); `ArrowUp`/`ArrowDown`, `Home` and `End` choose an app, `Space` switches its access. In the right column the switch and the checkboxes are normal controls. Screen readers hear the state of each app (`on`/`off`) and the column of permissions is the `tabpanel` of the chosen app.
- In a container narrower than 480 pixels the columns are stacked.

__Data-source__:

```js
[
	{
		id: 'crm',               // the model gets `prefix` + id
		name: 'CRM',
		icon: 'ti ti-atom',      // optional, a Total.js icon (default: `icon` of the configuration)
		color: '#4285F4',        // optional, the colour of the icon (default: `color` of the configuration)
		items: [                 // the field is `children` of the configuration
			{ id: 'contactsread', name: 'Read contacts' },
			{ id: 'contactsedit', name: 'Edit contacts' }
		]
	}
]
```

__Configuration__:

- `datasource {String}` path to the `Array` of apps
- `children {String}` the field of an app with its permissions (default: `items`)
- `prefix {String}` added to the id of an app in the model, so apps and permissions do not mix, example: `_` (default: `''`)
- `label {String}` accessible name of the list of apps (default: `Apps`)
- `search {String}` placeholder and accessible name of the search field (default: `Search`)
- `access {String}` label of the switch of the chosen app (default: `Access`)
- `all {String}` the button that checks every permission of the app (default: `All`)
- `none {String}` the button that unchecks every permission of the app (default: `None`)
- `on {String}` read by screen readers after the name of an app with access (default: `On`)
- `off {String}` read by screen readers after the name of an app without access (default: `Off`)
- `empty {String}` the text when no app matches the search (default: `Nothing found`)
- `noitems {String}` the text of an app without permissions (default: `No permissions`)
- `summary {String}` the count under the list, the first `#` is the apps with access and the second all the apps (default: `# of #`)
- `icon {String}` the icon of an app without `icon` (default: `ti ti-folder`)
- `color {String}` the colour of an app without `color` (default: `#A0A0A0`)
- `height {Number}` the height in pixels; the columns scroll inside (default: `360`)
- `width {Number}` the width of the column of apps in pixels (default: `240`)
- `disabled {Boolean}` shows the access without changing it (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after every change made by the user

## Usage

```html
<ui-component name="accesslist" path="form.permissions" config="datasource:apps;children:permissions;prefix:_;search:Search apps and permissions;summary:# of # apps"></ui-component>
```

__Good to know__:

- The colour of the switches, the checkboxes and the chosen app is the colour of the library (`--color`).
- Dark mode (`.ui-dark`), forced colours and `prefers-reduced-motion` are supported.
- jComponent v20, no dependencies.
