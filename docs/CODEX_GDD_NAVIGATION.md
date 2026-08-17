# Codex GDD Navigation

This repository contains both the preserved Infinite Worlds design source and the curated GDD used to inform implementation.

## Fast Path For Curated Design Work

1. Read `README.md` and `AGENTS.md`.
2. Read `docs/curated/README.md` for authority and maturity rules.
3. Read `docs/GDD_CURATION_WORKFLOW.md` before improving a page cluster.
4. Read `docs/GDD_PAGE_TEMPLATE.md` before creating a curated page.
5. Start with `docs/curated/00_design_control/game_identity_and_product_vision.md` for the proposed product baseline.
6. Use `docs/index/GDD_SOURCE_INDEX.md` to locate the smallest relevant source cluster.
7. Use `docs/index/GDD_CONTENT_AUDIT.md` and `docs/index/GDD_DOCUMENT_FIT_AUDIT.md` to identify stubs, overlap, broken structure, and manual-review candidates.
8. Inspect current related contracts and runtime evidence in `F:\dev\infinite-worlds`.
9. Update the review register after every completed curation batch.

## Fast Path For Source Research

1. Use `docs/index/GDD_SOURCE_INDEX.md` for broad keyword discovery.
2. Use `docs/index/GDD_CONTENT_AUDIT.md` for duplicates, stubs, overlap, and target-area mapping.
3. Use `docs/index/GDD_DOCUMENT_FIT_AUDIT.md` for title/content and parent-link signals.
4. Open source pages in `docs/game_design_document/` only after narrowing the topic.
5. Use `docs/GDD_STANDARDS.md` before renaming, renumbering, merging, splitting, or cleaning source pages.

## Authority Resolution

| Question | Primary Source |
| --- | --- |
| What is the intended game? | Approved pages in `docs/curated/` |
| Where did an idea come from? | `docs/game_design_document/` and generated provenance indexes |
| How should a runtime system behave? | Curated design rule plus the owning contract in `F:\dev\infinite-worlds\docs\design\` |
| What currently works? | Code, validators, packaged evidence, and current game-repo memory |
| What is being built now? | `F:\dev\infinite-worlds-production` and current game-repo context |
| What remains unresolved? | Curated-page conflict and open-decision sections |

Do not silently resolve a conflict by choosing whichever file was opened first.

## Curated Library

| Code | Book | Folder | Purpose |
| --- | --- | --- | --- |
| `00` | Design Control and Product Vision | `docs/curated/00_design_control/` | Identity, pillars, audience, scope, authority, decision control. |
| `01` | Player Handbook | `docs/curated/01_player_handbook/` | Core loop, embodied actions, onboarding, progression, comfort, accessibility. |
| `02` | Systems Compendium | `docs/curated/02_systems_compendium/` | Combat, stealth, inventory, crafting, building, survival, magic, psionics. |
| `03` | World and Simulation Guide | `docs/curated/03_world_simulation_guide/` | World generation, fields, weather, ecology, civilization, economy, persistence. |
| `04` | Bestiary, NPC, and Faction Codex | `docs/curated/04_bestiary_npc_faction_codex/` | Creatures, NPC state, memory, relationships, factions, dialogue, companions. |
| `05` | Narrative and Lore Bible | `docs/curated/05_narrative_lore_bible/` | Themes, history, mythology, quests, emergent story, player legacy. |
| `06` | Art, Audio, UI, and UX Bible | `docs/curated/06_art_audio_ui_ux_bible/` | Visual language, audio, VFX, diegetic interface, readability, presentation. |
| `07` | Technical, Tooling, and QA Bible | `docs/curated/07_technical_tooling_qa_bible/` | Design constraints that affect architecture, data, networking, diagnostics, performance, and QA. |
| `08` | Production, Community, and Publishing Plan | `docs/curated/08_production_community_publishing/` | Roadmap framing, publishing, community, funding, localization, production risks. |
| `09` | Appendices and Reference | `docs/curated/09_appendices_reference/` | Glossary, formulas, tables, source canons, diagrams, and reference material. |

Folders may be created as their first real curated page is approved. Do not create empty directory scaffolding solely for appearance.

## Current First Batch

- `docs/curated/00_design_control/game_identity_and_product_vision.md`
- `docs/curated/00_design_control/page_review_register.md`
- existing world-simulation bridge pages under `docs/curated/03_world_simulation_guide/`
- existing source canon under `docs/curated/09_appendices_reference/`

## Working Rules

- Preserve source evidence; promote reconciled decisions into curated pages.
- Use one canonical home per rule and cross-link related books.
- Keep implementation TODOs and volatile milestone status out of the GDD repository.
- Map implementation-relevant decisions into existing game-repo contracts and TODO lanes.
- Regenerate source indexes and audits only when their source inputs change.
- Run `.\scripts\codex-verify.ps1` before committing.
