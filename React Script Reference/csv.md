# CSV Data (`^`)

ESG Script can load tabular CSV/TSV data into a global **CSV dictionary** and
then index into it — row by key, column by header name — from any property
value via the `^` prefix (see [prefixes.md](prefixes.md#-csv-variable-references)
for where it sits among the other prefixes). It is the tabular counterpart to
the `&` JSON prefix: `^` indexes into row/column data by key, `&` indexes into
arbitrary nested JSON. Resolution is implemented by `resolveCsvVariable`
(`src/utils/CsvUtils.ts`) and wired into value resolution by
`PropertyTransformerRegistry.convertValue` (`src/mappers/PropertyTransformerRegistry.ts`).

Unlike JSON (a plain string in the global variable store), CSV data lives in
its own dictionary — `Services.csvDictionary`, a `Map<string, string[][]>` —
keyed by name and shared by every anim that reads or writes tabular data.

## Loading CSV/TSV

There is no inline literal form for CSV the way `Def(userData='{"...":...}')`
works for JSON — CSV data is populated by loading a `.csv` or `.tsv` file with
`load()` (`LoadAnim`). The extension controls both the delimiter and where the
result goes:

```script
// Loads and parses data/players.csv into the CSV dictionary under key "players"
_(load(path='data/players.csv' block))

// .tsv is parsed the same way with a tab delimiter
_(load(path='data/players.tsv' block))
```

The dictionary key is the filename without its path or extension —
`data/players.csv` is stored under `players`, regardless of the `path` value
used to reach it. The first row is always treated as the header row.

### Loading CSV as raw text instead

Passing `key` to `load()` stores the raw file contents as a plain string
global variable instead of parsing it into the CSV dictionary — this works
for `.csv`/`.tsv` files too, since the `key` branch is checked before the
extension check:

```script
// Stores the raw, unparsed text of players.csv under the "playersRaw" variable
_(load(path='data/players.csv' key=playersRaw))
```

### Row count

Every time CSV data is set (by `load()`, `add()`, `remove()`, or `pixel()`),
`Services.setCsvData` also writes a `<key>.length` global variable holding the
row count **excluding the header row**:

```script
_(load(path='data/players.csv' block))
Text(text=$players.length)  // number of data rows, header not counted
```

## Reading CSV — `^` Prefix

**Syntax:** `^csvKey[rowKey][columnKey]`

- `csvKey` — the CSV dictionary key (the loaded file's name, sans path/extension).
- `rowKey` — matched against the **first column** of each row to find the row.
  May itself be a `$globalVar` reference, which is resolved before matching.
- `columnKey` — matched against the **header row** (row 0) to find the column
  index. May also be a `$globalVar` reference. Matching is an exact,
  case-sensitive string comparison — there's no header normalization.

**Examples:**

```script
// header: id,name,level
// row:    p1,Alice,3
_(load(path='data/players.csv' block))

Text(text=^players[p1][name])   // "Alice"
Text(text=^players[p1][level])  // "3"

// Row/column keys can themselves be variables
Def(activeId='p1')
Text(text=^players[$activeId][name])
```

### Special row keys

`getRow` (`src/utils/CsvUtils.ts`) gives two `rowKey` values extra meaning
beyond a literal first-column match:

| `rowKey` | Behavior |
|---|---|
| `~` | Picks a **random data row** (excludes the header row) each time it's evaluated |
| *(empty)*, i.e. `^csvKey[][col]` | Returns the **current matching row** — whatever row the most recent successful lookup (by any `csvKey`) landed on, via `Services.matchingRow` |

```script
// Grab a random player, then pull two different columns off the SAME row
Text(text=^players[~][name])
Text(text=^players[][level])   // "current row" — reuses the row just matched above
```

Because `Services.matchingRow` is a single shared slot (not per-`csvKey`),
interleaving lookups against two different CSVs between a `[~]`/keyed lookup
and a `[]` follow-up will change which row `[]` returns — resolve the
follow-up column(s) right after the keyed lookup if you depend on this.

## Resolution Behavior

| Situation | Result |
|---|---|
| `csvKey` not loaded into the dictionary | The literal string `^csvKey[row][col]` is returned unchanged |
| `rowKey` doesn't match any row's first column | The literal string is returned unchanged — not `""`, not an error |
| `columnKey` doesn't match any header cell | The literal string is returned unchanged |
| Row and column both resolve | The cell's string value, as-is |
| Value doesn't match the `^key[row][col]` shape (e.g. missing brackets) | The literal string is returned unchanged (regex fails to match) |

As with `&`, a failed lookup silently falls back to the literal `^...` text
instead of erroring — a mistyped key, row, or column shows up as raw
`^foo[bar][baz]` text on canvas rather than a console error.

## Modifying CSV Data

Unlike JSON's `&`, which is read-only, CSV data in the dictionary can be
mutated in place with dedicated anims. Both operate on whichever key is
already loaded and call `Services.setCsvData` to write the result back.

### Adding rows — `add()`

`add()` (`AddAnim`) appends a comma-(or tab-)delimited row string to a loaded
CSV/TSV when given `csvKey`/`csv` (or `tsvKey`/`tsv`) instead of its usual
`key`. The row string must split into the same number of columns as the
header row, or `addRow` warns and leaves the data unchanged.

```script
_(load(path='data/players.csv' block))
_(add(csv='players' string='p2,Bob,1'))
```

### Removing rows — `remove()`

`remove()` (`RemoveAnim`) deletes a row from a loaded CSV/TSV by first-column
key match, or by 1-based row index (the header at index 0 can't be removed):

```script
// Remove by key (matches the first column)
_(remove(csv='players' key='p2'))

// Remove by row index instead
_(remove(csv='players' index=1))
```

See [util-anims.md#add--inc](./util-anims.md#add--inc) and
[extra-anims.md#remove](./extra-anims.md#remove) for the full parameter lists.

## Exporting CSV — `download()`

`download()` (`DownloadAnim`) serializes a loaded CSV/TSV key back to
delimited text and triggers a file download:

```script
_(load(path='data/players.csv' block))
_(add(csv='players' string='p2,Bob,1'))
_(download(csv='players'))   // downloads the updated CSV, including the new row
```

See [extra-anims.md#download](./extra-anims.md#download) for the rest of
`download()`'s modes (`text`, `key`, `tsv`).

## CSV as a Data Source for Other Anims

Several anims consume a loaded CSV as structured input rather than reading
individual cells through `^`:

- **`atlas()`** (`AtlasAnim`) cuts a sprite sheet into frames using a CSV with
  `name`, `x`, `y`, `width`, `height` columns — one row per frame. See
  [util-anims.md#atlas](./util-anims.md#atlas).
- **`preload()`** (`PreloadAnim`) preloads a list of images from a CSV with
  `imgKey`/`imgPath` columns. See [util-anims.md#preload](./util-anims.md#preload).
- **`pixel()`** (`PixelAnim`) *writes* to a CSV — scanning an image for pixels
  matching a color and appending each match as an `x,y` row. See
  [extra-anims.md#pixel](./extra-anims.md#pixel).
- **`lerppath`/`path()`** (`LerpPath`) reads a CSV's rows and joins them with
  spaces to build a path-points string (`"x1,y1 x2,y2 ..."`), the same format
  `pixel()` writes. See [core-anims.md#lerppath](./core-anims.md#lerppath).

```script
// pixel() writes x,y rows; lerppath consumes them as a path
Image(src='map.png'
  pixel(color='00ff00' csv='pathPoints')
)
Circle(
  path(csv='pathPoints' dur=4000)
)
```

## Limitations

- **Global only.** CSV data lives in `Services.csvDictionary`, a single
  process-wide dictionary — there is no local/per-object CSV store the way
  `%` mirrors `$` for local vars (see [vars.md](vars.md)).
- **No inline literal form.** There is no CSV equivalent of
  `Def(userData='{"...":...}')` — data only enters the dictionary via
  `load()` (from a file) or by mutating an already-loaded key with `add()`/
  `remove()`/`pixel()`.
- **Header lookups are exact-match.** Column names in `^csvKey[row][col]`
  must match a header cell exactly (case-sensitive, no trimming beyond what
  `parseCsv` already strips) — a near-miss falls back silently rather than
  erroring, per the [Resolution Behavior](#resolution-behavior) table above.
- **`[~]` and `[]` share one slot.** `Services.matchingRow` is overwritten by
  every keyed or random row lookup across every CSV — see
  [Special row keys](#special-row-keys).

## Processing Order

`^` is resolved first, before `&`/`$`/`<<...>>`/`%`/`~` — see the full list in
[prefixes.md](prefixes.md#processing-order).
