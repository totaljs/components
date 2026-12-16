---
name: AddressInput
description: Postal address with a searchable country selector, fields in the order of each country, postal code and city filled from GeoNames data and postal code validation
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-16 07:52
updated: 2026-12-16 08:25
jcomponent: v20
---

# AddressInput

The part of a form for a postal address: country, street lines, city, region (province, state, county...) and postal code. The fields, their names and their order follow the country: Spain shows the postal code before the city and the province under them, the United States city, then state and ZIP code, the United Kingdom town and postcode, Germany the postal code before the city. The label is the content of the tag.

The model is an `Object`, or `null` when there is no address:

```js
{
	country: 'ES',          // ISO 3166-1 alpha-2
	region: 'Madrid',       // province, state, county...
	city: 'Madrid',
	postalcode: '28013',
	street: 'Calle Mayor 1',
	street2: '3º B',
	regioncode: 'M',        // only when the data knows it
	lat: 40.418,            // only when the place comes from the data
	lon: -3.707
}
```

Every text key is always there (`''` when empty). `regioncode`, `lat` and `lon` are written only when the region and the place were found in the data, and they are removed when the city, the postal code or the region no longer match it. A text field is written when it loses the focus or with `Enter`; a place chosen from a list is written at once.

- **Country**: a button with the flag and the name opens a list to search, with the names from `Intl.DisplayNames` in the language of the page, sorted with its rules. The search matches the start of any word without accents (`cote` finds "Côte d’Ivoire") or the ISO code. `preferred` countries are at the top. The default country is `country`, or the region of the language of the page or of the browser, or the first of `preferred`. Changing the country empties the region and the postal code.
- **Formats**: a table inside the component has the layout, the required fields, the names of the fields and a pattern of the postal code for 55 countries (ES, US, GB, DE, FR, IT, PT, NL, BE, CH, AT, IE, the Nordic countries, Central and Eastern Europe, the Americas, Asia...). Other countries get street, postal code + city and region, with street and city required.
- **Postal code**: typing a code known by the data fills the city and the region; when several places share the code, a list offers them. A code longer than the one in the data matches by its start (the GeoNames file of GB has `SW1A`, the person types `SW1A 1AA`).
- **City**: typing suggests the places of the data (start of any word, without accents); choosing one fills the region and the postal code when the place has only one.
- **Region**: with data, a searchable select: typing filters the list, `ArrowDown` or a click shows all of it, and a text that is not in the list goes back to the previous value. Without data it is free text.
- **Without data** (the file of the country does not exist, it fails or the country has no data) every field is plain text: the form always works.
- **Validation**: with `required`, the fields required by the country must be filled. An address that is partly filled is checked too (an empty one is valid when it is not `required`), and a postal code that does not match the pattern of its country is invalid. The wrong fields get a red border and `aria-invalid`; the postal code shows the text of `postalerror`.
- **Keyboard and screen readers**: the fields are inside a `fieldset` with the label as its `legend`. City, region and postal code are ARIA comboboxes when there is data: `ArrowDown`/`ArrowUp` move in the list, `Enter` chooses, `Escape` closes. The country list works as in PhoneInput (`Enter`, `Space` or `ArrowDown` open it, arrows, `PageUp`/`PageDown`, `Home`/`End`, `Enter` chooses, `Escape` closes). A city and region filled from the postal code are announced.
- The inputs have the `autocomplete` tokens of addresses (`address-line1`, `address-line2`, `address-level2`, `address-level1`, `postal-code`), so the browser can fill them.

__Data__:

The regions and places of a country are read once, when the person goes into the postal code, the city or the region (or at once from `data`), from:

```
config.url || ((DEF.cdn || 'https://cdn.componentator.com') + '/addressinput/j-address-{0}.json')
```

`{0}` is the ISO code in lower case (`addressinput/j-address-es.json`). A file that does not exist (404), a network error or an invalid file leave the fields as free text; the browser itself logs the failed request in its console.

The files of the 125 countries of GeoNames are in the folder `cdn/addressinput/` of the repository (built from the GeoNames postal codes, CC BY 4.0).

