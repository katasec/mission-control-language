# MCL Go to Definition

One local change on `adeen/mcl-go-to-definition` from forge-mcl `8d932c3`. No push, merge or publication without approval.

```mermaid
flowchart LR
  A[MCL step] --> B{Declared mission?}
  B -->|yes| X[No definition]
  B -->|no| C[Local expert.md]
  C -->|missing| D[Adjacent lock path]
  D -->|missing or invalid| X
  C -->|file| E[VS Code Location]
  D -->|file| E
```

| Behaviour | Owner and reuse |
|---|---|
| Navigate from an expert step | forge-mcl README lines 3–5 and `editors/vscode/package.json` own MCL editor support. Add one JS entry point using [native definitions](https://code.visualstudio.com/api/references/vscode-api#languages.registerDefinitionProvider) and [implicit language activation](https://code.visualstudio.com/api/references/activation-events#onLanguage). No existing provider to replace. Keep grammar, keybindings and configuration intact. |
| Identify the step | Follow `MclGrammar.g4` and `MissionValidator.BuildMissionReferenceGraph`. Scan the current document, skipping line comments and strings. Match complete uppercase identifiers inside pipeline braces outside parentheses. Exclude all mission declarations and references, including forward references. |
| Locate its file | Core README line 44, `ExpertResolver.Locate`, `LockFileIO` and Client's `ResolveSelectedExpertSourcesAsync` govern precedence. Start beside the source, prefer `experts/<Name>/expert.md`, then look up the exact YAML key under `experts` and resolve its `path` relative to that directory, absolute or under `~/`. Use existing files only. Runtime validation, hashes and registry pulls stay in Forge. |
| Failure and security | Local editor only. No hosted tiers, identity, credentials, data stores or cross-context changes. Read the adjacent lock only as needed, return only filesystem locations for regular `expert.md` files. No URL handlers or network shares from the lock. On cancellation, invalid YAML, missing or inaccessible files return no location. Retry on the next request. |
| Simplicity | Designer rules 1, 3, 8–10. No settings, process or build step. One npm dependency, `yaml` 2.9.1 (no runtime dependencies), parsed deslop-summary and a quoted path containing a space and #. A line matcher would mishandle YAML quoting. |

## Row 1

- [x] forge-mcl `651738f` registers the provider in `extension.js`, updates the extension manifest and locks its dependency. No operator design decisions required.
- Preflight in forge-mcl passed with zero warnings and 810 non-integration tests. Mission control is documentation only.
- Done when the normal VS Code installation with the local VSIX and no overrides opens the expected Markdown from deslop-summary and a second real mission via Go to Definition. No Forge project creation or execution. Check excluded tokens, path forms and missing targets separately. Reinstall the previous VSIX to revert.

## Local verification

| Check | Observation |
|---|---|
| Default path | VS Code 1.151.1 on macOS ARM64, normal profile and existing files. Installed `~/Downloads/forge-mcl-0.2.0.vsix` with `code --install-extension`. Installed JS, grammar and language configuration matched the checkout byte for byte. |
| deslop-summary | F12 on `CSharpIdiom` and Cmd-click on `LoadSkills` opened their respective `experts/<Name>/expert.md` at line 1. F12 on `output(DotnetDeslop)` showed “No definition found”. |
| Other missions | F12 from `rogue-ai-demo/hello.mcl` opened `experts/PrintHello/expert.md` with no lock. Cmd-click in `build-operator-oci` opened `~/.forge/experts/ghcr.io/katasec/forge-kubernetes-architect/0.1.0/expert.md`. Windows and Linux gestures untested. |
| Controlled | 48 scratch checks passed against packaged and installed JS with a simulated VS Code API. Included comments, strings, variables, mission collisions, quoted and absolute paths, malformed locks, missing files, cancellation and simulated permission denials. |
| Build | `node --check`, `dotnet build -warnaserror`, 810 non-integration tests and local Native AOT build passed. VS Code CLI emitted a Node DEP0169 warning during installation. No remote changes. |

| Assignment | Model and evidence |
|---|---|
| Discover, two lenses | Sol medium requested for source and editor, csharp-expert and microsoft-docs, editor also code-testing. Confirmed Core precedence and native activation. |
| Design and review | Supervisor applied designer. Astra medium requested for combined ownership, simplicity and style with code-testing. PASS on grammar and file resolution. |
| Implement and correct | Sol high requested, implementer with code-testing. Inaccessible local files stop lookup. |
| Check and live | Same independent Astra reviewer, code-simplification, code-review-and-quality and security-and-hardening. Permission fallback FAIL corrected to PASS. Supervisor applied run. Effective delegated settings not independently observable. |
