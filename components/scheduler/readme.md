---
name: Scheduler
description: Week, work week and day calendar by hours with all-day events, overlapping events side by side, the current time, and events you create, move and resize with the pointer or the keyboard
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:37
updated: 2026-12-15 11:42
jcomponent: v20
---

# Scheduler

An agenda by hours: the days of a week, of a work week or one day in columns, the hours in rows and the events as blocks. Drag on empty slots to create an event, drag an event to move it and drag its bottom edge to change its end; everything snaps to the slot. A toolbar has the previous and next period, today, the title with the dates and the switch of the views. It fills the hours of days, unlike `monthlycalendar` (a month grid) and `planner` (bars over the days of a year).

The model is an `Array` of events:

```js
[
	{ id: 1, start: new Date(2026, 11, 15, 9, 30), end: new Date(2026, 11, 15, 11), title: 'Planning' },
	{ id: 2, start: '2026-12-16T10:00', end: '2026-12-16T11:30', title: 'Design review', color: 2 },
	{ id: 3, start: '2026-12-17', end: '2026-12-19', title: 'Conference', allday: true, color: '#008300' },
	{ id: 4, start: '2026-12-18T15:00', end: '2026-12-18T17:00', title: 'Release', readonly: true }
]
```

- `start` and `end` are `Date` objects, timestamps or strings (`yyyy-MM-dd` is local midnight, `yyyy-MM-ddTHH:mm` local time). An event without a valid `start` is skipped; without an `end` it lasts one slot.
- `id` identifies the event (the index is used without it). `title` is text: it is escaped.
- `color` is a number from `1` to `8` (`1` is the primary colour of the app, the others a colour-blind safe palette with its own steps for dark mode) or a hex colour. The colour is a bar on the left of a light block, so the text keeps its contrast.
- `allday: true` puts the event in the row at the top. Its `end` is the midnight after the last day (exclusive); an `end` on the same day or inside the last day is accepted too.
- `readonly: true` keeps the event in place (dashed bar and a lock); it can still be clicked.
- Overlapping events share the width of the day. Events outside the hours of the view are kept at the top or the bottom edge, so they are never lost. An event over midnight has a part in each day.
- A red line marks the current time in the column of today; it moves every minute.
- After a move or a resize the component writes a copy of the array with a copy of the event (`start` and `end` as `Date`), then runs `change`. To create an event it only runs `create`: the app adds the event to the model (and may ask for a title first).
- The period on screen is given to the app on load and on every change with `navigate(from, to)`, and with `date` the component keeps a `Date` of the period in another path (setting that path from the code shows its period).
- `view` is the view at the start; on boxes narrower than `narrow` the default is the day view. The switch shows the views of `views` and keeps the choice of the user.
- Day names, dates and times come from `Intl` in the language of the page (or `locale`), with the 12 or 24-hour clock of the locale and the first day of the week of the locale (or `firstday`). The texts of the buttons are in the configuration, with English defaults.
- The label is the content of the tag (the accessible name of the calendar), so it can contain `@(...)` translations.

__Keyboard__: the calendar is one tab stop (a `grid` with a row of days, a row of all-day events and a row of hours).

- `Up`/`Down` go from the day to its events and back, `Left`/`Right` to the previous or next day (to the next period at the edge), `Home`/`End` to the first and last day, `PageUp`/`PageDown` to the previous and next period.
- On an event: `Enter` or `Space` runs `click`; `Alt+Up`/`Alt+Down` move it one slot, `Alt+Left`/`Alt+Right` one day, `Alt+Shift+Up`/`Alt+Shift+Down` change its end by one slot.
- On a day (with `create`): a slot is highlighted; `Alt+Up`/`Alt+Down` move it, `Alt+Shift+Up`/`Alt+Shift+Down` change its length, and `Enter` runs `create` with it.
- Events are buttons with the title, the date and the times as their name; moves and the keyboard slot are announced to screen readers.

__Touch__: a tap on an event runs `click`; press and hold (half a second) on an event or an empty slot to move it or to select hours, then drag. A quick swipe scrolls the page.

__Configuration__:

- `label {String}` the accessible name when the content of the tag is empty (default: `''`)
- `view {String}` the view at the start: `week`, `workweek` or `day` (default: `week`)
- `views {String}` the views in the switch, separated with commas; empty or one view hides the switch (default: `week,workweek,day`)
- `workdays {String}` the days of the work week, `0` is Sunday and `6` Saturday (default: `1,2,3,4,5`)
- `start {Number}` the first hour on screen, from `0` to `23` (default: `8`)
- `end {Number}` the hour where the day ends on screen, up to `24` (default: `20`)
- `slot {Number}` the minutes of a slot: the grid lines, the snap and the steps of the keyboard, example: `15`, `30`, `60` (default: `30`)
- `hourheight {Number}` the height of one hour in pixels (default: `48`)
- `maxheight {Number}` the maximum height of the hours in pixels, they scroll (to now or to the first event of the period); `0` shows all of them (default: `0`)
- `narrow {Number}` boxes narrower than this width in pixels start in the day view; `0` turns it off (default: `560`)
- `firstday {Number}` the first day of the week, `0` is Sunday and `1` Monday; empty is the one of the locale (default: `''`)
- `locale {String}` a language for the names, dates and times, example: `es-ES`; empty is the language of the page (default: `''`)
- `hour12 {Boolean}` `true` for the 12-hour clock, `false` for 24 hours; empty is the clock of the locale (default: `''`)
- `readonly {Boolean}` no event can be created, moved or resized; the periods and `click` still work (default: `false`)
- `disabled {Boolean}` disables the calendar: no interaction at all (default: `false`)
- `date {String}` a path where the component keeps a `Date` of the period on screen; setting it from the code shows its period (default: `''`)
- `txtprev {String}` the accessible name of the previous button (default: `Previous period`)
- `txtnext {String}` the accessible name of the next button (default: `Next period`)
- `txttoday {String}` the text of the today button (default: `Today`)
- `txtweek {String}` the name of the week view (default: `Week`)
- `txtworkweek {String}` the name of the work week view (default: `Work week`)
- `txtday {String}` the name of the day view (default: `Day`)
- `txtallday {String}` the name of the all-day row (default: `All day`)

__Callbacks__:

- `create {String}` link to a global `function(start, end, allday, component)`, executed when the user selects empty hours (a drag, a click on a slot or `Enter` on the keyboard slot) or days in the all-day row; `start` and `end` are `Date` objects, `end` is exclusive (for all-day it is the midnight after the last day). Without it nothing can be created.
- `change {String}` link to a global `function(event, component)`, executed after the user moved or resized an event; `event` is the new copy in the model
- `click {String}` link to a global `function(event, component)`, executed when the user clicks an event or presses `Enter` on it; `event` is the item of the model
- `navigate {String}` link to a global `function(from, to, component)`, executed on load and when the period or the view changes; `from` is the first day at 00:00 and `to` the midnight after the last day (exclusive), so the app can load the events of the period

__Good to know__:

- The configuration can be changed in runtime: `SETTER('scheduler/reconfigure', 'view:day;start:6')`.
- The component supports dark mode (`.ui-dark`), `prefers-reduced-motion` and forced colours.

__Runtime__: jComponent v20, no dependencies.
