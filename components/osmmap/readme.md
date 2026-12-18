---
name: OsmMap
description: OpenStreetMap map with its own tile engine (no libraries), accessible markers with popups, clustering for thousands of places, pan, pinch and wheel zoom, keyboard access and dark mode
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-16 07:47
updated: 2026-12-18 08:21
jcomponent: v20
---

# OsmMap

A map of [OpenStreetMap](https://www.openstreetmap.org/) with places on it: offices, stores, an event venue. It has its own small tile engine written in plain JavaScript (Web Mercator, 256 px raster tiles), so it needs no Leaflet, no OpenLayers and no API key.

The model is an `Array` of places or one place (`Object`):

```js
[
	{
		id: 1,                       // {String|Number} optional, yours
		lat: 40.4513,                // {Number} latitude
		lon: -3.6920,                // {Number} longitude (lng works too)
		name: 'Madrid HQ',           // {String} optional, the accessible name of the marker and the title of the popup
		text: 'Paseo de la Castellana 89\n28046 Madrid', // {String} optional, the text of the popup (new lines are kept)
		icon: 'ti ti-building',      // {String} optional, Total.js icon inside the pin
		color: 2                     // {Number|String} optional, a slot 1..8 of the palette or a hex colour, example: #6250D6
	}
]
// or { lat: 41.3851, lon: 2.1734, name: 'Sala Total' }
```

- Places without valid coordinates are skipped. `null`, `undefined` or an empty array show the map at `center` and `zoom`.
- The map fits all places when they arrive and on every change of the model until the user moves the map. The button with the arrows (under the zoom buttons) fits them again.
- Every marker is a real button named by `name`: `Tab` goes through the markers of the view (from the top, then from the left), `Enter` opens the popup and moves the focus into it, `Escape` closes it and returns the focus to the marker. Names and texts are escaped.
- Nearby places are grouped (`cluster:true`) into a bubble with the count. A click or `Enter` on a bubble zooms in until it opens. Only the markers of the view are in the page, so 5,000 places stay smooth.
- Pointer: drag to move (with inertia), double click to zoom in (`Shift` + double click out), two fingers to pinch on touch screens, the `+` and `−` buttons. The map is focusable: the arrows move it (`Shift` for longer steps) and `+`/`-` zoom; its description tells screen readers how.
- Wheel: by default (`wheel:ctrl`) the wheel scrolls the page and the map zooms only with `Ctrl` + wheel (`⌘` on a Mac, also the pinch of a touchpad); a short hint says it. `wheel:true` zooms with every wheel (for full-page maps), `wheel:false` never.
- Markers use the colour-blind safe palette of the set (slot 1 is the primary colour of the app). The label of the map is the content of the tag, so it can contain markup and `@(...)` translations: `<ui-component name="osmmap" path="shops">@(Our shops)</ui-component>`. All other texts are options with English defaults.
- Dark mode: the controls, the popups and the attribution are dark, and the tiles are dimmed with a CSS filter (`brightness(.62) contrast(1.15) saturate(.7)`). Change it with the CSS variable `--omdark` on `.ui-osmmap` (for example `--omdark: invert(1) hue-rotate(180deg)` for an inverted map, `none` to disable it).
- Inertia and animations are disabled when the user prefers reduced motion; forced colours (Windows high contrast) are supported.

__OpenStreetMap__:

- The attribution "© OpenStreetMap contributors", linked to [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright), is always shown and cannot be disabled. `attribution` adds the credit of another tile provider after it.
- The default tiles come from `tile.openstreetmap.org`, which is run by volunteers and donations. Follow its [tile usage policy](https://operations.osmfoundation.org/policies/tiles/): it is fine for a few maps of a normal site, but **a site with heavy traffic must use its own tile server or a tile provider** (set `tiles`).
- The component respects the policy: it loads only the tiles of the view (no prefetching, no bulk downloads), cancels tiles that leave the view before they load, uses the cache of the browser (no cache-busting) and lets the browser send its normal `Referer` header.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `height {Number}` the height of the map in pixels (default: `360`)
- `center {String}` `lat,lon` of the map without places, example: `40.4168,-3.7038` (default: `20,0`)
- `zoom {Number}` the zoom of the map without places, `0` is the whole world, `19` a street (default: `2`)
- `minzoom {Number}` the smallest zoom (default: `1`)
- `maxzoom {Number}` the biggest zoom; above `19` the tiles are enlarged (default: `19`)
- `tiles {String}` a URL template of raster tiles with `{z}`, `{x}`, `{y}`, optional `{s}` (subdomains `a`, `b`, `c`) and `{r}` (`@2x` on HiDPI screens); write `:` as `\:` inside the `config` attribute (default: `''`, OpenStreetMap: `https://tile.openstreetmap.org/{z}/{x}/{y}.png`)
- `attribution {String}` HTML with the credit of the tile provider, shown after the OpenStreetMap attribution (default: `''`)
- `cluster {Boolean}` groups nearby places into a bubble with the count (default: `true`)
- `wheel {String}` `ctrl` zooms with `Ctrl`/`⌘` + wheel and lets the page scroll, `true` zooms with every wheel, `false` never (default: `ctrl`)
- `locale {String}` a language for the counts of the bubbles, example: `es-ES`; empty is the language of the page (default: `''`)
- `map {String}` the name of the map for screen readers when there is no label, and its role description (default: `Map`)
- `help {String}` the description of the map for screen readers (default: `Arrow keys move the map, plus and minus zoom, Tab goes through the places`)
- `zoomin {String}` the text of the zoom in button (default: `Zoom in`)
- `zoomout {String}` the text of the zoom out button (default: `Zoom out`)
- `fit {String}` the text of the button that shows all places (default: `Show all places`)
- `close {String}` the text of the close button of a popup (default: `Close`)
- `places {String}` the name of a bubble, `{0}` is the count (default: `{0} places, zoom in`)
- `wheelhint {String}` the hint shown when the wheel is used without `Ctrl`, `{0}` is `Ctrl` or `⌘` (default: `Use {0} + scroll to zoom the map`)

__Callbacks__:

- `click {String}` link to a global `function(place, component)`, executed when the user clicks a marker or presses `Enter` on it; `place` is the object of the model
- `move {String}` a path where the view is written after every move: `{ lat, lon, zoom }`

__Engine__:

The tile engine is one delimited block in the script (`OSM ENGINE v1`), a constructor `new Engine(element, options)` with `setView`, `fitBounds`, `project`/`unproject`, pins (HTML markers), SVG shapes (lines, polygons, circles in metres) and events (`move`, `moveend`, `zoom`, `click`, `render`). Its API is documented in the comment at its top; the other map components of the set use the same block.

__Runtime__: jComponent v20, no dependencies.
