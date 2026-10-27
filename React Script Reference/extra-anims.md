# Extra Anims

Extra anims provide advanced functionality for browser interaction, file operations, and specialized behaviors.

**Note:** All anims inherit [basic anim parameters](./core-anims.md#basic-anim-parameters) (wait, in, out, block, destroy, reset, make, set) which are not repeated in each section below.

## mesh

The `mesh` anim provides peer-to-peer WebRTC communication with multi-peer mesh networking capabilities. Due to its complexity, it has its own dedicated documentation page.

**See:** [mesh documentation](./mesh-anim.md) for complete details on peer-to-peer communication, mesh networking, and state synchronization.

## browse

Opens a URL in a new browser window or tab. Can optionally create a window with custom text content, clear content, or close a previously opened window.

### Parameters for browse

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- path / url (string): URL to open in the browser
- target / t (string): target window name (default: '_blank')
- features (string): window features configuration string
- text / txt / msg / content (string): custom text content to display in the window
- heading / head (string): heading text for the custom content window
- close (boolean): if true, closes a window with the specified target name instead of opening one
- clear / clr (boolean): if true, clears existing content before adding new content

### Example: browse

```script
// Open a URL in a new window
browse(url='https://google.com')
```

```script
// Open a custom window with specific features
browse(url='https://example.com' target='helpWindow' features='width=800,height=600')
```

```script
// Display custom content in a new window
browse(content='Hello from the animation system!' heading='Custom Content' features='width=400,height=300')
```

```script
// Display HTML content from a variable
Define(html='<h1>Hello</h1> from <b>the</b> vars')
browse(content=$html features='width=400,height=400,menubar=no,toolbar=no,location=no')
```

```script
// Close a previously opened window
browse(target='helpWindow' close=true)
```

## separate

Separates text content into individual characters or words, creating multiple objects from a prototype for each separated element. Useful for creating text animation effects where individual parts need different behaviors.

### Parameters for separate

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- proto / prototype (string): ID of the prototype to create for each separated element
- mode (string): separation mode - 'chars' for individual characters, 'word' for words
- interval / int (int): delay in milliseconds between creating each element
- destroy / des (boolean): if true, destroys the original text object after separation

**Prototype variables:** separate sets `$p_x`, `$p_y`, `$p_wait`, and `$p_rot` before it makes each copy. The element's text arrives as a `text=` override. No anim sets `$p_char` or `$p_word`, so `text=$p_char` in the examples below has no effect. See [Prototype Variables](./proto-variables.md#variables-set-by-anims).

### Example: separate

```script
// Separate text into individual characters with animation
Def(
  Text(id=charProto text=$p_char
    move(wait=$p_wait dy=-100 dur=3000 destroy)
  )
)

Text(text='Hello World' y=100
  separate(wait=1000 proto='charProto' mode='chars' interval=200 destroy)
)
```

```script
// Separate into words with different effects
Def(
  Text(id=wordProto text=$p_word
    lerp(rotation=360 dur=2000 block)
    move(thrust=150 dur=4000 destroy)
  )
)

Text(text='Welcome to ESG Scripting'
  separate(proto='wordProto' mode='word' interval=500)
)
```

```script
// Character separation with staggered delays
Def(
  Text(id=flyingChar text=$p_char size=40
    lerp(y=-200 scale=2 dur=1000 ease=out block)
    fade(alpha=0 dur=500 destroy)
  )
)

Text(text='AMAZING!' size=60 y=0
  separate(proto='flyingChar' mode='chars' interval=300 destroy)
)
```

## assert

Assertion testing for object properties. Verifies that object properties match expected values and can trigger events or reports based on the test results.

### Parameters for assert

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- property=value pairs: properties to test with their expected values. An expected value can be a variable: `$name` as the whole value, or `<<name>>` anywhere inside it. Variables are resolved when the assert is created, so inside a prototype `assert(text=<<p_want>>)` checks each copy's own `p_want`. Numbers match when they're within 1e-6 of each other, so float rounding in layout math (`21.19999999999999` vs `y=21.2`) passes.
- report (boolean): if true, logs the assertion result to console
- result (string): event name `X`. Fires `X.success` when every property matched, `X.fail` otherwise. `report` has no effect on it.
- out: plain, like every other anim: fires the name as given when the assert completes, pass or fail. Use `result=` to tell pass from fail.

### Example: assert

```script
// Test object position after movement
Rect(id='testRect'
  lerp(x=200 block)
  assert(x=200 report result='positionVerified')
)
```

```script
// Chain assertions with event triggers
Rect(
  lerp(y=200 block)
  assert(y=200 report result='step1')
  lerp(in='step1.success' x=100 block)
  assert(x=100 report)
)
```

## download

Downloads data as files to the user's computer. Can download text content, variables, or CSV/TSV data with automatic filename generation. See [CSV Data (^)](./csv.md#exporting-csv--download) for how loaded/modified CSV data round-trips through this.

### Parameters for download

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- text (string): direct text content to download
- key (string): variable name containing content to download
- csv (string): CSV data key to download as CSV file
- tsv (string): TSV data key to download as TSV file

### Example: download

```script
// Download direct text content
Text(text='Download Text'
  download(text='Hello World\nThis is a test file')
)
```

```script
// Download variable content
Define(report='Game Statistics:\nScore: 1500\nLevel: 3')
Text(text='Download Report'
  download(key='report')
)
```

```script
// Download CSV data
Text(
  load('gameData.csv' block)
  add(csv='gameData' string='newPlayer,100,level1')
  download(csv='gameData')
)
```

## fence

Creates boundary detection and collision handling for moving objects. Objects can bounce, wrap, or be destroyed when they hit fence boundaries.

### Parameters for fence

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- target / text (string): ID of the fence boundary object (usually a Rect)
- inside (boolean): if true, keeps object inside the fence; if false, keeps object outside
- bounce (boolean): if true, reverses direction when hitting boundary
- wrap (boolean): if true, teleports to opposite side when hitting boundary
- block (boolean): if true, blocks further movement until object leaves boundary

### Example: fence

```script
// Bouncing ball inside rectangle
Circle(
  move(dx=100 dy=50 inf)
  fence(target='boundary' inside bounce)
)
Rect(id='boundary' w=300 h=200 stroke='black')
```

```script
// Wrapping movement at boundaries
Circle(
  move(dx=75 inf)
  fence(target='playArea' inside wrap)
)
```

```script
// Destroy object when it leaves boundary
Circle(
  move(dx=100 inf)
  fence(target='safeZone' inside block)
  lerp(alpha=0 dur=500 destroy)
)
```

## format

Formats text or code strings for display or processing. Takes text content and applies formatting rules to make it more readable or structured.

### Parameters for format

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- key (string): variable name containing the text to format
- result (string): variable name to store the formatted result

### Example: format

```script
// Format code for display
Define(
  rawCode='_(Text(id=proto move(dx=100) lerp(alpha=0)))'

  Text(id=display text=$formatted align=left)
)

Text(
  format(key='rawCode' result='formatted' make='display')
)
```

## pixel

Scans images for pixels matching specific colors and extracts coordinate data, or traces the outline of an image to create polygon shapes. Useful for creating maps, collision detection data, path finding information, or irregular polygons from images. The `csv` output feeds directly into `lerppath`'s `csv` parameter — see [CSV Data (^)](./csv.md#csv-as-a-data-source-for-other-anims).

### Parameters for pixel

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- color / t / text (string): hex color code to scan for (e.g., 'ff0000' for red)
- csv / c (string): CSV data key to store the pixel coordinates
- poly / p (string): variable name to store polygon outline points (automatically copies to clipboard)
- skip / skipPoints (int): skip every N pixels when tracing outline (default: 1)
- startAngle / start / angle (float): starting angle in degrees for outline tracing (default: 0)

### Example: pixel

```script
// Scan image for red pixels and save coordinates
Image(src='map.png'
  load('csv/pixelData.csv' block)
  pixel(color='ff0000' csv='pixelData')
  download(csv='pixelData')
)
```

```script
// Create path data from image
Image(src='pathMap.png'
  pixel(color='00ff00' csv='pathPoints')
  make('createPath')
)
```

```script
// Extract polygon outline from image
Image(src='shape.png'
  pixel(poly='outlineData' skip=2 start=0)
)
// The outline is stored in $outlineData as "x,y x,y x,y..." format
// and automatically copied to clipboard
```

```script
// Create irregular polygon from image outline
Image(src='logo.png'
  pixel(poly='logoShape' skip=3 block)
  make='showShape'
)

Def(
  // Use the extracted outline data for a path animation
  Circle(id=showShape
    path(points=$logoShape dur=5000 inf)
  )
)
```

## pixelate

Creates pixelation effects by converting images into individual pixel objects. Each pixel becomes a separate object that can be animated independently.

### Parameters for pixelate

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- size (int): size of each pixel block (default: 1)
- proto / prototype (string): ID of prototype to create for each pixel
- interval / int (int): delay between creating each pixel object
- destroy / des (boolean): if true, destroys the original image after pixelation

**Prototype variables:** when pixelate uses `proto`, it sets `$p_wait` (the staggered delay) before it makes each pixel. See [Prototype Variables](./proto-variables.md#variables-set-by-anims).

### Example: pixelate

```script
// Basic pixelation effect
Def(
  Rect(id=pixelProto w=5 h=5
    move(dx=random(-100,100) dy=random(-100,100) dur=2000)
    fade(alpha=0 dur=1000 destroy)
  )
)

Image(src='photo.png'
  pixelate(size=5 proto='pixelProto' interval=10 destroy)
)
```

```script
// Animated pixelation with delayed creation
Def(
  Circle(id=dotPixel radius=2
    move(wait=$p_wait dx=random(-300,300) dy=random(-300,300) inf)
    lerp(wait=random(1000,3000) alpha=0 dur=500 destroy)
  )
)

Image(src='texture.png'
  pixelate(in='startEffect' size=8 proto='dotPixel' interval=5)
)
```

## save

Saves data or state information to persistent storage. Can save variables, object states, or game progress for later retrieval.

### Parameters for save

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)

### Example: save

```script
// Basic save operation
Text(text='Save Game'
  save()
)
```

## cookie

Stores and retrieves values using browser localStorage or sessionStorage. Provides persistent data storage that survives browser sessions (localStorage) or temporary storage for the current session (sessionStorage).

### Parameters for cookie

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- session (boolean): if true, uses sessionStorage instead of localStorage
- key=value pairs: data to store in browser storage

### Example: cookie

```script
// Store data in localStorage
Text(
  cookie(userName='John' score=1500 level=3)
)
```

```script
// Store in sessionStorage (temporary)
Text(
  cookie(session gameState='paused' currentLevel=5)
)
```

```script
// Retrieve stored data using filter
Text(
  filter(keyIn='userName' type='cookie' keyOut='savedName')
  update(text='Welcome back $savedName')
)
```

## deck

Card deck operations for creating, shuffling, and managing playing cards. Useful for implementing card games with standard deck management functionality.

### Parameters for deck

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- numCards / cards (int): number of cards in the deck
- startingIndex / start (int): starting index for card numbering
- cardBack / back (string): image source for card backs

### Example: deck

```script
// Create standard 52-card deck
Text(
  deck(cards=52 start=1 back='cardBack.png')
)
```

## diff

Compares two strings and finds differences between them. Useful for text comparison, change detection, or validation purposes.

### Parameters for diff

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- keyIn / key (string): first string variable to compare
- keyIn2 / key2 (string): second string variable to compare
- keyOut (string): variable to store the difference result

### Example: diff

```script
// Compare two text values
Define(
  originalText='Hello World'
  modifiedText='Hello Universe'
)

Text(
  diff(key='originalText' key2='modifiedText' keyOut='changes')
  update(text=$changes)
)
```

## lint

Code validation and linting functionality. Checks code syntax and style according to specified rules.

### Parameters for lint

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)

