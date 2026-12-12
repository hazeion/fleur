# Fleur issue tracker

The [roadmap](../planning/ROADMAP.md) governs product scope and phase order. GitHub Issues for hazeion/fleur hold decision details, tasks, assignments, dependencies and evidence. Use the gh CLI with the repository explicitly selected when the current checkout is elsewhere.

Before creating work, check the active phase plan and existing issues. Reuse a matching issue and link it from the plan. An older map's exclusions apply to its original scope. If a new decision changes that scope, link the replacement decision and update the affected plan and specification. Preserve the original discussion. Record any remaining open choice separately from the work that can proceed.

## Phase workflow

Start at the [phase maps](../planning/ROADMAP.md#delivery-order). Follow native sub-issues in order, including nested maps. Keep existing parentage when a map already owns the work. A map records a phase outcome or a smaller planning milestone. Link the two explicitly and verify the phase checklist before advancing.

Use native dependencies for prerequisites, including the preceding phase on opening tasks. A blocked parent does not automatically block each child. Keep separate human choices on separate tickets and resolve at most one in a live Wayfinder session. Link the resolution comment from the map, update the affected plan and leave the next open question visible. Use `ready-for-agent` for build-ready work with settled contracts.

## Wayfinding operations

- Map: one issue per Wayfinder effort labelled wayfinder:map with Destination, Notes, Decisions so far, Not yet specified, and Out of scope.
- Tickets: native sub-issues with one of wayfinder:research, wayfinder:prototype, wayfinder:grilling, or wayfinder:task.
- Blocking: native GitHub issue dependencies using the blocker's numeric database ID.
- Frontier: open, unblocked, unassigned children in map order.
- Claim: assign a ticket to the driving developer before work.
- Resolve: post a resolution comment, close the ticket, and add a linked one-line gist to the map.
- Only if native relationships are unavailable, use explicit named links in ticket bodies for parent and blocker relationships.

Use titles when referring to issues. Keep secrets, credentials, and machine-local details out of GitHub.
