# ESG Anim Capability Ladder

*Design-time reference for writing an ESG script: what the base `anim()` alone covers, and the specific, narrow reasons to escalate past it. Replaces the earlier "ESG Pattern Survey," which is archived in the journal repo.*

Date: 2026-08-23
Author's note: this doc exists because an AI-written first pass at cataloguing ESG's idioms (the archived pattern survey) used overcomplicated examples — pattern-matching a problem to a recognized software-pattern name (Factory, State Machine, Observer) pulls toward that pattern's textbook-heavy shape even when a few `anim()` parameters already solve it. `sample-anim-basics.txt` (`../public/scripts/sample-anim-basics.txt`) was written by hand to prove how much the base class covers alone.

## How to use this doc

Read top to bottom only as far as you need. Each tier states the specific capability the previous tier is missing — if nothing below Tier 0/1 applies to what you're building, stop there. Do not read ahead speculatively "in case a later tier is needed later"; escalate only when you hit the actual wall a tier names.

Classic-OOP pattern names (Factory, State, Observer, ...) are deliberately not used as section headers here. If you want the GoF-name cross-reference for recognition purposes, see `oop-pattern-index.md` — a separate, quarantined doc, not the thing to read while designing a script.

## Quick escalation table

| If you need... | Reach for | Tier |
|---|---|---|
| One-shot timed/eventful behavior on a single object | Bare `anim()` parameters | 0 |
| A short beat sequence on one object, no branching/looping | Stacked `anim(...block)` calls, one object | 1 |
| Other objects to react when a variable changes | `!var=event` + `fetch`/`lerp(in=event)` | 2 |
| To spawn a prototype when something happens, decoupled from what triggers it | `make(in=event, proto)` / `\|event=proto` | 3 |
| One parent doing named steps one at a time, pausing/looping/branching on events | `State` workflow | 4 → [sequencing-idioms.md](./sequencing-idioms.md) Idiom 2 |
| The same work repeated per row of a table | `State` + index cursor | 4 → [sequencing-idioms.md](./sequencing-idioms.md) Idiom 3 |
| A generic app-agnostic library of prototypes, reused and specialized per app | `load(block)`, `canvas.loadOrder`, override-by-redefinition | 5 |
| A long experience split across files with its own cleanup | `load(in=event, next)` + `destroy(in=kill)` | 5 → [sequencing-idioms.md](./sequencing-idioms.md) Idiom 4 |
| One custom top-level command wrapping a TypeScript subsystem | Config-driven bridge command | 6 |
| To confirm an LLM response is structurally usable, or route it by content | `validate()` / `compare()` on `&`-parsed JSON | 7 → [validation-mechanisms.md](./validation-mechanisms.md) |
| A swappable, closed vocabulary of visual constants | Themed prototype / palette file | 8 |

## Tier 0 — Bare `anim()`

Every anim — `anim`, `lerp`, `move`, `make`, `destroy`, whatever — inherits the same handful of universal properties from the `Anim` base class: `wait`, `in`, `out`, `set`, `make`, `des`/`destroy`, `block`, `reset`. This is real TypeScript inheritance, not a script convention — see `oop-pattern-index.md` for the source-level confirmation. Knowing these parameters *is* knowing most of what there is to know about structuring an ESG script.

`sample-anim-basics.txt` demonstrates four things with nothing but bare `anim()` calls on plain objects:

```script
// reactive: react to another object dying, pick a new value
anim(in=test.rect.died set='test-rect-x=~-100<100' <)

// completion hooks: die, set a variable, AND fire an event, all on one anim
anim(wait=1000 des set='next.color=~red,yellow,blue,cyan,orange' out=test.dot.died)

// event-gated spawn
anim(click=SELF make=test-dot fetch='color=next.color' <)
```

