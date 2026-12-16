---
name: RouteMap
description: Draws a route between two or more points on an OpenStreetMap map, with lettered waypoints, distance and duration, travel modes, a step list that highlights its part of the route and draggable points; the geometry comes from your own routing service
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-16 08:02
updated: 2026-12-16 08:15
jcomponent: v20
---

# RouteMap

A route on an [OpenStreetMap](https://www.openstreetmap.org/) map: from A to B, or through several stops. It uses the map engine of `OsmMap` (the `OSM ENGINE v1` block, copied as it is), so it needs no Leaflet and no API key.

The model is an `Object`:

```js
{
	points: [                                            // {Array} two or more waypoints, in order
		{ lat: 40.41689, lon: -3.70349, name: 'Puerta del Sol' },   // name is optional
		{ lat: 40.41548, lon: -3.70890, name: 'Mercado de San Miguel' },
		{ lat: 40.41722, lon: -3.71403, name: 'Palacio Real' }
	],
	mode: 'foot'                                         // {String} optional: 'car', 'bike' or 'foot'
}
```

The **geometry of the route comes from a function of your app** (`route`), because a component must not depend on a public routing server: the demo server of OSRM is only for tests ([OSRM on the OpenStreetMap wiki](https://wiki.openstreetmap.org/wiki/OSRM)), so a site uses its own [OSRM](https://project-osrm.org/), [Valhalla](https://github.com/valhalla/valhalla) or [GraphHopper](https://www.graphhopper.com/) instance, or a commercial provider.

```js
// route:myroute
function myroute(points, mode, next) {
	// points: [{ lat, lon, name }, ...] (a copy), mode: 'car', 'bike' or 'foot'
	// next({ coordinates: [[lat, lon], ...], distance: metres, duration: seconds, steps: [{ text, distance }] })
	// next(null) or next({ error: 'A text' }) shows the error
}
```

Without `route` the points are joined by **dotted straight lines** and the summary shows the geodesic distance labelled `straight line` (option `straight`); there is no duration, no step list and no mode switch.

- **Waypoints** are lettered pins: `A` is the start (a round green pin), the last one is the destination (a square red pin with a flag pole) and the stops between them are circles (`B`, `C`...), so the shape tells them apart, not only the colour. Their names are their tooltips and their accessible names (`A, Puerta del Sol, start`); a hidden paragraph lists them for screen readers.
- **Route line**: a line with a casing (a light border, dark in dark mode) so it stays readable on any tile. The map fits the route when it arrives (and the waypoints while it loads); the button with the arrows (under the zoom buttons) fits it again.
- **Summary**: the distance with `Intl.NumberFormat` (metres and kilometres, or feet and miles, see `units`) and the duration with `Intl.DurationFormat` when the browser has it (else hours and minutes with `Intl.NumberFormat`). It is a polite live region, so screen readers hear the result.
- **Loading and errors**: while the function works the summary says `Calculating the route…` with a spinner (still with reduced motion), the old line fades and the component has `aria-busy`. Only the answer of the last request is used (out-of-order and late answers are ignored, also after the component is removed). An error (`next(null)`, an `Error`, no coordinates, `{ error: 'text' }`) shows the message and a `Try again` button.
- **Modes**: with `route` and two or more `modes`, a segmented switch (buttons with `aria-pressed`) changes `mode` in the model and the function is called again.
- **Steps** (`steps:true`): when the answer has `steps`, a `Directions` button opens an ordered list. Hovering or focusing a step highlights its part of the route; a click, `Enter` or `Space` zooms to it; `↑`/`↓`/`Home`/`End` move between steps. The part of a step is its own `coordinates` (`[[lat, lon], ...]`) when it has them, else it is taken from the route by the share of the distance of the step.
- **Draggable points** (`draggable:true`): the pins are buttons; drag them with the pointer, or focus them with `Tab` and move them with the arrows (`Shift` for longer steps). On the drop (or 0.7 s after the last key) the model gets the new `lat`/`lon` (the other keys of the point, like `name`, are kept), `change` is executed and the route is calculated again without moving the map. A straight route follows the point while it moves.
- Map: drag to move, double click or `+`/`-` to zoom, `Ctrl`/`⌘` + wheel (see `wheel`), two fingers on touch screens; the map is focusable (arrows move it).
- The label is the content of the tag (it can contain markup and `@(...)` translations); every other text is an option with an English default. Dark mode, forced colours (Windows high contrast) and reduced motion are supported. Texts of the steps and names are escaped.

__Connecting a routing server__:

[OSRM](https://project-osrm.org/docs/v5.24.0/api/) (`/route/v1/{profile}/{lon,lat;lon,lat}`, longitude first). OSRM gives the maneuvers, not texts: build them in your language (or use the `osrm-text-instructions` project on the server).

```js
var OSRM = 'https://osrm.example.com'; // your own instance
var PROFILES = { car: 'driving', bike: 'cycling', foot: 'foot' };

function myroute(points, mode, next) {
	var list = points.map(function(p) {
		return p.lon + ',' + p.lat;
	}).join(';');
	fetch(OSRM + '/route/v1/' + PROFILES[mode] + '/' + list + '?overview=full&geometries=geojson&steps=true')
		.then(function(response) {
			return response.json();
		})
		.then(function(res) {
			var route = res.routes && res.routes[0];
			if (!route)
				return next(null);
			var steps = [];
			route.legs.forEach(function(leg) {
				leg.steps.forEach(function(step) {
					var m = step.maneuver;
					steps.push({
						text: m.type + (m.modifier ? ' ' + m.modifier : '') + (step.name ? ' onto ' + step.name : ''),
						distance: step.distance,
						coordinates: step.geometry.coordinates.map(function(c) {
							return [c[1], c[0]];
						})
					});
				});
			});
			next({
				coordinates: route.geometry.coordinates.map(function(c) {
					return [c[1], c[0]]; // GeoJSON is [lon, lat]
				}),
				distance: route.distance,
				duration: route.duration,
				steps: steps
			});
		})
		.catch(function() {
			next(null);
		});
}
```

- **Valhalla**: `POST /route` with `{ locations: [{ lat, lon }], costing: 'auto' | 'bicycle' | 'pedestrian', directions_options: { language: 'es-ES' } }`; decode `trip.legs[].shape` (encoded polyline, precision 6) and use `maneuvers[].instruction` (already a text in the language) and `length` (km, multiply by 1000).
- **GraphHopper**: `GET /route?point=lat,lon&point=lat,lon&profile=car|bike|foot&points_encoded=false&locale=es`; `paths[0].points.coordinates` are `[lon, lat]`, `instructions[].text` and `distance` (m), `time` (ms, divide by 1000).
- The function runs in the browser: keep keys of paid services on your server (call your own endpoint that calls the provider).

__OpenStreetMap__:

- The attribution "© OpenStreetMap contributors" is always shown and cannot be disabled. `attribution` adds the credit of another tile provider (or of your routing data) after it.
- The default tiles come from `tile.openstreetmap.org`, run by volunteers. Follow its [tile usage policy](https://operations.osmfoundation.org/policies/tiles/): **a site with heavy traffic must use its own tile server or a tile provider** (set `tiles`). The engine loads only the tiles of the view, without prefetching, and uses the cache of the browser.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `height {Number}` the height of the map in pixels (default: `360`)
- `center {String}` `lat,lon` of the map without points, example: `40.4168,-3.7038` (default: `20,0`)
- `zoom {Number}` the zoom of the map without points (default: `2`)
- `minzoom {Number}` the smallest zoom (default: `1`)
- `maxzoom {Number}` the biggest zoom (default: `19`)
- `tiles {String}` a URL template of raster tiles with `{z}`, `{x}`, `{y}`, optional `{s}` and `{r}`; write `:` as `\:` inside the `config` attribute (default: `''`, OpenStreetMap)
- `attribution {String}` HTML with the credit of the tile provider, shown after the OpenStreetMap attribution (default: `''`)
- `wheel {String}` `ctrl` zooms with `Ctrl`/`⌘` + wheel and lets the page scroll, `true` zooms with every wheel, `false` never (default: `ctrl`)
- `locale {String}` a language for distances, durations and counts, example: `es-ES`; empty is the language of the page (default: `''`)
- `units {String}` `km` or `mi`; empty chooses by the region of the locale (miles in the US, the UK, Liberia and Myanmar) (default: `''`)
- `route {String}` link to a global `function(points, mode, next)` that calculates the route, see above; empty draws straight lines (default: `''`)
- `modes {String}` the travel modes of the switch, separated by commas: `car`, `bike`, `foot`; the first one is the mode when the model has none; with one mode or none there is no switch (default: `car,bike,foot`)
- `steps {Boolean}` shows the list of steps when the route has them (default: `true`)
- `draggable {Boolean}` the waypoints can be moved with the pointer and the keyboard (default: `false`)
- `car {String}` the text of the car mode (default: `Car`)
- `bike {String}` the text of the bike mode (default: `Bike`)
- `foot {String}` the text of the walking mode (default: `Walk`)
- `travel {String}` the name of the mode switch for screen readers (default: `Travel mode`)
- `straight {String}` the label of a distance in a straight line (default: `straight line`)
- `loading {String}` the text while the route is calculated (default: `Calculating the route…`)
- `error {String}` the text when the route cannot be calculated (default: `The route could not be calculated`)
- `retry {String}` the text of the button that calculates the route again (default: `Try again`)
- `empty {String}` the text when the model has no points (default: `Add two or more points to see a route`)
- `stepslabel {String}` the text of the button that shows the steps (default: `Directions`)
- `start {String}` the role of the first point, added to its name for screen readers (default: `start`)
- `end {String}` the role of the last point (default: `destination`)
- `stop {String}` the role of the points between them (default: `stop`)
- `movehint {String}` the description of a draggable point for screen readers (default: `Arrow keys move the point`)
- `map {String}` the name of the map and of the region for screen readers when there is no label (default: `Map`)
- `help {String}` the description of the map for screen readers (default: `Arrow keys move the map, plus and minus zoom`)
- `zoomin {String}` the text of the zoom in button (default: `Zoom in`)
- `zoomout {String}` the text of the zoom out button (default: `Zoom out`)
- `fit {String}` the text of the button that shows the whole route (default: `Show the whole route`)
- `wheelhint {String}` the hint shown when the wheel is used without `Ctrl`, `{0}` is `Ctrl` or `⌘` (default: `Use {0} + scroll to zoom the map`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after the user changes the mode or moves a point; `value` is the new model

__Good to know__:

- Points without valid coordinates are skipped. `null` or fewer than two points show the points (if any) and the `empty` text; no function is called.
- The component never sends the points anywhere by itself: only your `route` function does.
- The example works offline from the data side: its `route` function answers after 0.6 s with a precomputed walk in Madrid (the same geometry for every mode, with the duration of each mode).

__Runtime__: jComponent v20, no dependencies.
