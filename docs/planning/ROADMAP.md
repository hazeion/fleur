# Fleur roadmap

**Current work — [Phase 1, reliable first run and recovery](PHASE-1.md).** Use the [Phase 1 map](https://github.com/hazeion/fleur/issues/189) to find the next decision. Start implementation with the packed-project test in that plan. The four phases and the changes to product scope below reflect the maintainer's direction on December 11, 2026.

Fleur should let a developer create a working full-stack app, hand it to an existing coding agent and verify the agent's changes quickly. Judge progress by what a new user can accomplish with the distributed package.

## Which document governs a change?

| Question | Source |
| --- | --- |
| What belongs in Fleur, and what comes next? | This roadmap governs product direction, scope changes and sequencing. |
| What observable behavior should change? | The active phase plan links the relevant decisions, implementation tasks and acceptance tests. A maintainer request can select work directly. |
| Which technical guarantees still apply? | [V1-SPEC](V1-SPEC.md), [V1-SCOPE](V1-SCOPE.md), accepted [architecture decisions](../adr/README.md) and resolved amendments continue to govern all unchanged behavior. |
| What can an application agent use today? | The installed release's command catalog, enforced application surface and pinned guidance. Report discrepancies as defects. |
| Where do we discuss and track work? | Use the [issue tracker](../agents/issue-tracker.md) for decisions, ownership, blockers and evidence. The [original map](https://github.com/hazeion/fleur/issues/1) records the v1 baseline. The [turnkey install map](https://github.com/hazeion/fleur/issues/160) covers part of Phase 1. |

An explicit change below supersedes a conflicting v1 **scope exclusion** for work on Fleur. An older exclusion cannot veto that work. A planned capability becomes available to applications only when implemented and verified for their release. A draft PR, an example command or an open question does not settle a design choice.

For example, an agent implementing approved CSS module support may change the compiler and the tests that currently reject local modules. An agent building an app on a release that rejects them must still use that release's supported styling. Keep tests for unrelated injection and external stylesheet restrictions.

## Delivery order

| Phase | Status and outcome | Evidence to finish |
| --- | --- | --- |
| [1. Reliable setup and recovery](https://github.com/hazeion/fleur/issues/189) | **Active.** One documented path to a running starter. Fix distribution, diagnostics, readiness, reload correctness and shutdown. | A clean consumer creates, edits, tests, stops, restarts and builds the app. Interrupted work recovers with data intact. See the [Phase 1 checklist](PHASE-1.md#completion-checklist). |
| [2. Fast iteration](https://github.com/hazeion/fleur/issues/190) | Planned. Measure each stage from save to browser paint. Reuse unchanged client and worker outputs, avoid redundant image preparation and offer focused verification. Add a lightweight UI preview. | Measure cold and warm runs separately. Show that compatible edits retain drafts and that focused checks report exactly what ran. Keep full verification. |
| [3. Effective application agents](https://github.com/hazeion/fleur/issues/191) | Planned. Make project explanation describe actual routes, operations, tables and blockers. Ship editable feature generators, concise guidance, runnable examples and managed disposable database and browser fixtures. | An agent with only the generated project adds a required field and filter, handles invalid input, tests the migration and proves persistence and two-view updates. Record elapsed time, prompts and manual repairs. |
| [4. General-purpose applications](https://github.com/hazeion/fleur/issues/192) | Planned. Expand the application surface and ship a documented deployment path. | Demonstrate the capabilities below in a real app. Exercise a clean production start, migration, health check, failed rollout, recovery and two-user authorization. |

Each phase links to its Wayfinder map. The next map and its opening tasks depend on completion of the preceding phase. Follow native sub-issues for work order and blockers. The [turnkey install map](https://github.com/hazeion/fleur/issues/160) remains the Phase 1 onboarding workstream. Its planning milestone alone does not complete Phase 1.

Proposed Phase 2 targets on a documented warm machine are p95 below two seconds for text or styling changes, five seconds for server handler changes and ten seconds for focused checks. Establish a baseline before adopting budgets. Existing runtime latency and correctness gates continue independently.

## Scope changes

These directions replace the corresponding limits on future development. Detailed APIs, rollout and compatibility decisions belong to the relevant phase.

| Earlier constraint | Direction to implement | Retained boundary |
| --- | --- | --- |
| Docker required before any preview | Phase 2 adds a UI-only preview for static pages and fixture-backed islands without Docker. | Label simulated data, prohibit real writes and verify the full app in the isolated runtime. |
| Fixed package list | Phase 4 allows project-approved, pinned dependencies with explicit browser or server scope. Agents can use approved packages and propose additions. | Review new authority and lock changes. Keep server code and secrets out of browsers. |
| Tailwind only | Phase 4 keeps Tailwind as the default and supports local CSS and CSS modules. | Validate compiled assets and preserve protection against executable or remote injection. |
| Limited query expressions | Phase 4 adds typed text search, counts, sums and grouping through Fleur queries. | Preserve bounded reads, inference and PostgreSQL authority. Test beyond a single result page. |
| External retrieval only | Phase 4 adds controlled external writes and integrations. | Keep credentials server-only. Define idempotency and failure recovery outside the database transaction. |
| Authentication deferred | Phase 4 includes identity, sessions and server-side authorization. | Enforce access on reads, writes and live updates. Test isolation between users. |
| Hosted deployment deferred | Phase 4 includes a simple, documented path from a verified artifact to a running hosted app. | Keep deployment credentials private and require explicit authority for external actions and spending. |

Across phases, preserve runtime validation, inferred types, restricted execution, atomic writes, reviewed migrations, verified recovery, destructive approvals and development data. Fleur works with an existing coding agent. Launching or managing agents remains outside the product.

## Keeping the plan current

1. At the start of a task, identify its phase, affected contract and observable success and failure cases. Reuse the relevant issue and record any unresolved human choice there. Continue independent work.
2. When changing a contract, identify the old rule and its replacement in the same change. Update the relevant spec section, tests, catalog, user docs and generated guidance together as applicable. Preserve the evidence and rationale for the earlier release. Fix conflicts in older drafts before merging them.
3. Close checklist items only with a link to the change and verification evidence. State platform, package revision and remaining gaps. Advance the active phase here when its exit criteria are met. Keep detailed discussion in issues.
