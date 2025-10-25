# Visual Guide to Chronomate

This visual guide provides step-by-step instructions with descriptions of what you'll see in Discord when using Chronomate.

## Table of Contents

1. [First-Time Setup](#first-time-setup)
2. [Creating Your First Schedule](#creating-your-first-schedule)
3. [Using the Wizard](#using-the-wizard)
4. [Viewing Your Schedules](#viewing-your-schedules)
5. [Setting Up Templates](#setting-up-templates)
6. [Managing Schedules](#managing-schedules)

---

## First-Time Setup

### Step 1: Verify Bot is Online

**What to look for:**
- Bot appears in your server's member list (right sidebar)
- Status shows as "Online" (green dot)
- If offline, contact the bot administrator

### Step 2: Check Slash Commands

**How to access:**
1. Type `/` in any channel
2. Look for Chronomate's commands in the popup menu
3. You should see commands like:
   - `/schedule`
   - `/settings`
   - `/variables`
   - `/weather`

**If commands don't appear:**
- Wait 5-10 minutes after bot joins
- Refresh Discord (Ctrl+R or Cmd+R)
- Check bot was invited with `applications.commands` scope

### Step 3: Configure Server Settings

**Command to use:**
```
/settings
```

**You'll see three options:**
1. **language** - Choose "English" or "Français"
2. **timezone** - Enter IANA timezone (e.g., "America/New_York")
3. **future_min_blocks** - Enter number (e.g., "5")

**Example:**
```
/settings language:English timezone:America/New_York future_min_blocks:5
```

**Bot response:**
- Success message confirming your settings
- Message will be in the language you selected

---

## Creating Your First Schedule

### Step 1: Start the Create Command

**Command:**
```
/schedule create
```

**You'll see these options appear:**

**Required (red asterisk):**
- `count` - Number of different event labels
- `bloc` - Time between events (e.g., "2d", "1w")
- `start_time` - Daily start time (HH:MM format)
- `len` - Event duration (e.g., "2h")

**Location (choose one):**
- `location_elsewhere` - For external events (text)
- `location_channel` - For Voice/Stage channels

**Optional:**
- `start_date` - When to start (defaults to today)
- `timezone` - Override server timezone

### Step 2: Fill in the Options

**Example for weekly game night:**
```
/schedule create
  count: 3
  bloc: 1w
  start_time: 20:00
  len: 3h
  location_elsewhere: Discord Voice
  timezone: America/New_York
```

**Tips:**
- Click on each option to fill it in
- Required fields must be completed
- You can press Tab to move between fields

### Step 3: Submit the Command

**What happens:**
1. Press Enter to submit
2. Bot processes your request
3. A wizard button message appears

---

## Using the Wizard

### Step 1: Wizard Start Message

**What you'll see:**
- Message from Chronomate
- "Schedule Creation Wizard" title
- Information about your schedule (bloc, time, duration)
- **"Next"** button at the bottom

**Action:**
- Click the "Next" button to begin

### Step 2: Label Entry Modal

**What appears:**
- A popup form (modal) with the title "Event Label 1 of 3" (or your count)
- Three fields:
  1. **Label** (required) - Event title
  2. **Description** (optional) - Event details
  3. **Banner Image** (optional) - Image URL

**Example entries:**

**Label 1:**
```
Label: 🎮 Game Night - Mario Kart Tournament
Description: Join us for an exciting Mario Kart competition! 
             Bring your best racing skills.
Banner Image: https://example.com/mario-kart-banner.png
```

**Tips:**
- Label is the event name that appears in Discord
- Description appears when users click the event
- Banner image must be a valid URL (optional)
- You can use placeholders like `{{date}}` or `{{count}}`

### Step 3: Submit Each Label

**For each label (1 through count):**
1. Fill in the modal
2. Click "Submit"
3. Next modal appears automatically
4. Repeat until all labels are entered

**Alternative:**
- Click "Skip" button to skip a label
- Skip forward/backward buttons may appear

### Step 4: Completion

**What happens:**
- After the last label is submitted
- Bot shows success message
- "Schedule created successfully!" or similar
- Bot immediately starts creating events

---

## Viewing Your Schedules

### Command: `/schedule list`

**What you'll see:**

**If you have schedules:**
- List of all your active schedules
- For each schedule:
  - Schedule ID (unique identifier)
  - Bloc interval (e.g., "Every 2 days")
  - Start time (e.g., "21:00")
  - Duration (e.g., "2 hours")
  - Location (channel or external)
  - Number of labels in cycle
  - List of upcoming events (next 3-5)

**Example display:**
```
📅 Schedule: abc123
   Interval: Every 1 week
   Time: 20:00 (America/New_York)
   Duration: 3 hours
   Location: Discord Voice
   Cycle: 3 labels
   
   Upcoming Events:
   • 2025-10-25 20:00 - 🎮 Game Night - Mario Kart Tournament
   • 2025-11-01 20:00 - 🎮 Game Night - Among Us
   • 2025-11-08 20:00 - 🎮 Game Night - Minecraft
```

**If you have no schedules:**
- "No active schedules found" or similar message
- Suggestion to create one with `/schedule create`

---

## Setting Up Templates

### Date Template

**Command:**
```
/variables date
```

**Without options:**
- Shows current date template settings
- Format, timezone, step, cron, etc.
- Shows example output

**With options (to configure):**
```
/variables date format:yyyy-LL-dd timezone:America/New_York step:1d
```

**Response:**
- Success message
- Confirmation of new settings
- Example of how `{{date}}` will appear

### Count Template

**Command:**
```
/variables count
```

**Configuration example:**
```
/variables count start:1 step:1 decimal:0
```

**Response:**
- Success message
- Current counter value
- How it will increment

### Weather Template

**Command:**
```
/variables weather
```

**Configuration example:**
```
/variables weather location:London compute_at_start:true
```

**Response:**
- Success message
- Confirmation of location
- Note about compute_at_start setting

### Testing Weather

**Command:**
```
/weather location:London
```

**Response:**
- Current weather description for the city
- Temperature and conditions
- Similar to what `{{weather:long}}` will show

**If location not found:**
- Error message: "Location not found"
- Suggestion to try different spelling

---

## Managing Schedules

### Pausing a Schedule

**Command:**
```
/schedule pause id:your-schedule-id
```

**Steps:**
1. Get schedule ID from `/schedule list`
2. Copy the ID
3. Use in pause command
4. Bot confirms schedule is paused

**What happens:**
- Schedule stops creating new events
- Existing events remain
- No new events until you delete and recreate the schedule

### Canceling a Schedule

**Command (single):**
```
/schedule cancel id:your-schedule-id
```

**Command (all):**
```
/schedule cancel id:all
```

**Warning prompt:**
- Bot asks for confirmation
- Shows what will be deleted
- Requires confirmation click

**After confirmation:**
- Schedule is permanently deleted
- Future events are removed from Discord
- Past events remain in Discord history
- Success message appears

**Cannot undo:**
- This action is permanent
- You'll need to recreate the schedule if needed

---

## Common Visual Elements

### Success Messages

**What they look like:**
- Green color (in embeds)
- ✅ Check mark icon
- "Success" or "Done" title
- Confirmation text
- Summary of what was done

### Error Messages

**What they look like:**
- Red color (in embeds)
- ❌ X mark icon
- "Error" title
- Description of the problem
- Sometimes suggestions for fixing

### Information Messages

**What they look like:**
- Blue color (in embeds)
- ℹ️ Info icon
- Informative content
- Lists or details
- No action required

### Ephemeral Messages

**What they are:**
- Only visible to you
- Have a note: "Only you can see this"
- Disappear when dismissed
- Used for errors and settings confirmations

---

## Expected Behavior

### After Creating a Schedule

**Within 1 minute:**
- Events start appearing in Discord's Events tab
- Check: Server Menu → Events
- Should see first few events created

**Over next few minutes:**
- Bot creates events until buffer is full
- May create events gradually to avoid rate limits

### When Events Occur

**As time passes:**
- Events marked as "In Progress" when they start
- Events marked as "Completed" when they end
- Bot creates new events to maintain buffer

### If Bot Goes Offline

**What happens:**
- Existing events remain in Discord
- New events won't be created
- When bot comes back online, it catches up

---

## Tips for Visual Navigation

### Finding Events

**In Discord:**
1. Click server name at top-left
2. Select "Events" from dropdown
3. View all scheduled events

**Or:**
- Look for Events icon in channel list (calendar icon)
- Click to open Events list

### Checking Event Details

**In Events list:**
1. Click on an event
2. View full description
3. See banner image
4. Check start time (in your timezone)
5. See location and duration

### Server Settings

**To check bot permissions:**
1. Server Settings → Roles
2. Find bot's role
3. Check "Manage Events" is enabled

**For channel permissions:**
1. Right-click channel
2. Edit Channel → Permissions
3. Check bot role has "Manage Events"

---

## Troubleshooting Visuals

### If You Don't See Commands

**Check:**
- Type `/` - Do you see the command menu?
- Look for Chronomate section
- Try scrolling through the list

**If missing:**
- Wait 5-10 minutes
- Restart Discord (Ctrl+R)
- Check bot is online

### If Buttons Don't Work

**Try:**
- Click again (might be Discord lag)
- Refresh Discord
- Check internet connection
- Try from different device

### If Events Don't Appear

**Check:**
1. Server Menu → Events (look in correct place)
2. Wait a few minutes (events create gradually)
3. Use `/schedule list` to verify schedule exists
4. Check bot is online
5. Verify bot has permissions

---

## Visual Checklist for Success

After following this guide, you should be able to:

- [ ] See the bot online in your server
- [ ] Access slash commands by typing `/`
- [ ] Configure server settings with `/settings`
- [ ] Create a schedule with `/schedule create`
- [ ] Complete the wizard by clicking buttons and filling modals
- [ ] View schedules with `/schedule list`
- [ ] See events appear in Discord's Events section
- [ ] Set up templates with `/variables` commands
- [ ] Use placeholders in event labels
- [ ] Manage schedules with pause/cancel commands

---

**Need more help?**

- [User Guide](USER_GUIDE.md) - Detailed written instructions
- [Quick Reference](QUICK_REFERENCE.md) - Fast command lookup
- [FAQ](FAQ.md) - Common questions answered
- [Troubleshooting](TROUBLESHOOTING.md) - Fix problems

---

**Last Updated**: October 25, 2025

This visual guide is meant to supplement the written documentation by describing what you'll see in Discord at each step.
