# Fleur

Fleur is a TypeScript application environment and a set of development tools for existing coding agents. It gives agents a consistent project layout, typed application APIs, and commands to develop and verify small full-stack browser applications.

**Developing Fleur?** Start with the [four-phase roadmap](docs/planning/ROADMAP.md) and [Phase 1 plan](docs/planning/PHASE-1.md). The current goal is a reliable first run, edit, verification and restart from the distributed package. The roadmap identifies which earlier scope limits are changing.

[Application admission](docs/application-surface.md) checks imports, presentation
assets and styling before compilation. Browser transport and DOM guards enforce
the approved surface alongside CSP, with Tailwind generation and dynamic inline
JSX styles.

[Reactive database views](docs/reactivity.md) refresh server regions and island
queries after managed commits, with explicit stale/error states, reconnect
recovery and preservation of keyed drafts, focus and local state.

Fleur is in early implementation. The unpublished Bun package currently provides help, safe project creation with `new` and `init`, prerequisite diagnosis and scoped setup grants. The read-page and mutation slices supply inferred contracts, restricted database reads, atomic versioned writes, server pages and validated islands. See [atomic mutations](docs/mutations.md) for form outcomes and concurrent-edit protection. [External retrieval](docs/retrieval.md) obtains validated API data from declared destinations through a trusted host broker, with server-only credentials, bounded deadlines and sizes, and typed failures. Owned seed reconciliation and approved development reset now share maintenance ownership with reviewed migrations, drift detection and explicitly approved restore/reconciliation with database inspection and restore-verified backups; see [maintenance](docs/maintenance.md). [Development lifecycle](docs/development.md) supplies foreground/background development, verified readiness, safe source reload, status, bounded logs and stop with persistent data. [Production artifacts](docs/production.md) build and start a self-contained application against separately configured PostgreSQL. See [read pages](docs/read-pages.md) for application APIs.

With Bun installed, run `bun bin/fleur.ts --help` from this checkout. The public CLI is unpublished. The [distribution plan](https://github.com/hazeion/fleur/issues/167) uses a scoped package outside projects. Project creation uses exact release pins. An older project pin requires its matching project-local Fleur installation. The launcher never fetches a replacement automatically.

See [exact upgrades and generated guidance](docs/upgrades.md) for offline docs, safe refresh and verification.

See [CLI usage](docs/cli.md), [project creation](docs/project-creation.md) and [prerequisite setup](docs/setup.md). Setup admits exact reviewed Ubuntu/Debian x64 package profiles and Intel Docker Desktop application placement, with separate human authority for each effect. The Intel macOS 15.7.7/Desktop 4.96.1 runtime tuple has passed native qualification and packed Doctor/setup verification; by human decision ([#118](https://github.com/hazeion/fleur/issues/118), 2026-10-30) that measured tuple is a floor, so newer Docker Desktop, Engine/CLI, Compose, containerd, runc and linuxkit releases with the same isolation options are admitted on that host. The approved [version floors amendment](https://github.com/hazeion/fleur/issues/124) (2026-10-31) generalises that decision: every required target's measured tuple becomes a version floor for Bun, Docker components, the OS release and the kernel, with identity facts exact; the CLI applies it as its implementation issues land. Other runtime tuples remain unverified; placement alone does not establish readiness.

The original v1 qualification covers Intel macOS, Ubuntu 24.04/26.04 x64 and Debian 13 x64. [Apple Silicon is required for the expanded plan](https://github.com/hazeion/fleur/issues/166) and [awaits native qualification](https://github.com/hazeion/fleur/issues/180). Other ARM64 targets and Arch remain deferred. Existing CI coverage and measured component evidence remain, but full support is claimed only for published version floors and the measured rows behind them. See the [approved platform amendment](https://github.com/hazeion/fleur/issues/5#issuecomment-6385377944).

The current stack uses Bun, Preact, Tailwind, Vite, and PostgreSQL on macOS and Linux. Server functions and components are the default, with interactive client islands. Docker manages development PostgreSQL and isolates application execution in development and production. Authentication and hosted deployment are planned for Phase 4.

The [v1 scope](docs/planning/V1-SCOPE.md), [original Wayfinder map](https://github.com/hazeion/fleur/issues/1) and [v1 specification](docs/planning/V1-SPEC.md) document the baseline. The [roadmap](docs/planning/ROADMAP.md#scope-changes) governs changes to product scope. Unchanged technical contracts and acceptance gates remain in force.
