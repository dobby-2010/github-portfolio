# AGENTS.md — Argos Inc portfolio

Instructions for every AI working in this repo (Claude Code, Grok Build). Owner: Flynn, final authority.
Keep this file short. Add a line only when an AI repeats a mistake.

## What this is
The public Argos Inc umbrella: product index (`README.md`, `ARGOS_PRODUCT_REGISTRY.md`), the shared design
system (`argos-design-system/`, the canonical copy every other repo links to) and research notes.

## How work ships
- **Green, no PR:** docs, design-system text, product entries. Merge to `main` and push.
- **Amber, one PR, Flynn approves:** changes to the design principles themselves (v0.7 and later), or anything
  that changes the logo or the public face of Argos Inc.
- **Red, never:** this repo is public. No financial records, private rugby or health data, credentials, employer or
  programme details. Don't present mockups as real data or working features. No force-push, spending or messages.

## Identity
The Argos Inc identity is the approved oval engraved emblem and plain serif "ARGOS INC" wordmark (no period,
no underline). Never substitute or redraw it. Each product keeps its own name and look; Argos shares
craftsmanship, not a skin.

## Design
UI work follows `argos-design-system/ARGOS_DESIGN_PRINCIPLES.md` and passes `UI_QUALITY_CHECKLIST.md`.
For gestures, sheets and animation, read `.agents/skills/apple-design/SKILL.md` first.

## Research
For trend or competitor research, or a last30days request, use `.agents/skills/argos-last30days/SKILL.md`.
Cite dated sources and state coverage and confidence.

## Plans from Grok
- Plans arrive as GitHub issues labelled `plan`. Start one only after Flynn adds the `claude` label.
- This file overrides the issue: skip any Red or out-of-repo step and say so.
- When done, comment on the issue (what changed, commit or PR, tests, anything skipped) and close it if complete.
- Before handing an Amber PR to Flynn, run `/code-review` and `/grok-review`.
