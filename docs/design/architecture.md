# MCL — Architecture

## Guiding principle

The direct IChatClient adapter is the only LLM integration point. It does not appear above the adapter layer. The parser, AST, pipeline runner, and CLI know nothing about the underlying provider.

## Execution phases

Every `forge run` passes through three distinct phases. Each has a single responsibility and a clear failure mode.

```
Source text  (.mcl file)
     ↓
  [ Parse ]      — syntax only. No file system, no registry, no LLM.
     ↓            Produces an AST with unresolved ExpertRef nodes.
    AST
     ↓
  [ Resolve ]    — binds each ExpertRef name to an ExpertDefinition.
     ↓            Local-first, then global cache. Fails fast if any name is missing.
 Bound AST
     ↓
  [ Execute ]    — walks the bound pipeline, calls IExpertRunner per step.
                   Never deals with names or strings again.
```

### Why this separation matters

- **Parse errors** and **resolution errors** are distinct — wrong message in the wrong phase is confusing to diagnose.
- `forge validate` can parse and check syntax without pulling experts from cache.
- The parser is pure — no DI, no file system, fully unit-testable with strings alone.

### ExpertRef — unresolved at parse time

`KubernetesArchitect` in a mission file is a PascalCase identifier (`UPPER_ID` token). The parser wraps it in an `ExpertRef` node — just a string. The parser succeeds if the syntax is valid. It does not check whether the expert exists.

```csharp
record ExpertRef(string Name);  // "KubernetesArchitect" — name only, nothing resolved
```

The Resolver is the only component that turns an `ExpertRef` into an `ExpertDefinition`. The Runtime never sees unresolved names.

### AST node shapes

```csharp
record Program(IReadOnlyList<Declaration> Declarations);

abstract record Declaration(string Name);
record MissionDeclaration(
    string Name,                        // "BuildOperatorDesign"
    IReadOnlyList<string> Params,       // ["goal", "persona"]
    Pipeline Pipeline,
    int MaxLoops = 1                    // from loop(N) — 1 means no loop
) : Declaration;

record Pipeline(IReadOnlyList<PipelineElement> Elements);

abstract record PipelineElement;
record StepElement(Step Step) : PipelineElement;
record ParallelElement(IReadOnlyList<Step> Steps) : PipelineElement;

record Step(
    string ExpertName,                            // "KubernetesArchitect"
    IReadOnlyList<Binding> Context,               // (key: value) named parameters
    string? Using,                                // using <profile> — provider profile selector
    WhenClause? When);                            // when() guard — null means unconditional
```

Example AST for:
```fsharp
mission BuildOperatorDesign(goal, persona) = {
    KubernetesArchitect using architect
    -> SecurityArchitect
    -> PrincipalReviewer
}
```

```
MissionDeclaration "BuildOperatorDesign" (goal, persona) MaxLoops=1
  └── Pipeline
        ├── StepElement
        │     └── Step "KubernetesArchitect"  Using="architect"
        ├── StepElement
        │     └── Step "SecurityArchitect"
        └── StepElement
              └── Step "PrincipalReviewer"
```

---

## Components

### 1. Parser — `ForgeMission.Core/Parser/`

Pure C#, zero external dependencies. Takes a `.mcl` file as a string, produces an AST.

```
Lexer → TokenStream → Parser → AST
```

**Testable in isolation:** unit tests with string inputs only, no disk, no LLM.

---

### 2. Resolver — `ForgeMission.Core/Experts/`

Walks the AST and binds each expert name to an `ExpertDefinition` by reading `expert.md` files. Resolution is eager — all names resolved before execution begins. Fails fast with a clear error if any name is missing.

Resolution order per expert name:
1. `<mission-dir>/experts/<Name>/expert.md` — local, always wins
2. `~/.forge/experts/<registry>/<Name>@<version>/` — global cache
3. Error — not found, tell user to run `forge init`

```csharp
record ExpertDefinition(string Name, string Input, string Output, string SystemPrompt, string Role = "")
{
    bool IsJudge => Role.Equals("judge", StringComparison.OrdinalIgnoreCase);
}
```

`Role` comes from the `role:` field in the expert's YAML frontmatter. Only experts with `role: judge` can stop the pipeline — all others always pass downstream.

**Testable in isolation:** unit tests with fixture markdown files.

