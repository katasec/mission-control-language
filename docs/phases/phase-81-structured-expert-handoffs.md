# Phase 81 — Structured expert handoffs

**Status:** [Hosted rollout](https://github.com/katasec/forge-infra/actions/runs/50233891244) applied. Text Quality acceptance is open pending a demo prompt correction.

## Goal

Use the existing `A -> B` handoff for structured data. Each expert declares the fields it
produces or consumes with `outputKeys` or `inputKeys`. Forge validates the handoff and unpacks
the JSON as part of passing the output to the next expert.

## Decisions

| Area | Decision |
|---|---|
| Expert contract | Require `inputKeys` and `outputKeys` at the corresponding structured boundaries. Forge checks the declared connection when validating the mission and checks actual values at runtime. Plain-text steps continue to pass text directly. |
| Runtime boundary | Forge decodes each structured output once and passes the checked values to the consumer. Report a malformed payload, missing required field, or incompatible value at the offending step and stop before calling the dependent expert. |
| ONNX and exec | Retire the separate expert frontmatter field `inputs`. ONNX reads feature order from the structured input declaration and retains the existing float32 conversion. Exec receives its declared fields as JSON on stdin and returns its declared fields as JSON on stdout. |
| Data flow | `->` passes the previous expert's output. The expert definitions describe the data format and fields. |
| Search and HTTP | Search takes a declared query and produces results and sources. HTTP posts the declared `inputKeys` as JSON and passes the successful response body to the common handoff validator. An ordinary structured endpoint responds with a direct JSON object. An expert with `role: judge` uses Forge's shared verdict contract. |
| JSON extraction | Remove `json_extract` steps used solely to unpack outputs in migrated missions. A producer that supplies reasoning and a verdict can emit both as fields in one object. |

## Expert contracts

### Text Quality

`mission.mcl`

```fsharp
mission TextQuality(text) = {
    FeatureExtractor
    -> QualityScorer
    -> Explainer
}

output(TextQuality)
```

`experts/FeatureExtractor/expert.md`

```markdown
---
name: FeatureExtractor
input: Passage to analyse
output: Numeric text features
outputKeys:
  - word_count: int
  - avg_sentence_length: float
  - vocabulary_richness: float
---

Analyse {{text}}. Return one JSON object with word_count (number of words),
avg_sentence_length (words per sentence), and vocabulary_richness (unique words
divided by total words).
```

`experts/QualityScorer/expert.md`

```markdown
---
name: QualityScorer
kind: onnx
input: Numeric text features
output: Model score and original text features
model: ../../models/quality-scorer.onnx
threshold: 0.5
inputKeys:
  - word_count: int
  - avg_sentence_length: float
  - vocabulary_richness: float
outputKeys:
  - quality_score: float
  - word_count: int
  - avg_sentence_length: float
  - vocabulary_richness: float
---
```

`experts/Explainer/expert.md`

```markdown
---
name: Explainer
input: Model score and original text features
output: Plain-English assessment
inputKeys:
  - quality_score: float
  - word_count: int
  - avg_sentence_length: float
  - vocabulary_richness: float
---

Explain the quality score {{quality_score}} in 3–4 sentences. Lower scores are
better. Use the word count {{word_count}}, average sentence length
{{avg_sentence_length}}, and vocabulary richness {{vocabulary_richness}}.
```

`FeatureExtractor` receives the prompt as text and emits a JSON object. `QualityScorer` takes its
three fields by name and packs them in its declared input order. It emits one object containing
the computed `quality_score` and the original fields listed in its output contract. `Explainer`
gets everything it needs from that object and emits text.
Add `assets = ["models/quality-scorer.onnx"]` under `[package]` in `forge.toml` when migrating the demo.

### Handoff and validation rules

| Surface | Rule |
|---|---|
| Frontmatter | Each declaration is a non-empty YAML sequence of single-entry mappings with unique field names. |
| Pipe | The launch prompt supplies the initial text. Each plain-text expert receives the previous step's text automatically. A structured consumer reads its declared fields by name from the incoming object. Prompts can interpolate those fields as `{{field}}`. A consumer can select a subset of the producer's fields. |
| ONNX output | The one `float` entry in `outputKeys` with no matching input names the computed score. Other declared outputs copy matching inputs, as in the Text Quality example. |

### Evidence and design history

- The experiment used `forge-mcl` `317599d` on `adeen/text-quality-demo-experiment`. `forge validate`
  first returned `MCL009` for the changed `QualityScorer` hash. The operator refreshed `mcl.lock`
  with `forge init` and `forge run` then reported `Expert 'QualityScorer' has kind:onnx but is missing
  required field 'inputs'.` The experiment stopped at expert loading. A validation-only check with
  `inputs` restored and the extraction step omitted passed because `FeatureExtractor` declares the
  keys. The scorer's lookup for those keys is a separate runtime check. The demo's tracked manifest
  also needs to declare `models/quality-scorer.onnx` as a package asset for hosted acceptance.
- [Phase 22b added ONNX with a positional input list](https://github.com/katasec/mission-control-language/commit/657faa43cc652dd4bb11cb442263567bcda24abe).
  [The v0.7 review added optional typed declarations](https://github.com/katasec/mission-control-language/commit/5e53b7a8ea353ca097483a29394ae904bbeece75)
  for static checking. Both fields survive in today's scorer. This phase changes that static-only
  decision for structured handoffs.

## Migration

Forge is in development with one operator. Move authoring, package admission, and execution to
the new grammar in one coordinated cutover. Keep the system's existing features working through
the new contracts.

| Order | Owner and change | Exit condition |
|---|---|---|
| 1 | `forge-mcl` implements the enforced expert contracts and direct structured handoff. Replace the old key maps and the redundant adapter fields `inputs` and `outputKey`. | Local validation, client packaging, Host admission, and Runner use the same expert contract. |
| 2 | Update affected expert definitions and remove JSON-unpacking steps from their missions. Preserve ONNX feature order from each old `inputs` list and preserve existing named and file inputs for exec. Run `forge init` after edits and regenerate the active packages. | Text Quality, Hybrid LLM + ML, Compliance Audit, Exec Demo, Mixed Output Demo, and the search flow preserve their behavior with the updated definitions. Active published missions are ready to republish. |
| 3 | Pause new launches and finish in-flight turns on the current engine, including Hands pauses. Deploy the matching `forge-conversations` and `forge-runner` versions, then switch to the matching `forge-client` and CLI and publish the migrated missions. | The normal launch path uses the updated contracts. Historic run records stay readable. The smoke checks below pass before regular use resumes. |

Continuation identity includes each ordered ONNX input declaration. A checkpoint stays with its
original immutable package and engine build.

### Implementation review

| Work | Reuse and removal |
|---|---|
| Shared contract and handoff | Keep `ExpertLoader`, `MissionValidator`, and `PipelineRunner.InvokeStepAsync` as the runtime entry points. Retire `ExpertDefinition.Inputs`, `ExpertDefinition.OutputKey`, and the `json_extract` runner. Publish validated values before recording step writes so replay restores them directly. Reserve execution-control keys for Forge. |
| Adapter I/O | Keep ONNX inference, exec process supervision and artifact resolution, search retrieval, and existing judge status checks. Use .NET's JSON DOM to read structured replies and its typed writer for outgoing JSON. Delete the manual exec JSON builder and whole-context HTTP projection. [JSON DOM](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/use-dom) · [Typed writer](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/use-utf8jsonwriter) · [Native AOT serialization](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/reflection-vs-source-generation) |
| Consumer cutover | Publish a new immutable Core package, then align Client, Conversation Host, and Runner pins. Migrate Runner's exec fixtures with its package upgrade. Keep Parser and Scout versions unchanged. The current hosted Runner supplies no search provider, so preserve and verify the existing search pipeline with its controlled backend. |

Preflight builds passed with zero warnings. Existing non-integration tests passed in `forge-mcl`
`317599d` (683), `forge-client` `3977902` (137), `forge-runner` `a363a8c` (133), and
`forge-conversations` `7a222ae` (366 with Docker running).

Core commit `4115eb2` passed 680 non-integration tests and a zero-warning build. The macOS ARM64
Native AOT package built with SDK 10.0.403, and its CLI validated all five migrated missions.
The independent check passed after corrections for stale fields, replay, named input validation,
and root prompts. Core release commit `5527f1f` passed the 0.3.0 package verifier.

### Ownership and failure handling

`forge-mcl` owns the expert contract and step execution. Validation checks the declared handoff
and the runtime checks its values. The existing adapters own
their own model, process, or HTTP I/O. A bad declaration fails validation. A bad runtime payload
fails the producing step before a consumer runs. The mission author corrects the declaration or
the producer's output and reruns the mission. Verification checks the named error and observes that
the downstream expert did not start.

Tier topology, public ingress, datastore ownership, and service identities are outside this
language change. The implementation plan must check the mission package and continuation formats
with their owning services before rollout. The HTTP adapter projects the declared body fields at
the existing endpoint boundary. It adds no new endpoint or credentials. See
[Security Architecture](../design/security-architecture.md) and
[Engineering Philosophy](../design/engineering-philosophy.md).

## Done when

The first hosted run (`788060d9-217e-598b-abf7-921873498a07`) stopped at `FeatureExtractor` because
the model wrapped its output in a Markdown code block. Have the producer request raw JSON explicitly,
refresh the demo lock with `forge init`, and rerun the same prompt. The shared validator continues
to require a JSON object. This is a mission prompt change with no tier, data ownership, or identity change.

The retry passed the handoff. Restore the original Explainer prompt's definition of vocabulary
richness and the score threshold so its report can interpret the transferred values correctly.

For implementation acceptance, run the migrated Text Quality mission from an existing named Forge
project with the released `forge` CLI, normal sign-in, and default ForgeAPI and hosted runner. Use a
packaged ONNX model and run `forge run mission.mcl "The quick brown fox jumps over the lazy dog." --verbose`.
The trace shows `FeatureExtractor`, `QualityScorer`, and `Explainer`, and the explainer receives the
computed score and its declared feature inputs. A focused test proves the same asymmetric feature
vector still produces the expected ONNX score. Another proves malformed output stops the pipeline
before scoring. Regression checks exercise the existing text, routing, and parallel demos, named
inputs, exec stdin and stdout and file artifacts, grounded search with sources, HTTP response and
judge status, and Hands pause and resume on the new build.
Record the CLI build, hosted dependency provenance, conversation ID, and observed outcomes under
[Default-Path Acceptance](../design/default-path-acceptance.md).
