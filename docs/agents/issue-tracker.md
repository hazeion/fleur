# Fleur issue tracker

The [roadmap](../planning/ROADMAP.md) governs product scope and phase order. GitHub Issues for hazeion/fleur hold decision details, tasks, assignments, dependencies and evidence. Use the gh CLI with the repository explicitly selected when the current checkout is elsewhere.

Before creating work, check the active phase plan and existing issues. Reuse a matching issue and link it from the plan. An older map's exclusions apply to its original scope. If a new decision changes that scope, link the replacement decision and update the affected plan and specification. Preserve the original discussion. Record any remaining open choice separately from the work that can proceed.

## Wayfinding operations

- Map: one issue per Wayfinder effort labelled wayfinder:map with Destination, Notes, Decisions so far, Not yet specified, and Out of scope.
- Tickets: native sub-issues with one of wayfinder:research, wayfinder:prototype, wayfinder:grilling, or wayfinder:task.
- Blocking: native GitHub issue dependencies using the blocker's numeric database ID.
- Frontier: open, unblocked, unassigned children in map order.
- Claim: assign a ticket to the driving developer before work.
- Resolve: post a resolution comment, close the ticket, and add a linked one-line gist to the map.
- Only if native relationships are unavailable, use explicit named links in ticket bodies for parent and blocker relationships.

Use titles when referring to issues. Keep secrets, credentials, and machine-local details out of GitHub.
