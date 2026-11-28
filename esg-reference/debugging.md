# Debugging (Script & Config)

Agent-oriented reference for diagnosing ESG scripts without the browser UI. Edit config/scripts, use debug anims and canvas globals, then ask the user to run/reload and share console output if needed.

For human-only UI controls (debug panel, keyboard shortcuts), see [debugging-ui.md](./debugging-ui.md).

## Quick start

In `public/scripts/_config.txt`:

```
debug=true   // events, file/image loads
trace=true   // anim create/complete
```

Reload so `initial.txt` reloads `_config.txt`. Console shows the gated logs. Set both back to `false` when done.

Runtime toggle (no config edit):

```
set(debug=true)
set(trace=true)
set(debug=false)
set(trace=false)
```

Setting `debug` syncs a cached flag on `EventEmitter` (O(1) emit-path check).

## Config flags

| Flag | Default | What it does |
|------|---------|--------------|
| `debug=true` | `false` | Event emit/on logs; file/image load messages via `LogAnim.log` |
| `trace=true` | `false` | Anim create/complete flow logs (not per-frame) |

### What `debug` logs

- **Events:** `[EventEmitter] emit 'name'` (optional data + listener count); `on` when listeners are added; emits with no listeners
- **Loads:** `"path loaded"`, file-watch reload notices (`LoadAnim`)
- **Images:** loading / already-loaded messages (`ImagePool`)

### What `trace` logs

- **Create:** `create <commandId> on <objectId>` when an anim is built from script
- **Complete:** `complete <commandId> on <objectId>` when an anim finishes

Trace does **not** log every frame update (lerps, physics, hover, etc.).

