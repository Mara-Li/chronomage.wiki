# Chronomate User Guide

Welcome to **Chronomate**, your Discord bot for automating recurring scheduled events! This guide will help you understand how to use Chronomate to create and manage repeating events with dynamic content.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Core Concepts](#core-concepts)
3. [Commands Overview](#commands-overview)
4. [Creating Your First Schedule](#creating-your-first-schedule)
5. [Using Templates and Placeholders](#using-templates-and-placeholders)
6. [Managing Your Schedules](#managing-your-schedules)
7. [Configuration](#configuration)
8. [Frequently Asked Questions](#frequently-asked-questions)
9. [Support](#support)

---

## Getting Started

### What is Chronomate?

Chronomate is a Discord bot that automatically creates and manages recurring scheduled events for your server. Instead of manually creating the same event over and over, Chronomate lets you define a pattern once and automatically generates future events for you.

### Key Features

- **Recurring Event Automation**: Set up a schedule once, and Chronomate creates events automatically
- **Dynamic Content**: Use placeholders to show dates, counters, or weather in event titles and descriptions
- **Smart Buffer**: The bot always keeps a configured number of upcoming events ready
- **Multiple Languages**: Available in English and French
- **Flexible Scheduling**: Support for daily, weekly, or custom intervals
- **Easy Setup**: Guided wizard walks you through event creation

### Required Permissions

To use Chronomate, you need:
- **Manage Events** permission in your Discord server
- If creating events in Voice or Stage channels, appropriate channel permissions

---

## Core Concepts

### Schedules

A **schedule** is a repeating pattern for events. When you create a schedule, you define:
- **How often** events repeat (e.g., every 2 days, every week)
- **When** they start each day (e.g., 9:00 PM)
- **How long** they last (e.g., 2 hours)
- **What they're called** (labels and descriptions)
- **Where they happen** (a channel or external location)

### Cycles

Each schedule has a **cycle** of different event labels. For example, if you run a weekly book club with 3 different themes, you'd create a schedule with a cycle of 3 labels. The bot rotates through these labels automatically.

### Buffer

The **buffer** is how many future events Chronomate keeps created at all times. If your buffer is set to 3, the bot ensures there are always at least 3 upcoming events scheduled. As events pass, new ones are automatically created.

### Templates and Placeholders

**Templates** let you insert dynamic content into your event names and descriptions using **placeholders**:
- `{{date}}` - Shows the current date value
- `{{count}}` - Shows a counter that increments
- `{{weather:emoji}}` - Shows a weather emoji (☀️, 🌧️, etc.)
- `{{weather:short}}` - Shows short weather description
- `{{weather:long}}` - Shows detailed weather description

---

## Commands Overview

Chronomate uses Discord's slash commands. Here's what's available:

### `/schedule`
Create and manage recurring event schedules
- `create` - Set up a new recurring schedule
- `list` - View all active schedules
- `pause` - Temporarily stop a schedule
- `cancel` - Delete a schedule and its future events

### `/settings`
Configure bot behavior for your server
- Set language (English or French)
- Set default timezone
- Configure how many future events to maintain

### `/variables`
Configure templates for placeholders
- `date` - Set up date formatting and advancement
- `count` - Set up counter behavior
- `weather` - Set up weather location and display

### `/weather`
Get current weather information for a city

---

## Creating Your First Schedule

Let's walk through creating a recurring event schedule.

### Step 1: Decide Your Schedule Details

Before running the command, plan:
- How many different event labels do you need?
- How often should events repeat?
- What time should they start?
- How long should each event last?
- Where will they take place?

### Step 2: Run the Create Command

Use `/schedule create` with these options:

**Required Options:**
- `count` - Number of different labels in your cycle (e.g., 3)
- `bloc` - Interval between events (e.g., "2d" for 2 days, "1w" for 1 week)
- `start_time` - Daily start time in HH:MM format (e.g., "21:00")
- `len` - Event duration (e.g., "2h" for 2 hours)

**Location (choose one):**
- `location_elsewhere` - For external events (provide description text)
- `location_channel` - For events in a Voice or Stage channel

**Optional:**
- `start_date` - First event date (defaults to today)
- `timezone` - IANA timezone (e.g., "Europe/Paris", "America/New_York")

**Example:**
```
/schedule create count:3 bloc:2d start_time:21:00 len:2h timezone:Europe/Paris location_elsewhere:Online
```

### Step 3: Complete the Wizard

After submitting the command, the bot opens a wizard that asks for each event label:

1. Click the "Next" button
2. A modal appears asking for:
   - **Label** (required) - The event title
   - **Description** (optional) - Event details
   - **Banner Image** (optional) - URL to an image
3. Fill in the information and submit
4. Repeat for each label in your cycle

**Tips:**
- You can use placeholders like `{{date}}` or `{{count}}` in labels and descriptions
- Banner images must be valid image URLs (JPEG, PNG, GIF)
- You can skip the wizard steps using the "Skip" button if needed

### Step 4: Verify Creation

Once complete, the bot:
- Saves your schedule
- Creates the initial buffer of upcoming events
- Sends a confirmation message

Use `/schedule list` to see your new schedule and upcoming events.

---

## Using Templates and Placeholders

Placeholders make your events dynamic. Here's how to set them up and use them.

### Date Template

The date template shows a formatted date that advances based on your schedule.

**Configure with `/variables date`:**
```
/variables date format:yyyy-LL-dd timezone:Europe/Paris step:1d
```

**Options:**
- `format` - Date format (see [Luxon tokens](https://moment.github.io/luxon/#/formatting))
  - Common formats: `f` (short), `FF` (full), `yyyy-LL-dd HH:mm`
- `timezone` - IANA timezone
- `step` - How much to advance (e.g., "1d" for 1 day, "2h30m" for 2.5 hours)
- `cron` - When to advance (cron expression)
- `start_time` - Initial date value
- `compute_at_start` - If true, computes when event starts (not when created)

**Example in event title:**
```
Weekly Meeting - {{date}}
```
Results in: "Weekly Meeting - 2025-10-25"

### Count Template

The count template shows a number that increments with each event.

**Configure with `/variables count`:**
```
/variables count start:1 step:1 decimal:0 cron:0 0 * * *
```

**Options:**
- `start` - Starting number
- `step` - How much to increment (can be negative)
- `decimal` - Decimal places (e.g., 2 for "1.00")
- `cron` - When to increment
- `compute_at_start` - If true, computes when event starts

**Example in event title:**
```
Episode {{count}}: The Adventure Continues
```
Results in: "Episode 1: The Adventure Continues", then "Episode 2: ...", etc.

### Weather Template

The weather template shows current weather for a configured city.

**Configure with `/variables weather`:**
```
/variables weather location:London compute_at_start:true
```

**Options:**
- `location` - City name
- `compute_at_start` - If true, fetches weather when event starts (recommended)

**Placeholders:**
- `{{weather:emoji}}` - Just the emoji (☀️)
- `{{weather:short}}` - Brief description (Sunny, 25°C)
- `{{weather:long}}` - Detailed description

**Example in event description:**
```
Today's weather: {{weather:long}}
Don't forget your umbrella if needed!
```

### Viewing Current Settings

To see your current template configuration, run the variable command without options:
```
/variables date
/variables count
/variables weather
```

### Compute at Start

The `compute_at_start` option is important for placeholders:
- **False** (default): The placeholder is replaced when the event is created
- **True**: The placeholder stays as `{{...}}` until the event actually starts

Use `compute_at_start:true` for:
- Weather (so it's accurate on event day)
- Dates that should reflect the event time, not creation time

This also allows manual events (not created via `/schedule`) to use templates!

---

## Managing Your Schedules

### Viewing Schedules

Use `/schedule list` to see:
- All active schedules with their IDs
- Basic information about each schedule
- Upcoming events for each schedule

### Pausing a Schedule

Temporarily stop a schedule without deleting it:
```
/schedule pause id:your-schedule-id
```

The bot stops creating new events, but existing events remain. Unpause functionality may be added in future versions.

### Canceling a Schedule

Permanently delete a schedule and all its future events:
```
/schedule cancel id:your-schedule-id
```

To delete ALL schedules:
```
/schedule cancel id:all
```

**Warning:** This action cannot be undone. Past events (that already happened) remain in Discord's history.

### Editing a Schedule

Currently, editing schedules is not directly supported. To modify a schedule:
1. Note your current schedule settings
2. Cancel the old schedule
3. Create a new schedule with updated settings

---

## Configuration

### Server Language

Change the bot's language for your server:
```
/settings language:English
```
or
```
/settings language:Français
```

This affects:
- Bot messages and responses
- Command descriptions (where supported by Discord)

### Default Timezone

Set your server's default timezone:
```
/settings timezone:Europe/Paris
```

This timezone is used when you don't specify one in schedule creation or templates. Use IANA timezone names (e.g., "America/New_York", "Asia/Tokyo").

### Future Events Buffer

Control how many upcoming events the bot maintains:
```
/settings future_min_blocks:5
```

The bot ensures at least this many events are always scheduled. As time passes and events occur, new ones are automatically created to maintain this buffer.

**Recommendations:**
- Small servers or weekly events: 2-3
- Active servers or daily events: 5-10
- High-frequency events: 10+

---

## Frequently Asked Questions

### Can I create events for past dates?

No, Chronomate only creates future events. If your `start_date` is in the past, the bot starts from the next available occurrence.

### What happens if I delete an event manually?

If you manually delete an event created by Chronomate through Discord, the bot will recreate it to maintain the buffer. To permanently remove events, cancel the schedule using `/schedule cancel`.

### Can I use multiple schedules?

Yes! Create as many schedules as you need. Each schedule operates independently with its own cycle, timing, and templates.

### Do templates work in manually created events?

Yes, if you enable `compute_at_start:true` on your templates. You can create events manually and use `{{date}}`, `{{count}}`, or `{{weather:...}}` placeholders, and they'll be updated when the event starts.

### How accurate is the weather information?

Weather data is fetched from a weather service when the placeholder is evaluated. For most accurate weather, use `compute_at_start:true` so weather is fetched on the event day, not when the event is created.

### Can I change an event label after creation?

Yes, you can edit events directly in Discord. However, changes won't affect future events in the cycle. To change the pattern, you need to cancel and recreate the schedule.

### What time zones are supported?

Any IANA timezone name is supported (e.g., "America/New_York", "Europe/London", "Asia/Tokyo"). See the [full list of IANA timezones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

### How do I format durations?

Durations support natural language:
- English: "2h", "2 hours", "1d", "1 day", "30m", "30 minutes"
- French: "2h", "2 heures", "1j", "1 jour"
- Combined: "2h30m", "1d12h"

### What's the maximum number of labels in a cycle?

There's no hard limit, but keep it reasonable. Very large cycles (50+) may slow down the wizard process.

---

## Support

### Getting Help

If you encounter issues or have questions:
1. Check this user guide
2. Review the [Commands Reference](Commands.md)
3. Check the [Templates Documentation](Templates.md)
4. Contact the bot administrator for your server
5. Report issues to the bot developer

### Common Issues

**Bot doesn't respond:**
- Verify the bot is online
- Check that you have the required permissions
- Ensure the bot has "Manage Events" permission

**Events aren't created:**
- Check `/schedule list` to verify your schedule is active
- Ensure the buffer setting is appropriate
- Check that the start date isn't too far in the future

**Placeholders don't work:**
- Verify you've configured the relevant template (use `/variables <type>`)
- Check for typos in placeholder syntax
- Ensure `compute_at_start` is set appropriately

**Time zone issues:**
- Double-check your timezone spelling (use IANA names)
- Set both server default and schedule-specific timezones
- Remember that Discord displays times in each user's local timezone

---

## Best Practices

### For Regular Events

1. **Test first**: Create a schedule with a short interval to test before setting up your real pattern
2. **Use descriptive labels**: Make event names clear and informative
3. **Set appropriate buffer**: Balance between having events ready and not creating too far ahead
4. **Use timezones**: Always specify timezones to avoid confusion

### For Dynamic Content

1. **Weather placeholders**: Always use `compute_at_start:true` for accuracy
2. **Date formatting**: Choose formats appropriate for your audience
3. **Counter placement**: Put `{{count}}` at the start of titles for easy identification
4. **Test placeholders**: Create a test schedule to verify placeholder rendering

### For Server Management

1. **Document schedules**: Keep notes on what each schedule is for
2. **Regular maintenance**: Periodically review and clean up unused schedules
3. **Coordinate changes**: Inform server members before making major schedule changes
4. **Backup settings**: Note your template configurations in case you need to recreate them

---

## Version Information

This guide is for **Chronomate v1.0.0**.

Features and commands may change in future versions. Check for updates regularly.

---

**Thank you for using Chronomate!** We hope this bot makes managing your recurring events easier and more dynamic. If you have feedback or feature requests, please share them with the bot developer.