---

### 3. Pipeline Runner — `ForgeMission.Core/Runtime/`

`PipelineRunner` calls `IExpertRunner` for each step and passes step outputs downstream.
Forge Client consumes its trace and commits the events to Conversation Host for `forge run`.

```csharp
interface IExpertRunner
{
    Task<StepEnvelope> RunAsync(ExpertDefinition expert, Dictionary<string, object> context, CancellationToken ct = default);
    IAsyncEnumerable<string> StreamAsync(ExpertDefinition expert, Dictionary<string, object> context, CancellationToken ct = default);
}
```

`PipelineRunner` holds a `IReadOnlyDictionary<string, IExpertRunner>` keyed by profile name. At each step, `step.Using ?? "default"` resolves which runner to call. Unknown profile → immediate `InvalidOperationException` listing available profiles.

```csharp
class PipelineRunner
{
    PipelineRunner(IReadOnlyDictionary<string, IExpertRunner> runners,
                   ExecutionConfig? execution = null, IWebSearch? webSearch = null);
    PipelineRunner(IExpertRunner defaultRunner, IWebSearch? webSearch = null); // wraps as "default"

    Task<MissionResult> RunAsync(Program ast, Dictionary<string, ExpertDefinition> experts,
                                 PipelineRunOptions options, CancellationToken ct = default);
    // Resumes a root-scoped tool pause:
    Task<MissionResult> ResumeAsync(Program ast, Dictionary<string, ExpertDefinition> experts,
                                    PipelineResumeRequest request, PipelineRunOptions observers,
                                    CancellationToken ct = default);
}
```

Depends only on `IExpertRunner`. No provider-specific types.

**Testable in isolation:** unit tests with stub `IExpertRunner` implementations returning canned envelopes.
**Known gap:** `kind: onnx` has no integration test that loads a real ONNX model from
`missions/*/models/` and runs it through the full runner chain — unit tests alone won't catch a
model shape mismatch (this bit the compliance-audit mission twice during manual testing).

---

### 4. Direct IChatClient Adapter — `ForgeMission.Core/Adapters/DirectExpertRunner.cs`

The single place provider interaction exists in the codebase. Implements `IExpertRunner`. Builds a `[System, User]` message list, calls `IChatClient.GetResponseAsync()` (or `GetStreamingResponseAsync()` for streaming), returns a `StepEnvelope`. The recorded subscription path keeps the ordinary reply as text and
applies the existing judge verdict handling.

Post-processes the response based on expert role:
- `role: judge` — response passes through unmodified; `status: fail` stops the pipeline.
- All others — response is forced to `status: pass` regardless of content; critics and reviewers always pass their output downstream.

One file. Swappable without touching anything else.

**Testable:** unit tests with `StubChatClient`; integration test against a real LLM.

---

### 5. Chat Clients — `ForgeMission.ChatClients/`

Builds an `IExpertRunner` from a `ProviderProfile` declared in `forge.toml`. This project is the
provider-package boundary: it depends on Core, while Core has no dependency back to it.

```csharp
static class ChatClients
{
    IExpertRunner Build(ProviderProfile profile);
    IChatClient   BuildChatClient(ProviderProfile profile);
}
```

Supported providers:

| Value | Client | Notes |
|-------|--------|-------|
| `openai` | `OpenAIClient` | Default endpoint or custom via `endpoint` |
| `azure` | `OpenAIClient` | Same path as openai; `endpoint` required |
| `ollama` | `OpenAIClient` | Pointed at local Ollama endpoint (OpenAI-compatible) |
| `anthropic` | `tryAGI.AnthropicClient` | AOT-safe SDK `IChatClient`, decorated only to map `ResponseFormat` to Anthropic native structured output |

#### Hosted inference for locally executed missions

