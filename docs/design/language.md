# MCL — Language Design

## Primitives

The language has seven primitives. Each was added only when it clearly improved reasoning
composition. Nothing is added without a design decision recorded in the pre-flight doc.

| Primitive | Meaning |
|-----------|---------|
| `mission` | A reasoning workflow — declares a named pipeline with typed inputs |
| `->` | Sequential composition — output of one step becomes input of the next |
| `parallel {}` | Concurrent expert execution — all experts in the block run simultaneously |
| `when()` | Conditional step guard — step executes only if the context bag matches |
| `loop(N)` | Quality-convergence retry — reruns the pipeline up to N times until the last step passes |
| `debate {}` | Multi-agent deliberation — agents cross-critique for N rounds, synthesiser follows *(deferred — see Phase 26+)* |
| Mission as step | Composition — a mission used as a step in another mission's pipeline |

## Grammar

The authoritative grammar is [`src/ForgeMission.Parser/MclGrammar.g4`](https://github.com/katasec/forge-mcl/blob/main/src/ForgeMission.Parser/MclGrammar.g4) (forge-mcl). The ANTLR4 tool generates the lexer and parser from this file.

```antlr
grammar MclGrammar;

program         : (letBinding | declaration)* EOF ;
letBinding      : 'let' LOWER_ID '=' value ;
declaration     : mission ;

mission         : 'mission' UPPER_ID params? loopClause? '=' '{' pipeline '}' ;
params          : '(' LOWER_ID (',' LOWER_ID)* ')' ;
loopClause      : 'loop' '(' NUMBER ')' ;

pipeline        : pipelineElement ('->' pipelineElement)* ;
pipelineElement : step | parallelBlock | debateBlock ;

step            : UPPER_ID contextClause? usingClause? whenClause? ;
contextClause   : '(' binding (',' binding)* ')' ;
usingClause     : 'using' LOWER_ID ;
whenClause      : 'when' '(' whenExpr ')' ;
whenExpr        : LOWER_ID ':' STRING          # StringEquals
                | LOWER_ID compOp number       # NumericCompare
                | 'else'                       # Else
                ;
compOp          : '>' | '<' | '>=' | '<=' | '==' ;
number          : INT | FLOAT ;

parallelBlock   : 'parallel' '{' step+ '}' ;
debateBlock     : 'debate' '(' 'rounds' ':' NUMBER ')' '{' step+ '}' ;  // reserved — not yet implemented

binding         : LOWER_ID ':' value ;
value           : STRING | LOWER_ID | NUMBER | envCall ;
envCall         : 'env' '(' STRING (',' STRING)? ')' ;

// Keywords
MISSION  : 'mission' ; LET     : 'let'      ; ENV     : 'env'     ;
PARALLEL : 'parallel'; DEBATE  : 'debate'   ; LOOP    : 'loop'    ;
USING    : 'using'   ; WHEN    : 'when'     ; ELSE    : 'else'    ;
ROUNDS   : 'rounds'  ;

// Operators and punctuation
ARROW    : '->' ; EQUALS : '=' ; COLON : ':' ;
LPAREN   : '(' ; RPAREN : ')' ; LBRACE : '{' ; RBRACE : '}' ; COMMA : ',' ;

// Identifiers and literals
UPPER_ID : [A-Z][a-zA-Z0-9]* ;
LOWER_ID : [a-z][a-zA-Z0-9]* ;
NUMBER   : [0-9]+ ('.' [0-9]+)? ;
STRING   : '"' (~["\r\n])* '"' ;
WS       : [ \t\r\n]+ -> skip ;
COMMENT  : '#' ~[\r\n]* -> skip ;
```

To regenerate the parser after a grammar change:
```bash
java -jar /tmp/antlr4-4.13.1-complete.jar -Dlanguage=CSharp -package ForgeMission.Core.Parser \
     -visitor -o src/ForgeMission.Core/Parser/Generated \
     src/ForgeMission.Core/Parser/MclGrammar.g4
```

## Syntax reference

### Full example — all primitives in use

```fsharp
mission SecurityAudit(codebase) loop(2) = {
    DataExtractor(source: codebase)
    -> debate(rounds: 3) {
        SecurityExpert using architect
        ArchitectExpert
        CriticalReviewer
    }
    -> Synthesiser
    -> QualityJudge
}
```

### Sequential pipeline — `=` and `->`

```fsharp
mission BuildOperatorDesign(goal) = {
    KubernetesArchitect
    -> SecurityArchitect
    -> PrincipalReviewer
}
```

`->` ("passes to") is the sequential composition operator. The output of each step
becomes the input of the next. It carries no prior-art semantics — it is neutral and
directional.

### Step context — `(key: value)`

Named parameters with `:` pass domain context to a specific step:

```fsharp
DataExtractor(source: codebase, format: "json")
```

`:` is the universal named parameter separator — used in step context, execution config
(`debate(rounds: 3)`), and guard conditions (`when(mode: "design")`).

### Provider profile selection — `using`

```fsharp
-> SecurityArchitect using architect
-> Synthesiser using architect with no context
-> PrincipalReviewer(style: "terse") using fast
```

`using <profile>` selects a named provider profile from `forge.toml` for that step only.
All other steps use the `default` profile. `using` is always infrastructure; `()` context
is always domain. They are orthogonal and composable.

### Conditional steps — `when()`

```fsharp
mission HandleRequest(input) = {
    Classifier
    -> Architect when(mode: "design")
    -> Developer when(mode: "task")
    -> Reviewer  when(mode: "review")
    -> Planner   when(else)
}
```

`when(key: value)` guards a step — it runs only if the context bag key matches the value.
`when(else)` is the default branch. Hard error if nothing matches and no `when(else)` is
present. Unmatched steps log at `--verbose` only.

**Numeric comparisons** are supported for routing on grounded numeric outputs (e.g. ONNX
scores, rule counts):

```fsharp
mission AuditRoute = {
    RiskScorer
    -> EscalatePath when(risk_score >= 0.75)
    -> RoutinePath  when(else)
}
```

Supported operators: `>`, `<`, `>=`, `<=`, `==`. The threshold is a numeric literal
(integer or float). The context value is coerced to a double at runtime — values written
as strings by `kind:exec` are parsed automatically. `or`, `and`, and `contains` are
deferred until the typed context bag arrives.

### Parallel execution — `parallel {}`

```fsharp
-> parallel {
    Summariser
    FactChecker
    Critic
}
-> Synthesiser
```

All experts in the block run concurrently. Each expert's output is available downstream
as `{{ExpertName}}`. Failure model: if any expert fails, the whole block fails immediately
— in-flight experts are cancelled via context propagation (Rob Pike / `errgroup` model).
No best-effort or configurable mode.

### Quality-convergence loop — `loop(N)`

```fsharp
mission BuildOperatorDesign(goal) loop(3) = {
    KubernetesArchitect
    -> SecurityArchitect
    -> PrincipalReviewer
    -> QualityJudge
}
```

Reruns the full pipeline up to N times. The last step's `status: pass | fail` in the
`StepEnvelope` controls the loop — if `pass`, exit early; if `fail` and attempts remain,
retry.

Two things carry across attempts, and which one applies depends on what's in the loop:

- **`{{feedback}}`** — a single reserved string, the failing expert's `onFail`/`reason`
  message from the prior attempt, referenceable by any expert's prompt. This is what fires
  when the loop mixes deterministic checks (`kind: rule`/`kind: exec`) with LLM experts —
  see the [`kind` field](#kind-field) below.
- **Full conversation replay** — when *every* step in the loop is an LLM expert (no
  `kind: rule`/`kind: exec`/`kind: onnx`/`kind: search` mixed in), the loop is a genuine
  multi-party conversation, and the runtime replays the accumulated transcript to each
  participant automatically — no developer action required, no opt-in flag. This is the
  same default every consumer chat product uses (ChatGPT, Claude, Grok, Gemini,
  Perplexity all silently replay full history); a mission's own boundary is the "new
  conversation" signal, the same way opening a new chat thread is. See
  [Mission composition](#mission-composition) for how to scope a negotiation to exactly
  its participants — a step that shouldn't be part of the conversation (e.g. an execution
  step that only needs the final agreed output) belongs in a separate, composed mission,
  not inside the same loop.

Research-backed default: `loop(2)` or `loop(3)`.

### Multi-agent deliberation — `debate {}` *(not implemented: the parser refuses it)*

> **`debate {}` is reserved syntax but not yet implemented.** The runtime raises a clear
> error if you use it: *"debate {} is not yet implemented — use parallel {} for
> multi-agent fan-out."* Use `parallel {}` today; `debate {}` will be a drop-in
> extension once multi-round cross-pollination is available.

```fsharp
-> debate(rounds: 3) {
    SecurityExpert
    ArchitectExpert
    CriticalReviewer
}
-> Synthesiser
```

Agents exchange outputs for N rounds (each reads all others' prior outputs). Synthesiser
follows as the next pipeline step — no special parameter. Research-backed default:
`rounds: 3`. Runtime warns if `rounds > 5` (diminishing returns / degradation beyond this
point per Multi-Agent Debate paper).

`debate {}` is a pipeline block like `parallel {}`. Both fan out to multiple experts;
`parallel {}` is one-shot, `debate {}` is multi-round with cross-pollination.

### Mission composition

A mission is an expert at the interface level — it takes input and produces output. The
caller does not know or care whether a step is a single LLM call or a full sub-pipeline.

```fsharp
mission CodeReview(codebase) loop(2) = {
    Analyser
    -> SecurityChecker
    -> Synthesiser
    -> QualityJudge
}

mission FullDevelopmentCycle(goal) = {
    RequirementsAnalyst
    -> CodeReview(codebase: goal)      ← mission as step, explicit binding
    -> DeploymentPlanner
}
```

**Explicit binding only.** Parameters are bound at the call site: `CodeReview(codebase: goal)`.
Context inheritance (inner mission sees outer context bag) is rejected — leaky and implicit.

Resolution order when a step name is encountered:

```
1. ./experts/<Name>/expert.md     ← leaf: single LLM call
2. ./missions/<Name>.mcl          ← composite: sub-pipeline
3. ~/.forge/cache/<Name>/         ← OCI (expert or mission)
4. forge stdlib                   ← built-in experts only
5. error[R002]: not found
```

## Syntax decisions

### `->` operator

`|>` was considered (F# pipe-forward) but rejected: F# developers expect `f |> g` to mean
`g(f)` — function composition — semantically different from expert composition. `->` carries
no prior-art semantics.

### Braces everywhere — consistency over minimalism

Every scope has an explicit `{ }`. The mission body, `parallel {}`, `debate {}`, and
`when()` all use explicit delimiters. Not whitespace-sensitive — the parser always knows
scope boundaries. Rob Pike's argument: one rule, no special cases.

The `=` in `mission X = { }` is the assignment operator ("is defined as"), not a scope
opener. Anders Hejlsberg's distinction was considered; consistency won at this stage.

### Named parameters with `:`

`:` is the universal separator for named parameters — step context `(source: codebase)`,
execution config `debate(rounds: 3)`, guard conditions `when(mode: "design")`.

The `with { key = value }` construct is removed. `with` was doing semantic work (`=` for
binding) that `:` now handles uniformly. Removing it eliminates a keyword and reduces
syntax surface.

### `using` for provider selection

`using <identifier>` selects a `forge.toml` provider profile per step. `()` context
remains purely domain. The two constructs are orthogonal — no reserved keys in context,
no ambiguity.

```fsharp
-> SecurityArchitect using architect(style: "terse")
```

### Capitalisation

| Element | Convention | Reason |
|---------|-----------|--------|
| Keywords (`mission`, `loop`, `when`, `using`, `parallel`, `debate`, `let`, `env`) | lowercase | Language machinery — recedes visually |
| Expert/mission identifiers (`KubernetesArchitect`, `CodeReview`) | PascalCase | Proper nouns — signals agency |
| Variable and parameter identifiers (`goal`, `codebase`, `mode`) | camelCase | Data, not agents |

Both identifier conventions are enforced by the grammar. Wrong case is a parse error.

**Runtime and data keys are `snake_case`**, not covered by the grammar-enforced table above because
they're not language identifiers — they're map keys. Reserved runtime keys (`output`, `feedback`,
`max_loops`, `attempt`) and user-domain keys declared by an expert are all `snake_case` by
convention.

### Runtime decisions

- **Parallel steps** run with `Task.WhenAll` and a linked `CancellationTokenSource`, so the first
  failure cancels the rest (fail-fast). Channel-based streaming is not built.
- **Structured expert data** follows the declared `inputKeys` and `outputKeys` contracts. Plain
  text flows through `->` using the same mission syntax.
- **Mission composition** dispatches recursively when a step name matches a `MissionDeclaration`:
  explicit parameter binding, an isolated child context, failure propagation, any depth.

## Variables and context

### `let` bindings

Declare constants that seed the context bag at mission start. Domain variables only —
infrastructure variables (`provider`, `apiKey`, `model`, `endpoint`) live in `forge.toml`.

```fsharp
let goal = env("GOAL_ENV")
let version = "2.0"
```

### Reserved context variables

Injected by the runtime. Cannot be overridden.

| Variable | Set by | Value |
|----------|--------|-------|
| `{{output}}` | Runtime, after each step | Previous step's output. Empty string on first step. |
| `{{attempt}}` | Runtime, loop iteration start | Current attempt number, 1-based. Always `1` without `loop`. |
| `{{max_loops}}` | Runtime, from `loop(N)` | Declared loop cap. Always `1` without `loop`. |
| `{{ExpertName}}` | Runtime, after each parallel step | Named output from a `parallel {}` expert. E.g. `{{Summariser}}`. |
| `{{feedback}}` | Runtime, on loop retry | Feedback message from the prior attempt's failing `role:judge` or `kind:rule` expert. Empty string on attempt 1. |

Expert prompts **can** reference `{{feedback}}` to incorporate the prior failure message:

```markdown
Write a clear explanation of {{topic}}.

{{feedback}}
```

When `{{feedback}}` is empty (first attempt) the placeholder resolves to an empty string and has no effect. On retry it contains the `onFail` message from the failing gate — the Drafter reads it and self-corrects. No conditional logic needed in the prompt.

### Domain vs infrastructure variables

> **Would this variable appear in an expert's system prompt?**
> - Yes → domain variable → `mission.mcl`
> - No → infrastructure variable → `forge.toml`

`goal`, `persona`, `codebase` are domain. `provider`, `apiKey`, `model`, `endpoint` are
infrastructure. `mission.mcl` is a pure reasoning artifact — readable without knowing
anything about the infrastructure running it.

## Expert frontmatter

Every expert is a markdown file with a YAML frontmatter header followed by the system prompt.

```markdown
---
name: KubernetesArchitect
input: Task description
output: Kubernetes architecture design
role: judge          # optional — omit for critics, reviewers, drafters
---

You are a senior Kubernetes architect. ...
```

### Structured expert inputs and outputs

Declare the fields a structured expert consumes with `inputKeys` and the fields it produces
with `outputKeys`. Write each field as a separate list item. `forge validate` rejects a declared
input with a missing source (`MCL011`) or an incompatible type (`MCL012`). At execution Forge
validates the actual values before passing them downstream.

```markdown
---
name: RiskScorer
input: Measured control scores
output: Classifier score
kind: onnx
model: ./models/risk.onnx
threshold: 0.75
inputKeys:
  - encryption_score: float
  - access_score: float
outputKeys:
  - risk_score: float
---
```

Use `string`, `int`, `float`, `bool`, `object`, or `array` for structured fields. A producer emits
one JSON object. A consumer can use its declared fields in prompts with `{{field}}`. A step that
consumes or emits plain text can omit the corresponding declaration.

To migrate older experts, convert key mappings to lists and move ONNX `inputs` and `outputKey`
into `inputKeys` and `outputKeys`, preserving model input order. Connect structured producers
directly to their consumers and remove steps whose only job was unpacking JSON. Refresh the lock
with `forge init`.

### `role` field

| Value | Behaviour |
|-------|-----------|
| *(omitted)* | Default. Expert always passes its output downstream — it cannot stop the pipeline. Suitable for drafters, critics, revisers, reviewers. |
| `judge` | Expert may return `status: fail` to stop the pipeline. Used as the final gate in a `loop(N)` — the loop retries only when the judge fails. |

Fail semantics are **opt-in**. An expert without `role: judge` always passes, even if it describes problems. This prevents critics and reviewers from accidentally stopping the pipeline — a critic that finds issues should always forward its critique downstream, not halt execution.

```markdown
---
name: QualityJudge
role: judge
---

You are the final quality gate. If the output does not meet the standard —
declare failure and state which criterion was missed.
```

Only one judge per pipeline is typical. Multiple judges are valid — any failing judge stops the pipeline.

### `kind` field

| Value | Behaviour |
|-------|-----------|
| `llm` *(default)* | Expert is an LLM call. System prompt is sent to the configured provider. |
| `http` | POSTs the declared input fields as JSON to `endpoint` and passes the successful response body to the next step. An expert declared with `role: judge` reads the shared verdict envelope. |
| `rule` | Expert evaluates a deterministic `check` expression against the prior step's output. No LLM call. Requires `check`. |
| `onnx` | Runs inference in-process using the order of `inputKeys` and emits the fields declared in `outputKeys`. Requires `model` and `threshold`. |
| `exec` | Runs an external process, writes declared inputs to stdin as JSON, and reads declared output fields from stdout. Requires `command`, `inputKeys`, and `outputKeys`. |
| `search` | Uses the configured search provider and exposes results and source URLs through `outputKeys`. |

`kind: rule` pushes determinism left. Structural checks that do not need AI judgment — word count, JSON validity, heading presence — should not consume LLM tokens. The rule either passes or fails instantly.

```markdown
---
name: WordCountGate
input: text to validate
output: validated text
kind: rule
check: word_count >= 50
onFail: Your response is too short. Write at least 50 words — include a concrete example.
---
```

**`check` expression syntax:**

```
check := clause ('and' clause)*
clause := evaluator op number       # numeric comparison
        | evaluator "string"        # string argument
        | evaluator                 # nullary

op     := '<' | '>' | '<=' | '>=' | '==' | '!='
```

Multiple clauses joined with `and` must all pass. There is no `or`.

**Evaluator reference:**

| Evaluator | Form | Measures | Example |
|-----------|------|----------|---------|
| `word_count` | `word_count op N` | Number of whitespace-delimited tokens | `word_count >= 50` |
| `char_count` | `char_count op N` | Total character count (including whitespace) | `char_count < 500` |
| `line_count` | `line_count op N` | Number of newline-delimited lines | `line_count >= 3` |
| `sentence_count` | `sentence_count op N` | Heuristic count of sentences (`.`, `!`, `?` followed by whitespace or end) | `sentence_count >= 2` |
| `contains` | `contains "substring"` | True if substring is present (case-sensitive) | `contains "## Summary"` |
| `starts_with` | `starts_with "prefix"` | True if text begins with prefix | `starts_with "{"` |
| `ends_with` | `ends_with "suffix"` | True if text ends with suffix | `ends_with "}"` |
| `no_match` | `no_match "pattern"` | True if regex pattern is **absent** | `no_match "TODO\|FIXME"` |
| `contains_pattern` | `contains_pattern "pattern"` | True if regex pattern is present | `contains_pattern "\d{4}-\d{2}-\d{2}"` |
| `json_parseable` | `json_parseable` | True if output parses as valid JSON | `json_parseable` |
| `xml_parseable` | `xml_parseable` | True if output parses as valid XML | `xml_parseable` |
| `markdown_has_heading` | `markdown_has_heading` | True if any line starts with `#` | `markdown_has_heading` |

Deferred (throw `RuleEvaluationException` if used):

| Evaluator | Planned capability |
|-----------|--------------------|
| `reading_level` | Flesch-Kincaid grade level comparison |
| `schema_valid` | JSON Schema validation against a named schema |

Examples:

```
check: word_count >= 50
check: json_parseable
check: word_count > 100 and contains_pattern "\d+"
check: markdown_has_heading and word_count > 200
check: starts_with "{" and ends_with "}" and json_parseable
```

**`onFail`** is the feedback message written to `context["feedback"]` when the check fails. It is injected into the next loop iteration so the Drafter can reference `{{feedback}}` in its prompt and self-correct. If omitted, the runtime uses `"Rule check failed."`.

**Integration with `loop(N)`:**

```fsharp
mission DraftWithLengthGate(topic) loop(3) = {
    Drafter        // LLM — can reference {{feedback}} for prior failure message
    -> WordCountGate  // kind:rule — passes instantly or writes onFail to {{feedback}}
}
```

On the first attempt `{{feedback}}` is empty. On retry it contains the `onFail` message. No developer plumbing required — the runtime carries it automatically.

### `kind: onnx`

`kind: onnx` runs an ML model in-process. The order of `inputKeys` determines the order
of the model's float32 features.

```markdown
---
name: AnomalyDetector
input: Normalised metric features
output: Anomaly score and original CPU usage
kind: onnx
model: ./models/isolation-forest.onnx
threshold: 0.85
inputKeys:
  - cpu_usage: float
  - memory_usage: float
  - request_latency: float
outputKeys:
  - anomaly_score: float
  - cpu_usage: float
---
```

The one new `float` field in `outputKeys` holds the score. Shared input and output fields
carry their values forward. A step with `role: judge` fails when its score exceeds the
threshold. Declare the ONNX model under `[package].assets` for hosted missions.

### `kind: http`

An HTTP expert sends a JSON object containing its declared `inputKeys` to `endpoint` as a
POST. An ordinary endpoint can return text or a direct JSON object matching its declared
`outputKeys`. A failed HTTP request fails the step. For `role: judge`, the endpoint returns
the shared verdict envelope with `status` (`pass` or `fail`), `text`, and an optional `reason`.

```markdown
---
name: RiskLookup
input: Proposal to score
output: Numeric risk score
kind: http
endpoint: https://example.com/score
inputKeys:
  - proposal: string
outputKeys:
  - risk_score: float
---
```

For that expert, the endpoint receives `{"proposal":"Use an existing service"}` and can
return `{"risk_score":0.25}`. The next expert declares `risk_score: float` as an input.

### `kind: exec`

`kind: exec` runs an external process as a first-class pipeline step. It enables the neurosymbolic pattern: measure deterministically, then reason over evidence rather than having the LLM confabulate measurements.

```markdown
---
name: CodeAnalyser
input: Path to the repository
output: Structured code metrics
kind: exec
command: python3
args: [./analyse.py]
inputKeys:
  - repo_path: string
outputKeys:
  - total_lines: int
  - function_count: int
  - complexity: string
timeout: 30s
---

Runs static analysis against the target repository and returns structured findings.
```

| Field | Required | Description |
|-------|----------|-------------|
| `command` | Yes | Executable to run. Use a system tool name (`python3`, `semgrep`) or a relative path (`./bin/analyse`). |
| `args` | No | YAML list of arguments passed to the command. Each element is a discrete argument — no shell parsing, no space-splitting. |
| `inputKeys` | Yes | Named fields sent to the process as one JSON object on stdin. |
| `outputKeys` | Yes | Named fields the process supplies as one JSON object on stdout. |
| `timeout` | No | Execution timeout, e.g. `30s`, `2m`. Default: `30s` or the `[execution] defaultTimeout` from `forge.toml`. |

**JSON stdin/stdout contract:**

Forge writes the `inputKeys` fields as JSON on stdin and validates the declared output fields
from stdout. A process can also supply the existing top-level `status` and `reason` controls.
Stderr is captured for diagnostics.

```
forge runtime
    |
    |  {"repo_path": "/src/app"}  →  stdin
    |
    v
analyse.py
    |
    |  {"total_lines": 120, "function_count": 8, "complexity": "medium"}  →  stdout
    |
Forge passes the declared metrics to the next expert
```

**Multi-artifact experts** — `kind: exec` enables experts that package their own tooling:

```
experts/CodeAnalyser/
  expert.md        ← frontmatter, description
  analyse.py       ← packaged script (referenced by ./analyse.py)
```

The runtime sets the working directory to the expert's directory, so `./analyse.py` resolves correctly regardless of where `forge run` is invoked from.

**Execution config in `forge.toml`:**

```toml
[execution]
backend        = "process"    # only supported backend; wasm/hyperlight are future
defaultTimeout = "30s"        # overridden per-expert via timeout: field
```

**Neurosymbolic pattern — full pipeline:**

```fsharp
mission ReviewCode(repo_path) = {
    CodeAnalyser    // kind:exec — emits measured metrics
    -> CodeReviewer // kind:llm — emits findings and prose as named fields
    -> ReportWriter // kind:llm — uses the declared review fields
}
```

**Error behaviour:**
- Non-zero exit code → `status: fail`, stderr in reason
- Timeout → `status: fail` with timeout message
- Invalid JSON on stdout → step fails with clear message

**Security model:** The `process` backend provides no in-process sandbox. In production, isolation is the K8s pod boundary — seccomp profiles, AppArmor, network policies, and resource limits are configured on the pod spec. `kind: exec` is trusted code only; it is the expert author's responsibility to ensure the executable is safe to run.

## Standard library

A small set of structural experts ship embedded in the `forge` binary. They require no
declaration in `forge.toml` and are always available. See [`docs/design/stdlib.md`](stdlib.md)
for the four gates that govern inclusion and the full member list.

| Expert | Role | Load-bearing for |
|--------|------|-----------------|
| `Classifier` | Identifies interaction mode, emits routing signal | `when()` routing |
| `ContextSummariser` | Compresses accumulated context | Long pipelines |
| `QualityJudge` | Assesses output quality, returns `pass` or `fail` | `loop(N)` convergence |
| `Synthesiser` | Merges parallel/debate outputs | `parallel {}`, `debate {}` fan-in |

## Official OCI reference missions

Reusable reasoning workflows published by katasec. Not stdlib (missions are opinionated
workflows — they fail the four gates). Pulled on demand, customised freely.

```toml
[experts]
SDLCAgent = "ghcr.io/katasec/missions/sdlc-agent@1.0"
```

| Mission | Description |
|---------|-------------|
| `sdlc-agent` | Classifier-router for software development: design, task, research, planning modes |
| `design-workflow` | Iterative design with debate and quality convergence |
| `research-chain` | Multi-source research with synthesis |

## One mission per file

Every `.mcl` file encodes exactly one thinking model. One file → one mission → one agent
→ one endpoint. No disambiguation needed.

## Classifier-router pattern

The stdlib `Classifier` expert combined with `when()` and mission composition enables
clean interaction-mode routing:

```fsharp
mission SDLCAgent(input) = {
    Classifier
    -> DesignMode(input: input)    when(mode: "design")
    -> TaskMode(input: input)      when(mode: "task")
    -> ResearchMode(input: input)  when(mode: "research")
    -> Planner                     when(else)
}
```

Each mode mission is independently testable and publishable. The routing mission is a
pure table-of-contents. Context pollution between modes is eliminated — each mode
mission has its own isolated context.

## What the language does not express

The following are explicitly excluded:

- Shell execution (`sh -c "..."`) — `kind: exec` uses explicit argv, never a shell string
- Match expressions, general branching, DAG execution
- Unbounded loops
- Whitespace sensitivity
- Lambdas or closures
- Mutable state

Nothing is added to the language unless it clearly improves reasoning composition.
