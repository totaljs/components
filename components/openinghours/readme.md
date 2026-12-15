---
name: OpeningHours
description: Editor of weekly opening hours with several ranges per day (split shifts), closed days, open 24 hours and copy to all weekdays, with overlap validation
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:39
updated: 2026-12-15 11:39
jcomponent: v20
---

# OpeningHours

Edits the opening hours of a shop, an office or a service for the seven days of the week: each day is open or closed, and an open day has one or more ranges (a split shift like 09:00–14:00 and 17:00–20:00). A button per day opens it 24 hours and another copies its hours to all the weekdays.

The model is an `Object` with one key per day (`sun`, `mon`, `tue`, `wed`, `thu`, `fri`, `sat`) and an array of `[opens, closes]` ranges in `HH:mm`; an empty array is a closed day:

```js
{
	mon: [['09:00', '14:00'], ['17:00', '20:00']],
	tue: [['09:00', '14:00'], ['17:00', '20:00']],
	wed: [['09:00', '14:00'], ['17:00', '20:00']],
	thu: [['09:00', '14:00'], ['17:00', '20:00']],
	fri: [['09:00', '15:00']],
	sat: [['00:00', '24:00']],
	sun: []
}
```

- The empty value is `null` or `{}`: every day is closed. A missing key is a closed day; the component always writes the seven keys.
- `24:00` is the end of the day (the time field shows `00:00`; a closing time of `00:00` is written as `24:00`), so `['00:00', '24:00']` is open 24 hours and any time `t` of a day is open when `opens <= t < closes` with plain string comparison.
- A range never crosses midnight: the closing time must be after the opening time. A night that goes past midnight is two ranges on two days (`fri: [['20:00', '24:00']]`, `sat: [['00:00', '02:00']]`).
- Validation: each range must end after it starts and the ranges of a day must not overlap (`09:00–14:00` and `14:00–17:00` touch and are valid). An invalid day shows the message under it and marks its time fields; the model is still written, so the form sees the component as invalid (`COMPONENTS('path @invalid')`) until it is fixed.
- Opening a closed day restores its last hours, or `09:00–17:00`. "Copy to all weekdays" copies the day to every day that is not the weekend of the locale (`Intl.Locale` week info; Saturday and Sunday when the browser does not know it).
- The names of the days come from `Intl` in the language of the page and the week starts on the first day of the locale or on `firstday`; the times are native time fields, shown in the format of the browser.
- Each day is a group named after it for screen readers; the switch, the time fields and the icon buttons have their own names and the copy is announced. Every control is a native control reachable with `Tab`. On narrow containers (under 560 px) the hours go under the name of the day.
- The label is the content of the tag (it can contain markup and `@(...)` translations); it is the legend of the group.
- It does not show whether the place is open now; for that, compare the current day and time with the model as above.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `open {String}` the name of the switch of each day (default: `Open`)
- `closed {String}` the text of a closed day (default: `Closed`)
- `opens {String}` the name of the opening time field (default: `Opens`)
- `closes {String}` the name of the closing time field (default: `Closes`)
- `add {String}` the name of the button that adds a range (default: `Add hours`)
- `remove {String}` the name of the button that removes a range (default: `Remove hours`)
- `allday {String}` the name of the button that opens the day 24 hours (default: `Open 24 hours`)
- `copy {String}` the name of the button that copies the day to the weekdays (default: `Copy to all weekdays`)
- `copied {String}` the text announced to screen readers after a copy (default: `Copied`)
- `errorrange {String}` the message of a range that does not end after it starts (default: `The closing time must be after the opening time`)
- `erroroverlap {String}` the message of overlapping ranges (default: `The hours overlap`)
- `firstday {Number}` the first day of the week, `0` is Sunday and `1` Monday; empty is the one of the locale (default: `''`)
- `locale {String}` a language for the names of the days, example: `es-ES`; empty is the language of the page (default: `''`)
- `required {Boolean}` at least one day must be open (default: `false`)
- `disabled {Boolean}` disables the editor (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after each change by the user; `value` is the model

__Good to know__:

- The model is not the template of the `IsOpen` component: IsOpen renders a Tangular template with its own conditions, which is code and not data, so it cannot be edited by a form.

__Runtime__: jComponent v20, no dependencies.