[`forge run`](how-conversations-work.md#selecting-a-model) executes the mission through
Core’s `PipelineRunner` on the initiating machine. The mission’s `forge.toml` profile
selects the subscription CLI model. A future hosted provider can use the same model interface.

| Stage | How `DirectExpertRunner` gets its `Microsoft.Extensions.AI.IChatClient` |
|---|---|
| Subscription CLI today | Wrap the signed-in Claude or Codex CLI. A failed CLI call fails the step. |
| Hosted inference later | Select an `IChatClient` that sends the expert’s model request through ForgeAPI. The hosted service uses the existing `ChatClients.BuildChatClient` factory for the selected provider and model. Provider credentials and usage settlement stay server-side. |

In both cases the local `PipelineRunner` controls steps, branches, retries and gates.
It reports the full run event stream through ForgeAPI to Forge Conversations for
durable history and live viewing in ForgeUI.

**Verification when enabled.** Run the same mission with each profile, changing only
`forge.toml`. Confirm the local runtime advances the steps, both runs show inputs,
tool activity, results and failures in the same viewer, and only the hosted profile
incurs Forge model charges. Check that a signed-out CLI stops before any hosted call.

---

### 6. CLI — `ForgeMission.Cli/`

The `forge run` entry point packages the mission and delegates to Forge Client. The client
uses the selected model adapter, Core’s pipeline and the Conversation Host history contract.

**Commands:**

| Command | Description |
|---------|-------------|
| `forge init` | Resolve expert sources from `forge.toml`, populate `~/.forge/experts/`, write `mcl.lock` |
| `forge run` | Run a mission locally and create a durable cloud conversation; needs `forge.project.json` (see [How conversations work](how-conversations-work.md#forge-run-decisions)) |
| `forge project create` | Write `forge.project.json` in the current folder |
| `forge validate` | Parse and validate — all experts exist and pipeline is well-formed |
| `forge list experts` | List available experts |
| `forge expert init <Name>` | Scaffold a new expert directory |
| `forge provider list` | List known providers with required fields |
| `forge provider scaffold <name>` | Print a ready-to-paste `forge.toml` provider block |
| `forge login` / `forge logout` / `forge whoami` | Sign in through the browser and store a platform key / remove it / show the signed-in user and credit balance |
| `forge mcp` | Expose a mission as a stdio MCP server |
| `forge publish` | Package a mission directory into an OCI artifact and push it |
| `forge registry login` | Save registry credentials to `~/.forge/credentials.json` |
| `forge clean` | Remove cached OCI experts from `~/.forge/experts` |


### 7. MCP server — `forge mcp`

`forge mcp <mission.mcl>` starts a **stdio MCP server** that exposes one mission as one tool, so
any MCP client (Claude Desktop, Claude Code) can call it. This repo dogfoods it: `.mcp.json` serves
[`missions/what-is-next`](../../missions/what-is-next/).

- **Stdio, inside `forge`.** The client starts the process and owns the pipe: no port, no
  discovery, and no second runtime such as a Node.js sidecar. The Native AOT binary stays the only
  dependency.
- **Tool shape.** Tool name is the mission name; each mission parameter or `let` binding becomes a
  JSON-schema property; the response is one text block with the same markdown `forge run` prints.
- **One call, one response.** MCP fits missions that are pure functions (inputs → output); there is
  no multi-turn session.
- **Package:** official `ModelContextProtocol` SDK, with `JsonTypeInfo` source-generated schemas;
  zero ILC warnings under AOT publish.
- **Not built:** a multi-mission server (`forge mcp <folder>` exposing a toolset).

---

## `forge run` dependency flow

```
forge run
 ├→ Parse, resolve experts and prepare the mission package
 └→ Forge Client
      ├→ Core PipelineRunner → existing expert runners
      │    └→ DirectExpertRunner → IChatClient → selected subscription CLI
      └→ ForgeAPI → Conversation Host → durable history
```

Core knows the `IChatClient` abstraction. The selected subscription adapter belongs to Forge
Client, which also reports the pipeline trace and final outcome through the history contract.

## Project references

```
ForgeMission.Cli
  ├→ Katasec.Forge.Client
  ├→ ForgeMission.Core
  └→ ForgeMission.ChatClients

ForgeMission.ChatClients
  ├→ ForgeMission.Core
  ├→ Microsoft.Extensions.AI.OpenAI   (OpenAI + Ollama + Azure)
  └→ tryAGI.Anthropic                 (Claude models via its AOT-safe IChatClient)

ForgeMission.Core
  └→ Microsoft.Extensions.AI          (IChatClient abstraction only)
```

## Run output

The CLI prints the final answer to stdout and diagnostics and the conversation ID to stderr.
Step outputs, model requests and replies, artifacts and status are saved in the conversation.
ForgeUI shows the committed history during a run and when the user reopens it.
