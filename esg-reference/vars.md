# Local Variables (vars)

Every `GameObject` carries its own `vars` store — a per-instance key/value map, separate from the global variables store (see [prefixes.md](prefixes.md) for `$`). Local variables attach state (health, counters, flags, state-machine data) directly to one object so its own anims can read and update it without colliding with other objects using the same key name. A global variable's value can also be a JSON string navigable with `&` — see [JSON Data (&)](./json.md); note that `&` only reads from the global store, not from local `vars`.

## Storage

- Defined as `vars: Record<string, string> | undefined` on `GameObject` (`src/objects/GameObject.ts`). Lazily created on first write.
- Values are always stored as strings; numeric reads parse on demand.
- Cleared automatically when the object is destroyed (`destroy()` sets `vars = undefined`).

### API (for anim/class authors)

```ts
setVar(key: string, value: string): void
getVar(key: string, def: string = ""): string
getVarInt(key: string, def: number = 0): number
```

## Setting Local Variables

### `local=` Creation-Time Property

Set one or more local variables inline when creating an object, as a space-separated `key=value` string.

**Syntax:** `local='key1=value1 key2=value2'`

**Examples:**

```script
// single var
Text(id=dragObj1 draggable local="owner=list")

// multiple vars at once
Oval(id=testobj local='status=normal s.normal=normal' w=50 h=70)
```

> **Note:** This form parses the string directly into `vars` — it does **not** run values through prefix resolution (`$`, `~`, `%`, etc.). `local='hp=$startHp'` stores the literal text `$startHp`, not the resolved global value. Use `local()` (below) if you need resolved values.

### `local()` Anim Command

`local()` is a variant of `set()` that always writes to the object instead of to global variables. Unlike the `local=` property string, values passed to `local()` go through the normal value-resolution pipeline, so `$`, `~`, `%`, `<<...>>`, etc. all work.

**Examples:**

```script
_(local(test.local='xyz789'))

// resolved value stored locally
_(local(startHp=$baseHp))
```

### `set(local.objectId.property=value)`

Sets a local variable on a specific object **by id**, from anywhere in the script — no need to be inside that object's own definition. Handled as a reserved global-variable key: the `local.` prefix is stripped, the remainder is split into `objectId.property`, and the value is routed to that object's `setVar`.

**Syntax:** `set(local.objectId.propertyName=value)`

**Example:**

```script
Text("normal" id=normal
  set(in=click.normal local.testobj.status=normal reset)
)
```

## Reading Local Variables

### `%` Prefix

Any property value can reference the **current object's own** local vars with `%variableName`. Resolved by `PropertyTransformerRegistry.convertValue`.

**Syntax:** `%variableName`

**Examples:**

```script
Text(text=%owner x=100)
Circle(radius=%size)
```

### `%self%` Special Reference

`%self%` is a reserved value (not a stored var) that resolves to the object's own `id`. Commonly used to make a Text object display its own identifier.

```script
Text(id=Hello x=-200 y=-150 text=%self% size=4vw)
```

