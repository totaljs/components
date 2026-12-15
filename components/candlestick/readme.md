---
name: Candlestick
description: Candlestick chart of open, high, low and close prices over time with volume bars, a crosshair, zoom and pan by wheel, drag and keyboard, the last price and live updates without redrawing
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:23
updated: 2026-12-15 12:23
jcomponent: v20
---

# Candlestick

Shows how a price moves in every period: where it opened, how high and how low it went and where it closed, with the traded volume below. It suits prices of shares, products, energy or currencies, and any value with an open, a range and a close per period (the load of a server per minute, the temperature per day). The time axis has one slot per candle, so periods without data (weekends, nights) leave no gaps.

The model is an `Array` of candles:

```js
[
	{ date: new Date(2026, 11, 14), open: 42.1, high: 43.8, low: 41.6, close: 43.2, volume: 128400 },
	{ date: '2026-12-15', open: 43.2, high: 43.5, low: 41.9, close: 42.4 }   // volume is optional
]
```

- `date` is a `Date`, an ISO string or a timestamp in milliseconds. Candles without a valid date, open or close are skipped; `high` and `low` default to the open and the close. The candles are sorted by date when they are not.
- A candle that closes at or above its open is up: a hollow body with a green outline. A candle that closes below is down: a filled orange body. The colours are the green and the orange of the colour-blind safe palette of TimeChart, with their own steps for dark mode; the tooltip adds `▲` or `▼` and the signed change.
- The crosshair follows the pointer with the price on the right axis and the date on the time axis; the tooltip has the open, the high, the low, the close, the change against the previous close and the volume.
- The wheel (or a pinch on a touchpad) zooms around the pointer, dragging or a sideways swipe pans. The view never shows fewer than 5 candles or candles thinner than 6 px, so the hollow bodies always stay visible. The page scrolls normally when the chart cannot zoom any further.
- Live data: `SET()` the whole array again with the last candle changed or new candles added. The chart moves the existing candles instead of drawing them again, so nothing flickers. When the view ends at the last candle it follows the new ones; when the user is looking at older candles, the view stays on the same dates. The last price is a dashed line with a tag on the axis that pulses once on every new price (not with reduced motion).
- The chart is focusable: `←` `→` move the crosshair (with `Shift` by 10), `Page Up`/`Page Down` by one screen, `Home`/`End` to the first and the last candle, `+` and `-` zoom, `Escape` hides it. A screen reader announces the values of the candle and a hidden table has all the candles.
- The label is the content of the tag and `texts` and `empty` are texts of the configuration, so all of them can be `@(...)` translations. Dates are formatted with `Intl.DateTimeFormat` in the language of the page or `locale`. It redraws itself when its container changes size.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `height {Number}` height of the chart in pixels, with the time axis and the volume (default: `300`)
- `volume {Boolean}` shows the volume bars when the candles have a volume (default: `true`)
- `grid {Boolean}` grid lines (default: `true`)
- `visible {Number}` the count of candles shown at the start (fewer when they do not fit) (default: `60`)
- `format {String}` `number` or `currency` (default: `number`)
- `decimals {Number}` the count of decimals of the prices (default: `2`)
- `compact {Boolean}` prices from 10,000 are shortened: `12.5K` (default: `false`)
- `currency {String}` the currency code for `format:currency` (default: `EUR`)
- `unit {String}` a unit after prices of `format:number`, example: `pts` (default: `''`)
- `locale {String}` a language for numbers and dates, example: `es-ES`; empty is the language of the page (default: `''`)
- `dates {String}` the format of the dates: `auto` (from the distance between candles), `seconds`, `time`, `datetime`, `date` or `month` (default: `auto`)
- `texts {String}` the texts separated with `|`, in this order: open, high, low, close, volume, change (default: `Open|High|Low|Close|Volume|Change`)
- `empty {String}` the text when there is no data (default: `No data`)

__Callbacks__:

- `click {String}` link to a global `function(candle, component)`, executed when the user clicks a candle (without dragging) or presses `Enter`/`Space` on it; `candle` is `{ index, date, open, high, low, close, volume, change }`, where `change` is the change against the previous close as a fraction (`0.012` is 1.2 %)

__Runtime__: jComponent v20, no dependencies.
