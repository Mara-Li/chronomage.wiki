# /schedule

Create and manage recurring cycles of Discord Scheduled Events.

Subcommands
- `create`: define the cycle; opens a wizard to enter labels, optional descriptions, and optional banner images
  - `count` (required): number of different labels/descriptions you will provide
  - `bloc` (required): interval between starts (e.g., `2d`, `48h`)
  - `start_time` (required): daily time HH:MM at which each event starts
  - `len` (required): event length (e.g., `2h`)
  - `location_elsewhere` (optional): plain text location (External events)
  - `location_channel` (optional): a Stage/Voice channel
  - `start_date` (optional): first day for the cycle (defaults to today in zone)
  - `timezone` (optional): IANA name (e.g., `Europe/Paris`)
  - Notes: specify either `location_elsewhere` or `location_channel`, not both.
- `list`: show active cycles and a few upcoming events
- `pause`: pause a cycle (stops creating new events; existing ones remain)
- `cancel`: delete a cycle and purge its future events (also cleans created events on Discord when possible)

Wizard flow
- For each label (1..count), you’ll provide:
  - Label (required)
  - Description (optional; placeholders supported)
  - Banner image (optional)
- After the wizard, the bot saves the cycle and begins maintaining the future buffer.

Tips
- You can use placeholders in labels and descriptions: `{{date}}`, `{{count}}`, `{{weather:emoji|short|long}}`.
- Ensure the bot has the Manage Events permission (and channel permissions for Stage/Voice events).

# /settings

Configure global bot settings for the guild.

Subcommands
- `language` (required): set bot language
  - Choices: English, Français
- `timezone` (required): set a default IANA time zone (e.g., Europe/Paris)
- `future_min_blocks` (required): how many future events the bot should always keep created

Notes
- These settings affect how templates render and how many future events are buffered.
- The language applies to bot messages and command localizations where available.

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

# /weather

Get the weather for a given city (or the default city from your template).

Options
- `location` (string, optional): city name. If omitted, uses `/variables weather` location
- `timezone` (string, optional): IANA time zone used for the output

Behavior
- Replies with a short description of current weather. If the location cannot be found, the reply is ephemeral with an error.

Examples
- `/weather location: London`
- `/weather location: Paris timezone: Europe/Paris`

