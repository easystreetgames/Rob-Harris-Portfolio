# ESG Sequencing Idioms: Four "What Happens Next" Approaches

*Study of the four competing control-flow architectures in the esgReact2025 script corpus, with recommendations for when to use each.*

Date: 2026-08-18 (migrated from the journal repo 2026-08-23 as part of the pattern-survey → capability-ladder restructure)
Source: [anim-capability-ladder.md](./anim-capability-ladder.md) Tier 4/5 point here for state-workflow, indexed-loop, and file-chain sequencing
Engine docs: especially [animation-philosophy.md](./animation-philosophy.md), [state-machines.md](./state-machines.md), [prototypes.md](./prototypes.md), [core-anims.md](./core-anims.md) (`make`, `load`), [util-anims.md](./util-anims.md) (`timeline`)
Corpus: `public/scripts/`

This is a recommendation doc, not a new language feature. ESG already has the primitives. The gap is that the Script Reference documents *what the primitives do*, while authors have independently invented *architectures* for "then do the next thing" — and those architectures are chosen per app, not per problem.

## The gap

The Script Reference is clear about four building blocks that can advance a scene:

| Primitive | What the docs say it is for |
|---|---|
| `make` anim + `wait` | Spawn prototype copies over time (particles, trails) |
| Anim `make` / `then` property | Spawn a prototype when *this* anim completes ("the most powerful chaining mechanism") |
| `State` + `update(state=…)` | Apply different ongoing behavior to a parent; behavior trees via `if`/`compare` |
| `load` | Parse another script file into the scene |
| `timeline` | Choreograph timed prototype/event/variable beats from one string |

None of those pages names a sequencing architecture. `state-machines.md` shows a rectangle that rotates clockwise then counterclockwise — *being in a state until it changes*. `prototypes.md` shows `make(wait=1000 'hello')` as delayed spawning, not as a tutorial stepper. `core-anims.md` shows `load(file=… clear)` as content loading, not as scene handoff.

The corpus filled that hole four different ways. A newcomer (or an AI writing ESG) has no way to know which to reach for. That is the actual problem.

**Before reaching for any of these four:** check whether the job is small enough that stacked `anim(... block)` calls in one object already solve it — see [anim-capability-ladder.md](./anim-capability-ladder.md) Tier 1. These four idioms are for when a *named* multi-step architecture is actually warranted, not the default starting point.

## Three questions that pick the idiom

Every "what happens next" choice is three decisions. Answer them in order; the idiom falls out.

1. **Clock — what advances "next"?**
   Wall-clock time · a named event (user, anim `out`, async done) · a data cursor (index into CSV/array) · a file finishing and handing off
2. **Container — where does "next" live?**
   Another named prototype in this file · a sibling `State` on the same parent · the next row of a table · a different file
3. **Topology — what shape is the path?**
   Straight line · loop · branch

| Clock | Container | Typical topology | Idiom |
|---|---|---|---|
| Time | Named prototype, same file | Linear | **1. Timed `make` chain** |
| Event (or mixed event/time) | Sibling `State` on one parent | Linear, loop, or branch | **2. State workflow** |
| Data cursor | Sibling `State` + index var | Loop (or jump-branch) | **3. Indexed data loop** |
| Event / time / click | Next file | Linear or branch | **4. File chain** |

Idiom 3 is a specialization of idiom 2 (same `State` construct, plus a cursor). It is listed separately because the *problem* is different — "for each row" is not "do step A then step B." Treating them as one idiom is how authors end up stuffing a CSV walk into a pile of named states, or vice versa.

## Idiom 1 — Timed `make` chain

**Problem:** A short linear beat sequence in one file. Each beat is a visual or instructional object; when its time is up, spawn the next.

**Mechanics:** Named prototypes, each ending in `make(wait=N "nextId")`. The first is instantiated at parse/`$proto()` time; the rest exist only as definitions until spawned.

Canonical shape, from `tut/intro.txt`:

```
$msg(id=msg0 … make(wait=3000 "msg1"))
$msg(id=msg1 … make(wait=2000 "msg2"))
$msg(id=msg2 … make(wait=2000 script=$example) make(wait=4000 "msg3"))
…
$msg0()   // kick the chain
```