Related: [Prefixes](./prefixes.md) · [Util Anims — log](./util-anims.md#log)

## Script anims

### `log` — console messages

Always prints (not gated by `debug`/`trace`). Use for checkpoints.

```
log(text='started')
log(warn text='slow path' delta)
log(error text='failed')
log(clear)   // reset delta timer
```

See [log](./util-anims.md#log).

### `report` — object / scene dump

Prints object id(s) and nested anim lists (`toString`), or stores the text in a global.

```
report()                         // all objects → console
report(target=player)            // one object
report(t=self heading='me:')     // host object
report(t=score key=scoreReport)  // store in $scoreReport
```

Equivalent dump: `set(canvas.report=objectId)`. See [report](./util-anims.md#report).

### `assert` — property checks

Verifies object properties after anims; optional console report; `result=X` fires `X.success` / `X.fail`. `out=X` fires plain `X` when the assert completes, pass or fail.

```
lerp(x=200 block)
assert(x=200 report result='ok')
```

See [assert](./extra-anims.md#assert).

### `lint` — script static analysis

Validates script text stored in a global variable.

```
lint(key=userScript result=validation)
```

See [lint](./extra-anims.md#lint).

### `validate` — value / schema checks

Validates globals (JSON, required fields, schema, number, script). Useful for LLM output and data pipelines.

```
validate(key=response type=json error='Need valid JSON')
```

See [LLM Anims](./llm-anims.md) and [JSON Data (&)](./json.md).

### `compare` / `if` / `switch` — conditional probes

Branch on values, emit events, or make prototypes when a condition holds — temporary debug forks without rewriting flow.

See [Compare Anim](./compare-anim.md) · [Util Anims](./util-anims.md).

### `screenshot` — visual capture

Capture an `Empty` (or target) bounds to a data URL.

```
screenshot(format='png')
```

See [screenshot](./extra-anims.md) (extra anims).

### `load(... watch)` — live reload

Poll a script file every second and reprocess when it changes.

```
load('my-scene.txt' watch)
```

Load messages appear when `debug=true`.

## Canvas / global controls

Set via `set(...)` or property scripts (see [Prefixes](./prefixes.md)). Full behavior of each key, plus the canvas coordinate system, is in [canvas.md](./canvas.md#canvas-global-variables):

| Key | Effect |
|-----|--------|
| `canvas.report=objectId` | Report one object to console |
| `canvas.freeze=true` | Freeze canvas rendering |
| `canvas.freeze=false` | Resume rendering |
| `canvas.bg=#color` | Background color |
| `canvas.speed=multiplier` | Playback speed multiplier (1 = real-time); scales the game loop's catch-up step cap so fast-forward doesn't lose accumulated time |
| `canvas.scene=name` | Queue scene transition |
| `canvas.tracker=report` | Print usage tracker report |
| `canvas.tracker=clear` | Clear usage tracker data |
| `canvas.demo.window=name` | Enable per-script demo window |
| `canvas.vars=` / `canvas.events=` / `canvas.protos=` | Opt-in whitelists for `!`/`+`/`\|` bindings — see [vars.md](./vars.md#variableeventprototype-bindings-and-whitelisting) |

## Debug-mode event taps (host embedding)

When the host embeds `ESGCanvas`/`createEsgRuntime` with `debugMode: true` (a prop/option outside script control), engine log output and variable changes route through `globalEvents` instead of the browser console, for devtools like a "Causal History" viewer:

- **`debug.console`** — fires instead of `console.log`/`warn`/`error` for `LogAnim`, `ReportAnim`, `AssertAnim`, and `ObjectManager` output. Payload: `JSON.stringify({ level, message, timestamp })`.
- **`debug.varchange`** — fires whenever a global variable is set. Payload: `JSON.stringify({ key, value, timestamp })`.
- **`debug.load`** — fires whenever a file finishes loading (initial load or watch-triggered reload), from any load path (`load(...)` anim or `canvas.loadOrder`). Payload: the file path (plain string, not JSON).
- **`debug.script`** — fires when a file's text is about to run as a script (CSV/TSV data and `load(key=...)` values don't count). Payload: `JSON.stringify({ path, content, kind })`, where `kind` is `"boot"` (a top-level script load), `"scene"` (a scene change that clears the canvas) or `"load"` (anything run on top of the scene: `canvas.preload`, `canvas.loadOrder`, `load()`, `waypoint()`, a `+` scene). Debug Tools uses it to open a Script Editor tab per loaded script.
- **`proto.created`** — fires whenever `makeProto` creates one or more objects from a prototype, regardless of debug mode. Payload is the prototype id/script that was used.

These are ordinary events — a script can listen with `in=debug.console` etc. like any other event. The host can also subscribe to *every* emitted event via the `ESGCanvas` ref's `onAnyEvent`/`offAnyEvent` (event taps that fire even with no regular listeners registered), and inspect live bindings/subscribers via `getVariableEvents()`, `getVariableProtos()`, `getEventProtos()`, and `getEventSubscribers()`.

**Note:** Usage counting (`UsageTracker.trackUsage`) is currently **off** (`false`). `canvas.tracker=report` / `clear` still work on stored data; new anim/image usage is not recorded until tracking is enabled.

## Physics debug draw

Separate from config `debug` — a flag on the physics world anim:

```
physics(gravity=9.8 debug)
```

Draws bodies, fixtures, and joints after render. See [Physics Anims](./physics-anims.md).

## URL params

| Param | Purpose |
|-------|---------|
| `?script=id` | Load a script by id on startup |
| `?canvasOnly=true` | Hide control panel |
| `?width=` / `?height=` | Canvas size overrides — see [canvas.md: Canvas Size](./canvas.md#canvas-size) |
| `?vars=` | Initial vars string |

## Headless / automated checks

`public/scripts/_headless.txt` and the headless entry page exercise DOM, timing, and data flow with `log(...)` checkpoints.

Backend health (LLM proxy): `http://localhost:3002/health`

## Suggested workflows

### Anim not running

1. `trace=true` — confirm create/complete order and object ids  
2. `report(target=thatId)` — see anim list / state  
3. Temporary `log(text='here')` at suspects  

### Event not firing

1. `debug=true` — watch `[EventEmitter] emit '…'`  
2. Check for `(no listeners)` if nothing reacts  
3. Confirm `out=` / `in=` spellings match  

### Property wrong after anim

1. `assert(x=… y=… report)` after the anim  
2. Or `report(t=self)`  

### Layout / visual

1. `report()` or `set(canvas.report=id)`  
2. `screenshot` on a container  
3. `set(canvas.freeze=true)` while inspecting  

### Script parse / LLM output broken

1. `lint(key=…)` for ESG script text  
2. `validate(key=… type=json|schema|…)` for structured data  

## Performance

| Feature | When off | When on |
|---------|----------|---------|
| `debug` | One boolean check on emit | Console I/O per event / load |
| `trace` | One `=== "true"` at create/complete | Console I/O per anim create/complete |
| `physics(… debug)` | No extra draw | Extra post-render pass |
| `log` / `report` / `assert` | N/A (explicit in script) | Only when those anims run |

Leave `debug` and `trace` false for normal play and demos.
