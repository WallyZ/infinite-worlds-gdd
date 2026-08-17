# Infinite Worlds GDD

This repository preserves the full Infinite Worlds game-design source and develops a curated design library that can reliably inform the Unreal project in `F:\dev\infinite-worlds`.

## Working Model

The repository has two design layers:

1. `docs/game_design_document/` is the source archive. It preserves export-derived ideas, alternatives, research notes, stubs, and historical wording.
2. `docs/curated/` is the implementation-facing GDD. It reconciles the source archive into coherent pages with explicit rules, scope, dependencies, maturity, and links to the game repository.

The source archive is evidence, not automatically current canon. Curated pages may clarify, combine, defer, or reject source ideas without deleting the source record.

The Unreal repository owns implementation contracts, code, harnesses, validation, and runtime truth. The production repository owns active milestones, deliverables, and scheduling. A GDD page must not duplicate changing implementation status when it can link to the current source of truth instead.

## Start Here

For design work:

1. Read `docs/curated/README.md`.
2. Read `docs/GDD_CURATION_WORKFLOW.md`.
3. Use `docs/curated/00_design_control/game_identity_and_product_vision.md` as the current product-vision baseline.
4. Use `docs/index/GDD_SOURCE_INDEX.md` to find relevant source pages.
5. Use `docs/index/GDD_CONTENT_AUDIT.md` and `docs/index/GDD_DOCUMENT_FIT_AUDIT.md` to identify stubs, overlap, and merge candidates.
6. Promote a bounded source cluster into the appropriate curated book.
7. Map implementation-relevant decisions into `F:\dev\infinite-worlds\docs\design\` and the existing TODO lane.

For source verification or provenance work, start with `docs/CODEX_GDD_NAVIGATION.md`.

## Layout

- `docs/game_design_document/`: preserved, sortable source pages.
- `docs/curated/`: coherent implementation-facing GDD library.
- `docs/curated/README.md`: authority model, book index, and reading order.
- `docs/GDD_CURATION_WORKFLOW.md`: repeatable page-improvement process.
- `docs/GDD_PAGE_TEMPLATE.md`: required structure for new curated pages.
- `docs/GDD_STANDARDS.md`: naming, numbering, content, and review standards.
- `docs/GDD_TARGET_STRUCTURE.md`: target ten-book library.
- `docs/CODEX_GDD_NAVIGATION.md`: low-context navigation for source and curated work.
- `docs/index/GDD_SOURCE_INDEX.md`: generated source index and full-text snapshot.
- `docs/index/GDD_CONTENT_AUDIT.md`: generated duplication, stub, and target-area audit.
- `docs/index/GDD_DOCUMENT_FIT_AUDIT.md`: generated title/content and parent-link audit.
- `scripts/`: index, audit, formatting, and verification tools.

## Authority Boundaries

- Product intent and design rules: `docs/curated/`.
- Historical or unreviewed source material: `docs/game_design_document/`.
- Unreal architecture and implementation contracts: `F:\dev\infinite-worlds\docs\design\`.
- Implementation backlog: `F:\dev\infinite-worlds\docs\todo\`.
- Active milestone and deliverable state: `F:\dev\infinite-worlds-production`.
- Runtime behavior and evidence: the Unreal project, validators, packaged builds, and revision-linked artifacts.

When two layers conflict, do not silently choose one. Record the conflict in the curated page, identify the authoritative owner, and either resolve it or leave an explicit owner decision.

## Repository Visibility

Repository visibility is an owner-controlled GitHub setting, not a documentation guarantee. This repository is currently public even though older project documents described it as private. Do not add secrets, unlicensed material, private attachments, or content that depends on privacy. Change repository visibility only through an explicit owner decision.

## Verification

Use:

```powershell
.\scripts\codex-verify.ps1
```

The verifier checks required paths, Markdown formatting, source filename rules, parent links, and freshness of generated source indexes and audits. Curated-only changes normally do not require regenerating source indexes because those artifacts are built from `docs/game_design_document/`.