**What the engine actually provides:** The `make` *anim* (`core-anims.md`, `prototypes.md` § The Make Anim) plus the universal `wait` property. Docs frame this as "create copies over time." Using it as a named-step sequencer is a corpus convention, not a documented pattern.

Do not confuse this with two nearby tools:

- The Anim **`make` property** (`then` / `proto`) — spawn on *this anim's completion*. That is local chaining ("fly-then-apply" — see [anim-capability-ladder.md](./anim-capability-ladder.md) Tier 0), not a sequence architecture.
- `make(count=N interval=…)` — a spawner, not a stepper. Same anim, different job.

**Use when:**

- The clock is time, and you can write the delays in the script.
- The whole sequence fits in one file and is a handful of named beats.
- Each step *is* a new object (a message, a demo, a caption), not a new mode of an existing object.
- You do not need to loop, branch, or wait on a human/async result.

**Do not use when:**

- A step must wait for a click, an LLM, or a completion event — `wait=N` cannot express "until." Reach for idiom 2 or 4.
- The sequence is a list of similar items from data — idiom 3. Hardcoding `msg0`…`msgN` for N rows is the failure mode.
- The next beat is a whole scene with its own objects to tear down — idiom 4.
- You need exclusive occupancy (only one mode of this object active) — that is what `State` is for.

**Compose with idiom 4:** `tut/init.txt` is the model. Inside a lesson, `intro.txt` chains messages with `make(wait=…)`. Between lessons, a CONTINUE button does `load(in=click.continue clear path=$next.path)`. Time-driven beats stay in-file; page turns are file loads. `intro.txt` even publishes `next.path="tut/objects-1.txt"` so the file-chain has a single, obvious hook.

## Idiom 2 — State workflow ("chained logic state machine")

**Problem:** A multi-step process on one parent that must run *one step at a time*, often pausing for a human or an async result, often looping.

**Mechanics:** An invisible parent (`_(id=machine …)`) holds named `State` children. Each state does its one-shot work (`llm(… b)`, `browse(…)`, `make(…)`), then `update(state=next)` — frequently gated `in=` an event. Only one state is active; transitioning stops updating the old state's anims and restarts the new state's. The old state's async work is cancelled: a `prompt`, `memory` or `load` it started writes nothing (see [state-machines.md](./state-machines.md#switching-state-cancels-async-work)).

Canonical shape, from `archive/llm/sample-llm-trivia-reviewer.txt` (the file itself comments `// chained logic state machine`):

```
_(id=machine
  state(id=p1  llm(… b)  browse(…)  update(in=toastClosed state=p2))
  state(id=p2  llm(… b)  browse(…)  update(in=toastClosed state=p3))
  state(id=p3  …                     update(in=toastClosed state=p4))
  state(id=p4  …  browse(in=toastClosed … close b)  update(state=p1))
)
```

Same shape in `archive/llm/sample-llm-poem.txt` (`p1→p2→p3→p1` gated on `llmDisplayClear`) and `archive/rag/sample-rag-chat.txt` (`listen→find→prompt→listen`, with helper prototypes that `update(state=machine.…)`).

**What the engine actually provides:** The `State` object (`state-machines.md`). Docs describe two constructs:

1. **State machine** — ongoing behavior while in a state (rotate forever; after 5s, switch). Qualities named in the docs: *transitioning between states* and *animating in a state until it changes*.
2. **Behavior tree** — `if`/`compare` watching a blackboard every frame, switching the parent into a matching state.

The corpus workflow use is a third construct on the same syntax: **named pipeline steps**. Each state is one-shot work + an explicit handoff, not "behave this way until interrupted." That is a legitimate dual-use, not a misuse — `State`'s exclusive occupancy is exactly what a pipeline needs — but it is not what the reference pages teach. `animation-recipes.md` § State Machine Patterns is closer (timer-based `active→warn→expired`) but still frames states as *behaviors*, not *procedure steps*.

Contrast with documented/reactive `State`, which is *not* this idiom:

- `game/layerControl.txt` — view router: `mainMenu` / `game` / `usMap` are modes of the app, with listeners that stay armed.
- `ballrun-*.txt` — a platform is `left`/`center`/`right`.
- `ttw-camera.txt` — camera jumps to a named pose on an event.

