Short, practical reference for all slash commands.

- **/schedule** — create and manage recurring cycles of Scheduled Events
- **/settings** — configure global bot settings for the guild
- **/variables** — manage template variables used by placeholders
- **/weather** — get a quick weather description for a city

---

# /schedule
Create and manage recurring cycles of Discord Scheduled Events.

Requires: Manage Events permission (and channel permissions for Stage/Voice events).

## Subcommands
- **create** — define a cycle; opens a wizard to enter labels, optional descriptions, and optional banner images
- **list** — show active cycles and a few upcoming events
- **pause** — pause a cycle (stops creating new events; existing ones remain)
- **cancel** — delete a cycle and purge its future events (also deletes linked events on Discord when possible)


## create — options
- `count` (**required**): number of different labels/descriptions you will provide
- `bloc` (**required**): interval between starts (e.g., 2d, 48h)
- `start_time` (**required**): daily time HH:MM at which each event starts
- `len` (**required**): event length (e.g., 2h)
- `location_elsewhere` (*optional*): plain text location (External events)
- `location_channel` (*optional*): a Stage/Voice channel
- `start_date` (*optional*): first day for the cycle (defaults to today in zone)
- `timezone` (*optional*): IANA name (e.g., Europe/Paris)

> [!NOTE]
> - Provide either location_elsewhere or location_channel — not both.
> - Timezone defaults to the date template’s zone or guild settings if omitted.
> - Durations support localized input (e.g., 2h, 2 hours, 2 heures).

## Wizard flow
For each label (1 -> count), you’ll provide:
- **Label** (**required**)
- **Description** (*optional*)
- **Banner image** (*optional*)

After the wizard, the bot saves the cycle and starts maintaining the future buffer.

> [!IMPORTANT]
> You can use placeholders in labels and descriptions. See [Templates.md](Templates.md) for details.

> [!TIP]
> - `/schedule create count: 3 bloc: 2d start_time: 21:00 len: 2h timezone: Europe/Paris`
> - `/schedule list`
> - `/schedule pause id: my-cycle-123`
> - `/schedule cancel id: my-cycle-123`
> - `/schedule cancel id: all` (deletes all cycles)


---

# /settings
Configure global bot settings for the guild.

## Subcommands
- `language`: set bot language
	- Choices: English, Français
- `timezone`: set a default IANA time zone (e.g., Europe/Paris)
- `future_min_blocks`: how many future events the bot should always keep created.
- `autorename_channel`: Allow to automatically rename the channel if you use template

> [!NOTE]
> - These settings affect how templates render and how many future events are buffered.
> - Language affects bot messages and command localizations where available.

> [!TIP]
> - `/settings language: English`
> - `/settings timezone: Europe/Paris`
> - `/settings future_min_blocks: 3`
> - `/settings autorename_channel: true`

> [!IMPORTANT]
> In channel, if you want to use the auto-rename settings, you need to use `««weather-emoji»»`, `««weather-long»»`, `««weather-short»»`, `««date»»` and `««count»»`.
---

# /variables
Manage placeholder templates used in event names and descriptions.

## Config
### Date
- `format` (*optional*): e.g., f, FF, yyyy-LL-dd HH:mm. See [Luxon format](https://moment.github.io/luxon/#/formatting?id=table-of-tokens)
- `timezone` (*optional*): IANA zone, e.g., Europe/Paris
- `cron` (*optional*): when to advance current value
- `start_time` (*optional*): first value text, matching your format
- `step` (*optional*): localized duration (e.g., 1d, 2h30m)
- `compute_at_start` (*optional*): compute on activation if true

Then you can use the `{{date}}` placeholder in your event labels/descriptions.

### Count
- `start` (*optional*): initial number
- `step` (*optional*): delta per cron tick (positive or negative)
- `decimal` (*optional*): digits after the decimal point
- `cron` (*optional*): cron driving increments
- `compute_at_start` (*optional*): Compute when the event start when true

Then you can use the `{{count}}` placeholder in your event labels/descriptions.

### Weather
- `location` (*optional*): City where to fetch the weather
- `compute_at_start` (*optional*)
- `cron` (*optional*) : cron driving increments

The weather placeholder supports:
- `{{weather:emoji}}`: weather emoji only (`☀️`, `🌧️`, etc.)
- `{{weather:short}}`: short description (`Sunny, 25°C`)
- `{{weather:long}}`: long description (`Sunny with a high of 25°C....`)

### Compute at start
If set on `true`, the template will be updated only when the event start.
Until then, the template will remains (as `{{weather:long}}` for example) in the label or the description.

This **also** allow to create event manually (ie without using the wizard and the `/schedule create` commands) with theses template, as they will be updated accordingly when the event start.

> [!IMPORTANT]
> - Run `/variables date` (or `count`, `weather`) with no options to **display current settings**.
> - Pass one or more options to update the template. On success, the bot replies with a confirmation.

> [!TIP]
> - `/variables date format: yyyy-LL-dd HH:mm timezone: Europe/Paris step: 1d`
> - `/variables count start: 1 step: 1 decimal: 0 cron: 0 0 * * *`
> - `/variables weather location: London compute_at_start: true`

> [!NOTE]
> [See also template](https://github.com/Mara-Li/chronomate/wiki/Templates) for details on placeholders and compute timing.

### Switch
- `variables` : Choices with `date`, `count`, `weather` and `all`

Allow to pause or start a variables template.

## Channels
### Rename

> [!IMPORTANT]
> Only 5 channels can be renamed at time.

Rename automatically a channel based on a template.

- `channel` (*required*): Tag to the channel to rename
- `text` : Template to use

If text is empty, it will delete the settings for the requested channel.

### Send

> [!IMPORTANT]
> Only 5 channels can receive the message/template.

Send automatically a message when the variable update in the channel.

- `channel` (*required*) : Tag to the channel to send the message
- `text` (*optional*) : Template to use

If text is empty, it will delete the settings for the requested channel.


### Display

Allow to display the settings for the auto-rename / send message.

- `type` (*optional*) : Choose between rename/send settings.

If not set, send the two settings.

---

# /weather
Get the weather for a given city (or the default city from your template).

## Options
- `location` (string, *optional*): city name. If omitted, uses /variables weather location
- `timezone` (string, *optional*): IANA time zone used for the output

## Behavior
Replies with a short description of current weather. If the location cannot be found, the reply is ephemeral with an error.

> [!TIP]
> - `/weather location: London`
> - `/weather location: Paris timezone: Europe/Paris`