### Example: lint

```script
// Basic code validation
Text(
  lint()
)
```

## scroll

Scrolling controls for managing viewport and camera movement. Provides smooth scrolling animations and scroll position management.

### Parameters for scroll

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)

### Example: scroll

```script
// Basic scrolling
Text(
  scroll()
)
```

## top

Moves objects to the top layer in the z-order, ensuring they appear above other objects. Useful for bringing UI elements or important objects to the front.

### Parameters for top

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)

### Example: top

```script
// Bring object to front
Text(text='Important Message'
  top()
)
```

## pool

Creates a pool of game object instances from a prototype definition for efficient particle effects and object reuse. Objects are pre-instantiated and stored for later retrieval by ParticleAnim or other systems.

### Parameters for pool

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- script / s / proto (string): prototype script to instantiate for each pooled object
- size / sz / count (int): number of instances to pre-create in the pool (default: 10)
- id (string): unique pool identifier for retrieval by ParticleAnim

### Example: pool

```script
// Create a pool of 100 red circles with movement animations
_(
  pool(script='Circle(radius=5 color=red move(dx=~-100<100 dy=~-100<100 dur=~3000<5000 des))'
       size=100
       id='particlePool')
)
```

```script
// Create a pool of bullet objects
_(
  pool(script='Circle(radius=3 color=yellow)'
       size=50
       id='bulletPool')
)
```

