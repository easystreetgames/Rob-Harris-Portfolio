# JSON Data (`&`)

ESG Script can store a JSON string in a global variable and then navigate into
it — reading a single nested field — from any property value via the `&`
prefix (see [prefixes.md](prefixes.md#-json-variable-references) for where it
sits among the other prefixes). It is the JSON counterpart to the `^` CSV
prefix: `^` indexes into tabular row/column data, `&` indexes into arbitrary
nested JSON. Resolution is implemented by `resolveJsonVariable`
(`src/utils/JsonUtils.ts`) and wired into value resolution by
`PropertyTransformerRegistry.convertValue` (`src/mappers/PropertyTransformerRegistry.ts`).

## Storing JSON

JSON is stored as a plain string in the global variable store — there is no
separate "JSON dictionary" the way there is a CSV dictionary. Any quote
character (`'`, `"`, or `` ` ``) can wrap a property value, and the parser
does not require escaping the *other* quote characters inside it
(`src/parser/ScriptParser.ts` `parseQuoted()`), so a JSON literal can be
written directly with double-quoted keys inside a single-quoted value:

```script
// Set JSON data
Def(userData='{"name":{"first":"Alice","last":"Smith"},"age":30}')
```

### Loading JSON from a file

`load()` (`LoadAnim`) can also populate a global variable with the raw
contents of a file when given a `key` property — this works for any text
file, including `.json`, since only `.csv`/`.tsv` get special parsing:

```script
// Fetch config.json and store its raw text under 'configData'
_(load(path='data/config.json' key=configData))

// Now navigate into it like any other JSON variable
Text(text=&configData.title)
```

## Reading JSON — `&` Prefix

**Syntax:** `&jsonKey.property.path`

- `jsonKey` — the global variable holding the JSON string. Must match `\w+`
  (letters, digits, underscore) — no dots, brackets, or dashes in the key
  itself.
- `.property.path` — optional, dot-separated path into the parsed object.
  Omit it (just `&jsonKey`) to get the whole object back, re-stringified.

**Examples:**

```script
// Set JSON data
Def(userData='{"name":{"first":"Alice","last":"Smith"},"age":30}')

// Access nested properties
Text(y=-150 text=&userData.name.first)
Text(y=-100 text=&userData.age)

// No path -> whole object as a JSON string
Text(y=-50 text=&userData)
```

### Arrays use numeric path segments, not brackets

Unlike the `^` CSV prefix (which uses `csvKey[rowKey][columnKey]`), JSON
arrays are walked with a plain numeric segment in the dot path — there is no
`[0]` bracket syntax:

```script
Def(scores='{"players":[{"name":"Alice","score":10},{"name":"Bob","score":7}]}')

Text(text=&scores.players.0.name)   // "Alice"
Text(text=&scores.players.1.score)  // "7"
```

## Resolution Behavior

| Situation | Result |
| --- | --- |
| `jsonKey` not set (or empty) | The literal string `&jsonKey.path` is returned unchanged |
| `jsonKey` is not valid JSON | The literal string is returned unchanged (parse errors are swallowed) |
| Path segment doesn't exist on the current object | The literal string is returned unchanged — not `""`, not an error |
| Path resolves to a string | The string, as-is |
| Path resolves to a number/boolean | Converted with `String(value)` |
| Path resolves to an object/array | Re-stringified with `JSON.stringify` |
| No path given (`&jsonKey`) | Whole parsed object, re-stringified |

Because failed lookups silently fall back to the literal `&...` text instead
of erroring, a mistyped key or path shows up as raw `&foo.bar` text in the UI
rather than a console error — check spelling first if you see that on canvas.

## Using JSON as a Path Lookup Table

Since `&` resolution runs before file paths are used, a JSON object can serve
as a lookup table for other prefixed values. `LoadAnim` resolves its own
`path` property through `resolveJsonVariable` when it starts with `&`:

```script
Def(levelPaths='{"level1":"scenes/level1.txt","level2":"scenes/level2.txt"}')

// Loads whatever scenes/level2.txt resolves to
_(load(path=&levelPaths.level2))
```

## Extracting JSON from Free-form Text — `filter(type=json)`

LLM responses often mix prose with a JSON blob. `filter()` (`FilterAnim`)
with `type=json` (aliased `filter=json`) scans a variable's text for balanced
`{...}` / `[...]` structures, keeps the ones that parse as valid JSON, and
writes them (newline-joined, re-stringified) to `keyOut`:

```script
_(llm(p='Return a JSON task list' block))
_(filter(keyIn=response filter='json' keyOut=jsonData))
Text(text=$jsonData)
```

See [llm-anims.md](llm-anims.md#filter) for the rest of `filter()`'s modes
(`paragraph`, `memory`, `var`, `variables`, `embed`, ...).

## Validating JSON — `validate()`

`validate()` (`ValidateAnim`, in `src/anims/llm/ValidateAnim.ts`) checks a
variable's JSON with `type=json` (valid JSON present), `type=required`
(top-level fields present), or `type=schema` (structural validation against
a JSON Schema stored in another variable, including a property `enum` and an array's `minItems` / `maxItems`). Full parameters and examples are
in [llm-anims.md](llm-anims.md#validate) — those examples use `Define(...)`,
which is equivalent to `Def(...)` for this purpose (see
[objects.md](objects.md#define)).

**Only `type=schema` populates `&validatedJson...`.** A successful (or
schema-mismatched but parseable) `type=schema` check stores the parsed
response under the global variable `validatedJson`, so a script can read a
field straight out of it with `&validatedJson.someField` — no `copy()` step
needed. `type=json` and `type=required` do not set this variable; reading
`&validatedJson...` after one of those returns the unresolved literal string
per the table above, not the response content. See
[llm-anims.md § Side Effect: `validatedJson`](llm-anims.md#side-effect-validatedjson).

### Validation Failure Retry

When `validate()` is given `error=`, a failed check is sent back to the LLM
as a correction prompt and re-validated — but only for up to **3 attempts**
(`ValidationErrorHandler`). See
[llm-anims.md § Retry Behavior on Failure](llm-anims.md#retry-behavior-on-failure)
for the full mechanics, including what happens once the retry cap is hit.

### Composing `validate()` with `compare()`

`validate()` answers "is this response usable at all" and has one success
target; it cannot branch on the *content* of an already-valid response. To
route a validated response to different places based on a field's value,
follow it with a [`compare()`](compare-anim.md) against the `&`-parsed
result:

```script
_(id=promptSeq
  llm("$prompt" block)
  validate(type=schema schema=responseSchema error=$errorMsg make=nextSeq)
)

_(id=nextSeq
  compare(key=approved lit match=&validatedJson.reviewStatus
    false=needsRevision true=approved)
)
```

`validate()` is the structural gate; `compare()` is the content router that
runs after it. Treat them as two stages of one idiom, not as alternative ways
to do the same job — see `esg-validation-mechanisms.md`
for the full comparison.

## Limitations

- **Global only.** `&` reads from the global variable store (`getGlobalVar`)
  — there is no local/per-object equivalent of `&` the way `%` mirrors `$`
  for local vars (see [vars.md](vars.md)).
- **Not resolved inside `<<...>>` embeds.** `TextUtils.resolveVariables`
  (which powers `<<key>>`) does a direct `globalVariables[key]` lookup — it
  does not run values through `&` path navigation. `<<userData.name.first>>`
  looks for a variable literally named `userData.name.first` (and won't find
  one), not a path into `userData`. Use a standalone `&userData.name.first`
  property value instead.
- **Read-only.** There is no `&`-style setter for writing a single nested
  field back into a stored JSON object — rewrite the whole JSON string with
  `Def()` instead.

## Processing Order

`&` is resolved early, before `$`/`<<...>>`/`%`/`~` — see the full list in
[prefixes.md](prefixes.md#processing-order).