**Completion hooks are not a separate "pattern."** An anim that finishes can, in the same call, spawn a prototype (`make=`), destroy itself (`des`), set a variable (`set=`), and fire an event (`out=`) — any combination, together. A `lerp` that flies a credit to the score display and only then increments the score (`lerp(dest=scoreComp alpha=0 dur=500 des make=incScore)`) is not a distinct "deferred mutation" mechanism; it's `make=` on an anim like any other. The one thing `make=` gives you that a plain `block` chain (Tier 1) can't: the target resolves through the variable system, so the next step's identity can be data-driven rather than fixed at authoring time. Use `block` when the next step is static; use a completion hook when it needs to be resolved dynamically.

**Inline script-as-callback is also just a property value, not a pattern.** Some anims accept a literal mini-script string as a property, executed when the event fires, instead of referencing a named prototype: `select(off='update(color=#A17AFF)' on='update(color=white)')`. It can nest multiple calls (`contact(onStart='+_(destroy(...)lerp(...))')`). This trades searchability/renaming for locality — fine for a true one-off reaction, worth promoting to a named prototype if it starts recurring or getting complex.

## Tier 1 — Composition in one object

Stack multiple `anim(...)` calls with `block` inside a single container object and they run in sequence — no `State`, no named prototypes, no spawning:

```script
_(id=test-seq
  anim(wait=1000 make=test-rect-1 block)
  anim(wait=1000 out=click.spawn block)
  anim(wait=1000 set='test-rect-x=0' block)
)
```

This is a distinct, more primitive idiom than any of the four sequencing architectures in [sequencing-idioms.md](./sequencing-idioms.md) — that doc's Idiom 1 (`make(wait=N "nextId")`) chains *separate named prototypes*; this chains *sibling anims on one object*, and needs no new objects at all. `block`'s mechanism is the inherited `block` property turning `AnimList` processing into a literal handler chain — see `oop-pattern-index.md`.

**Use when:** a handful of timed/eventful beats belong to one object and nothing needs to branch, loop, or survive past that object's lifetime.

**Escalate past this when:** you need a loop, a branch, exclusive-occupancy semantics (only one "mode" active at a time), or the steps are naturally separate objects/files — see [sequencing-idioms.md](./sequencing-idioms.md)'s decision procedure, which starts by checking whether you're even past Tier 1.

## Tier 2 — Reactive variable binding

Declare `!varName=eventId` once (usually in the top `Def()` block) to associate a global variable with a change-event; any later `set()`/`add()` on that variable fires the event automatically. Consumers subscribe with `fetch(in=eventId key=varName property=text reset)` or `lerp(in=eventId ...)`. Pub/sub over global variables — the single most common idiom in the corpus, and mechanically just the Tier 0 `in`/`out` event bus with variable mutation as the producer.

**Examples:** `echo/echo-init.txt`, `balloons/balloon-hud.txt`, `newsprint/newsprint-init.txt`, `comp/game-score.txt`, `comp/game-timer.txt`

**Prefer this over a synchronous polling gate.** An async operation (preload, RAG lookup) that sets a plain global variable to a sentinel on completion should be waited on with `!sharedAssets=assetsLoaded` + `update(in=assetsLoaded ...)` — event subscription, not `compare(key=sharedAssets literal match=loaded block)`. That `compare(...block)` form (`game/layerControl.txt`) is a synchronous in-sequence barrier, not a fan-out subscription; it's the fallback for the rare case where you need a gate *inside* a sequence, not the first choice for "wait for async completion."

**Discoverability:** whitelist `canvas.vars`/`canvas.events` (opt-in) to catch typos in the `!var=event` declaration at declaration time. The Debug Tools' (`debug/`) Event Map panel renders Var→Event and Event→Consumers live for a running session (`ESGCanvasHandle.getVariableEvents()`/`getEventSubscribers()`) — session-scoped, not a static cross-corpus index, but "jump from a variable to its consumers" is no longer full-text-search-only.

## Tier 3 — Event-triggered spawning

