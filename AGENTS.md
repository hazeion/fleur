# Developing Fleur

Fleur is in active development. Read [the roadmap](docs/planning/ROADMAP.md) and its active phase plan first, then README.md, CONTEXT.md, docs/planning/V1-SCOPE.md and the relevant Wayfinder map before planning changes. Consult the affected sections of [the specification](docs/planning/V1-SPEC.md).

The roadmap governs current scope and sequence. Explicit scope changes there supersede conflicting v1 exclusions, including exclusions in earlier issue resolutions. Follow the maintainer's task and the applicable phase acceptance criteria. Preserve unchanged contracts and verification gates. A proposed command or draft amendment is still a proposal. Resolve only the affected open decision before implementing behavior that depends on it.

## Product boundaries

- Fleur prepares an environment for an existing coding agent; it does not launch or manage coding agents.
- When developing Fleur, implement the [planned application surface](docs/planning/ROADMAP.md#scope-changes) as its phases progress. A restriction in an older release describes the starting behavior for a change.
- When building an application, use the project's pinned APIs, supported styling and approved dependencies. Do not independently install packages or bypass admission.
- Distinguish Fleur's internal dependencies from the approved application surface. Track internal library choices in decision tickets.
- Preserve runtime validation, inferred client/server/database types, and server-only secret boundaries.
- Update the affected specification, tests, CLI help, user documentation and generated guidance with each behavior change. Advertise capabilities only once the release supports them.

## Database development

Follow the database sections of docs/planning/V1-SPEC.md, including "Database tooling for application agents".

- Fleur owns database orchestration. Applications own their declarations, reviewed migrations, seeds and operations, expressed through `fleur/database`. Drizzle, Bun SQL and raw SQL are not application imports, and Fleur's database tooling must not depend on any ORM's model.
- Implement each database capability once, in the shared core, as a named operation. Expose it through the CLI catalog with JSON version 1 output. Never accept arbitrary SQL or shell input unless a resolved amendment ticket admits it.
- Enforce read-only, bounded and destructive-approval rules in executable code and PostgreSQL authority, not only in guidance. Keep credentials out of logs, command output, workers and browser bundles.
- Persistent schema changes go through reviewed, immutable migrations. Preserve development data; never reset it to make a test pass.
- New database capabilities need tests against a real disposable PostgreSQL database covering migration behavior, persistence across restart, read-only enforcement and failure handling. Update the generated database guidance and docs in the same change.
- Do not add a competing database-management mechanism or duplicate an existing operation.

## Development process

For nontrivial changes, define observable behavior, acceptance criteria, failure cases, and appropriate tests before implementation. Tests must derive from requirements, not simply mirror code.

Use test-first development for critical contracts and regressions. Confirm a regression test fails for the intended reason before fixing a bug. Implement the simplest behavior that satisfies the approved criteria.

Run meaningful relevant tests, type checks, lint, and production builds. Database behavior requires a real disposable PostgreSQL database. Never use development data as test data. Key browser workflows require browser verification. Use package.json and docs/ci.md for current verification commands and gates.

Substantial features, security-sensitive changes, and major refactoring require a separate reviewer agent. Give it the original requirements and contracts. It must challenge behavior, tests, concurrency, and data integrity; it may add independent tests but must not silently modify production code, acceptance criteria, or existing assertions. Return defects to the implementation agent and verify fixes.

Never weaken tests merely to get a passing result. Resolve intended behavior changes explicitly. Report changes, tests actually executed, results, and remaining limitations. Never claim checks passed without running them.

Keep secrets, generated artifacts, runtime files, personal data, and machine-local paths out of tracked documents and issues.

## Project skills

For pull-request descriptions, read `.agents/skills/pr/SKILL.md` and use its Summary, Evidence, and Merge Danger format. Use Fleur terminology from CONTEXT.md. Report only verification actually performed; documentation changes can use file and diff checks as evidence.

Keep additional skill installations project-scoped under `.agents/skills/`.

## CI cost policy

Always consider CI cost when changing workflows or running verification. Prefer targeted local checks while diagnosing failures and rerun only failed CI jobs when investigating the same commit. The final candidate still requires all applicable checks to pass. See [CI scope and verification](docs/ci.md) for the conservative change classifier, full-run fallback and required summary checks.

Cancel superseded pull-request runs within the same workflow and PR. Keep concurrency groups isolated across workflows and events, and preserve every main-branch verification run. Keep routine diagnostic artifacts for seven days; record durable sanitized evidence before it expires.

Save compute by eliminating obsolete or demonstrably duplicate work, never by weakening assertions, deadlines, required platforms, repeat runs, isolation, cleanup or acceptance gates. Preserve unique coverage when consolidating jobs. A cancelled or skipped check is not passing evidence. Do not raise spending limits or change billing settings without explicit user authorization.

## Planning tracker

Use docs/agents/issue-tracker.md. Keep decision detail in its issue and only a linked gist in the map. Research tickets may resolve independently; human decision tickets require live discussion. Do not resolve more than one human decision ticket per Wayfinder session.
