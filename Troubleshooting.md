# Troubleshooting

**"Ollama not responding" / model errors**
Start Ollama (`ollama serve`), then Settings → Load Ollama models. No models? Use **⬇ Pull model** in Settings (e.g. `qwen3:8b`). If the configured model isn't installed, MCPrs falls back to an installed chat model and warns you in Settings. Note: `settings.json` wins over `OLLAMA_HOST`/`GROK_ASK_MODEL` env vars — check Settings before blaming your shell.

**A routine is enabled and scheduled but never runs**
Almost always approval: if its badge says **⚠ needs review**, the daemon skips it. Open 🔁 Routines → Dry-run → ✓ Approve. Any later edit flips it back to needs-review by design.

**Token stored: "file fallback"**
The macOS Keychain was unavailable when the token was saved, so it sits in a `0600` file instead. It is never printed. Re-running Sign in re-offers Keychain storage. Safe diagnostics anytime: `mcprs doctor <bot> <connection>`.

**Token-env connections fail in the daemon but work in the app**
Expected: the LaunchAgent daemon runs with a minimal environment (no your shell's exports). Browser sign-in (OAuth) connections don't have this problem — prefer them for anything unattended.

**Daemon / logs / state**
State folder: `~/.grok-connect-bot` (Settings → 📂 Open). Daemon log: `~/.grok-connect-bot/daemon-<bot>.log`. While the Mac is asleep nothing runs; missed slots follow each routine's misfire policy after wake.

**Ask says a service "gave no tools"**
Sign in (or re-sign-in) on that connection's card, press Test, then retry. MCPrs refuses to invent results when a named service has no tools.

**Still stuck?** Open an issue with the bug template — include `mcprs --check` and `mcprs doctor <bot>` output. Never paste tokens.
