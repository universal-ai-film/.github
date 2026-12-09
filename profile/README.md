<h1 align="center">🎬 Universal AI Film</h1>

<p align="center"><strong>One intelligence. Every filmmaking workflow.</strong></p>

An open, local-first, provider-independent ecosystem for AI-generated, live-action and hybrid filmmaking. AI assists creative decisions and production; it need not generate every asset.

## Our projects

**Maintainers and coding agents:** [Execution plan — start with EP-01](https://github.com/universal-ai-film/.github/blob/main/EXECUTION-PLAN.md). This is the ordered work queue, with dependencies, acceptance gates and the first Codex handoff.

| Project | What it does | Current status | Next |
| --- | --- | --- | --- |
| [📐 Universal AI Film Contracts](https://github.com/universal-ai-film/universal-ai-film-contracts) | Canonical interoperability specifications | **V1.0.0 released** | Verify distribution; production-profile RFC |
| [🎬 Universal AI Film Director](https://github.com/universal-ai-film/universal-ai-film-director) | Seven portable filmmaking skills | **V2.8.0 released** | 2.9 skill quality and adaptive planning |
| [🤖 Universal AI Film Agent](https://github.com/universal-ai-film/universal-ai-film-agent) | Generic Java execution runtime | **V0.5.0 released** | 0.6 local-first CLI and installation |
| [🎞️ Universal AI Film Studio](https://github.com/universal-ai-film/universal-ai-film-studio) | Accessible visual workspace | **Planning / S0–S6** | S0 architecture review |

Release baselines are owner-confirmed; exact tags, artifact checksums and acceptance evidence must be verified before implementation. Private repositories may require access. No integrated production or Studio release is claimed.

**Creators:** [start with Director](https://github.com/universal-ai-film/universal-ai-film-director#-get-started), independently of Agent and Studio. Follow its supported installation instructions. Agent local installer and Studio are future deliverables.

**Contributors and coding agents:** read the relevant canonical roadmap and development/architecture documents before making changes. Verify latest main, open PRs, release evidence and pinned dependencies. Start with the next scoped review below; do not implement later milestones automatically.

## Production profiles

| Mode | Workflow |
| --- | --- |
| AI-generated | Plan, generate media, review, assemble |
| Live-action | Plan, script breakdown, cast/crew, locations, schedule, shoot, ingest and edit |
| Hybrid | Combine filmed, generated and composited assets |

Production type (short, feature, documentary, series, commercial, music video), visual medium (live-action imagery, 2D/3D animation, stop motion), autonomy (copilot, assisted, bounded autonomous), budget, output and deployment are independent dimensions. Project-level profiles guide workflow selection; shot-level methods and asset origins can differ. One project model and shared creative intelligence, not three separate applications.

## How the ecosystem fits together

```text
             Filmmaker / creator
                     |
       +-------------+-------------+
       |             |             |
    Director       Agent         Studio
    Public skills  Orchestration Visual workspace
    Knowledge      Java / DDD    Human review
       |             |             |
       +------ Versioned contracts-+
                     |
              Contracts repository
```

### Architecture and ownership

Director owns cinematic knowledge, Project Bible, continuity and creative proposals; its seven skills remain portable via native skills installation. Agent owns optional provider-neutral Prompt Intelligence (OFF / REVIEW / AUTO), generic reasoning, deterministic policy and execution, durable AI/human/software tasks, provider adapters and budgets. Studio owns visual interaction and accessible local planning; it does not duplicate execution authority. Contracts owns versioned interchange schemas, not internal runtime entities. All consumers pin immutable compatible versions. No fifth repository or microservices without demonstrated need.

Personal deployment requires no mandatory PostgreSQL, Docker, Maven, account or paid provider. Agent evaluates embedded storage and packaged CLI in 0.6; PostgreSQL remains optional server infrastructure. Provider credentials remain outside projects; subscriptions are usable only through officially permitted integrations. Creative approval, tool grants, spending, uploads and publication are distinct permissions. Human tasks may wait durably without active LLM calls. Preserve locks, revision lineage, rights and consent.

## 🗺️ Unified ecosystem roadmap

One ordered development roadmap across all four projects. Each step corresponds to a work package in the [execution plan](https://github.com/universal-ai-film/.github/blob/main/EXECUTION-PLAN.md), which owns detailed dependencies, acceptance criteria and progress evidence.

**Current baseline:** Contracts V1.0.0 · Director V2.8.0 · Agent V0.5.0 · Studio not started.

**Start now:** EP-01 — Agent V0.6 architecture review. Independent Director, Contracts and Studio research may overlap only as permitted by the execution plan; the order below is the default delivery sequence, not a strict dependency chain.

| Step | Project | Deliverable | Status |
| --- | --- | --- | --- |
| EP-01 | Agent | V0.6 architecture review: SQLite vs H2, Spring Data JDBC dialect/migrations, locking, crash recovery, CLI and packaging alternatives | **Next — review** |
| EP-02 | Agent | Embedded persistence adapter and migrations | Planned |
| EP-03 | Agent | CLI and local workspace/configuration | Planned |
| EP-04 | Agent | Pinned skill installation and diagnostics | Planned |
| EP-05 | Agent | Packaged 0.6 acceptance | Planned |
| EP-06 | Director | 2.9 read-only skill audit and acceptance design | Planned |
| EP-07 | Director | 2.9 adaptive planning and scoped revision improvements | Planned |
| EP-08 | Contracts | 1.0.0 distribution verification and production-profile RFC | Planned |
| EP-09 | Contracts | Implement approved minimal profile schemas and consumer fixtures | Planned |
| EP-10 | Director | V3 production-profile planning and portable handoff | Planned |
| EP-11.0 | Agent | Spring AI infrastructure review and approved simplification before live LLMs | Planned |
| EP-11 | Agent | 0.7 live LLM, controlled tools and optional Prompt Intelligence | Planned |
| EP-12 | Contracts | Portable project, asset lineage and task/event interoperability RFC and minimal schemas | Planned |
| EP-13 | Agent | 0.8 deterministic dependency execution, human wait/resume, media adapters, budgets and TUI | Planned |
| EP-14 | Studio | S0 architecture and read-only consumer design | Planned |
| EP-15 | Studio | S1–S6 planning MVP | Planned |
| EP-16 | Director | V3.x live-action planning and post-production guidance | Planned |
| EP-17 | Agent + Studio | 0.9 versioned API/events and production UI (split: Agent interfaces before V1.0; Studio UI after V1.0 and readiness) | Planned |
| EP-18 | Studio + Agent | Timeline, composition and hybrid workflow (integrated delivery after Agent V1.0) | Planned |
| EP-19 | All | Independent Agent V1.0 acceptance first; integrated acceptance and other stable release decisions separately | Planned |

### Individual technical roadmaps

Read [Agent roadmap](https://github.com/universal-ai-film/universal-ai-film-agent/blob/main/docs/ROADMAP.md), [Director roadmap](https://github.com/universal-ai-film/universal-ai-film-director/blob/main/docs/ROADMAP.md), [Contracts roadmap](https://github.com/universal-ai-film/universal-ai-film-contracts/blob/main/docs/ROADMAP.md), and [Studio roadmap](https://github.com/universal-ai-film/universal-ai-film-studio/blob/main/docs/ROADMAP.md). Each is authoritative for its release train.

### Shared integration milestones (proposed)

| Gate | Outcome |
| --- | --- |
| E1 | Pinned contract compatibility and negative fixtures |
| E2 | Portable project packages, recovery, production profiles and asset provenance |
| E3 | Human-approved scoped revisions and handoffs |
| E4 | Controlled AI, human and software execution, capability registry, budgets and recovery |
| E5 | Rights-cleared playable film, assembly and inspected QA |
| E6 | Live-action and hybrid interoperability with real-world human review |

Sequence: finish foundations; local Agent 0.6; real LLMs and Director skills; first AI short film; live-action copilot and recorded footage; hybrid production; independent Agent V1.0 acceptance; unified Studio integration when ready after Agent V1.0. Studio S0–S6 planning MVP may proceed independently. Do not delay the first vertical slice for professional collaboration, distributed workers or advanced compositing.

### Independent Agent V1.0 and post-release roadmap

Agent V1.0 is a standalone CLI/TUI product release, not contingent on Studio readiness, UI delivery or integrated ecosystem acceptance. V0.9 prepares versioned API/events and validates them using consumer fixtures and standalone workflows. Preserve all existing AI/live-action/hybrid acceptance within supported scope. Studio S0–S6 may proceed independently; full integration follows Agent V1.0 when Studio is ready. Existing EP identifiers and deliverables are retained; see the execution plan for split gates.

| Future lane | Additive capabilities |
| --- | --- |
| Agent V1.1 candidate | Studio integration when ready, read-only first; no duplicate execution authority |
| Agent V1.x | Intelligent long-term memory; capability-aware model routing; creative branching and selective adoption; multimodal quality intelligence |
| Agent V1.x | Budget and production strategy optimization; Skill Creator; adaptive autonomy (manual, assisted, supervised, bounded autonomous); evidence-driven learning with reviewed improvements |
| Agent V2.0 research | Adaptive multi-agent orchestration only where measured benefits justify complexity |
| Agent V2.x demand-gated | Collaborative production, role-based review and distributed execution when justified |

These are additive candidates, not fixed release promises or implementation authorization. Agent remains generic; Director owns cinematic knowledge, Contracts owns interoperability and Studio owns visual interaction. Preserve deterministic permissions, budget limits, privacy, provenance, immutable revisions and human review; no silent self-modification. See the [Agent canonical roadmap](https://github.com/universal-ai-film/universal-ai-film-agent/blob/main/docs/ROADMAP.md) for detailed acceptance boundaries. Prioritize after V1.0 based on user feedback and evidence; Studio readiness must not block other independent Agent improvements.

## Competitive research and acceptance

Study VideoAgents (workflow specialization), Renku (local-first), OpenMontage (production and costs), OpenFilm (portable representation), WaooWaoo (asset lifecycle) and Crayotter (dependency scheduling). These are research leads, not verified superiority claims. Record exact revisions, licenses, actual runs and limitations before adopting ideas. Evaluate Agent Skills, MCP, Fountain/FDX, OpenTimelineIO, C2PA and OpenUSD only as needed.

Benchmark the robot-and-flower scenario, The Last Light and rights-cleared live-action/hybrid fixtures. Target installation under five minutes, zero mandatory external services in personal mode, zero unauthorized execution/spend, checkpoint recovery, preserved unaffected approved assets, portable export/import and independent creative quality/usability. Targets are not measured results. The Last Light Production GO remains HOLD.

## Principles

- **Creator control:** explicit approval for consequential actions.
- **Free/local-first:** manual, offline and local workflows; paid services optional.
- **Portable and provider-neutral:** no mandatory host or provider.
- **Reliable and honest:** distinguish tests from real production evidence.
- **Accessible and private:** usable interfaces, recoverable data, consent and rights.
- **Independent products:** one canonical roadmap per repository.

## Governance

PR-only protected main, independent SemVer, pinned compatibility, ADRs for architecture and RFCs for shared contracts. Preserve historical evidence and distinguish deterministic tests, owner-operated trials, independent host/user tests and inspected media. Review exact-SHA CI, full diff, security and limitations. No merge, tag, release, paid operation or publication without separate owner approval. Roadmap approval is not implementation authorization.

Feedback, reproducible test reports and contributions are welcome through the respective project repositories.

**Plan thoughtfully. Create responsibly. Keep creative control.**

*From imagination to cinema, any production method.*
