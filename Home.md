# Narrakit — Overview

Narrakit is a Discord bot that automates recurring Scheduled Events and lets you inject dynamic placeholders (date, count, weather) into event names and descriptions.

- Built with Discord.js v14, TypeScript, Enmap (SQLite), Cron, i18next
- Multi-language: English and French
- Uses a “future buffer” to always keep N upcoming events created
- Short, practical commands; guided modal wizard to capture labels/descriptions/banners

## Development
Quick start
- Create a .env with:
  - DISCORD_TOKEN: your bot token
  - CLIENT_ID: your application client ID
- Invite the bot with scopes: bot, applications.commands; permission: Manage Events
- Run:
  - Development: `pnpm dev`
  - Production: `pnpm build` then `pnpm start`

