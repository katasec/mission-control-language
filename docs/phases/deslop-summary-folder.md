# Mission folders

The mission folder owns its files. Publish already archives it and OCI pull verifies and extracts it.
Both selectors use Forge Client's existing preparation, validation and staging. For `mission.mcl`
without an asset list, Client uses .NET's [recursive file enumeration](https://learn.microsoft.com/en-us/dotnet/api/system.io.directory.enumeratefiles)
with hidden entries and reparse points excluded. Explicit lists, including an empty list, and other local entrypoint
names retain their current selection. Core owns the fixed package paths shared by discovery and
validation. Project metadata and the opt-in `forge.skills.json` descriptor are excluded
from implicit selection. The `inputs` and `outputs` reservation stays enforced by Core.

| Row | Owner and change | Evidence |
|---|---|---|
| Core | Preserve whether the TOML list exists and share the existing fixed-path set. | [Merged](https://github.com/katasec/forge-mcl/pull/158) and [Core 0.12.0 published](https://github.com/katasec/forge-mcl/actions/runs/53285016351). |
| Client | Feed recursive file names into the existing asset reader. Reuse the existing regular-file check. | [Merged](https://github.com/katasec/forge-client/pull/45) and [Client 0.33.0 published](https://github.com/katasec/forge-client/actions/runs/53285196613). |
| Deslop | Run the collector directly. Read the four references in the collector and the report instructions and template in the existing skill loader. Remove the archives and build script. | [Mission and CLI pin merged](https://github.com/katasec/forge-mcl/pull/159). All 12 mission tests passed. |

The cloud launch already carries a bounded snapshot of the package. An implicit package includes
visible ordinary files in the selected mission folder, including untracked files. The selected checkout is
a separate single input. Existing format, service tiers, identity, project permissions, and provider
selection apply. Core rejects invalid paths, size overruns, and collisions before admission. The
same staging failure handling remains in Client. There is no deployment or identity exception.

**Local verification passed.** Release builds and the macOS ARM64 Native AOT publish had zero
warnings. The native CLI validated the mission. Offline suites passed 803 Forge, 222 Client and
12 Python tests. The Forge tar round trip produced the same package hash for both selectors and
staged 11 files byte for byte. The prior collector and loader produced the same review evidence,
skills and report inputs on the same fixture. Independent review passed all three rows. The Core
0.12.0 and Client 0.33.0 packages were built and verified in a local scratch feed.

**Report comparison passed locally.** On `dotnet-bad-app` `1aacebf`, the staged pipeline with real
Codex finished all seven steps. The saved OCI `0.1.1` and new reports scored 65/90, recovered the
same three actions and passed offline browser, score and evidence-link checks. Evidence lives in
the dotnet-deslop project's `deslop-summary/verification/folder-local-pipeline-20270102-142114-474`.

**OCI 0.2.0 published.** `ghcr.io/katasec/forge-mission-deslop-summary:0.2.0` was published from
forge-mcl `3852cd4` at `sha256:01a4eb8a95db7530813493cefee06cee4e7a6b1dae3a10ff5efadd6dc8b61b7a`.
A fresh Forge pull matched all 25 source files byte for byte and produced the same package hash
as the local folder with Client 0.33.0.

**Default-path acceptance** is open. Two native CLI attempts reached the default ForgeAPI and
received `The Conversation service did not answer` before inference. The report comparison used
the existing local execution pipeline with hosted admission and history bypassed. When admission
is available, use the released CLI with Client 0.33.0 to compare the local mission and OCI 0.2.0.
