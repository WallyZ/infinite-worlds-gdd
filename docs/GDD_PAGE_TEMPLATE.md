# Curated GDD Page Template

Use this template for implementation-facing pages under `docs/curated/`. When copying it, replace this H1 with the real page title, remove instructional text, and retain every section that materially applies.

## Page Control

| Field | Value |
| --- | --- |
| Curated book | `<00-09 and book name>` |
| Canonical owner | `<this page or linked owner>` |
| Maturity | `outline`, `working-draft`, `review-ready`, `approved`, `implemented`, or `superseded` |
| Authority | `proposed-design`, `approved-design`, `implementation-description`, or `reference` |
| Scope | `<enduring rule, prototype scope, content family, or reference>` |
| Last reviewed | `YYYY-MM-DD` |
| Implementation consumers | `<game-repo contracts, TODO lanes, harnesses, or none>` |

## Executive Summary

State the design in a few paragraphs that can be understood without reading the source archive.

Include what is being decided, why it matters, and the most important boundaries.

## Design Intent

Explain the player or product problem this page solves.

Separate enduring intent from one implementation approach.

## Player Experience

Describe what the player perceives, understands, chooses, does, and learns.

Include:

- normal experience
- feedback and readability
- failure or uncertainty
- VR and flat-screen expression where relevant
- accessibility and comfort exceptions

## Canonical Rules

List explicit rules. Label any rule that is still proposed.

Rules should be specific enough to reject an incompatible implementation, but should not prescribe low-level Unreal details unless those details are themselves a design constraint.

## Non-Goals And Anti-Patterns

State what the system or page does not promise.

Identify shortcuts or interpretations that would violate the design.

## System Boundaries And Authority

| Fact Or Decision | Owner | Consumers | Mutation Rule |
| --- | --- | --- | --- |
| `<example>` | `<owning system>` | `<dependent systems>` | `<request, event, read-only query, or direct ownership>` |

Use this section to prevent multiple systems from independently owning the same state.

## State And Data Model

Describe durable concepts, identities, state, inputs, outputs, and provenance required by the design.

Do not invent a complete schema when the page only needs conceptual fields. Link the implementation contract for exact types.

## Interactions And Dependencies

Explain how this design interacts with adjacent systems and curated books.

Prefer links to canonical owners over duplicated rules.

## Modes, Networking, And Persistence

Address only what applies:

- standalone and pause behavior
- persistent or multiplayer authority
- replication visibility
- save/load and migration
- offline progression
- cross-character or cross-generation persistence

Mark unknown launch-scope decisions explicitly.

## Accessibility, Safety, And Privacy

Record necessary exceptions to diegetic purity or physical interaction.

Address input alternatives, readable feedback, motion comfort, voice or biometric privacy, content safety, and assistive settings where relevant.

## Smallest Proof

Define the smallest harness, interaction, scenario, or content example that can test the design before scale.

The proof should isolate the rule being tested and include a negative or failure path.

## Acceptance Evidence

Specify observable evidence such as:

- player behavior or playtest outcome
- deterministic validator result
- telemetry marker
- packaged build behavior
- screenshot or moving capture
- performance profile
- save/load comparison
- multiplayer correction or authority evidence

Avoid acceptance language that only says the feature exists.

## Scale And Performance

Describe expected level-of-detail, simulation cadence, aggregation, sleeping, approximation, or budget strategy.

Do not use planet-scale ambition as a reason to skip a bounded proof.

## Failure Modes And Edge Cases

Include likely ambiguity, exploit, griefing, desynchronization, accessibility, content, and recovery failures.

State safe fallback behavior where possible.

## Content And Examples

Provide examples only after the reusable rule is clear.

Label examples as illustrative, approved content, reference, or deferred.

## Decisions And Conflicts

| Topic | Evidence Or Positions | Current Resolution | Status | What Would Change It |
| --- | --- | --- | --- | --- |
| `<topic>` | `<source or implementation conflict>` | `<resolution>` | `proposed`, `approved`, or `open` | `<owner decision or prototype evidence>` |

## Open Questions

List questions whose answers would materially change the design or implementation.

Avoid leaving ordinary implementation details here when they already have an owner.

## Provenance And Source Disposition

| Source | Disposition | Material Retained | Material Not Promoted |
| --- | --- | --- | --- |
| `docs/game_design_document/<file>.md` | `absorbed`, `partial`, `reference`, `deferred`, `superseded`, `rejected`, or `index-only` | `<summary>` | `<summary and reason>` |

List external sources separately from Infinite Worlds source pages and record licensing or evidence limitations.

## Downstream Implementation Impact

Identify:

- game-repo contract to create or update
- existing TODO lane
- prototype or harness
- validator or evidence requirement
- migration or compatibility risk
- whether no downstream change is currently required

Do not copy current task status into this page.

## Change Log

| Date | Change | Decision Or Evidence |
| --- | --- | --- |
| `YYYY-MM-DD` | `<summary>` | `<owner, prototype, or source basis>` |
