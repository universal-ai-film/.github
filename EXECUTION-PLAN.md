# Ecosystem execution plan

Status: proposed for owner review, 2026-12-01. Strategic roadmap: [organization profile](profile/README.md). Individual repository roadmaps remain authoritative for release scope; this document sequences cross-repository work. Baselines owner-confirmed: Contracts 1.0.0, Agent 0.5.0, Director 2.8.0, Studio unstarted. Verify tags and current main before starting.

## START HERE — next work item EP-01

Primary lane: Agent 0.6. Secondary lane: Director 2.9 review, then Contracts research. Studio S0 only after owner approval. For a solo maintainer, keep at most one implementation PR active at a time; independent read-only reviews may overlap. No dates promised.

| ID | Repo | Work package | Depends on | Acceptance / output |
| --- | --- | --- | --- | --- |
| EP-01 | Agent | V0.6 architecture review: SQLite vs H2, Spring Data JDBC dialect/migrations, locking, crash recovery, CLI and packaging alternatives | Verify 0.5.0/A4.5 | ADR proposal, parity matrix, feasibility evidence, explicit owner decision |
| EP-02 | Agent | Embedded persistence adapter and migrations | EP-01 approved | Real database tests for atomic audit, revisions, locks, stale approvals, idempotency, restart and uncertainty; PostgreSQL regression |
| EP-03 | Agent | CLI and local workspace/configuration | EP-02 | init/run/status/resume, private defaults, clear errors, mock offline operation |
| EP-04 | Agent | Pinned skill installation and diagnostics | EP-03 | Explicit install/update/remove, digest/path validation, immutable run pins, doctor |
| EP-05 | Agent | Packaged 0.6 acceptance | EP-04 | Clean install without Maven/PostgreSQL/Docker; upgrade/uninstall, supported OS evidence, exact SHA CI, separate release GO |
| EP-06 | Director | 2.9 read-only skill audit and acceptance design | Verify 2.8.0 | Seven-skill baseline, token/continuity/revision gaps, prioritized scoped PRs |
| EP-07 | Director | 2.9 adaptive planning and scoped revision improvements | EP-06 approved | Existing hosts and seven skills pass regression; locked shots preserved; separate release GO |
| EP-08 | Contracts | 1.0.0 distribution verification and production-profile RFC | Verify published artifacts; EP-06 findings | Compatibility fixtures, independent dimensions, shot-level methods, legacy defaults, no speculative version bump |
| EP-09 | Contracts | Implement approved minimal profile schemas and consumer fixtures | EP-08 approved | Backward compatibility, negative tests, artifact parity and separately approved release |
| EP-10 | Director | V3 production-profile planning and portable handoff | EP-07, EP-09 | AI/live-action/hybrid planning fixtures, no execution authority duplication |
| EP-11.0 | Agent | Spring AI infrastructure review and approved simplification | EP-05 | Reviewed decision matrix, regression evidence and owner-approved gate closure before EP-11 |
| EP-11 | Agent | 0.7 live LLM, controlled tools and optional Prompt Intelligence | EP-05, EP-11.0 | Secure BYOK/local endpoint, capability catalogue, structured output, consent and denial tests; prompt enhancement acceptance; approved real Director run |
| EP-12 | Contracts | Portable project, asset lineage and task/event interoperability RFC and minimal schemas | EP-09, actual consumer needs | Versioned fixtures, migration, rights and no credentials in exports |
| EP-13 | Agent | 0.8 deterministic dependency execution, human wait/resume, media adapters, budgets and TUI | EP-11, applicable EP-12 contracts | Mock-first failure/recovery, scoped reruns, explicit spending grants, one approved playable AI short film |
| EP-14 | Studio | S0 architecture and read-only consumer design | Owner approval; baseline fixtures | Accessible Angular design, dependency boundaries, approved S1 scope |
| EP-15 | Studio | S1–S6 planning MVP | EP-14 | Follow existing roadmap gates: import, recovery, storyboard, safe edits, handoff and independent acceptance |
| EP-16 | Director | V3.x live-action planning and post-production guidance | EP-10 | Script breakdown, crew/equipment/schedule, continuity and human-reviewed handoffs |
| EP-17 | Agent + Studio | 0.9 versioned API/events and production UI (split gates below) | Agent: EP-13, applicable EP-12; Studio: Agent V1.0, EP-15, Agent interfaces | Read-only first, approvals, progress, asset review, recorded footage and human-task completion |
| EP-18 | Studio + Agent | Timeline, composition and hybrid workflow | EP-16, EP-17 Studio integration, Agent V1.0 | Non-destructive edits, imported/generated assets, export, rights-cleared hybrid fixture |
| EP-19 | All | Independent Agent V1.0 acceptance and integrated stable release decisions (split gates below) | Agent: EP-13, EP-16 applicable handoffs, EP-17 Agent interfaces; integrated: EP-18 | Independent AI/live-action/hybrid tests, portability, security, cost/recovery, supported scope; individual release approvals |