```script
// Pool with complex animation behaviors
_(
  pool(script='Rect(w=10 h=10 color=blue lerp(rotation=360 dur=2000 block) fade(alpha=0 des))'
       size=200
       id='effectPool')
)
```

## particle

Uses an object pool to emit particles/objects into the scene at specified intervals. Objects are automatically returned to the pool when they are destroyed, enabling efficient particle effects.

### Parameters for particle

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- pool / p / poolId (string): ID of the pool to draw objects from
- count / cnt (int): number of times to emit particles (default: 1)
- interval / int (int): delay in milliseconds between emissions (default: 1000)
- emit / emitCount (int): number of particles to emit each time (default: 1)
- script / s / anim (string): script to run on each emitted particle (for additional behavior)
- infinity / inf / infinite (boolean): if true, emit particles indefinitely (sets count to -1)

### Example: particle

```script
// Basic particle emission with finite count
_(
  pool(script='Circle(radius=5 color=red move(dx=~-100<100 dy=~-100<100 dur=~3000<5000 des))'
       size=300
       id='particlePool')

  particle(wait=2000
           pool='particlePool'
           count=10000
           interval=100
           emit=3)
)
```

```script
// Infinite bullet emission with velocity script
_(
  pool(script='Circle(radius=3 color=yellow)'
       size=50
       id='bulletPool')

  particle(pool='bulletPool'
           count=1
           interval=1000
           script='move(vx=5 vy=0 inf)'
           infinity)
)
```

```script
// Controlled burst emission from an emitter object
Circle(id='emitter' x=0 y=0
  particle(pool='particlePool'
           count=5
           interval=200
           emit=10)
)
```

```script
// Multiple particle systems with different behaviors
_(
  pool(script='Circle(radius=8 color=orange move(thrust=~50<150 dur=2000 des))'
       size=100
       id='explosionPool')

  pool(script='Rect(w=3 h=3 color=white move(dy=100 dur=1000 des))'
       size=50
       id='sparkPool')

  // Explosion particles
  particle(pool='explosionPool'
           count=1
           interval=0
           emit=20)

  // Continuous sparks
  particle(pool='sparkPool'
           interval=50
           emit=2
           infinity)
)
```

## collide

Registers an object with the collision detection system. Objects in the same group are checked for collisions automatically. When a collision is detected between two objects with collide anims, both anims complete (unless reset is true).

### Parameters for collide

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- group / g (string): collision group ID (default: 'a')
- hits / hit (string): which group this object collides with (default: same as group)
- bw / boundsWidth (int): custom collision bounds width (default: object width)
- bh / boundsHeight (int): custom collision bounds height (default: object height)
- bx / offx / boundsx (int): horizontal offset for collision bounds (default: 0)
- by / offy / boundsy (int): vertical offset for collision bounds (default: 0)

### Example: collide

```script
// Basic collision between two objects
Rect(id='player' color='blue'
  collide(group='a' des)
)

Circle(id='enemy' color='red' x=-400
  collide(group='a' des)
  move(dx=100 inf)
)
```

```script
// Collision with custom bounds
Rect(w=100 h=100
  collide(group='bullets' bw=50 bh=50)
  move(dx=200 inf)
)
```

```script
// Different collision groups
Circle(color='green'
  collide(group='player' hits='enemies')
)

Circle(color='red' x=-300
  collide(group='enemies' hits='player')
  move(dx=50 inf)
)
```

## flip

Toggles object properties between multiple states when clicked. Can flip text content, sprite frames, image sources, or colors. The animation cycles through a list of states on each click event.

### Parameters for flip

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- faceUp / up / front (string): first state value
- faceDown / down / back (string): second state value
- list / seq / text (string): comma-separated list of states to cycle through
- start / index (int): starting index in the state list (default: 0)

### Example: flip

```script
// Flip text between two values
Text(text='Show Answer'
  flip(faceUp='Show Answer' faceDown='Paris')
)
```

```script
// Flip through multiple states
Text(text='Red'
  flip(list='Red,Green,Blue')
)
```

```script
// Flip sprite frames
Sprite(src='cards' frame=0
  flip(up='0' down='1')
)
```

```script
// Flip image sources
Image(src='card_back.png'
  flip(up='card_back.png' down='card_front.png')
)
```

## follow

Makes an object follow a target object while maintaining a specified distance range. Uses damping for smooth, natural-looking movement. Continues indefinitely unless a duration is specified.

