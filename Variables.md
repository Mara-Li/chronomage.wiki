# /variables

Manage placeholder templates used in event names and descriptions.

Subcommands: date
- `format` (optional): e.g., `f`, `FF`, `yyyy-LL-dd HH:mm`
- `timezone` (optional): IANA zone, e.g., `Europe/Paris`
- `cron` (optional): when to advance current value
- `start_time` (optional): first value text, matching your format
- `step` (optional): localized duration (e.g., `1d`, `2h30m`)
- `compute_at_start` (optional): compute on activation if true

Subcommands: count
- `start` (optional): initial number
- `step` (optional): delta per cron tick (positive or negative)
- `decimal` (optional): digits after the decimal point
- `cron` (optional): cron driving increments
- `compute_at_start` (optional)

Subcommands: weather
- `location` (optional): default city name
- `compute_at_start` (optional)

Usage
- Run `/variables date` (or `count`, `weather`) with zero options to display current settings.
- Pass one or more options to update the template. On success, the bot responds with a confirmation.

