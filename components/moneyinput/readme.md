---
name: MoneyInput
description: Amount field with a currency, formatted in the language of the page when it is not focused, plain to edit, accepting a comma or a dot as the decimal separator
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:40
updated: 2026-12-15 11:40
jcomponent: v20
---

# MoneyInput

A field for an amount of money: prices, budgets, balances. The label is the content of the tag.

The model is a `Number` (`1249.5`), or `null` when the field is empty. It is written when the field loses the focus or with `Enter`.

- Not focused, the amount is formatted with `Intl.NumberFormat` in the language of the page (`1,249.50` in English, `1.249,50` in Spanish); focused, it is a plain number to edit (`1249.50`).
- The symbol of the currency is beside the field, on the side where the language writes it (`€ 12.00` in English, `12,00 €` in Spanish). The screen reader hears the name of the currency with the label: "Price (Euro)".
- Typing accepts both separators: `12,5` and `12.5` are 12.5; `1.234,56` and `1,234.56` are 1234.56 (with both, the last one is the decimal one). One separator alone before three digits is the group separator when it is the one of the language (`1,000` is 1000 in English and 1 in Spanish). A text that is not an amount goes back to the value; `Escape` discards the typing.
- The amount is rounded to the decimals of the currency (2 for EUR, 0 for JPY, 3 for KWD) and kept between `min` and `max`. Without `negative`, a minus sign is dropped.

__Configuration__:

- `label {String}` the label when the tag has no content (default: `''`)
- `currency {String}` ISO 4217 code of the currency, example: `USD` (default: `EUR`)
- `locale {String}` a language for the format, example: `es-ES`; empty is the language of the page or of the browser (default: `''`)
- `decimals {Number}` count of decimals, empty takes the ones of the currency (default: `''`)
- `min {Number}` the minimum, empty is no limit (default: `''`)
- `max {Number}` the maximum, empty is no limit (default: `''`)
- `negative {Boolean}` allows negative amounts (default: `false`)
- `disabled {Boolean}` disables the field (default: `false`)
- `required {Boolean}` the amount must not be empty (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after a change by the user; `value` is the model

__Good to know__:

- `inputmode` opens the decimal keyboard on phones (the text keyboard with `negative:true`, because the decimal one has no minus sign).
- The configuration can be changed in runtime: `SETTER('moneyinput/reconfigure', 'currency:GBP')`.
- The component supports dark mode (`.ui-dark`) and `prefers-reduced-motion`.
- jComponent v20, no dependencies.