EP-06, EP-08 and EP-14 research can proceed independently of EP-02–05 when approved; do not block Agent 0.6 on new filmmaking schemas. Split multi-repository packages into separate PRs with pinned upstream artifacts. EP-12 is incremental, not a requirement to standardize every future feature upfront.

### EP-11.0 — Spring AI infrastructure review and simplification gate

After EP-05 acceptance and before live-provider implementation in EP-11, perform a scoped architecture review against the latest accepted Agent baseline and official Spring AI documentation, release notes and pinned compatible artifacts. Verify actual API availability, maturity, Java/Spring compatibility, licenses and transitive dependencies; do not assume announced features are stable.

- Inventory custom infrastructure and compare it with stable Spring AI and other maintained libraries: model adapters, structured output, streaming, advisors, sessions/memory, tool callbacks, observability, retry and cancellation integration, and model-facing skills. Record adopt/adapt/retain/defer decisions with evidence and maintenance trade-offs.
- Keep Spring AI behind hexagonal ports. Preserve AgentRun, deterministic authorization, one-step-per-model-call accounting, budgets, deadlines, cancellation, replay, recovery, verified skill selection, secure storage and provider neutrality. Disable or constrain implicit tool loops and retries that bypass these guarantees.
- Use offline prototypes and targeted tests before proposing small refactoring PRs. Compare complexity, dependencies, startup/memory and runtime behavior; preserve Windows/Ubuntu, offline packaging, SBOM/legal evidence and existing acceptance. No paid calls without separate approval.
- Deliver a reviewed decision matrix, ADR where needed, regression evidence and an ordered minimal refactoring plan. Complete approved necessary refactors before live-provider implementation; a justified no-change decision is valid. Defer experimental Spring AI Agent orchestration until stable APIs and measured benefits justify a separate review, normally after V1.0.
- This is an additive gate, not a new release or permission to rewrite the domain. Preserve existing milestones, EP numbering and standalone V1.0 independence from Studio. Owner approval is required for implementation and gate closure.

### EP-11 — Prompt Intelligence sub-step