An event triggers a `make()` that instantiates a prototype, decoupling "when to spawn" from "what gets spawned." The plain form needs no indexing: `comp/game-timer.txt`'s `make(in=start.timer "timerInc" reset)` just instantiates a single named container on an event.

When multiple copies of the same prototype need distinct ids (spawning several balloons into a layer), add `id=IDX` to auto-generate a unique id per copy (`prototypes.md` § Auto-Generated IDs) — without it, every copy shares the proto's own id and lookups like `?id()`/`destroy(target=...)` break.

A declarative alternative, `|event=proto` binding (`setEventProto`), spawns a prototype directly on an event without a hand-authored container object. The Debug Tools' (`debug/`) Event Map panel exposes it live (`getEventProtos()`/`getVariableProtos()`). Not yet confirmed whether new code prefers this over the hand-authored container, or both coexist.

**Examples:** `comp/game-timer.txt` (no indexing needed), `balloons/balloon-wave.txt` (`make.balloon`→`$balloon(id=IDX)`, indexed spawn into a layer), `balloons/balloon-mesh-host.txt` (network-relay variant). Also confirmed audio-driven in `ttw/ttw-bass.txt`/`ttw-synth.txt`: `detect(song=... type=amplitude event=X)` turns a beat-crossing into the same spawn idiom.

**Broadcast variant — `timeline()`:** a single `timeline(in=readyEvent "t:eventName,...")` call fires a shared vocabulary of named events at fixed offsets, feeding this same spawn idiom from a cue sheet instead of one trigger event. The simplest reaction is a direct, stateless listener (`ttw/ttw-background.txt`: `rotate(in=logoRot inf vel=10)`); an object needing several distinct reactions to different cue points wraps them in a small `State` (Tier 4) instead — see `ttw-camera.txt`. Only sampled in one app (`ttw/`) so far; unconfirmed whether it recurs in `tour/scene-*.txt` or elsewhere.

**Tentative, thin evidence:** instance k spawned with an anim that targets instance k-1 by ID (`joint(targetA=segN-1 type=distance)`), hand-building a linked list purely through spawn-time ID references. Only confirmed in `physics/sample-joint-3.txt` (7-segment rope) — watch for recurrence outside physics.

## Tier 4 — State machines

Named pipeline steps or a data-driven loop, on one parent, with exclusive occupancy (only one "mode" active at a time). This tier doesn't get re-explained here — [sequencing-idioms.md](./sequencing-idioms.md) Idioms 2 and 3 are the full decision guide, including when *not* to use `State` (most commonly: when Tier 1's `block` chain already covers it).

## Tier 5 — Shared libraries, overrides, and file chains

**Shared component library:** a `comp/` folder holds generic, app-agnostic prototypes (palette, score, timer, rules, game-over). `comp/boot.txt` consolidates the fixed load list so per-game init scripts make one load call instead of repeating several. `canvas.loadOrder='a.txt,b.txt,c.txt'` makes load order an explicit, enforced list (fetches/parses each file fully before the next, stops on first failure) rather than a comment convention. Not yet confirmed whether `boot.txt` itself has been migrated to use `canvas.loadOrder` internally — the Debug Tools' (`debug/`) Causal History panel now has a live load-order timeline (`debug.load` entries) to check this against.

**Examples:** `drift/drift-init.txt`, `recall/recall-init.txt`, `wordladder/wordladder-init.txt`

**Override-by-redefinition ("hook"):** the shared `comp/` library defines specialization points (`newHiscore`, `restartGame`, `quitGame`) that app-specific protos files redefine under the same ID, with the last-loaded definition winning — inheritance via load order rather than syntax. Redefining a prototype id only passes silently with an explicit `_` override prefix; redefining without it raises a warning. `clearPrototypes()` resets registered definitions independently of other globals. Duplication across `drift`/`wordchain`/`wordladder`'s hook overrides (cookie-key string aside) is unchanged, but overrides are no longer silent.

**Examples:** `drift/drift-protos.txt`, `wordchain-protos.txt`, `wordladder-protos.txt`

