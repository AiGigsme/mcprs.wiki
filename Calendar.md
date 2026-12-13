# Calendar

Phones and desktop calendars don't speak MCP — they speak iCalendar (.ics). MCPrs bridges the gap itself, with zero Google/Apple OAuth.

## One-time import (.ics file)
**🏠 Overview → ⬇ Export .ics calendar** (or `mcprs calendar export <bot>`) writes `mcprs-<bot>.ics`: each routine as a recurring event, recent runs as single events.

- **iOS:** tap the .ics file in Files/Mail → *Add All to Calendar*.
- **Android:** Calendar app → ⚙ → Import; or Google Calendar web → Other calendars → From URL (Google polls URL calendars slowly — hours).
- **Windows:** Outlook → File → Open & Export → Import iCalendar.

## Live subscription feed (recommended)
Settings → **Serve calendar feed** (or `mcprs calendar feed on`), save, restart the daemon (🗓 Always-on). MCPrs then serves the same .ics at a tokenized LAN URL like your Mac's address plus `/mcprs/<bot>-<token>.ics`:

- **iOS:** Settings → Mail → Accounts → Add Account → Other → *Add Subscribed Calendar*, paste the URL.
- **Windows/Mac:** Outlook/Calendar "Subscribe to calendar" with the same URL.
- **Android:** add via Google Calendar web (From URL) — subject to Google's slow refresh.

Treat the URL like a password: anyone who has it can read that bot's calendar. It only serves while the daemon runs on a machine that's awake and on your LAN.

## In-app month view
**📅 Calendar** shows the same data as a month grid — routine occurrences, run history per day, click a day for detail. And **Google Calendar MCP** exists as an advanced preset for two-way read/write if you ever want events created directly in Google (bring your own OAuth client; see [Presets and Sign-In](Presets-and-Sign-In)).
