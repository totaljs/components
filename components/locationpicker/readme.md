---
name: LocationPicker
description: Picks a point on an OpenStreetMap map for a form, with a draggable and keyboard-movable pin, coordinate fields, the location of the device and an optional address from Nominatim within its usage policy
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-16 08:12
updated: 2026-12-16 08:15
jcomponent: v20
---

# LocationPicker

A form field for a place: a delivery point, a meeting point, the position of a sensor. The person clicks the map, drags the pin, types the coordinates or uses the location of the device. With `reverse:true` (the default) the address of the point is looked up once in [Nominatim](https://nominatim.org/), the geocoder of OpenStreetMap. The label is the content of the tag. The map is the engine of OsmMap (no libraries, no API key).

The model is an `Object`, or `null` when there is no point:

```js
{
	lat: 40.41378,            // {Number} 6 decimals at most
	lon: -3.692127,
	// only with reverse:true, when Nominatim knows the place:
	name: 'Museo Nacional del Prado, Paseo del Prado, Jerónimos, Retiro, Madrid, Comunidad de Madrid, 28014, España',
	address: {
		country: 'España',
		countrycode: 'ES',
		region: 'Comunidad de Madrid',
		city: 'Madrid',
		postalcode: '28014',
		street: 'Paseo del Prado',
		housenumber: ''
	}
}
```

The shape is the same as the model of GeoSearch, so both can feed the same form (and AddressInput). `name` is the `display_name` of Nominatim; `region` is the first of `state`, `province`, `region`, `state_district`, `county`; `city` the first of `city`, `town`, `village`, `municipality`, `hamlet`, `suburb`; `street` the first of `road`, `pedestrian`, `footway`, `path`, `square`, `place`. Missing parts are `''`. `lat` and `lon` are always the point chosen by the person, not the point of the address. Other keys of the model (an `id`, for example) are kept; `name` and `address` are removed when the point moves, because they no longer belong to it.

- **Setting the point**: a click or a tap on the map (a double click only zooms), dragging the pin, `Enter` or `Space` on the focused map (a cross shows the centre, the arrows move the map under it), the coordinate fields or the button with the location of the device.
- **The pin** is a button: `Tab` reaches it, the arrows move it 10 px (`Shift`: 50 px; the map follows near its edges), `Enter` sets it, `Escape` undoes the move; leaving the pin with the focus sets it too. While it moves (pointer or keys) the fields show the coordinates; the model is written only when the move ends.
- **Fields**: latitude and longitude accept a dot or a comma as the decimal separator and are shown in the number format of the language. They are read with `Enter` or when the focus leaves both of them; a pair pasted into one field (`40.4168, -3.7038`) fills both. Out of range values get `aria-invalid` and a message; two empty fields clear the point. `Escape` restores the fields.
- **My location**: `navigator.geolocation` (the browser asks the person). The map zooms to the place and a circle shows the accuracy. Denied, unavailable, timeout and an unsupported browser (or a page without HTTPS) have their own messages under the fields.
- **Callback**: `change` runs after every write by the person: once with `{ lat, lon }` when the point is set, and once more with `name` and `address` when the address arrives (not when the point moved meanwhile).
- The line under the fields shows the address (`name`) or the state: looking up, no address, an error. Every change is announced to screen readers.

__Usage policy of Nominatim__:

The public server [nominatim.openstreetmap.org](https://nominatim.openstreetmap.org/) is free, run by volunteers, and its [usage policy](https://operations.osmfoundation.org/policies/nominatim/) must be followed. The component is built for it:

- **One request after the person sets the point**: a click, the end of a drag, `Enter` on the pin, the fields, the location of the device. Never while the pin moves, never when the page opens or when the model is set from code.
- **One request per second at most for the whole page**, shared by every instance and by GeoSearch. A point set while a request waits replaces it: only the latest one is sent.
- **Cache**: the answers are kept in memory for the life of the page (the same point is not asked again).
- **Identification**: the browser sends the `Referer` of the page; do not set a `no-referrer` policy on pages that use the public server.
- **Attribution**: the data is ODbL; "© OpenStreetMap contributors" is always shown on the map.
- The language of the address is the language of the page (`accept-language`).

The public server is for light use, such as a form that people fill in now and then. For heavy use run your own Nominatim (or a provider with the same API) and set `url`, or set `reverse:false` and keep only the coordinates.

__Configuration__:

- `label {String}` the label when the tag has no content (default: `''`)
- `height {Number}` the height of the map in pixels (default: `240`)
- `center {String}` `lat,lon` of the map without a point (default: `40.4168,-3.7038`)
- `zoom {Number}` the zoom of the map without a point (default: `5`)
- `pointzoom {Number}` the zoom when the map opens with a point or goes to a typed one (default: `16`)
- `minzoom {Number}` the smallest zoom (default: `1`)
- `maxzoom {Number}` the biggest zoom (default: `19`)
- `tiles {String}` a URL template of raster tiles with `{z}`, `{x}`, `{y}`, optional `{s}` and `{r}`, as in OsmMap; write `:` as `\:` inside the `config` attribute (default: `''`, OpenStreetMap)
- `attribution {String}` HTML with the credit of the tile provider, shown after the OpenStreetMap attribution (default: `''`)
- `wheel {String}` `ctrl` zooms with `Ctrl`/`⌘` + wheel and lets the page scroll, `true` zooms with every wheel, `false` never (default: `ctrl`)
- `locale {String}` the language of the numbers and of the address, example: `es-ES`; empty is the language of the page or of the browser (default: `''`)
- `reverse {Boolean}` looks up the address of the point in Nominatim (default: `true`)
- `url {String}` the reverse endpoint of Nominatim, for an own instance, example: `https://nominatim.example.com/reverse`; empty is `https://nominatim.openstreetmap.org/reverse` (default: `''`)
- `timeout {Number}` milliseconds to wait for the address and for the location of the device (default: `15000`)
- `disabled {Boolean}` the point cannot be changed; the map can still be moved (default: `false`)
- `required {Boolean}` a point must be chosen (default: `false`)
- `map {String}` the name of the map for screen readers when there is no label (default: `Map`)
- `help {String}` the description of the map for screen readers (default: `Arrow keys move the map, plus and minus zoom, Enter puts the point at the centre`)
- `zoomin {String}` the text of the zoom in button (default: `Zoom in`)
- `zoomout {String}` the text of the zoom out button (default: `Zoom out`)
- `wheelhint {String}` the hint shown when the wheel is used without `Ctrl`, `{0}` is `Ctrl` or `⌘` (default: `Use {0} + scroll to zoom the map`)
- `marker {String}` the name of the pin, followed by its coordinates (default: `Chosen point`)
- `markerhelp {String}` the description of the pin for screen readers (default: `Arrow keys move the point, Shift moves it faster, Enter sets it, Escape undoes the move`)
- `latitude {String}` the label of the latitude field (default: `Latitude`)
- `longitude {String}` the label of the longitude field (default: `Longitude`)
- `locate {String}` the text of the button with the location of the device (default: `Use my location`)
- `clear {String}` the text of the button that removes the point (default: `Clear`)
- `locating {String}` the text while the device looks for its location (default: `Finding your location…`)
- `denied {String}` the text when the person or the browser refuses the location (default: `The browser is not allowed to know your location`)
- `unavailable {String}` the text when the device cannot find its location (default: `Your location is not available`)
- `geotimeout {String}` the text when the location takes longer than `timeout` (default: `Finding your location took too long, try again`)
- `unsupported {String}` the text when the browser has no geolocation or the page is not secure (HTTPS) (default: `This browser cannot share your location here`)
- `accuracy {String}` the text with the accuracy of the location, `{0}` is the distance (default: `Accuracy {0}`)
- `invalid {String}` the text when a typed coordinate is not valid (default: `Latitude goes from -90 to 90 and longitude from -180 to 180`)
- `searching {String}` the text while the address is looked up (default: `Looking up the address…`)
- `noaddress {String}` the text when Nominatim knows no address there (sea, desert) (default: `No address found for this point`)
- `error {String}` the text when the lookup fails or times out (default: `The address lookup failed, try again later`)
- `placed {String}` the text announced when the point is set, `{0}` and `{1}` are the latitude and the longitude (default: `Point set at {0}, {1}`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after each write by the person (a new point, the address that arrives, clear); `value` is the model or `null`

__Good to know__:

- The example sends no request when it opens: the first instance has a static address in its model.
- The request is a plain `GET` without custom headers, so there is no CORS preflight. A pending answer is ignored when the instance is removed.
- The configuration can be changed in runtime: `SETTER('locationpicker/reconfigure', 'reverse:false')`.
- The tile engine is the block `OSM ENGINE v1` of OsmMap, copied without changes; the tile usage policy of OpenStreetMap is respected in the same way (only the tiles of the view, no prefetching, the cache of the browser).
- Dark mode (`.ui-dark`, the tiles are dimmed as in OsmMap), `prefers-reduced-motion` and forced colours are supported.
- jComponent v20, no dependencies.
