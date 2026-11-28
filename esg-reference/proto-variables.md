# Prototype Variables (`p_`)

A prototype variable is a global variable whose name starts with `p_`. It passes a value into a [prototype](./prototypes.md) each time you make a copy. One prototype definition can then make copies with different text, positions, targets, delays, or event names.

```script
Def(
  Text(id=label x=$p_x y=$p_y text=$p_text)
)

make("label[x=-100 y=0 text=Left]")
make("label[x=100 y=0 text=Right]")
```

## How It Works

1. The prototype body reads a value with a normal [`$` global variable reference](./prefixes.md#-global-variable-references), for example `$p_x`.
2. Before the engine makes a copy, something sets `p_x` in the global variable store.
3. The engine builds the copy from the stored definition. It resolves `$p_x` at that moment.

The engine resolves `$p_...` references when it **makes** the copy, not when it reads the `Def`. Each copy therefore gets the value that is set immediately before it is made.

This also applies to anims inside the prototype. In `lerp(wait=$p_wait ...)`, the lerp reads `p_wait` when the copy is made, not when the lerp starts.

The `p_` prefix is the constant `PROTO_VARIABLE_PREFIX` in `src/utils/constants.ts`. The bracket syntax adds this prefix for you. You write `[x=5]` and the engine sets `p_x`.

## Setting Prototype Variables

There are four ways to set prototype variables. Forms 1 to 3 use the bracket syntax. Form 4 is for TypeScript code.

### 1. Brackets on a make key

Add `[name=value ...]` to the end of a prototype id in the `make` anim or in the `make=` property of any anim.

```script
make("button-proto[id=start-btn event=click.start text=Start x=-100 y=-100]")

state(id=home
  make("GoHome[target=testobj]")
)

make(in=click.option1 "selectPath[chosenLink=link1]")
```

The engine removes the brackets, sets each `p_` variable, and then makes the prototype. The brackets must be the last characters of the string.

This form also works in a `list`, one bracket group per item:

```script
mk(list='pixCan,<<exit400>>[int=2]')
```

### 2. Quoted brackets in the text slot of a `$` call

When you make a copy with [`$id()`](./prefixes.md#id-prototype-reference), put a quoted bracket string in the text position.

```script
$car(x=370 y=-200 color=red "[start=370,-200 dest=150,100]")

$button-proto('[id=test-button3 event=click.test-button3 text=Start x=-100 y=200]')
```

The engine sets the `p_` variables. It then renames the `text` property to `pv`, so the bracket string does **not** become the copy's text.

### 3. `pv=` property on a `$` call

`pv=` does the same as form 2. Use it when you also need to override `text` on the same call.

```script
$label(pv='[x=-100 y=0]' text='Hello')
```

The engine checks `pv` first. It checks `text` only when there is no `pv`.

### 4. TypeScript: set the global, then call `makeProto`

Anims and React pages set the variable directly and then call `makeProto`.

```ts
setGlobalVar("p_text", character);
setGlobalVar("p_dest", `${lineIndex}.${position}`);
const tile = makeProto(PROTO_LETTER_TILE)[0];
```

Some anims write `globalVariables["p_x"] = ...` directly. That skips `setGlobalVar`, so it does not fire [`!` variable events](./prefixes.md#-variable-event). Use `setGlobalVar` when a script listens for changes to the variable.

TypeScript can also use form 1: `makeProto("tile[text=A dest=1.2]")`.

## Bracket Syntax Rules

- **Quote the bracket string inside a property.** The parser ends an unquoted word at `=` or a space. `pv=[x=5]` fails to parse. `pv='[x=5]'` works.
- **Separate pairs with spaces.** `[x=5 y=10]` sets `p_x` and `p_y`.
- **Quote values that contain spaces.** `"[text='Hello there' x=0]"`.
- **Value prefixes resolve when the variable is set.** `$`, `^`, `&`, `%`, and `<<...>>` work inside the brackets. `make('$compCanvas("[w=$width h=$height]")')` copies the current values of `width` and `height` into `p_w` and `p_h`.
- **Do not use `/`, `(`, or `)` in unquoted values.** The parser ends a word at these characters.
- **Commas split `list` items.** In `mk(list=...)`, a comma inside brackets starts a new item. Use `make` with a single script when a value contains a comma.

## Variables Set by Anims

These anims set prototype variables before they make each copy. Your prototype can read them.

| Anim | Variables | Meaning |
|---|---|---|
| [separate](./util-anims.md#separate) | `p_x`, `p_y`, `p_wait`, `p_rot` | Center of the character, word, or phrase; staggered delay in ms; rotation of the source text in degrees |
| [textfx](./extra-anims.md#textfx) | `p_x`, `p_y` | Center of each character (wave, rainbow, and scale effects) |
| [pixelate](./extra-anims.md#pixelate) | `p_wait` | Staggered delay in ms. Set only when pixelate uses `proto`, not `pool` |
| [graph](./core-anims.md#graph) | `p_from`, `p_to` | Start and end node of each edge, for `edgeProto` |
| Word Ladder / Word Chain UI | `p_text`, `p_dest` | Tile letter and destination slot (`line.position`) |

`separate` and `textfx` also pass the element's text as `text="..."` on the call. The copy gets its text from that override. It does not need a variable for the text. Examples that write `text=$p_char` or `text=$p_word` work only because the call overrides `text`. No anim sets `p_char` or `p_word`.

In `separate`, phrase mode sets `p_x` and `p_y` to the source object's position for every phrase.

## Scope and Lifetime

Prototype variables are ordinary globals. They are not scoped to one copy.

- **Each set overwrites the previous value.** The last value set before a copy is made wins.
- **Values stay after the copy is made.** A later copy that reads a variable that nobody set this time gets the old value. Set every variable the prototype reads on every call.
- **All copies from one `$id*count()` call share the values.** The engine sets the variables once and then makes all copies.
- **Any script can read them.** `set(stepId=^paths[$stepId][$p_chosenLink])` reads `p_chosenLink` after `make("selectPath[chosenLink=link1]")` sets it. See [sequencing-idioms.md](./sequencing-idioms.md#idiom-3--indexed-data-loop).

### Make time and run time

A `p_` reference gets the right copy's value only if it is read **when the copy is made**. Some values are read later, when the anim fires. By then `p_...` holds the value for the latest copy made.

| Read when the copy is made | Read when the anim fires |
|---|---|
| object `id=` (`id=<<p_id>>`), `?<<p_id>>(…)` target names, `in=`, `out=`, `make(proto=…)`, `compare key1=`/`key2=`, and other plain property values | `set` values (`set(flag=<<p_id>>)`), `fetch='text=$p_key'`, `prompt p=`/`fallback=` templates |

For example, two copies `a` and `b` made from one proto each ran `set(flag=<<p_id>> local)` later. Both stored `b`. In the same probe, `in=<<p_id>>.go` fired only for its own copy (headless, 2026-10-10, EAS-65).

For a per-copy event name or id, use `<<p_id>>`. For a value read at run time, use `<<%self>>` (the copy's id) or `<<%key>>` (the copy's local var `key`). They are read from the object running the anim when it fires, so `set(flag=<<%self>> local)` stores `a` in `a` and `b` in `b` (EAS-66). See [vars.md](./vars.md#local-vars-in-templates).

## Common Mistakes

| Mistake | Result | Fix |
|---|---|---|
| `$tile(pv=[x=5])` | Parse error | `$tile(pv='[x=5]')` |
| Prototype reads `$p_color`, but only some calls set it | Copies without `color` in their brackets use the last color set | Set `color` on every call, or give the prototype a fixed default and override it with `color=` on the `$` call |
| `$label("[x=5]")` and expecting the text to be `[x=5]` | The engine treats the string as variables. The copy keeps the prototype's text | Use `text=` for the text and `pv=` for the variables |
| Reading `$p_x` in the `Def` outside a prototype | The value is resolved once when the `Def` runs | Read `$p_...` only inside the prototype body |
| `set(owner=<<p_id>>)` or `prompt(p='… <<p_id>> …')` inside a copy | Read when the anim fires, so every copy gets the latest copy's value | Use `<<%self>>`/`<<%key>>` in values read when the anim fires, and `<<p_...>>` only in values read when the copy is made. See [Make time and run time](#make-time-and-run-time) |

## Related

- [Prototypes](./prototypes.md) — Def, `$` notation, and the make anim
- [Prefixes](./prefixes.md) — `$` references and `$id()` prototype calls
- [Local Variables (vars)](./vars.md) — per-object variables, for values that must not be shared
