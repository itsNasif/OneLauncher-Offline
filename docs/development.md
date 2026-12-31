# Development Guide

This guide is the day-to-day contributor reference for the OneClient /
OneLauncher Rust monorepo (workspace version **2.16.1**, edition **2024**,
`rust-version = "1.97"` — see the root [`Cargo.toml`](../Cargo.toml)). It
covers the contribution process, git workflow, code conventions, testing, the
SQLx/SQLite layer, Freya UI work, step-by-step common tasks, changesets, and
the exact checks CI runs.

Every command, path, and convention below was checked against files in this
repository. When a rule is **not** written down anywhere, the guide says so
explicitly and describes what the code appears to do instead.

> New to the codebase? Start with [Getting Started](./getting-started.md)
> (toolchain, native dependencies, first build), then read
> [Architecture](./architecture.md) and [Crates](./crates.md). Packaging and
> the full release pipeline live in
> [Build & Release](./build-and-release.md). Configuration and on-disk data are
> documented in [Configuration & Data](./configuration-and-data.md), and
> common build/runtime problems in the [FAQ](./faq.md).

## Contents

1. [Before you start](#1-before-you-start)
2. [Branches, git workflow, and commits](#2-branches-git-workflow-and-commits)
3. [Workspace layout and crate conventions](#3-workspace-layout-and-crate-conventions)
4. [Code style and conventions](#4-code-style-and-conventions)
5. [Testing](#5-testing)
6. [Database work: SQLx and SQLite](#6-database-work-sqlx-and-sqlite)
7. [Working on the Freya UI](#7-working-on-the-freya-ui)
8. [Common development tasks](#8-common-development-tasks)
9. [Changesets](#9-changesets)
10. [Pre-PR checklist and what CI actually checks](#10-pre-pr-checklist-and-what-ci-actually-checks)
11. [Related documentation](#11-related-documentation)

---

## 1. Before you start

### 1.1 Read the two community files

- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — the official contribution guide.
- [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md) — the community standards.

The Code of Conduct is a **modified Contributor Covenant 2.1**. The
modifications clarify that trolling ("excessive antagonistic, inflammatory,
insincere behaviour") is unacceptable, and add enforcement contacts: report
incidents via the [Polyfrost Discord](https://polyfrost.org/discord) or
[`coc@polyfrost.org`](mailto:coc@polyfrost.org). It defines the standard
four-step enforcement ladder (Correction, Warning, Temporary Ban, Permanent
Ban). All community spaces and official representation are covered.

### 1.2 License and contributor terms

- The code is licensed **GPL-3.0-only** (`license = "GPL-3.0-only"` in
  `[workspace.package]` of the root [`Cargo.toml`](../Cargo.toml); full text in
  [`LICENSE`](../LICENSE)).
- **No Contributor License Agreement (CLA), Developer Certificate of Origin
  (DCO), or sign-off requirement is present anywhere in the repository.** A
  search for `CLA`, `DCO`, `Signed-off-by`, and `Contributor License` found
  nothing relevant. Contributions are therefore accepted under the project's
  GPL-3.0-only license. (This is a repository-level observation; it cannot
  rule out an out-of-band agreement requested by maintainers.)
- [`ATTRIBUTION.md`](../ATTRIBUTION.md) and the `LICENSE-*` files under
  [`distribution/`](../distribution) and
  [`packages/oneclient_app/assets/fonts/`](../packages/oneclient_app/assets/fonts/)
  cover third-party code and fonts. Branding assets are not covered by the
  code license — see the note in
  [Getting Started](./getting-started.md#what-this-repository-is).

### 1.3 Issues

The process in [`CONTRIBUTING.md` § Issues](../CONTRIBUTING.md):

1. **Search first** for an existing issue before opening a new one.
2. Open the appropriate form at
   <https://github.com/Polyfrost/OneLauncher/issues/new/choose>. The templates
   in [`.github/ISSUE_TEMPLATE/`](../.github/ISSUE_TEMPLATE) are:
   - [`bug_report.yml`](../.github/ISSUE_TEMPLATE/bug_report.yml) — labels
     `bug`; fields for original reporter/ticket ID, affected Project
     (Core / OneClient / OneLauncher), description, reproduction steps,
     expected behavior, OS information, and context.
   - [`enhancement.yml`](../.github/ISSUE_TEMPLATE/enhancement.yml) — labels
     `enhancement`; problem statement, proposed solution, and alternatives.
   - [`config.yml`](../.github/ISSUE_TEMPLATE/config.yml) — keeps blank issues
     enabled and adds contact links for Discord, the Polyfrost docs
     (`docs.polyfrost.org`), and the contributor docs
     (`contributing.polyfrost.org`).
3. Browse [existing issues](https://github.com/Polyfrost/OneLauncher/issues)
   and use labels to find work. The guide's standing rule: **if you find an
   issue you want to work on, you may open a PR with a fix**; no assignment
   ceremony is documented.

### 1.4 Pull requests

The process in [`CONTRIBUTING.md` § Pull Request](../CONTRIBUTING.md):

- Fill out the PR template
  ([`.github/PULL_REQUEST_TEMPLATE.md`](../.github/PULL_REQUEST_TEMPLATE.md)),
  which asks for:
  1. **Description** — the change and its rationale.
  2. **Related Issue(s)** — a `Fixes #` line.
  3. **How to test** — concrete test steps.
  4. **Documentation** — whether docs at `docs.polyfrost.org` need updates; if
     yes, open a docs issue in the `Polyfrost/Nexus` repository and respect the
     [cross-compatibility policy](https://contributing.polyfrost.org/).
- Add a **changeset** for user-facing changes (see [§9](#9-changesets)). PRs
  without one fail the **Changeset Check** unless a maintainer applies the
  **`no changeset`** label.
- [Link the PR to the issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue)
  it resolves.
- **Enable "Allow edits by maintainers"** so the branch can be updated during
  review.
- A team member reviews; you may get questions, requested changes, or
  [suggested changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/incorporating-feedback-in-your-pull-request).
  Apply suggestions in the UI or push more commits to your fork branch, and
  **mark conversations as resolved** as you address them.
- After merge, your change ships in the next release
  ([`CONTRIBUTING.md` § Your PR is Merged](../CONTRIBUTING.md)).

### 1.5 Local prerequisites in one paragraph

You need Rust **1.97+** (no `rust-toolchain.toml` is committed), plus the
platform GUI/native dependencies and a Python 3 + JDK 17+ toolchain required
by the `oneclient_core` build script. The complete, verified prerequisite list
is in [Getting Started](./getting-started.md#prerequisites); do not skip the
Python/JDK section — it is easy to miss.

---

## 2. Branches, git workflow, and commits

### 2.1 The real branches

Two long-lived branches exist in this checkout (both refs are present under
`.git/refs/heads/`):

| Branch | Role, evidenced by the repository |
| --- | --- |
| **`main`** | The default branch (`.git/HEAD` points at `refs/heads/main`). The changelog publisher checks out `main` ([`changelog_publish.yml`](../.github/workflows/changelog_publish.yml)), and the Crowdin workflow runs on pushes to `main`. |
| **`second`** | A second integration line. The nightly workflow triggers on pushes to **both** `main` and `second` ([`oneclient_nightly.yml`](../.github/workflows/oneclient_nightly.yml) lines 4–7: `branches: [main, second]`). The `2.16.1` changelog entry describes merging "all changes from OneLauncher Second 2.15.1, 2.16.0, 2.16.1, and subsequent changesets" ([`CHANGELOG.md`](../CHANGELOG.md)). |

### 2.2 Branching and merge strategy

**No explicit branching or merge strategy is documented.**
[`CONTRIBUTING.md`](../CONTRIBUTING.md) links GitHub's general
[GitHub flow](https://docs.github.com/en/get-started/quickstart/github-flow)
and [collaborating with PRs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)
guides, which implies the standard fork → feature branch → PR model. There is
no `CONTRIBUTING` section describing a `develop` branch, rebase policy, squash
policy, or required PR base.

Based on the evidence:

- Contributors work on feature branches in forks and open PRs against the
  repository. The Changeset Check diffs against `origin/$BASE_REF`
  ([`changeset_check.yml`](../.github/workflows/changeset_check.yml)), so the
  PR's chosen base branch is respected.
- **Which long-lived branch a PR should target is not written down.** `main`
  is the default; `second` is the parallel "Second" product line. When in
  doubt, ask in the PR or on Discord rather than assuming.
- [`.github/CODEOWNERS`](../.github/CODEOWNERS) exists but is **empty**, so no
  automatic reviewer/owner assignment is configured.

### 2.3 Commit messages

**There is no commit-message convention enforced or documented.** In fact,
[`knope.toml`](../knope.toml) explicitly sets:

```toml
[changes]
ignore_conventional_commits = true
```

This means conventional-commit prefixes (`feat:`, `fix:`, …) are **not** used
to derive releases or changelog entries — `.changeset/*.md` files are the
source of truth (see [§9](#9-changesets)). Write clear commit messages for
reviewers; they are not parsed by tooling.

The only machine-generated commit message in the repository is the release
commit created by the release workflow:

```text
chore: release $VERSION
```

([`oneclient_release.yml`](../.github/workflows/oneclient_release.yml), the
"Consume changesets" step). The Nix updater workflow similarly commits
`oneclient: update to <version>`
([`nix-updater.yml`](../.github/workflows/nix-updater.yml)).

### 2.4 Other git facts

- [`Cargo.lock`](../Cargo.lock) **is committed** (the workspace builds with
  `--locked` in CI; see [§10](#10-pre-pr-checklist-and-what-ci-actually-checks)).
- [`.gitignore`](../.gitignore) ignores only `/target`, `.DS_Store`,
  `/.idea`, `OneLauncher.iml`, and generated app icons. The
  [`.sqlx/`](../.sqlx/) query cache is intentionally **tracked** (it is not
  ignored) — see [§6](#6-database-work-sqlx-and-sqlite).
- Line endings are normalized to LF by [`.editorconfig`](../.editorconfig)
  (`end_of_line = lf`); [`.gitattributes`](../.gitattributes) also exists.

---

## 3. Workspace layout and crate conventions

The root [`Cargo.toml`](../Cargo.toml) defines a single workspace:

```toml
[workspace]
members = ["packages/*"]
resolver = "3"
```

All 17 crates live under [`packages/`](../packages). Two produce binaries:

| Crate | Output | Notes |
| --- | --- | --- |
| `oneclient_app` | `oneclient_app[.exe]` | The Freya desktop GUI; has both `src/main.rs` and `src/lib.rs`, plus a Windows `build.rs` that embeds the icon/version resource. |
| `oneclient_cli` | `oneclient[.exe]` | The CLI and IPC layer; explicit `[[bin]] name = "oneclient"` in its `Cargo.toml`. The app also depends on this crate. |

The remaining crates are libraries: `oneclient_core` (launcher state and
orchestration), `oneclient_content` (providers, bundles, modpacks),
`oneclient_cluster` (game-folder/domain logic), `oneclient_db` (SQLx layer),
`oneclient_net` (HTTP/downloads), `oneclient_events` (event bus),
`oneclient_common` (paths, constants, shared domain types), `oneclient_auth`,
`oneclient_java`, `oneclient_mc`, `oneclient_discord`, `oneclient_polyplus`,
`oneclient_protocol` (`oneclient://` handling), `oneclient_macro` (the
`IconNamed` proc macro), and `polyio` (async filesystem/IO helpers). The full
crate-by-crate map is in [Crates](./crates.md).

### 3.1 How crate manifests are written

Every member crate inherits workspace metadata instead of repeating it, for
example [`packages/oneclient_events/Cargo.toml`](../packages/oneclient_events/Cargo.toml):

```toml
[package]
name = "oneclient_events"
version.workspace = true
license.workspace = true
edition.workspace = true
repository.workspace = true
documentation.workspace = true
readme.workspace = true
homepage.workspace = true
authors.workspace = true

[lib]
path = "src/lib.rs"
```

Dependencies are likewise inherited from the root
`[workspace.dependencies]` table with `.workspace = true`. Third-party
versions are centrally pinned in the root manifest (most with exact `=x.y.z`
pins), and internal crates are declared there with `path =`. The one internal
crate **not** listed in `[workspace.dependencies]` is `oneclient_app`, because
nothing depends on the top-level application binary.

---

## 4. Code style and conventions

### 4.1 EditorConfig

[`.editorconfig`](../.editorconfig) is the only committed style configuration:

```ini
root = true

[*]
indent_style = tab
indent_size = 4
end_of_line = lf
trim_trailing_whitespace = true
insert_final_newline = true
charset = utf-8

[*.nix]
indent_style = space
indent_size = 2

[*.rs]
insert_final_newline = false

[*.{yaml,yml}]
indent_style = space
indent_size = 2
```

Takeaways:

- **Rust uses tabs** (display width 4), LF endings, and trimmed trailing
  whitespace.
- Rust files are the explicit exception to the final-newline rule:
  `insert_final_newline = false` for `*.rs`.
- Nix and YAML use 2 spaces.

### 4.2 Formatting (`cargo fmt` / rustfmt)

- **There is no `rustfmt.toml` or `.rustfmt.toml` anywhere in the repository**
  (checked at the root and recursively). Formatting therefore uses rustfmt's
  defaults for edition 2024, as invoked by `cargo fmt`.
- [`CONTRIBUTING.md` line 56](../CONTRIBUTING.md) asks contributors to run
  `cargo fmt` before submitting.
- **CI does not run `cargo fmt --check`.** The shared
  [`setup-rust` action](../.github/actions/setup-rust/action.yml) installs the
  `rustfmt` component, but no workflow invokes it (see [§10](#10-pre-pr-checklist-and-what-ci-actually-checks)).
  Formatting is a review/local-hygiene expectation, not an automated gate.

### 4.3 Linting (Clippy)

- **There is no `clippy.toml`/`.clippy.toml` and no `[lints]` or
  `[workspace.lints]` table** in the root or any package `Cargo.toml`. Clippy
  runs at its default lint levels.
- As with rustfmt, CI installs the `clippy` component but **no workflow runs
  `cargo clippy`**. [`CONTRIBUTING.md`](../CONTRIBUTING.md) asks you to run
  `cargo clippy` locally.
- The codebase contains many **targeted** suppressions rather than global
  configuration, almost always with a reason nearby. The most common is
  `#[allow(clippy::too_many_arguments)]` on constructors/functions with many
  parameters (for example
  [`packages/oneclient_net/src/download.rs`](../packages/oneclient_net/src/download.rs)
  and several DAO functions in
  [`packages/oneclient_db/src/dao/`](../packages/oneclient_db/src/dao/)). Newer
  code occasionally uses `#[expect(clippy::too_many_arguments)]` (for example
  [`packages/oneclient_app/src/components/microsoft_login.rs`](../packages/oneclient_app/src/components/microsoft_login.rs)).
  Follow this pattern: suppress the specific lint on the smallest possible
  item, ideally with an explanatory comment.

### 4.4 Naming and module layout

No written naming guide exists; the code follows standard Rust conventions
consistently:

- Files and modules: `snake_case` (for example `release_migration_waitlist.rs`,
  `browser_package_update.rs`).
- Types/traits: `UpperCamelCase` (`LauncherSettings`, `RequestClient`,
  `PackageProvider`, `EventBus`).
- Functions/variables: `snake_case`; constants: `SCREAMING_SNAKE_CASE`
  (`MODRINTH_API_URL`, `DATABASE_FILE` in
  [`oneclient_common/src/constants.rs`](../packages/oneclient_common/src/constants.rs)
  and [`paths.rs`](../packages/oneclient_common/src/paths.rs)).
- Each crate exposes a `lib.rs` with explicit `mod`/`pub mod` declarations and
  re-exports; subdomains get a directory with `mod.rs` (for example
  [`oneclient_db/src/dao/mod.rs`](../packages/oneclient_db/src/dao/mod.rs),
  [`oneclient_app/src/hooks/mod.rs`](../packages/oneclient_app/src/hooks/mod.rs)).
- In the database crate the layering is strict:
  `dao/<table>.rs` holds free async functions taking `&SqlitePool`, and
  `models/<table>.rs` holds row/insert structs. See
  [`dao/java.rs`](../packages/oneclient_db/src/dao/java.rs) and
  [`models/java.rs`](../packages/oneclient_db/src/models/java.rs).
- Module-level `//!` comments are common and usually state the module's
  responsibility or a non-obvious invariant (for example the header of
  [`oneclient_app/src/events.rs`](../packages/oneclient_app/src/events.rs):
  *"Runs under freya's `spawn` not `tokio::spawn` — radio state is `!Send`"*).
- Comments tend to explain **why** a decision was made, often referencing a
  concrete failure mode (antivirus slow disks, Windows stack size, cache
  eviction). Match that style: do not narrate what the code already says.

### 4.5 Error handling: `thiserror` in libraries, `anyhow` at the edge

The repository uses both crates, split by layer:

- **Library/domain crates define typed errors with `thiserror`**, using
  `#[error(transparent)]` + `#[from]` for wrapping. Real examples:
  - [`packages/oneclient_db/src/error.rs`](../packages/oneclient_db/src/error.rs)
    — `DbError` wraps `std::io::Error`, `sqlx::Error`, and
    `sqlx::migrate::MigrateError`, plus domain variants `NotFound` and
    `InvalidValue`.
  - [`packages/oneclient_core/src/error.rs`](../packages/oneclient_core/src/error.rs)
    — `LauncherError` aggregates every subsystem error (`SqlError`,
    `DbError`, `RequestError`, `AuthError`, `ClusterError`, …) with `#[from]`
    and adds domain variants.
  - [`packages/oneclient_events/src/error.rs`](../packages/oneclient_events/src/error.rs)
    and [`packages/oneclient_net/src/error.rs`](../packages/oneclient_net/src/error.rs)
    follow the same pattern.
- **The CLI and some app orchestration code use `anyhow`** for ad-hoc context
  and bail messages. Example
  [`packages/oneclient_cli/src/run/mod.rs`](../packages/oneclient_cli/src/run/mod.rs):

  ```rust
  use anyhow::{Context, bail};
  // ...
  bail!("Close OneClient and other oneclient commands first, the database is open")
  ```

  The app also returns `anyhow::Result` from some workflow helpers (for
  example [`oneclient_app/src/disable.rs`](../packages/oneclient_app/src/disable.rs)
  and [`hooks/chat.rs`](../packages/oneclient_app/src/hooks/chat.rs)).

Rule of thumb: **new errors that callers match on belong in the crate's
`thiserror` enum; one-off command/handler flow may use `anyhow`.** Do not
introduce `unwrap()`/`expect()` in library paths except for invariants or
tests; the codebase uses `expect` mainly in tests and in `main`-style startup
where failure is fatal (for example the logger initialization in
[`main.rs`](../packages/oneclient_app/src/main.rs)).

### 4.6 Async and tokio conventions

- The runtime is **tokio with the `full` feature**
  ([root `Cargo.toml`](../Cargo.toml): `tokio = { version = "=1.53.1", features = ["full"] }`).
- The GUI binary builds its own multi-thread runtime explicitly in
  [`oneclient_app/src/main.rs`](../packages/oneclient_app/src/main.rs):

  ```rust
  let mut builder = Builder::new_multi_thread();
  builder.enable_all().max_blocking_threads(64);
  #[cfg(debug_assertions)]
  builder.thread_stack_size(3 * 1024 * 1024);
  let rt = builder.build().unwrap();
  let _tokio_guard = rt.enter();
  ```

  It then calls `rt.block_on(...)` for startup work before Freya's own event
  loop takes over.
- **Inside the Freya UI, app-scoped async work uses Freya's
  `spawn_global`, not `tokio::spawn` or component `spawn`.** The header of
  [`hooks/actions.rs`](../packages/oneclient_app/src/hooks/actions.rs) states
  the rule and reason:

  > Core operations go onto freya's UI-thread executor; radio state is
  > `!Send`. Always `spawn_global`, never `spawn` — Freya's `spawn` cancels
  > the task when the calling component unmounts; this work is app-scoped, not
  > component-scoped.

  For work that must leave the UI thread, use the helpers in
  [`oneclient_app/src/launcher.rs`](../packages/oneclient_app/src/launcher.rs):
  `off_ui(future)` (wraps `tokio::spawn`) and
  `off_ui_blocking(closure)` (wraps `spawn_blocking`).
- Core/headless crates use ordinary `tokio::spawn` (for example the mock
  notification handler in
  [`oneclient_core/src/dev.rs`](../packages/oneclient_core/src/dev.rs) and the
  mock HTTP server in
  [`oneclient_core/tests/common/mod.rs`](../packages/oneclient_core/tests/common/mod.rs)).
- Long-running background loops use `tokio::select!` and bounded channels; see
  `EventPump::run` in
  [`oneclient_app/src/events.rs`](../packages/oneclient_app/src/events.rs),
  which batches events and flushes game logs on a 120 ms timer.
- Shared mutable state in core uses `parking_lot::RwLock` (for example
  `LauncherState.settings`), while the UI's reactive state uses Freya Radio
  (see [§7](#7-working-on-the-freya-ui)).

### 4.7 Logging and tracing

All logging uses the [`tracing`](https://docs.rs/tracing) ecosystem
(`tracing`, `tracing-subscriber` with `env-filter`, plus `sentry-tracing`).

- **Initialization** lives in
  [`oneclient_core/src/logger.rs`](../packages/oneclient_core/src/logger.rs)
  (`init()` / `init_debug()`, called from `main.rs`).
- **Levels/directives are explicit.** The default filter is built as
  `info` base with the launcher's own crates at `info` and noisy dependencies
  (`hyper`, `reqwest`, `rustls`, `h2`, `winit`, `sqlx::query`, …) pinned to
  `warn`; the debug filter raises app crates to `debug` and the base to
  `debug`. `RUST_LOG` **wins outright** if set (the code deliberately does not
  merge it with the built-in directives).
- In release builds logs also go to a timestamped file under the logs
  directory; in debug builds the file layer is compiled out and logs go to
  stdout plus the in-app console layer.
- **Message style:** structured fields first, message last, using field
  shorthand. Real examples:

  ```rust
  // packages/oneclient_db/src/pool.rs
  #[tracing::instrument(
      skip(database_path),
      fields(database_path = %database_path.as_ref().display())
  )]
  pub async fn connect(database_path: impl AsRef<Path>) -> Result<DbPool, DbError> { /* ... */ }
  tracing::info!("database ready");
  ```

  ```rust
  // packages/oneclient_core/src/settings/store.rs
  #[tracing::instrument(level = "debug", skip(notify))]
  pub async fn load_settings(notify: Option<&EventBus>) -> LauncherSettings { /* ... */ }
  ```

  ```rust
  // packages/oneclient_app/src/hooks/queries/packages.rs
  #[tracing::instrument(name = "package_search", level = "debug",
      skip(self, keys), fields(provider = ?keys.provider, page = keys.page))]
  async fn run(&self, keys: &Self::Keys) -> Result<Self::Ok, Self::Err> { /* ... */ }
  ```

  ```rust
  tracing::warn!(%err, "could not snapshot the database before migrating");
  tracing::info!(path = %log_path.display(), "writing logs to file");
  ```

- Use `error!` for failures that affect the user/operation, `warn!` for
  recoverable problems, `info!` for lifecycle milestones, and `debug!` for
  request/query detail. Heavy async call chains are instrumented with
  `#[tracing::instrument]`; the app raises `recursion_limit` to `256` because
  instrumented futures exceed the default
  ([`oneclient_app/src/lib.rs`](../packages/oneclient_app/src/lib.rs)).

---

## 5. Testing

### 5.1 Where tests live

The repository uses **two standard Rust layouts**, both extensively:

1. **Inline unit tests** in `#[cfg(test)] mod tests` at the bottom of source
   files — there are well over a hundred such modules across the workspace.
   Async tests use `#[tokio::test]`; pure tests use `#[test]`. Examples:
   - [`oneclient_db/src/migrate.rs`](../packages/oneclient_db/src/migrate.rs)
     (migration behavior with temp SQLite files).
   - [`oneclient_events/src/bus.rs`](../packages/oneclient_events/src/bus.rs)
     (event-bus/request-response tests).
   - [`oneclient_cli/src/cli.rs`](../packages/oneclient_cli/src/cli.rs)
     (clap parsing/lowering tests).
2. **Integration tests** in per-crate `tests/` directories:

   | Crate | Integration test files |
   | --- | --- |
   | `oneclient_core` | 19 integration test files (`clusters.rs`, `install.rs`, `bundle_updates.rs`, `bisect.rs`, `sharing.rs`, `cloud_sync.rs`, `providers.rs`, …) plus a shared harness at [`tests/common/mod.rs`](../packages/oneclient_core/tests/common/mod.rs) |
   | `oneclient_cli` | [`cli_forwarding.rs`](../packages/oneclient_cli/tests/cli_forwarding.rs) (Unix-only, `#![cfg(unix)]`, drives the real `oneclient` binary) and [`ipc_handover.rs`](../packages/oneclient_cli/tests/ipc_handover.rs) |
   | `oneclient_auth` | `reload.rs`, `offline.rs` |
   | `oneclient_content` | [`file_identity.rs`](../packages/oneclient_content/tests/file_identity.rs) |
   | `oneclient_java` | `vendor_checksums.rs` |

### 5.2 Running tests

From the repository root:

```sh
# Entire workspace (all crates, unit + integration + Freya component tests)
cargo test --workspace

# Because the root manifest has no `default-members`, plain `cargo test`
# from the root is equivalent to testing every workspace member.
cargo test

# One crate
cargo test -p oneclient_db
cargo test -p oneclient_core

# One integration target (the exact form CI uses for bundle updates)
cargo test -p oneclient_core --test bundle_updates

# One test by name substring
cargo test -p oneclient_db migrates_a_fresh_database

# Show all output / don't stop after the first failing crate
cargo test --workspace --no-fail-fast
```

CI adds `--locked` so the committed `Cargo.lock` must be up to date:

```sh
cargo test --locked --no-fail-fast -p oneclient_content -p oneclient_db
```

> **Platform caveat:** some integration tests are platform-gated (for example
> the CLI socket-forwarding test is Unix-only). A full workspace run on
> Windows will simply skip those via `cfg`; it is not a failure.

### 5.3 Test utilities and harnesses

- **Ephemeral core state:**
  [`oneclient_core/src/dev.rs`](../packages/oneclient_core/src/dev.rs) provides
  `ephemeral_state()` and `ephemeral_services()`, which create a throwaway
  data directory under `target/ephemeral-<uuid>/`, a migrated SQLite database,
  a real `RequestClient`, an `EventBus` with a headless progress renderer, and
  a fully wired `LauncherState`. It is compiled under
  `#[cfg(debug_assertions)]` in
  [`oneclient_core/src/lib.rs`](../packages/oneclient_core/src/lib.rs), which
  covers normal `cargo test` builds. Integration tests use it directly, for
  example [`tests/clusters.rs`](../packages/oneclient_core/tests/clusters.rs):

  ```rust
  let state = oneclient_core::dev::ephemeral_state().await.unwrap();
  ```

- **Shared integration helpers:**
  [`oneclient_core/tests/common/mod.rs`](../packages/oneclient_core/tests/common/mod.rs)
  provides `write_archive` (zip builder), `serve` (a loopback mock HTTP server
  with controllable body/content-length), and database seeding helpers such as
  `link_modrinth_cached_jar`.
- **Temporary directories:** tests use the `async-tempfile` crate (a workspace
  dev-dependency of `oneclient_db` and others), e.g. `TempDir::new()` in
  `migrate.rs`.
- **In-memory SQLite:** DAO tests use
  `SqlitePool::connect("sqlite::memory:")` followed by
  `sqlx::migrate!().run(&pool)` (see
  [`dao/java.rs`](../packages/oneclient_db/src/dao/java.rs)).
- **No external services are required.** Network-dependent behavior is tested
  against loopback mock servers and seeded caches; do not point tests at real
  provider APIs.

### 5.4 Freya component tests

The app crate has `freya-testing = "0.5.4"` as its **only** dev-dependency
([`oneclient_app/Cargo.toml`](../packages/oneclient_app/Cargo.toml)). Component
tests live next to the components in `#[cfg(test)]` modules and run headlessly
through Freya's testing renderer. The canonical small example is
[`components/toggle.rs`](../packages/oneclient_app/src/components/toggle.rs):

```rust
#[cfg(test)]
mod tests {
    use freya_testing::prelude::*;
    use super::*;

    fn settle(app: fn() -> Element) -> TestingRunner {
        let mut test = launch_test(app);
        for _ in 0..5 {
            test.sync_and_update();
        }
        test
    }

    #[test]
    fn a_switch_mounted_on_stays_on() {
        assert!(track_is(&settle(mounted_on), colors::brand()));
    }

    #[test]
    fn writing_the_same_value_does_not_restart_the_animation() {
        let mut test = settle(rewritten_on);
        test.click_cursor((10., 40.));
        for _ in 0..5 {
            test.sync_and_update();
            assert!(track_is(&test, colors::brand()));
        }
    }
}
```

Other examples:
[`components/markdown/image.rs`](../packages/oneclient_app/src/components/markdown/image.rs),
[`components/lobby/panel.rs`](../packages/oneclient_app/src/components/lobby/panel.rs),
[`view/chat/list.rs`](../packages/oneclient_app/src/view/chat/list.rs) (which
defines a `launch_test_settled` helper), and hook tests such as
[`hooks/active_cluster.rs`](../packages/oneclient_app/src/hooks/active_cluster.rs)
using `freya_testing::TestingRunner`.

Run them with:

```sh
cargo test -p oneclient_app
```

### 5.5 What the repository does NOT use

- **No cargo-nextest:** there is no `.config/nextest.toml`, no
  `nextest` reference in any workflow or script, and no nextest config. Use
  plain `cargo test`.
- **No snapshot/insta tests:** `insta` is not a dependency and no
  `assert_snapshot!` macros are used.
- **No mockito/wiremock/criterion/proptest** dependencies. HTTP mocking is
  hand-rolled on `tokio::net::TcpListener`; parameterized cases are written
  with ordinary loops/assertions.

### 5.6 CI runs only a subset

The PR **Tests** workflow does **not** run the whole workspace. It runs three
commands (see [§10.2](#102-the-tests-workflow-exact-commands)). Most app, CLI,
and core integration tests therefore rely on contributors running
`cargo test --workspace` locally.

---

## 6. Database work: SQLx and SQLite

### 6.1 Where the schema and migrations live

- Migrations:
  [`packages/oneclient_db/migrations/`](../packages/oneclient_db/migrations) —
  **28 SQL files** at the time of writing, named
  `<14-digit version>_<snake_case_description>.sql`, for example
  `20260525104022_initial_migration.sql` and
  `20261117120000_cluster_bisect_imcs.sql`.
- The initial migration creates the core tables (`java_versions`,
  `setting_profiles`, `clusters`, `artifacts`, `provider_releases`,
  `cluster_artifacts`, `bundles`, `cluster_bundle_overrides`,
  `package_metadata`, …) with indexes and foreign keys. Later migrations
  alter/add tables and occasionally repair data.
- The live database file is **`user_data.db`** in the per-user data directory
  (`DATABASE_FILE` in
  [`oneclient_common/src/paths.rs`](../packages/oneclient_common/src/paths.rs));
  its location is **not** controlled by `DATABASE_URL` at runtime.

### 6.2 How migrations are embedded and executed

Migrations are **embedded into the binary at compile time** with the
`sqlx::migrate!()` macro and run automatically when the connection pool is
created.

[`oneclient_db/src/pool.rs`](../packages/oneclient_db/src/pool.rs) configures
SQLite (create-if-missing, WAL journal mode, 30 s busy timeout, max 4
connections) and then calls `crate::migrate::run`:

```rust
let options = SqliteConnectOptions::from_str(&format!(
    "sqlite://{}?mode=rwc",
    dunce::canonicalize(database_path).unwrap_or_else(|_| database_path.to_path_buf()).display()
))?
.create_if_missing(true)
.journal_mode(SqliteJournalMode::Wal)
.busy_timeout(BUSY_TIMEOUT);

let pool = SqlitePoolOptions::new()
    .max_connections(4)
    .connect_with(options)
    .await?;

crate::migrate::run(&pool, database_path).await?;
```

[`oneclient_db/src/migrate.rs`](../packages/oneclient_db/src/migrate.rs) adds
project-specific safety behavior around the stock migrator:

```rust
let mut migrator = sqlx::migrate!();
migrator.set_ignore_missing(true);

if has_pending(pool, &migrator).await {
    match backup::snapshot(pool, database_path).await {
        Ok(path) => { /* tracing::info! snapshot path */ backup::prune(...); }
        Err(err) => tracing::warn!(%err, "could not snapshot ..."),
    }
}
// run with up to 3 attempts for ExecuteMigration errors
```

- `set_ignore_missing(true)` lets an older build open a database that a newer
  build migrated (a migration present in the DB but absent from the binary is
  ignored). This is explicitly tested by
  `tolerates_a_migration_this_build_does_not_ship`.
- Before applying pending migrations, the database is snapshotted by
  [`backup.rs`](../packages/oneclient_db/src/backup.rs) (best-effort; a failed
  snapshot does not abort startup).
- Failed migration execution is retried up to three times.
- SQLx's own `_sqlx_migrations` table tracks applied schema migrations.

There is also a **second, application-level ledger** table
`applied_migrations` (created by
`20260715120000_applied_migrations.sql`) with DAO
[`dao/applied_migration.rs`](../packages/oneclient_db/src/dao/applied_migration.rs).
It records ids of idempotent **data-fix rules** run by
[`oneclient_cluster/src/manager.rs`](../packages/oneclient_cluster/src/manager.rs)
and is unrelated to SQLx schema migration versions. Do not confuse the two.

### 6.3 Compile-time query checking and the `.sqlx/` cache

The DAO layer uses SQLx's **compile-time checked macros**
(`sqlx::query!`, `sqlx::query_as!`, `sqlx::query_scalar!`), not just runtime
strings. Example from
[`dao/java.rs`](../packages/oneclient_db/src/dao/java.rs):

```rust
sqlx::query_as!(
    JavaVersionRow,
    r#"
    INSERT INTO java_versions (...)
    VALUES (?, ?, ?, ?, ?, ?, ?)
    ON CONFLICT(absolute_path) DO UPDATE SET ...
    RETURNING absolute_path, major, version, vendor, os_arch,
              is_jdk as "is_jdk: bool", probe_version
    "#,
    absolute_path, i64::from(major), version, vendor, os_arch, is_jdk, i64::from(probe_version),
)
.fetch_one(pool)
.await
```

For these macros to compile **without a live database**, the repository
commits the offline query cache in the root [`.sqlx/`](../.sqlx/) directory
(over one hundred `query-<hash>.json` files, one per distinct SQL statement).
It is tracked by git and is not in `.gitignore`.

The exact resolution behavior of SQLx 0.9 (verified against
`sqlx-macros-core-0.9.0` in the local Cargo registry) is:

1. If `DATABASE_URL` is set to a reachable database and `SQLX_OFFLINE` is not
   true, macros validate queries **live**.
2. Otherwise the macros look for cached metadata in, in order:
   `$SQLX_OFFLINE_DIR`, then `<crate>/.sqlx`, then
   `<workspace-root>/.sqlx`. The committed root `.sqlx/` therefore makes
   ordinary workspace builds and tests work with **no `DATABASE_URL` and no
   `SQLX_OFFLINE` variable set**.
3. If a query has no cache entry, compilation fails with *"set
   `DATABASE_URL` to use query macros online, or run `cargo sqlx prepare` to
   update the query cache"* (or the offline-specific variant when
   `SQLX_OFFLINE=true`).

SQLx also walks **ancestor directories from the crate manifest** looking for
a `.env` file. The database crate ships
[`packages/oneclient_db/.env.template`](../packages/oneclient_db/.env.template)
and a matching `.env`, both containing only a commented example:

```dotenv
# Uncomment the line below to develop with sqlx type checking
#DATABASE_URL=sqlite:///tmp/OneClient/user_data.db
```

### 6.4 Adding a migration

1. Create
   `packages/oneclient_db/migrations/<next_timestamp>_<short_snake_name>.sql`.
   Use a timestamp later than every existing file (the prefix is the
   migration version; SQLx orders numerically). Look at the most recent files
   for the house SQL style: backtick-quoted identifiers in the initial
   migration, plain `CREATE TABLE`/`ALTER TABLE` later, explicit indexes, and
   `IF NOT EXISTS` where repairs may re-run.
2. Write the SQL. The migration is picked up automatically by
   `sqlx::migrate!()` — **there is no list or module to register it in**.
3. If the migration changes queries or you add/change a `query!` macro,
   regenerate the offline cache (next subsection) and commit the resulting
   `.sqlx/*.json` changes.
4. Add a test when behavior is non-trivial: either extend
   [`migrate.rs`](../packages/oneclient_db/src/migrate.rs) or the relevant DAO
   test using an in-memory/`TempDir` database.

### 6.5 Regenerating `.sqlx/` data

**The repository does not script or CI-run this step.** No workflow, shell
script, Nix file, or Cargo task invokes `cargo sqlx prepare`, sets
`SQLX_OFFLINE`, or installs `sqlx-cli` (verified by searching
[`.github/`](../.github), [`nix/`](../nix), and the manifests). The committed
cache plus the macro fallback described above are the evidence that the
offline-prepare workflow is used, but the exact maintainer invocation is not
documented in the tree.

The standard SQLx workflow, consistent with the committed layout, is:

```sh
# 1. Install the CLI once (version compatible with sqlx 0.9)
cargo install sqlx-cli --no-default-features --features sqlite

# 2. Point the macros at a local SQLite database. The URL can point at a
#    file; create/migrate it first by running the app or the db tests.
#    Either export it for the shell:
export DATABASE_URL="sqlite:///$(pwd)/dev.db?mode=rwc"
#    ...or uncomment the line in packages/oneclient_db/.env

# 3. Regenerate the workspace cache from the repository root:
cargo sqlx prepare --workspace

# 4. Commit the added/changed/removed files under .sqlx/ together with
#    your query/migration change.
```

Notes:

- `cargo sqlx prepare --workspace` writes the workspace-root `.sqlx/`
  directory that this repository already uses.
- If you prefer not to set `DATABASE_URL` globally, `SQLX_OFFLINE=true` forces
  cache-only compilation; CI effectively builds this way via the committed
  cache even though it never exports the variable.
- Because CI does **not** regenerate or verify the cache, a missing/stale
  `.sqlx` entry fails at compile time for everyone else — include cache
  updates in the same PR as the query change.
- Runtime application code never reads `DATABASE_URL`; it is purely a
  compile-time macro/CLI setting here.

---

## 7. Working on the Freya UI

The GUI is the `oneclient_app` crate, built on **Freya 0.5.4** (git-patched to
a Polyfrost fork revision in the root `[patch.crates-io]` table) with Skia
rendering, `freya-router`, `freya-query`, and `freya-radio`.

### 7.1 The component style actually used

**This codebase does not use the `rsx!` macro or the `#[component]` /
`#[derive(Props)]` syntax.** Searches for `rsx!`, `#[component]`, and
`struct ...Props` in `oneclient_app` return no matches. Instead it uses
Freya's **builder-style elements** (`rect()`, `label()`, `image(...)`, …) and
two component shapes:

1. **A props struct with a manual `Component` implementation.** Props are the
   struct's fields; the struct derives `PartialEq`. From
   [`components/avatar.rs`](../packages/oneclient_app/src/components/avatar.rs):

   ```rust
   #[derive(PartialEq, Clone)]
   pub struct Avatar {
       uuid: String,
       size: f32,
       radius: Option<f32>,
       layout: LayoutData,
   }

   impl Avatar {
       pub fn new(uuid: impl Into<String>) -> Self { /* ... */ }
       pub fn size(mut self, size: f32) -> Self { self.size = size; self }
       pub fn radius(mut self, radius: f32) -> Self { /* ... */ }
   }

   impl Component for Avatar {
       fn render(&self) -> impl IntoElement {
           let (skin_bytes, _is_slim) = use_player_skin(self.uuid.clone());
           // ...
           rect()
               .width(Size::px(self.size))
               .height(Size::px(self.size))
               .corner_radius(radius)
               .child(image(holder) /* ... */)
       }
   }
   ```

2. **Plain functions returning `impl IntoElement`** for stateless pieces. From
   [`components/toggle.rs`](../packages/oneclient_app/src/components/toggle.rs):

   ```rust
   pub fn toggle(value: State<bool>) -> impl IntoElement {
       let mut v = value;
       Switch { value, on_press: (move |()| v.toggle()).into(), disabled: false }
   }
   ```

   Stateful controlled components still use the struct form
   (`ToggleControlled` with `on: bool`, `on_toggle: EventHandler<()>`).

Elements are composed with the builder API: `.child(...)`, `.children(...)`,
`.maybe(condition, |el| ...)`, `.on_press(...)`, `.width(Size::px(..))`,
`.color(...)`, etc. Shared building blocks live in
[`components/`](../packages/oneclient_app/src/components) and are re-exported
from [`components/mod.rs`](../packages/oneclient_app/src/components/mod.rs)
(add new components there). Theming goes through
[`theme/`](../packages/oneclient_app/src/theme) helpers such as
`colors::brand()`, `rounded(..)`, and `text_size(..)` rather than hard-coded
colors.

### 7.2 Routing and screens

Routes are declared in
[`oneclient_app/src/routes.rs`](../packages/oneclient_app/src/routes.rs) with
the router derive and nested layouts:

```rust
#[derive(Routable, Debug, Clone, PartialEq)]
#[rustfmt::skip]
pub enum Route {
    #[layout(RootLayout)]
        #[route("/")]
        Startup {},
        #[layout(OnboardingShell)]
            #[route("/onboarding")]
            OnboardingWelcome {},
            // ...
        #[end_layout]
        #[layout(AppShell)]
            #[route("/app")]
            Home {},
            #[layout(ClusterShell)]
                #[route("/app/clusters/:cluster_id")]
                ClusterOverview { cluster_id: i64 },
                // ...
```

Screens live under
[`src/view/`](../packages/oneclient_app/src/view) (`app/`, `onboarding/`,
`chat/`), shells under [`src/layout/`](../packages/oneclient_app/src/layout).
Navigation uses `RouterContext` (for example
`RouterContext::get().replace(Route::OnboardingTerms {})`).

### 7.3 State management: Radio state, contexts, and queries

There are three complementary mechanisms:

1. **Global application state with Freya Radio.**
   [`state.rs`](../packages/oneclient_app/src/state.rs) defines the single
   `AppState` struct and the `AppChannel` enum of fine-grained channels
   (`Launcher`, `Settings`, `Notifications`, `Game`, `Chat`, `CloudSync`, …).
   Writing through one channel wakes only subscribers of that channel.
   Components read via `use_radio(AppChannel::X)`; convenience selectors live
   in [`hooks/mod.rs`](../packages/oneclient_app/src/hooks/mod.rs), e.g.:

   ```rust
   pub fn use_settings_snapshot() -> SettingsState {
       use_radio(AppChannel::Settings).read().settings.clone()
   }
   pub fn use_dispatch() -> Actions {
       GlobalContexts::get().get_context::<Actions>()
   }
   ```

2. **Actions (mutations).**
   [`hooks/actions.rs`](../packages/oneclient_app/src/hooks/actions.rs) defines
   the cloneable `Actions` handle held in a Freya context. It owns the
   `RadioStation`, a pump channel, and the `EventBus`. UI code calls
   `dispatch.edit_settings(|s| s.some_field = value)`,
   `dispatch.save_settings()`, launch actions, etc. `edit_settings` mutates the
   in-memory core settings, updates the `Settings` radio channel, and persists
   via `save_current_settings_and_apply` (see
   [§8.3](#83-add-a-setting-field)).

3. **Data fetching with Freya Query.** Read-only async data uses
   `freya::query::{QueryCapability, use_query}` in
   [`hooks/queries/`](../packages/oneclient_app/src/hooks/queries). A query
   type implements `QueryCapability` with associated `Keys`, `Ok`, `Err`, and
   an instrumented `run`. Example
   [`hooks/queries/packages.rs`](../packages/oneclient_app/src/hooks/queries/packages.rs):

   ```rust
   pub struct PackageSearchQuery;

   impl QueryCapability for PackageSearchQuery {
       type Ok = Page<ProjectSummary>;
       type Err = LauncherError;
       type Keys = PackageSearchKeys;

       async fn run(&self, keys: &Self::Keys) -> Result<Self::Ok, Self::Err> {
           let state = crate::launcher::state()?;
           let provider = state.services.packages.get(keys.provider)?;
           Ok(provider.search(&SearchFilters { /* ... */ }, &state.services.content()).await?)
       }
   }

   pub fn use_package_search(/* ... */) -> UseQuery<PackageSearchQuery> {
       use_query(Query::new(PackageSearchKeys { /* ... */ }, PackageSearchQuery))
   }
   ```

   Query `run` methods cannot take context, so they reach core through the
   process-global handle in
   [`launcher.rs`](../packages/oneclient_app/src/launcher.rs):

   ```rust
   static LAUNCHER: OnceLock<Arc<LauncherState>> = OnceLock::new();
   pub fn state() -> LauncherResult<Arc<LauncherState>> { /* ... */ }
   ```

### 7.4 How the UI calls core and handles events

- **Direct calls:** event handlers and Actions call into `oneclient_core`
  through `launcher::state()` and use `off_ui`/`off_ui_blocking` when leaving
  the UI executor is needed.
- **Cross-cutting events:** core crates hold an `EventBus`
  ([`oneclient_events/src/bus.rs`](../packages/oneclient_events/src/bus.rs))
  and emit `Event` values (notifications, progress, game stages/logs/crashes,
  chat, signals). At startup
  [`main.rs`](../packages/oneclient_app/src/main.rs) creates the bus and an
  `EventPump` and spawns the pump globally.
- **The pump folds events into Radio state:**
  [`events.rs`](../packages/oneclient_app/src/events.rs) `EventPump::run`
  batches events, then `apply(...)` matches each variant and writes the
  relevant `AppChannel` (for example `Event::Signal(Signal::JavaChanged)` sets
  a flag; `Event::Game(GameEvent::Log { .. })` is coalesced and flushed to the
  `Game` channel every 120 ms). UI components only render state; they do not
  subscribe to the bus directly.
- **Prompts:** core can ask the user a question with `bus.ask(Prompt::new(..))`;
  the pump turns it into `AppState.prompt`, a dialog renders it, and the
  oneshot reply resolves the core future.

### 7.5 Internationalization

- User-visible strings go through `t("oneclient.some.key")` (and `tf!` for
  formatted strings), backed by
  [`lang/en_us.json`](../packages/oneclient_app/lang/en_us.json) — the only
  source language file in the repo.
- Keys are dot-namespaced (`oneclient.settings.launcher.section.general`,
  `fork.wardrobe.*`).
- [`.github/workflows/crowdin.yml`](../.github/workflows/crowdin.yml) uploads
  changed `en_us.json` to Crowdin on pushes to `main` and publishes compiled
  translations on a schedule. Do not hard-code English literals in new UI; add
  a key and use `t(...)`.

### 7.6 UI dev tooling

- The app launches Freya's `MetricsPlugin` and the borderless/titlebar/tray
  plugins in [`main.rs`](../packages/oneclient_app/src/main.rs).
- The GPU resource cache size can be overridden with the
  `ONECLIENT_GPU_CACHE_BYTES` environment variable (default 128 MiB).
- There is no component gallery/Storybook; the fastest feedback loop is
  `cargo run -p oneclient_app` plus the headless `freya-testing` tests.
- Debug builds use the separate `OneClient-dev` data profile, so UI experiments
  do not touch a real install's data (see
  [Configuration & Data](./configuration-and-data.md)).

---

## 8. Common development tasks

### 8.1 Add a new workspace crate

1. **Create the crate directory and manifest**, mirroring an existing leaf
   crate such as `oneclient_events`. Create
   `packages/oneclient_foo/Cargo.toml`:

   ```toml
   [package]
   name = "oneclient_foo"
   description = "One sentence describing the crate"
   version.workspace = true
   license.workspace = true
   edition.workspace = true
   repository.workspace = true
   documentation.workspace = true
   readme.workspace = true
   homepage.workspace = true
   authors.workspace = true

   [lib]
   path = "src/lib.rs"

   [dependencies]
   # oneclient_common.workspace = true
   # tracing.workspace = true
   ```

   Add `packages/oneclient_foo/src/lib.rs` with the crate's modules.
2. **Membership is automatic.** The root workspace uses
   `members = ["packages/*"]` ([`Cargo.toml`](../Cargo.toml)), so no edit to
   the `members` list is needed.
3. **Register the internal path dependency** in the root
   `[workspace.dependencies]` table, alongside the other `oneclient_*` entries:

   ```toml
   oneclient_foo = { path = "./packages/oneclient_foo" }
   ```

   Skip this only for a top-level binary crate that nothing else depends on
   (the precedent is `oneclient_app`, which is absent from that table).
4. **Add third-party dependencies centrally.** Put the pinned version in the
   same `[workspace.dependencies]` table and reference it from the new crate
   with `some-crate.workspace = true`, matching every existing crate.
5. **Consume it** from another crate with
   `oneclient_foo.workspace = true` in that crate's `Cargo.toml`.
6. Build and test: `cargo test -p oneclient_foo`, then a workspace check.

### 8.2 Add a CLI subcommand (`oneclient`)

The CLI has a deliberate **two-enum** design: clap grammar in
[`cli.rs`](../packages/oneclient_cli/src/cli.rs) lowers into the serializable
`Command` enum in [`lib.rs`](../packages/oneclient_cli/src/lib.rs), which is
what runs locally **and** travels over IPC to an already-open app. To add a
subcommand:

1. **Define the clap variant** in `CliCommand` (or an existing subcommand enum
   such as `ClustersCommand`/`Scoped`) in
   [`packages/oneclient_cli/src/cli.rs`](../packages/oneclient_cli/src/cli.rs).
   Doc comments become `--help` text; use `#[arg(...)]` for flags and
   `visible_alias` for aliases. Follow the existing style:

   ```rust
   /// Do the new thing
   NewThing(NewThingArgs),
   ```

2. **Define the lowered command** in the `Command` enum in
   [`packages/oneclient_cli/src/lib.rs`](../packages/oneclient_cli/src/lib.rs)
   (derive `Serialize, Deserialize` already on the enum), with the arguments
   struct in the appropriate `run/<area>.rs` module.
3. **Map it in `CliCommand::lower()`** in `cli.rs`, converting the clap variant
   into the `Command` variant. For cluster-scoped commands, add the variant to
   `Scoped` and its lowering arm; the `with_cluster` helper fills the cluster
   field automatically.
4. **Classify mutation** in `Command::mutates()` in `lib.rs`. Read-only commands
   must be added to the `!matches!(...)` list so the CLI does not send an IPC
   `Refresh` after running
   ([`run/mod.rs`](../packages/oneclient_cli/src/run/mod.rs) calls
   `command.mutates()`).
5. **Implement the handler** in the relevant
   [`src/run/<area>.rs`](../packages/oneclient_cli/src/run) file as an async
   `pub(crate) async fn run(host: Host, state: &Arc<LauncherState>, args: ..., out: &Output) -> anyhow::Result<()>`,
   and add a dispatch arm in `dispatch()` in
   [`run/mod.rs`](../packages/oneclient_cli/src/run/mod.rs):

   ```rust
   Command::NewThing(args) => newthing::run(host, state, args, out).await,
   ```

   Declare the module in `run/mod.rs` if you created a new file.
6. **Add parser tests** to the `#[cfg(test)] mod tests` in `cli.rs` using the
   existing `lower(&[...])` helper, asserting the lowered JSON/shape.
7. Verify help and parsing:

   ```sh
   cargo test -p oneclient_cli
   cargo run -p oneclient_cli --bin oneclient -- new-thing --help
   ```

If the command must also be reachable from the GUI, the app already depends on
`oneclient_cli` and shares the same `Command`/dispatch path over IPC; no
separate protocol is needed.

### 8.3 Add a setting field

Settings are defined once in
[`oneclient_core/src/settings/launcher.rs`](../packages/oneclient_core/src/settings/launcher.rs)
as `LauncherSettings`, serialized to `settings.json`.

1. **Add the field** to the struct. The struct has `#[serde(default)]`, so old
   config files deserialize without the key:

   ```rust
   /// When true, the new behavior is enabled
   pub my_new_option: bool,
   ```

2. **Set its default** in the `Default for LauncherSettings` impl in the same
   file (`my_new_option: false`).
3. **If the meaning of an existing value changes**, bump
   `CURRENT_SETTINGS_VERSION` and add a migration branch in
   `LauncherSettings::migrate()` (the current version is `3`; see the existing
   `< 2` and `< 3` branches). Purely additive fields normally need no version
   bump.
4. **Environment overrides are automatic.** Any key can be overridden with
   `ONECLIENT_SETTING_<UPPER_SNAKE_KEY>`; `env_overrides()` in
   [`settings/store.rs`](../packages/oneclient_core/src/settings/store.rs)
   reads the prefix `ONECLIENT_SETTING_` and parses values as JSON (falling
   back to a plain string). No code needed for a new field.
5. **If the field changes networking**, wire it through
   [`settings/mod.rs`](../packages/oneclient_core/src/settings/mod.rs)
   `net_config(settings)` into
   [`oneclient_net::NetConfig`](../packages/oneclient_net/src/config.rs)
   (and its `with_overrides` if it is a URL/key). The UI save path
   (`Actions::save_settings` / `persist` in `hooks/actions.rs`) calls
   `save_current_settings_and_apply` in `settings/store.rs`, which writes the
   file and pushes the new `NetConfig` into the live `RequestClient` via
   `set_config`.
6. **Add the UI control** in the appropriate settings screen under
   [`oneclient_app/src/view/app/settings/`](../packages/oneclient_app/src/view/app/settings).
   The established pattern (see
   [`launcher.rs`](../packages/oneclient_app/src/view/app/settings/launcher.rs))
   is:
   - read the snapshot with `use_settings_snapshot()`,
   - keep local `use_state` copies for controls that need immediate UI state,
   - call `dispatch.edit_settings(|s| s.my_new_option = value)` (directly, or
     from a `use_side_effect` that syncs local state),
   - use the shared `toggle(...)`, `Button`, `Dropdown`, etc. components and
     add `t("oneclient.settings....")` keys to `lang/en_us.json`.
7. **Optional CLI surface:** add a key to `SettingsCommand` in
   [`run/settings.rs`](../packages/oneclient_cli/src/run/settings.rs) if the
   setting should be scriptable.
8. Add/extend tests in the `#[cfg(test)]` module of `settings/store.rs` or
   `launcher.rs`.

Persistence details (atomic writes, the write mutex, env-override handling)
are in [`store.rs`](../packages/oneclient_core/src/settings/store.rs); the
on-disk format is covered in
[Configuration & Data](./configuration-and-data.md).

### 8.4 Add a network endpoint

HTTP goes through the shared, retry-aware `RequestClient` in
[`oneclient_net`](../packages/oneclient_net/src/service.rs) (semaphore-limited
to 64 in-flight requests, exponential backoff, Retry-After handling,
CurseForge auth injection, consent gating).

1. **Decide where the URL belongs.**
   - Fixed first/third-party base URLs are constants in
     [`oneclient_common/src/constants.rs`](../packages/oneclient_common/src/constants.rs)
     (for example `MODRINTH_API_URL`, `META_URL_BASE`, `PLUS_BACKEND_URL`).
   - User-configurable base URLs/keys belong in
     [`oneclient_net/src/config.rs`](../packages/oneclient_net/src/config.rs)
     `NetConfig` + `with_overrides`, fed from settings (see [§8.3](#83-add-a-setting-field)).
2. **For a provider API call**, add a method to the relevant provider under
   [`oneclient_content/src/packages/provider/`](../packages/oneclient_content/src/packages/provider)
   (or a new provider implementing the `PackageProvider` trait). The Modrinth
   provider shows the house pattern
   ([`modrinth.rs`](../packages/oneclient_content/src/packages/provider/modrinth.rs)):

   ```rust
   fn v2(path: &str) -> String { format!("{MODRINTH_API_URL}/v2{path}") }

   async fn fetch_json<T: DeserializeOwned>(
       client: &RequestClient,
       method: Method,
       url: impl reqwest::IntoUrl,
       body: Option<serde_json::Value>,
   ) -> Result<T, RequestError> {
       fetch_json_with_headers(client, method, url, body,
           &client.config().modrinth_headers()).await
   }
   ```

   Build the URL with `url::Url::parse` + `query_pairs_mut`, declare private
   `#[derive(Deserialize)]` response structs, and call the client's `send`
   path. Instrument the function with
   `#[tracing::instrument(level = "debug", skip_all)]` if it is part of a
   chain.
3. **For a generic authenticated JSON endpoint** outside package providers,
   follow the same `RequestClient` usage in the relevant feature crate (for
   example `oneclient_polyplus/src/api.rs` or `oneclient_core/src/changelog.rs`).
   Do not construct a new `reqwest::Client`; reuse the injected
   `RequestClient` so timeouts, retries, proxy/system-proxy settings, consent
   checks, and config hot-reload keep working.
4. **Respect consent gating:** URLs blocked while the terms/privacy policy is
   declined are centralized in
   [`oneclient_common/src/consent.rs`](../packages/oneclient_common/src/consent.rs).
   If the new endpoint must be gated, add its host/path there (with a test).
5. **Surface data to the UI** through a query in
   [`hooks/queries/`](../packages/oneclient_app/src/hooks/queries) (read-only)
   or an Action (mutating), as described in [§7.3](#73-state-management-radio-state-contexts-and-queries).
6. Add tests against a loopback server using the
   [`tests/common/mod.rs`](../packages/oneclient_core/tests/common/mod.rs)
   `serve` helper or the existing `RequestClient` test module in
   [`net/src/service.rs`](../packages/oneclient_net/src/service.rs).

### 8.5 Add an event

Events flow in one direction: **core → `EventBus` → app `EventPump` →
`AppState`/Radio channels → components**.

1. **Define the payload** in
   [`oneclient_events/src/event.rs`](../packages/oneclient_events/src/event.rs).
   Add a variant to the top-level `Event` enum (or to a sub-enum such as
   `Signal`, `GameEvent`, `ChatEvent`, `ProgressEvent`):

   ```rust
   pub enum Signal {
       ClustersChanged,
       JavaChanged,
       SyncComplete,
       MyThingHappened { cluster_id: i64 },
   }
   ```

   Add an `impl From<MyEvent> for Event` if you created a new sub-enum payload
   (the file has one `From` impl per payload type).
2. **Optionally add an `EventBus` helper** in
   [`bus.rs`](../packages/oneclient_events/src/bus.rs) next to `signal`,
   `game_stage`, `notify`, etc. For a simple variant, call
   `bus.emit(Event::Signal(Signal::MyThingHappened { .. }))` directly; `emit`
   logs and drops the event if the bus is closed rather than panicking.
3. **Emit from core** where the state change occurs. Subsystems already
   receive an `EventBus` (part of `LauncherServices`). For request/response
   interactions that need an answer, use `bus.ask(Prompt::new(...))` instead
   of a fire-and-forget event.
4. **Fold it into UI state** in
   [`oneclient_app/src/events.rs`](../packages/oneclient_app/src/events.rs)
   `EventPump::apply` (and, if needed, the `Folded` struct / `reconcile`).
   Match the new variant and update state through the appropriate channel:

   ```rust
   Event::Signal(Signal::MyThingHappened { cluster_id }) => {
       let mut guard = self.station.write_channel(AppChannel::Game);
       guard.game.some_field = cluster_id;
   }
   ```

   If the data is new, add the field to `AppState` (or the relevant sub-state
   struct) in [`state.rs`](../packages/oneclient_app/src/state.rs), and add an
   `AppChannel` variant only if subscribers need a distinct wake-up scope.
5. **Expose a selector** in
   [`hooks/mod.rs`](../packages/oneclient_app/src/hooks/mod.rs) (for example
   `use_my_thing()`) using `use_radio(AppChannel::X)`, and consume it in the
   component.
6. **Add tests:** bus-level behavior in
   [`oneclient_events/src/bus.rs`](../packages/oneclient_events/src/bus.rs)
   tests; folding behavior in the `#[cfg(test)]` module of
   [`events.rs`](../packages/oneclient_app/src/events.rs).

> The top-level `Event` enum deliberately carries every event on **one
> channel** so ordering between a progress update and the notification that
> follows it is preserved (see the doc comment on `Event`). Do not split it
> into multiple buses without a strong reason.

### 8.6 Add a database table or query

Use [§6.4](#64-adding-a-migration) for the migration, then add
`models/<table>.rs` (row structs) and `dao/<table>.rs` (async functions taking
`&SqlitePool`), register the modules in `models/mod.rs` and `dao/mod.rs`, use
the `sqlx::query*!` macros, and regenerate `.sqlx/`
([§6.5](#65-regenerating-sqlx-data)).

### 8.7 Add a UI component or screen

- **Reusable component:** create
  `packages/oneclient_app/src/components/my_widget.rs` using the struct +
  `Component` pattern ([§7.1](#71-the-component-style-actually-used)), export
  it from `components/mod.rs`, add a `freya-testing` test module in the same
  file.
- **New screen:** create the view under `src/view/app/...`, add the route
  variant + layout nesting in `routes.rs`, and add any needed state/query.
- Put strings in `lang/en_us.json` and reference them with `t(...)`.

---

## 9. Changesets

### 9.1 When a changeset is required

[`CONTRIBUTING.md` § Pull Request](../CONTRIBUTING.md) and the
[Changeset Check workflow](../.github/workflows/changeset_check.yml) require a
new file under [`.changeset/`](../.changeset) for **user-facing changes**.
Internal-only work (CI tweaks, refactors with no behavior change, docs) can be
exempted by a maintainer adding the **`no changeset`** label to the PR.

The gate is purely file-based. It fails unless the PR diff **adds** at least
one `.changeset/*.md` file relative to the base branch:

```bash
git diff --name-only --diff-filter=A "origin/$BASE_REF...HEAD" -- '.changeset/*.md'
```

### 9.2 File format

A changeset is Markdown with YAML front matter containing a single `default`
bump level, followed by an `# Heading` that becomes the release-note line.
Real examples:

```markdown
---
default: patch
---

# Fixed the thing players noticed
```

```markdown
---
default: minor
---

# Added offline wardrobe with local skins, capes and outfits ...
```

- `patch` — fixes (the most common; all but one of the eight files present at
  writing use `patch`).
- `minor` — new features (for example
  [`offline_wardrobe_local_skins.md`](../.changeset/offline_wardrobe_local_skins.md)).
- `major` — breaking changes (documented in CONTRIBUTING; no current file uses
  it).
- The filename is arbitrary but should be descriptive snake_case, matching the
  existing files (`mod_link_failed.md`, `litematica_support.md`, …).

### 9.3 How to create one

Either let Knope generate the file:

```sh
cargo install knope --locked   # CI pins knope 0.23.0; any recent 0.2x works for authoring
knope document-change
```

(the `document-change` workflow in [`knope.toml`](../knope.toml) runs
`CreateChangeFile`), or create `.changeset/<your_name>.md` by hand with the
format above. The heading is the line maintainers and players read in
[`CHANGELOG.md`](../CHANGELOG.md), so write it as a user-visible sentence in
the imperative/past style of the existing entries.

### 9.4 What happens to it

At release time the **OneClient Release Build** workflow runs
`knope prepare-release`, which consumes every `.changeset/*.md`, bumps the
single workspace version in the root `Cargo.toml`, updates `Cargo.lock` and
`CHANGELOG.md`, and commits `chore: release <version>`. The generated
changelog entry becomes the GitHub release body and feeds the launcher's
changelog UI.

**The full versioning, Knope configuration, tag scheme
(`oneclient-<version>`), changelog publication, and release runbook are in
[Build & Release §11](./build-and-release.md#11-versioning-changesets-and-changelogs)
and the sections that follow it.**

---

## 10. Pre-PR checklist and what CI actually checks

### 10.1 The honest CI picture

Two workflows run on `pull_request` (verified by searching every workflow in
[`.github/workflows/`](../.github/workflows)):

1. **`Tests`** ([`tests.yml`](../.github/workflows/tests.yml)) — one Ubuntu
   job, concurrency-cancelled on new pushes, with
   `CARGO_PROFILE_DEV_DEBUG=0` and PR cache restore disabled.
2. **`Changeset Check`**
   ([`changeset_check.yml`](../.github/workflows/changeset_check.yml)) — the
   changeset gate.

**No PR workflow runs `cargo fmt`, `cargo clippy`, a workspace build, or the
GUI/CLI builds.** The `clippy` and `rustfmt` components are installed by the
shared setup action but never invoked. The full app and CLI release builds run
only on pushes to `main`/`second` via the **Nightly** workflow and on manual
dispatch via the **Release** workflow. This makes the local checks below more
important than the PR badge alone suggests.

### 10.2 The Tests workflow: exact commands

From [`.github/workflows/tests.yml`](../.github/workflows/tests.yml):

| Step | Exact command | Condition |
| --- | --- | --- |
| Content and database tests | `cargo test --locked --no-fail-fast -p oneclient_content -p oneclient_db` | always |
| Bundle update tests | `cargo test --locked --no-fail-fast -p oneclient_core --test bundle_updates` | `if: ${{ !cancelled() }}` |
| Discord status tests | `cargo test --locked --no-fail-fast -p oneclient_discord` | `if: ${{ !cancelled() }}` |

The job checks out the repo, then uses
[`.github/actions/setup-rust`](../.github/actions/setup-rust/action.yml)
(stable Rust with `cargo, clippy, rustc, rustfmt`; cache restore disabled for
PRs).

### 10.3 Suggested local pre-PR sequence

Run these from the repository root. The first four mirror or exceed what CI
does so that a green PR is not a surprise.

```sh
# 1. Format (no rustfmt config exists; defaults + edition 2024)
cargo fmt

# 2. Lint (CONTRIBUTING asks for this; CI does not run it)
cargo clippy --workspace --all-targets
#    If the workspace-wide invocation is too noisy for your change, at minimum:
#    cargo clippy -p <crate-you-changed> --all-targets

# 3. Run the CI test subset exactly
cargo test --locked --no-fail-fast -p oneclient_content -p oneclient_db
cargo test --locked --no-fail-fast -p oneclient_core --test bundle_updates
cargo test --locked --no-fail-fast -p oneclient_discord

# 4. Run the rest of the workspace tests (CI does not)
cargo test --workspace

# 5. Compile the two binaries PR CI does not build
cargo check -p oneclient_app -p oneclient_cli --all-targets
#    (or: cargo build -p oneclient_app ; cargo build -p oneclient_cli --bin oneclient)

# 6. If you touched SQL queries/migrations, verify the offline cache builds:
#    (unset any live DATABASE_URL so the .sqlx cache is used)
cargo check -p oneclient_db
```

If you changed dependencies, let Cargo update `Cargo.lock` and commit it — CI
uses `--locked`, so an out-of-date lockfile fails the test job before any test
runs.

### 10.4 Submission checklist

- [ ] I read [`CONTRIBUTING.md`](../CONTRIBUTING.md) and the
      [Code of Conduct](../CODE_OF_CONDUCT.md).
- [ ] My branch follows the fork/feature-branch GitHub flow; I chose the PR
      base (`main` vs `second`) deliberately and asked maintainers when unsure.
- [ ] Code is formatted (`cargo fmt`) and Clippy is clean for the changed
      crates (`cargo clippy`), with any targeted `allow`/`expect` justified.
- [ ] I added/updated tests for the change and ran the relevant `cargo test`
      commands, including the CI subset.
- [ ] `cargo check`/build passes for `oneclient_app` and `oneclient_cli`
      (not built by PR CI).
- [ ] SQL changes include a migration and regenerated `.sqlx/` cache entries
      ([§6](#6-database-work-sqlx-and-sqlite)).
- [ ] New UI strings use `t("…")` with keys in `lang/en_us.json`; new
      components follow the manual `Component`/builder pattern.
- [ ] I added a `.changeset/*.md` file for user-facing changes (or a
      maintainer can label the PR `no changeset`).
- [ ] `Cargo.lock` is updated and committed if dependencies changed.
- [ ] The PR description fills every section of the
      [template](../.github/PULL_REQUEST_TEMPLATE.md): Description, Related
      Issue (`Fixes #…`), How to test, Documentation.
- [ ] I linked the related issue and enabled **Allow edits by maintainers**.
- [ ] I will resolve review conversations as I address them.

### 10.5 What happens after the PR

- The **Tests** and **Changeset Check** workflows run on every push to the PR
  (the Tests workflow cancels superseded runs for the same ref).
- Merging to `main` or `second` triggers the unsigned **Nightly** build matrix
  (five platform legs for the app plus five CLI legs) — see
  [Build & Release §10](./build-and-release.md#10-nightly-builds-and-the-nightly-to-release-bridge).
- Releases are cut manually via **OneClient Release Build**
  (`workflow_dispatch`), which consumes changesets, signs installers, and
  publishes the draft release — see
  [Build & Release](./build-and-release.md).

---

## 11. Related documentation

| Document | When to read it |
| --- | --- |
| [Getting Started](./getting-started.md) | First clone, toolchain, native/Python/JDK dependencies, first run, CLI tour, data locations. |
| [Architecture](./architecture.md) | How the app, CLI, IPC, core services, events, and database fit together at runtime. |
| [Crates](./crates.md) | The full 17-crate map, responsibilities, and dependency direction. |
| [Build & Release](./build-and-release.md) | Build profiles, cargo-packager, installers, signing, CI/CD inventory, changeset/release mechanics, runbook. |
| [Configuration & Data](./configuration-and-data.md) | `settings.json` fields, environment overrides, data-directory layout, relocation, logs, and the database file. |
| [FAQ](./faq.md) | Common build, test, runtime, packaging, and migration problems. |

For process questions not answered here, use the
[Polyfrost Discord](https://polyfrost.org/discord) or open a discussion/issue
as described in [§1](#1-before-you-start).
