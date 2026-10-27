# Game Anims

Game anims coordinate multi-object game mechanics that require global decomposition or shared state across several display objects.

**Note:** All anims inherit [basic anim parameters](./core-anims.md#basic-anim-parameters) (wait, in, out, block, destroy, reset, make, set) which are not repeated below.

## jigsaw

Coordinates global cut decomposition for [Piece](./objects.md#piece) objects whose shapes cannot be computed independently (`torn`, `voronoi`, `fault`). Attach it to an `Empty` parent; the `Piece` objects can live anywhere in the scene as long as they share the same `src` image, `cutType`, `columns`, `rows`, and `seed`.

`jigsaw` fires once: it waits until the first piece's source image is loaded, runs the decomposition, and calls `setPathPoints` on every matching piece. After that it is dormant.

### How it works with Piece

1. Create an `Empty` container with a `jigsaw()` anim that describes the global cut.
2. Create one `Piece` object per piece, each referencing the same image and cut parameters.
3. `jigsaw` finds pieces by scanning for objects named `${prefix}_0`, `${prefix}_1`, … `${prefix}_{N-1}`.
4. Each piece receives its clipped polygon (`pathPoints`) and its source-image centroid (`sourceX`, `sourceY`), then pre-renders itself to an offscreen canvas.

For `grid` and `triangles` cut types, pieces are self-sufficient and **do not need** `jigsaw`.

### Parameters for jigsaw

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- **cutType / type** (string): cut algorithm — `torn`, `voronoi`, or `fault` (default: `torn`)
- **columns / cols** (int): number of grid columns — must match the Piece objects (default: 3)
- **rows** (int): number of grid rows — must match the Piece objects (default: 3)
- **seed** (int): RNG seed for reproducible cuts — must match the Piece objects (default: 0)
- **prefix** (string): ID prefix for locating pieces; scans `${prefix}_0` … `${prefix}_{count-1}` (default: `piece`)
- **segments / segs** (int): intermediate waypoints per torn edge (default: 5)
- **amplitude / amp** (float): max perpendicular displacement as a fraction of cell size (default: 0.25)

### Example: jigsaw — torn cut

```script
Empty(id=puzzle
  jigsaw(type=torn cols=4 rows=3 seed=42 prefix=piece segs=6 amp=0.3)
)

Piece(id=piece_0 src=myImage.png cutType=torn cols=4 rows=3 seed=42 idx=0 tx=200 ty=150)
Piece(id=piece_1 src=myImage.png cutType=torn cols=4 rows=3 seed=42 idx=1 tx=350 ty=150)
// … one Piece per cell (cols × rows total)
```

### Notes

- `voronoi` and `fault` cut types are declared but not yet implemented; they log a warning at runtime.
- `segs` and `amp` only affect `torn` cuts.
