# Debugging (UI)

Human-facing browser controls for ESG debug sessions. For script/config/console tools usable by agents (Claude Code, etc.), see [debugging.md](./debugging.md).

## Debug panel

Open with the **🐛** button, or **Mod+T** / **Mod+?** (Ctrl on Mac, Alt on Windows/Linux). Close with **Escape** or click the backdrop.

| Control | Purpose |
|---------|---------|
| **Canvas Report** | Dumps all canvas objects + anim lists to the console (same as `report()` / `canvas.report`) |
| **Select Script File** | Pick a local script file via the file picker |
| **Font** | Script textarea font size |
| **Visual Editor** | Toggle visual script editor |
| **Copy Script URL** | Clipboard URL for the current script (`?script=…`) |
| **Canvas Only** | Reload with control panel hidden (`canvasOnly=true`) |

## Control panel shortcuts

Modifier = **Ctrl** on Mac, **Alt** elsewhere:

| Shortcut | Action |
|----------|--------|
| Mod+A / = | Add shapes (run textarea script) |
| Mod+R / 7 | Clear & add (reset then run) |
| Mod+C | Clear canvas |
| Mod+D | Download |
| Mod+P | Send LLM prompt |
| Mod+T / ? | Toggle debug panel |
| Escape | Close debug panel |

## Other UI actions

| Action | Behavior |
|--------|----------|
| **Home** | Load `initial.txt` (Ctrl+click → `_search.txt`). Shift+click skips confirm |
| **Download** | Normal download; Shift+click saves the textarea as the current script file |
| **Add / Clear & Add / Clear / Prompt** | Run or clear scripts from the textarea (see shortcuts above) |

## Typical human session

1. Enable `debug` / `trace` in `_config.txt` if you want console tracing ([details](./debugging.md)).
2. Reload, open the browser console.
3. Use **🐛** for Canvas Report, file pick, or canvas-only mode as needed.
4. Turn config flags off when finished.
