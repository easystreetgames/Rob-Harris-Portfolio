# Utility Anims

Utility anims provide conditional logic, comparison operations, and other utility functions for script control flow and data manipulation.

**Note:** All anims inherit [basic anim parameters](./core-anims.md#basic-anim-parameters) (wait, in, out, block, destroy, reset, make, set) which are not repeated in each section below.

**Note:** Many anims below (`if`/`compare`, `add`, `filter`, `switch`, `range`) accept a `local` flag that switches their variable lookups to the current object's local vars instead of global variables — see [vars.md](./vars.md) for the full reference.

## if / compare

The `if` and `compare` anims perform conditional tests and execute different actions based on results.

**For complete documentation including advanced features, lifecycle behavior, and detailed examples, see [compare-anim.md](./compare-anim.md).**

### Parameters for if (simplified syntax)

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- target (string): optional target object (default is self)
- test / q (string): the condition to test, can include operators (=, !=, <, >, <=, >=)
- true / yes (string): state to set or prototype to make if the test is true
- false / no (string): state to set or prototype to make if the test is false
- local (boolean): if true, tests a local variable on the target object rather than a global variable

### Parameters for compare (advanced syntax)

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- target (string): optional target object (default is self)
- key / key1 / k (string): first variable to compare
- key2 / match (string): second variable to compare
- literal / lit (flag): `match` is the value itself, not a variable name. Works for numeric operators too: `compare(key=esg.trail.length operator=">" lit match=1 true=navBack)`
- operator (string): comparison operator (=, ==, !=, <, >, <=, >=, contains) - default is '='. `contains` is a case-insensitive substring test; with `literal`, `|` separates alternatives
- type (string): comparison type ('str' for string, 'num' for numeric) - default is 'str'
- numeric / num / number (boolean): shortcut to set type to 'num'
- true / yes (string): state to set or prototype to make if the comparison is true
- false / no (string): state to set or prototype to make if the comparison is false
- local (boolean): if true, compares local variables on the target object rather than global variables
- repeat / rep / inf / infinity / infinite (boolean): if true, keeps repeating the comparison

### Example: if

```script
if(test='score=100' true='$win()' false='$continue()')
if(test='health<20' true='damaged' false='normal')
```

### Example: compare

```script
compare(key='score' key2='highScore' operator='>' true='newRecord' false='normalScore')
compare(key='health' match='maxHealth' operator='=' true='fullHealth' numeric)
```

See [compare-anim.md](./compare-anim.md), [state-machines.md](./state-machines.md), and [animation-recipes.md](./animation-recipes.md) for usage patterns.

## arrange

Arranges child objects within a container (EmptyObject) in either horizontal or vertical layouts. The animation executes instantly to position all objects based on the specified direction and gap spacing.

### Parameters for arrange

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- direction / dir / orientation / layout (string): layout direction - 'horizontal', 'vertical', 'h', or 'v' (default: 'horizontal')
- gap / spacing / distance / padding (number): space between objects in pixels (default: 10). Note: this `padding` alias means "space between siblings" and is unrelated to a [Container](./objects.md#container--cont--empty--_)'s own `padding` property (an inward content inset).
- fit / stretch (boolean): when the container has `lockSize` and an explicit `width`, shrinks/wraps children to fit inside `width - container.padding*2` before positioning them - text children wrap via `maxWidth`, other children are scaled down proportionally (default: false)

### Example: arrange

```script
// Horizontal arrangement with default settings
_(
  arrange()
  Text(text='Item 1')
  Text(text='Item 2')
  Text(text='Item 3')
)
```

```script
// Vertical arrangement with custom gap
_(
  arrange(direction=vertical gap=20)
  Circle(radius=30 color=red)
  Circle(radius=40 color=orange)
  Circle(radius=35 color=green)
)
```

```script
// Using shorthand direction parameter
_(
  arrange(dir=v spacing=15)
  Text(text='Top')
  Text(text='Middle')
  Text(text='Bottom')
)
```

```script
// Fit: wrap text and shrink children to a fixed container width
Empty(width=300 lockSize=true padding=20
  arrange(dir=v gap=10 fit=true)
  Text(text='This is a long paragraph that will wrap to fit the container width' align=left)
  Text(text='A second block of text' align=left)
)
```

## add / inc

Adds values to global or local variables. Can perform numeric addition for counters, string concatenation for building text, or add rows to CSV/TSV data. Supports time formatting and prefix handling.

### Parameters for add

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- key / text / k (string): name of the variable to modify
- value / v (string/number): value to add (numeric for addition, string for concatenation)
- string / str (string): force string concatenation mode
- prefix / pre (string): prefix to add to the result
- time / t (boolean): if true, treats values as time (minutes/seconds conversion)
- csvKey / csv (string): key of CSV data to add a row to
- tsvKey / tsv (string): key of TSV data to add a row to
- local (boolean): if true, modifies local variable on the object instead of global

### Example: add

```script
// Basic numeric counter
Define(count=0)
Text(text='0'
  add(wait=1000 key='count' v=1 block reset)
  update(text=$count reset)
)
```

```script
// String concatenation
Define(message='Hello')
Text(
  add(key='message' string=' World!')
  update(text=$message)
)
```

```script
// Time-based counter with prefix
Define(timer=0)
Text(
  add(key='timer' v=1 time prefix='Time: ' block reset)
  update(text=$timer reset)
)
```

```script
// Add to CSV data
Text(
  add(csvKey='gameData' string='player,100,level1')
)
```

See [CSV Data (^)](./csv.md#adding-rows--add) for the row-length rule and how
added rows show up in `^`/`download()`.

## mult

Multiplies global or local variables by a numeric value. Useful for scaling counters, applying multipliers, or performing mathematical operations on stored values.

### Parameters for mult

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- key / k (string): name of the variable to modify
- value / v (number): value to multiply by

### Example: mult

```script
// Double a score value
Define(score=50)
Text(
  mult(key='score' v=2)
  update(text=$score)
)
```

```script
// Apply damage multiplier
mult(key='damage' value=1.5)
```

## audio

Plays audio files with control over looping, muting, and destruction. Can play sounds once, loop continuously, or play for a specific duration before stopping.

### Parameters for audio

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- path / file / src / text (string): path to the audio file to play
- loop (boolean): if true, loops the audio indefinitely
- mute / muteKey (boolean): if true, mutes the audio

### Example: audio

```script
// Play audio once
Text(text='Play Sound'
  audio(in=click.button path='audio/click.mp3')
)
```

```script
// Play audio with auto-destroy after 3 seconds
Text(text='Play Fragment'
  audio(in=click.button path='audio/music.mp3')
  destroy(in=click.button wait=3000)
)
```

```script
// Loop background music
Text(text='Start Music'
  audio(in=click.button path='audio/background.mp3' loop)
)
```

```script
// Play with immediate destruction (short sound)
Text(text='Quick Sound'
  audio(in=click.button path='audio/beep.mp3' destroy)
)
```

## dovetail

Aligns objects so their edges almost touch, creating precise positioning relationships. Useful for creating connected layouts, tooltips, or UI elements that need to be positioned relative to other objects.

### Parameters for dovetail

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- target / t (string): ID of the target object to align against
- anchor / to / position / pos / text (string): anchor position relative to target - 'top', 'bottom', 'left', 'right'
- gap / spacing / distance / offset (int): space between objects in pixels (default: 0)
- infinity / inf (boolean): if true, continuously updates alignment

### Example: dovetail

```script
// Position text below a title with gap
_(
  Text(id='title' text='Main Title')
  Text(id='subtitle' text='Subtitle'
    dovetail(target='title' anchor='bottom' gap=10)
  )
)
```

```script
// Continuous alignment during animations
_(
  Circle(id='anchor' radius=5
    dovetail(target='movingImage' anchor='top' gap=0 inf)
  )
  Image(id='movingImage' src='test.png'
    lerp(scale=1.5 dur=2000 osc inf)
  )
)
```

```script
// Complex layout with multiple dovetails
_(
  Text(id='header' text='Header')
  Text(id='content' text='Content...'
    dovetail(target='header' anchor='bottom' gap=20)
    dovetail(target='footer' anchor='top' gap=10)
  )
  Text(id='footer' text='Footer')
)
```

## call

Calls registered TypeScript functions from scripts. Functions must be pre-registered using `CallAnim.registerFunction()` before they can be called. Useful for bridging script execution with custom code functionality.

### Parameters for call

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- function / func / fn / text (string): name of the registered function to call
- parameters / params / args (string): comma-separated parameters to pass to the function

### Example: call

```script
// Basic function call with no parameters
Text(text='Execute Function'
  call(function='myCustomFunction')
)
```

```script
// Function call with parameters
Text(text='Call with Args'
  call(func='processData' params='arg1,arg2,arg3')
)
```

```script
// Function call triggered by event
Text(text='Click Me'
  call(in=click.button fn='handleClick' args='buttonId,123')
)
```

## child

Makes the current object a child of a target object, establishing a parent-child relationship. This affects rendering order, coordinate transformations, and object hierarchy. The child inherits the parent's position, rotation, and scale transformations.

### Parameters for child

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- target / t (string): ID of the target object that will become the parent

### Example: child

```script
// Make a circle a child of a container
Container(id=parent x=200 y=200)

Circle(x=50 y=50 radius=20 color=red
  child(target=parent)
)
```

```script
// Dynamically reparent an object
Text(id=label text='Follow Me' x=100 y=100)

Circle(id=follower x=0 y=30 radius=15
  child(in='attach' target=label)
)
```

```script
// Build a hierarchy over time
Container(id=root
  lerp(rotation=360 dur=4000 osc inf)
)

Circle(radius=30 color=blue
  child(wait=1000 target=root)
)

Circle(radius=20 color=green
  child(wait=2000 target=root)
)
```

## filter / copy

Filters and processes text strings in variables using various filter types. Can extract JSON, format text, resolve variables, or retrieve stored data from cookies/session storage.

### Parameters for filter

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- keyIn / key (string): name of the variable containing the text to filter. Exception: for `type='embed'`, this value is itself used directly as the template (with `<<var>>` placeholders) rather than being looked up as a variable name.
- filter / type (string): type of filter to apply:
  - `'json'` — extracts JSON objects/arrays from the text
  - `'paragraph'` — doubles newlines for paragraph spacing
  - `'memory'` — extracts `memory(...)` script commands from the text
  - `'var'` — resolves a single `$variable` reference
  - `'variables'` — resolves `<<varName>>` placeholders using current global variable values
  - `'embed'` — resolves `<<varName>>` placeholders directly in `keyIn` (see note above)
  - `'cookie'` — reads a value from `localStorage`
  - `'session'` — reads a value from `sessionStorage`
  - `'time'` — converts a seconds count to `M:SS` format
  - any other/omitted value passes the input through unchanged (used by the `copy` alias)
- keyOut (string): name of the variable to store the filtered result (default: 'json')
- local (boolean): if true, uses local variables instead of global

### Example: filter

```script
// Extract JSON from LLM response
Text(
  llm(p='Create a JSON task list' block)
  filter(keyIn='response' filter='json' keyOut='taskData')
  update(text=$taskData)
)
```

Once extracted, navigate into the result with the `&` prefix — see [JSON Data (&)](./json.md#extracting-json-from-free-form-text--filtertypejson).

```script
// Format text with paragraph spacing
Define(rawText='Line1\nLine2\nLine3')
Text(
  filter(key='rawText' type='paragraph' keyOut='formatted')
  update(text=$formatted)
)
```

```script
// Resolve <<var>> placeholders using global variables
set(testMsg="test <<v1>> and <<v2>>" v1='green' v2=5)
filter(keyIn=testMsg keyOut=testMsg type=variables)
// testMsg is now "test green and 5"
```

```script
// Build a path by embedding <<var>> placeholders directly in keyIn
// (note: keyIn is the literal template here, not a variable name to look up)
filter(type=embed keyOut=outlinePath keyIn=`outline<<chapterIndex>>.txt`)
```

```script
// Convert seconds to a M:SS display string
set(testMsg='65')
filter(keyIn=testMsg keyOut=testMsg type=time)
// testMsg is now "1:05"
```

```script
// Retrieve data from browser storage (using the 'copy' alias)
Text(
  copy(keyIn='userData' type='cookie' keyOut='savedData')
  update(text=$savedData)
)
```

## log

Outputs log messages, warnings, and errors to the browser console. Supports different log levels and can track time deltas between operations for debugging purposes.

### Parameters for log

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- error / err (boolean): if true, logs as error level
- warning / warn (boolean): if true, logs as warning level
- log / t / text (string): message text to log
- delta / showDelta (boolean): if true, shows time delta since last log
- clearDelta / clear (boolean): if true, resets the delta timer

The text can use `$var` and `<<var>>` for global vars, and `<<%key>>` / `<<%self>>` for the local vars and id of the object running the log (see [Local vars in templates](./vars.md#local-vars-in-templates)). `log(text='I am <<%self>>')` in copies `a` and `b` logs `I am a` and `I am b`.

### Example: log

```script
// Basic console logging
Text(
  log(text='Script execution started')
)
```

```script
// Error logging
Text(
  log(error text='Critical error occurred')
)
```

```script
// Warning with delta timing
Text(
  log(warn text='Performance warning' delta)
)
```

## preload

Preloads assets and resources for later use. Helps improve performance by loading resources in advance before they are needed. Can source its image list from a loaded CSV with `imgKey`/`imgPath` columns — see [CSV Data (^)](./csv.md#csv-as-a-data-source-for-other-anims).

### Parameters for preload

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)

### Example: preload

```script
// Basic preloading
Text(
  preload()
)
```

## report

Generates status reports and system information. Useful for debugging and monitoring the state of the animation system.

### Parameters for report

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)

### Example: report

```script
// Generate system report
Text(
  report()
)
```

## switch

Monitors a variable and switches to different states or prototypes based on the variable's value. Similar to a switch/case statement in programming, it maps variable values to different actions. Supports state transitions, prototype creation, event emission, and continuous monitoring.

### Parameters for switch

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- key / var / k (string): name of the variable to monitor
- case (string): case mapping in format 'value:action' - can be specified multiple times for different cases
- default / def (string): default action when no case matches
- target / t (string): ID of the target object to apply actions to (default: self)
- local (boolean): if true, monitors a local variable on the target object instead of global
- repeat / rep / inf / infinity / infinite (boolean): if true, keeps monitoring the variable continuously

### Action Types

The switch anim supports different action types in case and default values:

- **State name**: Sets the object's state (if states are defined)
- **+prototype**: Creates a prototype using the specified definition (prefix with +)
- **!event**: Emits an event (prefix with !)
- **DONE**: Special token to explicitly end the animation
- **Empty string**: Marks animation as done (unless repeat is enabled)

### Example: switch

```script
// Prototype creation based on game state
Define(gameState='menu')
Container(
  switch(var='gameState'
    case='menu:+menuScreen'
    case='playing:+gameScreen'
    case='paused:+pauseScreen'
    case='gameover:+endScreen'
  )
)
```

```script
// Continuous monitoring with local variable
Circle(id='player'
  switch(var='playerState'
    case='idle:standing'
    case='moving:walking'
    case='jumping:airborne'
    local
    repeat
  )
)
```

```script
// Mixed actions with default
Define(mode='start')
Container(
  switch(key='mode'
    case='start:+intro'
    case='ready:!gameStart'
    case='end:!gameEnd'
    default='waiting'
  )
)
```

## range

Monitors a numerical variable and switches to different states or prototypes based on which range the value falls into. Similar to SwitchAnim but for numerical ranges instead of exact values. Supports state transitions, prototype creation, event emission, and continuous monitoring.

### Parameters for range

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- key / var / k (string): name of the numerical variable to monitor
- range / r (string): range mapping in format 'min-max:action' - can be specified multiple times for different ranges
  - Supports open ranges: '0-10:action', '10-:action' (no max), '-10:action' (no min)
- default / def (string): default action when no range matches
- target / t (string): ID of the target object to apply actions to (default: self)
- local (boolean): if true, monitors a local variable on the target object instead of global
- repeat / rep / inf / infinity / infinite (boolean): if true, keeps monitoring the variable continuously

### Action Types

The range anim supports the same action types as switch:

- **State name**: Sets the object's state (if states are defined)
- **+prototype**: Creates a prototype using the specified definition (prefix with +)
- **!event**: Emits an event (prefix with !)
- **Empty string**: No action taken

### Example: range

```script
// Health-based visual states with ranges
Define(health=100)
Circle(
  range(var='health'
    range='75-100:healthy'
    range='40-74:damaged'
    range='1-39:critical'
    range='-0:dead'
    default='normal'
    repeat
  )
)
```

```script
// Score-based prototype creation with open ranges
Define(score=0)
Container(
  range(key='score'
    range='0-99:+bronzeBadge'
    range='100-499:+silverBadge'
    range='500-999:+goldBadge'
    range='1000-:+platinumBadge'
    repeat
  )
)
```

```script
// Temperature monitoring with event emission
Define(temperature=72)
Text(text='Temperature Monitor'
  range(var='temperature'
    range='-32:!freezingAlert'
    range='33-100:!normalTemp'
    range='101-:!overheatingAlert'
    repeat
  )
)
```

```script
// Difficulty scaling based on player level
Circle(id='enemy'
  range(var='playerLevel'
    range='1-10:easy'
    range='11-25:medium'
    range='26-50:hard'
    range='51-:expert'
    local
    repeat
  )
)
```

```script
// Volume control states
Define(volume=50)
Container(
  range(key='volume'
    range='0-0:muted'
    range='1-33:low'
    range='34-66:medium'
    range='67-100:high'
    default='off'
    repeat
  )
)
```

## key

Listens for keyboard input and triggers actions when a specific key is pressed. Can trigger state changes, prototype creation, or event emission. Sets global variables `$pressedKey` and `$pressedCap` with the pressed key in lowercase and uppercase respectively.

### Parameters for key

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- key / k / text / id (string): the key to listen for (e.g., 'space', 'enter', 'a') - automatically converted to lowercase
- action / then / act (string): action to perform when key is pressed - supports state names, +prototype, or !event
- target / t (string): ID of the target object to apply the action to (default: self)

### Example: key

```script
// Basic key listener with state change
Text(text='Press Space'
  key(k='space' action='activated')
)
```

```script
// Create prototype on key press
Circle(
  key(key='enter' action='+nextProto')
)
```

```script
// Emit event on escape key
Rect(
  key(k='escape' action='!exitMenu')
)
```

```script
// Use pressed key in subsequent actions
Text(text='Press any letter'
  key(k='a' action='!letterPressed')
  update(in='letterPressed' text=$pressedCap)
)
```

## line

Transforms a rectangle into a line connecting two objects or points. Automatically calculates distance, angle, and adjusts the rectangle's height and rotation to visually connect the specified endpoints. Can run continuously to maintain connection as objects move.

### Parameters for line

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- from / start (string): ID of the object to connect from (if omitted, uses first sibling in parent container)
- to / end (string): ID of the object to connect to (if omitted, uses second sibling in parent container)

**Note:** If neither `from` nor `to` are specified, the line will automatically connect the first two sibling objects in the parent container. Set duration to -1 (inf) for continuous updates.

### Example: line

```script
// Basic line between two objects
Circle(id='point1' x=100 y=100 radius=5)
Circle(id='point2' x=300 y=200 radius=5)
Rect(color='white' width=2
  line(from='point1' to='point2' dur=-1)
)
```

```script
// Auto-detect siblings in container
Container(
  Circle(x=50 y=50 radius=10 color='red')
  Circle(x=150 y=100 radius=10 color='blue')
  Rect(width=3 color='yellow'
    line(dur=-1)
  )
)
```

```script
// Dynamic connection following animated objects
Circle(id='mover' x=100 y=100 radius=8
  lerp(x=400 dur=3000 osc inf)
)
Circle(id='anchor' x=200 y=200 radius=8)
Rect(width=2 color='white'
  line(from='anchor' to='mover' dur=-1)
)
```

## pool

Creates a reusable pool of game objects for efficient particle effects and object recycling. Pre-instantiates objects from a prototype definition, stores them in memory, and allows retrieval/return for performance optimization.

### Parameters for pool

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- script / text / proto (string): prototype script or ID to instantiate for pool objects
- size / sz / count (int): number of objects to create in the pool (default: 10)
- id (string): unique identifier for this pool (required for retrieval)
- perFrame / limit / per (int): number of objects to create per frame to avoid performance spikes (default: 10)

**Note:** Pool objects are created gradually over multiple frames to prevent performance issues. Use with particle systems or frequently spawned/destroyed objects.

### Example: pool

```script
// Create a particle pool
Container(
  pool(script='Circle(radius=5 color=red)' size=100 id='particlePool')
)
```

```script
// Create pool from prototype definition
Container(
  pool(script='bullet' size=50 id='bulletPool')
)
```

```script
// Large pool with frame limiting
Container(
  pool(
    script='Explosion()'
    size=200
    id='explosionPool'
    perFrame=5
  )
)
```

## separate

Separates a TextObject's content into individual character, word, or phrase objects using a prototype definition. Each separated element is created as a new object with staggered timing, enabling text animation effects like typewriter, word-by-word reveals, or letter animations.

### Parameters for separate

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- mode / m (string): separation mode - 'char' for characters, 'word' for words, 'phrase' for phrases (default: 'char')
- protoId / proto / prototype / p (string): ID of the prototype to use for creating separated objects (required)
- spacing / space / gap (int): additional spacing between elements in pixels (default: 10)
- interval / int (float): time delay in milliseconds between creating each element (default: 50)
- maxLength / max / maxLen (int): maximum phrase length in characters when mode='phrase' (default: 100)

**Note:** The prototype can access special variables `$p_wait`, `$p_x`, `$p_y`, and `$p_rot` for positioning each element. The element's text arrives as a `text=` override, not as a variable. Includes automatic kerning adjustments for character pairs. See [Prototype Variables](./proto-variables.md#variables-set-by-anims).

### Example: separate

```script
// Character-by-character reveal
Define(charProto='Text(wait=$p_wait x=$p_x y=$p_y size=24 color=white alpha(from=0 to=1 dur=300))')

Text(text='Hello World' x=400 y=300
  separate(mode='char' proto='charProto' interval=50)
)
```

```script
// Word-by-word animation
Define(wordProto='Text(wait=$p_wait x=$p_x y=$p_y size=20 lerp(scale=1.2 dur=200))')

Text(text='Welcome to the game' x=400 y=200
  separate(mode='word' proto='wordProto' interval=150)
)
```

```script
// Phrase separation for subtitles
Define(subtitle='Text(wait=$p_wait x=$p_x y=$p_y size=18 color=yellow alpha(from=0 to=1 dur=400))')

Text(text='This is a long subtitle that will be broken into readable phrases for display.'
  separate(mode='phrase' proto='subtitle' maxLength=40 interval=1000)
)
```

## timeline

Executes a sequence of timed actions including prototype creation, event emission, and variable setting based on a comma-separated timeline string. Useful for choreographed sequences, cutscenes, or synchronized events.

### Parameters for timeline

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- timeline / t / text (string): comma-separated timeline entries in format "time:action"
  - Prototype: "time:prototypeId" (e.g., "500:enemyWave1")
  - Event: "time:eventName:eventData" (e.g., "1000:playerHit:5")
  - Set variable: "time:varName=value" (e.g., "2000:score=100")
  - Set sprite frame: "time:frame=frameNumber" (only for SpriteObject)
- useDeltas / delta / deltas / rel (boolean): if true, times are relative deltas instead of absolute milliseconds (default: false)

### Example: timeline

```script
// Absolute time cutscene
Container(
  timeline(t='500:intro,1500:!showTitle,3000:playerEnter,5000:score=0')
)
```

```script
// Relative time sequence
Container(
  timeline(
    t='500:fadeIn,1000:!ready,2000:!go,1000:startGame'
    useDeltas
  )
)
```

```script
// Sprite animation frames
Sprite(id='character' src='spritesheet.png'
  timeline(t='0:frame=0,100:frame=1,200:frame=2,300:frame=3')
)
```

```script
// Complex event sequence
Container(
  timeline(
    t='0:!gameStart,2000:enemy1,2500:enemy2,5000:bossWarning,6000:boss,10000:!victory'
  )
)
```

## atlas

Loads a CSV atlas file and cuts an ImageObject's source into separate frame images that are stored in the image pool for later use. The CSV file should have columns for name, x, y, width, and height to define sprite frames. See [CSV Data (^)](./csv.md#csv-as-a-data-source-for-other-anims) for how loaded CSV data is structured.

### Parameters for atlas

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- csv / atlas / key / text (string): key name of the CSV data to use for cutting frames

### Example: atlas

```script
// Load CSV atlas data first, then cut frames from image
Image(src='spritesheet.png'
  load('csv/sprites.csv' block)
  atlas('sprites' make='createSprites')
)
```

```script
// Complete example with frame usage
Def(
  Image(id=mainAtlas src='atlas.png'
    load('csv/gameAtlas.csv' block)
    atlas('gameAtlas' make='showFrames')
  )

  _(id=showFrames
    Image(x=-200 src='player_idle')  // Uses frame from atlas
    Image(x=200 src='coin')          // Uses frame from atlas
  )
)

$mainAtlas()
```

## hover

Handles mouse hover interactions on sprite objects with visual feedback through frame changes. Can specify different frames for hover states, mouse down, and normal states. See [animation-recipes.md](./animation-recipes.md#ui--interaction-recipes) for UI interaction patterns.

### Parameters for hover

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- target / t / text (string): ID of target object to apply hover effects to (default: self)
- trueFrame / true (int): frame to display when hovering (default: 0)
- falseFrame / false (int): frame to display when not hovering (default: 0)
- downFrame / down (int): frame to display when mouse is down while hovering (default: same as trueFrame)
- once (boolean): if true, only trigger once then complete animation
- hoverState (string): state to switch the object to while hovered, instead of changing frames; the object returns to its previous state when the mouse leaves. (Not `state=`, which is the [base anim property](./core-anims.md#state) that switches state on completion.)
- downHover / press (string): state to switch to when the mouse is down while hovering (used with hoverState)

### Example: hover

```script
// Basic hover effect changing sprite frames
Sprite(src='button.png' frame=0
  hover(false=0 true=1 down=2)
)
```

```script
// Hover with one-time trigger creating objects
Sprite(src='dice.png' frame=0 scale=0.5
  hover(false=0 true=1 once make='@$flyingDice()')
)
```

```script
// Hover affecting a different target object
Sprite(id=button src='button.png'
  hover(target='otherSprite' false=0 true=1 down=2)
)
```

## waypoint

Bookmarks and returns to places. `save` and `load` keep a most-recent-first list of saved places in localStorage, so a script chain can be resumed on a later visit. `back` walks the `esg.trail` back stack for this browser tab: every top-level script load, replacing `canvas.scene` change and Engine page arrival is recorded there (`+` overlay scenes and `load()` chains are not). `home` clears that stack and goes to the home script.

### Parameters for waypoint

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- save (flag): add the most recently loaded script (or this Engine page) to the front of the saved list
- load (flag): load the first saved place. A place saved under another scripts base opens in `fullscreen.html`; a saved Engine page is reopened
- back (flag): pop the current place off the back stack and travel to the one before it: a `canvas.scene` change for a script under this page's scripts base, `fullscreen.html` for a script under another base, or the Engine page itself (replacing this page in browser history). With nothing to go back to, it goes home
- home (flag): clear the back stack and travel to the home script, by the same rules as `back`. The home script is the one set with [`canvas.home`](./canvas.md), or else the site-wide `scripts/home.txt`. Arriving there makes it the only entry on the back stack
- error (string): prototype to make if the script to load, go back to or go home to isn't found (or, for `load`, nothing was saved)
- clear (flag): clear the canvas before `load` runs the saved script

### Example: waypoint

```script
// Remember this script
_(waypoint(save))

// Resume the last saved script, or show a message
_(waypoint(load clear error=nothing-saved))

// Go back: after A -> B -> C, two backs land on B, then A
_(waypoint(back error=not-found))

// Make menu.txt this tab's home, then go there from anywhere
_(set(canvas.home='menu.txt'))
_(waypoint(home error=not-found))
```

The back stack's depth is the read-only global `esg.trail.length`, set on every arrival before the arriving script runs (1 on the home script after `waypoint(home)`).

### The nav overlay and the home script

`scripts/nav.txt` is a ready-made Back / Home overlay. Add it from any scene with `_(set(canvas.scene='+nav.txt'))`: Home (top right) runs `waypoint(home)`, and Back (top left) runs `waypoint(back)` and is only made when `esg.trail.length` is more than 1. `scripts/home.txt` is the site-wide home script; it lists scripts (opened with `canvas.scene`) and Engine pages (opened with `canvas.page`). `scripts/nav-demo.txt` shows the overlay in use.
