# Anims

Anims perform specific actions, usually affecting the [object](./objects.md) they are attached to. All anims inherit the capabilities of the base anim in addition to their specific function. Multiple anims can be attached to a display object to give it their combined capabilities.

## Animation Categories

The animation system is organized into four main categories:

### [Core Anims](./core-anims.md)
Fundamental animations that provide basic object manipulation and control:
- `anim` / `listen` - Base animation class with core functionality
- `anchor` - Sets anchor points for objects
- `destroy` - Destroys objects
- `fetch` - Fetches data from URLs
- `graph` - Graph-based animations for data visualization
- `lerp` / `fade` / `tween` - Smooth property transitions
- `lerppath` - Animates objects along paths
- `load` - Loads and executes script files
- `local` - Creates local scope for variables
- `make` - Creates objects from prototypes
- `move` - Moves objects with velocity
- `rotate` - Rotates objects
- `set` - Sets variables
- `update` - Updates object properties

### [Utility Anims](./util-anims.md)
Utility functions for logic control and data manipulation:
- `add` / `inc` - Mathematical operations and increments
- `arrange` - Arranges child objects in layouts
- `atlas` - Handles sprite atlas operations
- `audio` - Audio playback
- `call` - Function calls
- `child` - Child object operations and management
- `compare` - Conditional logic and comparisons
- `dovetail` - Synchronizes multiple animations
- `filter` / `copy` - Data filtering and copying
- `hover` - Handles mouse hover interactions
- `if` - Conditional logic
- `key` - Key/value operations
- `line` - Line operations and rendering
- `log` - Logging and debugging
- `mult` - Multiplication operations
- `pool` - Object pooling
- `preload` - Asset preloading
- `range` - Range operations and iterations
- `report` - Status reporting
- `separate` - Text separation into characters/words
- `switch` - Switch/case conditional logic
- `timeline` - Timeline control and sequencing

### [Extra Anims](./extra-anims.md)
Advanced functionality for specialized operations:
- `amplitude` - Pre-computes amplitude peak events from audio analysis
- `array` - Array operations and manipulation
- `assert` - Assertion testing
- `beat` - Pre-computes beat events using energy-based beat detection
- `browse` - Browser window management
- `collide` - Collision detection
- `collision` - Collision handling and response
- `cookie` - Browser cookie operations
- `deck` - Card deck operations
- `detect` - Retrieves and emits precomputed audio detection events during playback
- `dictionary` - Dictionary/map operations
- `diff` - Difference calculations
- `download` - File downloads
- `fence` - Boundary detection
- `flip` - Flip/mirror operations
- `follow` - Follow/tracking behavior
- `format` - Text formatting
- `gradient` - Linear and radial color gradients
- `isolate` - Real-time frequency-based component isolation (kick, snare, bass, etc.)
- `jumble` - Randomization operations
- `keyboard` - Keyboard input handling
- `keyedit` - Key editing operations
- `ladder` - Ladder/ranking operations
- `lint` - Code validation
- `look` - Look-at behavior
- `math` - Mathematical expression evaluation
- `mesh` - Peer-to-peer WebRTC communication (see mesh-anim.md)
- `particle` - Particle system
- `pixel` - Pixel manipulation
- `pixelate` - Pixelation effects
- `pool` - Object pooling (also in util-anims.md)
- `remove` - Remove operations
- `save` - Save operations
- `screenshot` - Captures EmptyObject bounds as image data URL
- `scroll` - Scrolling controls
- `search` - Searches script files by keyword and displays results
- `select` - Selection operations
- `separate` - Separates objects or data (also in util-anims.md)
- `song` - Centralized audio playback manager for detection anims
- `spectrum` - Real-time frequency spectrum analysis during playback
- `spline` - Smooth Bezier curves and splines
- `swap` - Swap operations
- `textfx` - Animated text effects (typewriter, scramble, wave, rainbow, scale)
- `timer` - High-precision interval event emitter
- `top` - Top-level operations

### [LLM Anims](./llm-anims.md)
AI-powered animations for language model integration:
- `embedding` - Vector embeddings
- `prompt` / `llm` - LLM prompt execution
- `rag` - Retrieval Augmented Generation
- `test` - AI-powered testing
- `validate` - AI validation

### [Physics Anims](./physics-anims.md)
Box2D-based physics simulation using Planck.js:
- `physics` - Physics world with gravity and simulation
- `body` - Rigid body with mass, friction, and restitution
- `force` - Continuous force application
- `impulse` - Instant velocity changes and explosions
- `spring` - Elastic connections with frequency/damping
- `joint` - Rigid constraints (revolute, distance, rope, prismatic, weld)
- `contact` - Collision event handling

### [Game Anims](./game-anims.md)

Multi-object game mechanics requiring global coordination:

- `jigsaw` - Global cut decomposition for Piece objects (torn, voronoi, fault)

### [Three Anims](./three-anims.md)

Movement and rotation for [3D objects](./objects.md#3d-objects) rendered by the Three.js-based canvas mode:

- `move3d` - Moves a 3D object with independent x/y/z velocity
- `rotate3d` - Rotates a 3D object with independent x/y/z angular velocity
