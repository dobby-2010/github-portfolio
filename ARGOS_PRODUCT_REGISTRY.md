# Argos Inc — Product Registry
Last reviewed: 1 December 2026

**Argos Inc is the umbrella portfolio. Each product keeps its own independent name, visual identity, colours, tone, workflows, and codebase.** Shared standards concern professional UI craftsmanship and interaction quality.

| Product | Source repository | Current status | Shared design standard |
|---|---|---|---|
| **Argos Core** | Planned dedicated repository | Orchestrator and command centre scaffolding | Argos v0.7, Apple Design skill |
| Flynnance | [Private repository](https://github.com/dobby-2010/flynnance) | Existing app; Codex guidance committed | Argos v0.7, Apple Design skill |
| Rugby Performance Analytics | [Private repository](https://github.com/dobby-2010/rugby-performance-analytics) | Existing app; Codex guidance committed | Argos v0.7, Apple Design skill |
| Rugby Recruitment Intelligence | Local Docker system (not yet in dedicated public repo) | Existing research and reporting system | Argos v0.7 |
| Engineering / Argos portfolio | [Public repository](https://github.com/dobby-2010/github-portfolio) | Design-system documents and portfolio planning; live portfolio site not verified | Argos v0.7, Apple Design skill |
| Personal Inflation Tracker | Not located among connected repositories | Project idea; no source verified | Apply when implementation begins |
| Insider Cluster-Buy Radar | Not located among connected repositories | Project idea; no source verified | Apply when implementation begins |
| **Coffee App** | **Not located among connected repositories** | **Requested Argos member; awaiting source/spec** | **Apple Design + Argos craft required on onboarding** |
| **Scrolling Distance App / Doomscroll** | [Concept & mockup](projects/doomscroll/CONCEPT.md) (app source not located) | **Argos portfolio member; documented iPhone product idea and proposed visual mockup; not built** | **Argos v0.7 + Apple Design; [concept design review](projects/doomscroll/DESIGN_REVIEW.md)** |

## Argos Core
Argos Core is the personal AI operating system orchestrator. It coordinates specialist systems (Performance, Recruitment, Flynnance, and future agents) through scoped adapters. It does not absorb or rebuild existing working systems.

Key principles:
- Least-privilege Docker services
- Markdown vault for personal knowledge
- GitHub for source control, standards, and architecture decisions
- Specialist systems remain independently functional

## Onboard the two new projects
1. Identify the existing source/code, website or repository. Do **not** create duplicate apps by guessing.
2. Confirm app name, functionality, platform, data protection requirements and intended audience.
3. Add `AGENTS.md`, an appropriate copy/link of `ARGOS_DESIGN_PRINCIPLES.md`, and pinned `.agents/skills/apple-design/SKILL.md` with MIT licence and source attribution.
4. Preserve each app's colours and identity. Plan changes as reviewable code changes.
5. Build a proof-based portfolio entry only after functionality and source are verified.

## Apple Design integration
See [Apple Design Interaction Principle](argos-design-system/APPLE_DESIGN_ADOPTION.md), plus [Argos master design rules](argos-design-system/ARGOS_DESIGN_PRINCIPLES.md).

**Implementation status is explicit:** a listing here does not mean an app has been built, transferred, deployed, or redesigned.

## Design policy update
**Argos v0.7:** Apple-inspired interaction principles are now standing requirements for UI reviews, not a uniform visual treatment. Read [the adoption guide](argos-design-system/APPLE_DESIGN_ADOPTION.md) and the locally pinned third-party skill where relevant. The Coffee App and Scrolling Distance App each have a [portfolio entry](projects/coffee-app.md) and [portfolio entry](projects/scrolling-distance-app.md), respectively. Their actual code is not yet connected.

## Portfolio clarification — 24 November 2026
The Coffee App, Scrolling Distance App, Personal Inflation Tracker and Insider Radar are planning/idea-stage projects in ChatGPT/Codex, not verified deployed applications. The approved Argos master logo is the original classical oval engraving with simple ARGOS INC wordmark, no period or underline. Colour variants are permitted; preserve the original artwork and proportions. Never substitute a geometric A. Product identities remain independent. Apple Design is a standing interaction-quality principle. The full-resolution logo asset is pending binary upload.

## Doomscroll concept update — 24 November 2026
The previously registered Scrolling Distance App now has a working product name (**Doomscroll**) and a [structured concept, change log and feasibility gates](projects/doomscroll/CONCEPT.md), [iPhone mockup](projects/doomscroll/mockup.html), [research citations](projects/doomscroll/RESEARCH.md) and [82-rule / Apple Design review](projects/doomscroll/DESIGN_REVIEW.md). Its core goal is automatic cross-app, no-screen-recording scrolling activity estimates on iPhone. **Planning only**; the user's final design approval, technical viability and an app source repository are still pending. Parent engraved logo remains unmodified.

## Argos Core scaffolding — 1 December 2026
Argos Core scaffolding is in progress on the local mini PC (`Documents/Projects/argos`). It will coordinate existing specialist systems via adapters. Dedicated GitHub repository for Argos Core is the next document-control step.
