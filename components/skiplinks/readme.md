---
name: SkipLinks
description: Skip links hidden until the Tab key reaches them, that move the focus to the main content, the navigation or the search without breaking the routing
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-17 11:55
updated: 2026-12-17 11:55
jcomponent: v20
---

# SkipLinks

"Skip to main content" links for keyboard and screen reader users (WCAG 2.4.1 Bypass Blocks). They are hidden until the first `Tab` of the page reaches them; then they appear at the top left, over the page. Activating a link moves the focus to its target, so the next `Tab` continues from there.

**Place it as the first element of `<body>`**, before the header and the menus, so it is the first thing the `Tab` key reaches:

```html
<body>
	<ui-component name="skiplinks"></ui-component>
	<header>...</header>
	<main>...</main>
</body>
```

Without a model and without `links`, there is one link with the content of the tag (or `label`) to `target` (`main` or `[role=main]`).

The model is an `Array` of links, optional:

```js
[
	{ name: 'Skip to main content', target: 'main' },
	{ name: 'Skip to navigation', target: '#menu' },
	{ name: 'Skip to search', target: 'search', icon: 'ti ti-search' }
]
```

- `name {String}` the text of the link; `target {String}` a CSS selector or an id (with or without `#`); `icon {String}` an optional Total.js icon.
- An empty model (`null`, `[]`) uses `links`, and without `links` the single default link.

Behaviour:

- **Missing targets**: a link whose target is not in the page, is hidden (`display: none` or `hidden`) or is inside `inert` is not shown. The links follow the page: a `MutationObserver` checks them again 250 ms after the page changes, so the targets of a single page application that appear later get their link. When no link is left, the whole component is hidden.
- **Focus**: a target that cannot take the focus (a `main`, a `div`) gets `tabindex="-1"` and loses it again when the focus leaves; elements with their own `tabindex` keep it. The browser draws its focus ring on the target, so a screen magnifier and a sighted keyboard user see where they are.
- **Scroll**: the target is scrolled to the top of its scroll container, smooth or instant with `prefers-reduced-motion: reduce`, and leaves room for a fixed or sticky header (`offset` plus the height of `header`, measured when the link is used). It works with nested scroll containers (`scrollIntoView` with `scroll-margin-top`).
- **Routing**: the URL is never changed. A click is handled with JavaScript (`preventDefault` and `stopPropagation`) because a new `#hash` breaks single page applications: with jRouting in hash mode (`NAV.hashtags`) the hash is a route, in the history mode it adds an entry to the history (the Back button would stay on the page), and `NAV.clientside('a')` would call `REDIRECT()` with the link. The `href` (`#id` when the target is an id, `#` otherwise) is only there so the element is a real link for screen readers.
- The links are real `<a>` elements in the tab order, without a landmark (a `nav` would add one more landmark to every page). Their text is written with `textContent`.

__Configuration__:

- `label {String}` the text of the default link when the tag has no content (default: `Skip to main content`)
- `target {String}` the target of the default link, a CSS selector or an id (default: `main,[role=main]`)
- `links {String}` several links without a model: `name=target` separated by `|`, example: `Skip to navigation=#menu|Skip to search=#search`; the first `=` divides the name and the target (default: `''`)
- `offset {Number}` px kept free above the target, e.g. the height of a fixed header (default: `0`)
- `header {String}` CSS selector of a fixed or sticky header; its height is added to `offset` (default: `''`)
- `visible {Boolean}` always shows the links, in the flow of the page instead of over it: for a demo, a style guide or a page that wants them visible (default: `false`)

__Callbacks__:

- `exec {String}` link to a global `function(element, item, component)`, executed after a link moved the focus; `element` is the target, `item` the link (`{ name, target }`)

__Methods__:

- `go(index)` moves the focus to the target of the link at `index`, as a click does; it returns `false` when the target is missing: `SETTER('skiplinks/go', 0)`.
- `check()` checks the targets again right now (the observer does it 250 ms after a change of the page): `SETTER('skiplinks/check')`.

__Good to know__:

- The example shows the first instance with `visible:true` so the preview shows the links; the second instance is the usual one, hidden until `Tab` reaches it.
- The configuration can be changed in runtime: `SETTER('skiplinks/reconfigure', 'offset:64')`.
- The texts come from the tag, `label` or the model: pass them translated (`@(Skip to main content)` in a view of Total.js).
- Dark mode (`.ui-dark`), `prefers-reduced-motion`, `forced-colors`, a 3 px focus ring and 44 px links on touch screens.
- Browser support: modern browsers (`scroll-margin-top`, `isConnected`, `focus({ preventScroll })`; in an old browser without them the focus still moves, the header offset may be lost).
- jComponent v20, no dependencies.
