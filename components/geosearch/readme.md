---
name: GeoSearch
description: Search of addresses and places with OpenStreetMap Nominatim, on Enter only and within its usage policy, with a keyboard list of results and the chosen place with its coordinates and address
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-16 07:52
updated: 2026-12-16 07:52
jcomponent: v20
---

# GeoSearch

A field to find an address or a place with [Nominatim](https://nominatim.org/), the geocoder of OpenStreetMap. The person writes the address and presses `Enter` or the search button; the results come in a list with the name, the type of place and the rest of the address, and choosing one writes it to the model. The label is the content of the tag.

The model is an `Object`, or `null` when no place is chosen:

```js
{
	lat: 40.4168,
	lon: -3.7035,
	name: 'Puerta del Sol, Sol, Centro, Madrid, Comunidad de Madrid, 28013, España',
	address: {
		country: 'España',
		countrycode: 'ES',
		region: 'Comunidad de Madrid',
		city: 'Madrid',
		postalcode: '28013',
		street: 'Puerta del Sol',
		housenumber: ''
	}
}
```

`name` is the `display_name` of Nominatim; the `address` comes from `addressdetails=1`: `region` is the first of `state`, `province`, `region`, `state_district`, `county`; `city` the first of `city`, `town`, `village`, `municipality`, `hamlet`, `suburb`; `street` the first of `road`, `pedestrian`, `footway`, `path`, `square`, `place`. Missing parts are `''`. The names come in the language of the page (`accept-language`).

- The chosen result is marked in the list. When there is no list (the page was opened with a model), the chosen place is shown with its coordinates and a button to clear it (the model becomes `null`).
- Keyboard: `Enter` in the field searches, `ArrowDown` goes to the results (to the chosen one if it is there), arrows and `Home`/`End` move, `Enter` or `Space` chooses, `Escape` or `ArrowUp` on the first result go back to the field, typing goes back to the field.
- States: searching (the button turns into a spinner and is disabled), no results, error and timeout are written under the field and announced to screen readers; the count of results is announced only.

__Usage policy of Nominatim__:

The public server [nominatim.openstreetmap.org](https://nominatim.openstreetmap.org/) is free, run by volunteers on donated servers, and its [usage policy](https://operations.osmfoundation.org/policies/nominatim/) must be followed, or the site gets blocked. The component is built for it:

- **No search as you type**: a request is sent only with `Enter` or the button, never while typing (autocomplete against the public server is forbidden).
- **One request per second at most** for the whole page, shared by every instance: a second search waits for its turn and the button stays disabled until the answer comes.
- **Cache**: the answers are kept in memory for the life of the page, so the same search is not sent again.
- **Identification**: the browser sends the `Referer` of the page, which the policy asks for; nothing strips it. Do not set a `no-referrer` policy on pages that use the public server.
- **Attribution**: "© OpenStreetMap contributors" with a link to the copyright page is shown with the results and with the chosen place (the data is ODbL).
- `limit` is at most 40.

The public server is for light use: a contact form, a few searches an hour. For heavy use (many users, bulk geocoding, an app that searches all day) run your own Nominatim or use a commercial provider with the same API, and set it in `url`; the requests and the cache work the same.

__Configuration__:

- `label {String}` the label when the tag has no content (default: `''`)
- `placeholder {String}` a placeholder of the field, example: `Street, city or place` (default: `''`)
- `url {String}` the search endpoint of Nominatim, for an own instance, example: `https://nominatim.example.com/search`; empty is `https://nominatim.openstreetmap.org/search` (default: `''`)
- `limit {Number}` the maximum count of results, from `1` to `40` (default: `5`)
- `countries {String}` ISO codes that limit the search, separated with commas, example: `es,pt` (`countrycodes` of Nominatim) (default: `''`)
- `locale {String}` the language of the results, example: `es-ES`; empty is the language of the page or of the browser (default: `''`)
- `timeout {Number}` milliseconds to wait for an answer (default: `15000`)
- `disabled {Boolean}` disables the field, the button, the results and the clear button (default: `false`)
- `required {Boolean}` a place must be chosen (default: `false`)
- `button {String}` accessible name of the search button (default: `Search`)
- `results {String}` accessible name of the list of results (default: `Places`)
- `searching {String}` the text while a search waits or runs (default: `Searching…`)
- `found {String}` the text announced with the count of results, `{0}` is the count (default: `{0} places found`)
- `empty {String}` the text when nothing is found (default: `No places found`)
- `error {String}` the text when the search fails or times out (default: `The search failed, try again later`)
- `clear {String}` accessible name of the button that clears the chosen place (default: `Clear`)
- `attribution {String}` the text of the link to the OpenStreetMap copyright page (default: `© OpenStreetMap contributors`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed once after the user chooses a place or clears it; `value` is the model or `null`

__Methods__:

- `show(query, results)` shows results received in another way (from a server that searches for the app, or a saved answer), without a request: `query` is the text of the field and `results` an array in the format of Nominatim `jsonv2` with `addressdetails=1`. Example: `SETTER('#myid/show', 'Puerta del Sol', results)` with `$id:myid` in the configuration.

__Good to know__:

- The example sends no request when it opens: the first instance shows a static sample with `show()`.
- The request is a plain `GET` without custom headers, so there is no CORS preflight.
- The configuration can be changed in runtime: `SETTER('geosearch/reconfigure', 'countries:fr')`.
- The component supports dark mode (`.ui-dark`), `prefers-reduced-motion` and forced colours.
- jComponent v20, no dependencies.
