---
name: PhoneInput
description: Phone number with a searchable country selector (flag and calling code), grouped while typing and stored in E.164
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:40
updated: 2026-12-15 11:40
jcomponent: v20
---

# PhoneInput

A phone number with its country: a button with the flag and the calling code (`🇪🇸 +34`) opens a list of the countries to search, and the number is shown in readable groups while it is typed (`612 345 678`). The label is the content of the tag.

The model is a `String` in E.164: `'+34612345678'`, or `''` when there is no number. It is written when the field loses the focus, with `Enter` and when the country changes.

- The names of the countries come from `Intl.DisplayNames` in the language of the page ("Alemania", "Deutschland", "Germany"), sorted with the rules of the language. The search matches the start of any word of the name, without accents (`cote` finds "Côte d’Ivoire"), the ISO code (`sk`) or the calling code (`+421`).
- The default country is `country`, or the region of the language of the page or of the browser, or the first of `preferred`. The `preferred` countries are at the top of the list.
- A number typed or pasted with `+` or `00` (`+44 7700 900123`) selects its country. With a calling code of several countries (`+1`, `+7`, `+44`...) the current country stays when it has that code, then a preferred one, then the main one (`+1` is the United States, `+7` Russia).
- The trunk prefix `0` typed at the start (`07700 900123`) is not stored (except in Italy, San Marino, Vatican City and Côte d’Ivoire, where it is part of the number).
- Validation is rough: the count of digits of the number is checked for about 35 common countries (Spain 9, the United States and Canada 10, Germany 6-11...) and 4 to 15 for the rest. A number with a wrong length is invalid even when it is not `required`.
- Keyboard: on the country button `Enter`, `Space` or `ArrowDown` open the list with the focus in the search field; `ArrowDown` goes to the countries, arrows, `PageUp`/`PageDown`, `Home`/`End` move, `Enter` chooses (in the search field, the first result), typing goes back to the search, `Escape` closes. A click outside or the focus leaving the component close it too.
- Backspace on a space of the groups deletes the digit before it.

__Configuration__:

- `label {String}` the label when the tag has no content (default: `''`)
- `country {String}` ISO code of the default country, example: `ES`; empty is the region of the language (default: `''`)
- `preferred {String}` ISO codes of the countries at the top of the list, separated with commas, example: `ES,PT,FR` (default: `''`)
- `locale {String}` a language for the names of the countries, example: `es-ES`; empty is the language of the page or of the browser (default: `''`)
- `placeholder {String}` a placeholder of the number, example: `612 345 678` (default: `''`)
- `countrylabel {String}` accessible name of the country button and of the list (default: `Country`)
- `search {String}` placeholder and accessible name of the search field (default: `Search`)
- `empty {String}` the text when the search finds no country (default: `No results`)
- `disabled {Boolean}` disables the field and the country button (default: `false`)
- `required {Boolean}` the number must not be empty (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after a change by the user (the number or the country); `value` is the model

__Good to know__:

- The table of calling codes (about 245 countries and territories) is inside the component; no data is loaded.
- Flags are emoji: Windows shows the two letters of the country instead of the flag.
- The number field has `type="tel"` and `autocomplete="tel"`, so the browser can fill it (an international number selects its country).
- The configuration can be changed in runtime: `SETTER('phoneinput/reconfigure', 'preferred:SK,CZ')`.
- The component supports dark mode (`.ui-dark`) and `prefers-reduced-motion`.
- jComponent v20, no dependencies.