### Parameters for follow

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- target / t / to (string): ID of the object to follow
- follower / f / from (string): ID of the object that follows (default: current object)
- min / mindist (int): minimum distance to maintain in pixels (default: 0)
- max / maxdist (int): maximum distance to maintain in pixels (default: unlimited)
- damping / damp / d / smooth (float): damping factor 0-1, higher = slower movement (default: 0.1)

### Example: follow

```script
// Basic following behavior
Circle(id='leader' color='red'
  move(dx=100 dy=50 inf)
)

Circle(id='follower' color='blue' x=-100
  follow(target='leader' max=200 damping=0.15)
)
```

```script
// Maintain minimum distance
Circle(id='player'
  follow(target='enemy' min=100 max=300)
)
```

```script
// Smooth camera follow
Text(id='player' text='Player'
  move(dx=50 inf)
)

Empty(id='camera'
  follow(target='player' damping=0.05 inf)
)
```

## array

Creates a grid of objects arranged in rows and columns. Uses a prototype to generate each object and positions them automatically with specified spacing. Only works with EmptyObject containers.

### Parameters for array

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- rows / r / height (int): number of rows in the grid (default: 1)
- cols / c / columns / width (int): number of columns in the grid (default: 1)
- spacingX / spaceX / sx / gapX (int): horizontal spacing between objects (default: 10)
- spacingY / spaceY / sy / gapY (int): vertical spacing between objects (default: 10)
- spacing / space / gap (int): sets both spacingX and spacingY
- proto / prototype / p / template (string): prototype script to create each object

### Example: array

```script
// Create a grid of circles
Empty(
  array(rows=5 cols=5 spacing=50 proto='Circle(radius=10 color=red)')
)
```

```script
// Grid of text objects
Empty(
  array(rows=3 cols=4 spacingX=100 spacingY=80 proto='Text(text="Cell" size=20)')
)
```

```script
// Interactive grid with animations
Def(
  Circle(id=cell radius=15 color=blue
    hover(scale=1.5)
  )
)

Empty(
  array(rows=8 cols=8 spacing=40 proto='$cell')
)
```

## collision

Central collision detection system that monitors objects registered through the `collide` anim. Continuously checks for collisions between objects in registered groups. This anim should be created once (typically on an empty object) to manage all collision detection.

### Parameters for collision

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- group / g (string): collision group ID to monitor (default: 'a')

### Example: collision

```script
// Create collision system for group 'a'
_(id='collSys'
  collision(group='a')
)

Rect(color='red'
  collide(group='a' des)
)

Circle(color='green' x=-400
  collide(group='a' des)
  move(dx=100 inf)
)
```

## dictionary

Looks up words in a dictionary and executes actions based on whether the word exists. Can also perform crossword-style searches in grids of TextObjects. The dictionary is loaded from dictionary-01.zip containing word list text files.

### Parameters for dictionary

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- word / w (string): word to look up in dictionary
- true / found / yes (string): action when word is found (state/prototype/event)
- false / notfound / no (string): action when word is not found
- target / t (string): target object ID for actions
- array / arr / grid (string): EmptyObject ID for crossword search mode
- min / minCross / minimum (int): minimum word length for crossword search (default: 3)

### Example: dictionary

```script
// Check if word exists
Text(
  dictionary(word='hello' true='+Text(text="Valid!")' false='+Text(text="Invalid")')
)
```

```script
// Crossword search in grid
Empty(id='letterGrid'
  array(rows=5 cols=5 proto='Text(text="A")')
  dictionary(array='letterGrid' min=4)
)
// Results stored in $crosswords variable
```

## keyboard

Listens for arrow key presses (or custom keys) and controls a MoveAnim in the same object. Provides smooth keyboard-based movement with normalized diagonal movement.

### Parameters for keyboard

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- speed / spd / velocity / vel (int): movement speed in pixels per second (default: 100)
- up / upKey (string): key for upward movement (default: 'arrowup')
- down / downKey (string): key for downward movement (default: 'arrowdown')
- left / leftKey (string): key for leftward movement (default: 'arrowleft')
- right / rightKey (string): key for rightward movement (default: 'arrowright')

### Example: keyboard

```script
// Basic arrow key control
Rect(color='blue'
  keyboard(speed=200)
  move(inf)
)
```

```script
// WASD controls
Circle(color='green'
  keyboard(speed=150 up='w' down='s' left='a' right='d')
  move(inf)
)
```

## keyedit

Listens for alphabetic key presses and manages an editable string. Backspace removes characters, Enter submits. The string is stored in a global variable accessible to other objects.

### Parameters for keyedit

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- maxLength / max / limit / len (int): maximum string length (default: 100)
- key / keyOut / var / k (string): global variable name to store the string (default: 'editText')
- submitEvent / submit (string): event to emit on Enter press (default: 'submit.edit')

### Example: keyedit

```script
// Basic text editing
Text(
  keyedit(maxLength=20 key='playerName')
  update(text=$playerName inf)
)
```

```script
// With submit event
Text(
  keyedit(key='answer' submit='checkAnswer')
)

Text(
  update(in='checkAnswer' text='You entered: $answer')
)
```

## ladder

Builds a word ladder from a start word to an end word using dictionary validation. Uses breadth-first search to find the shortest path where each step changes exactly one letter. If no end word is specified, finds the longest possible ladder.

### Parameters for ladder

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- start / from / begin (string): starting word (use 'random4' for random 4-letter word)
- end / to / finish (string): target word (optional)
- key / output / store / k (string): global variable to store result (default: 'ladder')
- maxSteps / limit / max (int): maximum ladder length (default: 10)

### Example: ladder

```script
// Build ladder from cat to dog
_(
  ladder(start='cat' end='dog' key='result')
)

Text(
  update(text=$result)
)
```

```script
// Find longest ladder from a word
_(
  ladder(start='cold' maxSteps=15 key='longLadder')
)
```

```script
// Random word pair
_(
  ladder(start='random4' key='randomLadder')
)
```

## look

Rotates an object to look at a target object using smooth dampening. Continues indefinitely unless a duration is specified.