If the parent should *keep doing something* until an event, that is reactive State. If the parent should *do this once, then go to the next named step*, that is workflow State.

**Use when:**

- Steps share one parent / one UI surface (the machine, the display, the review window).
- The clock is an event: `toastClosed`, `llmDisplayClear`, `newPrompt`, `pass`/`fail`.
- You need a loop (`update(state=p1)`) or a branch (`if` / `compare` true/false as a state name).
- Exclusive occupancy matters: starting step 3 must stop step 2's anims from running. It stops their frame updates only; a reply step 2 is still waiting for will still land.

**Do not use when:**

- The steps are a walk over a table — idiom 3. Named `p1`…`pN` for N identical rows is the failure mode (trivia reviewer is *different work per state*; regression tests are *the same work, next row*).
- Each step is a visually distinct scene that must be destroyed — idiom 4. States do not clean up a previous file's objects.
- The sequence is a few timed messages with no pause or branch — idiom 1. A state machine is ceremony.
- The whole thing is a handful of `anim(...block)` calls on one object with no branching or looping — that's Tier 1 of [anim-capability-ladder.md](./anim-capability-ladder.md), not even idiom 1.
- You are tempted to copy `travel/eval-agent.txt`. That file is a confirmed failed AI-written script (`||`, string `+`); do not treat it as a reference.

**Authoring note:** Name the parent `machine` (corpus convention in the LLM samples) and comment it as a chained-logic / workflow machine so it is not read as a behavior tree.

## Idiom 3 — Indexed data loop

**Problem:** Process a list of rows (test cases, story nodes, whatever lives in CSV/TSV/array) one at a time, doing real work per row, until the list is exhausted — or jump to a row chosen at runtime.

**Mechanics:** Idiom 2 plus a cursor. A `State` machine holds `testIndex` / `stepId`, looks up `^table[$index][col]`, does the work, then either increments and returns to a load state, or jumps the index and rebuilds.

Canonical linear loop, from `test/regression-test.txt`:

```
State(id=load     … load(path=^testScripts[$testIndex][path] b) → testing)
State(id=testing  update(in=pass state=success)  update(in=fail state=failure))
State(id=success  add(key=testIndex v=1)
                  if ("testIndex<$testScripts.length" true=load false=complete))
State(id=complete …)
```

Canonical jump-branch, from `pickapath/pick-init.txt`:

```
set(stepId=^paths[$stepId][$p_chosenLink])
make("prepareData")     // re-read story/options for the new stepId
```

Pick-a-path is the same cursor idea with a non-linear topology: the next index comes from the chosen link column, not `index+1`. Each option button sets that column with `make("selectPath[chosenLink=link1]")`, which writes the [prototype variable](./proto-variables.md) `p_chosenLink`.

**What the engine actually provides:** `State` + `add` + `if`/`compare` + CSV `^` lookup (`csv.md`). There is no `for`. The docs never assemble these into an iteration pattern. This is the corpus's answer to "ESG has no loop over data."

**Use when:**

- The work is *the same shape* for every item; only the data changes.
- The source of truth is a table (CSV/TSV) or an array, not a list of differently-named states.
- You need "until done" (`index < length`) or "jump to node N."

**Do not use when:**

- Each step is a different kind of work (generate question / reviewer 1 / reviewer 2). That is idiom 2 with named states, not an index.
- The "list" is a sequence of files with different prompts/schemas — idiom 4. An index over `novel-1.txt`, `novel-1a.txt`, `novel-2.txt` would hide the branching review loop those files already express.
- There is only one item, or the items are a few hardcoded beats — idiom 1.

**Gold sample of choosing wrong, then right:** `pick-init.txt` still contains the discarded alternative, commented out:

```
// load(in=click.option2 wait=250 path=$option2Data out=killStory make=story)
```

That would have been idiom 4 (a file per node). The live code keeps all story rows in `paths.tsv` and jumps `stepId`. Same game, two architectures; data-driven index won because the nodes are uniform.

**Compose with idiom 4:** the regression tester *is* a file chain inside a data loop — each row's `path` is `load()`-ed, then the machine waits `in=pass`/`in=fail`. The index owns *which* file; `load` owns *getting it in*. That is the right split when the rows are scripts, not fields.

## Idiom 4 — Event-gated file chain