> When a `%` value is resolved outside the context of a live game object (e.g. while an anim is still being constructed, before it's attached), it falls back to a snapshot of the parent object's `vars` taken during script processing, rather than reading the object directly.

## The `local` Flag on Data / Logic Anims

Several control-flow and data-manipulation anims accept a `local` boolean flag that switches their variable lookups from the global store to the **current display object's** `vars`. Without `local`, the same anims read/write `globalVariables` instead.

| Anim | commandId | What `local` changes |
|---|---|---|
| `set()` | `set` | every `key=value` is written to the object's vars (`set(flag=1 local)`) |
| `add()` | `add` | the `key` being incremented/appended lives in the object's vars |
| `compare()` | `compare` | `key`/`key2` are read via `getVar`/`getVarInt` on the target object |
| `if()` | `if` | the tested key is read from the object's vars |
| `switch()` | `switch` | the switched key is read from the object's vars |
| `range()` | `range` | the value tested against the range is read from the object's vars |
| `filter()` | `filter` | both `keyIn` and `keyOut` are read/written on the object's vars |

**Examples (from a slot-machine state machine):**

```script
State(id=idleA
  filter(local keyIn=spins keyOut=count)
  update(in=start.spin state=spinA)
)
State(id=spinA
  update(y=-280)
  lerp(y=0 dur=$spin.dur b)
  add(local key=count v=-1)
  compare(num local key1=count "<=" key2=zero true=idleA false=spinB)
)
```

```script
// patrol AI driven entirely by local vars
Oval(id=testobj local='status=normal s.normal=normal' w=50 h=70
  compare(key=status key2=s.normal true=home false=alert repeat local)
)
```

### Local vars in States and prototype copies

- **A State's anims use its owner's vars.** `set(... local)` in one State and `compare(... local)` in another read and write the same store: the object that holds the States. A State machine can keep its own data on its object.
- **Each copy made from a prototype has its own vars.** Two copies of one proto, each with a State machine that uses `local`, keep separate values even when the keys are the same.

Checked 2026-10-10 with a headless probe: two copies `a` and `b` of one proto. `set(flag=… local)` inside a State wrote to `EmptyObject id=a` and `id=b` separately (EAS-65).

Watch out: a value that is read when an anim **fires** (a `set` value, `fetch`, a `prompt` template) can't use `<<p_id>>` to name its copy. By then `p_id` holds the latest copy's id. Use `<<%self>>` or `<<%key>>` instead (next section). See [proto-variables.md](./proto-variables.md#make-time-and-run-time).

### Local vars in templates

Inside `<<...>>`, a `%` reads the local vars of the object running the anim. For an anim inside a State, that is the State's owner.

- `<<%key>>` is the owner's local var `key`.
- `<<%self>>` is the owner's id.
- Plain `<<key>>` still reads the global var.

It works wherever `<<...>>` is resolved when the anim fires: `set`/`local` values, `prompt p=` and `fallback=`, `validate error=`, `filter` (`variables`, `embed`, `cookie`, `session`), `compare key1=`/`key2=`, `log text=`/`warn=`/`error=`, and `make proto=`/`scripts=`.

```script
Def(
  _(id=walker
    State(id=mark
      set(flag=<<%self>> local)                          // a stores a, b stores b
      prompt(p='Where is <<%self>> going? <<%goal>>' fallback='<<%self>> stays put')
    )
  )
)
$walker(id=a pv='[id=a]')
$walker(id=b pv='[id=b]')
```

Checked 2026-10-10 with a headless probe (EAS-66): copies `a` and `b`, with `b` started 50ms after `a`. `set(flag=<<%self>> local)` stored `a` and `b`, and `compare(key1=flag key2=<<p_id>> lit local)` was true in both. With `<<p_id>>` in the `set`, both stored `b`.

Checked 2026-10-10 with a headless probe (EAS-71): in copies `pink` and `blue`, `make(in=<<p_id>>.trip.go proto='trip[id=<<p_id>> dest=<<%trip.dest>>]' reset)` gave each trip its own copy's current `trip.dest` (`park` and `work`). Plain `<<p_id>>` in a `make` string is filled in when the copy is made, `<<%key>>` each time it makes.

Checked 2026-10-10 with a headless probe (EAS-73): in copies `a` and `b`, `set(r=<<%self>> local)` then `compare(key1=r key2=<<%self>> lit local then=hit else=miss)` took `then` in both, and `log(text='I am <<%self>>')` logged `I am a` and `I am b`.

An unknown or empty local var leaves the `<<%key>>` text in place and logs a warning, the same as an unknown global. Values read when the object is made (object `id=`, `assert` expected values, `mesh message=`) have no running object yet, so `<<%key>>` isn't resolved there. Use `<<p_key>>` for those.

### `math()` / MathParser — Global Only

`math()` (`MathAnim`) evaluates arithmetic expressions via `MathParser`, but `MathParser` only reads and writes `globalVariables` — it has no `%`/local-variable support. For per-object arithmetic, use `add(local ...)` instead.

## Global vs. Local Variables

| | Global (`$`) | Local (`%`) |
|---|---|---|
| Scope | Shared across the whole script/canvas | Single object instance |
| Store | `globalVariables` dictionary | object's `vars` |
| Set via | `set(key=value)` | `local(key=value)`, `local='key=value'` at creation, `set(local.id.key=value)` |
| Read via | `$key`, `<<key>>` | `%key`, `<<%key>>` |
| Lifetime | Persists for the life of the app/scene | Destroyed with the object |
| Special values | none | `%self%` / `<<%self>>` → object's own id |
| Extra features | variable events (`!key=event`), variable prototypes (`+key=proto`), event-to-prototype bindings (`\|event=proto`) | none |

### Empty Values

An empty quoted value, `''` or `""`, is an empty string everywhere: `set(x='')` clears `x` to `""`, and `assert(text='')` checks for empty text. (Before EAS-51 the param parser turned an empty value into the number `0`, so scripts used a `Define(blank='')` constant and `set(x=$blank)` instead. That still works.) A numeric property given `''`, such as `x=''`, still resolves to `0`.

### Variable/Event/Prototype Bindings and Whitelisting

`!key=event`, `+key=proto`, and `|event=proto` (see [Prefixes](./prefixes.md#-variable-event) for syntax) can optionally be restricted with `canvas.vars`, `canvas.events`, and `canvas.protos` — each a comma-separated whitelist of the names allowed on that side of a binding. Declaring one of these (via `set(canvas.vars='a,b')` etc.) makes any binding referencing an undeclared name a no-op with a console warning, guarding against typos in event/proto ids; leaving it undeclared (the default) applies no restriction. Whitelists accumulate across a load chain rather than being replaced by a later declaration.
