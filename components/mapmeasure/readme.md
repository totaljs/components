---
name: MapMeasure
description: Measures distances and areas on an OpenStreetMap map in the browser, with points to drag, live labels, undo, copy, metric or imperial units and full keyboard use
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-16 08:12
updated: 2026-12-16 08:15
jcomponent: v20
---

# MapMeasure

Measures a route (distance) or a piece of land (area) on a map: a running route, the length of a fence, the size of a plot. Everything is computed in the browser, no service is called. The label is the content of the tag. The map is the engine of OsmMap (no libraries, no API key).

The model is an `Object`:

```js
{
	mode: 'distance',                 // 'distance' (a line) or 'area' (a polygon)
	points: [[40.41963, -3.6878], [40.42055, -3.6825], ...],   // [lat, lon], 6 decimals at most
	distance: 4123.54,                // metres: the length of the line, or the perimeter of the polygon
	area: 0                           // square metres, 0 in the distance mode
}
```

`null` or an empty model is an empty measurement in the mode of `mode`. The component writes the whole object on every change by the person (a point added, moved or removed, undo, clear, a change of mode). A model set from code is shown as a finished measurement and the map fits it; it also empties the undo history.

- **Pointer**: a click adds a point at the end, the dashed line and the label at the cursor show the next segment and the total. A double click adds the last point and finishes. After that, a click starts a new measurement (`Undo` brings the old one back). A point is a button: drag it to move it, click it to remove it.
- **Keyboard**: the map is focusable and shows a cross at its centre; the arrows move the map under the cross (`Shift`: further), `+`/`-` zoom, `Space` or `Enter` add a point at the cross, `Enter` again at the same place finishes, `Backspace` removes the last point, `Escape` cancels a measurement that is not finished. `Tab` goes through the points in their order: the arrows move the focused point (`Shift`: faster), `Enter` sets the move, `Escape` undoes it, `Delete` or `Backspace` removes the point. The mode switch is a radio group (arrows). Everything is announced to screen readers with the new result.
- **Results**: the box at the top left shows the total distance or the area with the perimeter; the segments have their own labels when there is room for them on the screen. The copy button puts the result in words on the clipboard, for example `Area 1.16 ha, Perimeter 433 m`.
- **Geometry**: distances are geodesic (haversine on the sphere of 6,371 km, the `distance` of the engine); the area is the area of the polygon on the sphere (the formula of Chamberlain and Duquette, as in Turf.js and OpenLayers) with the WGS 84 radius. The polygon closes from the last point to the first; a polygon that crosses itself is not checked.
- **Units**: `units:metric` shows m and km, m², ha and km²; `units:imperial` ft and mi, ft², acres and mi². Empty uses the region of `locale`, of the language of the page or of the browser: imperial for the United States, Liberia and Myanmar, metric for everything else (also when no region is given). Numbers use `Intl.NumberFormat` in that language.

__Configuration__:

- `label {String}` the label when the tag has no content (default: `''`)
- `height {Number}` the height of the map in pixels (default: `360`)
- `center {String}` `lat,lon` of the map without points (default: `40.4168,-3.7038`)
- `zoom {Number}` the zoom of the map without points (default: `5`)
- `minzoom {Number}` the smallest zoom (default: `1`)
- `maxzoom {Number}` the biggest zoom (default: `19`)
- `tiles {String}` a URL template of raster tiles with `{z}`, `{x}`, `{y}`, optional `{s}` and `{r}`, as in OsmMap; write `:` as `\:` inside the `config` attribute (default: `''`, OpenStreetMap)
- `attribution {String}` HTML with the credit of the tile provider, shown after the OpenStreetMap attribution (default: `''`)
- `wheel {String}` `ctrl` zooms with `Ctrl`/`⌘` + wheel and lets the page scroll, `true` zooms with every wheel, `false` never (default: `ctrl`)
- `locale {String}` the language of the numbers (and of the units when `units` is empty), example: `en-US`; empty is the language of the page or of the browser (default: `''`)
- `mode {String}` the mode of a new measurement: `distance` or `area` (default: `distance`)
- `modes {Boolean}` shows the switch between distance and area (default: `true`)
- `units {String}` `metric`, `imperial` or empty for the region of the language (default: `''`)
- `disabled {Boolean}` the measurement cannot be changed; the map can still be moved and the result copied (default: `false`)
- `map {String}` the name of the map for screen readers when there is no label (default: `Map`)
- `help {String}` the description of the map for screen readers (default: `Arrow keys move the map, plus and minus zoom, Space adds a point at the centre, Enter twice finishes, Backspace removes the last point, Escape cancels`)
- `zoomin {String}` the text of the zoom in button (default: `Zoom in`)
- `zoomout {String}` the text of the zoom out button (default: `Zoom out`)
- `wheelhint {String}` the hint shown when the wheel is used without `Ctrl`, `{0}` is `Ctrl` or `⌘` (default: `Use {0} + scroll to zoom the map`)
- `distance {String}` the name of the distance mode and of its result (default: `Distance`)
- `area {String}` the name of the area mode and of its result (default: `Area`)
- `perimeter {String}` the name of the perimeter of an area (default: `Perimeter`)
- `start {String}` the hint of an empty measurement (default: `Click the map or press Space to add points`)
- `point {String}` the name of a point, `{0}` is its number and `{1}` the count (default: `Point {0} of {1}`)
- `pointhelp {String}` the description of a point for screen readers (default: `Drag it or move it with the arrow keys, Delete removes it`)
- `undo {String}` the text of the undo button (default: `Undo`)
- `clear {String}` the text of the button that removes all points (default: `Clear`)
- `copy {String}` the text of the copy button (default: `Copy the result`)
- `copied {String}` the text announced after copying (default: `Copied`)
- `added {String}` announced when a point is added, `{0}` is its number (default: `Point {0} added`)
- `removed {String}` announced when a point is removed, `{0}` is its number (default: `Point {0} removed`)
- `moved {String}` announced when a point is moved, `{0}` is its number (default: `Point {0} moved`)
- `finished {String}` announced when the measurement is finished (default: `Measurement finished`)
- `cancelled {String}` announced when `Escape` cancels the measurement (default: `Measurement cancelled`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed once after each change by the person; `value` is the model

__Good to know__:

- The undo history keeps the last 100 changes of the person.
- The configuration can be changed in runtime: `SETTER('mapmeasure/reconfigure', 'units:imperial')`.
- The tile engine is the block `OSM ENGINE v1` of OsmMap, copied without changes; the tile usage policy of OpenStreetMap is respected in the same way (only the tiles of the view, no prefetching, the cache of the browser).
- Dark mode (`.ui-dark`, the tiles are dimmed as in OsmMap), `prefers-reduced-motion` and forced colours are supported.
- jComponent v20, no dependencies.
