# Prefixes

ESG Script uses various prefixes to enable different types of value resolution and object references. These prefixes are processed by the PropertyTransformerRegistry and ObjectFactory.

## Property Value Prefixes

Property values can use special prefixes to enable dynamic value resolution:

### `~` Random Notation

Generates random values at runtime.

**Syntax:**

- `~min<max` - Random number in range (e.g., `~1<10`)
- `~option1,option2,option3` - Random item from list

**Examples:**

```script
Circle(x=~-100<400 y=~-100<100 color=~red,blue,green)
Text(text=~Hello,Hi,Greetings x=~-200<200)
```

### `$` Global Variable References

References a value from the global variables store.

**Syntax:** `$variableName`

**Examples:**

```script
// Set global variables
set(playerName='Alice' targetY=200)

// Reference them in properties
Text(text=$playerName y=$targetY)
Circle(x=-100 y=$targetY)
Circle(x=100 y=$targetY)
```

### `<<` Embedded Global Variable References

Embeds global variable values within text strings. Multiple variables can be embedded in a single string.

**Syntax:** `<<variableName>>`

**Examples:**

```script
// Set global variables
Def(playerName='Alice' score=100)

// Reference them in a string
Text(text='Player: <<playerName>>, Score: <<score>>')
```

This also works in an object's `id`, which helps inside a prototype: `Rect(id=<<p_key>>Bg)` becomes `idleBg` for the copy made with `key=idle`. (Before 2026-10-06 an `id` resolved only `$name` as the whole value; see `lesson-layout-state.txt`.)

### `%` Object (Local) Variable References

References a local variable stored on a game object.

**Syntax:**

- `%variableName` - References local variable from current object
- `%self%` - Special reference that resolves to the object's own ID

**Examples:**

```script
// Set local variable on object
Text(id=player local='health=100 score=0' "player")
```

**See [vars.md](./vars.md) for the full local-variable reference** — every way to set them (`local=`, `local()`, `set(local.id.key=value)`), and the `local` flag shared by `add()`, `compare()`, `if()`, `switch()`, `range()`, and `filter()`.

### `^` CSV Variable References

Fetches values from loaded CSV data stored in the CSV dictionary.

**Syntax:** `^csvKey[rowKey][columnKey]`

**Examples:**
```
// Load CSV data first (via load())
_(load(path='data/mapData.csv' block))

// Then reference cells:
Text(text=^mapData[level1][name])
Circle(x=^positions[player][xPos] y=^positions[player][yPos])
```

**See [csv.md](./csv.md) for the full CSV reference** — loading `.csv`/`.tsv`
files, the `[~]` random-row and `[]` current-row shorthands, resolution/
fallback behavior, mutating loaded data with `add()`/`remove()`, exporting
with `download()`, and the other anims (`atlas()`, `preload()`, `pixel()`,
`lerppath`) that consume or produce CSV data.

### `&` JSON Variable References

Navigates and extracts values from JSON objects stored in global variables.

**Syntax:** `&jsonKey.property.path`

**Examples:**
```
// Set JSON data
Def(userData='{"name":{"first":"Alice","last":"Smith"},"age":30}')

// Access nested properties
Text(y=-150 text=&userData.name.first)
Text(y=-100 text=&userData.age)
```

**See [json.md](./json.md) for the full JSON reference** — storing JSON, array-index paths, resolution/fallback behavior, loading JSON files, extracting JSON from LLM text with `filter()`, and validating JSON with `validate()`.

### `*` Data.txt Path

Prefix for file paths that resolve to the save folder location. Used primarily with file operations.

**Note:** Path is defined in constants as `SAVES_PATH`

## Reserved Global Variable Keys

Special global variable keys that trigger system operations when set via `set()` command:

### Canvas Control

```
set(canvas.bg=blue)           // Set canvas background color
set(canvas.font=Arial)        // Set default font for new Text objects
set(canvas.scene=nextLevel)   // Queue scene transition to 'nextLevel'
set(canvas.page=pick-a-path)  // Go to pages/pick-a-path/pick-a-path.html (replaces history)
set(canvas.home=menu.txt)     // Make menu.txt this tab's home for waypoint(home)
set(canvas.freeze=true)       // Freeze canvas rendering (true/false)
set(canvas.speed=2)           // Playback speed multiplier (1 = real-time)
set(canvas.report=objectId)   // Generate debug report for specific object
set(canvas.tracker=report)    // Generate usage report
set(canvas.tracker=clear)     // Clear usage tracking data
```

