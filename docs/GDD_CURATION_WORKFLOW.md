# GDD Curation Workflow

## Goal

Turn the preserved Infinite Worlds source archive into a coherent, testable, implementation-facing GDD without losing provenance or confusing aspiration with current capability.

This is a page-by-page program, but pages should be improved by concept cluster. A parent, its children, overlapping pages in other sections, and current implementation contracts often must be reviewed together.

## Core Principle

A source page answers, "What has been proposed or recorded?"

A curated page answers, "What is the current design rule, why does it exist, what owns it, how can it be tested, and what remains unresolved?"

## Required Inputs

Before curating a cluster, gather:

- the relevant source pages from `docs/game_design_document/`
- the generated source, content, and document-fit audits
- related curated pages
- current design contracts, TODO lanes, validators, harnesses, and evidence in `F:\dev\infinite-worlds`
- current milestone context from `F:\dev\infinite-worlds-production` when scope or priority matters
- explicit owner decisions already recorded elsewhere

Do not rely on an old implementation snapshot when the current game repository can resolve the question.

## Statement Classification

Classify material before rewriting it:

| Label | Meaning |
| --- | --- |
| `confirmed-design` | Explicit owner-approved product or system decision |
| `proposed-design` | Coherent recommendation awaiting owner approval |
| `implemented-fact` | Supported by current code, contract, validator, or revision-linked evidence |
| `reference` | Research, comparison, inspiration, or external precedent |
| `hypothesis` | Plausible design direction that requires prototyping or evidence |
| `deferred` | Valid idea outside the current scope |
| `superseded` | Replaced by a newer decision or constraint |
| `rejected` | Intentionally excluded, with a recorded reason |
| `unknown` | Evidence or owner decision is insufficient |

Never convert a marketing phrase, external example, or prototype shortcut into `confirmed-design` without support.

## Review Sequence

### 1. Define The Cluster

Write a one-sentence review objective and list the source pages that jointly own the topic.

Prefer a cluster that can produce one durable curated page or one tightly related page set. Avoid batches that cross unrelated books merely to increase the file count.

### 2. Inspect Current Implementation Context

Identify:

- existing game-repo design contracts
- current subsystem authority and interfaces
- active harnesses and validation markers
- known performance, networking, accessibility, and tooling constraints
- active production milestone relevance

Implementation is evidence and constraint, not automatic product authority. Record mismatches rather than silently making the GDD conform to an accidental prototype.

### 3. Audit The Source Material

For every source page, identify:

- unique design value
- duplicated material
- contradictions
- absolute claims that need boundaries
- stale engine or architecture assumptions
- external intellectual-property references
- unsupported factual claims or weak citations
- prompt residue, conversational text, or marketing copy
- broken links, duplicate child links, and structural defects
- whether the page is a rule, example, research note, index, or stub

### 4. Choose The Canonical Home

Use `docs/GDD_TARGET_STRUCTURE.md` and the ownership rules in `docs/GDD_ORGANIZATION.md`.

A rule belongs where it is defined, not everywhere it is consumed. Other pages should link to the canonical owner and explain only their local interaction.

### 5. Reconcile Decisions

For each material conflict:

1. state both positions accurately
2. identify available evidence and current implementation constraints
3. recommend a resolution
4. label the resolution proposed or approved
5. retain alternatives that remain viable
6. name the owner decision or prototype evidence needed to close the issue

Do not hide uncertainty to make the page read smoothly.

### 6. Write The Curated Page

Use `docs/GDD_PAGE_TEMPLATE.md`.

At minimum, a curated page must contain:

- page control and maturity
- executive summary
- design intent and player experience
- canonical or proposed rules
- non-goals and boundaries
- dependencies and authority
- smallest proof or MVP
- acceptance evidence
- failure cases and scale considerations
- conflicts, decisions, and unknowns
- provenance and source disposition
- downstream implementation impact

### 7. Run A Coherence Review

Check the page against:

- product vision and pillars
- adjacent curated books
- player agency and readability
- VR comfort and flat-screen support
- accessibility exceptions
- deterministic and authoritative system ownership
- networking and persistence implications
- performance and level-of-detail strategy
- safety, privacy, licensing, and external-IP boundaries
- current first-playable scope

A page is not coherent merely because its sections are internally consistent.

### 8. Build The Implementation Bridge

When a decision affects the game repository, identify:

- the owning `docs/design/` contract
- the existing TODO lane
- the smallest prototype or harness
- the expected validation or telemetry evidence
- any data schema or content pipeline impact
- whether the game repo currently conflicts with the curated rule

Do not copy volatile TODO status into the GDD. Link the owner instead.

### 9. Update The Review Register

Update `docs/curated/00_design_control/page_review_register.md` with:

- source cluster
- curated output
- maturity
- source disposition
- unresolved owner decisions
- downstream implementation impact
- recommended next cluster

A source page is not considered reviewed until its disposition is recorded.

### 10. Verify

Run:

```powershell
.\scripts\codex-verify.ps1
```

If source pages or parent links changed, regenerate all affected indexes and audits before verification. Curated-only changes should not change generated source snapshots.

## Definition Of Done For A Curated Page

A page is `review-ready` only when:

- its canonical ownership is clear
- every material rule is labeled proposed, approved, or implemented
- source pages and dispositions are listed
- contradictions are resolved or explicitly open
- player-facing behavior is understandable
- system boundaries and dependencies are explicit
- scale, performance, multiplayer, accessibility, and failure behavior are considered where relevant
- the smallest proof and acceptance evidence are defined
- implementation consumers are identified without duplicating their backlog
- external references are separated from Infinite Worlds canon
- the page can guide a developer without requiring the original source cluster to interpret it

## Prioritization

Score clusters by:

- implementation relevance now
- contradiction risk
- number of dependent systems
- player-experience importance
- source thinness or duplication
- cost of implementing the wrong interpretation

The recommended sequence is:

1. design control and product identity
2. core loop, player experience, input, comfort, accessibility, and onboarding
3. first-playable environment, interaction, NPC response, knowledge, and consequence
4. shared authority and data contracts
5. world simulation and persistence
6. NPC, faction, memory, and dialogue systems
7. combat, survival, crafting, construction, magic, and psionics
8. narrative, lore, art, audio, UI, and UX integration
9. production, publishing, and appendices

This sequence follows dependency and implementation risk, not the raw section numbering.

## Batch Size

A normal batch should produce one strong curated page or one parent plus a few tightly coupled children. Broad source clusters are acceptable when they resolve one concept, but unrelated cleanup should be deferred.

Quality is measured by reduced ambiguity and useful implementation guidance, not by the number of source files rewritten.
