# Infinite Worlds Curated GDD

## Purpose

This directory is the implementation-facing design library for Infinite Worlds.

It reconciles the preserved source archive into coherent pages that state design intent, player experience, rules, boundaries, dependencies, proof scope, evidence, conflicts, and provenance. A developer should be able to use a mature curated page without reconstructing its meaning from dozens of export-derived notes.

## What This Directory Is Not

- It is not a copy of the raw source archive.
- It is not the implementation backlog.
- It is not a record of current milestone status.
- It is not automatically authoritative merely because a file exists here.
- It is not a place to import external settings, mechanics, or research as canon without adaptation and review.

## Page Authority

Every page must declare both maturity and authority.

Maturity:

- `outline`
- `working-draft`
- `review-ready`
- `approved`
- `implemented`
- `superseded`

Authority:

- `proposed-design`
- `approved-design`
- `implementation-description`
- `reference`

A `review-ready` proposed page is a strong recommendation, not an owner-approved decision. An `implemented` page describes a mapped and evidenced rule, but implementation evidence can still expose a design problem requiring revision.

## Curated Books

| Code | Book | Scope |
| --- | --- | --- |
| `00` | Design Control and Product Vision | Identity, pitch, pillars, audience, scope, authority, review register, decision control |
| `01` | Player Handbook | Core loop, embodied actions, input, onboarding, progression, accessibility, VR comfort |
| `02` | Systems Compendium | Combat, stealth, inventory, equipment, crafting, construction, survival, magic, psionics |
| `03` | World and Simulation Guide | World generation, environmental fields, time, weather, ecology, civilization, economy, persistence |
| `04` | Bestiary, NPC, and Faction Codex | Creatures, NPC behavior, memory, dialogue, relationships, factions, companions |
| `05` | Narrative and Lore Bible | Themes, history, mythology, adventures, emergent story, legacy, religions |
| `06` | Art, Audio, UI, and UX Bible | Visual direction, audio, VFX, interface, readability, feedback, accessibility presentation |
| `07` | Technical, Tooling, and QA Bible | Design constraints for architecture, data, networking, tools, diagnostics, QA, and performance |
| `08` | Production, Community, and Publishing Plan | Product roadmap framing, publishing, funding, community, localization, production risk |
| `09` | Appendices and Reference | Glossary, formulas, diagrams, tables, source canons, and reusable reference material |

A book folder is created when its first substantive page exists.

## Reading Order

For general orientation:

1. `00_design_control/game_identity_and_product_vision.md`
2. the relevant player-facing page in `01_player_handbook/`
3. the owning system or simulation page
4. the relevant NPC, narrative, or presentation page
5. the implementation contract in `F:\dev\infinite-worlds`
6. the production issue or active milestone only when current status is needed

## Current Curated Material

Design control:

- `00_design_control/game_identity_and_product_vision.md`
- `00_design_control/page_review_register.md`

World and simulation:

- `03_world_simulation_guide/physical_laws_gravity_and_water_systems.md`
- `03_world_simulation_guide/vegetation_assets_and_ecology.md`

Appendices and reference:

- `09_appendices_reference/source_canon_world_generation_and_fantasy_ecology.md`

Earlier bridge pages remain useful but should be migrated to the full page-control template when their clusters are next reviewed. Their absence of new metadata does not make them invalid; it identifies the next improvement needed.

## Curation Contract

- One canonical home per rule.
- Cross-links instead of copied rules.
- Provenance for every promoted idea.
- Explicit source disposition.
- Proposed and approved decisions kept distinct.
- Current implementation inspected before implementation-facing claims.
- Smallest proof and acceptance evidence required.
- Volatile milestone status linked, not duplicated.
- Repository treated as public unless GitHub visibility is explicitly changed.

Use `../GDD_CURATION_WORKFLOW.md` and `../GDD_PAGE_TEMPLATE.md` for every new batch.
