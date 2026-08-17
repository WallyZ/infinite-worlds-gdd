# GDD Organization

## Purpose

This repository preserves the complete Infinite Worlds design record and maintains a curated design library that can inform implementation without turning historical notes into accidental canon.

The Unreal implementation repository remains `F:\dev\infinite-worlds`. Active milestone and deliverable state belongs in `F:\dev\infinite-worlds-production`.

## Authority Layers

| Surface | Role | Authority |
| --- | --- | --- |
| `docs/game_design_document/` | Preserved export-derived source archive | Provenance, alternatives, research, historical wording, and unreviewed ideas |
| `docs/curated/` | Reconciled implementation-facing GDD | Product intent and design rules at the maturity declared by each page |
| `F:\dev\infinite-worlds\docs\design\` | Runtime-facing contracts | Architecture, data ownership, interfaces, constraints, and validation direction |
| `F:\dev\infinite-worlds\docs\todo\` | Implementation backlog | Actionable implementation work |
| `F:\dev\infinite-worlds-production` | Production control | Active milestones, deliverables, dependencies, evidence, and owner decisions |
| Runtime code and evidence | Executed truth | What the current revision actually does |

No single layer answers every question. Curated pages define what should be true; implementation contracts define how a system is bounded; runtime evidence defines what is currently proven.

## Repository Layout

```text
README.md
AGENTS.md
docs/
  CODEX_GDD_NAVIGATION.md
  GDD_CURATION_WORKFLOW.md
  GDD_ORGANIZATION.md
  GDD_PAGE_TEMPLATE.md
  GDD_RETENTION_REVIEW.md
  GDD_STANDARDS.md
  GDD_STRUCTURE_REVIEW.md
  GDD_TARGET_STRUCTURE.md
  curated/
    README.md
    00_design_control/
    01_player_handbook/
    02_systems_compendium/
    03_world_simulation_guide/
    04_bestiary_npc_faction_codex/
    05_narrative_lore_bible/
    06_art_audio_ui_ux_bible/
    07_technical_tooling_qa_bible/
    08_production_community_publishing/
    09_appendices_reference/
  game_design_document/
    NN_NN_NN_NN_NN_NN_NN__kebab-case-title.md
  index/
    generated source, audit, fit, and migration files
scripts/
  index, audit, formatting, and verification tools
```

Only create a curated book folder when it has a substantive page. Empty scaffolding is not progress.

## Canonical Ownership

- Design control owns the pitch, product identity, pillars, audience, scope tiers, and decision process.
- Player Handbook owns player-facing behavior, controls, onboarding, progression experience, accessibility, and comfort.
- Systems Compendium owns reusable gameplay mechanics and tunable rules.
- World and Simulation Guide owns autonomous world state and environmental or societal simulation.
- Bestiary, NPC, and Faction Codex owns entity definitions, behavior, memory, relationships, and faction state.
- Narrative and Lore Bible owns meaning, history, mythology, story structures, adventures, and legacy interpretation.
- Art, Audio, UI, and UX Bible owns presentation, readability, sensory feedback, and style.
- Technical, Tooling, and QA Bible owns design constraints that must be enforced through architecture, data, tools, diagnostics, performance, or tests.
- Production, Community, and Publishing owns delivery and market-facing planning, but not current milestone truth.
- Appendices owns reusable reference material, not unresolved design decisions.

A topic can have several consumers but only one canonical rule owner.

## Page Lifecycle

Curated pages use these maturity labels:

1. `outline`: structure exists, but evidence or decisions are incomplete.
2. `working-draft`: substantive synthesis exists and conflicts are visible.
3. `review-ready`: coherent enough for owner review and downstream impact assessment.
4. `approved`: owner-approved design baseline.
5. `implemented`: approved rule has an implementation mapping and evidence, but the page may still evolve.
6. `superseded`: a newer page or decision owns the topic; provenance remains.

Maturity is not the same as authority. A page must explicitly state whether it is proposed, approved, or descriptive of current implementation.

## Source Disposition

Every source page consumed by curation should receive one disposition in the curated provenance record:

- `absorbed`: its useful design content is represented in the curated page.
- `partial`: some content was retained and some remains unresolved.
- `reference`: useful research or inspiration, not canon.
- `deferred`: not needed for the current scope, but still viable.
- `superseded`: replaced by a newer decision or implementation constraint.
- `rejected`: intentionally excluded, with a reason.
- `index-only`: navigation or grouping page with no independent rule.

Do not delete source evidence merely because its disposition is not `absorbed`.

## Organization Policy

- Improve design in concept clusters rather than filename order.
- Keep one canonical home for every rule.
- Use cross-links instead of copying the same rule into several books.
- Link volatile implementation and production status rather than duplicating it.
- Record conflicts, assumptions, unknowns, and owner decisions explicitly.
- Treat the repository as public unless its GitHub visibility is explicitly changed.
- Verify every batch with `.\scripts\codex-verify.ps1`.
