# Phase 1 — Reliable first run and recovery

[Roadmap](ROADMAP.md) · Active

A new user with the required machine tools should reach a working page through one documented command, make a visible change, verify it and restart without losing data. An application agent must be able to follow the same path noninteractively, pausing only for an action requiring a person.

## First task — prove the packed starter

Start with a failing consumer test. Use [the generated-project verifier](../../scripts/verify-generated-project.ts) and [the packed workout proof](../../scripts/verify-workout.ts) as references. The latter adds a tarball and edits the manifest in its fixture. A public quickstart must work without those repairs.

1. Pack the candidate and exercise it outside the checkout in a clean consumer with isolated caches. Before publication, make that exact tarball available through an isolated test registry or equivalent fixture. Never resolve an unrelated public package. Use disposable storage.
2. Create the project through the public CLI. Install using only its documented workflow. Assert that the generated manifest and lock resolve the exact release locally, the local executable works and a real import from `fleur/schema` type-checks. Confirm this in a fresh checkout without a global binary or parent dependencies.
3. Check for a registered root page and a meaningful test that accepts valid input and rejects an invalid value. Fail separately for missing tests, a broken import and a broken page. Preserve user files and existing ignore rules. Neither dependency tree should appear as untracked content in a new repository.
4. Record the intended failures before changing the template. After the package and starter fixes, prove the same test passes. Add the browser and lifecycle cases below using real Docker, disposable PostgreSQL and Chromium. Keep the existing tooling and workout proofs.

Start with [template metadata](../../src/project/template/package.json.txt), [creation](../../src/project/create.ts), [launcher resolution](../../src/cli/project-pin.ts) and [verification](../../src/project/verify.ts). Check the Vite runtime dependency fix from [the packaging branch](https://github.com/hazeion/fleur/commit/e4b7529) when selecting a release candidate.

## Work after the initial test

| Work | Acceptance and existing decisions |
| --- | --- |
| Package and starter | Follow [the scoped package decision](https://github.com/hazeion/fleur/issues/167). Pin the project-local alias and keep application imports stable. Supply a working root page, small island, shared validated contract and test. Keep creation-only use and safe initialization of existing directories. |
| Setup and first run | Coordinate with [the draft amendment](https://github.com/hazeion/fleur/pull/185) and [implementation issue planning](https://github.com/hazeion/fleur/issues/172). Check Bun, Docker and every required image. Account for the [controller build inputs](https://github.com/hazeion/fleur/issues/183). Report progress, the next action, URL and first editable file. Verify the [human handoff and resume path](https://github.com/hazeion/fleur/issues/168) for stopped Docker, missing approval and interrupted installation. |
| CLI diagnostics | Give command-specific help, version reporting and schemas that match dispatch. [Name the failed check](https://github.com/hazeion/fleur/issues/188) in human and JSON output, status and logs where applicable. Include a safe file or route, reason and executable next action. Distinguish missing prerequisites, no tests and failed assertions. Never leak credentials, raw tool output or host paths. |
| Readiness | Detect missing pages early. Use schema-valid route examples, including UUIDs. Resolve [continuation behavior](https://github.com/hazeion/fleur/issues/187) for expired and invalid tokens. Test direct HTML and reactive views in development and production. Genuine render failures must still fail readiness. |
| Reload and recovery | Cover in-place edits, atomic saves, invalid then corrected source and stop during reload. Preserve the last valid generation and identify stale output. Reproduce [interrupted image and database creation](https://github.com/hazeion/fleur/issues/186) separately. Clean up confirmed owned failures and provide a verified recovery operation for uncertain outcomes. Never tell a user to delete private state. |
| Distribution and release proof | Test the README quickstart and generated guidance against the exact candidate. Reconcile the [release process](https://github.com/hazeion/fleur/issues/170) with required summaries on the tagged commit, private proof access and package licensing. [Apple Silicon is required and listed first among Macs](https://github.com/hazeion/fleur/issues/166). Gate admission on [two native attempts and independent review](https://github.com/hazeion/fleur/issues/180). Keep every existing platform obligation and require native evidence before claiming support. |

## Decisions to carry forward

The agreed outcome is one path to a running app. A possible spelling after publication is `bunx @hazeion/fleur new notes --start`. This is a proposal. The [optional guide decision](https://github.com/hazeion/fleur/issues/169) stops before installing dependencies. A guide that stops there cannot by itself meet the outcome. Settle the opt-in start and resume behavior alongside [the onboarding amendment](https://github.com/hazeion/fleur/issues/171). Keep human grant creation separate from agent execution.

The draft also touches the original v1 scope, specification and glossary. Preserve the roadmap precedence and changed scope when reconciling that draft. Its merge, registry publication and any paid qualification remain separate actions.

## Reproduction notes

These cases come from a local run on Intel macOS with Bun 1.4.4 and a packed candidate at `e4b7529` on December 11, 2026. Reproduce each before drawing performance conclusions.

- Doctor passed. After both frozen installs, local CLI lookup failed and an import from `fleur/schema` failed with TS2307. Empty types and lint checks passed. Verification reported a generic test failure because no tests existed.
- The empty project reached image preparation and rejected startup after about 58 seconds. Adding a root page after stopping produced an unexplained internal failure. A separate fresh project with that page reached ready in about 46 seconds.
- Chromium showed the initial heading. An in-place heading edit did not appear within 60 seconds. Two stop attempts reported recovery required with PostgreSQL still running. The disposable resources were subsequently cleaned up. Reproduce and isolate the cause before choosing a fix.
- In an isolated readiness probe, a valid UUID route was rejected before the first HTTP request. Keep this case separate from the opaque continuation issue.

## Completion checklist

- [ ] The documented first-run path and a fresh clone both work with the exact package outside the source repository. A collision or retry preserves edits and existing Git configuration.
- [ ] A person and an agent can both recover from missing prerequisites and interrupted setup using only the reported actions. No installation or grant is silently broadened.
- [ ] Chromium renders the starter and a valid edit. A bad edit gives a useful diagnostic, retains the last valid app and recovers after correction. Test a second edit and shutdown during replacement.
- [ ] Stop and restart preserve a saved row, migration history and retained backup in a disposable persistence fixture. Failed starts, builds and interrupted database creation recover without manual state deletion. Verify resource ownership and cleanup.
- [ ] Unit tests, types, both lint engines, full verification and production artifact startup pass against the packaged project with separately configured disposable PostgreSQL. Repeat timing-sensitive checks and obtain independent review for substantial changes.
- [ ] Link sanitized evidence for supported platforms and applicable CI summaries. Document remaining release blockers explicitly. Publishing is a separate decision.
