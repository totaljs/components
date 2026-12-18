---
name: StoreLocator
description: Store locator for the locations of a business: list and OpenStreetMap map side by side, search without accents, tag filters, near me sorted by distance, open now from the opening hours and directions in the map app of the user
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-16 08:02
updated: 2026-12-18 08:21
jcomponent: v20
---

# StoreLocator

The locations of a business (shops, offices, branches) in a list next to an [OpenStreetMap](https://www.openstreetmap.org/) map. The list and the map are linked: a click on a place of the list highlights its marker and moves the map to it, a click on a marker highlights the place in the list and scrolls to it. When the component is narrower than 600 px the map goes on top and the list under it.

It uses the map engine of `OsmMap` (the `OSM ENGINE v1` block, copied as it is), so it needs no Leaflet, no API key and no routing server.

The model is an `Array` of locations:

```js
[
	{
		id: 'rzf',                               // {String|Number} optional, yours; keeps the selection when the model changes
		name: 'Forn Russafa',                    // {String} the name
		address: 'Carrer de Sueca 23, 46006 València', // {String} the address, shown and searched
		lat: 39.4610,                            // {Number} latitude
		lon: -0.3741,                            // {Number} longitude (lng works too)
		phone: '+34 960 000 101',                // {String} optional, a "call" link (tel:)
		email: 'russafa@example.com',            // {String} optional, an "email" link (mailto:)
		url: 'https://example.com/russafa',      // {String} optional, a "website" link (http and https only; "example.com" gets https://)
		hours: {                                 // {Object} optional, the model of the OpeningHours component
			mon: [['09:00', '14:00'], ['17:00', '20:30']],
			sat: [['09:00', '14:00']],
			sun: []
		},
		tags: ['Parking', 'Gluten free']         // {Array} optional, words for the tag filter
	}
]
```

- Locations without valid coordinates are skipped. `null`, `undefined` or an empty array show an empty list and the map at `center` and `zoom`. Names, addresses, tags and links are escaped.
- **Search**: the field filters by name, address and tags while typing, without accents and without case (`placa` finds `Plaça`); every word must match. The number of results is announced to screen readers.
- **Tags**: when the locations have `tags` (and `tagfilter:true`), a row of toggle buttons filters them; with several tags pressed, a location must have all of them.
- **Near me**: the browser asks for the location only when the user presses the button. While it waits the button shows a spinner and a notice says it; then the list is sorted by distance, each location shows its distance (Intl, kilometres or miles, see `units`), the user is a blue dot on the map (with the accuracy circle) and the map shows the user and the nearest location. A denied permission, a timeout or a browser without geolocation show a notice with the reason. A second press goes back to the normal order. The distance is a straight line (haversine), not the distance by road.
- **Open now**: from `hours` the location shows a badge `Open` (with a check) or `Closed` (with a cross), so it is not only colour, and `closes 20:30` or `opens Mon 09:00`. The day and time are those of the browser, or of `timezone` (example: `Europe/Madrid`, the time zone of the locations), computed with `Intl`. Ranges that continue are joined (`['00:00', '24:00']` every day is `Open 24 hours`; `fri: [['20:00', '24:00']]` and `sat: [['00:00', '02:00']]` close at 02:00). The badges are updated every minute. A location without `hours` has no badge; an `hours` object without ranges is always closed. Times and day names are formatted by `Intl` in the language of the page.
- **Actions** of each location: directions (links that open the route in the map app of the user: OpenStreetMap, Google Maps, Apple Maps, chosen with `directions`; after "near me" they start at the user), call, email and website. With one provider the action is one link; with more, a "Directions" button opens the links under it. Links that leave the page open in a new tab and say it to screen readers.
- **Keyboard**: `Tab` goes through the search, near me, the tags, the locations and their actions, and the markers of the map; in the list `↑`/`↓`/`Home`/`End` move between the locations; `Enter` selects. The map is focusable (arrows move it, `+`/`-` zoom) and its markers are buttons named `1. Forn Russafa`, numbered like the list. The selected location is marked with `aria-current`, a bar, a filled number and a bigger orange marker (shape and colour).
- Nearby markers are grouped (`cluster:true`) in a bubble with the count; a click zooms in. Selecting a location from the list zooms until its marker leaves the bubble.
- The label is the content of the tag (it can contain markup and `@(...)` translations); every other text is an option with an English default.
- Dark mode, forced colours (Windows high contrast) and reduced motion are supported. Touch targets are at least 44 px.

__OpenStreetMap__:

- The attribution "© OpenStreetMap contributors" is always shown and cannot be disabled. `attribution` adds the credit of another tile provider after it.
- The default tiles come from `tile.openstreetmap.org`, run by volunteers. Follow its [tile usage policy](https://operations.osmfoundation.org/policies/tiles/): **a site with heavy traffic must use its own tile server or a tile provider** (set `tiles`). The engine loads only the tiles of the view, without prefetching, and uses the cache of the browser.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `height {Number}` the height in pixels of the list and the map side by side (default: `420`)
- `mapheight {Number}` the height in pixels of the map when they are stacked (narrower than 600 px) (default: `220`)
- `listheight {Number}` the maximal height in pixels of the list when they are stacked; it scrolls (default: `300`)
- `center {String}` `lat,lon` of the map without locations, example: `40.4168,-3.7038` (default: `20,0`)
- `zoom {Number}` the zoom of the map without locations (default: `2`)
- `minzoom {Number}` the smallest zoom (default: `1`)
- `maxzoom {Number}` the biggest zoom (default: `19`)
- `tiles {String}` a URL template of raster tiles with `{z}`, `{x}`, `{y}`, optional `{s}` and `{r}`; write `:` as `\:` inside the `config` attribute (default: `''`, OpenStreetMap)
- `attribution {String}` HTML with the credit of the tile provider, shown after the OpenStreetMap attribution (default: `''`)
- `cluster {Boolean}` groups nearby markers into a bubble with the count (default: `true`)
- `wheel {String}` `ctrl` zooms with `Ctrl`/`⌘` + wheel and lets the page scroll, `true` zooms with every wheel, `false` never (default: `ctrl`)
- `locale {String}` a language for distances, times and day names, example: `es-ES`; empty is the language of the page (default: `''`)
- `units {String}` `km` or `mi`; empty chooses by the region of the locale (miles in the US, the UK, Liberia and Myanmar) (default: `''`)
- `timezone {String}` the IANA time zone of the locations for "open now", example: `Europe/Madrid`; empty is the time zone of the browser (default: `''`)
- `directions {String}` the providers of the directions links, separated by commas: `osm`, `google`, `apple`; empty hides them (default: `osm,google,apple`)
- `tagfilter {Boolean}` shows the tag filter when the locations have tags (default: `true`)
- `search {String}` the label and placeholder of the search field (default: `Search locations`)
- `nearme {String}` the text of the near me button (default: `Near me`)
- `locating {String}` the notice while the browser looks for the location (default: `Finding your location…`)
- `sorted {String}` the notice when the list is sorted by distance (default: `Sorted by distance from you`)
- `denied {String}` the notice when the user denies the permission (default: `Location permission was denied. Allow it in the settings of your browser to sort by distance.`)
- `unavailable {String}` the notice when the location cannot be found or it takes too long (default: `Your location could not be found. Try again later.`)
- `unsupported {String}` the notice when the browser has no geolocation (default: `This browser cannot share your location.`)
- `you {String}` the name of the marker of the user (default: `Your location`)
- `tags {String}` the name of the group of tag buttons (default: `Filter`)
- `open {String}` the badge of an open location (default: `Open`)
- `closed {String}` the badge of a closed location (default: `Closed`)
- `allday {String}` the badge of a location that never closes (default: `Open 24 hours`)
- `closes {String}` when an open location closes, `{0}` is the time or the day and time (default: `closes {0}`)
- `opens {String}` when a closed location opens, `{0}` is the time or the day and time (default: `opens {0}`)
- `directionstext {String}` the text of the directions action (default: `Directions`)
- `call {String}` the hidden text before the phone number of the call link (default: `Call`)
- `email {String}` the text of the email link (default: `Email`)
- `web {String}` the text of the website link (default: `Website`)
- `newtab {String}` the hidden text of the links that open a new tab (default: `opens in a new tab`)
- `result {String}` one result announced after a search or a filter, `{0}` is the count; `Intl.PluralRules` chooses it or `results` (default: `{0} location`)
- `results {String}` the number of results announced after a search or a filter, `{0}` is the count (default: `{0} locations`)
- `empty {String}` the text of an empty list (default: `No locations match`)
- `map {String}` the name of the map and of the region for screen readers when there is no label (default: `Map`)
- `help {String}` the description of the map for screen readers (default: `Arrow keys move the map, plus and minus zoom, Tab goes through the locations`)
- `zoomin {String}` the text of the zoom in button (default: `Zoom in`)
- `zoomout {String}` the text of the zoom out button (default: `Zoom out`)
- `fit {String}` the text of the button that shows all locations (default: `Show all locations`)
- `places {String}` the name of a bubble, `{0}` is the count (default: `{0} locations, zoom in`)
- `wheelhint {String}` the hint shown when the wheel is used without `Ctrl`, `{0}` is `Ctrl` or `⌘` (default: `Use {0} + scroll to zoom the map`)

__Callbacks__:

- `click {String}` link to a global `function(location, component)`, executed when the user selects a location in the list or on the map; `location` is the object of the model

__Good to know__:

- The component only reads the model: the selection, the search, the tags and the location of the user stay inside it.
- The location of the user is never stored or sent: it is used in the browser to sort and in the directions links that the user opens.
- Directions are links to `https://www.openstreetmap.org/directions?route=;LAT,LON`, `https://www.google.com/maps/dir/?api=1&destination=LAT,LON` and `https://maps.apple.com/?daddr=LAT,LON`; there is no routing server. For a route drawn on the map use the `RouteMap` component.

__Runtime__: jComponent v20, no dependencies.