After secure provider configuration, structured model output and bounded usage controls are validated, implement the optional generic prompt enhancement use case in a separate scoped Agent PR before real Director planning acceptance. Preserve original intent and input; support OFF (initial default), REVIEW (approve/edit/reject) and opt-in AUTO. Reuse model ports and deterministic authorization; enhancement cannot grant permissions or execute tools. Require bypass, ambiguity, multilingual intent, injection, budget, cancellation, failure and replay fixtures, plus comparative quality/latency/cost evidence. No paid calls without separate approval. See the [Agent canonical roadmap](https://github.com/universal-ai-film/universal-ai-film-agent/blob/main/docs/ROADMAP.md). EP-13 adds interactive terminal review; EP-17 exposes the same capability through Studio. No new repository or shared schema required initially. Existing EP numbering remains unchanged; only the Studio-dependent release gates are split as described below.

### Standalone release sequencing — EP-17 and EP-19 split gates

Retain every existing work package and acceptance objective. EP-17A and EP-19A are sub-gates, not replacements or renumbering:

- EP-17A (Agent V0.9): versioned API/events, read-only first, standalone CLI/TUI and consumer fixtures for approvals, progress, asset review, recorded footage and human-task completion. No Studio implementation dependency.
- EP-19A (Agent V1.0): standalone installation, security, recovery, cost, portability and independent AI/live-action/hybrid acceptance within documented supported scope. Use CLI/TUI and fixtures; no EP-15, EP-18 or Studio release prerequisite. Separate owner release GO.
- EP-17B (after Agent V1.0 and Studio readiness): actual Studio integration using the accepted interfaces; read-only first, then production UI and human review. EP-18 follows this integration.
- EP-19B: retain integrated acceptance and separate stable release decisions after EP-18. Studio S0–S6 and independent research may proceed earlier under existing approval rules.

Default delivery order for this portion: EP-17A → EP-19A → EP-17B → EP-18 → EP-19B. EP-14–16 retain their existing independent scope and applicable dependencies. No current V0.6 scope change.

### Post-V1.0 future work queue (proposed sequencing)

After standalone acceptance, scope separate reviewed work packages for Studio integration when ready; intelligent long-term memory; model routing; creative branching; multimodal quality intelligence; budget and production strategy optimization; Skill Creator; adaptive autonomy; and evidence-driven learning with human-approved changes. V2.0 adaptive multi-agent research and V2.x collaboration/distributed execution are evidence- and demand-gated. Exact minor versions and ordering remain open except that actual Studio integration follows Agent V1.0. Use the Agent canonical roadmap for detailed boundaries and acceptance; do not authorize implementation from this queue alone.

## First coding-agent handoff (copy into Codex)

Repository: https://github.com/universal-ai-film/universal-ai-film-agent

Task: EP-01 — Agent V0.6 architecture review only. Verify latest main, open PRs, v0.5.0 release and A4.5 evidence. Read docs/ROADMAP.md, docs/architecture/ADR-003-DURABLE-STATE.md, existing persistence ports/adapters, migrations, tests and packaging. Compare SQLite and H2 using actual framework compatibility, transaction and crash-recovery constraints, distribution and maintenance. Evaluate Picocli/JLine and jlink/jpackage; distinguish basic CLI from later TUI. Propose minimal scoped implementation PR sequence EP-02–05 and explicit parity acceptance tests. Report evidence, unknowns, alternatives and recommended decision. No runtime implementation, dependencies, other repository changes, paid calls, merge or release. A documentation-only review PR may be opened; owner approval required before EP-02.

## Execution protocol

For every package: verify current main and active PRs; read canonical roadmap and ADRs; state exact scope, exclusions, dependencies and acceptance tests; obtain required approval; branch from main; implement one scoped PR; run available tests and exact-SHA CI; review full diff and record actual evidence/limitations; owner merges; update status only after verification. Release/tag, paid operations and production GO require separate approval. Never claim unexecuted tests passed. Keep The Last Light Production GO HOLD.

## Progress tracking

Initially EP-01 is READY FOR REVIEW; all other items are PLANNED or dependent on gates. After each accepted package, update this document with status (READY / IN PROGRESS / BLOCKED / ACCEPTED), PR link, exact SHA, evidence link and next eligible package. Do not mark a roadmap proposal as implemented. Reconcile conflicting roadmap language through a scoped documentation PR before implementation.

## Product gates

First usable local Agent (EP-05); first real Director run (EP-11); first playable AI short film (EP-13); live-action copilot (EP-16/17A); standalone Agent stable acceptance (EP-19A, including supported hybrid workflows); Studio integration (EP-17B); integrated hybrid film (EP-18); integrated stable acceptance (EP-19B). Use robot-and-flower, The Last Light and rights-cleared live-action/hybrid fixtures. Benchmark installation, recovery, locked asset preservation, budget, portability and independent quality. No claim of competitor superiority without measured evidence.
