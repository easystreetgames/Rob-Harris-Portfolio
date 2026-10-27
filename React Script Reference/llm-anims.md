# LLM Anims

LLM anims provide AI-powered functionality for prompts, embeddings, validation, and RAG (Retrieval Augmented Generation) operations.

**Note:** All anims inherit [basic anim parameters](./core-anims.md#basic-anim-parameters) (wait, in, out, block, destroy, reset, make, set) which are not repeated in each section below.

## prompt / llm

Executes LLM prompts and handles responses. Supports multiple AI providers (Anthropic, Gemini, OpenAI, Ollama) with conversation management, model selection, and response handling through global variables. With no model available (or a failed call) it uses an authored `fallback=` instead — see [LLM tiers and fallback](#llm-tiers-and-fallback).

### Parameters for prompt

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- prompt / p / text (string): the prompt text to send to the LLM
- response / res (string): variable name to store the response (default: 'response')
- model (string): specific model name to use (overrides default)
- clearMessages / clear / clearMsgs (boolean): if true, clears conversation history before this prompt
- providerType / provider / llm (string): AI provider to use ('anthropic', 'gemini', 'openai', 'ollama')
- port (number): port number for local providers like Ollama
- fallback (string): authored reply used when there is no model (`llm.tier=none`) or the call fails. `<<var>>` placeholders are resolved at that moment, so `<<llm.error>>` shows the reason. Without it, a failure leaves the response empty and the `llm.proto.response` prototype is not spawned
- local (boolean): `response=`, `llm.error`, `prompt_raw` and `prompt_resolved` go to the owner object's local vars instead of globals, so several objects can ask at once (see [Concurrent asks](#concurrent-asks)). `llm.used.*` and the `llm.proto.*` prototypes stay global
- word (boolean): the reply, or the `fallback=`, is cut to its first word, lowercased, without surrounding punctuation (`Sailor.` → `sailor`), so a one-word answer compares cleanly against a stored word. A reply with no word leaves the response empty

### Cancelling a reply

A prompt's request is aborted when its [State](./state-machines.md#switching-state-cancels-async-work) is exited, when the prompt restarts (re-entering the state, or `reset`), or when its object is destroyed. The aborted reply writes nothing: no `response=` var, no `llm.error`, no `fallback=`. A restarted prompt sends again, and only that new reply ends the step.

Separate prompts are not cancelled by each other. If a second prompt (another object, or a new copy of a proto) can start before the first one returns, the first reply can still overwrite the second one's globals. Use `local`, or disable input while a request runs.

### Concurrent asks

Each `prompt` waits for its own request, so several can be in flight at once (e.g. one per copy of a proto) and each gets its own reply. Without `local` they all write the same globals, so the last reply to land wins. With `local`, each reply, `llm.error` and resolved prompt go to the object that ran the prompt. Use `<<%key>>` / `<<%self>>` in `p=` and `fallback=` to read that object's vars, and `out=<<p_id>>.back` so a listener knows whose reply arrived:

```
Def(
  _(id=asker
    prompt(local clear p='Describe <<%self>> in one line.' fallback='<<%self>> is quiet.' response=r out=<<p_id>>.back b)
  )
)
$asker(id=apple pv='[id=apple]')
$asker(id=banana pv='[id=banana]')
```

React reads the reply from the owner on the `out=` event (`getObjectById('apple').getVar('r')`). `!var` change notify only watches globals, so it does not fire for `local` replies.

- Asks that share a provider share its conversation history. Give each concurrent ask `clear`; without it, an ask's request also carries the other asks' questions.
- Ollama runs up to `OLLAMA_NUM_PARALLEL` requests at once and queues the rest on the server. Queued asks still come back to the right owner, just later.

### Example: prompt

```script
// Basic LLM prompt
Define(prompt1='Write a haiku about coding')
Text(
  llm(p=$prompt1 make='showResponse')
)

Def(id=showResponse
  Text(text=$response y=100)
)
```

```script
// Clear conversation and use specific model
Text(
  llm(clear p='Explain quantum computing' model='llama3.1:8b')
)
```

```script
// Chained prompts with state management
Define(
  prompt1='Write a joke'
  prompt2='Explain your last joke'
)

_(id=conversation
  state(id=step1
    llm(p=$prompt1 make='showResponse')
    update(in=responseReady state=step2)
  )
  state(id=step2
    llm(p=$prompt2 make='showResponse')
  )
)
```

```script
// Prompt with response filtering
Text(
  llm(p='Create a JSON task list' block)
  filter(keyIn='response' filter='json' keyOut='jsonData')
  update(text=$jsonData)
)
```

### Toast Prototypes for Prompt/Response

Setting the global variables `llm.proto.prompt` and `llm.proto.response` names a prototype to spawn automatically whenever any `llm`/`prompt` anim sends a prompt or receives a response — useful for a reusable "thinking..."/response toast without wiring `make=` on every prompt call individually. Both are optional and independent.

```script
Define(
  showPrompt=Text(text='Sending...' y=200 lerp(alpha=0 dur=1000 des))
  showResponse=Text(text=$response y=200 lerp(alpha=0 dur=1000 des))
)

Def(
  llm.proto.prompt=showPrompt
  llm.proto.response=showResponse
)

Text(
  llm(p='Write a haiku about code.')
)
```

### LLM tiers and fallback

Every LLM experience should be playable with no model, better with a local model, and better again with a cloud key. The `llm.tier` global says which of these the **selected provider** (`llm.provider`; unset means Ollama) can deliver:

| `llm.tier` | Meaning |
| --- | --- |
| `none` | The selected provider can't answer: Ollama is selected but didn't answer, or a cloud provider is selected without a key. Always `none` in the headless harness while Ollama is selected. |
| `local` | Ollama is selected and answered on `localhost:11434` (a non-localhost page needs `OLLAMA_ORIGINS` set to allow it). |
| `cloud` | Gemini, Anthropic or OpenAI is selected and has a key. A key for a provider that isn't selected doesn't count. |

The tier can change during a session: it updates whenever `llm.provider` is set (by the page or by a script's `set()`) and when the page saves a key. Whether Ollama is running is checked only once, at page load (asynchronously, so `llm.tier` reads `none` until that check finishes). `prompt` waits for the check, then uses the tier as it is at that moment, so a provider or key change made after page load counts (fixed 2026-10-06; before, `prompt` used the tier from page load).

`prompt` with no reply:

- At `llm.tier=none`, `prompt` doesn't send a request. It goes straight to the fallback. A script `provider=` or `port=` still forces the call.
- Whether the request was skipped or failed, `llm.error` gets the reason (e.g. `No model available`) and `fallback=` becomes the response. The `llm.proto.response` prototype spawns as usual, so anything listening for the reply still runs.
- After a successful reply, `llm.error` is set to `""`.
- When the request is made, `llm.usedProvider` and `llm.usedModel` are set to the provider and model it actually went to (e.g. `ollama` / `llama3.1:8b`). A failed call still shows what it tried. When the request is skipped they are `none` and `""`. These are outputs. To choose a model, set `llm.provider` / `llm.model` or use `provider=` / `model=`.

```script
// Same flow at every tier: the fallback is the no-model reply
Define(
  showResponse=Text(text=$response y=200)
)

Def(
  llm.proto.response=showResponse
)

_(
  prompt(p=$question fallback=`The oracle is silent. (<<llm.error>>)`)
)
```

When the no-model game should differ by more than reply quality, branch on `llm.tier` itself (e.g. with [compare](./compare-anim.md)) and write a separate path for `none`.

## rag

Performs Retrieval Augmented Generation by finding relevant memories and using them to enhance LLM prompts. Combines memory search with prompt execution for context-aware AI responses.

### Parameters for rag

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- prompt / p / text (string): the prompt text to send to the LLM with memory context

### Example: rag

```script
// Build knowledge base then use RAG
Text(
  memory(clear)
  memory('[Rob/person] is a [game developer]')
  memory('[Rob] works for [Yahoo]')
  memory('[Rob] is writing a [Solitaire game]')
  memory('[Yahoo] is a [company]')
  rag(p='What does Rob do for work?')
  update(text=$response)
)
```

```script
// RAG with conversation flow
_(
  // First populate memory
  memory('[Paris/city] is the [capital] of [France]')
  memory('[France/country] is in [Europe]')
  memory('[Eiffel Tower] is in [Paris]')

  // Then use RAG for informed responses
  rag(p='Tell me about Paris landmarks')
  update(text=$response y=100)
)
```

## decide

Asks the local Ollama decision model `nimble` (Bespoke-Nimble-9B, installed as `nimble:latest`) one question about a piece of text. Nimble is not a chat model: it is called at `POST http://localhost:<port>/v1/systemone`, so `prompt`'s provider, tier and `llm.provider`/`llm.model` settings do not apply. A call takes about 5-15 s (the first one loads the model). The anim blocks until the answer arrives, so `continue` and sequencing work as with `llm`.

With `provider=vercel` the same question goes to TypeSafe AI's decision model Jev (`typesafe-ai/jev`) on the Vercel AI Gateway (`POST https://ai-gateway.vercel.sh/v1/evaluate`), called straight from the browser. Its key is the `vercel` entry in the browser key store (`llmApiKeys`), entered in the LLM Chat model picker's Vercel key field, which appears when the page's script sets `llm.needsVercel=1`. Results and errors are the same as with nimble; a missing key is an error (`Vercel AI Gateway API key is required`). Details: `documents/jev-vercel-notes.md`.

```
_(decide(text=$plea ask='Is this convincing?' provider=vercel response=yes b))
```

### Parameters for decide

- All [basic anim parameters](./core-anims.md#basic-anim-parameters). `out=` is the anim's event as usual, so the result variable is named with `response=`.
- text (string): the text being judged. Supports `<<var>>` interpolation.
- ask (string): the question. Supports `<<var>>` interpolation.
- choices (string): makes a choice question. `label=description` items separated by `|`; an item without `=description` uses its label as the description.
- levels (string): makes a score question. 2 to 10 level names separated by `|`, lowest first.
- response / res (string): the global that receives the answer (default `decide`).
- provider (string): `ollama` (default, nimble) or `vercel` (Jev on the Vercel AI Gateway).
- model (string): Ollama model name (default `nimble`). With `provider=vercel`, the gateway model id; left at `nimble` it means `typesafe-ai/jev`.
- port (number): Ollama port (default 11434). Not used with `provider=vercel`.

The type is inferred: `choices` is a choice question, `levels` a score question, otherwise yes/no.

### Results

| Type | `response` | Extra |
| --- | --- | --- |
| yes/no | the yes probability, 0..1 | |
| choice | the winning label | `<response>.confidence` |
| score | the score, 0..levels-1 (a number between levels) | `<response>.label`, the nearest level's name |

### Errors

Like `prompt`: the reason goes to `llm.error` (cleared to `''` on success) and the console, the result variable (and its `.confidence` / `.label`) is set to `''`, and the anim finishes so the script does not hang. Causes include Ollama not running, a missing or rejected Vercel key, an unknown model, a malformed `choices=`/`levels=`, or an `{"error": ...}` reply. A missing `text=` or `ask=` logs a warning and finishes without a call.

## embedding / memory

Manages memory graphs and vector embeddings for AI knowledge storage. Creates entities, relationships, and observations that can be searched and retrieved for context-aware AI interactions.

### Parameters for embedding

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- text / txt (string): text content to process for memory storage
- find (string): search term to find related memories
- related (string): find memories related to a specific entity
- clear / clr (boolean): if true, clears all stored memories
- threshold (float): similarity threshold for search results (0-1, default: 0.5)
- limit (int): maximum number of results to return (default: 5)
- subject (string): subject entity for creating relationships
- subjectType (string): type of the subject entity
- target (string): target entity for creating relationships
- targetType (string): type of the target entity
- relation / relationship (string): type of relationship between entities
- observation (string): observation text to store about entities
- depth (int): depth of relationship traversal in searches

### Find results and gotchas

- `find` sets three globals: `topFind` (best entity name), `allFound` (`Name:\nobservation` per match, one per line, ready for `<<allFound>>` in a prompt) and `entityNames` (comma-separated). When nothing is found, all three are a single space `" "`; test for it with `compare(key1=topFind key2=' ' lit ...)`.
- `find` skips entities it already returned (a dictionary shared by all `memory()` calls). A second find about the same entity comes back `" "`. Before each find that feeds a `clear` prompt, run `memory(clear=dictionary)`. `clear` alone (or `true`/`both`) clears the graph and the dictionary; `clear=graph` clears only the graph.
- `find` also sets one slot per match, best first: `foundCount`, and `found.1.name` / `found.1.note` (that entity's notes, joined with a space) / `found.1.score`, up to `limit`. Slots left over from an earlier, longer find are reset to `" "`. Use them to show each match on its own (`fetch='text=found.2.note'`) or to answer with the top note (`fallback=`<<found.1.name>> <<found.1.note>>``).
- Scores are cosine similarities to 2 decimals. `foundScores` lists them in `entityNames` order. `topScore` is the closest entity's score even when nothing passes `threshold`, so a miss can say how close it came (`closest was 0.41, needs 0.50`); `" "` when there is nothing to compare.
- `memory()` blocks by default. It waits for the embed, so a stalled embedder stalls the object. An unreachable one doesn't: the embed returns empty at once, and `find` comes back `" "`. Every embed (find and learn) sets `memory.error`: `""`, or `no embedder` when it came back empty, so a script can tell "no embedder" from "nothing found" (since 2026-10-08, EAS-53).
- The embedder's port (`embedding.port`) is read once, when the first `memory()` runs; changing it later has no effect until the page reloads.
- `find` resolves `$var` when it runs (`find=$question`), not `<<var>>`.
- `text='[Name] observation'` names the new entity `Name`. Before 2026-10-07 it created a nameless entity (fixed in `processObservation`, EAS-31).

Verified examples: `lesson-llm-memory.txt`, `memory-init.txt` (the Notebook page).

### Example: embedding

```script
// Build a knowledge base
Text(
  memory(clear)
  memory('[Rob/person] is a [game developer]')
  memory('[Rob] works for [Yahoo]')
  memory('[Rob] is writing a [Solitaire game]')
  memory('[Yahoo] is a [company]')
  memory('[Yahoo] has a [game site]')
)
```

```script
// Search for related information
Text(
  memory(find='game developer' threshold=0.3 limit=5)
  update(text=$topFind)
)
```

```script
// Find related entities
Text(
  memory(related='Rob' limit=3)
  update(text='Related to Rob: $relatedEntities')
)
```

```script
// Create structured relationships
Text(
  memory(subject='Alice' subjectType='person'
         target='Google' targetType='company'
         relation='works for'
         observation='Alice is a software engineer at Google')
)
```

## test

AI-powered testing functionality that uses language models to generate, validate, or analyze test cases and results.

### Parameters for test

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)

### Example: test

```script
// Basic AI testing
Text(
  test()
)
```

## validate

AI validation using language models to check data, code, or content against specified criteria. Can validate JSON schemas, code syntax, or custom validation rules. See [JSON Data (&)](./json.md#validating-json--validate) for how this fits with storing and navigating JSON elsewhere in a script.

### Parameters for validate

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- keyIn / key (string): variable containing data to validate
- validation / type (string): type of validation to perform
- errorMsg / error (string): custom error message for validation failures
- schemaKey / schema (string): variable containing validation schema
- requiredCsv / required (string): CSV data for required field validation
- successAction / success (string): action to take on successful validation
- into (string): with `type=script success=parse`, the id of a container to run the code in. Its children are removed, then the code runs as `?<into>(<code>)`, so the new objects are its children, placed from its center. Without it the code runs at top level (since 2026-10-25, EAS-105).
- model (string): model for a correction call. When omitted, the correction uses `llm.usedModel` (the model the last `prompt()` called), so a reviewer slot's model is not replaced by the page pulldown. When that is empty too, the call uses `llm.model`, the same fallback as `prompt()`. An explicit `model=` wins. The correction also goes to `llm.usedProvider` (the provider the last `prompt()` called), so a `prompt(provider=... model=...)` step is corrected by the provider it asked, not the page's `llm.provider` (EAS-93); with no prompt yet it uses `llm.provider`.
- result (string): opt-in result event. Fires `<result>.success` when the value passes, or `<result>.fail` once validate gives up (no retry left, or no `error=` to retry with), and the anim completes either way, so `out=` fires on both. An empty or unset `key=` value counts as a failed check: `.fail` fires at once with `X.check` set to `no value for '<key>'` and no correction is sent (so a `prompt` with no `fallback=` that got no reply still reaches `.fail`). Without `result=`, a failing validate keeps waiting and never completes, and an empty value completes silently with no event.
- `type=script` parses every ``` code block (the same parser as the Script Editor) and fails on the first error in each, one line per block: `Unclosed structure. Expected closing parenthesis after "Rect" (line 1, column 29). Add missing closing parenthesis ")"`, prefixed `block N: ` when there are several. No code block at all fails with `no script found in a ``` code block`. A block that parses is then checked for names: every structure must be a registered shape (aliases count) or, when nested in an object, a registered anim. Each unknown name fails one check, e.g. `unknown name Scene (line 1)` (also prefixed `block N: `). Not checked: `Def`/`Define`/`set`, `render`/`draw`, `$proto`, `?id` and `@` terms, words, names given by `id=` inside a `Def` in the same block, structures inside an anim (anims ignore them), and a block that is only properties. The check uses the shapes registered now, so headless (only `_`, `state`, `proto`) a canvas shape like `Rect` is unknown, as it would be at run time (since 2026-10-25, EAS-121). Nothing runs unless every block passes. Before 2026-10-25 (EAS-105) a code block was enough. With `result=X`, `X.code` holds the code blocks, joined (`''` when there were none), on each retry and after the last check. Verified example: `scene-init.txt`.

### Example: validate

```script
// Validate JSON structure
Define(jsonData='{"name":"John","age":30}')
Text(
  validate(key='jsonData' type='json' error='Invalid JSON format')
)
```

```script
// Validate with custom schema
Define(
  userSchema='{"type":"object","required":["name","email"]}'
  userData='{"name":"Alice","email":"alice@example.com","age":25}'
)

Text(
  validate(key='userData' schema='userSchema'
           success='dataValid' error='Schema validation failed')
)
```

```script
// AI-powered code validation
Define(codeSnippet='function test() { return true }')
Text(
  validate(key='codeSnippet' type='script'
           model='gpt-4' error='Code validation failed')
)
```

### Retry Behavior on Failure

When `errorMsg`/`error` is set and validation fails, `validate()` does not just report the
failure — it sends `errorMsg`, the reply that failed, the failed checks, and the schema
itself for `type=schema` back to the LLM as a correction prompt and re-validates the new
response. A string property's `enum` (the allowed values) is one of those checks: a value
outside the list fails, and the correction names the field, the value it saw, and the
allowed values. An array's `minItems` / `maxItems` are checks too: a list that is too
short or too long fails, and the correction names the field, the count it saw, and the bound.
This self-correction loop is capped at **3 retry attempts**
(`ValidationErrorHandler`, `src/validation/ValidationErrorHandler.ts`). Once the cap is
reached, further failures are not retried. Without `result=` the anim then waits forever,
so give it `result=X` and listen for `X.fail` to take a fallback path
(`lesson-llm-validate-retry.txt`).

The correction follows the same rule as `prompt`: at `llm.tier=none` there is no model to
ask, so validate uses up its retries at once (and with `result=` fires `.fail`). The
corrected reply is written to the global `response`, not back into `key=`; with
`type=schema` it is also parsed into `validatedJson`. With no `model=`, the correction
goes to `llm.usedModel`. That matches the model already on the provider, so chat history
is kept. Put the task itself in `error=` anyway: a seeded reply, or a `clear` on the
original prompt, means the model may not have seen that prompt. The failed reply is in
the correction either way.

Leaving `errorMsg` empty disables retry entirely; validation still runs, but a failure is
never sent back to the LLM for correction.

### Side Effect: `validatedJson`

`type=schema` validation parses the response's JSON and stores it in the global variable
`validatedJson` (`SchemaValidator.validateAgainstSchema`) — as long as the JSON parses,
whether or not it ultimately matches the schema. This lets downstream anims read fields out
of the validated response directly with the [`&` JSON prefix](./json.md#reading-json--prefix)
(`&validatedJson.someField`) without an explicit `copy()`/`Def()` step, and is how the
[schema-validated response + `compare()` branch pattern](./json.md#validating-json--validate)
works in practice.

**This side effect is specific to `type=schema`.** `type=json` and `type=required` validate
successfully or fail without ever setting `validatedJson` — a script that switches validation
type and still expects `&validatedJson.foo` to resolve will silently get the literal string
`&validatedJson.foo` back instead of an error (see the [`&` resolution table](./json.md#resolution-behavior)).
If you need the parsed response available under a known variable for a non-schema
validation type, store it yourself (e.g. `copy(keyIn=response keyOut=validatedJson)`
after a successful `type=json`/`type=required` check).