# Set and Fetch

There are two separate ways to move values between [global variables](./prefixes.md#-global-variable-references), [local variables](./vars.md), and object properties:

- The **set** and **fetch** properties, inherited by every anim from the [basic anim](./core-anims.md#basic-anim-parameters). They fire once, when the anim they're attached to completes — piggybacking on any anim's existing timing (`wait`, `in`, `reset`, etc.) instead of needing a dedicated anim.
- The **set()**, **local()**, and **fetch()** anims — standalone commands with their own parameters (`target`, `key`, `property`, `local`), used when the property shorthand isn't flexible enough.

Both pairs read and write the same stores (`globalVariables`, an object's `vars`), so picking between them is mostly about how much control you need. See [the comparison](#choosing-between-the-property-and-anim-forms) at the end.

## The `set` Property (Base Anim)

Every anim accepts `set='key1=value1 key2=value2'` — a space-separated list of **key=value** pairs applied to global variables when the anim completes. Values are resolved through the normal [prefix pipeline](./prefixes.md) (`$`, `~`, `<<...>>`, etc.), the same as any other property.

```script
// --- set property ---

Def(
  next.color=purple
)

// each time this dot dies, pick a new random color for the next one
Circle(r=10 id=test-dot x=~-100<100 y=~-100<100
  anim(wait=1000 des set='next.color=~red,yellow,blue,cyan,orange' out=test.dot.died)
)
```

The `set` property is always **global** — there is no `local` variant of it. To write to an object's own `vars` on completion, use [local()](#the-local-anim) instead.

## The `fetch` Property (Base Anim)

Every anim also accepts `fetch='property1=key1 property2=key2'` — the **reverse** orientation from `set`: each pair is `property=key`, reading the global variable named `key` and applying it to `property` on the object that owns the anim.

```script
// --- fetch property ---

Def(
  next.color=purple
)

// clicking spawns a dot, then copies the current "next.color" onto itself
Text(id=spawn "CLICK ME" y=150
  anim(click=SELF make=test-dot fetch='color=next.color' <)
)
```

> **Gotcha:** `set` reads as `key=value` (left side is the global var); `fetch` reads as `property=key` (left side is the object property, right side is the global var). Mixing up the two orientations is the most common mistake when using these shorthand properties.

Prefix the key with `%` to read from the object's own **local** vars instead of global variables:

```script
// --- fetch property, local ---

Circle(
  local(color='red')
  anim(wait=500 fetch='color=%color')
)
```

Unlike `set`, the base `fetch` property always applies to the anim's own object — there's no `target`. Use [fetch()](#the-fetch-anim) when you need to target a different object.

## The `set()` Anim

`set()` is the standalone command version of the `set` property. Because it's a full anim, it can be triggered by an event (`in=`), repeated (`reset`), block subsequent anims (`block`), and so on — it isn't limited to firing only on some other anim's completion.

```script
// --- set() anim ---

Rect(id=testobj local='status=working' w=200
    state(id=cw rotate(vel=-45 inf))
    state(id=ccw rotate(vel=180 inf))
)

// change a global-scoped var over time
_(
  set(wait=3000 local.testobj.status=ready b)
  set(wait=3000 local.testobj.status=busy b)
)
```

### Writing Locally with `local`

Add the `local` flag to write to the **current object's own `vars`** instead of global variables:

```script
Circle(id=ball
  set(local speed=5 direction=right active=true)
)
```

`set(local.objectId.property=value)` is a different, unrelated mechanism — a **reserved global key** (`local.` prefix on the key itself) that lets you target another object's vars **by id**, from anywhere, without needing the `local` flag or being inside that object's own definition. See [vars.md](./vars.md#setlocalobjectidpropertyvalue).

### Reserved Keys and Bindings

Beyond ordinary variables, several global variable keys are reserved to trigger system behavior when set via `set()` — canvas control (`canvas.bg`, `canvas.scene`, `canvas.freeze`, ...), asset registration (`img.*`, `sheet.*`), and load ordering (`canvas.loadOrder`). See [prefixes.md](./prefixes.md#reserved-global-variable-keys) for the full list.

`set()` is also how **bindings** are declared — associating a global variable or event with something that should happen automatically:

```script
// fire an event whenever a global variable changes
set(!playerHealth=healthChanged)

// create a prototype whenever a global variable changes
set(+enemySpawned=spawnEffect)

// create a prototype whenever an event fires (no variable required)
set(|enemyDied=deathBurst)
```

See [prefixes.md](./prefixes.md#global-variable-association-prefixes) for the full syntax, plus the `canvas.vars`/`canvas.events`/`canvas.protos` whitelists that guard bindings against typos.

## The `local()` Anim

`local()` is `set()` with the `local` flag permanently forced on — it always writes to the current object's `vars` and can't be switched back to global. Use it instead of `set(local ...)` when locality is the whole point, so a stray removal of the `local` flag can't silently repoint the write at global variables.

```script
// --- local() anim ---

Circle(id=ball
  local(speed=5 direction=right active=true)
)

_(local(result=42 computed=true))
```

## The `fetch()` Anim

`fetch()` is the standalone command version of the `fetch` property, with three extra capabilities the base property doesn't have: it can target a **different** object (`target`), it can be triggered/repeated like any anim (`in=`, `reset`), and it can read from the source object's **local** vars instead of global (`local`).

### Parameters

- `target` / `t` (string): id of the object to set the property on (default: self)
- `key` / `keyIn` / `k` (string): name of the variable to read the value from
- `property` / `prop` / `p` (string): name of the property to set on the target (default: `text`)
- `local` (boolean): if true, reads `key` from the vars of the object the anim is attached to, instead of global variables

```script
// --- fetch() anim ---

// fetch a global variable onto this object's own text property
Define(playerScore=1500)
Text(text='Score: 0'
  fetch(key='playerScore' property='text')
)

// fetch onto a different target object, reacting to an event
Text(id='levelDisplay' text='Level: 1')
Define(currentLevel=3)
Empty(
  fetch(in=level.changed target='levelDisplay' key='currentLevel' property='text' reset)
)

// fetch from a local variable instead of global
Circle(
  local(color='red')
  fetch(key='color' property='color' local)
)
```

## Choosing Between the Property and Anim Forms

| | `set` / `fetch` property | `set()` / `local()` / `fetch()` anim |
|---|---|---|
| Attaches to | Any anim, fires on **that anim's** completion | Itself an anim - has its own `wait`/`in`/`reset`/`block` |
| Can repeat | Only if the anim it's attached to repeats | Yes, via its own `reset` |
| Can react to an event | Only if the anim it's attached to listens via `in=` | Yes, directly via its own `in=` |
| `set` scope | Global only | Global, or local with the `local` flag (`local()` forces it) |
| `fetch` scope/target | Global or local (`%key` prefix); always targets its own object | Global or local (`local` flag); can `target` another object |
| Best for | Piggybacking a var update on an anim you already have | Dedicated, event-driven, or repeating variable/property sync |

## See Also

- [Prefixes](./prefixes.md) - variable notation, reserved `canvas.*` keys, and the `!`/`+`/`|` binding prefixes
- [Local Variables (vars)](./vars.md) - the full local-variable reference, including `set(local.objectId.property=value)`
- [The Reset Property](./reset.md) - repeating anims, including `set()` used inside an `if()` state-check loop
- [Core Anims](./core-anims.md#set) - concise parameter listings for `set` and `fetch`