**Problem:** A long experience is naturally split into files (editability, distinct visual inventories, distinct prompts/schemas). Stage N must hand off to N+1 and not leave its objects behind.

**Mechanics:** Stage N fires a completion event (or waits, or listens for a click). A `load(in=event, 'next/file.txt')` pulls in stage N+1. Each stage destroys its transients on a paired kill event (`destroy(in=killSceneN)`). Incoming stages often fire that kill as they fade in, so handoff and cleanup are the same protocol.

Canonical linear scene chain, from `tour/scene-01.txt` → `scene-02.txt`:

```
// scene-01
make(wait=2000 'scene1FX')
load(in=fxDone 'tour/scene-02.txt' b)
destroy(in=killScene1)

// scene-02 (scrim)
lerp(alpha=1 dur=2000 out=killScene1 b)     // incoming scene kills the previous
load(wait=5000 'tour/scene-03.txt' b)
destroy(in=killScene2)
```

Canonical branched content pipeline, from `llm/validate/novel-1a.txt`:

```
compare(key=approved lit match=&validatedJson.reviewStatus
  false=reviewConcept true=conceptApproved)
_(id=reviewConcept   load(in=click.responseObj "llm/validate/novel-1b.txt"))
_(id=conceptApproved load(in=click.responseObj "llm/validate/novel-2.txt"))
```

`novel-1b.txt` loads `novel-1a.txt` again (revision loop). File chaining can loop and branch; it is not only linear.

**What the engine actually provides:** `load` (`core-anims.md`) plus universal `in` / `wait` / `out`. Docs show `load(file=… clear)` and `load(… key=)` for content/data. The scene-boundary protocol — completion event, load next, destroy on kill — is entirely a corpus convention. `tut/init.txt`'s `load(… clear path=$next.path)` is the aggressive variant: wipe the scene, then load the next lesson.

Two flavors of gate, both valid:

| Gate | Example | When |
|---|---|---|
| Event | `load(in=fxDone 'tour/scene-02.txt')` | Next file must not start until this file's work (FX, LLM, click) is done |
| Time | `load(wait=5000 'tour/scene-03.txt')` | Choreographed cutscene; no completion signal needed |
| Click | `load(in=click.responseObj "…/novel-1a.txt")` | Human-in-the-loop between pipeline stages |
| Branch | two `load(in=click.4a/4b …)` in `tour/scene-03.txt` | Player/reviewer chooses the next file |

**Use when:**

- Each stage has a different object inventory, prompt, schema, or reason to be edited in isolation.
- You need a cleanup protocol (`killSceneN`, `clear`) so scenes do not pile up.
- The chain is long enough that one file would be unreadable (tour, novel pipeline, tutorial pages).
- Handoff can be an event, a click, or a delay — `load` accepts all of them.

**Do not use when:**

- The next step is another mode of the *same* object — idiom 2. Loading a file to change a machine's state is the heavy hammer.
- The stages are rows of the same table — idiom 3 (unless each row *is* a script path, as in the regression tester).
- The sequence is a few timed beats in one scene — idiom 1. You will invent kill events you do not need.

**Load-bearing cleanup:** without `destroy(in=killStageN)` (or `load(… clear)`), objects accumulate. Tour's `killSceneN` events *are* the architecture. If you cannot name the kill event, you are not done designing the handoff.

**Compose with idiom 1:** tour scenes are file chains whose *internals* are timed `make` beats (`make(wait=2000 'scene1FX')`). File chain for the stage; `make(wait=)` for the beat inside the stage.

## Related tools that are not a fifth idiom

These show up next to sequencing and get mistaken for it.

**`timeline()`** — a score, not a control-flow architecture. One string of `time:action` entries (absolute or `rel` deltas) that spawn prototypes, fire events, or set variables. Documented in `util-anims.md` as "choreographed sequences, cutscenes, or synchronized events." Corpus: `balloons/balloon-wave.txt` (countdown then balloon spawns), `ttw/ttw-timeline.txt`, `sample-timeline*.txt`. Prefer this over a `make(wait=)` chain when the beats are *not* named objects that need their own definitions — just timed events on a clock. It does not loop, branch, wait on a human, or load a file. If you need those, `timeline` can *emit* the event that idiom 2/4 listens for (`make.balloon` → factory). That is composition, not a replacement.

