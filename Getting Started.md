# Getting Started

You can reach a first success with **no account at all** (the Tasks bot). Connections come after.

## 1. Download & launch
Get the signed app from [Releases](https://github.com/AiGigsme/mcprs/releases/latest), or build from source (`cargo build --release`, Rust required). Launching `mcprs` with no arguments opens the app.

## 2. Create your bot package
On first launch the **Setup wizard** opens by itself. Step 1: pick a short bot id (e.g. `demo`). Give it a display name, icon and color — that color follows the bot everywhere. Write its **daily focus** ("what this bot does today") and rotating **topics**; LLM routine steps read both automatically. Save with 💾 Save package.

## 3. Model
- **Local (default):** install [Ollama](https://ollama.com), run `ollama serve`, then in Settings (or wizard Step 2) use **Load Ollama models** and **⬇ Pull model** right in the app. `qwen3:8b` is a good tool-capable default; never pick an *embedding* model for chat.
- **Hosted:** Settings → Hosted/BYOK — base URL + model + the *name* of the env var holding your API key. The key itself is never stored.

## 4. First task (no connection needed)
Go to **✅ Tasks**: title it ("Email Ana about the launch"), pick a kind (email/report/info/doc/slides/sheet), write instructions, press **🤖 Draft it**. Optionally tick *research the web* first. The result appears formatted — use **⬆ Share / send…** to copy it, save it as `.md/.html/.docx/.pptx/.xlsx`, print it, or email it through your own mail app. No platform OAuth involved.

## 5. Connect a service (optional)
**🔌 Connections → Popular presets** are one click. Green = official browser sign-in (press **Sign in** on its card). Then press **Test** to cache its tools. Details and honesty notes: [Presets and Sign-In](Presets-and-Sign-In).

## 6. Routines + always-on
**🔁 Routines**: build steps (tool calls and/or LLM drafts with `{{bot.topic}}` / `{{bot.daily_focus}}` templates), set a schedule, **🔍 Dry-run** to verify the wiring, then **✓ Approve**. Only approved routines run unattended. **🗓 Always-on** installs a macOS LaunchAgent daemon; while the Mac sleeps nothing runs (missed slots follow each routine's misfire policy after wake).

Keyboard: `Cmd/Ctrl+1…9` jumps between sections, `Cmd+,` opens Settings. Full list under **❓ Help** in the app.