**Whitelists (opt-in):** `canvas.protos`, `canvas.vars`, and `canvas.events` each accept a comma-separated list of ids that restricts the `!`/`+`/`|` bindings below to only those names — a guard against typos. Undeclared (the default) means no restriction. Each accumulates across a load chain rather than replacing:

```
set(canvas.vars='playerHealth,enemySpawned')     // only these var names may be bound
set(canvas.events='healthChanged,spawnEffect')   // only these event ids may be bound
set(canvas.protos='spawnEffect,deathBurst')      // only these prototype ids may be bound
```

**`canvas.loadOrder`:** accepts a comma-separated, ordered list of file paths. Unlike the whitelists above, this is imperative rather than accumulating — each `set()` triggers a fresh chain that fetches and fully parses each file (script processed, or CSV/TSV data set) before starting the next, guaranteeing load order instead of relying on `load(... block)` on every line. The chain stops and logs an error on the first file that fails to load, since later files may depend on state the failed one was supposed to set up:

```
set(canvas.loadOrder='comp/game-palette.txt,comp/game-protos.txt,comp/game-rules.txt')
```

**`canvas.preload`:** declares files that must be loaded *before the declaring script itself is processed*. Unlike every other `canvas.*` key it is not acted on when set — the script processor scans the parsed script (including inside `Def(...)` and other structures) for `canvas.preload` properties, fetches and fully processes each listed file in order (CSV/TSV files load as data), then processes the declaring script. Comma-separated paths are allowed, multiple `canvas.preload` entries are collected in script order, and preloaded files may declare their own `canvas.preload` (resolved depth-first). A file that fails to load or process is logged and skipped — the rest still load. When preloads are present, the declaring script is processed asynchronously:

```
Def(
  canvas.preload='util/filter-1-button.txt'
)
```

**Deprecated (may be removed):**
```
set(canvas.save=true)   // Trigger game save operation
set(canvas.load=true)   // Trigger game load operation
```

