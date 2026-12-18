# Universal AI Film — final target ecosystem architecture

This document owns ecosystem boundaries and engineering policy. The [execution plan](EXECUTION-PLAN.md) owns sequencing, progress and acceptance evidence. The [organization profile](profile/README.md) provides navigation.

## Background

Universal AI Film supports AI-generated, live-action and hybrid filmmaking through four independent, local-first products. Agent also serves generic non-film workflows. Use modular monoliths where applicable. Products use versioned interfaces and maintain their own data stores.

| Repository | Implemented baseline | Target responsibility |
| --- | --- | --- |
| [Contracts](https://github.com/universal-ai-film/universal-ai-film-contracts/commit/229deb0b329ad6dc81c9ce34b839949e80fa1040) | v1.0.0, four canonical schemas | Wire shape, compatibility, release evidence |
| [Director](https://github.com/universal-ai-film/universal-ai-film-director/commit/f060aa14faadf2d222a72a2e1bdeb1d87aacca3b) | v2.8.0, seven skills and independent bundles | Filmmaking reasoning, revisions and behavioral examples |
| [Agent](https://github.com/universal-ai-film/universal-ai-film-agent/commit/90c0789d48670f980f5c85971bbb0de6e430f112) | v0.5.0 published. Later main contains owned SQLite workspace, CLI, signed package intake and scripted execution. | Independent execution runtime, authorization, durable effects, optional providers |
| [Studio](https://github.com/universal-ai-film/universal-ai-film-studio/commit/5cee65cf089de0873f45d826955359a5ddae99ea) | Design only | Accessible browser-based film project workflows |
| [.github](https://github.com/universal-ai-film/.github/commit/2b54474256b623210a5c16e3d9b24db287927cb4) | Profile and execution plan | Ecosystem policy and evidence ledger |

## Requirements with MoSCoW prioritization

- **Must** preserve four independent products, standalone releases, canonical wire ownership, explicit execution authority and a local-first default. Use modular monoliths where applicable.
- **Should** reuse fixtures and release verification across boundaries and support production planning across AI, live-action and hybrid workflows.
- **Could** offer optional Studio and Agent integration with a qualified local API.
- **Won’t in this architecture** use microservices, Kubernetes, additional product repositories, mandatory cloud infrastructure or a shared database between products.

## Method and architecture

Arrows point from consumer to dependency. Solid edges are present. Dashed edges describe optional package qualification or future integration.

```mermaid
flowchart TD
    D["Director build"] --> C["Contracts releases"]
    A["Agent film adapter"] --> C
    A -.->|Optional skill package| D
    S["Studio browser app"] -.->|Pinned wire schemas| C
    S -.->|Optional API client| A
```

```mermaid
flowchart TD
    F["Filmmaker"] --> H["Compatible skill host"]
    H --> D["Director skills"]
    F -.-> S["Studio local workspace"]
    O["Runtime operator"] --> A["Agent CLI"]
    A -.-> M["Explicitly configured model"]
    A -.-> T["Approved tool adapter"]
```

| Public surface | Authority | Integration and compatibility |
| --- | --- | --- |
| Versioned schemas and artifacts | Contracts | Maven, npm and portable ZIP carry identical approved schema bytes. Consumers pin artifacts and declare accepted wire versions and validation policy. |
| Skill folders, packages and film handoffs | Director | Seven hosts-compatible entry points. Film exports validate at supported boundaries. Optional Agent install requires qualified package provenance and user consent. |
| CLI and signed package intake | Agent | CLI product owned by Agent, package trust independent from content selection and execution permissions. Future API has its own versioning and projections. |
| Local file import, project inspection and export | Studio | Contracts authorizes wire shape. Studio owns projection and local state. Director examples demonstrate behavior. |
| Approved integration claims | Org and participating products | A version-pair evidence record names artifact digest, wire version, tested transfer and prohibited capabilities. Independent publication can proceed within declared supported scope. |

Project IDs, revisions and provenance are portable evidence. The source project and its user-directed versions own creative decisions. Studio owns projections and local UI persistence. Agent owns security grants, budget ledger, run history, trusted skill catalog and its persistence. Credentials are host-profile secrets. A project import, package signature or model response cannot confer execution authority.

## Agent as the execution engine for Studio

Agent serves terminal users directly and, after standalone V1.0, powers optional Studio execution. Director supplies filmmaking knowledge. Contracts governs shared interchange formats. Studio owns visual planning and review. Agent exposes versioned application interfaces for Studio and future authorized clients. The browser-first planning MVP remains independently usable.

A user can start a run in the terminal and review it in Studio by project ID, revision and run ID. Both clients use one execution authority. Agent enforces permissions, costs, retries and recovery. Studio retains drafts and projections without direct access to Agent storage. A disconnected view cannot authorize work.

Qualify explicit pairing with an existing Agent first. A future desktop distribution may launch a bundled Agent through the same authenticated interface. Only the launcher that owns an instance may manage its lifecycle. Prevent competing workspace owners, preserve external installations and keep inference runtimes separate. No desktop framework or new shared schema is selected here.

## Implementation approach

This document defines organization-wide policy. Product architecture documents own implementation design, product roadmaps own detailed tasks, and historical ADRs preserve decisions and their evidence. Use dependency constraints in each repository's native tooling. No synchronized release requirement. A breaking wire change needs a distinct version and readers with a tested supported window. Artifact redirects or latest tags cannot replace immutable pins.

### Architecture fitness functions

| Check | Automated verification |
| --- | --- |
| Ownership | Contracts CI enumerates the canonical schema inventory and approved digests. Director copy check and Agent/Studio package resolver checks assert provenance; no hand-authored canonical forks. |
| Independence | Build each repository from only documented dependencies. Install each Director skill alone. Run Agent without Director/Studio/PostgreSQL. Launch Studio's standalone tests with no Agent service. |
| Agent boundaries | Extend existing FoundationArchitectureTest ArchUnit rules to deny framework imports in domain, dependencies from policy to adapters, and tool execution manager access from model packages. Test forbidden fixtures. |
| Generated files | Director existing build-skill-runtimes.js and build-skill-contracts.js check exact generated bytes. Windows CRLF checks and package inventory tests remain required. |
| Release closure | Contracts manifest and parity. Agent dependency tree, SBOM, notices, reproducibility and exact candidate Linux/Windows qualification. Workflow actions pinned to reviewed SHAs. |
| Trust/authorization | Run denial/no-side-effect, restored-state, package tamper and import bounds tests in owning repos. Ecosystem only aggregates evidence references. |

## Milestones and dependencies

EP-01–EP-05 retain existing work and status evidence. Follow the scoped EP-05 development continuation gate and AG-03 evidence review before EP-11.0. Require full EP-05 qualification on the exact final candidate before EP-19A release acceptance. EP-06/07 Director and EP-08/09 Contracts can use released inputs independently. EP-10 consumes qualified profiles. Studio S0 through S6 have their own acceptance. EP-17A and EP-19A cover Agent API design and standalone acceptance. Actual Studio link remains EP-17B after standalone Agent release and Studio readiness. Reserve EP-18 and EP-19B for optional integrated acceptance. The [execution plan](EXECUTION-PLAN.md) owns sequencing and status.

## Gathering results and acceptance

| Gate | Required proof |
| --- | --- |
| Contracts | Cross-language fixtures, compatibility direction, local references and published schema-byte parity |
| Director | Offline installation, seven skill entry points, scoped revision, checkpoint restart and independent host/filmmaker assessment |
| Agent generic | Clean local install, generic non-film workflow with at least one qualified real model endpoint, scoped denial/approval, recovery/cancel and portable evidence |
| Studio | Accessible local inspect, correct invalid/unsupported behavior, explicit backup and restore, independent operation |
| Director–Agent | Verified pinned package intake, selection and compatibility; output transfer proven separately from tool execution |
| Studio–Agent | Authenticated bounded local read path, reconnect/resync, denied origins and independent product behavior |
| Film profiles | AI: plan and evidence of approved inputs/outputs. Live-action: crew/shot evidence and recorded-footage provenance. Hybrid: mixed origins/methods, shared continuity and no invented rights. Rendering, paid work and real production are separate qualifications. |

Each product defines proposed thresholds and qualifies them against reference hardware and representative workloads. Record machine, dataset, OS/runtime, SHA, warm/cold setup, repetitions and failures. A test skipped or unrun remains such.

## Security and operational constraints

| Threat and actor | Control | Residual risk |
| --- | --- | --- |
| Prompt injection or untrusted skill, source or host | Data-only instructions, least context, verified immutable package, explicit action validation and deterministic Agent authorization | Integrity does not prove benign content or reliable model output |
| Package tampering or rollback | Approved release anchor, digests and signature verification, trust policy, bounded intake, quarantine | Offline verification cannot attest undistributed revocations |
| Malicious file, traversal or unsafe preview | Closed wire validation, size bounds, local refs, safe rendering and selected workspace roots | OS/filesystem semantics and decoder vulnerabilities require qualification |
| Credential exposure | Secret references, adapter-local resolution, scoped endpoints, redacted output and test fixtures | Host compromise and provider-side retention require separate threat treatment |
| Unauthorized spending or uncertain effect | Exact approvals, atomic reserve, durable intent/fence, receipts, HOLD and reconciliation | Some providers cannot prove effect status; manual resolution may remain necessary |

Product-local machine-readable errors use stable category, correlation ID and bounded safe details. Portable interoperability fixtures compare category and path, without requiring identical error implementation. Omit credentials, prompt bodies, raw paths and provider payloads from standard diagnostics.

## Architectural decisions

| Product | Approved technology |
| --- | --- |
| Contracts | JSON Schema Draft 2020-12; Maven, npm and portable distribution; Ajv and NetworkNT parity qualification |
| Director | Markdown, Node.js, CommonJS, seven generated standalone portable bundles |
| Agent | Java 25, Spring Boot, Maven, Picocli, ArchUnit, stable Spring AI behind ModelPort, SQLite JDBC, optional PostgreSQL and Flyway |
| Studio | Angular standalone, strict TypeScript, Signals, selective CDK/Material, Ajv, IndexedDB at the persistence milestone, Playwright |

Agent uses the experimental Spring AI Agent graph in the implementation baseline. Direct deterministic Java traversal is preferred only if EP-11.0 proves packaged parity and meaningful simplification. Stable Spring AI provider integration prefers low-level ChatModel behind ModelPort. Agent owns every invocation and tool decision. REST/SSE, MCP, FFmpeg and OpenTimelineIO remain optional, separately qualified integrations. Shared product databases are outside the architecture.

Keep pinned current supported stacks through acceptance. For updates record upstream support, license, advisories, compatibility, size and test impact. Security patches get prioritized review and explicit regression evidence. Major changes require ADR and compatibility tests. Require SHA-pinned publishing actions first, then ordinary CI, scoped job permissions and separation of release approval. Require PR review and verify effective branch protections before claiming enforcement. Inventory transitive dependencies and corresponding notices per shipped artifact. Distinguish application SBOM from distribution SBOM. Repo owners approve their releases and the ecosystem owner approves cross-product claims.

## Refactoring and deprecation requirements

Record implementation, acceptance and publication separately in the [execution plan](EXECUTION-PLAN.md). Keep the profile concise. Before removal name affected consumers and replacement, verify source/build/runtime/package/release references, provide a migration or compatibility period where needed, preserve historical ADRs and define rollback. Retain generated bundles and DB migrations. Product architecture owners specify concrete changes and the evidence required before removal.

## Outstanding evidence

Agent exact-main CI absent at audit. Prior #74 failures had empty steps and unknown cause. Verify authorized Actions status, logs and exact candidate gates. Public rulesets were disabled in the audit; effective private settings remain unverified. EP-11.0 parity, Director packaged validator and filesystem qualification, Studio exact dependency pins, production-profile fixtures and optional API proofs remain open. This document does not establish release readiness or report benchmark results.

## External inference ownership and optional Model Manager

Agent V1.0 integrates with explicitly configured external inference endpoints. Users manage local runtime and model installation; Agent provides configuration, connection diagnostics and actionable setup guidance. No embedded inference engine or bundled weights; scripted users need no local runtime. Real local inference qualification is mandatory for standalone V1.0 under EP-19A. Hosted inference is deferred until after standalone V1.0 and requires separate security qualification and approval before activation. Retain Spring AI, ModelPort and controlled OkHttp; controlled DoH remains unqualified future research. See [AG-07.3D](https://github.com/universal-ai-film/universal-ai-film-agent/blob/main/docs/qualification/universal-ai-film-ag-07-configured-model-qualification.md#ag-073d-architecture-decision).

Optional pre-V1.0 Model Manager is a separate application capability with dedicated management ports, outside ModelPort and run execution authority. Evaluate supported runtime/model discovery, hardware-aware recommendations, guided installation/download/update, named nonsecret profiles, explicit consent, integrity and provenance, licensing, resource limits, cancellation and cleanup. No automatic installation, elevation, paid inference or silent provider switching. External runtimes own inference. Studio may consume qualified interfaces later; no new Contracts or Director prerequisite. This expanded scope preserves existing qualification gates and requires separate implementation approval. See [Agent architecture](https://github.com/universal-ai-film/universal-ai-film-agent/blob/main/docs/ARCHITECTURE.md).

## Agent installation ownership and expanded V1.0

Agent PR #111 establishes the target direction for a unified installation and storage lifecycle covering default, custom, legacy and project-local storage. The installation catalog owns physical root classification and coordination; existing bounded contexts retain content ownership, durable fences and execution authority. No shared product database or additional mandatory service is introduced. Deployment exclusion and independent rollback witness require separate ADRs and qualification; a catalog alone proves neither. Native publication requires verified destination enrollment, retained native custody, signed admission provenance, workspace-bound receipts, durable residue accounting and qualified no-replace publication. Production remains disabled until separate activation approval. See [Agent storage target](https://github.com/universal-ai-film/universal-ai-film-agent/blob/11648a2bb91db3ffebe2d7e1fb29167dfcd6cfd0/docs/architecture/INSTALLATION-STORAGE-OWNERSHIP.md).

The [accepted Agent plan](https://github.com/universal-ai-film/universal-ai-film-agent/blob/11648a2bb91db3ffebe2d7e1fb29167dfcd6cfd0/docs/ROADMAP.md#expanded-standalone-v10-implementation-plan) moves model profiles, additional provider development, optional runtime management, project memory, context compaction, prompt intelligence and routing into pre-V1.0 scope. Hosted activation retains its separate deferral and security gates. Agent remains standalone; Studio and Director do not become runtime prerequisites.
