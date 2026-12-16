---
name: ContactCard
description: The "contact us / how to get here" block of a business website: an OpenStreetMap map with the place, open now, weekly hours, contact buttons, route links and an optional contact form
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-16 08:04
updated: 2026-12-16 08:40
jcomponent: v20
---

# ContactCard

The contact block of a shop, a studio or an office: a map of [OpenStreetMap](https://www.openstreetmap.org/) with the place and a card with the name, the address (with a copy button), whether it is open now ("Open now · closes at 8:00 PM", "Closed · opens tomorrow at 9:00 AM"), the opening hours of the week with today marked, buttons to call, write an email, open WhatsApp and the website, and "How to get here" links that open the route in the map app of the visitor. A contact form can be added below (`form:true`); the component never sends anything by itself.

The model is an `Object` with the business:

```js
{
	name: 'Panadería La Espiga',     // {String}
	address: {                       // {String|Object} a string (new lines are kept) or an object
		street: 'Calle del Espíritu Santo 18',
		postalcode: '28004',
		city: 'Madrid',
		region: '',                  // optional
		country: ''                  // optional
	},
	lat: 40.42452,                   // {Number} latitude (without lat/lon there is no map and no route links)
	lon: -3.70420,                   // {Number} longitude (lng works too)
	phone: '+34 915 32 18 46',       // {String} optional, shown as written, called with tel:
	email: 'hola@laespiga.example',  // {String} optional, mailto:
	whatsapp: '+34 612 345 678',     // {String|Boolean} optional, a number for https://wa.me/ or true to use phone
	url: 'laespiga.example',         // {String} optional, the website (https:// is added when it is missing)
	notes: 'Parking at Plaza de...', // {String} optional, access, parking... (new lines are kept)
	hours: {                         // {Object} optional, the format of the openinghours component
		mon: [['09:00', '14:00'], ['17:00', '20:00']],
		sat: [['09:00', '14:00']],
		sun: []                      // a missing or empty day is closed
	}
}
```

- `null` or an empty value shows nothing but the label. Every value is escaped; only `http`/`https` websites and a valid email become links.
- **Open now** is computed in the time zone of the business (`timezone`, for example `Europe/Madrid`) with `Intl`, so a visitor in another country sees the right state. When the time zone of the visitor is different, a line says whose time the hours are and what time it is there. The state is a word and an icon (a tick or a cross), not only a colour, and it is updated every minute. A range that ends at `24:00` and the next day starting at `00:00` are one opening (a night across midnight: "closes tomorrow at 1:00 AM"); seven days of `00:00`–`24:00` is "Open 24 hours".
- **Hours**: the names of the days and the times come from `Intl` in the language of the page or `locale` (`8:00 PM` in English, `20:00` in Spanish); the week starts on the first day of the locale or on `firstday`. Today is bold with a bar on its side and "(today)" for screen readers (`aria-current="date"`). The table is in a disclosure (`<details>`), open by default (`expand`); it keeps the state the visitor left it in.
- **Address**: an object is written with `addressformat`, lines separated by `|`, so each country can have its order (`{street}|{city}, {region} {postalcode}` for the United States). Empty parts and their commas are removed. The copy button copies the lines joined with commas and says "Address copied".
- **Contact buttons** are links of 44 px: `tel:` with the digits of `phone`, `mailto:`, `https://wa.me/<digits>` and the website (WhatsApp and the website open in a new tab, which is said to screen readers). On narrow containers (under 400 px) they show only their icon; their names stay for screen readers and in the tooltip.
- **How to get here** opens the route to the coordinates in the app the visitor chooses, in the order of `directions`: `osm` (`https://www.openstreetmap.org/directions?route=;LAT,LON`), `google` (`https://www.google.com/maps/dir/?api=1&destination=LAT,LON`), `apple` (`https://maps.apple.com/?daddr=LAT,LON`). No routing server is used. `directions:` empty hides them.
- **Map**: the map is static-friendly: the wheel does not zoom (`wheel:false`), so the page scrolls over it. It can be dragged and zoomed with the buttons, a double click, two fingers or the keyboard (`+`, `-`, arrows when it is focused); the button with the target centres the place again. The pin is decorative (the card says everything) and the map is named after the business. Only the tiles of the view are loaded, following the [tile usage policy](https://operations.osmfoundation.org/policies/tiles/) of OpenStreetMap; the attribution "© OpenStreetMap contributors" is always shown. A site with heavy traffic must use its own tile server or a provider (`tiles`, `attribution`).
- **Layout**: the map is on top on narrow containers and beside the card from 640 px (container queries, so it depends on the space of the component, not on the window).
- **Contact form** (`form:true`): name, email (checked), phone (optional), message (with a character counter, `maxlength`), the privacy consent (the link is `privacyurl`, the text `fconsent` with `{0}` for the link) and a hidden field against bots. When the visitor sends it, the fields are checked; the errors are written under each field (linked with `aria-describedby`, `aria-invalid`) and the focus goes to the first one. Then `send` is called with the data and the form is disabled until the app calls `done(ok, [message])`: success resets the form and shows `fsent` (or the message), an error keeps the data and shows `ferror` (or the message). Both are announced (`role="status"`). If the hidden field was filled (a bot), `send` is not called and the form looks sent. Without `send`, the form shows `ferror`.
- **Search engines** (`jsonld:true`): the component adds a `<script type="application/ld+json">` with a schema.org [`LocalBusiness`](https://schema.org/LocalBusiness) (name, address, coordinates, phone, email, website and `openingHoursSpecification`, where `24:00` is written `23:59`). It is built with `JSON.stringify` and `<`, `>` and `&` are escaped, so the data cannot close the script. Google reads JSON-LD added by scripts; other crawlers may only read it in the HTML of the server: render it there too if it matters.
- The label is the content of the tag (it can contain markup and `@(...)` translations). Every other text is an option with an English default; the name of the business is a heading of level `heading`, "How to get here" and the title of the form one level below.
- Dark mode (the map tiles are dimmed with the CSS variable `--omdark`, as in osmmap), forced colours (Windows high contrast) and reduced motion are supported. Every control has a visible focus.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `heading {Number}` the heading level of the name of the business, 1 to 6 (default: `3`)
- `height {Number}` the height of the map in pixels; beside the card it grows to the height of the card (default: `200`)
- `zoom {Number}` the zoom of the map, `19` is a street (default: `16`)
- `tiles {String}` a URL template of raster tiles with `{z}`, `{x}`, `{y}`, optional `{s}` and `{r}`, as in osmmap; write `:` as `\:` inside the `config` attribute (default: `''`, OpenStreetMap)
- `attribution {String}` HTML with the credit of the tile provider, shown after the OpenStreetMap attribution (default: `''`)
- `wheel {String}` `false` the wheel scrolls the page, `ctrl` zooms with `Ctrl`/`⌘` + wheel, `true` zooms with every wheel (default: `false`)
- `locale {String}` a language for the days, the times and the numbers, example: `es-ES`; empty is the language of the page (default: `''`)
- `timezone {String}` the IANA time zone of the business, example: `Europe/Madrid`; empty is the time zone of the visitor (default: `''`)
- `firstday {Number}` the first day of the table, `0` is Sunday and `1` Monday; empty is the one of the locale (default: `''`)
- `addressformat {String}` the lines of an address object separated by `|`, with `{street}`, `{postalcode}`, `{city}`, `{region}` and `{country}` (default: `{street}|{postalcode} {city}|{region}|{country}`)
- `directions {String}` the route links and their order, separated by commas: `osm`, `google`, `apple`; empty hides them (default: `osm,google,apple`)
- `expand {Boolean}` the table of hours is open at the start (default: `true`)
- `jsonld {Boolean}` adds the schema.org `LocalBusiness` JSON-LD (default: `false`)
- `form {Boolean}` shows the contact form (default: `false`)
- `maxlength {Number}` the maximum length of the message, `0` without limit and without counter (default: `1000`)
- `privacyurl {String}` the URL of the privacy policy (`https://...` or a path starting with `/`); write `:` as `\:` inside the `config` attribute (default: `''`)
- `map {String}` the name of the map without a business name, and its role description (default: `Map`)
- `help {String}` the description of the map for screen readers (default: `Arrow keys move the map, plus and minus zoom`)
- `zoomin {String}` the text of the zoom in button (default: `Zoom in`)
- `zoomout {String}` the text of the zoom out button (default: `Zoom out`)
- `wheelhint {String}` the hint shown with `wheel:ctrl` when the wheel is used without `Ctrl`, `{0}` is `Ctrl` or `⌘` (default: `Use {0} + scroll to zoom the map`)
- `recenter {String}` the text of the button that centres the place again (default: `Show the place`)
- `open {String}` the state when it is open (default: `Open now`)
- `closed {String}` the state when it is closed and the text of a closed day (default: `Closed`)
- `allday {String}` the state and the text of a day open 24 hours (default: `Open 24 hours`)
- `closesat {String}` `{0}` is the time (default: `closes at {0}`)
- `closestomorrow {String}` `{0}` is the time (default: `closes tomorrow at {0}`)
- `closeson {String}` `{0}` is the day, `{1}` the time (default: `closes {0} at {1}`)
- `opensat {String}` `{0}` is the time (default: `opens at {0}`)
- `openstomorrow {String}` `{0}` is the time (default: `opens tomorrow at {0}`)
- `openson {String}` `{0}` is the day, `{1}` the time (default: `opens {0} at {1}`)
- `today {String}` said by screen readers after the day of today (default: `today`)
- `hours {String}` the title of the table of hours (default: `Opening hours`)
- `tznote {String}` the line shown when the visitor is in another time zone: `{0}` is the name of the time zone ("Central European Standard Time"), `{1}` the time there now, `{2}` the city of the time zone ("Madrid") (default: `Hours in {0}, it is {1} there now`)
- `address {String}` said by screen readers before the address (default: `Address`)
- `copy {String}` the name of the copy button (default: `Copy address`)
- `copied {String}` announced after a copy (default: `Address copied`)
- `call {String}` the name of the phone button, `{0}` is the number (default: `Call {0}`)
- `email {String}` the name of the email button, `{0}` is the address (default: `Email {0}`)
- `whatsapp {String}` the text of the WhatsApp button (default: `WhatsApp`)
- `website {String}` the name of the website button, `{0}` is the domain (default: `Website {0}`)
- `route {String}` the title of the route links (default: `How to get here`)
- `osm {String}` the text of the OpenStreetMap link (default: `OpenStreetMap`)
- `google {String}` the text of the Google Maps link (default: `Google Maps`)
- `apple {String}` the text of the Apple Maps link (default: `Apple Maps`)
- `newtab {String}` said by screen readers after a link that opens a new tab (default: `opens in a new tab`)
- `formtitle {String}` the title of the form (default: `Write to us`)
- `fname {String}` the label of the name (default: `Name`)
- `femail {String}` the label of the email (default: `Email`)
- `fphone {String}` the label of the phone (default: `Phone (optional)`)
- `fmessage {String}` the label of the message (default: `Message`)
- `fconsent {String}` the text of the consent checkbox, `{0}` is the link `privacy`; empty hides the checkbox (default: `I accept the {0}`)
- `privacy {String}` the text of the link to the privacy policy (default: `privacy policy`)
- `fsubmit {String}` the text of the send button (default: `Send`)
- `fsending {String}` the text shown while sending (default: `Sending`)
- `fsent {String}` the text after a successful send (default: `Thank you. Your message was sent.`)
- `ferror {String}` the text after a failed send (default: `The message could not be sent. Try again later.`)
- `frequired {String}` the error of an empty field (default: `Fill in this field`)
- `finvalid {String}` the error of a wrong email (default: `Enter a valid email address`)
- `fconsenterror {String}` the error of the consent not checked (default: `Accept the privacy policy to send the message`)
- `ffix {String}` the text shown when some fields are wrong (default: `Check the marked fields`)
- `fcounter {String}` the counter of the message, `{0}` is the length, `{1}` the maximum (default: `{0} of {1} characters`)

__Callbacks__:

- `send {String}` link to a global `function(data, component, done)`, executed when the visitor sends a valid form; `data` is `{ name, email, phone, message, consent }` (trimmed strings, `consent` is `true`). Send it as you like and call `done(ok, [message])` once: `ok` `true` shows the success, `false` the error; `message` replaces the default text.

```js
function sendmessage(data, component, done) {
	// send data to your server here, then:
	done(true);                              // or done(false, 'The server is not available');
}
```

__Good to know__:

- The map engine is the `OSM ENGINE v1` block of the osmmap component, copied without changes.
- The phone is shown as written in the model; the `tel:` and WhatsApp links use only its digits (and `+`). A number in E.164 from the phoneinput component works; write it with spaces if you want it grouped.

__Runtime__: jComponent v20, no dependencies.
