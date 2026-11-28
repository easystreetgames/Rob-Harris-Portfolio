# Objects

A script is a collection of display objects. When the script is parsed, it creates those display objects.  Each display object can have one or more [anims](./anims.md) attached to it.  Anims are updated once per frame to affect their display object or perform some other action.

There are several types of display objects:

- Shape objects
- Image objects
- Text objects
- Container objects
- Game objects
- World objects
- Editor objects
- State object
- 3D objects

Special notation is used to find an existing object in a scene or create an object from a prototype definition:

- ?(object ID)
- $(prototype ID)

There is also one special command that is not an object:

- Define command

## Common Object Parameters

**All display objects** (shapes, text, images, containers) share these base parameters:

- **id / name** (string): The object's unique identifier
- **x** (int): Horizontal position of the object's center. `0` is the canvas's horizontal center — see [Canvas: Coordinate System](./canvas.md#coordinate-system).
- **y** (int): Vertical position of the object's center. `0` is the canvas's vertical center — see [Canvas: Coordinate System](./canvas.md#coordinate-system).
- **width / w** (int or percent): Width of the object in pixels, or a percentage of the canvas width (e.g. `w=80%`)
- **height / h** (int or percent): Height of the object in pixels, or a percentage of the canvas height (e.g. `h=50%`)
- **alpha / a** (float): Transparency value (0-1, where 0 is invisible and 1 is fully opaque)
- **color / c** (string): Fill color
- **visible / vis** (boolean): Visibility
- **rotation / rot / angle** (float): Rotation in degrees
- **scale** (float): Uniform scale multiplier
- **scalex / sx** (float): Horizontal scale multiplier
- **scaley / sy** (float): Vertical scale multiplier
- **strokeWidth / strokew / sw** (int): Width of the outline in pixels
- **strokeDash / dash** (int): Dash length in pixels for the outline, with the same gap; 0 (default) draws it solid. Rect, Ellipse/Circle and Polygon. E.g. `Rect(color=transparent strokeColor=#8a8270 strokeWidth=2 dash=8)`
- **strokeColor / stroke** (string): Color of the outline
- **draggable / drag** (boolean): Whether the object can be dragged by the user
- **ignoreMouse / ignore** (boolean): Whether the object ignores mouse events
- **anchor** (string): Snaps the object to a named anchor point (e.g. `top`, `bottom`, `left`, `right`, `center`)
- **state** (string): Object ID of a state contained by this object (see [State Machine Tutorial](./state-machines.md))
- **local** (string): Applies a property string as local variables on the object (see [Local Variables](./vars.md))

Rather than repeating these for each object type below, only object-specific parameters are listed.

## Shape Objects

### Rectangle / Rect

Creates a rectangular shape with configurable properties.

#### Parameters for Rectangle

- All [common object parameters](#common-object-parameters)
- color (string): fill color of the rectangle
- bgBorderRadius / bgradius / bgrad (int): corner radius for rounded corners (default: 0)

#### Example: Rectangle

```script
Rectangle(x=100 y=150 width=200 height=100 color=blue alpha=0.8)
```

```script
Rect(x=50 y=50 width=80 height=30 color=red strokeWidth=2 strokeColor=black)
```

```script
Rect(x=300 y=200 width=150 height=150 color=green rotation=50)
```

### Square

Creates a square shape with configurable properties.

#### Parameters for Square

- All [common object parameters](#common-object-parameters)
- color (string): fill color of the square
- size / s (int): width and height of the square (overrides width/height)

#### Example: Square

```script
Square(x=100 y=150 size=100 color=#223322)
```

#### Square Dimensions

The shape does not have to stay square; height and width can be modified after creation.

### Ellipse / Ell / Oval

Creates an elliptical shape with configurable properties.

#### Parameters for Ellipse

- All [common object parameters](#common-object-parameters)
- color (string): fill color of the ellipse

#### Example: Ellipse

```script
Ellipse(x=200 y=150 width=300 height=200 color=purple alpha=0.7)
```

```script
Oval(x=300 y=250 width=180 height=120 color=green rotation=30)
```

### Circle

Creates a circle shape with configurable properties.

#### Parameters for Circle

- All [common object parameters](#common-object-parameters)
- color (string): fill color of the circle
- radius (int): radius of the circle (overrides width/height)

#### Example: Circle

```script
Circle(x=150 y=100 r=50 color=#223322)
```

#### Circle Dimensions

The shape does not have to stay round; height and width can be modified after creation.

### Polygon / Poly

Creates either a regular polygon with a specified number of sides, or an irregular polygon from a list of points.

#### Parameters for Polygon

- All [common object parameters](#common-object-parameters)
- color (string): fill color of the polygon
- sides (int): number of sides for a regular polygon (default: 3) - ignored if points are provided
- polyRadius / pradius / prad (float): radius from center to vertices for a regular polygon (default: 50) - ignored if points are provided
- path / points / pts (string): space-separated coordinate pairs for an irregular polygon (format: "x1,y1 x2,y2 x3,y3...")

#### Example: Polygon

```script
// Regular hexagon
Polygon(x=200 y=150 sides=6 radius=60 color=blue)
```

```script
// Regular pentagon with stroke
Polygon(x=100 y=100 sides=5 r=40 color=orange strokeWidth=2 strokeColor=black)
```

```script
// Regular octagon rotated
Polygon(x=300 y=200 sides=8 radius=80 color=green rotation=22.5)
```

```script
// Irregular polygon from custom points
Poly(x=0 y=0 points='300,-100 300,200 -200,-200' color=purple)
```

```script
// Heart shape from traced outline
Def(
  poly.heart='59,3 54,18 46,30 36,40 25,49 14,58 1,65 -12,60 -24,52 -35,43 -45,33 -53,21 -59,7 -59,-11 -54,-26 -46,-38 -34,-46 -19,-49 -6,-43 5,-43 19,-50 34,-46 45,-37 53,-25 58,-10'
)

Poly(x=200 y=200 points=$poly.heart color=red)
```

## Text Objects

### Text / Txt

Creates a text object with customizable content, appearance, and background options.

#### Parameters for Text

- All [common object parameters](#common-object-parameters)
- color (string): text color
- text / txt / msg / content (string): the text content to display
- size / sz (int | string): font size in pixels (default: 30). Also accepts a string with a canvas-relative unit - `vw`/`vh` (% of canvas width/height), `vmin`/`vmax` (% of the smaller/larger canvas dimension), or `rem` (multiple of `TextObject.rootSize`, default 16) - e.g. `size='4vw'`. See [Responsive Recipes](./responsive-recipes.md#relative-font-sizing).
- font (string): font family name (default: "Arial")
- align (string): text alignment ("left", "center", "right") (default: "center"). `x` is still the object's center: with `left`/`right`, lines start at the object's left/right edge, with or without a background.
- baseline / base (string): vertical alignment ("top", "middle", "bottom") (default: "middle")
- bgColor / bg (string): background color
- bgPadding / bgpad (int): padding around the text (default: 5)
- bgBorderRadius / bgradius / bgrad (int): corner radius for the background (default: 5)
- bgImage / bgImg / bgSrc (string): path to background image
- bgStroke / bgs / bstroke (string): background outline color
- bgStrokeWidth / bgsw / bstrokew (int): background outline width in pixels
- lineHeight / lh (float): line spacing multiplier (default: 1.2)
- lineLimit / limit (int): maximum number of lines to display (default: 15). Longer text keeps that many lines and ends the last one in `...`, dropping its last words if needed so it still fits the wrap width. The object is at most `limit` lines tall. (Before EAS-48 the `...` was an extra line.)
- caps / upper (flag): draws the text in capitals. `text` keeps what was set, so `compare` and `fetch` on it see the original; text set later (e.g. by `fetch='text=...'`) is drawn in capitals too.
- wrap (int): maximum characters per line for word wrapping
- maxWidth / mw / maxw (int): pixel width to wrap text to, measured with the actual font; pins the object's width instead of growing to fit the text (default: 0, disabled). Takes precedence over `wrap` when both are set.
- keepSize / fixed (boolean): prevents font size from being modified by animations
- shadowColor / shadow (string): text shadow color
- shadowX / shadX (int): horizontal shadow offset in pixels
- shadowY / shadY (int): vertical shadow offset in pixels

The **text** property has a special value that can be used to show the ID of an object: **%self%**.  When used to set the text property, it will be replaced by the object's ID. See [Local Variables](./vars.md#self-special-reference) for more on the `%` prefix and `%self%`.

#### Example: Text

```script
Text('Hello World')
```

```script
Text(id=Hello x=-200 y=150 text=%self% size=40 color=black)
```

```script
Text(x=100 y=300 text='Welcome to the game\nPress SPACE to start' align=left bgColor=blue color=white bgPadding=10)
```

```script
Text(x=400 y=100 text='Game Over' size=60 color=red font='Impact' bgColor=#222222 bgBorderRadius=15)
```

## Image Objects

### Image / Img

Creates an image object that displays images loaded from a specified source.

#### Parameters for Image

- All [common object parameters](#common-object-parameters)
- src / source (string): key of the image to display (default: "esg-icon")
- fit (string): `contain` draws the whole image inside its width x height, aspect kept and centered (default: stretch to width x height)
- stroke / sw: outlines the drawn image (with `fit=contain`, the picture itself, not the box), e.g. a white mat around a photo

#### Natural Dimensions

- natural width and height of the image are used if not specified

#### Changing the picture at runtime

Register the URL under a key with `set(img.<key>=<url>)` (any URL, including a `blob:` URL from a dropped file), then fetch the key into `src`. Registering the same key again with a new URL replaces its image. An image that fails to load is skipped when drawing instead of stopping the frame.

```script
Define(photoKey=photo img.photo='data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7')
Image(src=photo fit=contain stroke=#f2f0eb sw=6 anchor(to=center pw=90 ph=90)
  anim(in=photo.changed fetch='src=photoKey' reset))
_(set(img.photo=$vision.image out=photo.changed))
```

The 1x1 data URL is a blank starting picture: an Image with no `src` would show `esg-icon` until the first photo arrives.

#### Example: Image

```script
Image(x=200 y=150 src='player.png')
```

```script
Image(x=100 y=300 src='logo.png' width=128 height=64 alpha=0.8)
```

```script
Image(x=400 y=200 src='background.jpg' rotation=180)
```

### Sprite / Spr

Creates a sprite object that can display frames from a sprite sheet or animated sequence.

#### Parameters for Sprite

- All [common object parameters](#common-object-parameters)
- src (string): key of the sprite sheet image (default: "esg-icon")
- frame / index / idx (int): current frame to display (default: 0)
- columns / cols (int): number of columns in the sprite sheet (default: 1)
- rows (int): number of rows in the sprite sheet (default: 1)

#### Example: Sprite

```script
Sprite(x=200 y=150 src='character.png' columns=8 rows=4 frame=0)
```

```script
Sprite(x=100 y=300 src='explosion.png' columns=5 rows=1 width=64 height=64)
```

```script
Sprite(x=400 y=200 src='coins.png' columns=6 rows=1 frame=2)
```

## Container Objects

### Container / Cont / Empty / _

Creates an empty container object that can hold and manage multiple child objects.

#### Parameters for Container

- All [common object parameters](#common-object-parameters)
- bgColor / bg / fill (string): background fill color
- bgPadding / bgpad (int): padding around children when drawing the background (default: 5)
- bgBorderRadius / bgradius / bgrad (int): corner radius for the background (default: 5)
- bgImage / bgImg / bgSrc (string): background image source
- keep / keepEmpty (boolean): prevents the container from auto-destroying when it becomes empty (default: false)
- lockSize / lock (boolean): locks width/height so they are not recalculated from children (default: false)
- padding / pad (int): inward content inset used by [arrange](./util-anims.md#arrange)'s `fit` mode when `lockSize` is set - available width for children is `width - padding*2` (default: 0). Not to be confused with `arrange`'s own `padding` alias for `gap` (space between siblings) - the two are unrelated.
- region (string): fills a named built-in region of the parent (or of the 1000×1000 safe area at top level) - sets `x`, `y`, `width` and `height` from the region and sets `lockSize`. Names (case-insensitive): `safe`; the halves `top`, `bottom`, `left`, `right`; the 3×3 grid cells `topLeft`, `topCenter`, `topRight`, `midLeft`, `center`, `midRight`, `bottomLeft`, `bottomCenter`, `bottomRight`; or `screen` (the visible buffer). The region is re-measured when the container is added to a parent, so it works inside prototypes. `region=screen` also re-measures on every window resize and re-runs its descendants' regions and [anchor()](./core-anims.md#anchor) calls. An unknown name logs a warning and is ignored.

#### Container Children

- Children added to the container inherit the container's position, rotation, and scale
- Container auto-destroys when its last child is removed unless `keep=true`

#### Example: Container

```script
Empty(id='menu' x=400 y=300
  Text(x=0 y=-50 text='Main Menu' size=40 color=white)
  Text(x=0 y=0 text='Play Game' size=30 color=white)
  Text(x=0 y=50 text='Options' size=30 color=white)
)
```

```script
Container(id='card' x=200 y=150
  Rectangle(width=120 height=160 color=white)
  Image(y=-40 src='card-icon.png' width=60 height=60)
  Text(y=40 text='Power Card' color=black)
)
```

```script
// Fill the top half of the safe area, then the top-right cell of that
_(region=top bgColor=navy
  _(region=topRight
    Text(text='Score')
  )
)
```

### Camera

The Camera container defines the viewport. Position, scale, and rotation set on the Camera object transform the entire scene view. Only one Camera can exist at a time. Moving the camera changes what's visible, not the coordinate system itself — see [Canvas: The Camera](./canvas.md#the-camera).

#### Parameters for Camera

- All Container parameters

#### Example: Camera

```script
// Place camera at world position 500,300 — shows a region centered there
Camera(id=cam x=500 y=300)
```

```script
// Zoom in 2× centered on origin
Camera(id=cam scale=2)
```

### Canvas

Creates an offscreen canvas. Children of the Canvas draw onto it, and the result is cached in the image pool under the Canvas's `id`. Useful for building composite images at script time. This is a separate, local coordinate space from the main view — see [Canvas: The Canvas Object](./canvas.md#the-canvas-object-offscreen-unrelated) if you're looking for the main view's coordinate system instead.

#### Parameters for Canvas

- All Container parameters
- color / c (string): background fill color painted before children draw (optional)

#### Example: Canvas

```script
Canvas(id=myTile width=64 height=64 color=darkblue
  Circle(x=0 y=0 radius=28 color=gold)
)
// The cached image can then be referenced by id
Image(x=200 y=200 src=myTile)
```

### Edit

An edit-mode container used for building drag-and-drop workspaces and palettes. Children placed inside an `edit` workspace automatically gain edit handles. Children inside a `palette` are made draggable so they can be dragged into a workspace.

#### Parameters for Edit

- All Container parameters
- mode (string): `workspace` (default) — children become editable; `palette` — children become draggable prototypes

#### Example: Edit

```script
Edit(id=palette mode=palette
  Circle(id=redCircle color=red radius=30)
  Rect(id=blueRect color=blue width=60 height=40)
)

Edit(id=workspace)
```

### Factory

A prototype factory container. Each prototype listed in `protos` is instantiated as a draggable child. When the user drags one out, a fresh copy of the prototype is produced and added to the scene; the global variable `lastId` is set to the new object's ID.

#### Parameters for Factory

- All Container parameters
- protos / list (string): comma-separated list of prototype IDs to populate the factory

#### Example: Factory

```script
Def(
  Circle(id=chip color=gold radius=20)
)

Factory(id=chipTray x=100 y=100 protos=chip)
```

## Game Objects

### Piece

Creates a single puzzle piece: a polygon clipped from a source image. Used with [JigsawAnim](./game-anims.md#jigsaw) to build jigsaw-style puzzles.

For `grid` and `triangles` cut types the piece is self-sufficient — it computes its own shape from `columns`, `rows`, and `idx`. For `torn`, `voronoi`, and `fault` cuts a `jigsaw()` anim must run first to deliver the polygon via `setPathPoints`.

The piece pre-renders itself to an offscreen canvas once (image loaded + path points known) and draws from that cache every frame.

#### Parameters for Piece

- All [common object parameters](#common-object-parameters)
- **src / source** (string): image key for the full puzzle picture
- **cutType / type** (string): cut algorithm — `grid`, `triangles`, `torn`, `voronoi`, or `fault` (default: `grid`)
- **pieceIndex / idx** (int): zero-based index of this piece (default: 0)
- **pieceCount / count** (int): total number of pieces — informational only (default: 9)
- **columns / cols** (int): grid columns in the source image (default: 3)
- **rows** (int): grid rows in the source image (default: 3)
- **seed** (int): RNG seed — must match the `jigsaw()` anim for non-grid cuts (default: 0)
- **targetX / tx** (float): correct x position for snap-to-place logic (default: 0)
- **targetY / ty** (float): correct y position for snap-to-place logic (default: 0)
- **sourceX / spx** (float): x center of this piece in source-image space — auto-computed for `grid`/`triangles`; set by `jigsaw` for other types (default: 0)
- **sourceY / spy** (float): y center of this piece in source-image space (default: 0)

#### Example: Piece — grid cut (self-sufficient)

```script
// 3×3 grid puzzle — no jigsaw() anim needed
Piece(id=piece_0 src=puzzle.png cutType=grid cols=3 rows=3 idx=0 x=100 y=100 tx=100 ty=100)
Piece(id=piece_1 src=puzzle.png cutType=grid cols=3 rows=3 idx=1 x=300 y=100 tx=300 ty=100)
// … one Piece per cell (cols × rows = 9 total)
```

#### Example: Piece — torn cut (requires jigsaw)

```script
Empty(id=puzzle
  jigsaw(type=torn cols=4 rows=3 seed=42 prefix=piece segs=6 amp=0.3)
)

Piece(id=piece_0 src=myImage.png cutType=torn cols=4 rows=3 seed=42 idx=0 tx=150 ty=133)
Piece(id=piece_1 src=myImage.png cutType=torn cols=4 rows=3 seed=42 idx=1 tx=350 ty=133)
// … 12 pieces total (4 cols × 3 rows)
```

### Pile

A stacking container for card games. Integrates with [DeckAnim](./game-anims.md#deck) for card movement rules. Children are automatically spaced according to `offsetX`/`offsetY`. Face-down cards use a fixed compact spacing while face-up cards use the full offset.

#### Parameters for Pile

- All Container parameters
- **facing** (string): default facing for cards added to this pile — `up` or `down` (default: `up`)
- **type** (string): pile role for validation — e.g., `deck`, `foundation`, `tableau` (optional)
- **offsetX / offx** (float): horizontal offset between stacked objects (default: 0)
- **offsetY / offy** (float): vertical offset between stacked objects (default: 0)
- **single** (boolean): only allows a single card to be dropped at a time (default: false)
- **numCards / cards** (int): initial card count hint (default: 0)

#### Example: Pile

```script
// Solitaire tableau column — cards fan downward
Pile(id=col1 x=150 y=300 width=80 height=400 offsetY=25 type=tableau)

// Foundation — accepts single cards only
Pile(id=found1 x=500 y=100 width=80 height=110 single=true type=foundation)
```

## World Objects

### Grid

An infinite tiling background drawn from a sprite sheet. Only the tiles visible in the current camera viewport are rendered each frame. Useful for tile-map floors, terrain, or scrolling backgrounds.

#### Parameters for Grid

- All [common object parameters](#common-object-parameters)
- **src** (string): sprite sheet image key
- **columns / cols** (int): number of tile columns in the sprite sheet (default: 4)
- **rows** (int): number of tile rows in the sprite sheet (default: 4)
- **frameIds / ids** (string): comma-separated frame indices that define the tile map layout — the grid wraps these indices infinitely across the world
- **frame / index / idx** (int): convenience single-frame selector (default: 0)

#### Example: Grid

```script
// Simple single-tile repeating floor
Grid(id=floor src=tiles.png cols=4 rows=4 frameIds='0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0')
```

```script
// 2-column tile map using frames 0 and 1 from the sheet
Grid(id=bg src=terrain.png cols=1 rows=2 frameIds='0,1')
```

## State Objects

The State object is a special type of object used to create state machine and behavior tree constructs.  State objects are added to other types of objects to create a state machine construct.  See the [State Machine Tutorial](./state-machines.md) for more details.

## 3D Objects

3D objects render through a Three.js scene instead of the 2D canvas context. They only exist when [`ESGCanvas`](./canvas.md) is run with `mode="3d"` — a 2D-only page never loads Three.js. Every 3D object sets the internal `is3D` flag so runtime code can distinguish it from a 2D object of the same nesting.

3D objects use [move3d and rotate3d](./three-anims.md) instead of `move`/`rotate` — those 2D anims only understand x/y, not z.

### Common 3D Object Parameters

3D objects share the [common object parameters](#common-object-parameters) above, plus:

- **z** (int): Depth position of the object's center (default: 0)
- **rotx / rx** (float): Rotation around the x axis, in degrees (default: 0)
- **roty / ry** (float): Rotation around the y axis, in degrees (default: 0)
- **rotz / rz** (float): Rotation around the z axis, in degrees (default: 0)
- **rotation / rot / angle** (float): Alias for `rotz` — 2D muscle memory (`rot=45`) still does something sensible in 3D scripts
- **scalez / sz** (float): Depth scale multiplier (default: 1)

### Box3D

A rectangular box. Mirrors 2D's Rectangle.

#### Parameters for Box3D

- All [common 3D object parameters](#common-3d-object-parameters)
- depth / d (int): depth of the box, i.e. its size along z (default: 40)
- width / w, height / h (int): the box's other two dimensions (defaults: 40, 20)

#### Example: Box3D

```script
Box3D(id=cube x=0 y=0 z=0 w=60 h=60 d=60 color=#4ecdc4
  rotate3d(vely=90 inf)
  move3d(vx=20 inf)
)
```

### Sphere3D

A sphere. Mirrors 2D's Circle.

#### Parameters for Sphere3D

- All [common 3D object parameters](#common-3d-object-parameters)
- radius / r (int): sphere radius, also sets width/height to `radius * 2`

#### Example: Sphere3D

```script
Sphere3D(id=ball x=150 y=0 z=0 r=30 color=#ff6b6b
  move3d(vx=-50 inf)
)
```

### Plane3D

A flat, double-sided rectangular plane.

#### Parameters for Plane3D

- All [common 3D object parameters](#common-3d-object-parameters)
- width / w, height / h (int): the plane's dimensions (defaults: 40, 20)

#### Example: Plane3D

```script
Plane3D(x=0 y=-50 z=0 w=400 h=400 color=#888888)
```

### Camera3D

Declares the active 3D camera for a scene. Mirrors 2D's Camera. Only one Camera3D can exist at a time.

#### Parameters for Camera3D

- All [common 3D object parameters](#common-3d-object-parameters)

#### Example: Camera3D

```script
// pulled back on z so it can see the whole scene
Camera3D(z=400)
```

### Empty3D / _3D / Container3D / Cont3D

A containment-only 3D node with no geometry of its own — the 3D counterpart to Container/Empty. Children are nested under its Three.js group, so their x/y/z/rotation are relative to it, matching how Empty nests children in 2D.

#### Parameters for Empty3D

- All [common 3D object parameters](#common-3d-object-parameters)
- keep / keepEmpty (boolean): prevents the container from auto-destroying when it becomes empty (default: false)

#### Example: Empty3D

```script
_3D(id=spinner x=-200
  Box3D(r=20 x=100 color=red)
  Box3D(r=20 x=-100 color=blue
    rotate3d(vely=90 inf)
  )
  rotate3d(velx=90 inf)
)
```

## Special Notation

### ?(object ID)

An existing object in a scene can be referenced by prefixing the object's ID with a question mark.  This is helpful when adding a secondary script to a scene that will modify an existing object.

#### Example: ?

```script
?player(x=0 y=100)
```

### $(prototype ID)

Objects defined by the Define command (see next section) are called prototypes.  Once a prototype has been defined, copies can be created by using the dollar sign notation.

See the [Prototype tutorial](./prototypes.md) for more details.

#### Example: $

```script
$toast(text='hello world' x=0 y=-50)
```

## Commands

### Define

Variables and prototypes are defined with the Define command.

#### Variables

Key/value pairs can be defined for future use in a script.

```script
Define(
  buttonColor=#223322
  textColor=white
)

Text(text='Click Me' color=$buttonColor bg=$buttonColor)
```

A variable's value can be a JSON string — see [JSON Data (&)](./json.md) for
storing and navigating nested JSON with the `&` prefix.

#### Prototypes

Objects can be defined for future creation.  

See the [Prototype tutorial](./prototypes.md) for more details.

```script
Define(
  Text(id=toast size=30 color=#aaccaa x=50)
)

$toast(text='hello' y=100)
$toast(text='goodbye' y=200)
```

#### Prototype Definitions

Prototype definitions are not display objects.  They will not appear in the scene until a copy of a prototype is made.