The files are made from the [GeoNames](https://www.geonames.org/) postal code data, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): the credit is required, so the component shows "Data from GeoNames" with a link above the fields whenever the data of the country is used. Apps that host their own files keep it (or put their own source in `credit` of the file).

The format of `j-address-{cc}.json`:

```json
{
	"country": "ES",
	"regions": [["C", "A Coruña"], ["B", "Barcelona"], ["M", "Madrid"]],
	"places": [
		["08001", "Barcelona", 1, 41.38, 2.168],
		["15001", "A Coruña", 0, 43.371, -8.396],
		["28001", "Madrid", 2, 40.425, -3.683],
		["28013", "Madrid", 2, 40.418, -3.707]
	]
}
```

- `country {String}` ISO code in upper case.
- `regions {Array}` the regions of the address of the country, each `[code, name]` (`code` may be `""`), or only the name as a string. Use the level people write in an address: GeoNames `admin2` (province) for ES, IT, FR and BE, `admin1` (state, Land, county...) for the rest.
- `places {Array}` each `[postalcode, place, region, lat, lon]`: `region` is the index in `regions` (`-1` when unknown), `lat` and `lon` are optional and rounded to 3 decimals (about 100 m). One row per GeoNames row: a place with several codes repeats, a code with several places repeats. Sorted by postal code. The postal code is written as people write it (`1000-001`, `SW1A`); spaces and dashes are ignored when comparing.
- `credit {Array}` optional `[name, url]` of the source; the default is `["GeoNames", "https://www.geonames.org/"]`.
- `v {Number}` optional version of the format, `1`.

A file is plain JSON, minified, served with gzip. An app can host its own files (`url`) or give the data in a path (`data`) with one country (`{ country, regions, places }`) or several (`{ ES: {...}, PT: {...} }`); the `data` path is read first and the URL is used for the other countries.

__Configuration__:

- `label {String}` the label when the tag has no content (default: `''`)
- `country {String}` ISO code of the default country, example: `ES`; empty is the region of the language (default: `''`)
- `preferred {String}` ISO codes of the countries at the top of the list, separated with commas, example: `ES,PT,FR` (default: `''`)
- `locale {String}` a language for the names of the countries, example: `es-ES`; empty is the language of the page or of the browser (default: `''`)
- `url {String}` URL of the data files with `{0}` for the country code in lower case, example: `/address/{0}.json`; empty is `addressinput/j-address-{0}.json` of `DEF.cdn` (default: `''`)
- `data {String}` a path to the data of one or more countries, read before `url` (default: `''`)
- `street2 {Boolean}` shows the second line of the street, next to the first one (default: `true`)
- `disabled {Boolean}` disables every field (default: `false`)
- `required {Boolean}` the fields required by the country must be filled (default: `false`)
- `countrylabel {String}` the name of the country field and of its list (default: `Country`)
- `streetlabel {String}` the name of the first line of the street (default: `Street address`)
- `street2label {String}` the name of the second line, example: `Floor, door` (default: `Apt, suite`)
- `citylabel {String}` the name of the city field (default: `City`)
- `townlabel {String}` the name of the city field in GB, IE and NZ (default: `Town`)
- `suburblabel {String}` the name of the city field in AU (default: `Suburb`)
- `regionlabel {String}` the name of the region field when the country has no other name (default: `Region`)
- `statelabel {String}` the name of the region in US, AU, BR, IN, MX and MY (default: `State`)
- `provincelabel {String}` the name of the region in ES, IT, CA, AR, CN, KR, TR... (default: `Province`)
- `countylabel {String}` the name of the region in IE and RO (default: `County`)
- `prefecturelabel {String}` the name of the region in JP (default: `Prefecture`)
- `postallabel {String}` the name of the postal code field (default: `Postal code`)
- `ziplabel {String}` the name of the postal code in US (default: `ZIP code`)
- `postcodelabel {String}` the name of the postal code in GB and AU (default: `Postcode`)
- `search {String}` placeholder and accessible name of the search of countries (default: `Search`)
- `empty {String}` the text when the search finds no country (default: `No results`)
- `postalerror {String}` the text under a postal code that does not match its country (default: `Check the postal code`)
- `places {String}` accessible name of the list of places of a postal code (default: `Places`)
- `credit {String}` the text before the link of the data source (default: `Data from`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed once after each change by the user; `value` is the model

__Good to know__:

- Flags are emoji: Windows shows the two letters of the country instead of the flag.
- The patterns of postal codes are rough (format, not existence): a code can match and still not exist.
- The data of a country is loaded once per instance; the browser cache serves it to the other instances.
- The configuration can be changed in runtime: `SETTER('addressinput/reconfigure', 'preferred:ES,PT')`.
- The component supports dark mode (`.ui-dark`), `prefers-reduced-motion` and forced colours.
- jComponent v20, no dependencies.
