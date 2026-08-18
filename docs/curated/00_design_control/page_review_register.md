# GDD Page Review Register

## Page Control

| Field | Value |
| --- | --- |
| Curated book | `00 Design Control and Product Vision` |
| Canonical owner | This page for curation progress and source disposition tracking |
| Maturity | `working-draft` |
| Authority | `implementation-description` of the curation program |
| Scope | All source-page review waves and curated outputs |
| Last reviewed | `2026-08-17` |
| Implementation consumers | GDD work planning; no direct runtime consumer |

## Purpose

Track the conversion of every source page into an explicit disposition and a coherent curated home.

The generated audits remain the per-file inventory. This register tracks human curation by concept cluster so progress is measured by resolved meaning, not by superficial edits.

A source page is not considered reviewed until it is listed in a curated provenance table or another disposition record.

## Baseline Inventory

The current generated audits report:

- 648 Markdown source pages
- 200 title-only stubs
- 284 thin-content review candidates
- 54 title/content manual-review candidates
- 4 duplicate-title groups
- no duplicate section numbers
- no orphaned sections
- complete direct parent-to-child link coverage

These are audit signals, not automatic verdicts. A short page can be a valid index, while a long page can still be incoherent or misplaced.

## Status Vocabulary

| Status | Meaning |
| --- | --- |
| `not-started` | No curated review has been completed |
| `scoped` | Source cluster and intended curated home identified |
| `in-review` | Source and implementation context are being reconciled |
| `review-ready` | Curated output is ready for owner review |
| `approved` | Major design decisions accepted by the owner |
| `mapped` | Approved design has downstream implementation ownership |
| `superseded` | A newer curated page or decision owns the cluster |

## Book-Level Register

| Book | Current State | Highest-Priority Next Output | Status |
| --- | --- | --- | --- |
| `00 Design Control` | Foundational source cluster synthesized; authority and workflow established | Owner review of product vision, then feature-decision test and first-public-proof brief | `review-ready` |
| `01 Player Handbook` | Raw source and game-repo player contract exist; no full curated book page yet | Core gameplay loop and first-playable player experience | `scoped` |
| `02 Systems Compendium` | Extensive raw material; many magic, combat, crafting, and survival stubs | Shared gameplay authority overview, followed by active first-playable systems | `not-started` |
| `03 World and Simulation` | Two curated world-system bridges and one related appendix source canon exist, but metadata and cross-links are inconsistent | Environmental fields, time/weather, world-state authority, and bridge-page migration | `in-review` |
| `04 Bestiary, NPC, and Faction` | Strong implementation contracts exist; raw source remains fragmented | Named NPC personhood, perception, memory, routine, and dialogue authority | `scoped` |
| `05 Narrative and Lore` | The game-repo intake review references a promoted world-history package that is not present in the reviewed GitHub GDD tree; this must be reconciled before relying on it | Reconcile the missing package, then define emergent adventure, truth/rumor, history, and legacy ownership | `scoped` |
| `06 Art, Audio, UI, and UX` | Game repo has many production contracts; GDD source is fragmented across art, UI, immersion, and accessibility | Grounded-fantasy visual language and diegetic feedback rules | `not-started` |
| `07 Technical, Tooling, and QA` | Game repo is substantially more current than the GDD technical section | Design-to-implementation authority, evidence, performance, and observability rules | `scoped` |
| `08 Production, Community, and Publishing` | Source contains roadmap and marketing material, but current production truth is elsewhere | Product-phase and publishing principles without duplicating active milestones | `not-started` |
| `09 Appendices and Reference` | World-generation source canon exists; many appendix stubs remain | Glossary, reference-table ownership, and external-source quality rules | `in-review` |

## Completed Review Cluster 00-A

### Objective

Reconcile the root, overview, summary, pitch, genre, USP, vision, emotional-goal, transformation-goal, and differentiation pages into one bounded product identity.

### Curated Output

- `game_identity_and_product_vision.md`

### Source Disposition

| Source Section | Disposition | Notes |
| --- | --- | --- |
| `0` root GDD index | `index-only` | Navigation only; bare trailing heading should be cleaned in a future source-maintenance batch. |
| `1` Game Overview | `absorbed` | Purpose and compass role retained. |
| `1.1` Game Summary | `absorbed` | Core identity retained; broken legacy USP link remains a source defect. |
| `1.1.1` Elevator/Marketing Pitch | `partial` | Best concise language retained; multiple blurbs remain marketing derivatives. |
| `1.1.2` Genre and Gameplay Loop | `partial` | High-level loops retained; detailed loop moved to a future Player Handbook page. |
| `1.1.3` Unique Selling Points | `partial` | Distinctive directions retained; absolutes and scale claims bounded. |
| `1.2` Vision and Core Pillars | `absorbed` | Existing improved pillar direction forms the main foundation. |
| `1.2.1` High-Level Vision | `absorbed` | Key concepts retained and reconciled. |
| `1.2.2` Emotional and Experiential Goals | `partial` | Emotional targets retained; detailed beat design deferred. |
| `1.2.3` Player Transformation Goals | `partial` | Transferable learning goals retained; detailed progression design deferred. |
| `1.2.4` Making Games That Stand Out | `reference` | Useful product lessons separated from canon; citation quality and prompt residue require later source cleanup. |

### Material Source Defects Recorded

- root page ends with an empty `##` heading
- Game Summary includes a broken legacy Notion-style USP link and a duplicate corrected child link
- source pages repeat the pitch, pillars, legacy, knowledge, world scale, and NPC-memory claims
- emoji-heavy and marketing-heavy formatting obscures rule ownership
- claims such as "no quests," "no HUD," "no resets," "fully simulated," and "no feature disparity" need accessibility, testing, networking, and scope boundaries
- the differentiation page mixes design advice, weak or dated external citations, live-operations suggestions, and conversational prompt residue

The defects are recorded rather than silently edited because this batch creates curated canon without rewriting the preserved source archive.

### Open Owner Decisions

- approve or revise the one-sentence vision
- approve world-led adventures without conventional omniscient quest markers as the default
- approve flat-screen outcome parity rather than identical physical input parity
- approve diegetic/minimal UI with accessibility and safety exceptions
- approve Earth-scale language as a long-horizon direction rather than an early product commitment
- approve knowledge-and-practice-led progression while allowing internal quantitative state

## Recommended Next Cluster 01-A

### Core Gameplay Loop And First-Playable Experience

Review together:

- the section `2` core-gameplay parent and relevant movement, interaction, survival, inventory, knowledge, and consequence children
- UI, onboarding, mentor, accessibility, comfort, and VR-to-flat control source pages
- current `PLAYER_EXPERIENCE_CONTRACT.md`
- current first-playable design, production milestone, and runtime-shell constraints

Expected curated outputs:

1. `01_player_handbook/core_gameplay_loop_and_player_agency.md`
2. `01_player_handbook/vr_flat_input_comfort_and_accessibility.md`
3. `01_player_handbook/onboarding_mentors_and_diegetic_guidance.md`

The first page should be completed before splitting the latter two unless the source review proves they need independent ownership immediately.

## Review Rules

- Do not count a formatting pass as a design review.
- Do not mark a source page `absorbed` when unresolved material has no recorded destination.
- Do not expand every stub merely because it exists; absorb empty labels into stronger parents when appropriate.
- Do not implement a proposed curated rule until its authority and downstream owner are clear.
- Update this register after every batch.

## Change Log

| Date | Change | Evidence |
| --- | --- | --- |
| `2026-08-17` | Established baseline, book register, first completed cluster, source defects, and next cluster | Generated audits, foundational source pages, and current game-repo contracts |
