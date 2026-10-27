# ESG Validation Mechanisms: `validate()` vs. Hand-Rolled `compare()` on `&`-Parsed JSON

*Study of the "two coexisting validation mechanisms" open question, with recommendations for when to use each.*

Date: 2026-08-18 (migrated from the journal repo 2026-08-23 as part of the pattern-survey → capability-ladder restructure)
Source: [anim-capability-ladder.md](./anim-capability-ladder.md) Tier 7 points here
Engine docs: [llm-anims.md](./llm-anims.md#validate) (`validate`), [json.md](./json.md) (`&` prefix), [compare-anim.md](./compare-anim.md) (`compare`)
Engine source: `src/anims/llm/ValidateAnim.ts`, `src/validation/{SchemaValidator,JsonValidator,ScriptValidator,NumberValidator,ValidationErrorHandler}.ts`
Corpus: `llm/validate/novel-*.txt`, `archive/llm/validate/sample-validate-*.txt`, `archive/rag/sample-rag-chat.txt`

## The gap

Two things both called "validation," with an open question whether one supersedes the other:

1. The dedicated `validate()` anim — `validate(type=schema schema=responseSchema error=$errorMsg make=nextSeq)`
2. Hand-rolled `compare()` against a field pulled out with the `&` JSON prefix — `compare(key=approved lit match=&validatedJson.reviewStatus false=reviewCharacters true=charactersApproved)`

Reading the source and the one corpus example that uses both together (`llm/validate/novel-*.txt`) shows they are not competing implementations of the same job. They check different things, fail differently, and neither one can do what the other does. The novel pipeline already demonstrates the "correct" combination; it just wasn't named as such.

## Mechanism 1 — `validate()`

**What it checks:** One of five types (`ValidateAnim.validateValue`, dispatching to a dedicated validator class):

| `type` | Validator | Checks |
|---|---|---|
| `json` | `JsonValidator.validateJson` | A JSON chunk parses at all |
| `required` | `JsonValidator.validateRequiredFields` | Named top-level fields exist (`requiredCsv`) |
| `schema` | `SchemaValidator.validateAgainstSchema` | Recursive type/required/nested match against a JSON Schema stored in another variable. A property's `enum` lists the values it may take; anything else fails the check. An array's `minItems` / `maxItems` bound its length |
| `script` | `ScriptValidator.validateScript` | Response contains fenced ESG script blocks that all parse (each error, with line and column, is a failed check); `success='parse'` then executes them, inside the `into=` container when given |
| `number` | `NumberValidator` | Response contains an extractable number |

**Failure handling is automatic self-correction, not just a flag.** `ValidateAnim.handleValidationFailure` sends `errorMsg`, the reply that failed, and the failed checks (plus the schema for `type=schema`) back to the LLM as a correction prompt when validation fails — but only while `ValidationErrorHandler.canRetry()` is true, which is a hard cap of **3 retries** (`ValidationErrorHandler.ts`, `maxRetries = 3`). With no `model=`, that call uses `llm.usedModel`, on `llm.usedProvider` (EAS-93). Past that, it stops retrying silently and, without `result=`, never completes. Since EAS-32, `validate(result=X)` fires `X.success` or, once it gives up, `X.fail` (see `lesson-llm-validate-retry.txt`). This retry loop is the one thing hand-rolled `compare()` categorically cannot do — `compare()` has no concept of "ask the LLM again."

**Success handling is binary, not a router.** `successAction`/`success` names exactly one target for a single success path (`make=nextSeq`, or `success='parse'` for scripts). There is no `true=`/`false=` pair like `compare()` has — `validate()` answers "is this usable at all," not "which of N branches should run."

**Undocumented side effect worth knowing:** `SchemaValidator.validateAgainstSchema` calls `setGlobalVar("validatedJson", jsonChunks[0])` on every schema check — success *or* structurally-typed failure, as long as the JSON parses. This is why `novel-2a.txt` can read `&validatedJson.reviewStatus` without ever calling `copy()` or `Def()` on it first: `type=schema` populates `validatedJson` as a side effect. **`type=json` and `type=required` do not set this variable** (confirmed in `JsonValidator.ts` — no `setGlobalVar` call in either). A script that switches from `type=schema` to `type=required` and still expects `&validatedJson.foo` to resolve will silently get the literal string back (see [json.md](./json.md#resolution-behavior) resolution table — unset keys return the raw `&...` text, not an error). This isn't documented in `llm-anims.md` today.

## Mechanism 2 — hand-rolled `compare()` on `&`-parsed JSON

**What it checks:** Whatever one field, compared with one operator, against one literal or variable. No schema shape checking, no "is this even valid JSON" check — if `&validatedJson.reviewStatus` fails to resolve (bad path, unset variable, unparseable JSON), `compare()` just compares the literal string `&validatedJson.reviewStatus` against your match value, which is always false, and routes to the `false=` branch. It fails *quietly wrong*, not loudly.

**Its actual job: multi-way routing on already-valid content.** This is what `validate()` cannot do. `compare()`'s `true=`/`false=` pair can each be a state name, a prototype spawn, or an `@`-notation anim on the parent — i.e., it is a general branch, not a pass/fail gate. `novel-2a.txt` uses it to send an *already schema-valid* response down one of two content pipelines (`reviewCharacters` vs. `charactersApproved`) depending on a business field (`reviewStatus`), which is a decision `validate()`'s single `make=` target has no way to express.

## They are layered, not redundant

The clearest evidence is `llm/validate/novel-0.txt` / `archive/llm/validate/sample-validate-0.txt`, which define the shared step prototype every stage in the pipeline reuses:

```script
_(id=promptSeq
  llm("$prompt" block)
  validate(type=schema schema=responseSchema error=$errorMsg make=nextSeq)
)
```

`nextSeq` only ever runs once `validate()` has already confirmed the response is well-formed JSON matching the schema (with up to 3 self-correction attempts against the LLM if it wasn't). Only inside `nextSeq` — after the structural gate has passed — does `novel-2a.txt` reach for `compare()`:

```script
_(id=nextSeq
  ...
  compare(key=approved lit match=&validatedJson.reviewStatus
    false=reviewCharacters true=charactersApproved)
)
```

So the real division of labor is:

| | `validate()` | `compare()` + `&` |
|---|---|---|
| **Question answered** | Is this response structurally usable? | Given a usable response, which of my branches applies? |
| **Failure mode** | Retries the LLM (≤3x) with a correction prompt, then gives up | No retry — routes to `false=` (or does nothing if `false=` is empty) |
| **Branching** | One success target (`make=`) | Two-way (`true=`/`false=`), each a state/prototype/`@`-anim |
| **What it checks** | Presence, required fields, full schema shape, script-block syntax, numeric extractability | One field, one operator, one comparison |
| **Bad input behavior** | Reports errors, retries | Silently compares literal `&key.path` text — always false, no error surfaced |
| **Side effects** | `type=schema` sets `validatedJson`; others don't | None |

Neither supersedes the other. `validate()` is the gate; `compare()` is what runs after the gate, when the decision is about the *content* rather than the *shape* of the response.

## Decision guide

**Use `validate()` alone when:** you only need to know "did the LLM give me something usable" and there's exactly one thing to do next on success (a single `make=` target) — e.g. `archive/llm/validate/sample-validate-1.txt`'s single-schema-then-advance chain, or the `archive/rag/sample-rag-chat.txt` `validateResponse` step (`type=script success=parse`) that just needs a parseable script block, nothing more.

**Add `compare()` + `&` on top when:** the validated response needs to route to more than one place based on its *content*, not its *shape* — approval workflows, reviewer verdicts, anything with a status/decision field. Always compare against a variable `validate(type=schema)` actually populated (`validatedJson`), or copy the field out explicitly first if you used `type=json`/`type=required`.

**Do not:**
- Reimplement retry-with-correction using `compare()` + a manual re-prompt loop. `validate()`'s `errorMsg` + retry cap already does this; hand-rolling it means re-deriving the 3-attempt cap and losing the schema-aware error detail sent back to the LLM.
- Rely on `compare()` alone to validate LLM output shape. It has no "is this valid JSON at all" check — a malformed response silently falls through to whichever branch matches the unresolved `&...` literal, which is almost never the one you want.
- Assume `&validatedJson...` is populated after `type=json` or `type=required`. Only `type=schema` sets it.

## Recommendation for the Script Reference

`llm-anims.md`'s `validate` section documents the five types and parameters but not: the 3-retry cap (only visible in `ValidationErrorHandler.ts`), or the `validatedJson` side effect (only visible in `SchemaValidator.ts`). Both are load-bearing in real scripts and invisible from the docs alone. `json.md` already cross-links to `llm-anims.md#validate` for the `validate()` side of the story ("See [JSON Data (&)] for how this fits...") — the missing piece is the reverse pointer: a short "Composing with `compare()`" note under `validate()` showing the `novel-2a.txt` gate-then-route shape, so the two mechanisms read as one idiom instead of two unexplained alternatives.

## Short recommendations

- **They're not alternatives — `validate()` gates, `compare()` routes.** Don't pick one; use `validate()` first, `compare()` after, when you need both a shape check and a content-based branch.
- **`validate(type=schema)` is the only type with a retry loop and the only one that auto-populates `validatedJson`.** If you need either behavior, that's the type to reach for even if `required` looks like a lighter-weight fit.
- **`compare()` on `&`-parsed JSON has no failure signal of its own.** Only use it downstream of something that already confirmed the JSON is valid — `validate()`, or your own `filter(type=json)` + parse check.
- **Full capability matrix above** is the fast reference for "can mechanism X do Y."
