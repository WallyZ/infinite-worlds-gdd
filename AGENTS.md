# AGENTS.md

## Mission

Preserve the complete Infinite Worlds design record while steadily converting it into a coherent, implementation-facing GDD.

The repository has two valid layers:

- `docs/game_design_document/` preserves export-derived source material, alternatives, research notes, and historical wording.
- `docs/curated/` owns reconciled design pages intended to inform work in `F:\dev\infinite-worlds`.

Do not treat every source statement as current canon. Do not discard source evidence merely because a curated decision supersedes it.

## Authority Model

Use the following order when resolving conflicts:

1. Owner decisions recorded in a curated page or decision log.
2. Approved pages in `docs/curated/`.
3. Current implementation contracts and validated runtime behavior in `F:\dev\infinite-worlds` for implementation facts.
4. Active milestone and deliverable state in `F:\dev\infinite-worlds-production`.
5. Source material in `docs/game_design_document/` as evidence, options, and provenance.

A runtime implementation does not silently rewrite product intent, and an aspirational source page does not override tested implementation constraints. Record the conflict and identify the owner that must resolve it.

## Operating Model

At the start of every task:

1. Read this file.
2. If present, read `.codex-cache/task-pack.md`.
3. Read `docs/curated/README.md` for the curated authority model.
4. Read `docs/GDD_CURATION_WORKFLOW.md` for page-review work.
5. Use `docs/index/GDD_SOURCE_INDEX.md` to identify the smallest relevant source cluster.
6. Inspect current related contracts in `F:\dev\infinite-worlds` before making implementation-facing claims.
7. State the intended verification command before editing.
8. Keep the batch conceptually bounded, even when several source pages must be reconciled together.

The required verification command is:

```powershell
.\scripts\codex-verify.ps1
```

## Curation Rules

- Improve concepts by cluster, not by blindly rewriting files in filename order.
- Preserve raw source pages unless the task explicitly includes source cleanup or migration.
- Give every curated page one canonical home in the target ten-book structure.
- Include provenance, maturity, authority, dependencies, implementation consumers, conflicts, open questions, and acceptance evidence.
- Separate confirmed decisions from candidates, references, hypotheses, deferred ideas, rejected ideas, and unknowns.
- Replace absolute slogans with bounded rules when exceptions are required for accessibility, safety, testing, networking, or performance.
- Distinguish enduring design intent from current milestone status. Link to volatile status instead of copying it.
- Do not import external setting names, mechanics, text, or assets as Infinite Worlds canon without explicit adaptation and license review.
- Do not use an LLM, marketing claim, research note, or prototype behavior as design authority by itself.
- When a curated decision affects implementation, identify the existing `docs/design/`, `docs/todo/`, validator, harness, or production issue that should consume it.
- Do not create a duplicate implementation TODO lane merely because a source page is thin.

## Source Archive Rules

- Keep source files under `docs/game_design_document/`.
- Preserve sortable filenames and migration history.
- Record absorption, supersession, or rejection in curated provenance rather than deleting evidence.
- Fix broken links or structural defects only through a bounded source-cleanup task that regenerates the relevant indexes and audits.
- Do not mass-normalize tone, headings, or wording across the source archive.

## Public Repository Safety

GitHub currently reports this repository as public, although older repository documents called it private. Treat the repository as public unless the owner explicitly changes the GitHub setting.

Do not add secrets, private attachments, personal data, proprietary source material, or unlicensed content. Documentation must never imply that a repository setting has changed when it has not.

## Verification Contract

Use exactly:

```powershell
.\scripts\codex-verify.ps1
```

The verifier must write logs under `.codex-cache\logs\` and use `.codex-cache\tmp\<run-id>\` for temporary files.

For curated-only changes, generated source indexes normally remain fresh because they are derived from `docs/game_design_document/`. If source pages or parent links change, regenerate every affected index and audit before verification.

## Output Style

Report:

- source cluster reviewed
- decisions made and unresolved conflicts
- files changed
- downstream implementation impact
- verification run and result
- remaining risks or owner decisions