**See [canvas.md](./canvas.md#canvas-global-variables)** for full behavior of
each key, plus the canvas coordinate system (`0,0` is the canvas center) and
how canvas size is set.

### Asset Registration

```
set(img.myImage=path/to/image.png)              // Register image asset (again with a new URL: replaces it)
set(sheet.mySheet=path/to/sheet.png)            // Register sprite sheet
```

### Local Variable Assignment

```
set(local.objectId.propertyName=value)  // Set local variable on specific object
```

**Example:**
```
set(local.player.health=100)
set(local.enemy.speed=5)
```

See [vars.md](./vars.md#setlocalobjectidpropertyvalue) for details on this form.

## Flag Prefix

### `!` Negated Flag

A bare flag (a property written with no `=value`) means `true`. Put `!` in front to make it `false`. This works for object properties and anim params alike.

**Syntax:** `!flagName` (same as `flagName=false`)

**Example:**
```
Rect(id=hidden w=100 h=50 !vis)   // same as vis=false
```

This is a separate use from the `!` in `set(!variableName=eventId)` below and from `!eventId` as a `compare`/`switch` result. Those emit events and are unchanged.

## Global Variable Association Prefixes

These prefixes create associations between global variables and events or prototypes:

### `!` Variable Event

Associates a global variable with an event that fires when the variable changes.

**Syntax:** `set(!variableName=eventId)`

**Example:**
```
set(!playerHealth=healthChanged)
// Now whenever 'playerHealth' changes, 'healthChanged' event fires
```

### `+` Variable Prototype

Associates a global variable with a prototype that gets created when the variable changes.

**Syntax:** `set(+variableName=prototypeId)`

**Example:**
```
set(+enemySpawned=spawnEffect)
// When 'enemySpawned' changes, the 'spawnEffect' prototype is created
```

The prototype is made once per change, so three `add(k=enemySpawned v=1)` in the same frame make three copies. The prototype id can carry proto vars: `set(+deaths='red[life=6000]')`.

Set it to an empty string to remove the binding, e.g. when the object that made it is destroyed:
```
set(+enemySpawned='')
```

### `|` Event-to-Prototype Binding

Associates an event with a prototype that gets created when the event fires. Unlike `!` and `+` (which react to a global variable changing), this reacts directly to an event, so it also covers events that never correspond to a variable.

**Syntax:** `set(|eventId=prototypeId)`

**Example:**
```
set(|enemyDied=deathBurst)
// Whenever 'enemyDied' fires, the 'deathBurst' prototype is created
```

## Object Functor Prefixes

Special prefixes used in object functor names to modify object creation behavior:

### `_()` Empty Object / Container

Creates an empty container object with no visual representation. Useful as a parent for grouping objects.

**Aliases:** `empty()`, `container()`, `cont()`

**Example:**
```
_(id=group x=100 y=100
  Circle(x=0 y=0 radius=20)
  Circle(x=50 y=0 radius=20)
)
```

### `@()` Attach to Parent

Attaches animations or nested objects to the parent/creator object. Used within object definitions.

**Example:**
```
Circle(id=myCircle x=100 y=100
  @(move(x=200 d=1000))
  @(Text(text='Label' y=30))
)
```

### `?id()` Existing Object Reference

Modifies an existing object in the scene by its ID. Allows updating properties of already-created objects.

The object is found at any depth, e.g. a Text inside an area inside another area. The same lookup serves `report(t=id)` and single-id `target=` values. If two objects share an ID, the first top-level match wins, and within a container a direct child wins over a deeper one.

**Syntax:** `?objectId(property=value)`

**Example:**
```
// Create object
Circle(id=myCircle x=100 y=100)

// Later, modify it
?myCircle(x=200 color=red)
```

The id after `?` is filled in the same way as `id=`: `$var` as the whole name, or `<<var>>` anywhere in it (`?<<p_id>>Bg(…)`). CSS-selector targets (`?#id`, `?.class`, `?[attr]`) are used as written. The name is read when the `?` term is processed, which for a prototype is when the copy is made, so a value set later by an anim (`_(set(tgt=a))`) is not seen yet. Use `define(tgt=a)` or a proto variable.

A prototype can aim at the object that made it. Each walker makes a fresh trip with its own id and dest, and the trip moves that walker:

```
Def(
  _(id=walker
    make(in=<<p_id>>.go proto='trip[id=<<p_id>> dest=<<p_dest>>]')
  )
  _(id=trip
    ?<<p_id>>(
      graph(dest=$p_dest dur=200 block
        path='0,0 100,0'
        path='100,0 100,100'
        path='0,0 0,100'
      )
      anim(out=<<p_id>>.arrived)
    )
  )
)

$walker(id=a pv='[id=a dest=0,100]')
$walker(id=b pv='[id=b dest=100,100]')
```

Firing `a.go` and `b.go` sends `a` to `0,100` and `b` to `100,100` (headless probe, 2026-10-10, EAS-67).

### `$id()` Prototype Reference

Creates object(s) from a stored prototype definition.

**Syntax:**
- `$prototypeId()` - Create single instance
- `$prototypeId*count()` - Create multiple copies

**Example:**
```
// Define prototype
set(enemyDef=Circle(radius=20 color=red))

// Create instances
$enemyDef(x=100 y=100)
$enemyDef*5(y=200)  // Create 5 copies
```

**Prototype Variables:** Use a quoted `[key=value]` string to pass variables to prototypes. Each key sets a `p_` global, for example `p_name`. See [Prototype Variables](./proto-variables.md).

```
$enemyDef(pv='[name=$playerName]' x=100)
$enemyDef("[name=$playerName]" x=100)   // text-slot shortcut, same effect
```

### `@$id()` Prototype with Creator Transform

Creates a prototype using the creator/parent object's transform properties.

**Note:** This is mentioned in the original docs but implementation details need verification.

## Processing Order

When a property value is processed, prefixes are evaluated in this order:

1. CSV references (`^`)
2. JSON references (`&`)
3. Global variable references (`$`)
4. Embedded variable references (`<<`)
5. Object variable references (`%`)
6. Random notation (`~`)