**File chains as scene/stage handoff** are a sequencing concern, not a reuse concern — see [sequencing-idioms.md](./sequencing-idioms.md) Idiom 4.

## Tier 6 — Bridge commands

A single custom top-level command per app (`echo()`, `hivemind()`, `drift()`, `recall()`, `newsprint()`, `wordladder()`, `balloongame()`, `wordchain()` — app-registered extensions, not in core-anims/anims/util-anims) is invoked once with `Def()`-level globals as named parameters. The bridge does its real work in TypeScript and communicates back purely through ESG events/variables. No documentation yet of how a new bridge command is registered/discovered, or what event/variable contract each bridge exposes — that knowledge lives only in the paired TypeScript.

**Examples:** `echo/echo-init.txt`, `recall/recall-init.txt`, `newsprint/newsprint-init.txt`

**Configurable prototype injection (llm-specific):** global variables named `llm.proto.prompt=<protoId>` / `llm.proto.response=<protoId>` let an app tell the `llm()` bridge which locally-defined prototype to instantiate for its output — dependency injection via named-variable-as-factory-reference. Confirmed llm-only (corpus-wide grep found zero equivalent `.proto.` convention in `echo/`, `hivemind/`, `recall/`, `drift/`, `newsprint/`). Still undocumented in the reference docs despite being load-bearing.

**Examples:** `llm/llm-toast.txt`, `archive/rag/sample-rag-chat.txt`

**Watch item — role-gated menu routing:** `flashcard-menu.txt` uses `switch(key='user.type' case='user:+menuUser' case='admin:+menuCurator' default='+menuCreator')` to fork to entirely different prototype UIs per role. `switch()` itself is a documented core anim (also used in `balloons/balloon-init.txt`); only the role-fork usage is novel, and one instance isn't enough to promote to its own tier — worth revisiting if a second role-routing example turns up.

## Tier 7 — Validation

Confirming an LLM response is structurally usable, and routing it by content once it is, are two different mechanisms layered together, not competing choices. Full decision guide: [validation-mechanisms.md](./validation-mechanisms.md).

## Tier 8 — Themed prototypes / palettes

Prototypes reference a small closed vocabulary of theme variables (`$c.txt.1`, `$c.bg.1`, `$sz.txt.1`, `$a.text`, `$a.bg`) rather than literals. A palette file defines only those variables and loads first, so swapping the file swaps the whole theme. `ballrun/_shared.txt`'s equivalent palette loads at the *bottom* of each level file instead of the top — purposeful, not inconsistent: load order determines z-order, and `_shared.txt` also carries the common button interface, which must sit on top of the scene; `comp/game-palette-1.txt` is variable-only with no z-order implication, so it loads first as a pure dependency.

**Examples:** `comp/game-palette-1.txt`, `palettes/steel-blue.txt` / `high-contrast.txt` / `accessible-modern.txt` / `soft-ocean.txt` (drop-in alternates)

**Still open:** no sampled file demonstrates a palette being chosen conditionally at runtime — unclear whether the accessibility-variant palettes are actually wired to a settings path or are unused/aspirational.

## Open threads

Carried forward from the archived pattern survey — worth picking up if they become relevant, not blocking anything today:

1. Confirm whether `comp/boot.txt` uses `canvas.loadOrder` internally (Tier 5).
2. Check whether new code prefers `|event=proto` over the hand-authored container idiom (Tier 3).
3. Watch for a second role-gated-menu-routing example (Tier 6).
4. Check whether Timeline-Driven Choreography recurs outside `ttw/` (Tier 3).
5. Watch for Chain-Link Constraint recurring outside `physics/` (Tier 3).
6. Confirm whether any `palettes/*.txt` variant is actually runtime-switchable (Tier 8).
7. Document `llm.proto.prompt`/`llm.proto.response` in `llm-anims.md` (Tier 6) — currently load-bearing but absent.
