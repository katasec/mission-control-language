# Supervisor skill selection

Use this table in the [supervisor workflow](supervisor-workflow.md) before assigning work.
Select every applicable row. Check the actual `SKILL.md` files before delegation and
name any missing required skill when stopping. Reviewers are repository personas.
Include their full instructions in assignments.

| Work | Required skills or personas | Evidence before editing |
|---|---|---|
| Every product change | Supervisor applies [designer](../../personas/designer.md). Independent [ownership](../../personas/ownership-reviewer.md) and [simplicity](../../personas/simplicity-reviewer.md) reviewers check the design and plan. | Derive owners from the requirement and component READMEs before seeing the proposed placement. Read callers and search across affected repos for existing behaviour. Cite what to reuse, remove or add and why. |
| C# and .NET | `csharp-expert` routes to the applicable specialists. Use `microsoft-docs` for platform choices. | Name the specialist, supported pattern and Microsoft Learn reference for each platform decision. |
| HTTP APIs or Native AOT | `dotnet-webapi` for endpoints, `dotnet-aot-compat` for AOT-sensitive changes | Identify the existing API boundary, serialization and publish checks that apply. |
| Code structure | [Code style](../../personas/code-style-reviewer.md) persona and [code style rules](code-style.md) | Check the intended entry point, helper responsibilities, error handling and side effects. |
| C# consolidation or duplicate audit | `find-duplicate-methods` for semantic duplication across a source tree | Compare candidate methods and name the surviving path. For a single diff, use the ordinary reuse search above. |
| Behaviour-preserving C# changes | `csharp-refactoring` | Classify the operation and specify the proof that behaviour survives. Route new behaviour to its specialist. |
| New or changed behaviour | `code-testing` for test design and implementation | Name the observable outcome, existing regression coverage and any missing test. |
| Assess existing tests | `test-gap-analysis` for missed behaviours, `test-anti-patterns` for anti-patterns, `test-smell-detection` for smells, `coverage-analysis` for supplied or explicitly requested coverage | Identify the specific risk and the evidence needed to resolve it. |
| Hands, credentials, networking or execution | [Security architecture](security-architecture.md) and [security-and-hardening](../../skills/security-and-hardening/SKILL.md) | Identify authority, trust boundaries, failure modes and any decision for the operator. |

Carry the chosen implementation skills and their prescriptions into each approved row.
The supervisor checks them against the proposed change before any product edit. Reopen
review for affected rows if scope, ownership, contracts or the chosen approach changes.
Keep the independent diff review and live checks in the workflow.
