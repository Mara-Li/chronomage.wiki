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

