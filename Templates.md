# Templates (Variables)

Templates control how placeholders resolve inside event names/descriptions.

Supported placeholders
- `{{date}}`: current date value from the Date template
- `{{count}}`: current numeric value from the Count template
- `{{weather:emoji}}`, `{{weather:short}}`, `{{weather:long}}`: weather for the configured city

Compute timing
- If a template has "compute_at_start" enabled, its value is applied when the event becomes Active on Discord.
- Otherwise, the value is applied at creation time when the future buffer generates events.

Date template
- format: Luxon token, e.g., `f`, `FF`, `yyyy-LL-dd HH:mm`
- timezone: IANA zone, e.g., `Europe/Paris`
- cron: standard cron string that schedules increments of the current value
- start_time: first value (as text using your format)
- step: localized duration to add at each cron tick (e.g., `1d`, `2h30m`)
- compute_at_start: if true, compute on activation; otherwise on creation

Count template
- start: initial number
- step: delta per cron tick (may be negative)
- decimal: digits after the decimal point
- cron: cron driving the increments
- compute_at_start: compute at activation if true

Weather template
- location: default city name to query
- compute_at_start: if true, compute at activation; otherwise on creation

Notes
- Durations are parsed with locale-aware rules (e.g., `2h`, `2 hours`, `2 heures`).
- You can set these templates with the `/variables` command.

