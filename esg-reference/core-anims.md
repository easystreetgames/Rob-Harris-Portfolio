# Core Anims

Core anims perform fundamental actions, usually affecting the [display object](./objects.md) they are attached to. All anims inherit the capabilities of the base anim in addition to their specific function. Multiple anims can be attached to a display object to give it their combined capabilities.

## Basic Anim Parameters

**Every animation inherits these parameters from the base anim class.** Rather than repeating them for each anim below, they are documented once here:

- **wait** (int): Delay in milliseconds before the animation starts
- **block / b** (boolean): If true, blocks subsequent animations until completed
- **destroy / des / |** (boolean): If true, destroys the object when animation completes
- **in / inEvent** (string): Event that triggers this animation to begin
- **out / outEvent** (string): Event to trigger when animation completes
- **click / button** (string): Shorthand for `in=click.<id>` — triggers when the object with that id is clicked. `SELF` uses the id of the display object the anim is attached to; `PARENT` uses the id of that object's parent (`_(id=card Circle(radius=20 set(click=PARENT ...)))` fires on `click.card`)
- **make / then / proto** (string): ID of [prototype](./prototypes.md) to create upon completion - see [prototypes tutorial](./prototypes.md)
- **reset / <** (boolean): If true, restarts the animation when it completes - see [reset tutorial](./reset.md)
- **each** (boolean): With `in` and `reset`, runs the anim once per `in` event. Without it, an `in` listener hears an event at most once per frame: a second event that arrives before the anim's next update (or while it is still running, e.g. waiting) is merged into the first. With `each`, those events are queued, and the anim runs once more for each, in the same frame when it completes instantly. Example: `make(in=blue.died reset each proto=gold)` makes one gold per blue death, even when two blues die in the same frame. A queued run waits for the current run to finish, so for a separate timer per event, put the wait in the made object (`make=`) rather than on the listener.
- **removeSelf / remove / rem** (boolean): If true, removes the animation when it completes (default: true)
- **set** (key=value pairs): Set global variables upon completion
- **state** (string): Switch an object's [state](./animation-philosophy.md#8-states---behavior-switching) upon completion - see [state](#state) below

### state

`state` switches state when the anim completes. The value is a state id or index; prefix it with an object id and a `.` to switch another object (`player.jump`). `<<var>>` references are resolved at completion time, so a `reset` anim picks up the current value each time. It runs after `set`, `fetch`, `out` and `make`; if `destroy` is also set, the object is destroyed and the state is not changed. An unknown target or state logs a warning and does nothing. Anims with their own `state` argument (`hover`, `update`) keep that meaning instead.

```script
Def(back=sw.idle)
_(id=sw
  state(id=idle set(mode=idle))
  state(id=run set(mode=run))
)
_(anim(wait=300 state=sw.run))
_(anim(wait=600 state=<<back>>))
```

For detailed philosophy on how these properties enable powerful combinations, see [animation-philosophy.md](./animation-philosophy.md).

## anim / listen

The base class for all anims. Provides core animation functionality and parameters common to all animation types.

### Parameters for anim

