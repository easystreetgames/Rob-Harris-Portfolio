# Canvas

The canvas is the rectangular view every script renders into. This doc covers
its coordinate system, how its size is set, and the `canvas.*` global
variables that control it at runtime.

## Coordinate System

**`0,0` is the center of the canvas, not the top-left corner.** The origin
sits at `width/2, height/2` of the canvas and is re-centered automatically
whenever the canvas resizes.

- Positive `x` moves right, negative `x` moves left.
- Positive `y` moves down, negative `y` moves up.
- The visible area extends **half the canvas dimension in each direction**
  from the origin: for a `1000x1000` canvas (the default — see
  [Canvas Size](#canvas-size) below) that's roughly `x: -500..500` and
  `y: -500..500`.

All object positions (`x`, `y`) are the object's **center**, not a top-left
corner — see [Common Object Parameters](./objects.md#common-object-parameters).
Combined with the centered origin, this means an object's position is always
"how far is this object's center from the middle of the screen."

### Worked example

On the default `1000x1000` canvas, the visible edges sit at `-500` and `500`
on each axis. An object placed at `x=-500 y=-500` has its **center** pinned
exactly on the canvas's top-left corner:

```script
Rect(x=-500 y=-500 width=200 height=200 color=red)
```

Only the quadrant of the rectangle extending down-and-right from that corner
falls inside the canvas — roughly **1/4 of the object is visible**, and the
rest is clipped off-canvas. The same logic applies to any corner: a `500,500`
position pins the center to the bottom-right corner, `-500,500` to the
bottom-left, and so on.

To draw an object fully on-screen near an edge, either move its center inward
by half its own size, or use [`anchor()`](./core-anims.md#anchor) instead of
raw coordinates — see [Anchoring to Edges](#anchoring-to-edges).

## Canvas Size

The canvas has two sizes:

- **Safe size** (world units, default **1000x1000**): the area every display
  mode keeps visible. Layout measures against it: `anchor()` for top-level
  objects, `%` sizes, and `vw`/`vh`/`vmin`/`vmax`. It is fixed for the life
  of the page load.
- **Buffer size** (pixels): the size of the HTML canvas on screen. In
  desktop mode it equals the safe size. In fill mode (`fullscreen.html`) and
  on mobile it matches the window and changes on resize. `$isPortrait`
  follows the buffer.

The scene is drawn at `sceneScale = min(buffer width / safe width, buffer
height / safe height)`, so the whole safe area always fits. A window with a
different shape shows extra world beyond the safe area along its longer side.

The safe size can be overridden two ways, checked in this order at startup:

1. **URL parameters:** `?width=800&height=600` (also accepts `canvasWidth`/
   `canvasHeight` or `canvas-width`/`canvas-height`) — see
   [Debugging: URL params](./debugging.md#url-params).
2. **DOM data attributes** on `#root`: `data-canvas-width` /
   `data-canvas-height`.

If neither is present, both dimensions fall back to `1000`. There is no
runtime `canvas.*` variable to change the safe size after startup, though the
buffer and the origin follow the browser window in fill and mobile modes
(e.g. rotating a mobile device).

The safe area need not be square: a `1000x600` safe area still centers its
origin at `0,0`, and spans `x: -500..500` and `y: -300..300`. Fill mode may
show more than that along the window's longer side.

For layouts that need to adapt across canvas sizes/orientations (percentage
sizing, orientation-responsive re-layout), see
[Responsive Recipes](./responsive-recipes.md).

## Anchoring to Edges

Rather than hand-computing corner/edge coordinates from the canvas size, use
[`anchor()`](./core-anims.md#anchor) to position relative to an edge:

```script
Text(text='SCORE' anchor(to='topleft' dx=10 dy=10))
Text(text='LEVEL 1' anchor(to='bottomright' dx=10 dy=10))
```

A top-level object anchors to the **1000×1000 safe area**, the region
visible in every display mode, not to the edge of the window. A child object
anchors to its **parent's box**. A positive `dx`/`dy` moves the object
inward from the edge it's anchored to. Single-edge anchors (`left`, `right`,
`top`, `bottom`) set only their own axis. See
[core-anims: anchor](./core-anims.md#anchor) for details.

To make a container *fill* part of the layout rather than sit at an edge,
give it a built-in [`region`](./objects.md#parameters-for-container) —
`_(region=top ...)` fills the top half of its parent (or of the safe area at
top level). `region=screen` fills the visible buffer instead of the safe area
and re-measures on resize.

## The Camera

A [`Camera`](./objects.md#camera) container pans/zooms the *view* without
changing the coordinate system itself — object `x`/`y` values are always
world coordinates relative to the canvas origin `0,0`, not relative to the
camera. Moving the camera changes which part of that world is visible, the
same way scrolling a page doesn't change the page's own coordinates.

## `canvas.*` Global Variables

Set via `set(...)` — see [Prefixes: Canvas Control](./prefixes.md#canvas-control)
for the quick-reference list. Full behavior:

| Key | Effect |
|-----|--------|
| `canvas.bg=color` | Sets the canvas's background color (the color painted behind all objects — distinct from a container's own `bgColor`, which fills just that object). |
| `canvas.scene=scriptId` | Queues a scene transition to the named script. |
| `canvas.page=name` / `canvas.page=url` | Navigates the browser to another page, replacing the current one in history (Back skips it). A bare name opens `pages/<name>/<name>.html`; a value containing `/` or ending in `.html` is a URL. Relative values resolve against the site root, so they work from any page and when deployed under `/esg-script/`. |
| `canvas.home=scriptId` | Sets this browser tab's home script for [`waypoint(home)`](./util-anims.md#waypoint), under the current scripts base. Kept in sessionStorage, so it survives `canvas.page` and other page loads. An empty value goes back to the site-wide default, `scripts/home.txt`. |
| `canvas.freeze=true` / `false` | Freezes/resumes canvas rendering — the render loop stops advancing, useful while inspecting state. |
| `canvas.report=objectId` | Dumps a debug report for the given object to the console. Equivalent to [`report(target=objectId)`](./util-anims.md#report). |
| `canvas.tracker=report` | Prints an anim/image usage report to the console. |
| `canvas.tracker=clear` | Clears usage tracking data. |
| `canvas.loadOrder='a.txt,b.txt,c.txt'` | Loads files strictly in order — each file fetches and fully parses before the next one starts. Imperative (fires a fresh chain every time it's set, unlike the accumulating `canvas.protos`/`canvas.vars`/`canvas.events` whitelists). Stops on the first file that fails to load. |
| `canvas.preload='a.txt,b.txt'` | Loads and fully processes the listed files, in order, *before* the script that declares it is processed. Found by a pre-scan of the parsed script (including inside `Def(...)`), not by `set()` at run time. Nested preloads resolve depth-first; a file that fails is logged and skipped. See [Prefixes](./prefixes.md#canvas-control). |
| `canvas.save=true` | **Deprecated, may be removed.** Triggers a game save operation. |
| `canvas.load=true` | **Deprecated, may be removed.** Triggers a game load operation. |

None of these resize the canvas or move its origin — see
[Canvas Size](#canvas-size) for why that's fixed at startup.

## The `Canvas` Object (offscreen, unrelated)

Don't confuse the canvas *view* described above with the
[`Canvas` display object](./objects.md#canvas), which creates a separate
**offscreen** canvas that children draw onto, caching the result as a
reusable image. It has its own local coordinate space unrelated to the main
view's origin.

## See Also

- [Object Reference: Common Object Parameters](./objects.md#common-object-parameters) — center-based `x`/`y` positioning
- [Prefixes: Canvas Control](./prefixes.md#canvas-control) — quick-reference for `canvas.*` keys
- [core-anims: anchor](./core-anims.md#anchor) — position relative to the safe area or parent
- [Responsive Recipes](./responsive-recipes.md) — percentage-of-canvas sizing, orientation-responsive layouts
- [Debugging: URL params](./debugging.md#url-params) — `?width=`/`?height=` overrides
