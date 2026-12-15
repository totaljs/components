---
name: ScheduleInput
description: Editor of a repeating schedule (every N minutes or hours, every day, some days of the week, a day of the month) stored as a cron expression, with a sentence in the language of the page, a validated cron mode and the next runs
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 11:35
updated: 2026-12-15 12:01
jcomponent: v20
---

# ScheduleInput

Edits when something repeats: a backup every Monday and Wednesday at 09:00, a report every month on day 1 at 00:00, a synchronization every 6 hours. The user picks the repetition, the time and the days in simple fields and reads the result as a sentence ("Every Monday and Wednesday at 09:00"); the switch below opens the cron expression itself for anything the fields cannot say.

The model is a `String` with a standard 5-field cron expression (`minute hour day-of-month month day-of-week`), the empty value is `''`:

| Simple editor | Cron expression |
| --- | --- |
| every N minutes | `*/N * * * *` (`* * * * *` for every minute) |
| every N hours at minute M | `M */N * * *` (`M * * * *` for every hour) |
| every day at H:M | `M H * * *` |
| every Monday and Wednesday at H:M | `M H * * 1,3` (`0` is Sunday) |
| every month on day D at H:M | `M H D * *` |

- Any cron expression of these shapes opens in the simple editor, also with names (`mon,wed`), ranges (`1-5`) and `7` for Sunday; the simple editor writes numbers, the cron field writes the expression as it is typed (spaces normalized). Any other valid expression (`30 8-18/2 * * 1-5`) opens in the cron mode, where the switch stays on until the expression has a simple shape again.
- The cron mode accepts numbers, `*`, ranges `a-b`, lists `a,b`, steps `*/n` and `a-b/n`, and the names `jan`–`dec` and `sun`–`sat`. It is checked while typing; a valid expression is written on `Enter` or when the field loses the focus, an invalid one is never written.
- As in cron, "every N hours" restarts at midnight (`*/5` runs at 0, 5, 10, 15 and 20 h), and when both the day of the month and the day of the week are restricted, either of them is enough.
- The names of the days, the units ("5 minutes", "hour") and the times come from `Intl` in the language of the page; the week starts on the first day of the locale or on `firstday`. The texts around them are templates of the configuration, so the sentence can follow any language.
- With `next` the component lists the next runs in local time.
- The label is the content of the tag (it can contain markup and `@(...)` translations); it is the legend of the group of fields.
- Keyboard: every field is a native control (select, number, time, checkboxes for the days, a switch); at least one day stays selected.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `textevery {String}` the template of the sentence, `{0}` is the unit or the list of days (default: `Every {0}`)
- `textat {String}` the time in the sentence, `{0}` is the time (default: `at {0}`)
- `textminute {String}` the minute of "every N hours", `{0}` is the minute (default: `at minute {0}`)
- `textday {String}` the day of "every month", `{0}` is the day (default: `on day {0}`)
- `repeat {String}` the label of the repetition (default: `Repeat`)
- `interval {String}` the label of the count of minutes or hours (default: `Interval`)
- `minute {String}` the label of the minute of "every N hours" (default: `Minute`)
- `time {String}` the label of the time (default: `Time`)
- `day {String}` the label of the day of the month (default: `Day of the month`)
- `days {String}` the label of the days of the week (default: `Days of the week`)
- `advanced {String}` the text of the switch and the name of the cron field (default: `Cron expression`)
- `message {String}` the message of an invalid cron expression (default: `Invalid cron expression`)
- `upcoming {String}` the title of the list of the next runs (default: `Next runs`)
- `next {Number}` the count of next runs shown under the editor, `0` hides them (default: `0`)
- `firstday {Number}` the first day of the week, `0` is Sunday and `1` Monday; empty is the one of the locale (default: `''`)
- `locale {String}` a language for the names and times, example: `es-ES`; empty is the language of the page (default: `''`)
- `required {Boolean}` the model must be a valid cron expression, not empty (default: `false`)
- `disabled {Boolean}` disables the editor (default: `false`)

__Callbacks__:

- `change {String}` link to a global `function(value, component)`, executed after a change by the user; `value` is the cron expression

__Good to know__:

- A non-empty model that is not a valid cron expression is always invalid (`COMPONENTS('path @invalid')`), also without `required`.
- An empty model shows the defaults of the simple editor (every day at 09:00) and stays empty until the user changes a field.

__Runtime__: jComponent v20, no dependencies.