**`compare(… block)` async gate** — wait *inside* a sequence until a flag is set (`game/preloader.txt` + `game/layerControl.txt`: `compare(key=sharedAssets literal match=loaded block)`). This is a barrier, not a stepper — and it's the fallback case, not the first choice: prefer Reactive Variable Binding (`!var=event`, see [anim-capability-ladder.md](./anim-capability-ladder.md) Tier 2). Pair `compare(...block)` with idiom 2 (as layerControl does) rather than treating it as its own "what happens next."

**Anim `make` property ("fly-then-apply")** — `lerp(… des make=incScore)`. Local completion chaining. Use it to attach a consequence to an animation, not to structure a multi-step experience.

**Event-triggered factory** — `make(in=triggerEvent, "…")` or `|event=proto`. Decoupled spawning, not sequencing — see [anim-capability-ladder.md](./anim-capability-ladder.md) Tier 3. The factory does not decide what happens next; something else fires the event.

## Decision procedure

Walk this in order. Stop at the first yes.

0. **Is this small enough for a handful of `anim(...block)` calls on one object, no branching or looping?** → Don't build any of the four idioms. See Tier 1 of [anim-capability-ladder.md](./anim-capability-ladder.md).
1. **Is the work "for each row of a table"?** → Idiom 3 (indexed loop). If each row is a script path, `load` inside the loop (regression tester). If each row is fields, rebuild UI from the row (pick-a-path).
2. **Is the next thing a different file with its own objects/prompt/schema, and does the current file need to die?** → Idiom 4 (file chain). Pick the gate: event, click, or `wait`. Name the kill event.
3. **Must this parent do one named step at a time, pause on an event, loop, or branch, without loading a file?** → Idiom 2 (state workflow). Name the parent `machine`.
4. **Is it a short, timed, in-file beat sequence whose steps are new objects?** → Idiom 1 (`make(wait=N "next")`). If the beats are just events/spawns with no per-beat prototype, use `timeline()` instead.
5. **Still unsure?** You are probably composing: idiom 4 around 1 (tour, tutorial pages), idiom 2 around `load` (regression tester), idiom 4 around a compare-branch (novel review loop). Compose; do not invent a new dialect.

## What to put in the Script Reference (recommendation)

Do not add a new anim. Document the architectures next to the primitives they reuse:

- In `prototypes.md` / `animation-recipes.md`: **Timed step chain** — `make(wait=N "nextId")` as a tutorial/cutscene stepper, distinct from particle `make(count interval)`. Point at `tut/intro.txt`. Mention `timeline()` as the score-shaped alternative.
- In `state-machines.md`: a third heading, **Workflow / pipeline**, alongside State Machine and Behavior Tree. Point at `archive/llm/sample-llm-trivia-reviewer.txt` and `archive/llm/sample-llm-poem.txt`. One sentence: exclusive occupancy is why State is the pipeline primitive, even when each state is one-shot.
- In `csv.md` or `state-machines.md`: **Indexed iteration** — cursor + `if (index < length)` + `^table[$index]`. Point at `test/regression-test.txt`. One sentence that pick-a-path is the jump variant.
- In `core-anims.md` `load`: **Scene / stage handoff** — `load(in=doneEvent, next)` + `destroy(in=killStage)`. Point at `tour/scene-01.txt` and `tut/init.txt` (`clear`). Warn that skip-cleanup piles scenes.

Until those pages exist, this file is the decision guide.

## Short recommendations

- **Pick by problem shape, not by which app you last copied.** The four idioms are not taste. They are clocks and containers.
- **Idiom 3 is not optional sugar on idiom 2.** If you have a table, use a cursor. If you have differently-named steps, use named states.
- **File chain is a scene boundary, not a function call.** If you do not need cleanup or isolation, you do not need a new file.
- **`timeline()` is the missing "score" for idiom 1**, not a rival to State or `load`.
- **Compose on purpose.** Tutorial = 1 inside 4. Tour = 1 inside 4. Regression = 4 inside 3. Novel review = 4 with a compare-branch. Those are the stable combinations in the corpus.
- **Do not use `travel/eval-agent.txt` as a sequencing example.** Invalid operators; failed AI script.