### Parameters for look

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- target / t / text (string): ID of object to look at
- dampen / damp / d (float): dampening factor for smooth rotation (default: 0.1)

### Example: look

```script
// Arrow points at moving target
Circle(id='target'
  move(dx=100 dy=50 inf)
)

Polygon(id='arrow' points='0,-20 30,0 0,20'
  look(target='target' dampen=0.15 inf)
)
```

```script
// Turret tracks player
Rect(id='turret'
  look(target='player' inf)
)
```

## remove

Removes rows from CSV/TSV data by matching a key value or index. Useful for removing entries from data tables. See [CSV Data (^)](./csv.md#removing-rows--remove) for how this interacts with `^` lookups and `download()`.

### Parameters for remove

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- csv (string): CSV data key to remove row from
- tsv (string): TSV data key to remove row from
- key (string): key value to match in first column
- index / row (int): row index to remove (1-based)

### Example: remove

```script
// Remove row by key
Text(
  load('players.csv' block)
  remove(csv='players' key='player1')
)
```

```script
// Remove row by index
Text(
  remove(csv='scores' index=3)
  download(csv='scores')
)
```

## select

Toggles between selected/unselected states with custom animation scripts. Executes 'on' script when selected and 'off' script when unselected. Responds to click events on the object.

### Parameters for select

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- on / selected / active (string): script to run when selected
- off / unselected / inactive (string): script to run when unselected

### Example: select

```script
// Highlight on selection
Text(text='Option A'
  select(on='lerp(color=blue dur=200)' off='lerp(color=gray dur=200)')
)
```

```script
// Scale effect
Circle(radius=40
  select(on='lerp(radius=50 dur=150)' off='lerp(radius=40 dur=150)')
)
```

## swap

Enables swapping positions of two objects in a grid when both are selected. Works with objects that have the `select` anim. Listens for select/deselect events globally.

### Parameters for swap

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- dur / duration (int): animation duration for the swap movement (default: 250)

### Example: swap

```script
// Enable swapping for grid
_(
  swap(dur=300)
)

Def(
  Circle(id=cell
    select(on='lerp(scale=1.2)' off='lerp(scale=1)')
  )
)

Empty(
  array(rows=3 cols=3 proto='$cell')
)
```

## jumble

Creates a word jumble puzzle by splitting text into words, randomizing their order, and placing them in a container. Listens for change events and checks if the order matches the original sentence.

### Parameters for jumble

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- text / t / sentence / words (string): original sentence to jumble
- target / tgt / container / parent (string): EmptyObject container ID
- proto / prototype / p / template (string): prototype script for each word
- changed / change / onchange / update (string): event to listen for order changes
- correct / success / oncorrect / win (string): event to emit when correct order achieved

### Example: jumble

```script
// Word jumble puzzle
Def(
  Text(id=wordBlock text=$p_word
    // draggable logic here
  )
)

_(
  jumble(text='the quick brown fox'
         target='wordContainer'
         proto='$wordBlock'
         changed='reorder'
         correct='solved')
)

Empty(id='wordContainer')
```

## spline

Draws smooth Bezier curves and splines on Canvas objects. Supports quadratic, cubic Bezier, and Catmull-Rom splines with progressive drawing animations and object-following modes.

**Note:** Coordinates are relative to canvas center (0,0 = center). Must be used on a Canvas object.

### Parameters for spline

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- type / t / curve (string): curve type - 'quadratic', 'cubic', or 'catmull' (default: 'cubic')
- points / p / controls / pts (string): control points as comma-separated x,y pairs or object IDs
- mode / m (string): rendering mode - 'path' (static), 'progress' (animated drawing), or 'follow' (object following) (default: 'path')
- color / c / stroke (string): stroke color (default: 'black')
- width / w / thickness (int): stroke width in pixels (default: 2)
- cap / lineCap (string): line cap style - 'butt', 'round', or 'square' (default: 'round')
- join / lineJoin (string): line join style - 'miter', 'round', or 'bevel' (default: 'round')
- progress / prog / draw (float): drawing progress 0-1 for progress mode (animated automatically with duration)
- arrowStart / startArrow (boolean): draw arrow at start of path
- arrowEnd / endArrow / arrow (boolean): draw arrow at end of path
- arrowSize / arrowWidth (int): arrow head size (default: 10)
- target / follow (string): object ID to position along path in follow mode
- offset / pos / position (float): position 0-1 along path for follow mode
- tension (float): tension for Catmull-Rom splines (default: 0.5)

### Example: spline

```script
// Simple cubic Bezier curve
Canvas(id='drawing' w=800 h=600
  spline(type='cubic' points='-200,-100,0,-150,200,100,300,0' color='blue' width=3)
)
Image(src=drawing)
```

```script
// Progressive drawing animation
Canvas(id='drawing' w=800 h=600
  spline(type='catmull' points='-100,0,0,-50,100,50,200,0'
    mode='progress' color='#22d3ee' width=4 arrowEnd dur=2500)
)
Image(src=drawing)
```

```script
// Multiple curves with different timings
Canvas(id='drawing' w=800 h=600
  // Fast draw with arrow
  spline(type='cubic' points='-250,-150,0,-200,100,-100,250,-150'
    mode='progress' color='#fbbf24' width=3 arrowEnd dur=1500)

  // Medium speed with both arrows
  spline(type='catmull' points='-200,0,-100,50,0,-20,100,60,200,0'
    mode='progress' color='#22d3ee' width=4 arrowStart arrowEnd arrowSize=12 dur=2500)

  // Background static curve
  spline(type='catmull' points='-300,-200,-100,-180,100,-220,300,-200'
    color='#475569' width=1 dur=0)
)
Image(src=drawing)
```

```script
// Object following curve path
Circle(id='dot' radius=5 color='red')

Canvas(id='drawing' w=800 h=600
  spline(type='cubic' points='-200,0,0,-100,200,0'
    mode='follow' target='dot' color='gray' width=2 inf)
)
Image(src=drawing)
```

## search

Searches for script files in `public/scripts/` matching a keyword and displays results as a clickable menu. Uses the manifest.txt file for fast keyword-based file discovery.

### Parameters for search

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- match / keyword / search / find / m (string): keyword to search for in filenames (case-insensitive)
- menu / prototype / proto / id (string): ID of the menu prototype to create for displaying results
- limit / max / count / l (int): maximum number of search results to display (default: 10)

### Example: search

```script
// Search for physics-related scripts
_(search(match='physics' menu='search-results' limit=10))
```

```script
// Search for sample files with custom limit
_(search(keyword='sample' menu='results-menu' max=20))
```

```script
// Find all scripts matching a topic
_(search(find='llm' proto='ai-menu'))
```

## textfx

Applies animated text effects to TextObjects. Supports typewriter, scramble, wave, rainbow, and scale effects for creative typography. For per-character effects (wave, rainbow, scale), separates text into individual character objects using a prototype pattern.

**Note:** Per-character effects (wave, rainbow, scale) require a `protoId` parameter to create individual character objects. textfx sets `$p_x` and `$p_y` to each character's center before it makes the copy. The character arrives as a `text=` override. See [Prototype Variables](./proto-variables.md#variables-set-by-anims).

### Parameters for textfx

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- effect / fx / type (string): effect type - 'typewriter', 'scramble', 'wave', 'rainbow', or 'scale' (default: 'typewriter')
- speed / spd (int): effect speed in milliseconds between updates (default: 50)
- amplitude / amp / height (int): vertical displacement for wave effect (default: 10)
- frequency / freq (float): oscillation frequency for wave effect (default: 0.5)
- protoId / proto / prototype / p (string): prototype ID for per-character effects (required for wave, rainbow, scale)
- interval / int / delay (float): delay between character creation for staggered effects (default: 0)
- scaleMin / smin / minscale (float): minimum scale for scale effect (default: 0.5)
- scaleMax / smax / maxscale (float): maximum scale for scale effect (default: 1.5)

### Example: textfx

```script
// Typewriter effect
Text(text='Hello World' x=0 y=-100
  textfx(effect='typewriter' speed=100)
)
```

```script
// Scramble effect with fast reveal
Text(text='DECRYPTING...' x=0 y=0
  textfx(effect='scramble' speed=30)
)
```

```script
// Wave effect with character prototype
Def(
  Text(id=waveChar text=$p_char size=40 color='#22d3ee')
)

Text(text='WAVE MOTION' x=0 y=-50
  textfx(effect='wave' proto='waveChar' amplitude=15 frequency=0.8 inf)
)
```

```script
// Rainbow effect with infinite duration
Def(
  Text(id=rainbowChar text=$p_char size=50 font='Arial Black')
)

Text(text='RAINBOW' x=0 y=0
  textfx(effect='rainbow' proto='rainbowChar' inf)
)
```

```script
// Pulsing scale effect
Def(
  Text(id=pulseChar text=$p_char size=60 color='#fbbf24')
)

Text(text='PULSE' x=0 y=100
  textfx(effect='scale' proto='pulseChar' smin=0.7 smax=1.3 freq=1.5 inf)
)
```

```script
// Staggered wave with interval
Def(
  Text(id=staggerChar text=$p_char size=45 color='#a78bfa')
)

Text(text='STAGGERED WAVE' x=0 y=-100
  textfx(effect='wave' proto='staggerChar' interval=100 amplitude=20 inf)
)
```

## math

Evaluates mathematical expressions and updates global variables. Uses the MathParser utility to handle basic arithmetic, variable assignment, increment/decrement, and parentheses for grouping.

### Parameters for math

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- equation / eq / text / e (string): The mathematical equation to evaluate

### Example: math

```script
// Basic arithmetic assignment
_( math(eq='score = (timer + 10) * 100') )
```

```script
// Increment variable
_( math(eq='points++') )
```

```script
// Decrement variable
_( math(eq='--score') )
```

```script
// Calculate percentage
_( math(eq='percent = xp * 0.5') )
```

```script
// Complex calculation with multiple operations
_( math(eq='finalScore = (points * multiplier) + bonus - penalty') )
```

## screenshot

Captures a screenshot of an EmptyObject's bounds and stores it as a data URL for download. The screenshot is saved to a global variable that can be accessed by other animations.

### Parameters for screenshot

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- target / id / obj (string): ID of the target EmptyObject to capture (optional - uses displayObject if not specified)
- format / type / fmt (string): Image format - 'png' or 'jpeg' (default: 'png')
- quality / q (float): JPEG quality 0-1, only applies when format is 'jpeg' (default: 0.92)
- key / k (string): Global variable key to store the screenshot data URL (default: SCREENSHOT_DATA constant)

### Example: screenshot

```script
// Capture an EmptyObject as PNG
_( Empty(id='mybox' x=0 y=0 w=200 h=200 keep)
   Text(text='Hello World!' x=0 y=0)
   Circle(x=50 y=50 radius=20 color='red')
   screenshot(format='png')
)
```

```script
// Capture as JPEG with quality setting
_( Empty(id='photo' x=100 y=100 w=400 h=300 keep)
   Image(path='photo.jpg' x=0 y=0)
   screenshot(format='jpeg' quality=0.85)
)
```

```script
// Capture to custom variable key
_( Empty(id='scene' w=500 h=500)
   Text(text='Scene Content')
   screenshot(key='myScreenshot')
)
```

```script
// Capture specific target by ID
_( Empty(id='targetBox' x=200 y=200 w=300 h=300 keep)
   Rect(w=100 h=100 color='blue')
)
_( screenshot(target='targetBox' format='png') )
```

## timer

Emits a global event at specified time intervals using high-precision timing from GameLoop.currentTime. Accurate for clocks and precise timing requirements.

### Parameters for timer

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- interval / i / int / period (float): Time interval in milliseconds between events (default: 1000)
- event / evt / e / name (string): Name of the event to emit (default: 'timer.secs')
- once (boolean): If true, emits only once after interval, otherwise continuous (default: false)

### Example: timer

```script
// Emit event every second
_( timer(interval=1000 event='tick') )
```

```script
// Half-second heartbeat
_( timer(interval=500 event='heartbeat') )
```

```script
// One-time delayed event
_( timer(interval=2000 event='delayed' once) )
```

```script
// Clock that updates text every second
_( timer(interval=1000 event='clockTick') )
Text(id='clock' text='00:00'
  listen(event='clockTick' make='updateTime')
)
```

```script
// Countdown timer with animation
Define(counter=10)
_( timer(interval=1000 event='countdown') )
Text(text=$counter
  listen(event='countdown'
    add(var='counter' amount=-1)
    update(text=$counter)
    compare(var='counter' op='<=' value=0 make='gameOver')
  )
)
```

## gradient

Applies linear or radial color gradients to game objects. Gradients can use transparency (rgba) for fade effects and glass-like appearances.

### Parameters for gradient

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- type / t (string): gradient type - 'linear' or 'radial' (default: 'linear')
- stops / colors / c (string): color stops in format "color,position;color,position" (e.g., "red,0;yellow,0.5;green,1"). Each color is resolved at render time, so variable references (`$global`, `%object`, `^csv`, `&json`) work in place of a literal color.
- angle / a / rotation / rot (int): angle in degrees for linear gradient (default: 0)
- x1 / y1 / x2 / y2 (int): explicit linear gradient coordinates (object-relative)
- cx / centerX (int): radial gradient center X (default: 0)
- cy / centerY (int): radial gradient center Y (default: 0)
- r / radius (int): radial gradient outer radius (default: max(width, height)/2)
- r0 / innerRadius (int): radial gradient inner radius (default: 0)

### Example: gradient

```script
// Linear gradient with angle
Rect(x=-220 y=-120 w=150 h=150
  gradient(type='linear' angle=45 stops='red,0;yellow,0.5;blue,1')
)
```

```script
// Radial gradient
Circle(x=80 y=-120 radius=100
  gradient(type='radial' stops='white,0;blue,0.5;black,1')
)
```

```script
// Fade to transparent effect
Rect(x=-220 y=-120 w=150 h=150 color='blue'
  gradient(type='linear' angle=90 stops='rgba(255,255,255,1),0;rgba(255,255,255,0),1')
)
```

```script
// Glass effect with transparency
Rect(w=150 h=150
  gradient(type='linear' angle=45
    stops='rgba(255,255,255,0.8),0;rgba(200,200,255,0.3),0.5;rgba(255,255,255,0.8),1')
)
```

```script
// Transparent center radial
Circle(radius=100
  gradient(type='radial'
    stops='rgba(0,0,0,0),0;rgba(255,0,0,0.5),0.5;rgba(255,0,0,1),1')
)
```

```script
// Color stops resolved from variables at render time
Define(startColor=red endColor=blue)

Rect(w=150 h=150
  gradient(type='linear' angle=45 stops='$startColor,0;$endColor,1')
)
```

## Audio Detection Anims

The audio detection system provides sophisticated real-time and pre-computed audio analysis capabilities. The architecture uses a centralized **SongAnim** to manage playback, while specialized detection anims (**amplitude**, **beat**, **isolate**, **spectrum**, **tempo**, **changes**) perform analysis. The **DetectAnim** consumes pre-computed events and emits them during playback, enabling audio-reactive behaviors.

### Workflow

1. **song** - Loads audio file and manages playback
2. **Detection anims** (amplitude/beat/isolate/etc.) - Register with song, analyze audio
3. **detect** - Retrieves pre-computed events and emits them during playback
4. **Event listeners** - Use `in=` or `listen()` to react to emitted events

### song

Centralized audio playback manager that coordinates with detection anims. Loads audio files, waits for all registered detection anims to complete pre-computation, then starts playback.

#### Parameters for song

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- file / src / path (string): Audio file path to load
- event / evt / e (string): Global event name to listen for file path
- volume / vol (float): Playback volume 0-1 (default: 1.0)
- loop (boolean): Whether to loop playback (default: false)
- mute / muteKey (string): Global variable key to check for mute state
- start / startTime (float): Time in milliseconds to start playback (default: 0)
- stop / stopTime (float): Time in milliseconds to stop playback (default: -1 = play to end)

#### Events fired

- `song.ready` - When all detection anims are ready and playback starts
- `song.started` - When playback actually begins
- `song.ended` - When playback completes (non-looping)

#### Example: song

```script
// Basic song playback
_(id=song1
  song(file='music.mp3')
)
```

```script
// Song with detection anims - waits for pre-computation before playing
_(id=song1
  song(file='music.mp3' loop)
  tempo(song=song1)
  amplitude(song=song1 threshold=0.7)
  detect(song=song1 type=tempo event=mybeat)
)
```

```script
// Song with file picker
_(id=song1
  anim(in=openAudio wait=500)
  song(evt=openAudio volume=0.8)
  beat(song=song1)
  detect(song=song1 type=beat)
)

Text(text='Choose File'
  picker(evt=click emit=openAudio accept='.mp3;.ogg')
)
```

### amplitude

Pre-computes amplitude peak events from audio analysis. Detects when audio amplitude crosses a threshold and reaches a peak (when amplitude starts decreasing). Stores events in DetectionDataRegistry for DetectAnim to consume.

#### Parameters for amplitude

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- song / songId / id (string): Song ID reference (required)
- threshold / thresh / t (float): Amplitude threshold 0-1, peaks must exceed this level (default: 0.5)
- sensitivity / sens (float): Sensitivity multiplier (default: 1.0)

#### Events stored

- `amplitude.trigger` - Peak events when amplitude crosses threshold (use with detect)

#### Example: amplitude

```script
// Detect amplitude peaks
_(id=song1
  song(evt=openAudio)
  amplitude(song=song1 threshold=0.7)
  detect(song=song1 type=amplitude event=peak)
  make(in=peak proto='visualEffect' reset)
)
```

```script
// Low sensitivity for only strong peaks
_(id=song1
  song(file='bass.mp3')
  amplitude(song=song1 threshold=0.8 sensitivity=0.5)
  detect(song=song1 type=amplitude)
)
```

### beat

Analyzes audio and pre-computes beat events using energy-based beat detection algorithm. Finds beat candidates before playback and stores them for DetectAnim to emit during playback.

#### Parameters for beat

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- song / songId / id (string): Song ID reference (required)
- threshold / thresh (float): Beat detection threshold (default: from base class)
- sensitivity / sens (float): Sensitivity multiplier (default: 1.0)

#### Events stored

- `beat.detected` - Beat events with beat number (use with detect)

#### Example: beat

```script
Def(
  Circle(id=beatPulse color=#3f1 r=15
    lerp(w=300 y=200 dur=500 ease=in block)
    move(dy=100 dur=5000 des)
  )
)

_(id=song1
  song(evt=openAudio)
  beat(song=song1 threshold=0.2)
  detect(song=song1 type=beat event=pulse)
  make(in=pulse "beatPulse" reset)
)
```

### detect

Retrieves precomputed detection events from DetectionDataRegistry and emits them at the correct times during playback. Multiple DetectAnim instances can reference the same precomputed data with different event names.

#### Parameters for detect

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- song / songId / id (string): Song ID to get playback data from (required)
- type / detectionType / kind (string): Detection type to retrieve (tempo, amplitude, beat, changes, etc.) (required)
- event / eventName / emit (string): Optional custom event name to emit (default: uses detection type's default event ID)

#### Example: detect

```script
// Detect tempo events
_(id=song1
  song(file='music.mp3')
  tempo(song=song1)
  detect(song=song1 type=tempo)
  make(in=tempo.moment proto='kick' reset)
)
```

```script
// Multiple detect instances sharing same data
_(id=song1
  song(file='music.mp3')
  amplitude(song=song1 threshold=0.7)
  detect(song=song1 type=amplitude event=bass)
  detect(song=song1 type=amplitude event=visualPulse)
)

_(make(in=bass proto='bassKick' reset))
_(make(in=visualPulse proto='screenFlash' reset))
```

```script
// Detect beat and amplitude together
_(id=song1
  song(evt=openAudio)
  beat(song=song1)
  amplitude(song=song1 threshold=0.5)
  detect(song=song1 type=beat event=mybeat)
  detect(song=song1 type=amplitude event=mypeak)
)
```

### isolate

Performs real-time frequency-based component isolation during playback. Uses FFT analysis to detect specific frequency ranges (kick drum, bass, snare, cymbals, etc.) and emits events when energy exceeds threshold.

**Note:** Unlike tempo/amplitude/beat, isolate requires real-time FFT analysis and cannot pre-compute events.

#### Parameters for isolate

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- song / songId / id (string): Song ID reference (required)
- component / comp / preset / type (string): Frequency preset name (default: 'bass')
  - Presets: `bass` (20-250Hz), `kick` (40-120Hz), `snare` (150-250Hz), `tom` (80-500Hz), `cymbal` (5000-20000Hz), `hihat` (6000-16000Hz), `vocal` (300-3400Hz), `guitar` (80-1200Hz), `piano` (27-4200Hz), `sub` (20-60Hz), `mid` (250-2000Hz), `high` (2000-20000Hz)
- min / minFrequency / low (float): Custom minimum frequency in Hz (overrides preset)
- max / maxFrequency / high (float): Custom maximum frequency in Hz (overrides preset)
- threshold / thresh / level (float): Energy threshold for detection (default: 100)
- minTime / minInterval / cooldown (float): Minimum milliseconds between events (default: 150)
- sensitivity / sens (float): Sensitivity multiplier (default: 1.0)

#### Events fired

- `isolate.{component}` - When isolated component exceeds threshold (includes intensity 0-10)

#### Example: isolate

```script
// Detect kick drum hits
_(id=song1
  song(file='drums.mp3')
  isolate(song=song1 component=kick)
  make(in=isolate.kick proto='kickVisual' reset)
)
```

```script
// Multiple component isolation
_(id=song1
  song(file='music.mp3')
  isolate(song=song1 component=kick threshold=120)
  isolate(song=song1 component=snare threshold=100)
  isolate(song=song1 component=cymbal threshold=80)
)

_(make(in=isolate.kick proto='kickEffect' reset))
_(make(in=isolate.snare proto='snareEffect' reset))
_(make(in=isolate.cymbal proto='cymbalEffect' reset))
```

```script
// Custom frequency range for sub-bass
_(id=song1
  song(file='bass.mp3')
  isolate(song=song1 min=20 max=80 threshold=150 minTime=200)
  make(in=isolate.bass proto='subBassWave' reset)
)
```

### spectrum

Performs real-time frequency spectrum analysis during playback using FFT. Emits events when any frequency bins exceed the threshold.

**Note:** Requires real-time FFT analysis and cannot pre-compute events.

#### Parameters for spectrum

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- song / songId / id (string): Song ID reference (required)
- threshold / thresh / level (float): Frequency energy level to trigger events (default: 100)
- minTime / minInterval / cooldown (float): Minimum milliseconds between events (default: 150)
- sensitivity / sens (float): Sensitivity multiplier (default: 1.0)

#### Events fired

- `spectrum.threshold` - When spectrum energy crosses threshold (includes count of crossed frequencies)

#### Example: spectrum

```script
// Spectrum-reactive visuals
_(id=song1
  song(file='music.mp3')
  spectrum(song=song1 threshold=120 minTime=100)
  make(in=spectrum.threshold proto='spectrumBurst' reset)
)
```

```script
// High sensitivity spectrum detection
_(id=song1
  song(file='electronic.mp3')
  spectrum(song=song1 threshold=80 sensitivity=1.5)
  listen(event='spectrum.threshold'
    log(msg='Spectrum event detected')
  )
)
```