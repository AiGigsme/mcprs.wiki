# Presets and Sign-In

Presets prefill everything MCPrs controls: endpoint, auth type, docs link, and env-var *names*. What "sign in" means depends on the service — the tier colors tell you before you click:

- 🟢 **Official · one-click sign-in** — hosted MCP server, browser OAuth through MCPrs: **Suno, Replit, GitHub, Notion, Figma, Meta Ads, TikTok** (TikTok may require a TikTok-for-Business app/account for posting scopes).
- 🔵 **Official · advanced** — **Google Calendar**: Google's remote MCP needs *your own* Google Cloud OAuth client (ID + secret). Until confidential-client support lands, prefer the [Calendar](Calendar) .ics export/feed, which needs no Google account at all.
- 🟠 **Community server** — runs locally via `npx`/`uvx`/`node`, credentials come from env vars named on the card:
  - **LinkedIn**: create a free LinkedIn Developer app (redirect `http://localhost:8585/callback`), export `LINKEDIN_CLIENT_ID/SECRET`, add the preset, then call its `linkedin_auth_start` tool once. Posting tool: `linkedin_post_create`.
  - **YouTube**: export `YOUTUBE_API_KEY` (YouTube Data API v3 key).
  - **X**: export the five Developer Portal credentials; needs `uv` (or `pip install x-twitter-mcp`).
  - **Spotify**: the server runs its own Spotify sign-in on first use.
  - **Instagram / Facebook Pages**: community server — clone it first, then point the preset's command at its `index.js`; per-account tokens via env vars (see the preset card notes).
- **Facebook honesty note:** Meta's *official* MCP servers are Ads, DevTools and WhatsApp Business. There is no official Facebook-Page posting MCP — anyone promising one-click Facebook posting is selling a community server.

After adding any preset: press **Test** on its card (caches ~all its tools for instant, offline planning), then **Sign in** where offered. Tokens are never printed; OAuth tokens live in your macOS Keychain (0600 file fallback if Keychain is unavailable — the card says which).
