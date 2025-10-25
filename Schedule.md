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
# Narrakit — Overview

Narrakit is a Discord bot that automates recurring Scheduled Events and lets you inject dynamic placeholders (date, count, weather) into event names and descriptions.

- Built with Discord.js v14, TypeScript, Enmap (SQLite), Cron, i18next
- Multi-language: English and French
- Uses a “future buffer” to always keep N upcoming events created
- Short, practical commands; guided modal wizard to capture labels/descriptions/banners

Quick start
- Create a .env with:
  - DISCORD_TOKEN: your bot token
  - CLIENT_ID: your application client ID
- Invite the bot with scopes: bot, applications.commands; permission: Manage Events
- Run:
  - Development: `pnpm dev`
  - Production: `pnpm build` then `pnpm start`

What to read next
- Templates (date, count, weather): Templates.md
- Commands:
  - /weather: Command-Weather.md
  - /settings: Command-Settings.md
  - /variables: Command-Variables.md
  - /schedule: Command-Schedule.md

