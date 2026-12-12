# Fleur v1: agreed scope

This document records the October 2026 baseline. Read the [current roadmap](ROADMAP.md) before planning work. Its [scope changes](ROADMAP.md#scope-changes) supersede the corresponding exclusions below for development of Fleur. Existing projects follow their pinned release.

## Destination

The [v1 specification](V1-SPEC.md) completed the original planning milestone. The [roadmap](ROADMAP.md#delivery-order) defines the next deliverable.

## Product

One invocation prepares an environment where an existing coding agent can quickly understand and build a small full-stack browser application. Fleur owns its application APIs and runtime rather than acting only as a scaffold for unrelated tools.

## Confirmed requirements

These are baseline requirements. For current invocation instructions use the [README](../../README.md). [Phase 1](PHASE-1.md) follows the [scoped package decision](https://github.com/hazeion/fleur/issues/167). An unscoped launcher is for use inside a project with the matching local installation only.

- TypeScript, Bun runtime, Preact, Tailwind, Vite, and development PostgreSQL managed through Docker. Server-default rendering uses interactive client islands. Docker also isolates application execution in production; production PostgreSQL is explicitly configured and separately managed.
- Required native targets are Apple Silicon macOS, Intel macOS, Ubuntu 24.04/26.04 amd64 and Debian 13 amd64, under the [approved October 24 platform amendment](https://github.com/hazeion/fleur/issues/5#issuecomment-6385377944) as revised by the [Apple Silicon decision](https://github.com/hazeion/fleur/issues/166). Apple Silicon is the primary macOS identity, listed, defaulted and tested first; Intel macOS remains required ([#176](https://github.com/hazeion/fleur/issues/176)). Apple Silicon macOS has its own `darwin-arm64-desktop` floor and the same obligations as the other required targets, and is compiled into the readiness catalog only after the native runtime isolation proof passes there ([#166](https://github.com/hazeion/fleur/issues/166), [#180](https://github.com/hazeion/fleur/issues/180)). Other ARM64 targets and Arch are deferred and do not block v1 or #24. Each release must publish its measured OS/runtime matrix as one version floor per required target under the [version floors amendment](https://github.com/hazeion/fleur/issues/124): machine tool versions at or above the floor are admitted, identity facts stay exact, and the measured rows remain as evidence. Existing ARM/Arch tests and scoped evidence remain useful coverage, without establishing full release support. Safety, isolation, cleanup, repeat and deadline requirements remain unchanged for required targets.
- Consistent client/, server/, and shared/ layout.
- Fleur application and database APIs with inferred types and runtime validation. Type safety is a core requirement.
- In the baseline, application agents use approved dependencies and Tailwind only. Phase 4 expands the allowed surface to project-approved packages and local CSS. Enforce the applicable release's rules in development, verification and builds.
- The v1 application dependency set is fixed. Tailwind's documented patterns, including inline styles and CSS variables, are allowed; application-authored and external stylesheets are rejected. CDN presentation assets are allowed; external JavaScript is rejected.
- Server functions and components are the default. Client components handle interaction and local UI state; application data retrieval and delivery use Fleur server operations. Direct browser data requests are rejected.
- Separate Fleur server retrieval operations can obtain external API data through a Fleur-owned capability with declared destinations, server-only credentials, timeouts, response-size limits, and runtime response validation. Network retrieval stays outside atomic database mutations. Applications explicitly handle retrieval failures.
- Automatic source updates through development tooling and reactive data updates across open views.
- Persistent development data, migration tooling, and explicit reset operations.
- Commands for project creation and explanation, prerequisite checks, development lifecycle, status and logs, migrations and seeds, database inspection, tests, types, lint, builds, and combined verification.
- Consistent help, exit codes, and structured JSON output for agents. Commands represent defined operations rather than arbitrary shell passthrough.
- Generated AGENTS.md and CLAUDE.md describing the application surface, layout, and workflow.
- Bun at or above the release floor must be installed before invoking Fleur. First invocation checks compatibility and Docker readiness and offers authorized Docker setup. An agent can initiate explicit setup within human-granted permissions. Setup reports required human actions and can resume.
- fleur build produces the production application; fleur start serves it through Bun against configured PostgreSQL.
- The original unscoped entry point has been superseded outside projects. Node/npm and a Node-based bootstrap are not required. The launcher is temporary. Generated projects pin an exact Fleur version.

## Proof application

Use one simple screen per workflow:

- Exercises: a small catalog of reusable named exercises.
- Workout templates: named, ordered exercises with target sets and repetitions.
- Workout sessions: dated completed-workout records with sets, repetitions, and optional weight.

Recorded sessions retain their details when templates change. Demonstrate valid saves, invalid-input rejection, atomic multi-row saves, automatic updates in another browser view, persistence after restart, and operation of the production build.

The workout application lives in its own private repository, `hazeion/fleur-workout`. It is built with Fleur's packed CLI, using only Fleur's public API, as the #38 proof, and the workout acceptance requirements in the [specification](V1-SPEC.md#workout-application-acceptance) are its criteria. Fleur's own fixtures, docs and guidance use neutral examples instead.

## Building Fleur

Use TDD by default for meaningful testable behavior, with mandatory test-first work for critical contracts and regressions. Use Bun tests, real disposable PostgreSQL integration, Playwright browser checks, compiler type fixtures, oxlint plus remaining ESLint checks, and production-build verification. Separate reviewer agents challenge substantial changes, and automated checks run on pull requests. See [CI scope and verification](../ci.md) and the [Fleur TDD skill](../../.agents/skills/fleur-tdd/SKILL.md).

## Outside v1

The original release excluded authentication, hosted deployment, local stylesheets, project-specific dependencies and external writes. These are now [planned product capabilities](ROADMAP.md#scope-changes). The original limits on database expressions and the Docker requirement for UI preview are also being revised.

The roadmap leaves arbitrary package installation, automatic hosting account creation, coding-agent orchestration, Windows support and workout-specific coaching, timers, analytics, social features and integrations outside the agreed scope.

## Baseline and follow-up decisions

The [approved specification](V1-SPEC.md) supplies the baseline technical contracts and acceptance gates. [Rendering research](https://github.com/hazeion/fleur/issues/19#issuecomment-6142573353) and [verification research](https://github.com/hazeion/fleur/issues/20#issuecomment-6142574451) record the selected direction and candidate pins. Use the [roadmap](ROADMAP.md) for priorities and applicable amendments. Only executed compatibility evidence establishes support.

## Approved decision references

The [application-surface resolution](https://github.com/hazeion/fleur/issues/6#issuecomment-6140495358) revises the earlier client-only component model and blanket external-network restriction in #4. Server-default components and separate validated external retrieval remain the baseline.

Migration, seed, and reset guarantees are recorded in [the approved migration resolution](https://github.com/hazeion/fleur/issues/7#issuecomment-6140996588). They require reviewed transactional migrations, verified backups, explicit destructive approval, drift checks, atomic seeds, and separate development/test identities.

Reactive query guarantees are recorded in [the approved reactive resolution](https://github.com/hazeion/fleur/issues/8#issuecomment-6141104247). Complete validated results refresh after managed commits, across server and client components. Fleur exposes stale/error states, refreshes on reconnect, recovers missed updates, and never automatically retries mutations.

Development lifecycle and production ownership are recorded in [the approved lifecycle resolution](https://github.com/hazeion/fleur/issues/9#issuecomment-6141277739). Fleur owns per-project development resources, preserves data on stop, verifies readiness, and builds a self-contained artifact served through Bun against explicitly configured PostgreSQL.

Commands and agent guidance are recorded in [the approved command resolution](https://github.com/hazeion/fleur/issues/10#issuecomment-6141388129). Named operations provide versioned JSON, stable exit categories, scoped authorization, bounded output, offline pinned-version documentation, and safe project creation without automatic commits.

Verification and workout acceptance are recorded in [the approved verification resolution](https://github.com/hazeion/fleur/issues/11#issuecomment-6142000930). TDD is the default for testable behavior, supported by a generated project-local skill. Tooling uses Bun tests, oxlint plus remaining ESLint checks, Playwright and real disposable PostgreSQL. Microsoft TypeScript is the default; pinned ts-rust is an experimental creation option after compatibility verification. Weight uses kg/lb exact decimals with at most two decimal places.

Performance targets and query limits are recorded in [the approved performance resolution](https://github.com/hazeion/fleur/issues/17#issuecomment-6142062428). They define reference workload, browser-visible percentile targets, subscription/result limits, and bounded external retrieval. These targets have not been benchmarked.

Documentation maintenance and recovery examples are recorded in [the approved documentation resolution](https://github.com/hazeion/fleur/issues/18#issuecomment-6142126729). Catalog-driven help and schemas stay synchronized with pinned local guidance; explicit docs refresh preserves user content, and recovery examples verify resulting state in disposable environments.
