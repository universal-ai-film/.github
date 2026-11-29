# 🎬 Universal AI Film

**Open, portable, human-directed filmmaking — from creative ideas to production workflows.**

Universal AI Film is an ecosystem built around four independent, complementary projects: shared interoperability contracts, a public filmmaking skills library, an agentic orchestration engine and an optional visual film-planning workspace. Our goal is to help creators plan, review, and eventually produce films with clear creative control, portable project data, and optional production tools.

## Our projects

| Project | What it does | Current status |
| --- | --- | --- |
| [📐 Universal AI Film Contracts](https://github.com/universal-ai-film/universal-ai-film-contracts) | Canonical JSON schemas, skill package specification and versioned distribution. | **V1.0.0 Maven Central publication confirmed by maintainer; independent remote verification pending.** |
| [🎬 Universal AI Film Director](https://github.com/universal-ai-film/universal-ai-film-director) | Seven portable agent skills: one Director and six specialists for story, visual direction, cinematography, video production planning, sound and continuity/QA. Project Bible, approval-safe revisions, portable contracts and budget-aware planning. | **V2.7.0 released.** V2.8 targets Contracts adoption, skill improvements and portable distribution; V3 focuses on portable filmmaking skills and live-action assistance. Independent end-to-end agent and real-media quality remain subject to evidence. |
| 🤖 Universal AI Film Agent | Independent agentic orchestration engine using Java 25, Spring Boot and DDD; planned reuse of versioned Director skills, controlled tools, state and human approval. | **Private / V0.2.0 released (owner confirmed).** Bounded mock agent runtime; V0.3 targets a pinned Contracts Maven dependency and generic local skill loading. |
| [🎞️ Universal AI Film Studio](https://github.com/universal-ai-film/universal-ai-film-studio) | Planned accessible, local-first Angular workspace for Project Bible inspection, storyboards, shot timing, references, approvals and future production handoffs. | **Planning / S0–S6 roadmap.** No runnable application or published Studio release yet. The repository may not be publicly accessible during early development. |

**Use Director independently.** Agent and Studio are optional products; both are intended to consume versioned Contracts releases without copying the skills. No mandatory paid provider is part of the core vision.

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

### Shared integration milestones (proposed)

| Gate | Creator outcome |
| --- | --- |
| **E1 — Contract compatibility** | Consumers validate pinned Contracts releases and Studio safely reads compatible project snapshots. |
| **E2 — Portable project packages** | Projects, revisions and asset provenance can be transferred and recovered. |
| **E3 — Human-approved handoffs** | Creators review and authorize scoped Director proposals. |
| **E4 — Controlled production** | Optional adapters execute only explicitly authorized jobs and budgets. |
| **E5 — Assembly and QA** | Approved assets can be assembled and evaluated against production criteria. |
| **E6 — AI/live-action interoperability** | Future workflows can coordinate AI-generated, filmed and hybrid projects. |

These are **future coordination goals**, not claims of implemented Studio integration, autonomous media generation or released provider adapters. Each project maintains its own releases and acceptance evidence.

Contracts owns canonical interchange schemas and package specifications; Director bundles verified standalone copies. Agent owns future autonomous execution; Director retains its portable supporting runtime and canonical filmmaking knowledge. Studio owns visual interaction. Director retains standalone GitHub/Skills CLI installation; Agent plans validated filesystem-based skill loading with version and content pinning; no Skills Maven JAR is required. Contracts npm publication is deferred until Studio needs it. Consumer integration is planned, not implemented.

## Principles

- **Creator control:** consequential creative changes, provider operations, spending and publication require explicit approval.
- **Free/local-first:** support manual, offline or local workflows; paid services remain optional.
- **Portable and provider-neutral:** avoid mandatory dependence on one agent host or media provider.
- **Reliable and honest:** distinguish deterministic tests from independent users, real host execution and inspected media quality.
- **Accessible and private:** prioritize usable interfaces, recoverable local project data, consent and rights-aware media handling.
- **Independent products:** each repository owns one canonical roadmap; shared contracts connect them.

## Roadmaps and getting involved

- [Contracts roadmap](https://github.com/universal-ai-film/universal-ai-film-contracts/blob/main/docs/ROADMAP.md) — initial distribution and coordinated consumer adoption.
- [Director roadmap](https://github.com/universal-ai-film/universal-ai-film-director/blob/main/docs/ROADMAP.md) — V2.8 Contracts adoption and skill quality, proposed V3 portable skills/live-action direction and longer-term research.
- [Studio roadmap](https://github.com/universal-ai-film/universal-ai-film-studio/blob/main/docs/ROADMAP.md) — S0–S6 MVP and proposed post-MVP visual production capabilities.
- [Get started with Director](https://github.com/universal-ai-film/universal-ai-film-director#-get-started) — plan a film with compatible agent skills.

Feedback, reproducible test reports and contributions are welcome through the respective project repositories. Roadmap milestones and target dates are proposals until separately accepted and released.

**Plan thoughtfully. Create responsibly. Keep creative control.**