All [basic anim parameters](#basic-anim-parameters) listed above.

### Example: anim

```script
anim(wait=1000 out='start' block=true)
```

```script
anim(in='gameStart' make='welcome')
```

## destroy

Destroys a target object or removes all children from a container.

### Parameters for destroy

- All [basic anim parameters](#basic-anim-parameters)
- target (string): the ID of the object to destroy (if omitted, destroys self)
- children / all / allChildren (boolean): if true, destroys all children of the target object instead of the object itself

### Example: destroy

```script
Rect(
  destroy(wait=3000)
)
```

```script
Oval(id=testObj)

Empty(
  destroy(target=testObj wait=3000)
)
```

```script
// Destroy all children of a container
Container(id=menu
  Text(text='Item 1')
  Text(text='Item 2')
  Text(text='Item 3')
  destroy(wait=2000 children)
)
```

## lerp / tween / fade

Linearly interpolates (transitions) object properties from their current values to specified target values over time. See [animation-recipes.md](./animation-recipes.md) for practical combination patterns.

### Parameters: lerp

- All [basic anim parameters](#basic-anim-parameters)
- duration / dur (int): duration in milliseconds for the interpolation
- easing / e / ease (string): easing function to use ("in", "out", "in-out")
- x (int): target x-coordinate
- y (int): target y-coordinate
- w / width (int): target width
- h / height (int): target height
- angle (int): target rotation angle in degrees
- frame (int): target frame for sprite objects
- alpha (float): target transparency value (0-1)
- scale (float): target uniform scale value for both x and y
- count (int): number of times to repeat the animation
- target (string): optional target object (default is self)
- reverse / rev / osc (boolean): if true, alternates between forward and reverse on each iteration
- infinity (boolean): if set, the animation repeats indefinitely

### Example: lerp

```script
lerp(x=300 y=200 duration=1000 easing='out')
```

```script
lerp(width=200 height=150 alpha=0.5 duration=500)
```

```script
lerp(scale=2 angle=90 duration=2000 reverse=true count=3)
```

## load

Loads content from a text file and processes it as a script. Can optionally store the loaded content in a variable instead of processing it.

### Parameters for load

- All [basic anim parameters](#basic-anim-parameters)
- path / file (string): path to the text file to load
- clear (boolean): if true, clears all objects before processing the loaded script
- key / k (string): if provided, stores the loaded content in a variable with this key instead of processing it
- manifest (boolean): if true, checks the manifest when loading the file

### Example load

```script
load(file='scripts/intro.txt' clear=true)
```

```script
load(file='data/settings.txt' key='settings')
```

Loading a `.json` file this way stores its raw text under `key` — see [JSON Data (&)](./json.md#loading-json-from-a-file) for navigating into it with `&`.

Loading a `.csv`/`.tsv` file (without `key`) instead parses it into the CSV
dictionary — see [CSV Data (^)](./csv.md#loading-csvtsv) for the dictionary
key naming rule and reading cells with `^`.

## make

Parses a prototype definition to create a new object or objects over time. See [prototypes.md](./prototypes.md#the-make-anim) for detailed usage.

### Parameters for make

- All [basic anim parameters](#basic-anim-parameters)
- script (string): id of prototype to parse
- count (int): number of times to parse (default is 1)
- interval / int (int): delay in milliseconds before repeating

Plain `<<key>>` in `script`/`scripts` is filled in when the `make` anim is created (in a prototype copy, when the copy is made, so `<<p_id>>` is that copy's). `<<%key>>` and `<<%self>>` are filled in each time it makes, from the object running the `make`, so a copy can pass its current vars to what it makes: `make(proto='trip[id=<<p_id>> dest=<<%trip.dest>>]')`. See [Local vars in templates](./vars.md#local-vars-in-templates).

## Example: make

```script
Define(
  Rect(id=cube1
    move(vx=100 dur=3000 destroy=true)
  )
)

// create a total of 10 cubes over time
Cont(
  make(script=cube1 count=10 interval=1000)
)
```

## move

Moves an object based on x and y velocity.

### Parameters for move

- All [basic anim parameters](#basic-anim-parameters)
- vx (int): x velocity (pixels per second)
- vy (int): y velocity (pixels per second)
- velocity / vel / forward (int): direction velocity (based on current rotation)
- duration / dur (int): duration in milliseconds

### Example: move

```script
Rect(
  move(vx=100 vy=-100 dur=3000)
)
```

```script
Rect(
  move(vel=100 inf)
  rotate(inf)
)
```

## rotate

Rotates an object based on rotation velocity.

### Parameters for rotate

- All [basic anim parameters](#basic-anim-parameters)
- velocity / vel (int): rotation velocity (degrees per second)
- duration / dur (int): duration in milliseconds

### Example: rotate

```script
Rect(
  rotate(vel=90 duration=2000)
)
```

## set

Set one or more variables when the anim becomes active. See [prefixes.md](./prefixes.md) for variable notation. There is also a [Define()](./objects.md#define) command used to set variables when the script is parsed. A variable's value can be a JSON string — see [JSON Data (&)](./json.md).

### Parameters for set

- All [basic anim parameters](#basic-anim-parameters)
- key=value separated by spaces - associates a key with a value to be used as a variable

Values are resolved when the anim runs. A key can hold `<<...>>` too, also filled in when the anim runs (this applies to `local()` as well). This lets a prototype copy name its own var through a local: in a copy with `local='i=2'`, `set(w.<<%i>>=cat)` sets `w.2`. Use `<<%key>>` for this, not `<<p_key>>`, because `p_` vars hold the last copy's value by the time the anim runs.

### Example: set

```script
set(score=0 timer=60)
```

## anchor

Anchors objects to the edges, corners, or center of an **anchor box**. Executes instantly, with optional offset adjustments. See [Canvas: Anchoring to Edges](./canvas.md#anchoring-to-edges) for why this is usually preferable to hand-computed corner coordinates.

The anchor box is:

- **the parent's box** (its `width`/`height`) for a child object, or
- **the 1000×1000 safe area** for a top-level object. The safe area is visible in every display mode, so a top-level anchor lands at the same place on every screen.

All offsets and sizes are in world units, so they hold at any display scale.

### Parameters for anchor

- All [basic anim parameters](#basic-anim-parameters)
- anchor / to / position / pos / text (string): anchor position - 'left', 'right', 'top', 'bottom', 'center', 'topleft', 'topright', 'bottomleft', 'bottomright', 'random'
- offsetX / offx / dx (int): horizontal offset from the anchor position in world units; positive moves inward from a left/right edge (default: 0)
- offsetY / offy / dy (int): vertical offset from the anchor position in world units; positive moves inward from a top/bottom edge (default: 0)
- widthPct / wpct / pw (float, 0-100): sizes the object's width to this percentage of the anchor box width, applied before anchoring; also cascades into a text object's `maxWidth` so it re-wraps (default: 0, disabled)
- heightPct / hpct / ph (float, 0-100): sizes the object's height to this percentage of the anchor box height, applied before anchoring (default: 0, disabled)
- sizeVar / size (string): writes the object's size, rounded, to `<size>.w` and `<size>.h` after every run, including the re-runs when its parent's box changes (a screen resize, an orientation flip, a re-anchored parent). Use it to tell something else how big a box is, e.g. a model drawing into it: `_(id=frame anchor(to=center pw=90 ph=90 size=scene.frame))` then `<<scene.frame.w>>` in the prompt (default: empty, off; since 2026-10-25, EAS-105)

Note: `widthPct`/`heightPct` mutate the object's `width`/`height` as a side effect even when `anchor` isn't set - use them alone for responsive sizing without repositioning.

Note: `to=random` puts the object at a random point inside the anchor box, keeping the whole object inside; `dx`/`dy` are inward padding on each side. Use it to scatter copies of a proto over an area without writing a coordinate range: `_(w=36 h=46 lock anchor(to=random dx=10 dy=10))` inside a sized parent (added 2026-10-24 for the House Rules dots).

Note: a single-edge anchor sets only its own axis. `left`/`right` use `dx` and ignore `dy`; `top`/`bottom` use `dy` and ignore `dx`. The other axis keeps the object's own `x`/`y`. Corners and `center` set both axes.

Note: an anchor re-runs the anchors below it. After it places and sizes an object, every descendant that has run an anchor re-runs its last one against the new box (and every descendant region re-measures), parents before children. So re-anchoring a container, e.g. `anchor(in=layout.wide reset to=topleft pw=56 ph=100)`, carries its whole contents with it, and texts with `pw` re-wrap. This is the same refresh a `region=screen` container does on resize. A descendant that was moved after its own anchor ran snaps back to its anchored place (added 2026-10-25 for the Trivia Round wide/tall layouts, EAS-96).

Note: give a parent an explicit `w`/`h` before anchoring children inside it. A `_` with no size sizes itself from its children first, so a child anchored inside it ends up at the parent's center whatever position you ask for.

### Example: anchor

```script
// Anchor to left edge, 20 below center ('left' ignores dy, so use y=)
Text(text='LEFT' y=20 anchor(to='left' dx=10))
```

```script
// Anchor to bottom-right corner
Text(text='BOTTOM RIGHT' anchor(to='bottomright' dx=10))
```

```script
// Center positioning with offset
Rect(
  anchor(to='center' offsetX=50 offsetY=-30)
)
```

```script
// Responsive sizing: 80% of safe-area width, 40% of its height, centered
Empty(lockSize=true bgColor=#333333
  anchor(to='center' wpct=80 hpct=40)
)
```

```script
// Parent-relative: children anchor to their 400x200 parent, not the safe area
_(x=0 y=250 w=400 h=200
  Rect(color=#444 anchor(to='center' pw=100 ph=100))  // fills the parent
  Rect(color=#5a5 anchor(to='center' pw=50 ph=50))    // 200x100, centered in it
)
```

## lerppath

Animates objects along predefined paths using linear or bezier curve interpolation. Extends the lerp animation with path-specific movement functionality, supporting all lerp parameters like count, reverse, and easing.

### Parameters for lerppath

- All [basic anim parameters](#basic-anim-parameters)
- duration / dur (int): duration in milliseconds for path traversal
- easing / e / ease (string): easing function ("in", "out", "in-out")
- count (int): number of times to repeat the path animation
- reverse / rev / osc (boolean): if true, alternates direction on each repetition
- infinity (boolean): if set, repeats the path animation indefinitely
- path / points / route (string): path points in format "x1,y1 x2,y2 x3,y3..."
- bezier / curve / smooth (boolean): if true, uses smooth bezier curves between points
- csv (string): key name of CSV data containing path points — see [CSV Data (^)](./csv.md#csv-as-a-data-source-for-other-anims)
- connectStart / connect (boolean): if true, connects the last point back to the first

### Example: lerppath

```script
// Basic linear path
Circle(
  path(points='300,100 300,200 -200,200' dur=6000)
)
```

```script
// Smooth bezier curve path with oscillation
Circle(
  path(points='300,100 300,200 -200,200' bezier=true dur=3000 osc inf ease=in)
)
```

```script
// Complex multi-point bezier path
Circle(
  path(points='400,100 -200,50 -300,150 300,-200 400,150'
       bezier=true dur=4000 osc inf ease=in-out)
)
```

```script
// Path from CSV data with connection to start
Circle(
  load('csv/pathData.csv' block)
  path(csv='pathData' dur=9000 ease=in-out inf connect)
)
```

## graph

Animates objects through a graph structure using pathfinding. The graph is defined by accumulated path/edge definitions, and the animation calculates the shortest path using BFS (breadth-first search). Extends lerppath functionality with graph-based navigation.

### Parameters for graph

- All [basic anim parameters](#basic-anim-parameters)
- duration / dur (int): duration in milliseconds for path traversal
- easing / e / ease (string): easing function ("in", "out", "in-out")
- count (int): number of times to repeat the path animation
- reverse / rev / osc (boolean): if true, alternates direction on each repetition
- infinity (boolean): if set, repeats the path animation indefinitely
- path / edge (string): defines an edge in the graph - format "x1,y1 x2,y2" or "x1,y1 wx,wy x2,y2" (with waypoints). Any point may instead be an object id (e.g. `path='home work'`), looked up when the anim is created, same rules as dest. Can be specified multiple times to build the graph
- start / from / startNode (string): starting node coordinate as "x,y", or the id of an object sitting on a node (same rules as dest). If omitted, the nearest graph node to the shape's position is used when the anim starts. The shape heads straight from where it is to the next node on the path, skipping the start node, so a trip that replaces one partway along a road doesn't walk back. If the nearest node is the destination, the shape walks onto it
- dest / to / destination / destNode (string): destination node coordinate as "x,y", or the id of an object sitting on a node (its `x,y` is looked up when the anim is created). The object must be in the traveller's coordinate space, e.g. both at top level
- nodeEvent / onNode / node (string): event to trigger when reaching each node
- nodeProto (string): prototype to create at each node location
- edgeProto (string): prototype to create for each edge connection. graph sets `$p_from` and `$p_to` to the edge's start and end nodes before it makes each copy. See [Prototype Variables](./proto-variables.md#variables-set-by-anims)

`dest` (and `start`, if given) is fixed when the anim is created (`GraphAnim.setProps`). A `graph(in=go dest=$dest reset …)` that fires again after `dest` changes walks the old route. For a new destination, make a new graph anim, e.g. a trip prototype made for each trip, as `public/scripts/pages/town-day.txt` does (`destroy(target=<<p_id>>Body anim=ALL)` then `make(proto='trip[id=<<p_id>> dest=<<%trip.dest>>]')`). Checked with a headless probe on 2026-10-10.

### Example: graph

```script
// Basic graph pathfinding
Circle(
  graph(
    path='100,100 200,100'
    path='200,100 300,200'
    path='100,100 300,200'
    start='100,100' dest='300,200'
    duration=2000
  )
)
```

```script
// Graph with waypoints on edges
Circle(
  graph(
    path='100,100 150,50 200,100'  // waypoint at 150,50
    path='200,100 250,150 300,200'
    path='100,100 200,200 300,200'
    start='100,100' dest='300,200'
    dur=3000 ease='in-out'
  )
)
```

```script
// Graph with node visualization
Circle(
  graph(
    path='0,0 100,0'
    path='100,0 100,100'
    path='100,100 0,100'
    path='0,100 0,0'
    start='0,0' dest='100,100'
    nodeProto='graphNode'
    duration=4000
  )
)

// Define node visualization
Define(
  _(id=graphNode
    Circle(radius=5 color='red')
  )
)
```

## fetch

Fetches values from global or local variables and sets object properties. Useful for transferring data from variables to object properties for dynamic updates. See [prefixes.md](./prefixes.md) for variable notation and [vars.md](./vars.md) for local variables in detail.

### Parameters for fetch

- All [basic anim parameters](#basic-anim-parameters)
- target / t / text (string): ID of target object to modify (default: self)
- key / keyIn / k (string): name of the variable to fetch the value from
- property / prop / p (string): name of the object property to set
- local (boolean): if true, fetches from local variables on the object instead of global

### Example: fetch

```script
// Fetch global variable to set object property
Define(playerScore=1500)
Text(text='Score: 0'
  fetch(key='playerScore' property='text')
)
```

```script
// Fetch to a different target object
Define(currentLevel=3)
Text(id='levelDisplay' text='Level: 1')
Empty(
  fetch(target='levelDisplay' key='currentLevel' property='text')
)
```

```script
// Fetch from local variable
Circle(
  local(radius=50 color='red')
  fetch(key='color' property='color' local)
)
```

## local

Sets local variables on objects instead of global variables. Local variables are scoped to the specific object and can be accessed by that object's animations using the local parameter. See [vars.md](./vars.md) for the full local-variable reference, or [prefixes.md](./prefixes.md) for the `%` read-notation.

### Parameters for local

- All [basic anim parameters](#basic-anim-parameters)
- key=value pairs: any number of key-value assignments for local variables

### Example: local

```script
// Set local variables on an object
Circle(
  local(health=100 maxHealth=100 level=1)
  update(text='Health: $health' local)
)
```

```script
// Local variables for object-specific state
Text(text='Player'
  local(x=100 y=200 speed=5)
  move(dx=$speed dur=1000 local reset)
)
```

```script
// Multiple objects with different local variables
Def(
  Text(id=player1
    local(score=0 lives=3)
    update(text='Player 1: $score' local)
  )
  Text(id=player2
    local(score=0 lives=3)
    update(text='Player 2: $score' local)
  )
)

$player1(y=100)
$player2(y=200)
```

## update

Sets one or more object properties instantly. This anim can update any object property such as x, y, width, height, alpha, rotation, src, etc. See [reset.md](./reset.md) for continuous update patterns.

### Parameters for update

- All [basic anim parameters](#basic-anim-parameters)
- target (string): optional target object (default is self)
- key=value separated by spaces - sets object properties

### Example: update

```script
Text(text='hello' color=green
  update(wait=3000 text='goodbye' color=red)
)
```

`state` is a [base anim property](#state), so `update(state=...)` changes the state of a [State machine](./state-machines.md#changing-state) when the update completes, and `update(state=machine.start)` changes another object's state. `target=` doesn't apply to `state`; it still sends the other properties to the target:

```script
// every newPrompt restarts the machine at its first step
_(update(in=newPrompt state=machine.start reset))
```
