# Architecture & System Design

This document describes the actual architecture of the **OneClient / OneLauncher**
monorepo at this revision (workspace version `2.16.1`, Rust edition 2024,
`rust-version = "1.97"`). It covers the workspace layout, the real crate
dependency graph, the runtime and concurrency model, the main end-to-end data
flows, persistence, networking, the Freya UI layer, and the extension points.

Every crate, module, path, and mechanism below was taken from files in this
repository. Where the code leaves a detail unspecified, the document says so
rather than guessing.

> **Scope note.** The repository is large — roughly **650 Rust files and
> 235,000 lines** under `packages/` at the time of writing (a plain file/line
> sweep, excluding the workspace `target/` directory). This guide is an
> architectural map, not a line-by-line reference. Crate-by-crate details live
> in [Crates reference](./crates.md), and build/release mechanics in
> [Build & release](./build-and-release.md).

## Table of contents

1. [Overview](#1-overview)
2. [Repository layout and crate inventory](#2-repository-layout-and-crate-inventory)
3. [Layered architecture and composition root](#3-layered-architecture-and-composition-root)
4. [Crate dependency graph (extracted from every `Cargo.toml`)](#4-crate-dependency-graph-extracted-from-every-cargotoml)
5. [Runtime and concurrency model](#5-runtime-and-concurrency-model)
6. [End-to-end data flows](#6-end-to-end-data-flows)
7. [Persistence: SQLite, SQLx migrations and the offline query cache](#7-persistence-sqlite-sqlx-migrations-and-the-offline-query-cache)
8. [Networking and external protocols](#8-networking-and-external-protocols)
9. [UI architecture (Freya)](#9-ui-architecture-freya)
10. [Extensibility points](#10-extensibility-points)
11. [Build, release and distribution at a glance](#11-build-release-and-distribution-at-a-glance)
12. [Design constraints, notes and uncertainties](#12-design-constraints-notes-and-uncertainties)
13. [See also](#13-see-also)

---

## 1. Overview

OneClient is an open-source Minecraft launcher/client: a desktop application
that manages Minecraft instances ("clusters"), accounts, Java runtimes, mods,
modpacks, shaders, worlds, screenshots, logs, sharing, and social features.
The root [`README.md`](../README.md) describes the repository as *"The monorepo
containing the code for OneLauncher, OneClient, and their core backend"*, and
the app package metadata calls it a *"Next-generation open source Minecraft
launcher"* (`packages/oneclient_app/Cargo.toml`).

The system ships **two user-facing binaries** from one workspace:

| Binary | Crate / target | Entry point | Role |
| --- | --- | --- | --- |
| `oneclient_app` (product name **OneClient**) | `oneclient_app` (default binary from `src/main.rs`) | `packages/oneclient_app/src/main.rs` | The Freya native GUI |
| `oneclient` | `oneclient_cli`, explicit `[[bin]] name = "oneclient"` | `packages/oneclient_cli/src/bin/oneclient/main.rs` | Full CLI; also a library the GUI embeds |

A third, internal artifact is the **`oneclient_macro` procedural-macro crate**
(`packages/oneclient_macro`), and **`polyio`** is a shared async filesystem /
archive / hashing utility crate rather than a product.

The main technical choices, all visible in the root
[`Cargo.toml`](../Cargo.toml):

- **Language/toolchain:** Rust edition 2024, minimum Rust 1.97, workspace
  version 2.16.1, license `GPL-3.0-only`, resolver `3`.
- **GUI:** [Freya](https://freyaui.dev) **0.5.4** with the `engine`, `winit`,
  `router`, `remote-asset`, `sdk-tokio`, `query`, `radio`, `borderless`,
  `titlebar`, `tray`, and `metrics` features. Freya itself is **git-patched**
  to a Polyfrost fork (`[patch.crates-io]` in the root `Cargo.toml`, pinned to
  revision `f3226e81…`). Rendering is native Skia/Winit; the 3D player model is
  drawn with `plusrenderer` (git tag `v1.3.2`) on top of `freya-skia-safe`.
- **Async runtime:** Tokio (`1.53.1`, `features = ["full"]`).
- **Database:** SQLx `0.9.0` with SQLite, the Tokio runtime, rustls, derive and
  migrate support.
- **Networking:** `reqwest` `0.13.5` (rustls, HTTP/2, compression, streaming),
  `reqwest-websocket`, and `rustls` with the `ring` provider.
- **Observability:** `tracing` + `tracing-subscriber` (env filter, JSON, ANSI),
  `sentry` / `sentry-tracing` `0.49.3`.
- **Shared metadata schemas:** the external `interfrost` crate (`=1.5.0`)
  supplies Mojang/modded manifest types; `discord-rich-presence` (`=1.1.0`)
  drives Discord IPC.

The workspace targets **Windows (x86_64 and ARM64), macOS (Intel and Apple
Silicon), and Linux (x86_64)**. Packaging formats declared in
`[package.metadata.packager]` are NSIS, `.app`/DMG, DEB and AppImage, with
additional RPM/COPR, Flatpak, AUR and Nix packaging under `distribution/`,
`nix/` and `flake.nix`.

---

## 2. Repository layout and crate inventory

### 2.1 Top-level layout

| Path | Purpose |
| --- | --- |
| `Cargo.toml` | Workspace manifest: members `packages/*`, pinned `[workspace.dependencies]`, release profiles, Freya `[patch]` |
| `Cargo.lock` | Locked dependency graph |
| `packages/` | All 17 workspace crates |
| `.github/workflows/` | Release, nightly, tests, changeset, changelog, AUR/COPR/Flatpak/Nix automation |
| `.github/actions/` | Shared composite actions (`setup-rust`, `install-cargo-tool`) |
| `.changeset/`, `knope.toml` | Changeset files and Knope release/version/changelog configuration |
| `.signpath/` | SignPath artifact-signing configuration for Windows binaries |
| `.sqlx/` | Checked-in SQLx offline query metadata (`query-*.json`, ~120 files) |
| `distribution/` | Installer/packaging assets: `windows/`, `aur/`, `copr/`, `flatpak/`, `offline-skin/`, `downloads.json` |
| `nix/`, `flake.nix` | Nix package (`nix/package.nix`) and flake outputs |
| `docs/` | Project documentation (this file lives here) |
| `README.md`, `CONTRIBUTING.md`, `ATTRIBUTION.md`, `CODE_OF_CONDUCT.md` | Project docs and licensing/attribution |
| `crowdin.yml` | Crowdin translation synchronization configuration |

### 2.2 The crates

The descriptions below are taken verbatim (or near-verbatim) from each crate's
own `[package] description` in its `Cargo.toml`.

| Crate | Description (from its `Cargo.toml`) | Layer |
| --- | --- | --- |
| `oneclient_app` | "OneClient Freya App" — the GUI binary and all UI | Entry / UI |
| `oneclient_cli` | "OneClient command line interface, shared with the app" — CLI binary, command tree, IPC and headless host | Entry / shared command layer |
| `oneclient_core` | "OneClient launcher core" — orchestration, launch, settings, migration, recovery, sync, sharing, analytics | Orchestration |
| `oneclient_auth` | "Microsoft/Xbox/Minecraft authentication and the credentials store" | Domain |
| `oneclient_cluster` | "Cluster records, their settings profiles, and their on-disk files" | Domain |
| `oneclient_content` | "Mod providers, the artifact store, and Polyfrost bundles" | Domain |
| `oneclient_java` | "Locating, probing and installing Java runtimes" | Domain |
| `oneclient_mc` | "Minecraft content: assets, libraries, natives, client jars, launch arguments and player profiles" | Domain |
| `oneclient_polyplus` | "Poly+ playtime reporting" (its code also implements the Poly+ social/chat/party WebSocket client — see §8.4) | Domain / integration |
| `oneclient_protocol` | "The `oneclient://` url scheme, its OS registration and cluster shortcuts" | Domain / OS integration |
| `oneclient_discord` | "Discord rich presence for OneClient" | Integration |
| `oneclient_net` | "OneClient HTTP transport: retries, throttling, ETag caching and verified downloads" | Infrastructure |
| `oneclient_db` | "OneClient SQLx database layer" (SQLite) | Infrastructure |
| `oneclient_events` | "The OneClient event bus: notifications, progress, prompts and signals" | Infrastructure / shared kernel |
| `oneclient_common` | "Shared vocabulary for OneClient: paths, constants, platform and content types" | Foundation |
| `polyio` | "PolyIO-rs" — async file, archive (zip/tar), hashing and temp-file helpers | Foundation |
| `oneclient_macro` | "Macros for OneClient" — a proc-macro crate (`IconNamed` derive behind the `freya` feature) | Code generation |

Each crate follows the conventional `src/lib.rs` + focused modules layout. For
example, `oneclient_core` exposes ~25 top-level modules (`accounts`, `clusters`,
`game`, `install`, `migration`, `recovery`, `relocate`, `settings`, `sharing`,
`sync`, `versions`, `verify`, `bisect`, `storage`, `tos`, …) from
`packages/oneclient_core/src/lib.rs`, while `oneclient_content` is split into
`packages`, `bundles`, and `modpacks` subtrees.

---

## 3. Layered architecture and composition root

### 3.1 Logical layers

Dependencies point **downward only**; the adjacency in §4 is a DAG with the
foundation crates (`oneclient_common`, `polyio`, `oneclient_events`,
`oneclient_db`, `oneclient_macro`) at the bottom.

| Layer | Crates | Responsibility |
| --- | --- | --- |
| **Entry points** | `oneclient_app`, `oneclient_cli` | Process bootstrap, argument parsing, window/event loop or terminal output, IPC ownership |
| **Orchestration / application core** | `oneclient_core` | The composition root (`LauncherState`/`LauncherServices`), use-case orchestration, launch pipeline, startup tasks, migration/recovery |
| **Domain services** | `oneclient_auth`, `oneclient_cluster`, `oneclient_content`, `oneclient_java`, `oneclient_mc`, `oneclient_polyplus`, `oneclient_protocol`, `oneclient_discord` | Business capabilities and external-service clients |
| **Infrastructure** | `oneclient_net`, `oneclient_db`, `oneclient_events` | HTTP transport, persistence, and the in-process event bus |
| **Foundation** | `oneclient_common`, `polyio`, `oneclient_macro` | Shared types/paths/constants, filesystem/archive/hash utilities, compile-time derives |

Two architectural rules are encoded directly in crate-level doc comments:

- `oneclient_events` is explicitly **"a leaf. It must not learn what a Java
  vendor, a package provider or a cluster is"**
  (`packages/oneclient_events/src/lib.rs`). Prompts carry caller-defined values
  through generics, and progress categories carry display labels rather than
  domain types.
- `oneclient_mc` and `oneclient_java` deliberately avoid the database:
  `oneclient_mc` *"works against paths so the download planner is testable on
  its own"* (`packages/oneclient_mc/src/lib.rs`), and `oneclient_java` takes a
  `JavaStore` port rather than a SQLx pool
  (`packages/oneclient_java/src/lib.rs`). The SQL-backed implementation
  (`SqlJavaStore`) lives in `oneclient_core`
  (`packages/oneclient_core/src/java_store.rs`).

### 3.2 The composition root: `LauncherState`

The shared application container is `LauncherState` in
`packages/oneclient_core/src/state.rs`. Its `new(events)` constructor is the
real composition root for **both** frontends:

```rust
// packages/oneclient_core/src/state.rs (structure simplified)
pub struct LauncherServices {
    pub events: EventBus,
    pub requester: RequestClient,
    pub db: DbPool,
    pub packages: PackageProviderRegistry,
    pub prefetches: Arc<Prefetches>,
}

pub struct LauncherState {
    pub services: LauncherServices,
    pub settings: parking_lot::RwLock<LauncherSettings>,
    pub auth: Arc<AuthService>,
    pub java: JavaService,
    pub clusters: ClusterManager,
    pub metadata: tokio::sync::Mutex<MetadataStore>,
    pub bundles: Arc<BundlesManager>,
    pub versions: Arc<VersionsManager>,
    pub images: ImageCacheStore,
    pub games: GameProcessManager,
    pub discord: DiscordRpc,
}
```

Construction order inside `LauncherState::new` is informative
(`packages/oneclient_core/src/state.rs`):

1. Open/migrate the SQLite pool via `oneclient_db::connect(paths::database_file()?)`.
2. Build a default `RequestClient`, then load settings and push the real
   `NetConfig` into it with `requester.set_config(...)` (the client is built
   first because loading settings itself may emit events).
3. Initialize consent state and the Poly+ base URL.
4. Load `AuthService` from `auth.json` + the event bus; seed log censors with
   known account names.
5. Build `JavaService` with the SQL-backed `SqlJavaStore`, the requester and the
   bus.
6. Spawn the Discord RPC worker (`DiscordRpc::spawn(settings.discord_enabled)`).
7. Build `ClusterManager`, the in-memory `MetadataStore`, `BundlesManager`,
   `VersionsManager::from_cache`, `ImageCacheStore`, and
   `GameProcessManager`.

`LauncherServices` also exposes two cheap context factories:

- `services.content()` → a `ContentCtx { db, net, events, providers, prefetches }`
  (`packages/oneclient_content/src/ctx.rs`), and
- `services.mc()` → an `McCtx { net, events }`
  (`packages/oneclient_mc/src/lib.rs`).

### 3.3 How the two frontends host the core

- **GUI:** after the Freya app starts, `packages/oneclient_app/src/events.rs`
  `start_launcher()` calls
  `crate::launcher::install(off_ui(LauncherState::new(events)).await?)`.
  `packages/oneclient_app/src/launcher.rs` stores the `Arc<LauncherState>` in a
  process-global `OnceLock` so Freya query keys (which receive no context) can
  reach it. `off_ui` moves `Send` async work onto Tokio with `tokio::spawn`.
- **Headless CLI:** `packages/oneclient_cli/src/bin/oneclient/headless.rs`
  creates its own bus, spawns a terminal event renderer, constructs
  `LauncherState::new(bus)`, recovers sessions, and calls the same
  `oneclient_cli::run(Host::Headless, state, command, out)` entry point that
  the GUI's IPC handler uses with `Host::Gui`
  (`packages/oneclient_app/src/layout/ipc_commands.rs`).

So the CLI is both a standalone product and the **command/IPC engine embedded
inside the GUI** — which is why `oneclient_app` has a normal dependency on
`oneclient_cli`.

### 3.4 Runtime process view

```mermaid
graph LR
  User([User])
  CLI["oneclient CLI process<br/>clap + terminal output"]
  JVM["Minecraft JVM"]
  GAMELOG["cluster output log file"]

  subgraph APPROC["OneClient GUI process"]
    GUI["oneclient_app<br/>Freya UI thread (Winit + Skia)<br/>router · components · Radio state · EventPump"]
    RT["Tokio multi-thread runtime<br/>core tasks · SQLx pool · reqwest · Poly+ WS · IPC server"]
    PUMP["EventPump (Freya global task)<br/>batches events into Radio state"]
    DCT["discord-rpc std thread"]
  end

  User --> GUI
  User --> CLI
  GUI --> PUMP
  PUMP -->|"writes AppState via RadioStation"| GUI
  RT -->|"EventBus (unbounded mpsc)"| PUMP
  GUI -->|"Actions: spawn_global / tokio"| RT
  RT -->|"std::sync mpsc commands"| DCT
  CLI -->|"named pipe (Windows) / ipc.sock (Unix)"| RT
  RT -->|"tokio::process::Command (detached child)"| JVM
  JVM -->|"stdout + stderr"| GAMELOG
  RT -->|"log tail + crash watch"| GAMELOG
```

---

## 4. Crate dependency graph (extracted from every `Cargo.toml`)

The following graph was produced by reading the `[dependencies]` table of **all
17** `packages/*/Cargo.toml` files and keeping only workspace path crates
(references written as `oneclient_x.workspace = true` or
`oneclient_x = { workspace = true, … }`). Target-specific and `dev-dependencies`
are excluded from the runtime graph and listed separately below.

### 4.1 Exact graph

```mermaid
graph TD
  subgraph G_ENTRY["Entry points"]
    app["oneclient_app"]
    cli["oneclient_cli"]
  end

  subgraph G_CORE["Orchestration"]
    core["oneclient_core"]
  end

  subgraph G_DOMAIN["Domain + integrations"]
    auth["oneclient_auth"]
    cluster["oneclient_cluster"]
    content["oneclient_content"]
    java["oneclient_java"]
    mc["oneclient_mc"]
    polyplus["oneclient_polyplus"]
    protocol["oneclient_protocol"]
    discord["oneclient_discord"]
  end

  subgraph G_INFRA["Infrastructure"]
    net["oneclient_net"]
    db["oneclient_db"]
    events["oneclient_events"]
  end

  subgraph G_FOUND["Foundation"]
    common["oneclient_common"]
    polyio["polyio"]
    macroc["oneclient_macro (proc-macro)"]
  end

  %% oneclient_app
  app --> auth
  app --> cli
  app --> cluster
  app --> common
  app --> content
  app --> events
  app --> java
  app --> mc
  app --> polyplus
  app --> protocol
  app --> net
  app --> core
  app --> db
  app --> macroc
  app --> polyio

  %% oneclient_cli
  cli --> auth
  cli --> cluster
  cli --> common
  cli --> content
  cli --> core
  cli --> db
  cli --> events
  cli --> java
  cli --> protocol
  cli --> polyio

  %% oneclient_core
  core --> auth
  core --> cluster
  core --> common
  core --> content
  core --> db
  core --> discord
  core --> events
  core --> java
  core --> mc
  core --> net
  core --> polyplus
  core --> polyio

  %% oneclient_auth
  auth --> common
  auth --> events
  auth --> net
  auth --> polyio

  %% oneclient_cluster
  cluster --> common
  cluster --> db
  cluster --> net
  cluster --> polyio

  %% oneclient_content
  content --> cluster
  content --> common
  content --> db
  content --> events
  content --> net
  content --> polyio

  %% oneclient_discord
  discord --> common

  %% oneclient_java
  java --> common
  java --> events
  java --> net
  java --> polyio

  %% oneclient_mc
  mc --> common
  mc --> events
  mc --> net
  mc --> polyio

  %% oneclient_net
  net --> common
  net --> events
  net --> polyio

  %% oneclient_polyplus
  polyplus --> auth
  polyplus --> common
  polyplus --> events
  polyplus --> net
  polyplus --> polyio

  %% oneclient_protocol
  protocol --> common
```

### 4.2 Plain-text adjacency fallback

If the diagram does not render, this adjacency list is the same data:

```text
oneclient_app      -> oneclient_auth, oneclient_cli, oneclient_cluster,
                      oneclient_common, oneclient_content, oneclient_core,
                      oneclient_db, oneclient_events, oneclient_java,
                      oneclient_macro (feature "freya"), oneclient_mc,
                      oneclient_net, oneclient_polyplus, oneclient_protocol,
                      polyio
oneclient_cli      -> oneclient_auth, oneclient_cluster, oneclient_common,
                      oneclient_content, oneclient_core, oneclient_db,
                      oneclient_events, oneclient_java, oneclient_protocol,
                      polyio
oneclient_core     -> oneclient_auth, oneclient_cluster, oneclient_common,
                      oneclient_content, oneclient_db, oneclient_discord,
                      oneclient_events, oneclient_java, oneclient_mc,
                      oneclient_net, oneclient_polyplus, polyio
oneclient_auth     -> oneclient_common, oneclient_events, oneclient_net, polyio
oneclient_cluster  -> oneclient_common, oneclient_db, oneclient_net, polyio
oneclient_content  -> oneclient_cluster, oneclient_common, oneclient_db,
                      oneclient_events, oneclient_net, polyio
oneclient_discord  -> oneclient_common
oneclient_java     -> oneclient_common, oneclient_events, oneclient_net, polyio
oneclient_mc       -> oneclient_common, oneclient_events, oneclient_net, polyio
oneclient_net      -> oneclient_common, oneclient_events, polyio
oneclient_polyplus -> oneclient_auth, oneclient_common, oneclient_events,
                      oneclient_net, polyio
oneclient_protocol -> oneclient_common
oneclient_common   -> (no internal path dependencies)
oneclient_db       -> (no internal path dependencies)
oneclient_events   -> (no internal path dependencies)
oneclient_macro    -> (no internal path dependencies; proc-macro crate)
polyio             -> (no internal path dependencies)
```

### 4.3 Graph observations

- **The graph is acyclic.** Every arrow eventually reaches `oneclient_common`,
  `polyio`, `oneclient_events`, `oneclient_db`, or `oneclient_macro`, none of
  which depend on another workspace crate.
- **`oneclient_core` is the widest node** (12 internal deps): it is the
  orchestration layer and the only crate that pulls in `oneclient_discord`.
  Notably it does **not** depend on `oneclient_app`, `oneclient_cli`,
  `oneclient_protocol`, or `oneclient_macro`; the CLI/protocol/macro concerns
  are composed at the entry-crate level.
- **`oneclient_app` is the only consumer of `oneclient_cli` and
  `oneclient_macro`.** It depends on essentially the whole workspace (15
  internal deps), which is expected for a composition/UI binary.
- **`oneclient_db` is a true leaf** despite using SQLx; it knows nothing about
  clusters or content. Cross-entity relational queries are written in its DAO
  layer and consumed by `oneclient_cluster`/`oneclient_content`/`oneclient_core`.
- **`oneclient_protocol` is deliberately tiny** — only `oneclient_common` plus
  OS crates (`windows`, `zbus`, `open`, `percent-encoding`).
- **Dev-only edges** (not shown above): `oneclient_core` and
  `oneclient_content` enable `polyio`'s `testing` feature as a dev-dependency;
  `oneclient_core` also dev-depends on `async-tungstenite`; `oneclient_cluster`
  on `async_zip`; `oneclient_app` on `freya-testing`.
- **Versioning is centralized:** nearly every third-party version is pinned
  with `=x.y.z` in the root `[workspace.dependencies]` and referenced with
  `.workspace = true`; the Freya family is additionally overridden by the root
  `[patch.crates-io]` git revision.

---

## 5. Runtime and concurrency model

### 5.1 Process bootstrap and the Tokio runtime

The GUI entry point is `main()` in
`packages/oneclient_app/src/main.rs`. Its real startup order is:

1. **Install the early crash hook** — `crash_report::install()`
   (`packages/oneclient_app/src/crash_report.rs`) records the current startup
   stage in a global and writes `OneClient-crash.txt` from a panic hook; on
   Windows it also installs a native handler. `crash_report::stage(...)`
   markers bracket the phases below.
2. **Parse the lenient CLI** with `oneclient_cli::parse()` (the same clap
   definition the standalone binary uses).
3. **Build the Tokio runtime** explicitly:
   `Builder::new_multi_thread().enable_all().max_blocking_threads(64)`, with a
   3 MiB worker stack in debug builds, then enter its context.
4. **Adopt the legacy data directory** with
   `oneclient_core::relocate::adopt_legacy_dir()` via `block_on`.
5. **Detect first run** from the absence of `settings.json`, the SQLite file,
   and `settings.json.corrupt`.
6. **Claim single-instance ownership** through
   `oneclient_cli::ipc::claim(&Request::Start(...), …)`. A forwarded request
   exits immediately; the primary instance calls `ipc::listen(listener, true)`;
   `Busy`/`Solo` outcomes continue without a guaranteed endpoint.
7. **Load settings** with `oneclient_core::settings::store::load_settings(None)`
   and initialize consent (`oneclient_common::consent::init`).
8. **Redirect the data root** when `settings.data_dir` is set and no move was
   abandoned (`oneclient_common::paths::set_data_dir`).
9. **Initialize logging** — `logger::init_debug()` when `settings.log_debug`,
   otherwise `logger::init()` (`packages/oneclient_core/src/logger.rs`).
10. **Register the `oneclient://` protocol handler** via
    `oneclient_protocol::register(&exe)` (failures are logged, not fatal).
11. **Initialize Sentry** with
    `oneclient_core::reporting::init(settings.crash_reporting)`.
12. Apply the saved theme and initialize translations, then build the Freya
    `LaunchConfig` (window size/min size, GPU cache limit, the
    `BorderlessPlugin` and `MetricsPlugin`, shader-cache directory, the
    Windows `FramePlugin` workaround, the Linux maximize-on-show plugin, the
    optional tray, and embedded fonts) and call Freya's `launch(config)`.

The standalone CLI binary
(`packages/oneclient_cli/src/bin/oneclient/main.rs`) follows the same shape at
a smaller scale: parse the full clap tree, initialize stderr logging from
`-v`, build a multi-thread Tokio runtime with 64 blocking threads, and
`block_on(dispatch(command))`.

### 5.2 The UI thread, Freya tasks and Tokio

Freya owns the native event loop and the **UI thread**. Radio state is
`!Send`, so UI state writes must happen on that thread. The codebase therefore
uses three distinct execution contexts:

- **Freya component scope** — `spawn(...)` for work tied to a component; Freya
  cancels it when the component unmounts.
- **App-global Freya tasks** — `spawn_global(...)` for work that must outlive
  any one component. The `Actions` implementation states this rule explicitly
  at the top of `packages/oneclient_app/src/hooks/actions.rs`: *"Always
  `spawn_global`, never `spawn` … this work is app-scoped not
  component-scoped."*
- **Tokio tasks** — the core is Tokio-based. `crate::launcher::off_ui`
  (`packages/oneclient_app/src/launcher.rs`) wraps `tokio::spawn` for `Send`
  futures, and `off_ui_blocking` wraps `spawn_blocking`. The core itself uses
  `tokio::spawn` extensively (startup tasks, the game waiter, Poly+ socket,
  download streams, IPC server).

Heavy synchronous filesystem statistics are explicitly moved with
`tokio::task::block_in_place` in the launch path
(`packages/oneclient_core/src/game/launch.rs`), and the runtime allows up to
64 blocking threads.

### 5.3 The event bus (`oneclient_events`)

`EventBus` (`packages/oneclient_events/src/bus.rs`) is a cheap, cloneable
handle around an **unbounded Tokio mpsc sender**; every clone feeds the same
channel. Subsystems receive an `EventReceiver` (or are handed a clone of the
bus) and emit one of five `Event` categories
(`packages/oneclient_events/src/event.rs`):

```rust
pub enum Event {
    Notification(Notification), // Message or interactive PromptRequest
    Progress(ProgressEvent),   // keyed progress updates / grouped sessions
    Game(GameEvent),           // launch stages, logs, failure, crash
    Chat(ChatEvent),           // Poly+ social events
    Signal(Signal),            // coarse change notifications (ClustersChanged, JavaChanged, SyncComplete, …)
}
```

Notable bus capabilities:

- **Fire-and-forget notifications** via `bus.notify("Title").body(…).error().send()`.
- **Keyed progress** via `bus.progress(id, label, current, total)` and
  `finish_progress` / `fail_progress`; repeated updates with the same UUID
  replace the previous one. Grouped progress sessions live in
  `packages/oneclient_events/src/progress.rs`.
- **Request/response prompts** via `bus.ask(Prompt<T>)`: the bus sends a
  `PromptRequest` carrying a `oneshot::Sender<Option<Answer>>`, the UI renders
  choices/folder/selection inputs, and the caller's generic `T` is mapped back
  from the chosen option. Dropping the UI side unblocks the caller with
  `EventError::BusClosed`.
- **Cross-bus launch broadcast:** `watch_launches()` subscribes to a
  process-global `broadcast::channel(64)` of `GameEvent`, used by CLI commands
  executing *inside* the GUI process that do not own the bus receiver.

### 5.4 The `EventPump`: folding events into Radio state

There is exactly one bus consumer in the GUI: `EventPump`
(`packages/oneclient_app/src/events.rs`), created in `OneClientApp::render`
and run with `spawn_global`. It owns:

- the `EventReceiver`,
- a second unbounded channel of `PumpSignal`s from `Actions`,
- the `RadioStation<AppState, AppChannel>`.

Its `run` loop is a `tokio::select!` over:

1. **Event batches** — it drains up to `COALESCE_BUDGET = 1024` pending events
   with `try_recv`, then folds the whole batch in `apply(...)`. Batching exists
   because every Radio write wakes subscribers.
2. **Pump signals** — chat jobs, invite joins, reconcile requests, and
   toast hover-pause/resume.
3. **Timers** — toast expiry and a **120 ms game-log flush**
   (`GAME_LOG_FLUSH`); high-frequency game stdout lines are buffered and
   appended to `GameState.logs` once per flush, trimmed to the user's
   `live_log_lines` setting (default `20_000`).

The pump maps domain events onto per-channel Radio writes
(`AppChannel::Game`, `Chat`, `ChatPresence`, `Notifications`,
`MicrosoftLogin`, `StorageScan`, …). Coarse signals trigger query
invalidation (clusters, Java, auth, chat roster) through the hooks layer.
Window focus is raised on a detected crash, and tray/game-following state is
updated from launch stages.

### 5.5 UI state: Radio + Actions + Queries

- **`AppState`** (`packages/oneclient_app/src/state.rs`) is the single UI state
  tree (launcher status, settings snapshot, notifications/inbox/prompts,
  `GameState`, chat, installs, relocation, cloud sync, shares, …).
- **`AppChannel`** is an 18-variant Radio channel enum. Writing through one
  channel wakes only components subscribed to that channel, rather than
  cloning the whole state on every event.
- **`Actions`** (`packages/oneclient_app/src/hooks/actions.rs`) is a cloneable
  command facade holding the station, the pump-signal sender, and the bus.
  Button handlers call synchronous methods (e.g. `launch_cluster`,
  `save_settings`, `request_launch_by_folder`) that perform immediate Radio
  writes/guards and then `spawn_global` async work against the global
  `LauncherState`.
- **Freya Query** is the read path. Query types implement
  `QueryCapability` with an async `run`, for example `ListClustersQuery` in
  `packages/oneclient_app/src/hooks/queries/clusters.rs`:

  ```rust
  impl QueryCapability for ListClustersQuery {
      type Ok = Vec<Cluster>;
      type Err = LauncherError;
      type Keys = ListClustersKeys;
      async fn run(&self, _keys: &Self::Keys) -> Result<Self::Ok, Self::Err> {
          let state = crate::launcher::state()?;
          Ok(state.clusters.list().await?)
      }
  }
  pub fn use_clusters() -> UseQuery<ListClustersQuery> {
      use_query(Query::new(ListClustersKeys, ListClustersQuery))
  }
  ```

  The ~30 query modules under
  `packages/oneclient_app/src/hooks/queries/` cover clusters, Java, auth,
  packages, bundles, logs, screenshots, worlds, storage, versions, wardrobe,
  analytics and more. Mutations and bus signals invalidate caches through
  `QueriesStorage::<Q>::invalidate_all()` and the generated
  `invalidate_*_queries` helpers.

### 5.6 Logging and crash reporting

`oneclient_core/src/logger.rs` builds a `tracing_subscriber::registry()` with:

- a reloadable `EnvFilter` (`RUST_LOG` wins if set; otherwise generated
  directives),
- a stdout layer,
- in release builds, a non-ANSI file layer at
  `logs/<RFC3339 timestamp>.log`,
- a custom in-app console layer (`logger::console`),
- the Sentry tracing layer with a custom event filter.

The directive builder pins the launcher's own 14 targets to the chosen level,
forces noisy dependencies (`hyper`, `reqwest`, `rustls`, `winit`, `zbus`,
`sqlx::query`, …) to `warn`, and tunes Freya/Torin/Ragnarok targets. A
`set_filter` API reloads the filter at runtime without restarting. A panic hook
logs the panic plus a forced backtrace.

Sentry initialization in `packages/oneclient_core/src/reporting.rs` is gated by
**three** conditions: consent not declined, the `crash_reporting` setting
enabled, and — in debug builds — an explicit `ONECLIENT_SENTRY_DSN`. The release
is reported as `oneclient@<CARGO_PKG_VERSION>`, PII sending is disabled, and
events/logs carrying `sentry = false` are dropped by `before_send` /
`before_breadcrumb`. A panic hook flushes the Sentry transport with a 2-second
timeout.

### 5.7 Other execution threads

- **Discord RPC** runs on a dedicated **OS thread named `discord-rpc`** with a
  standard-library `mpsc` command channel, not Tokio
  (`packages/oneclient_discord/src/lib.rs`).
- **The Poly+ session** is a Tokio task owning a WebSocket with its own
  reconnect/backoff state machine
  (`packages/oneclient_polyplus/src/session.rs`).
- **Game log tails** are Tokio tasks spawned per launch
  (`packages/oneclient_core/src/game/tail.rs`).
- **The IPC server** is a Tokio listener integrated with the GUI
  (`ipc::listen` + `ipc::take_inbox`).

---

## 6. End-to-end data flows

### 6.1 Application startup (config → database → logging → Java)

This is the detailed expansion of §5.1, emphasizing where each subsystem comes
up.

1. **Early crash capture.** `main()` calls `crash_report::install()` and stages
   `"starting the async runtime"` / `"finding the data folder"` /
   `"checking for another running launcher"` / `"loading settings"` /
   `"opening the log file"` / `"starting crash reporting"`
   (`packages/oneclient_app/src/main.rs`).
2. **Runtime + legacy relocation.** The Tokio runtime is built and entered;
   `oneclient_core::relocate::adopt_legacy_dir()` moves data out of the old
   per-user local directory when appropriate.
3. **First-run detection.** `needs_location` is true only when there is no
   `settings.json`, no `user_data.db`, and no `settings.json.corrupt`. This
   drives whether the Freya tree starts on `/` → `Startup` → onboarding or
   directly in the app shell (`Route::Startup`, `OnboardingWelcome`, … in
   `packages/oneclient_app/src/routes.rs`).
4. **Single instance + IPC.** `ipc::claim` binds the platform endpoint:
   - Windows: named pipe `\\.\pipe\org.polyfrost.OneClient.ipc` (or
     `…-dev.ipc` in debug) — `packages/oneclient_cli/src/ipc.rs` (`mod imp`
     Windows section).
   - Unix: `paths::ipc_socket()` → `<config>/ipc.sock`
     (`packages/oneclient_cli/src/ipc.rs` Unix section).
   A second launch forwards its `IpcCommand` (`Launch`, `ImportShare`,
   `Focus`, …) and exits.
5. **Settings + consent.** `load_settings` reads and version-migrates
   `settings.json` (`LauncherSettings::migrate`, current version in
   `packages/oneclient_core/src/settings/launcher.rs`), applies
   `ONECLIENT_SETTING_*` environment overrides
   (`packages/oneclient_core/src/settings/store.rs`), and initializes consent.
6. **Logging + Sentry.** The logger writes to stdout, the in-app console, and
   (release) a timestamped file under `logs/`; Sentry starts only if allowed.
7. **Protocol registration.** `oneclient_protocol::register` writes the
   Windows `Software\Classes\oneclient` registry tree
   (`packages/oneclient_protocol/src/register/windows.rs`), installs a
   `oneclient-url-handler.desktop` file on Linux (skipped under Flatpak,
   `packages/oneclient_protocol/src/register/linux.rs`), and is a no-op on
   macOS where the app bundle supplies the scheme metadata
   (`packages/oneclient_protocol/src/register/macos.rs`).
8. **Freya launch.** The window is configured (custom borderless chrome on
   non-macOS, hidden native titlebar on macOS, optional tray) and the Freya
   event loop starts.
9. **In-app async bootstrap.** On first render, `OneClientApp` creates the
   `EventBus`, the `Actions` facade, and the `EventPump`, then — unless
   onboarding is required — calls `events::start_launcher`
   (`packages/oneclient_app/src/events.rs`), which:
   - constructs `LauncherState` (opening/migrating the database, building the
     HTTP client, auth, Java, Discord, clusters, bundles, versions, …),
   - starts network status monitoring and remote translations,
   - pushes localized Discord strings,
   - starts the Poly+ client (`oneclient_polyplus::start`),
   - calls `run_startup_tasks(&state)`.
10. **Background startup tasks.** `run_startup_tasks`
    (`packages/oneclient_core/src/state.rs`) spawns independent Tokio tasks for
    crash-data refresh, image-cache pruning, temp/archive sweeps, trash
    cleanup, undo recovery, disk recovery reconstruction, game-session
    recovery, dedicated-pack splitting, bisect resumption, and then a joined
    sync of the versions manifest, bundle catalog, and bad-mod lists. It
    provisions clusters from versions/bundles, runs remote migrations,
    garbage-collects unused artifacts, and finally emits
    `Signal::SyncComplete`.
11. **Post-ready UI work.** Back in `start_launcher`, the UI flips the launcher
    state to ready/fetching, loads settings into Radio state, invalidates
    profile queries, checks for updates, syncs bundles, starts cloud sync,
    checks sessions, and offers the managed Microsoft Java install.

### 6.2 Launching a Minecraft instance

This is the central flow. It crosses the UI, the command facade, the core
orchestrator, domain crates, the event bus, and the OS process boundary.

**Stage A — UI intent and guards**

1. A cluster's Play control calls `Actions::launch_cluster(cluster_id)`
   (`packages/oneclient_app/src/hooks/actions.rs`).
2. `launch_with` checks busy/update state, optimistically claims the launch in
   `GameState.begin_launch`, takes a process-wide `LaunchClaim`, and
   `spawn_global`s the async free function `launch(actions, id, extra_jvm)`.
3. `launch` resolves the account:
   `state.auth.default_account()`, then
   `account_prompt::choose_before_launch` (which can ask the user to pick an
   account), then `AuthService::account_for_launch(id)` to obtain a fresh,
   launch-ready `MinecraftAccount` (token refresh happens inside
   `packages/oneclient_auth/src/service.rs`).
4. Pre-launch side effects run: managed-Java offer, cloud sync
   (`sync_before_launch`), share-update check, bad-mod list refresh, the
   pre-launch update check (`run_update_checks`), and optional-mod resolution
   prompts.
5. The actual core call is moved off the UI executor with `off_ui`:

   ```rust
   oneclient_core::launch_cluster_or_repair(
       &state, cluster_id, &account, true,
       extra_jvm_arg.as_deref(), check.bundle_budget, &REPAIR_TEXT,
   ).await
   ```

**Stage B — core launch pipeline** (`packages/oneclient_core/src/game/launch.rs`)

6. `launch_cluster_or_repair` calls `launch_cluster_with`; if the error
   indicates missing files it runs `verify_cluster_files` (hash re-check +
   re-download) and retries **once**.
7. `launch_cluster_with` refuses an already-active cluster, then enters
   `start(...)`.
8. `start` emits `LaunchStage::Checking`, acquires the global launch slot
   semaphore (a second concurrent preparation waits at `LaunchStage::Waiting`),
   and checks reset/bisect locks and unfinished resets.
9. It loads the `Cluster` via `state.clusters.get(id)`, validates shared-folder
   state, resolves the game directory (`cluster.game_dir()`), and claims the
   directory in `GameProcessManager` (preventing two games materializing into
   one shared `.minecraft`). It records `mark_played`.
10. A `GroupedProgressSession` is started for the UI progress tree.
11. **Bundle/loader preparation:** applies any bundle Java override, and if the
    cluster is not `ClusterStage::Ready`, calls
    `clusters::prepare_cluster_locked`
    (`packages/oneclient_core/src/clusters/prepare.rs`) which downloads the
    Minecraft version metadata/client, libraries, assets and natives through
    `oneclient_mc`, and resolves the mod loader. Bundle content is installed
    with a time budget (`install_cluster_bundles`), and the loader may be
    auto-updated.
12. **Settings resolution:** global + cluster profile settings are merged by
    `ClusterManager::resolve_settings` into a `GameSettingsProfile` (memory,
    resolution, JVM/game args, hooks, GPU choice, copy-vs-link mods, …).
13. **Metadata resolution:** under the `MetadataStore` mutex it resolves the
    vanilla version (`resolve_minecraft_version`), the loader version
    (`get_loader_version`), and the full `VersionInfo`
    (`download_version_info`).
14. **Java resolution:** the effective required major version is computed
    (`effective_java_major`); a profile-pinned runtime is validated for
    architecture and minimum floor, otherwise `JavaService::prepare(major, …)`
    locates or downloads a compatible JDK/JRE
    (`packages/oneclient_java/src/lib.rs`). Legacy macOS Java checks run too.
15. **File verification:** `game_files_missing` stats libraries/assets; if
    anything is missing the stage becomes `Downloading` and
    `oneclient_mc::download_minecraft` repairs it.
16. **Content materialization:** `game::materialize_content`
    (`packages/oneclient_core/src/game/shared_dir.rs`) links or copies
    artifacts from the content-addressed store into the cluster/shared mods
    folder, respecting bundle ownership and the profile's copy/link policy.
    Legacy resources are copied, Fabric/Ornithe stale remapped jars are
    dropped, and logs are linked for shared directories.
17. **Argument construction** (all in `oneclient_mc`'s `arguments` module,
    re-exported by `oneclient_core::game`):
    - `minecraft_arguments(...)` substitutes auth token, username, UUID,
      version, asset index, game/assets directories, resolution and
      architecture into Mojang's argument template (with legacy
      `minecraftArguments` support);
    - `classpaths(...)` assembles libraries + client jar + optional local-skin
      agent jar;
    - `java_arguments(...)` assembles JVM args, natives path, classpath,
      memory (`-Xmx`), custom JVM args, and major-version-specific flags.
18. **Launch-specific system properties and environment:**
    `-Doneclient.discordDetect=…`, `-Doneclient.bundles=launcher|mod`, the
    `-XX:ErrorFile=…hs_err…` path, optional Linux Wayland args, the local-skin
    `-javaagent` arguments, a Fabric mods-folder redirect when needed, GPU
    selection (`game::gpu::select`), profile environment variables, and
    `POLYPLUS_TOKEN` / `POLYPLUS_TOKEN_PROFILE` from
    `oneclient_polyplus::api::launch_token`.
19. **Process spawn:** stdout/stderr are redirected to a **file** (not a pipe,
    so the game survives launcher pipe lifetime) — the cluster output log,
    prefixed with a launch header containing versions, Java, OS, command line
    and PWD. The child is **detached** (`process_group(0)` on Unix;
    `DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP` on Windows via `detach`).
    `command.spawn()` yields the PID.
20. **Running state:** stage `Running`, PID stored, last account persisted,
    Discord presence set to `Presence::Playing { cluster, mc_version }`, a
    `SessionRecorder` row is written (with PID + process start time for
    recycle-safe identity), and `spawn_log_tail` starts reading the log with a
    `CrashWatch`.
21. **Wait/exit task:** a Tokio task `select!`s on `child.wait()` or a kill
    oneshot. On exit it stops the tail, computes the `Exit` outcome
    (observed/failed/inferred/killed), calls `finalize_session` (playtime,
    crash diagnosis, session row, post-hook), emits `LaunchStage::Exited`,
    removes the process slot, and returns Discord to `Idle` when no games
    remain (`packages/oneclient_core/src/game/launch.rs` around line 1010).

**Stage C — events return to the UI**

22. Every stage/log/crash is emitted on the `EventBus`; the `EventPump` batches
    and folds it into `AppState.game`, the log viewer and status bar update,
    and crash dialogs/diagnosis appear when needed.

The same core path is reachable without the GUI: the CLI `launch` command
(`packages/oneclient_cli/src/run/game.rs`) and the IPC `Launch(folder)` command
ultimately invoke the same orchestration, and a game started by a previous
launcher process is reattached on startup via `game::recover_sessions` /
`game::reattach` (which also restores `Presence::Playing`).

### 6.3 Installing content (provider → verified download → database → linked file)

The content pipeline lives in `oneclient_content` and is shared by the GUI
browser, CLI package commands, modpack installers and bundles.

1. **Discovery.** The UI browser (`packages/oneclient_app/src/view/app/browser/`)
   uses the package queries in
   `packages/oneclient_app/src/hooks/queries/packages.rs`, which call the
   `PackageProviderRegistry`. The registry contains the Modrinth and
   CurseForge implementations of the `PackageProvider` trait
   (`packages/oneclient_content/src/packages/provider/modrinth.rs`,
   `curseforge.rs`, `registry.rs`; trait in `provider/mod.rs`).
2. **Version selection + dependencies.** `packages/dependencies.rs` resolves
   required dependencies and compatibility against the cluster's MC version and
   loader; the UI may prompt for optional dependencies.
3. **Install entry point.** `PackageStore::install_to_cluster` /
   `install_to_cluster_recording_link`
   (`packages/oneclient_content/src/packages/store/mod.rs`) performs a
   compatibility check, then calls `download_and_cache`.
4. **Cache lookup.** `download_version_file`
   (`packages/oneclient_content/src/packages/store/download.rs`) normalizes the
   provider SHA-1 and asks the store whether an intact artifact already exists
   (`cached_version_file` → `cached_copy`). A hit skips the network.
5. **Verified download.** On a miss, `ensure_artifact_file` uses
   `oneclient_net`'s resumable, checksum-verified downloader
   (`packages/oneclient_net/src/download.rs`): ranged multi-part download for
   large files, resume for files over 1 MiB, slow-connection reconnects,
   bounded attempts, and progress events. Bytes are hashed (SHA-1/SHA-256/MD5
   via `polyio` and the workspace crypto crates) before the file is accepted.
6. **Artifact row.** The file is filed under the content-addressed package
   cache (`paths::package_version_dir` / `metadata/packages/...`), and
   `artifact_dao::insert_artifact` writes the `artifacts` table.
7. **Provider metadata.** `record_release` upserts `provider_releases` and
   replaces the release's dependency rows
   (`store_release_dependencies`), which later powers reverse-dependency /
   "what needs this?" queries (`packages/dependents.rs`).
8. **Cluster link row.** `link_artifact_recording_addition` inserts
   `cluster_artifacts` (cluster ↔ hash ↔ file name ↔ enabled ↔ bundle/package
   provenance).
9. **Materialization.** `link::try_link_materialized`
   (`packages/oneclient_content/src/packages/store/link.rs`) creates a hard
   link, symlink/junction, or copy in the cluster's `mods` (or shader/resource
   pack/datapack) folder. If the game is running, the change is deferred to the
   next launch (`LiveSync`).
10. **Old-version replacement + undo.** Other versions of the same project are
    removed unless bundle-owned; the mutation is recorded for the Undo system
    (`packages/store/undo.rs`), and a process-wide
    `PACKAGE_MUTATIONS` read/write lock serializes overlapping installs.
11. **Progress + refresh.** All steps report through a
    `GroupedProgressChild` on the bus; completion emits signals that invalidate
    the cluster-content queries and update the UI.

**Bundles** are a parallel, curated path: `packages/oneclient_content/src/bundles/`
implements a remote bundle catalog, manifests, optional-package resolution,
archive installation (`polymrpack`), update checks and budgets, with their own
DB tables (`bundles`, `cluster_bundle_overrides`, …) and the
`BundlesManager` in core. **Modpacks** (`packages/oneclient_content/src/modpacks/`)
handle `.mrpack`, CurseForge archives, screening, overrides and import.

### 6.4 Discord rich presence

1. `LauncherState::new` calls `DiscordRpc::spawn(settings.discord_enabled)`
   (`packages/oneclient_discord/src/lib.rs`), which starts the `discord-rpc`
   thread and returns a cloneable `DiscordRpc` handle wrapping a
   `std::sync::mpsc::Sender<Command>`.
2. The worker creates a `DiscordIpcClient` with `DISCORD_CLIENT_ID`
   (`packages/oneclient_common/src/constants.rs`), publishes the current
   activity, and services commands (`SetPresence`, `SetStrings`,
   `SetEnabled`, `Shutdown`) on a poll loop. When disconnected it retries with
   a 60-second backoff; when connected it polls liveness every 60 seconds;
   while disabled it wakes only hourly.
3. **Playing:** the launch pipeline calls
   `state.discord.set_presence(Presence::Playing { cluster, mc_version })`
   after spawn (`game/launch.rs`); recovered sessions do the same in
   `game/reattach.rs`.
4. **Idle:** after the last tracked game exits, finalization calls
   `set_presence(Presence::Idle)` (`game/launch.rs` ~line 1018).
5. **Localization:** after translations load,
   `translations::sync_discord_strings()`
   (`packages/oneclient_app/src/translations.rs`) pushes localized
   `RpcStrings` (details/state/button) through `set_strings`; the core re-exports
   `DiscordRpc`, `Presence`, and `RpcStrings` from
   `packages/oneclient_core/src/lib.rs`.
6. Shutdown (`oneclient_core::shutdown`) sends the shutdown command and closes
   the database pool.

### 6.5 Single-instance IPC and CLI-in-GUI execution

The IPC layer (`packages/oneclient_cli/src/ipc.rs`) carries two request
families:

- `Request::Window(IpcCommand)` / `Request::Start(IpcCommand)` — lightweight
  window controls (`Launch`, `ImportShare`, `Focus`, `Close`, `Logs`, `Stop`,
  `Quit`, `Refresh`, `CheckUpdate`, `DeclineTerms`).
- `Request::Run(Command)` — a full CLI command, **version-tagged** with the
  launcher version; a mismatched version is rejected with *"the running
  OneClient is a different version, restart it"*.

When the GUI owns the endpoint, `use_ipc_commands`
(`packages/oneclient_app/src/layout/ipc_commands.rs`) takes the inbox once and
processes it for the lifetime of the process (including while the window is
closed to the tray). Window commands manipulate the router/platform; `Run`
commands are executed by `oneclient_cli::run(Host::Gui, state, command, out)`
against the live `LauncherState`, with replies streamed back over the pipe.
This is how a second `oneclient cluster list` invocation returns data from the
already-running launcher instead of opening a second database.

---

## 7. Persistence: SQLite, SQLx migrations and the offline query cache

### 7.1 Database file and connection

- The database is a single SQLite file, **`user_data.db`**, at
  `paths::database_file()` (`packages/oneclient_common/src/paths.rs`), inside
  the data root.
- `oneclient_db::connect` (`packages/oneclient_db/src/pool.rs`) opens it with
  `mode=rwc` + `create_if_missing`, **WAL journal mode**, and a **30-second
  busy timeout** (chosen because concurrent bundle installs and antivirus
  scans can hold writes), with a pool capped at **4 connections**.
- The pool type is the re-exported `DbPool = SqlitePool`
  (`packages/oneclient_db/src/lib.rs`).

### 7.2 Schema, DAOs and models

`oneclient_db` is organized as:

- `migrations/` — **28 timestamped SQL migrations**
  (`20260525104022_initial_migration.sql` through
  `20261117120000_cluster_bisect_imcs.sql`).
- `models/` — row/record types (`ClusterRow`, `ArtifactRow`, `Bundle`,
  `GameSession`, `JavaRuntime`, `SettingProfile`, bisect tables, …).
- `dao/` — one module per aggregate (`cluster`, `artifact`, `bundle`,
  `cluster_bundle`, `setting_profile`, `java`, `game_session`,
  `package_metadata`, `applied_migration`, …).
- `backup.rs`, `console.rs`, `error.rs`, `migrate.rs`, `pool.rs`.

The initial migration shows the core relational model: `clusters` (with
`setting_profiles` FK), `setting_profiles`, `java_versions`, the
content-addressed `artifacts` table, `provider_releases`, the
`cluster_artifacts` link table, `bundles`, `cluster_bundle_overrides`,
`package_metadata`, and more. Later migrations add bisect state, optional
mods, session process tracking, release-migration waitlists, cluster flags,
graphics settings, and bundle choices.

### 7.3 Migrations and safety

`packages/oneclient_db/src/migrate.rs` runs the embedded migrator
(`sqlx::migrate!()`) with `set_ignore_missing(true)`, which lets an older
build open a database that already contains migrations from a newer build.
Before applying pending migrations it:

1. queries `_sqlx_migrations` to detect pending versions;
2. if any exist, takes a **database snapshot/backup** via `backup::snapshot`
   (pruned to a retained count), logging but not failing if the copy fails;
3. runs migrations with up to **3 attempts** for execution errors.

There is also an explicit `applied_migrations` DAO and a user-facing recovery
subsystem (`oneclient_core::recovery`, CLI `recovery restore|reset`) for
damaged databases.

### 7.4 Compile-time queries and `.sqlx/`

The DAO layer uses compile-time-checked macros such as `sqlx::query!` and
`sqlx::query_as!` (for example
`packages/oneclient_db/src/dao/setting_profile.rs`). Their query metadata is
committed in the root **`.sqlx/`** directory as roughly **120
`query-<hash>.json` files**. This is the SQLx offline cache: it lets normal
builds and the CI test job compile the macros without a live database or
`sqlx-cli` (the sibling `docs/getting-started.md` states this explicitly). The
only `DATABASE_URL` reference in the crate is a commented template at
`packages/oneclient_db/.env.template`; developers changing queries can
uncomment a SQLite URL and regenerate the cache. No `SQLX_OFFLINE` variable is
committed in workflows or `.cargo/config.toml`, so the exact macro resolution
mode in a fresh environment is one of the details not fully specified by
committed configuration (see §12).

### 7.5 Files outside the database

SQLite holds relational state, but much of the launcher's state is files on
disk, all rooted through `oneclient_common::paths`
(`packages/oneclient_common/src/paths.rs`):

| Path (under the data/config root) | Contents |
| --- | --- |
| `settings.json` | `LauncherSettings` (versioned, serde defaults); corrupt file moved to `settings.json.corrupt` |
| `auth.json` | Credentials/account store (`oneclient_auth` persists here) |
| `user_data.db` (+ `-wal`, `-shm`) | SQLite database |
| `logs/` | Launcher log files; per-cluster game output logs live with cluster logs |
| `clusters/<folder_name>/` | Instance directories (mods, config, saves, screenshots, logs, …) |
| `clusters/<folder>/.dedicated_directory` | Marker: cluster uses its own folder as the game directory |
| `shared/<group>/` | Shared game directories for grouped clusters (`.shared_group` marker) |
| `.minecraft/` | Default shared Minecraft directory for non-dedicated clusters |
| `.trash/` | Soft-deleted clusters/content (trash integration) |
| `.import/` | Import staging area |
| `.reset-backups/` | Cluster reset backups |
| `metadata/java/` | Managed Java runtimes |
| `metadata/versions/`, `metadata/libraries/`, `metadata/natives/`, `metadata/assets/` | Mojang/loader game files |
| `metadata/packages/` | Content-addressed package artifact cache |
| `metadata/caches/bundles/`, `metadata/caches/images/`, `metadata/caches/profiles/`, `metadata/caches/translations/` | Bundles, image cache, profiles, downloaded translations |
| `shaders/` | Freya shader cache |
| `ipc.sock`, `ipc.lock` | Unix IPC endpoint/lock (Windows uses a named pipe) |

The default root is the platform data directory plus `Polyfrost/OneClient`
(release) or `Polyfrost/OneClient-dev` (debug) — on Windows that is under
`%APPDATA%` (the paths unit test explicitly asserts the Roaming location). The
legacy local `ProjectDirs` location is detected and adopted by the relocation
subsystem, which can also move the whole data root to a user-chosen folder
with crash-safe staging and an in-app relocation screen
(`packages/oneclient_app/src/view/relocating.rs`).

---

## 8. Networking and external protocols

### 8.1 The shared HTTP client (`oneclient_net`)

`RequestClient` (`packages/oneclient_net/src/service.rs`) wraps two reqwest
clients — a default HTTP/2 client and an HTTP/1-only fallback — built with:

- rustls (`tls_backend_rustls()`, ring crypto provider installed via
  `install_crypto_provider()`),
- connect timeout 10 s, read timeout 30 s, overall timeout 10 min,
- a `OneClient/<version> (<homepage>)` user agent,
- system proxy support and compression (gzip/brotli/deflate).

Cross-cutting behavior:

- **Concurrency cap:** a Tokio `Semaphore` limits in-flight requests to 64.
- **Live configuration:** an `ArcSwap<NetConfig>` lets a settings save change
  API keys/endpoints/concurrency without rebuilding the client or serializing
  requests behind a lock.
- **Retries:** up to 6 throttle retries honoring `Retry-After` (capped at 60 s)
  and up to 3 body attempts, with exponential backoff plus jitter.
- **Consent gate:** requests whose URL is blocked by
  `oneclient_common::consent` fail with `ConsentRequired` before going out.
- **Provider auth:** requests to CurseForge hosts automatically receive the
  `x-api-key` header from `NetConfig` (the built-in public key constant lives
  in `oneclient_common::constants`).
- **Error classification:** `error.rs` classifies failures (offline, timeout,
  HTTP status, …) and builds body snippets for diagnostics.

### 8.2 Caching and verified downloads

- `cache.rs` implements ETag-based conditional caching (`EtagPolicy`,
  `fetch_cached`, `commit_etag`).
- `download.rs` provides `download_verified`, `fetch_bytes_verified`,
  resumable/ranged downloads (4 parts for files ≥ 16 MiB, resume state for
  files ≥ 1 MiB), slow-transfer detection with reconnects, up to 5 download
  attempts, and progress reporting.
- `download_control.rs` is a global registry for **pause/resume/cancel** of
  downloads, surfaced in the UI's blocked-downloads/download manager.
- Hashing uses `polyio`'s checksum streams plus the workspace `sha1`, `sha2`,
  and `md-5` crates.

### 8.3 Upstream services and endpoints

The canonical endpoints are constants in
`packages/oneclient_common/src/constants.rs`:

| Constant | Service |
| --- | --- |
| `MODRINTH_API_URL` / `MODRINTH_CDN_PREFIX` | Modrinth API and CDN |
| `CURSEFORGE_API_URL`, `CURSEFORGE_GAME_ID = 432` | CurseForge |
| `METADATA_API_URL` (`https://meta.polyfrost.org`) | Polyfrost metadata |
| `META_URL_BASE` (`https://data-v2.polyfrost.org`) | Version/artifact data |
| `PLUS_BACKEND_URL` (`https://plus.polyfrost.org`) | Poly+ social/playtime backend |
| `MCLOGS_API_URL` | mclo.gs log upload |
| `CRASH_DATA_URL` | Polyfrost crash-diagnosis dataset |
| `SKYCLIENT_BASE_URL` | Skyclient compatibility data |
| `TOS_URL` / `PRIVACY_URL` | Legal documents |
| `DISCORD_CLIENT_ID`, `MICROSOFT_CLIENT_ID` | OAuth/Discord application IDs |

Settings can override several bases (`custom_api_endpoint`,
`custom_meta_url_base`, `custom_plus_endpoint`, API keys), and the Poly+ base
URL is pushed into the crate from core settings.

### 8.4 WebSockets and Poly+

`oneclient_polyplus` is more than its Cargo description ("Poly+ playtime
reporting") suggests. Its modules (`api`, `session`, `packets`, `party`,
`instances`, `colors`, `models`) implement:

- a reqwest-websocket connection to the Poly+ backend
  (`packages/oneclient_polyplus/src/session.rs`),
- a Mojang session-server join
  (`https://sessionserver.mojang.com/session/minecraft/join`) during login,
- binary/JSON packet types (`packets.rs` with `ClientboundPacket`),
- friends, groups/messages, invites, parties, presence and cosmetics,
- launch tokens injected into the game environment.

The session task pings every 30 s, reconnects with 15 s→5 min exponential
backoff, pauses logins after repeated failures, and restarts when the active
account or social-consent state changes (via `watch` channels). Incoming
packets become `Event::Chat(ChatEvent)` on the bus, which the `EventPump`
folds into `AppState.chat`.

### 8.5 The `oneclient://` protocol

`oneclient_protocol` (`packages/oneclient_protocol/src/lib.rs`) defines:

- the scheme `oneclient` in release and `oneclient-dev` in debug,
- URLs of the form `oneclient://launch/<folder>` with strict percent-decoding
  and path-traversal rejection (`..`, `/`, `\`, encoded variants),
- `parse_launch_url`, `launch_url`, and `launch_folder` (which only accepts a
  single shared-group folder name),
- OS registration (`register/`) and cluster shortcut helpers (`shortcut`).

Share links (`oneclient://share/<code>`) are parsed by the CLI/core sharing
module rather than the protocol crate itself.

### 8.6 Metadata schemas (`interfrost`)

The external `interfrost` crate is the shared schema for Mojang and modded
loader manifests. It is used directly by `oneclient_mc` (version/argument
types), `oneclient_cluster`/core preparation (`VersionInfo`, `ArgumentType`,
loader data), and `oneclient_common` (OS/loader vocabulary). This keeps
manifest parsing consistent across download planning and launch argument
construction.

---

## 9. UI architecture (Freya)

### 9.1 Application tree and routing

The UI crate is `oneclient_app` (`packages/oneclient_app`), with its module
tree declared in `packages/oneclient_app/src/lib.rs` (`components`, `hooks`,
`layout`, `view`, `theme`, `chat`, `platform`, `translations`, `updater`,
`events`, `state`, `routes`, …).

Routing uses `freya_router`'s derive API. The `Route` enum in
`packages/oneclient_app/src/routes.rs` defines nested layouts:

```text
RootLayout
├── /                         Startup
├── /moving                   Relocating
├── OnboardingShell           /onboarding, /location, /terms, /migration,
│                             /language, /account, /preferences,
│                             /bundle-picker, /bundles, /summary
└── AppShell                  /app (Home), /app/clusters
    ├── ClusterShell          /app/clusters/:id/{overview,logs,process,
    │                         screenshots,mods,shaders,textures,worlds,
    │                         datapacks,litematica,settings}
    ├── Browser routes        /app/browser/:cluster/:type[/package/:id]
    ├── Wardrobe, Stats, Debug
    └── SettingsShell         appearance (+theme editor), minecraft, accounts,
                              launcher, java, storage, apis, language,
                              developer, changelog
└── /:..path                  NotFound
```

`router()` creates a `Router::<Route>` starting at `Route::Startup`. Global
(non-component) tasks navigate via `push_from_global_task`, which converts the
route to a string because `RouterContext` is unavailable outside the component
tree.

`RootLayout` (`packages/oneclient_app/src/layout/root_layout.rs`) renders the
`Outlet` plus the app-wide overlay layer: notification center, toasts,
account switcher, control center, every modal/popup (prompts, Java, updates,
bundles, optional mods, modpacks, migration, invites, …), the status bar,
tooltips, splash curtain, animation driver, and the pending-launch driver.

### 9.2 Components, views and hooks

- **`components/`** contains ~60 component modules (89 Rust files including
  submodules): buttons, inputs, dropdowns, context menus, modals/overlays,
  navbar, status bar, toasts, notifications, package rows/cards, charts,
  avatar, markdown, log viewer, color picker, player model, cosmetic bundle,
  and more (`packages/oneclient_app/src/components/mod.rs`).
- **`view/`** contains route screens grouped by area: `app/` (home, clusters,
  cluster detail tabs, browser, wardrobe, settings, analytics), `onboarding/`,
  `chat/`, plus `startup.rs`, `relocating.rs`, `console.rs`, and
  `single_window.rs`.
- **`layout/`** contains the shells (`root_layout`, `app_shell`,
  `cluster_shell`, `settings_shell`, `onboarding_shell`), the animated outlet,
  pending-launch driver, and the IPC command hook.
- **`hooks/`** contains the stateful logic: the `Actions` facade, selection,
  search targets, keyboard shortcuts, sync actions, chat hooks, and the
  `queries/` data layer.

Styling is centralized in `theme/` (`colors.rs`, `mod.rs`) with runtime accent
and theme switching, scale-factor handling, and system dark-mode detection. On
Linux the app spawns a plain thread watching the XDG desktop portal for the
color scheme and forwards changes into Freya state (`main.rs`).

### 9.3 Custom chrome, window controls and tray

- The main window uses **`with_decorations(false)`** on non-macOS and hidden
  native titlebar/buttons with a transparent titlebar on macOS
  (`main_window_config` in `main.rs`).
- The custom min/max/close controls are `window_controls` /
  `window_controls_with` in
  `packages/oneclient_app/src/components/navbar/mod.rs`, which call
  `Platform::get().with_window(...)` to minimize/toggle maximize/close. They
  can be hidden by the `hide_title_bar_buttons` setting.
- Drag regions use Freya's `.window_drag()` on the navbar, startup, relocation
  and chat list surfaces.
- Windows gets a dedicated `platform::frame::FramePlugin`
  (`packages/oneclient_app/src/platform.rs`) controlled by the
  `window_frame_fix` setting; Linux gets a maximize-on-show plugin.
- The **tray** is built by `platform::tray::build` with an Open / Play last /
  Stop / Show logs / Quit menu (plus a macOS app/Help menu bar). Tray events
  are translated into `IpcCommand`s and sent through the same IPC channel
  (`platform::tray::handle`), so tray actions reuse the single command path.
- Closing the main window is intercepted (`with_on_close`) to close the chat
  window and send `IpcCommand::Close`; with `exit_on_close(false)` the app can
  keep running in the background/tray, and `platform::focus_window` reopens the
  window.

### 9.4 Multiple windows

The social/chat feature runs in a **second Freya window**
(`packages/oneclient_app/src/view/chat/window.rs`, with its own
`WindowConfig`, decorations handling and close function), and there is a
separate developer console window (`view/console.rs`). Window IDs are tracked
in thread-locals in `platform.rs` so global tasks can target the main window.

### 9.5 The plusrenderer player model

`packages/oneclient_app/src/components/player_model.rs` is a Freya component
that renders an interactive Minecraft player model with the external
`plusrenderer` crate and raw Skia calls (`freya_engine`/`freya_skia_safe`). It
builds a `plusrenderer::Scene` from skin/cape/cosmetic/animation bytes,
projects it with a camera, and paints vertices/images/effects onto a Skia
canvas inside a Freya canvas element. It supports drag-orbit, wheel zoom,
emotes, nameplates, pets/effects, and local-only skins. Cosmetic assets are
loaded through `components/cosmetic_bundle.rs` (which reads plusrenderer
bundles/manifests), and the wardrobe screen instantiates
`PlayerModel::new(uuid)` (`view/app/wardrobe/parts.rs`). The root
`Cargo.toml` notes that `freya-skia-safe` *"draws the plusrenderer player
model"*.

### 9.6 Internationalization and embedded assets

- Translation keys are accessed through `crate::i18n::t("…")`
  (`packages/oneclient_app/src/i18n.rs`), backed by a swappable in-memory
  table.
- `translations.rs` initializes from cache, then refreshes a manifest and
  per-language JSON from
  `https://translations.r2.polyfrost.org/oneclient/v1`, caching files under
  `metadata/caches/translations`. The module lists 37 supported locales and
  validates language codes; `crowdin.yml` configures the Crowdin project
  workflow.
- Static assets (icons, images, bundled resources) are embedded at compile
  time with `rust-embed` via `AppAssets`
  (`packages/oneclient_app/src/assets.rs`, folder `packages/oneclient_app/assets/`),
  and fonts are loaded into the Freya `LaunchConfig` from `theme::load_fonts`.

### 9.7 Notifications, prompts and overlays

The notification subsystem (`components/notifications.rs`, `components/toasts.rs`,
`notifications.rs` state) renders the inbox, transient toasts with TTL/pause
behavior owned by the `EventPump`, and modal prompts. Because prompts are
generic over the caller's answer type (§5.3), core flows such as update
confirmation, Java download/folder choice, account selection, optional mods,
bundle choices and crash remedies all render through the same overlay
infrastructure (`GenericPromptOverlay` is rendered last in `RootLayout` so
unclaimed prompts still appear).

---

## 10. Extensibility points

The architecture offers several deliberate extension seams:

1. **The event bus (`oneclient_events`).** New cross-cutting events can be
   added to the `Event`/`GameEvent`/`Signal` enums; subsystems emit without
   knowing the UI exists, and new UI surfaces subscribe through the pump/Radio
   channels. Interactive decisions use the type-safe `Prompt<T>` mechanism.
2. **Package providers.** Implement the async `PackageProvider` trait
   (`packages/oneclient_content/src/packages/provider/mod.rs`) for a new mod
   source and register it in `PackageProviderRegistry`; search, versions,
   files, hashing, download, dependency resolution, caching and installation
   are then inherited from the store layer. Modrinth and CurseForge are the
   two reference implementations.
3. **Bundles and modpacks.** The bundle catalog/manifest format
   (`packages/oneclient_content/src/bundles/`) and modpack importers
   (`packages/oneclient_content/src/modpacks/`, including `mrpack` and
   CurseForge screening) allow adding curated content distributions without
   changing the launch pipeline.
4. **The CLI command tree + IPC.** New commands are added to the clap tree in
   `packages/oneclient_cli/src/cli.rs`, lowered to the `Command` enum in
   `packages/oneclient_cli/src/lib.rs`, and implemented under
   `packages/oneclient_cli/src/run/`. They automatically work both headlessly
   and inside the running GUI over version-checked IPC.
5. **The `oneclient://` scheme and shortcuts.** New URL actions can be added
   alongside `launch` (with the same strict folder validation), and cluster
   shortcuts are generated through `oneclient_protocol::shortcut`.
6. **Procedural macros.** `oneclient_macro` currently provides the
   `IconNamed` derive (behind the `freya` feature,
   `packages/oneclient_macro/src/lib.rs` and `src/freya/`); new derives can be
   added to the same proc-macro crate.
7. **Java vendors and runtime resolution.** `oneclient_java::vendors` and the
   `JavaStore` port allow adding JDK sources or alternative persistence
   without touching launch code.
8. **Settings profiles and launch hooks.** Per-cluster/global
   `GameSettingsProfile` fields plus `hook_pre`, `hook_wrapper`, and
   `hook_post` let users (and future features) extend the launch process;
   environment variables and JVM/game argument fields are merged in
   `game/launch.rs`.
9. **Poly+ packet protocol.** New social/party/inventory features extend
   `oneclient_polyplus::packets` and the session loop; events flow to the UI
   through the existing chat event channel.
10. **Theming and localization.** Themes are data-driven
    (`theme/colors.rs`, the theme editor route, `themes/` directory support in
    paths), and translations are remote JSON tables, so both can be extended
    without recompiling the core.

---

## 11. Build, release and distribution at a glance

Although release engineering is covered in
[Build & release](./build-and-release.md), the architecture has direct
packaging consequences:

- **Cargo profiles** in the root `Cargo.toml`: release uses fat LTO,
  `codegen-units = 1`, `opt-level = 3`, `panic = "abort"`, packed split
  debuginfo and stripping; dedicated `release-profiling` and
  `release-fastprofiling` profiles exist. Dev builds optimize the `image`/PNG
  crates because thumbnail decoding is otherwise slow.
- **cargo-packager metadata** in `packages/oneclient_app/Cargo.toml` declares
  the product (`OneClient`, identifier `org.polyfrost.OneClient`), formats
  (`nsis`, `app`, `dmg`, `deb`, `appimage`), icons, macOS entitlements/Info
  plist, DMG background, and custom NSIS sections (wait for the running app to
  exit, remove stale Tauri shortcuts, and check/install the VC++ redistributable).
- **Auto-update** uses `cargo-packager-updater` in both the app
  (`packages/oneclient_app/src/updater.rs`) and CLI
  (`packages/oneclient_cli/src/update.rs`), with update prompts rendered
  through the event-bus prompt system.
- **CI workflows** in `.github/workflows/`:
  - `oneclient_release.yml` — manual release build; signs Windows app and CLI
    binaries through **SignPath** (`.signpath/` configuration) and imports/signs/
    notarizes macOS artifacts with Apple certificates.
  - `oneclient_nightly.yml` — nightly pipeline.
  - `tests.yml` — PR tests for `oneclient_content` + `oneclient_db`, the core
    `bundle_updates` integration test, and `oneclient_discord`.
  - `changeset_check.yml`, `changelog_publish.yml`, `aur_publish.yml`,
    `copr_publish.yml`, `flatpak_publish.yml`, `nix-updater.yml`,
    `publish_nightly_to_release.yml`.
- **Versioning** uses Knope (`knope.toml`) with `.changeset/*.md` files; the
  root `Cargo.toml` is the versioned file and `CHANGELOG.md` the generated
  changelog.
- **Linux distribution** is covered by `distribution/{aur,copr,flatpak}`,
  `nix/package.nix` + `flake.nix`, and the deb/AppImage packager output;
  Windows-specific packaging scripts live in `distribution/windows/`, and the
  offline-skin agent assets in `distribution/offline-skin/`.

---

## 12. Design constraints, notes and uncertainties

**Architectural constraints visible in the code**

- The event bus and common crates are deliberately domain-free so they stay
  reusable and testable.
- The database is SQLite with a small connection pool and WAL; the design
  assumes a single local user and a single writer-heavy workload, with the
  IPC/lock layer preventing two launchers from opening the same data
  directory concurrently.
- Game processes are detached and their output goes to files, so the launcher
  can close/restart without killing the game's stdout pipe; session rows and
  PID start times allow reattachment after a launcher restart.
- Shared game directories and content-addressed artifact links are central to
  disk reuse; this introduces careful locking (`GameProcessManager` dir
  claims, `PACKAGE_MUTATIONS`, cluster write claims) and undo/recovery
  machinery.
- Consent (ToS/privacy decline) is enforced in depth: settings, the network
  layer, Sentry, Poly+, and translations all check consent state.

**Uncertainties / details not fully established from the inspected files**

- The exact mechanism by which the `sqlx::query!` macros resolve the
  committed `.sqlx/` cache in a clean build is not encoded in a committed
  `SQLX_OFFLINE` variable or `.cargo/config.toml` `[env]`; the presence of the
  cache and the statement in `docs/getting-started.md` that offline builds and
  tests need no database indicate it works, but the precise environment
  assumption is not documented in the build files themselves.
- `oneclient_polyplus`'s Cargo description ("Poly+ playtime reporting") is
  narrower than its actual social/chat/party/WebSocket responsibilities; the
  code is authoritative.
- The packager config references `distribution/Info.plist`, but no
  `Info.plist` was present under `distribution/` in this checkout; it may be
  generated or supplied by CI. macOS runtime URL-scheme registration is
  explicitly a no-op in `register/macos.rs`.
- The dependency graph here is the **Cargo manifest** graph (normal
  `[dependencies]`), not a `cargo metadata`/resolved graph; per the task
  constraints no Cargo command was run. Target-specific dependencies were
  inspected but contain no additional workspace path crates.
- Line/file counts are approximate measurements of this working tree and
  drift as the code evolves.

---

## 13. See also

- [Getting started](./getting-started.md) — prerequisites, cloning, first build and run.
- [Crates reference](./crates.md) — detailed per-crate modules and APIs.
- [Development](./development.md) — local workflow, testing, code style and tooling.
- [Build & release](./build-and-release.md) — packaging, signing, CI and release process.
- [Configuration & data](./configuration-and-data.md) — settings, data directories, environment variables and database details.
- [FAQ](./faq.md) — common questions and troubleshooting.
