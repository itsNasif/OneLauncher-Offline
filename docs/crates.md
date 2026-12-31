# Crate Reference

This document is the map of the Rust workspace behind **OneClient / OneLauncher**
(`D:/Behind-Ade/OneLauncher-main`). The repository is a single Cargo workspace
whose members all live under `packages/`. The root `Cargo.toml` is a **virtual
manifest** (`[workspace]` with no `[package]`), using resolver `"3"`, workspace
package metadata of **edition 2024**, **Rust 1.97** (`rust-version`), version
**2.16.1**, and license **GPL-3.0-only**.

The workspace contains **17 crates**: 14 ordinary libraries, one proc-macro
library (`oneclient_macro`), and two library-plus-binary crates
(`oneclient_app` and `oneclient_cli`).
The architecture is deliberately layered:

- **Leaf crates** know nothing about launchers: `oneclient_common`,
  `oneclient_events`, `oneclient_db`, `polyio`, `oneclient_macro`.
- **Transport / platform crates** build on those: `oneclient_net`,
  `oneclient_auth`, `oneclient_java`, `oneclient_mc`, `oneclient_discord`,
  `oneclient_protocol`.
- **Domain crates** hold launcher state: `oneclient_cluster`,
  `oneclient_content`, `oneclient_polyplus`.
- **Composition core**: `oneclient_core` wires every subsystem into
  `LauncherState`.
- **Front ends**: `oneclient_cli` (clap grammar + headless runner + IPC) and
  `oneclient_app` (the Freya desktop GUI, which embeds the CLI command runner).

## Contents

- [Crate summary](#crate-summary)
- [`oneclient_app`](#oneclient_app)
- [`oneclient_auth`](#oneclient_auth)
- [`oneclient_cli`](#oneclient_cli)
- [`oneclient_cluster`](#oneclient_cluster)
- [`oneclient_common`](#oneclient_common)
- [`oneclient_content`](#oneclient_content)
- [`oneclient_core`](#oneclient_core)
- [`oneclient_db`](#oneclient_db)
- [`oneclient_discord`](#oneclient_discord)
- [`oneclient_events`](#oneclient_events)
- [`oneclient_java`](#oneclient_java)
- [`oneclient_macro`](#oneclient_macro)
- [`oneclient_mc`](#oneclient_mc)
- [`oneclient_net`](#oneclient_net)
- [`oneclient_polyplus`](#oneclient_polyplus)
- [`oneclient_protocol`](#oneclient_protocol)
- [`polyio`](#polyio)
- [Binaries and the command-line interface](#binaries-and-the-command-line-interface)
- [Examples and tests](#examples-and-tests)
- [Workspace dependency management](#workspace-dependency-management)
- [See also](#see-also)

## How to read this reference

- The [summary table](#crate-summary) gives the kind, Cargo description, and
  entry points of every crate.
- Each crate then has its own section (`## \`crate_name\``) with its real
  `src/` tree, a module-by-module table, notable dependencies, and the
  workspace crates it actually depends on (taken from its `Cargo.toml`).
- [Binaries and the CLI](#binaries-and-the-command-line-interface) documents
  the two executables and the **actual clap command tree** found in
  `packages/oneclient_cli/src/cli.rs` and `packages/oneclient_cli/src/run/`.
- [Examples and tests](#examples-and-tests) inventories the runnable examples
  and integration tests.
- [Workspace dependency management](#workspace-dependency-management) covers
  pinned versions, profiles, `.cargo/config.toml`, and the Freya/plusrenderer
  git dependencies.

All paths below are relative to the repository root unless stated otherwise.

## Crate summary

| Crate | Kind | Description (Cargo.toml / inferred) | Entry points |
|---|---|---|---|
| `oneclient_app` | **bin + lib** | "OneClient Freya App" — the Freya/Skia desktop GUI, tray, windows, routes, hooks and components | bin `oneclient_app` at `packages/oneclient_app/src/main.rs`; lib at `src/lib.rs`; `build.rs` |
| `oneclient_auth` | lib | "Microsoft/Xbox/Minecraft authentication and the credentials store" | `packages/oneclient_auth/src/lib.rs` |
| `oneclient_cli` | **lib + bin** | "OneClient command line interface, shared with the app" — clap grammar, headless runner, IPC | lib `src/lib.rs`; bin **`oneclient`** at `src/bin/oneclient/main.rs` |
| `oneclient_cluster` | lib | "Cluster records, their settings profiles, and their on-disk files" | `packages/oneclient_cluster/src/lib.rs` |
| `oneclient_common` | lib | "Shared vocabulary for OneClient: paths, constants, platform and content types" | `packages/oneclient_common/src/lib.rs` |
| `oneclient_content` | lib | "Mod providers, the artifact store, and Polyfrost bundles" | `packages/oneclient_content/src/lib.rs` |
| `oneclient_core` | lib | "OneClient launcher core" — composition root, game launch, sync, sharing, migration | `packages/oneclient_core/src/lib.rs` |
| `oneclient_db` | lib | "OneClient SQLx database layer" — pool, migrations, DAOs, models, backups | `packages/oneclient_db/src/lib.rs` |
| `oneclient_discord` | lib | "Discord rich presence for OneClient" | `packages/oneclient_discord/src/lib.rs` |
| `oneclient_events` | lib | "The OneClient event bus: notifications, progress, prompts and signals" | `packages/oneclient_events/src/lib.rs` |
| `oneclient_java` | lib | "Locating, probing and installing Java runtimes" | `packages/oneclient_java/src/lib.rs` |
| `oneclient_macro` | **proc-macro lib** | "Macros for OneClient" — currently the `IconNamed` derive behind the `freya` feature | `packages/oneclient_macro/src/lib.rs` |
| `oneclient_mc` | lib | "Minecraft content: assets, libraries, natives, client jars, launch arguments and player profiles" | `packages/oneclient_mc/src/lib.rs` |
| `oneclient_net` | lib | "OneClient HTTP transport: retries, throttling, ETag caching and verified downloads" | `packages/oneclient_net/src/lib.rs` |
| `oneclient_polyplus` | lib | "Poly+ playtime reporting" (manifest text); in this revision also the Poly+ social/chat/party WebSocket client | `packages/oneclient_polyplus/src/lib.rs` |
| `oneclient_protocol` | lib | "The oneclient:// url scheme, its OS registration and cluster shortcuts" | `packages/oneclient_protocol/src/lib.rs` (no explicit `[lib]` table; auto-detected) |
| `polyio` | lib | "PolyIO-rs" — async file/archive/hash utilities shared by the I/O crates | `packages/polyio/src/lib.rs` |

---

## `oneclient_app`

**Purpose:** The graphical front end. It boots a Freya application, owns the
UI-side `AppState`/radio store, renders the routed interface (onboarding,
clusters, browser, settings, chat, wardrobe), pumps the core `EventBus` into
Freya state, and hosts the IPC listener that lets the `oneclient` CLI drive the
running GUI.

**Kind:** library **and** binary. `Cargo.toml` declares no `[lib]`/`[[bin]]`
tables, so Cargo auto-detects `src/lib.rs` and `src/main.rs`; the resulting
executable is **`oneclient_app`** (confirmed by
`[package.metadata.packager] binaries = [{ path = "oneclient_app", main = true }]`).
`build.rs` uses `winresource` to embed `icons/icon.ico` and version metadata on
Windows.

### Source tree

```text
packages/oneclient_app/
├── Cargo.toml
├── build.rs                         # Windows icon + version resource
├── icons/                           # icon.ico/.icns/.png, tray.png, StoreLogo.png
├── lang/en_us.json                  # embedded base translation table
├── assets/                          # rust-embed folder: fonts, icons, themes, backgrounds
└── src/
    ├── main.rs                      # process entry: runtime, IPC claim, Freya launch()
    ├── lib.rs                       # module list + top-level re-exports
    ├── account_prompt.rs            # account-picker prompt UI state/logic
    ├── assets.rs                    # AppAssets rust-embed wrapper (./assets)
    ├── chat.rs                      # in-app chat state (ChatState), not the chat views
    ├── constants.rs                 # UI constants (window title, app id, releases URL)
    ├── crash_report.rs              # crash handler staging/dialog helpers
    ├── disable.rs                   # package-disable impact flow shared by all UI entries
    ├── essential.rs                 # Essential-mod guard/confirmation state
    ├── events.rs                    # EventPump: core EventBus -> Freya radio AppState
    ├── i18n.rs                      # t()/tf() over embedded en_us.json + active language
    ├── install.rs                   # install/update notification copy assembly
    ├── invite_join.rs               # Poly+ invite -> cluster launch/create flow
    ├── keyboard_shortcuts.rs        # app-wide shortcut handling
    ├── launcher.rs                  # process-global OnceLock<Arc<LauncherState>> for query keys
    ├── loader_update.rs             # loader-update prompt/action glue
    ├── microsoft_java.rs            # auto-install of the Microsoft-bundled Java
    ├── motion.rs                    # AnimationClockDriver honoring the animations setting
    ├── notifications.rs             # notification inbox + pending prompt state
    ├── platform.rs                  # window/tray/fit/frame/macos modules + portal theme watch
    ├── recovery.rs                  # DB snapshot/restore UI actions
    ├── routes.rs                    # Route enum (Freya router) + router()
    ├── state.rs                     # AppState, AppChannel radio channels, UI sub-states
    ├── transfer.rs                  # TransferMeter smoothing for download speeds
    ├── translations.rs              # remote translation manifest fetch + language switching
    ├── ui.rs                        # shared styling helpers (borders, text, theme access)
    ├── updater.rs                   # cargo-packager-updater check/download/install UX
    ├── utils.rs                     # small UI utilities
    ├── components/                  # ~72 reusable components + 4 subdirectories
    ├── hooks/                       # Freya hooks, actions, queries
    ├── layout/                      # route shells (root/app/cluster/settings/onboarding)
    ├── theme/                       # theme/color tokens
    └── view/                        # routed screens (app/, chat/, onboarding/)
```

`src/components/` contains 72 `.rs` files at its root (buttons, toggles,
dropdowns, modals/popups, package rows, player model, markdown renderer,
navbar, lobby widgets, etc.) plus:

- `components/crash_dialog/` — `mod.rs`, `markup.rs`, `mods.rs` (crash report dialog).
- `components/lobby/` — `mod.rs`, `panel.rs`, `widgets.rs`, `dialogs.rs` (Poly+ lobby).
- `components/markdown/` — `mod.rs`, `parse.rs`, `render.rs`, `embed.rs`,
  `embed_card.rs`, `image.rs`, `svg_compat.rs` (markdown + Skia SVG workarounds).
- `components/navbar/` — `mod.rs`, `app_navbar.rs`, `onboarding_navbar.rs`.

`src/hooks/` root: `mod.rs`, `actions.rs` (the `Actions` hub; always
`spawn_global`), `active_cluster.rs`, `chat.rs`, `debounce.rs`,
`hold_countdown.rs`, `overlay_claims.rs`, `search_targets.rs`,
`selection.rs`, `shortcut_actions.rs`, `sync_actions.rs`, `view_state.rs`.

- `hooks/actions/` — `modpacks.rs`, `external_import.rs`, `cloud_sync.rs`,
  `release_migration.rs`, `share.rs`.
- `hooks/queries/` — ~32 query modules (`auth`, `bundles`, `bisect`,
  `changelog`, `clusters`, `cluster_content`, `disable_warnings`,
  `external_launchers`, `folder_watch`, `image`, `import_screening`, `java`,
  `local_skin`, `logs`, `migration`, `mutations`, `package_updates`,
  `packages`, `player_profile`, `screenshots`, `schematics`,
  `settings_profiles`, `skin`, `state`, `storage`, `tos`,
  `versions`, `version_metadata`, `wardrobe`, `worlds`) plus
  `queries/wardrobe/local.rs`.

`src/layout/`: `mod.rs`, `root_layout.rs`, `app_shell.rs`, `cluster_shell.rs`,
`settings_shell.rs`, `onboarding_shell.rs`, `animated_outlet.rs`,
`pending_launch.rs`, `ipc_commands.rs` (forwards incoming IPC commands to
`oneclient_cli::run(Host::Gui, …)`).

`src/theme/`: `mod.rs` (fonts, scale, spacing), `colors.rs` (palette binding).

`src/view/` root: `mod.rs`, `startup.rs`, `single_window.rs`,
`relocating.rs`, `not_found.rs`, `console.rs` (separate log window), plus:

- `view/onboarding/` — `mod.rs`, `welcome.rs`, `location.rs`, `terms.rs`,
  `migration.rs`, `language.rs`, `account.rs`, `preferences.rs`,
  `bundle_picker.rs`, `selection.rs`, `parallax_grid.rs`, `test_support.rs`,
  `summary/{mod,view}.rs`, `bundles/{mod,row}.rs`.
- `view/chat/` — `mod.rs`, `panel.rs`, `window.rs`, `overlay.rs`, `list.rs`,
  `thread.rs`, `people.rs`, `common.rs`.
- `view/app/` — `mod.rs`, `home/`, `clusters/`, `cluster/`, `browser/`,
  `settings/`, `analytics/`, `wardrobe/`, plus `stats.rs`, `debug.rs`.
  - `home/`: `mod.rs`, `index.rs`.
  - `clusters/`: `page.rs`, `mod.rs`, `cluster_picker.rs`, `delete_instance.rs`,
    `reset_instance.rs`, `export_instance.rs`, `export_files.rs`, and
    `instance/` (`mod`, `shell`, `steps`, `rail`, `model`, `create`, `edit`,
    `details`, `data`, `import`, `copy`, `cards`).
  - `cluster/`: `mod.rs`, `overview.rs`, `mods.rs`, `logs.rs`,
    `process_logs.rs`, `screenshots.rs`, `shaders.rs`, `textures.rs`,
    `worlds.rs`, `datapacks.rs`, `litematica.rs`, `cluster_settings.rs`,
    `modpack_settings.rs`, `imported_modpacks.rs`, `folder_list.rs`,
    `bisect.rs`, and `package_manager/{mod,views}.rs`.
  - `browser/`: `mod.rs`, `modpack_prompt.rs`, `world_prompt.rs`,
    `index/` (`mod`, `cards`, `sidebar`, `skeletons`, `override_modal`),
    `package/` (`mod`, `panels`, `sidebar`, `gallery`).
  - `settings/`: `mod.rs`, `accounts.rs`, `appearance.rs`,
    `appearance_picker.rs`, `theme_editor.rs`, `minecraft.rs`,
    `launcher.rs`, `java.rs`, `storage.rs`, `apis.rs`, `language.rs`,
    `developer.rs`, `changelog.rs`, `feedback.rs` (the feedback route is
    commented out in `routes.rs`).
  - `analytics/`: `mod.rs`, `tiles.rs`, `charts.rs`, `servers.rs`.
  - `wardrobe/`: `mod.rs`, `page.rs`, `parts.rs`, `preview.rs`.

### Routes (real `Route` enum in `src/routes.rs`)

`/` startup; `/moving`; onboarding `/onboarding`, `/location`, `/terms`,
`/migration`, `/language`, `/account`, `/preferences`, `/bundle-picker`,
`/bundles`, `/summary`; app `/app` (home), `/app/clusters`,
`/app/clusters/:cluster_id` plus `/logs`, `/process`, `/screenshots`, `/mods`,
`/shaders`, `/textures`, `/worlds`, `/datapacks`, `/litematica`, `/settings`;
`/app/browser/:cluster_id/:package_type` and
`.../package/:package_id`; `/app/wardrobe`; `/app/stats`; `/app/debug`;
settings `/app/settings/{appearance,appearance/theme/:id,minecraft,accounts,launcher,java,storage,apis,language,developer,changelog}`;
catch-all `/:..path` → `NotFound`.

### Notable dependencies

- **UI stack:** `freya` (features `engine`, `winit`, `router`, `remote-asset`,
  `sdk-tokio`, `query`, `radio`, `borderless`, `titlebar`, `tray`, `metrics`),
  `freya-core`, `freya-winit`, `freya-skia-safe =0.104.0`, and
  **`plusrenderer`** (git tag `v1.3.2`) for the 3D player model;
  `freya-testing` as a dev-dependency.
- **App services:** `cargo-packager-updater =0.2.3`, `rust-embed`, `arboard`
  (clipboard images), `image`, `rfd`, `notify` (folder watching), `sysinfo`,
  `sys-locale`, `emojis`, `pulldown-cmark` + `base64` (markdown badges),
  `inventory`, `directories`, `regex`, `uuid`, `bytes`, `chrono`, `tokio`,
  `futures-util`, `tracing`/`tracing-subscriber`, `anyhow`, `serde(_json)`.
- **Platform:** `windows =0.62.2` (DWM, GDI, registry, shell, controls),
  `zbus =5.19.0` on Linux (portal color scheme), `mimalloc =0.1.52` on macOS.
- **Workspace crates:** `oneclient_auth`, `oneclient_cli`,
  `oneclient_cluster`, `oneclient_common`, `oneclient_content`,
  `oneclient_core`, `oneclient_db`, `oneclient_events`, `oneclient_java`,
  `oneclient_mc`, `oneclient_net`, `oneclient_polyplus`, `oneclient_protocol`,
  `polyio`, and `oneclient_macro` with the **`freya`** feature.

### Workspace relationships

This is the top of the runtime graph. It depends directly on 15 workspace
crates (everything except `oneclient_discord`, which it reaches through
`oneclient_core`). It does **not** expose a library API to other crates; the
`lib` target exists so `main.rs` and integration tooling can reuse its modules.
The key cross-front-end bridge is `oneclient_cli`: `main.rs` calls
`oneclient_cli::parse()` and `oneclient_cli::ipc`, while
`layout/ipc_commands.rs` executes forwarded commands via
`oneclient_cli::run(Host::Gui, state, command, out)`.

---

## `oneclient_auth`

**Purpose:** Microsoft/Xbox Live/Minecraft authentication, offline accounts,
and the JSON credentials store. The crate is deliberately free of globals and
of the database: `AuthService` is constructed by the composition layer and
persists to `auth.json` via `CredentialsStore`.

**Kind:** library (`src/lib.rs`, explicit `[lib] path = "src/lib.rs"`).

### Source tree and modules

```text
packages/oneclient_auth/src/
├── lib.rs                # crate docs + re-exports
├── service.rs            # AuthService: login flows, token refresh, account ops
├── msa.rs                # Microsoft OAuth (browser/device-code) + PendingBrowserLogin
├── store.rs              # CredentialsStore: auth.json load/save
├── data.rs               # MinecraftAccount, AccountKind, login session/copy types
├── offline.rs            # offline_account/offline_uuid (MD5 of OfflinePlayer:<name>)
├── online_username.rs    # optional public Mojang username/profile lookup
├── diagnostics.rs        # auth error guidance + sample preview (ported from Modrinth)
└── error.rs              # AuthError, MinecraftAuthError, MinecraftAuthStep
```

| Module | Responsibility |
|---|---|
| `service` | Owns the store, pending browser logins keyed by CSRF state, per-account refresh locks (Microsoft rotates refresh tokens), and renewal backoff. |
| `msa` | Implements the Microsoft/Xbox/Minecraft token exchange and local browser callback. |
| `store` | Serializes credentials to `auth.json`; no SQL. |
| `data` | Account and login DTOs shared with front ends. |
| `offline` | Offline username validation and the spec-correct offline UUID. |
| `online_username` | Read-only Mojang profile lookups that never alter offline identity. |
| `diagnostics` | Maps auth failures to user guidance and diagnostic samples. |
| `error` | Typed error/step enums (`thiserror`). |

### Notable dependencies

`reqwest`, `tokio`, `tokio-util` (cancellation), `base64`, `chrono`, `md-5`
(offline UUIDs), `sha2`, `rand`, `uuid`, `url`, `serde`/`serde_json`,
`thiserror`, `tracing`. Dev: `tokio`.

### Workspace relationships

Depends on `oneclient_common`, `oneclient_events` (login progress events;
`MICROSOFT_LOGIN_PROGRESS` is a stable event id), `oneclient_net`
(`RequestClient`), and `polyio`. Depended on by `oneclient_core`,
`oneclient_cli` (through core types and account commands),
`oneclient_polyplus`, and `oneclient_app`.

---

## `oneclient_cli`

**Purpose:** The shared command grammar and headless command runner. It defines
the serializable `Command` enum that is both executed locally and sent over
IPC, the clap `Cli`/`CliCommand` parser, terminal output, markdown rendering,
the self-updater, and the platform IPC endpoint. The GUI embeds the same
runner for commands forwarded to the open app.

**Kind:** library **plus** the **`oneclient`** binary. The binary is explicit:

```toml
[[bin]]
name = "oneclient"
path = "src/bin/oneclient/main.rs"
```

### Source tree

```text
packages/oneclient_cli/
├── Cargo.toml
├── tests/
│   ├── cli_forwarding.rs     # unix-only: real binary vs stand-in app socket
│   └── ipc_handover.rs       # unix-only: socket ownership/forwarding handover
└── src/
    ├── lib.rs                # Cli parser, Command enum, value enums, path resolution
    ├── cli.rs                # CliCommand clap tree + lower() into Command
    ├── ipc.rs                # Request/Reply, Claim, Listener, platform endpoint
    ├── output.rs             # Output/Reply channels, terminal formatting
    ├── markdown.rs           # terminal markdown rendering (pulldown-cmark)
    ├── update.rs             # shared self-update check/install logic
    ├── bin/oneclient/
    │   ├── main.rs           # process entry: parse, confirm, runtime, dispatch
    │   ├── headless.rs       # builds LauncherState and runs a command without GUI
    │   ├── events.rs         # terminal event rendering for headless runs
    │   └── term.rs           # TTY prompts/confirmation helpers
    └── run/                  # one handler module per Command variant
        ├── mod.rs            # run(Host, state, Command, Output) + dispatch
        ├── about.rs          # terms, changelog, info
        ├── account.rs        # account login/use/refresh/remove
        ├── bisect.rs         # mod-bisect answers
        ├── bundle.rs         # bundle catalog/choice/toggle/update
        ├── cluster.rs        # cluster CRUD, folders, export, settings, migration
        ├── game.rs           # launch/stop/ps + LaunchArgs/StopArgs
        ├── logs.rs           # log list/show/follow/delete/upload
        ├── modpack.rs        # modpack install/add/update/repair/remove
        ├── package.rs        # package browse + in-cluster package management
        ├── settings.rs       # launcher + global game settings
        ├── setup.rs          # first-run setup + import detect/instance/file/run
        ├── share.rs          # share codes, collaborators, cloud sync
        ├── stats.rs          # playtime/session stats
        ├── storage.rs        # storage report/clean/move + DB recovery
        ├── system.rs         # java + versions commands
        └── world.rs          # worlds, datapacks, screenshots
```

### Key modules

| Module | Responsibility |
|---|---|
| `cli` | The user-facing clap grammar (`CliCommand`) and `CliCommand::lower`, which produces the IPC/handler `Command`. |
| `lib` | `Cli` top-level parser (`--launch`, `--share`, hidden URL, `-v`), the serializable `Command` enum, clap value enums (`Loader`, `Provider`, `Kind`, `Sort`, `Side`, `Level`), `Command::resolve_paths` and `Command::mutates`. |
| `ipc` | Version-tagged `Request::Run(Command)`, window `IpcCommand`s, single-instance `claim`/`forward`, and the `Listener` used by both app and headless mode. |
| `run` | The actual command dispatch against `Arc<LauncherState>`; after a mutating command in `Host::Gui` it emits an IPC `Refresh`. |
| `bin/oneclient/main.rs` | Parses with `Cli::parse_full`, resolves relative paths, asks destructive confirmations, builds a multi-threaded Tokio runtime, then forwards to the app or runs headless. |
| `bin/oneclient/headless.rs` | Opens the DB/state via `oneclient_core`, serves IPC, runs the command, prints replies, and shuts core down cleanly. |

### Notable dependencies

`clap` 4.6 (`derive`, `env`, `wrap_help`), `console`, `indicatif`,
`pulldown-cmark`, `cargo-packager-updater =0.2.3`, `directories`, `dunce`,
`chrono`, `serde`/`serde_json`, `sysinfo`, `tokio`/`tokio-util`, `tracing`/
`tracing-subscriber`, `uuid`, `anyhow`. Windows-only `windows-sys` features
for security/authorization and named pipes.

### Workspace relationships

Directly depends on `oneclient_auth`, `oneclient_cluster`,
`oneclient_common`, `oneclient_content`, `oneclient_core`, `oneclient_db`,
`oneclient_events`, `oneclient_java`, `oneclient_protocol`, and `polyio`.
Notably it does **not** depend on `oneclient_net`, `oneclient_mc`,
`oneclient_polyplus`, or `oneclient_discord` directly — those are reached
through `oneclient_core`. It is depended on by `oneclient_app` (which uses its
parser, IPC types, `Reply`, and `run`).

The full command grammar is documented in
[Binaries and the CLI](#binaries-and-the-command-line-interface).

---

## `oneclient_cluster`

**Purpose:** Cluster domain records — a cluster is one Minecraft instance with
its version/loader, settings profile, on-disk folder layout, worlds,
screenshots, logs, schematics, and pack metadata. It owns the SQL-backed
`ClusterManager` and the file operations that belong to a cluster folder.

**Kind:** library.

### Source tree

```text
packages/oneclient_cluster/src/
├── lib.rs                # module list + re-exports
├── cluster.rs            # Cluster model, folder targets, tag encoding, mod-link removal
├── manager.rs            # ClusterManager (SQL CRUD, creation lock, cover thumbnails)
├── options.rs            # CreateClusterOptions, ClusterUpdate
├── profile.rs            # GameSettingsProfile (per-cluster game settings)
├── profiles.rs           # sparse profile resolution over the global baseline
├── stage.rs              # ClusterStage lifecycle enum
├── identity.rs           # InstanceIdentity
├── naming.rs             # folder/name sanitization and uniqueness
├── pack_meta.rs          # local pack metadata (pack.mcmeta-style)
├── error.rs              # ClusterError/ClusterResult
├── logs/
│   ├── mod.rs            # log discovery, LogKind/LogLevel, censor helpers
│   ├── parse.rs          # log line parsing
│   ├── manage.rs         # delete/trim operations
│   ├── mclogs.rs         # mclo.gs upload client
│   └── error.rs          # logs-specific errors
├── worlds/
│   ├── mod.rs            # WorldInfo, level.dat/icon handling, datapack listing
│   └── import.rs         # world-zip import
└── screenshots/
    └── mod.rs            # screenshot listing/loading/thumbnail/delete
```

(`schematics.rs` also exists at `src/schematics.rs` for Litematica/schematic
file listing and add/delete operations.)

### Key modules

| Module | Responsibility |
|---|---|
| `manager` | Transactional cluster CRUD through `oneclient_db::dao`, serialized creation to avoid folder-name races, cover-image downscaling. |
| `cluster` | The `Cluster` row model plus on-disk directory targets and shared-folder link handling. |
| `profiles` / `profile` | Sparse per-cluster game settings; `None` inherits the global profile and `Patch::Clear` restores inheritance. |
| `logs` | Finds game logs and crash reports, parses levels, censors usernames, uploads to `api.mclo.gs`. |
| `worlds` | Enumerates saves, reads `level.dat` and icons, manages datapacks and world-zip import. |
| `screenshots` | Lists/loads screenshots and generates thumbnails. |
| `schematics` | Lists and manages schematic/Litematica files. |
| `pack_meta` | Reads local resource/data pack metadata. |
| `naming` | Safe folder naming and collision handling. |

### Notable dependencies

`oneclient_db` (SQLx models/DAOs), `oneclient_net` (only for mclo.gs uploads
per the crate docs), `polyio`, `tokio`, `sqlx`, `image` (covers/thumbnails),
`reqwest`, `regex`, `trash`, `uuid`, `chrono`, `bytes`, `serde`/`serde_json`,
`serde_repr`, `strum`, `thiserror`, `tracing`. Dev: `async_zip`.

### Workspace relationships

Depends on `oneclient_common`, `oneclient_db`, `oneclient_net`, and `polyio`.
Depended on by `oneclient_content`, `oneclient_core`, `oneclient_cli`, and
`oneclient_app`. The crate docs explicitly note that launch-prep catalog
provisioning and version migrations live in `oneclient_core`, not here.

---

## `oneclient_common`

**Purpose:** The shared vocabulary leaf crate: filesystem paths, compile-time
constants (service URLs, OAuth client IDs), platform/CPU/memory helpers,
domain enums, sparse patches, version parsing, search scoring, and markup
escaping. It must never depend on the database, network stack, or launcher
subsystems.

**Kind:** library.

### Source tree and modules

```text
packages/oneclient_common/src/
├── lib.rs          # re-exports and crate-level leaf-crate rule
├── paths.rs        # data/config dirs, settings.json/user_data.db paths, overrides
├── constants.rs    # URLs, client IDs, Discord ID, Sentry DSN, OS/arch constants
├── domain.rs       # ContentType, GameLoader, ProviderId, Resolution, HashAlgorithm, ...
├── consent.rs      # ToS/privacy consent state and URL blocking
├── cpu.rs          # total_cpu_cores()
├── memory.rs       # total RAM + default memory allocation heuristics
├── os_ext.rs       # OsExt platform helpers
├── process.rs      # process-related helpers
├── patch.rs        # Patch<T> sparse update type
├── version.rs      # ParsedMcVersion/VersionKey parsing and formatting
├── search.rs       # SearchQuery normalization + MatchScore scoring
├── markup.rs       # escape_markup / strip_formatting
└── error.rs        # PathsError/PathsResult
```

### Notable dependencies

`interfrost =1.5.0` (Minecraft/modded metadata vocabulary such as OS and
loader format versions), `directories`, `serde`, `strum`, `sysinfo`,
`thiserror`, `url`.

### Workspace relationships

Depends on **no** other workspace crate. It is the base of the graph and is
used by nearly every crate (auth, cli, cluster, content, core, discord, java,
mc, net, polyplus, protocol, app).

---

## `oneclient_content`

**Purpose:** All installable content logic: Modrinth/CurseForge providers, the
content-addressed artifact store (download, link, GC, undo), dependency
resolution, package metadata cache, bad-mod lists, modpack install/update
(`.mrpack`, CurseForge zips, imported packs), and Polyfrost **bundles**
(curated mod sets with manifests, optional choices, overrides and updates).

**Kind:** library.

### Source tree

```text
packages/oneclient_content/
├── Cargo.toml
├── tests/file_identity.rs        # CurseForge fingerprint tests
└── src/
    ├── lib.rs                    # bundles/modpacks/packages modules + ContentCtx
    ├── ctx.rs                    # ContentCtx { db, net, events, providers, prefetches }
    ├── error.rs                  # ContentError/ContentResult
    ├── packages/
    │   ├── mod.rs                # package subsystem exports
    │   ├── types.rs              # search filters, package/version DTOs
    │   ├── provider/             # registry.rs, modrinth.rs, curseforge.rs, http.rs, mod.rs
    │   ├── store/                # mod.rs, manifest.rs, download.rs, link.rs, gc.rs,
    │   │                         # paths.rs, undo.rs
    │   ├── dependencies.rs       # forward dependency resolution at install time
    │   ├── dependents.rs         # reverse "what needs this?" for disable planning
    │   ├── updates.rs            # browser package update checks/cache
    │   ├── activity.rs           # duplicate artifact activity reconciliation
    │   ├── bad_mods.rs           # known-problem mods + alternatives
    │   ├── bad_modpacks.rs       # known-problem modpacks
    │   ├── fabric_version.rs     # Fabric loader version ordering port
    │   ├── file_identity.rs      # FileIdentity + CurseForge murmur fingerprint
    │   ├── local_manifest.rs     # read jar manifests / bundled mod ids / icons
    │   ├── markdown.rs           # provider markdown normalization
    │   ├── metadata_cache.rs     # cached project/version metadata
    │   ├── release_migration.rs  # release-channel migration planning
    │   └── error.rs
    ├── bundles/
    │   ├── mod.rs                # bundle exports
    │   ├── manager.rs            # BundlesManager catalog state
    │   ├── manifest.rs           # remote BundleManifest schema
    │   ├── types.rs              # Bundle/BundleFile/BundleFileKind/...
    │   ├── install.rs            # install/remove/enable/override artifact operations
    │   ├── updates.rs            # bundle update detection/application
    │   ├── optional.rs           # optional-mod opt-in queue
    │   ├── overrides.rs          # per-cluster bundle overrides
    │   ├── polymrpack.rs         # Polyfrost mrpack variant handling
    │   └── error.rs
    └── modpacks/
        ├── mod.rs                # modpack subsystem exports
        ├── install.rs            # install a modpack into a new cluster
        ├── mrpack.rs             # Modrinth .mrpack parsing
        ├── curseforge.rs         # CurseForge manifest/zip handling
        ├── update.rs             # modpack update detection/application
        ├── checker.rs            # pre-install problem screening
        ├── screen.rs             # screening types/reporting
        ├── duplicates.rs         # duplicate mod detection
        ├── settings.rs           # modpack settings handling
        ├── share.rs              # export/share .mrpack creation
        ├── unlisted.rs           # unlisted-project approval flow
        └── remove.rs             # remove a modpack layer
```

### Key modules

- `packages::provider` — the `PackageProviderRegistry` with Modrinth and
  CurseForge implementations over `oneclient_net`.
- `packages::store` — the global artifact store: content hashing, hard links
  into clusters, garbage collection, and staged undo recovery.
- `packages::dependencies` / `dependents` — install-time resolution vs.
  offline reverse-dependency impact for the UI disable flow.
- `bundles` — curated Polyfrost content; `BundlesManager` is held by
  `LauncherState` and bundle artifacts are tracked in dedicated DB tables.
- `modpacks` — turn provider packs and local archives into clusters.

### Notable dependencies

`oneclient_cluster`, `oneclient_common`, `oneclient_db`,
`oneclient_events`, `oneclient_net`, `polyio`; `async-trait`, `async_zip`,
`futures-lite`/`futures-util`, `tokio`, `reqwest`, `sqlx`, `toml`,
`pulldown-cmark` + `htmd` (HTML↔markdown), `chrono`, `url`, `uuid`,
`serde`/`serde_json`, `thiserror`, `tracing`. Dev: `polyio/testing`.

### Workspace relationships

`ContentCtx` is the shared service bundle (DB pool, HTTP client, event bus,
provider registry, prefetch cache) constructed by
`LauncherServices::content()` in `oneclient_core`. Depended on by
`oneclient_core` and `oneclient_cli`; it itself depends on `oneclient_cluster`
(and the lower crates), but not on `oneclient_core`, keeping the dependency
direction one-way.

---

## `oneclient_core`

**Purpose:** The launcher core and composition root. It constructs
`LauncherState` (database, HTTP client, auth, Java, clusters, bundles,
versions, images, game process manager, Discord RPC), runs startup/recovery
tasks, and implements the actual launcher workflows: game launch and
diagnosis, cluster provisioning, bundle/modpack orchestration, cloud sync,
share codes, third-party launcher migration, version manifests, bisect,
skins, storage relocation, settings, ToS, changelog, crash reporting, and
verification.

**Kind:** library (the largest crate; no binary, but 10 examples and 19
integration test files).

### Source tree (top-level modules)

```text
packages/oneclient_core/src/
├── lib.rs                 # public API surface / re-exports
├── state.rs               # LauncherState + LauncherServices + run_startup_tasks
├── accounts.rs            # account-side workflows (e.g. leave Poly+ party on sign-out)
├── busy.rs                # per-cluster busy/lock guards (ClusterWrite, LaunchClaim)
├── changelog.rs           # fetch_changelog
├── dev.rs                 # debug-only helpers (cfg(debug_assertions))
├── disable_warnings.rs    # remote "disable warnings" list
├── error.rs               # LauncherError/LauncherResult/SentryExclusion
├── install.rs             # InstallText copy contract for front ends
├── java_store.rs          # SqlJavaStore adapter implementing oneclient_java::JavaStore
├── local_skin.rs          # local offline skins + local_skin/{library,catalog}.rs
├── logger.rs              # file/debug logging init
├── recovery.rs            # reconstruct state from disk / DB recovery
├── relocate.rs            # data-folder move + legacy-dir adoption
├── reporting.rs           # Sentry init
├── simulate.rs            # dry-run simulation of artifact changes
├── storage.rs             # disk usage / cleanup
├── tos.rs                 # TermsDocument + fetch_terms
├── verify.rs              # ClusterVerifyReport + verify_cluster_files
├── versions/              # Minecraft/loader version manifests, prefetch, art
├── settings/              # LauncherSettings, store, data_dir, net_config mapping
├── images/                # ImageCacheStore + disk cache
├── bisect/                # binary-search mod conflict finder
├── clusters/              # cluster provisioning, bundles, modpacks, migration, share
├── game/                  # launch pipeline, process tracking, diagnosis, GPU, logs
├── migration/             # v1 migration + third-party launcher import
├── sharing/               # share codes, ledgers, HTTP/local stores
└── sync/                  # cloud sync ledger, settings, HTTP/local stores
```

### Directory modules

| Path | Responsibility |
|---|---|
| `state.rs` | Builds the DB pool (`oneclient_db::connect`), `RequestClient`, `AuthService`, `JavaService` (with `SqlJavaStore`), `ClusterManager`, `BundlesManager`, `VersionsManager`, `ImageCacheStore`, `GameProcessManager`, `DiscordRpc`; `run_startup_tasks` performs crash-data load, image pruning, temp sweep, trash sweep, undo recovery, disk reconstruction, session reattach, bisect resume, and catalog sync. |
| `game/` | `launch.rs` (launch pipeline + repair), `process.rs` (`GameProcessManager`, detached processes, kill/close), `preflight.rs` (update/bundle planning before launch), `natives.rs`, `session.rs`, `reattach.rs` (recover detached sessions), `tail.rs`, `thread_dump.rs`, `crashdata.rs`, `diagnosis.rs` + `mod_problems.rs` (crash attribution), `analytics.rs` (playtime/server stats), `fabric.rs`, `game_options.rs` (`options.txt` read/write), `shared_dir.rs` (shared game folders, links, materialization), `heal.rs`, `log_replay.rs`, `folder_packs.rs`, `error.rs`, and `gpu/{mod,linux}.rs`. |
| `clusters/` | `provision.rs`/`prepare.rs` (create instance files), `bundle_setup.rs`, `modpack.rs`/`modpack_import.rs`, `loader_update.rs`, `java_override.rs`, `last_account.rs`, `migrate.rs`/`release_migration.rs`, `reset.rs`, `share.rs`, `unlink_legacy.rs`. |
| `versions/` | `manager.rs` (`VersionsManager`), `manifest.rs` (version/loader manifest + migration chain types), `prefetch.rs`, `arts.rs` (version key art). |
| `settings/` | `launcher.rs` (`LauncherSettings`), `store.rs` (JSON load/save), `data_dir.rs`; `net_config` maps settings into `oneclient_net::NetConfig`. |
| `sharing/` | `code.rs` (`ShareCode`, link hosts, code length), `store.rs` (share DTOs/traits), `http.rs`/`local.rs` backends, `ledger.rs` (push state), `linked.rs` (imported-share updates/unlisted approval). |
| `sync/` | Cloud sync engine: `store.rs`, `http.rs`, `local.rs`, `ledger.rs`, `settings.rs`. |
| `migration/` | `mod.rs`/`vanilla.rs`/`oneclient_v1.rs` for old OneClient/vanilla data; `launchers/` for Prism/MultiMC/Modrinth App import: `mod.rs`, `prism.rs`, `modrinth_app.rs`, `ini.rs`, `java.rs`, `archive.rs`, `import.rs`, `screen.rs`. |
| `bisect/` | `mod.rs` (state machine + public functions), `resolve.rs`, `version.rs`, `meta.rs`, `imcs.rs` (IMC dependency edges). |
| `images/` | `mod.rs` (`ImageCacheStore`), `disk.rs`. |
| `local_skin/` | `library.rs` (per-UUID local wardrobe), `catalog.rs` (Mojang texture references for capes). |
| `logger/console.rs` | Broadcast ring buffer for the separate console window, gated on receiver count. |

### Notable dependencies

This crate unifies the stack: all of `oneclient_auth`, `oneclient_cluster`,
`oneclient_common`, `oneclient_content`, `oneclient_db`,
`oneclient_discord`, `oneclient_events`, `oneclient_java`, `oneclient_mc`,
`oneclient_net`, `oneclient_polyplus`, and `polyio`. Third-party highlights:
`sentry` + `sentry-tracing`, `sqlx`, `reqwest` + `reqwest-websocket`,
`async-compression`/`async_zip`/`async-tempfile`/`async-stream`,
`discord-rich-presence`, `interfrost`, `image`, `indicatif`, `parking_lot`,
`sanitize-filename`, `trash`, `sysinfo`, `directories`, `dunce`, `htmd`,
`regex`, `toml`, crypto crates (`digest`, `md-5`, `sha1`, `sha2`), `uuid`,
`chrono`, `base64`, `bytes`, `url`. Linux: `libc`; Windows: `windows-sys`
(`Win32_UI_WindowsAndMessaging`). Dev: `async-tungstenite` and
`polyio/testing`.

### Workspace relationships

`oneclient_core` is the hub: it depends on 12 workspace crates (everything
except `oneclient_app`, `oneclient_cli`, `oneclient_protocol`,
`oneclient_macro`). Both front ends depend on it. It re-exports large parts of
`oneclient_cluster`, `oneclient_content`, `oneclient_discord`, and
`oneclient_mc` so the front ends can use one dependency entry point.

---

## `oneclient_db`

**Purpose:** The SQLx/SQLite persistence layer: connection pool with WAL and
busy timeout, embedded migrations, pre-migration snapshots, DAOs, row models,
and a small SQL console used by developer tooling.

**Kind:** library.

### Source tree

```text
packages/oneclient_db/
├── Cargo.toml
├── migrations/                       # 28 versioned .sql files (2026-05 .. 2026-11)
└── src/
    ├── lib.rs                        # mod declarations + DbPool/connect re-export
    ├── pool.rs                       # connect(): sqlite rwc, WAL, 30s busy timeout, 4 conns
    ├── migrate.rs                    # sqlx::migrate! runner with snapshot + 3 retries
    ├── backup.rs                     # snapshot()/prune()/list() database backups
    ├── console.rs                    # interned-SQL query helper for the debug console
    ├── error.rs                      # DbError
    ├── models/                       # row/insert types
    │   ├── mod.rs
    │   ├── artifact.rs
    │   ├── browser_package_update.rs
    │   ├── bundle.rs
    │   ├── cluster.rs
    │   ├── cluster_bisect.rs
    │   ├── cluster_bundle.rs
    │   ├── cluster_optional_mod.rs
    │   ├── game_session.rs
    │   ├── java.rs
    │   ├── package_metadata.rs
    │   ├── release_migration_waitlist.rs
    │   └── setting_profile.rs
    └── dao/                          # one data-access object per table group
        ├── mod.rs
        ├── applied_migration.rs
        ├── artifact.rs
        ├── browser_package_update.rs
        ├── bundle.rs
        ├── cluster.rs
        ├── cluster_bisect.rs
        ├── cluster_bundle.rs
        ├── cluster_flag.rs
        ├── cluster_optional_mod.rs
        ├── game_session.rs
        ├── java.rs
        ├── package_metadata.rs
        ├── release_migration_waitlist.rs
        └── setting_profile.rs
```

### Notable dependencies

`sqlx` 0.9 with `runtime-tokio`, `tls-rustls-ring-native-roots`, `sqlite`,
`derive`, `macros`, `migrate`, `json`, `uuid`, `chrono`; plus `serde`,
`serde_json`, `chrono`, `dunce`, `thiserror`, `tracing`. Dev: `tokio`,
`async-tempfile`.

### Workspace relationships

Depends on **no** other workspace crate (a true foundation). Used directly by
`oneclient_cluster`, `oneclient_content`, `oneclient_core`,
`oneclient_cli`, and `oneclient_app`. The database file is
`user_data.db` under the data directory (see `oneclient_common::paths`).

---

## `oneclient_discord`

**Purpose:** Discord rich presence. A dedicated OS thread owns the
`DiscordIpcClient`; callers send `Presence`/string/enable/shutdown commands
through an `mpsc` channel, with reconnect backoff and idle/liveness polling.

**Kind:** library.

### Source tree

```text
packages/oneclient_discord/
├── Cargo.toml
├── examples/rpc.rs            # standalone presence example
└── src/
    ├── lib.rs                 # DiscordRpc, Presence, RpcStrings, worker thread
    └── reconnect_tests.rs     # cfg(all(test, unix)) reconnect behavior tests
```

### Key types

- `DiscordRpc::spawn(enabled)` returns a cloneable handle; `set_presence`,
  `set_strings`, `set_enabled`.
- `Presence::Idle` vs `Presence::Playing { cluster, mc_version }`.
- The Discord application/client ID comes from
  `oneclient_common::constants::DISCORD_CLIENT_ID`.

### Notable dependencies

`discord-rich-presence =1.1.0`, `oneclient_common`, `chrono`, `tokio`,
`tracing`. Dev: `tracing-subscriber`.

### Workspace relationships

Depends only on `oneclient_common`. Owned by `oneclient_core`
(`LauncherState.discord`) and re-exported from it; the app configures localized
`RpcStrings` and playing state.

---

## `oneclient_events`

**Purpose:** The process-wide event contract: an unbounded event bus carrying
notifications, launch/game events, chat events, progress sessions, prompts,
and signals. It is a strict leaf — it must not name Java vendors, package
providers, or clusters; prompts carry caller-defined values via generics.

**Kind:** library.

### Source tree and modules

```text
packages/oneclient_events/src/
├── lib.rs        # crate docs + re-exports
├── bus.rs        # EventBus (mpsc), EventReceiver, watch_launches() broadcast
├── event.rs      # Event, GameEvent, ChatEvent, LaunchStage, Notification, Signal, crash types
├── progress.rs   # ProgressEvent + RAII GroupedProgressSession/Child handles
├── prompt.rs     # Prompt<T>, PromptRequest, Choice, Answer, input types
└── error.rs      # EventError/EventResult
```

### Key mechanics

- `EventBus::channel()` gives `(EventBus, EventReceiver)`; the bus is a cheap
  cloneable sender.
- `watch_launches()` exposes a process-global Tokio broadcast of `GameEvent`s
  for observers that do not own the bus receiver (used by CLI-in-GUI launch
  following).
- Progress handles are RAII: dropping the last handle finishes the session, so
  early error returns cannot leave a spinner running.
- `Prompt<T>` pairs each choice with a caller-owned value while the wire format
  stays untyped (choice id + optional input).

### Notable dependencies

`tokio`, `uuid`, `thiserror`, `tracing` — no serde even; the event types are
in-process only.

### Workspace relationships

No workspace dependencies. Used by `oneclient_net`, `oneclient_auth`,
`oneclient_java`, `oneclient_mc`, `oneclient_cluster` (indirectly via net),
`oneclient_content`, `oneclient_polyplus`, `oneclient_core`,
`oneclient_cli`, and `oneclient_app`.

---

## `oneclient_java`

**Purpose:** Java runtime management: detect installed JVMs, probe their
version/architecture, resolve the right major for a game, download and install
from six vendors, and expose a storage port so the crate needs no database
schema.

**Kind:** library.

### Source tree

```text
packages/oneclient_java/
├── Cargo.toml
├── tests/vendor_checksums.rs       # #[ignore] network test across vendors
├── examples/
│   ├── list_providers.rs           # list each vendor's published packages
│   └── install_provider.rs         # download + probe a vendor JDK into memory store
└── src/
    ├── lib.rs                      # JavaService + re-exports
    ├── service.rs                  # JavaService orchestration, INSTALLABLE_MAJORS, choice constants
    ├── store.rs                    # JavaStore port + MemoryJavaStore
    ├── data.rs                     # JavaRuntime, JavaPackage, PackageArchive
    ├── locate.rs                   # filesystem discovery + best_for_major
    ├── resolve.rs                  # resolution/selection logic
    ├── checker.rs                  # check_java_runtime (version/arch probe)
    ├── install.rs                  # download/extract/install_package
    ├── platform.rs                 # HostOs/HostArch/HostTarget, GPU preference, arch mismatch
    ├── error.rs                    # JavaError/JavaResult
    └── vendors/
        ├── mod.rs                  # JavaVendor trait + runtime_providers()
        ├── adoptium.rs
        ├── corretto.rs
        ├── liberica.rs
        ├── microsoft.rs
        ├── mojang.rs
        └── zulu.rs
```

### Notable dependencies

`oneclient_common`, `oneclient_events`, `oneclient_net`, `polyio`;
`reqwest`, `async_zip`, `astral-tokio-tar`, `async-tempfile`, `async-trait`,
`futures-lite`/`futures-util`, `tokio`, `serde`/`serde_json`, `url`,
`thiserror`, `tracing`. Windows: `windows-sys` (library loader, threading);
macOS: `libc`.

### Workspace relationships

Depends on `oneclient_common`, `oneclient_events`, `oneclient_net`, and
`polyio`. `oneclient_core` provides the SQL-backed adapter
(`java_store::SqlJavaStore`) and owns the `JavaService`; the CLI and app reach
it through core state.

---

## `oneclient_macro`

**Purpose:** Procedural macros. In this revision it provides exactly one
derive, `IconNamed`, gated behind the `freya` feature.

**Kind:** **proc-macro library** (`proc-macro = true`).

### Source tree

```text
packages/oneclient_macro/
├── Cargo.toml
└── src/
    ├── lib.rs      # feature gate + #[proc_macro_derive(IconNamed)]
    └── freya.rs    # expands IconNamed for unit enums -> icons/<kebab>.svg path()
```

`IconNamed` accepts only unit variants, converts each variant name to
kebab-case, and generates a `path(self) -> &'static str` returning
`icons/<name>.svg`, also injecting an icon-preview doc comment.

### Notable dependencies

`syn` 3, `quote`, `proc-macro2`. The `freya` feature is empty in
`Cargo.toml` but gates compilation of `freya.rs`.

### Workspace relationships

No runtime workspace dependencies. Consumed only by `oneclient_app` with
`features = ["freya"]`.

---

## `oneclient_mc`

**Purpose:** Minecraft-specific content and launch metadata: version manifests,
download planning and verification for client jar/libraries/assets/natives,
Mojang launch argument interpolation and rule evaluation, and player profile
/ skin / cape operations. It works against paths and HTTP, not the database,
so the planner is unit-testable.

**Kind:** library.

### Source tree and modules

```text
packages/oneclient_mc/src/
├── lib.rs          # McCtx { net: RequestClient, events: EventBus } + glob re-exports
├── manifest.rs     # MetadataStore + Mojang/modded manifest schemas (interfrost)
├── install.rs      # download_minecraft, plan_downloads, natives, verification, loaders
├── download.rs     # download_to_path / fetch_bytes_verified
├── arguments.rs    # JVM/game argument interpolation, classpath, main class
├── rules.rs        # validate_rules (OS/features/arch rule evaluation)
├── profile.rs      # Mojang profiles, skins, capes, username resolution, skin upload
└── error.rs        # McError/McResult
```

### Notable dependencies

`interfrost` (Mojang/modded metadata schemas), `oneclient_common`,
`oneclient_events`, `oneclient_net`, `polyio`; `reqwest`, `tokio`,
`futures-util`, `base64`, `chrono`, `url`, `uuid`, `serde`/`serde_json`,
`thiserror`, `tracing`. Dev: `tokio`.

### Workspace relationships

Depends on `oneclient_common`, `oneclient_events`, `oneclient_net`, and
`polyio`. Used by `oneclient_core` (which re-exports most of its launch/install
API) and directly by `oneclient_app` (profile/skin queries).

---

## `oneclient_net`

**Purpose:** The single HTTP transport. `RequestClient` wraps reqwest with
concurrency limiting (64 in flight), retry/backoff and `Retry-After` handling,
CurseForge authentication, ETag response caching, classified network errors,
verified file downloads, and a process-wide pause/cancel registry.

**Kind:** library.

### Source tree and modules

```text
packages/oneclient_net/src/
├── lib.rs               # module exports + install_crypto_provider() (rustls ring)
├── service.rs           # RequestClient: send/send_json/... retry + throttle loop
├── config.rs            # NetConfig (API keys, endpoints, nightly bundles)
├── request.rs           # HttpRequest builder/extensions
├── response.rs          # ResponseExt/ResponseOptions helpers
├── cache.rs             # ETag cache: fetch_cached/commit_etag/EtagPolicy
├── download.rs          # download_verified / fetch_verified / matches_on_disk
├── download_control.rs  # global + per-download pause/cancel registry
├── status.rs            # connectivity/auth/Polyfrost status probes
└── error.rs             # RequestError, NetworkFailure, classify_network_failure
```

### Notable dependencies

`reqwest` 0.13 (json, stream, multipart, blocking, rustls, http2, compression,
system-proxy), `rustls` 0.23 with the `ring` provider, `arc-swap` (config read
on every request, written only on settings save), `bytes`, `async-trait`,
`futures-lite`/`futures-util`, `tokio`, `serde`/`serde_json`, `url`, `uuid`,
`thiserror`, `tracing`.

### Workspace relationships

Depends on `oneclient_common`, `oneclient_events`, and `polyio`. Used by
`oneclient_auth`, `oneclient_java`, `oneclient_mc`, `oneclient_cluster`
(mclo.gs), `oneclient_content`, `oneclient_polyplus`, and `oneclient_core`.
`NetConfig` is pushed from core settings rather than read from globals.

---

## `oneclient_polyplus`

**Purpose:** The Poly+ online service client. Despite the Cargo description
"Poly+ playtime reporting", this revision implements the broader social layer:
authenticated REST calls, a persistent WebSocket session with reconnect,
friends/relationships, group chat and messages, parties, game-instance
presence, invites, and custom cosmetic colors. Playtime/session reporting is
part of the session/instances flow.

**Kind:** library.

### Source tree and modules

```text
packages/oneclient_polyplus/
├── Cargo.toml
└── src/
    ├── lib.rs        # PlusClient, start(), client(), global config/consent gating
    ├── api.rs        # high-level API entry points
    ├── rest.rs       # REST request helpers against the Poly+ backend
    ├── session.rs    # WebSocket session task, login/join, reconnect generation
    ├── packets.rs    # ClientboundPacket and wire packet types
    ├── models.rs     # Friend, GroupSummary/Message, SessionInvite, cursors, statuses
    ├── party.rs      # party operations (create/invite/leave/...)
    ├── instances.rs  # running game instance reporting/presence
    └── colors.rs     # custom cosmetic colors fetched over the live socket
```

### Key mechanics

- `start(auth, events)` initializes the process-global `OnceLock<PlusClient>`
  and spawns `session::spawn` unless consent blocks the Poly+ URL.
- Base URL resolution: `ONECLIENT_PLUS_URL` in debug builds, a pushed setting,
  then `constants::PLUS_BACKEND_URL` (`https://plus.polyfrost.org`).
- `PlusError` wraps auth/request/WebSocket errors and exposes status-code
  classifiers.

### Notable dependencies

`oneclient_auth`, `oneclient_common`, `oneclient_events`, `oneclient_net`,
`polyio`; `reqwest` + `reqwest-websocket`, `tokio`/`tokio-util`,
`futures-util`, `bytes`, `chrono`, `image`, `rand`, `sha1`, `url`, `uuid`,
`serde`/`serde_json`, `thiserror`, `tracing`. Dev: `async-tungstenite`.

### Workspace relationships

Depends on `oneclient_auth` (Microsoft account tokens for Poly+ login),
`oneclient_common` (consent + constants), `oneclient_events`,
`oneclient_net`, and `polyio`. Owned/started by `oneclient_core` and driven by
`oneclient_app`'s chat/lobby/invite UI.

---

## `oneclient_protocol`

**Purpose:** The `oneclient://` URL scheme: parsing/building launch URLs,
registering the OS protocol handler (Windows registry, macOS Launch Services,
Linux `.desktop`/portal), opening URLs/paths safely, and creating per-cluster
desktop shortcuts with icons.

**Kind:** library (auto-detected `src/lib.rs`; no `[lib]` table).

### Source tree and modules

```text
packages/oneclient_protocol/src/
├── lib.rs                  # SCHEME (oneclient / oneclient-dev), launch_url/parse_launch_url
├── open.rs                 # safe url()/path() opener (http/https/mailto allow-list)
├── file_content.rs         # desktop Exec quoting / single-line sanitization
├── register/
│   ├── mod.rs              # register(exe)/is_registered() platform dispatch
│   ├── windows.rs          # Windows registration entry
│   ├── registry.rs         # registry key writes (HKCU protocol handler)
│   ├── macos.rs            # Info.plist / Launch Services registration
│   └── linux.rs            # .desktop file + xdg/portal registration
└── shortcut/
    ├── mod.rs              # ShortcutRequest + create()/create_with(), name sanitization
    ├── windows.rs          # .lnk shortcuts
    ├── macos.rs            # .app bundles / aliases
    └── linux.rs            # .desktop shortcuts
```

### Key behavior

- `SCHEME` is `"oneclient-dev"` under `debug_assertions` and `"oneclient"` in
  release.
- Only `oneclient://launch/<folder>` URLs are accepted; the folder must be a
  valid shared-group name and path traversal (`..`, `/`, `\`, encoded variants)
  is rejected. Share links (`oneclient://share/<code>`) are parsed by
  `oneclient_core::sharing::ShareCode`, not this crate.
- `open::url` refuses non-allow-listed schemes and control characters; Linux
  uses the FreeDesktop portal via `zbus`.

### Notable dependencies

`oneclient_common`, `anyhow`, `directories`, `dunce`, `image` (shortcut icons),
`open`, `percent-encoding`, `tracing`, `url`. Windows: `windows =0.62.2`
(Foundation + Registry); Linux: `zbus =5.19.0`.

### Workspace relationships

Depends only on `oneclient_common`. Used by `oneclient_cli` (URL parsing in
`Cli`) and `oneclient_app` (handler registration at startup and shortcut
creation via core/cluster commands).

---

## `polyio`

**Purpose:** "PolyIO-rs" — the shared async filesystem toolkit: buffered file
copies, atomic/temp writes, archive extraction (zip/tar), content hashing,
path canonicalization, and test scratch directories. It centralizes the I/O
patterns the download/install crates rely on.

**Kind:** library with an opt-in **`testing`** feature.

### Source tree and modules

```text
packages/polyio/
├── Cargo.toml
└── src/
    ├── lib.rs        # module exports
    ├── file.rs       # buffered/atomic file writes, temp files/dirs, JSON helpers
    ├── archive.rs    # zip/tar extraction with size limits and chunked reads
    ├── hash.rs       # Sha1Stream and digest helpers
    ├── system.rs     # canonicalize (dunce) + env_path
    ├── error.rs      # IOError/PolyIOResult
    └── testing.rs    # ScratchDir helper (feature = "testing")
```

### Notable dependencies

`tokio`/`tokio-util`, `futures-lite`/`futures-util`, `async_zip`,
`astral-tokio-tar`, `async-compression`, `async-tempfile`, `sanitize-filename`,
`bytes`, `dunce`, `serde`/`serde_json`, `digest`/`sha1`/`sha2`, `thiserror`,
`tracing`. Windows: `junction` and `windows-sys`.

### Workspace relationships

No workspace dependencies. Used by `oneclient_auth`, `oneclient_net`,
`oneclient_java`, `oneclient_mc`, `oneclient_cluster`, `oneclient_content`,
`oneclient_polyplus`, and `oneclient_core`. The `testing` feature is enabled
by dev-dependencies in `oneclient_content` and `oneclient_core`.

---

## Binaries and the command-line interface

There are exactly two binary targets in the workspace.

### 1. `oneclient_app` — the GUI

- Source: `packages/oneclient_app/src/main.rs`; package metadata in
  `packages/oneclient_app/Cargo.toml` (`[package.metadata.packager]`, product
  name **OneClient**, identifier `org.polyfrost.OneClient`, formats
  `nsis`, `app`, `dmg`, `deb`, `appimage`).
- Windows resources are embedded by
  `packages/oneclient_app/build.rs` (`winresource`, icon + version info).
- Startup sequence in `main()`:
  1. `crash_report::install()` and parse the lenient CLI
     (`oneclient_cli::parse()`).
  2. Build a multi-threaded Tokio runtime (64 blocking threads; 3 MB stack in
     debug).
  3. Adopt the legacy data directory
     (`oneclient_core::relocate::adopt_legacy_dir`) and detect first run.
  4. Claim the single-instance IPC endpoint; forward the boot launch/share
     request if another instance owns it.
  5. Load `LauncherSettings`, initialize consent and data-dir overrides, and
     initialize the file logger.
  6. Register the `oneclient://` handler via `oneclient_protocol::register`.
  7. Initialize Sentry (`oneclient_core::reporting::init`), apply
     theme/language, build the Freya `LaunchConfig` (borderless plugin,
     metrics plugin, optional Windows frame plugin, Linux maximize plugin,
     optional tray, bundled fonts, shader cache, 128 MiB GPU cache limit), and
     call Freya `launch(...)`.
- The root Freya component `OneClientApp` creates the `AppState` radio station,
  the `Actions` hub and the `EventPump`, starts core startup tasks
  (`events::start_launcher` → bundle sync, cloud sync, session checks,
  Microsoft Java auto-install), and renders `router()` from `routes.rs`.
- The GUI also owns extra windows: the log console (`view/console.rs`) and the
  chat window (`view/chat/window.rs`).

### 2. `oneclient` — the clap CLI

- Binary source: `packages/oneclient_cli/src/bin/oneclient/main.rs`
  (modules `headless.rs`, `events.rs`, `term.rs`); library grammar in
  `packages/oneclient_cli/src/cli.rs` and `src/lib.rs`.
- The CLI is **shared with the app**: the app depends on `oneclient_cli` and
  executes IPC-forwarded commands with `oneclient_cli::run(Host::Gui, …)` in
  `packages/oneclient_app/src/layout/ipc_commands.rs`.

#### Top-level options (`Cli` in `src/lib.rs`)

| Option | Meaning |
|---|---|
| `--launch <FOLDER>` | Launch a cluster by its folder name (values may start with `-`). |
| `--share <CODE>` | Import a shared cluster by share code. |
| `<URL>` (hidden positional) | A `oneclient://launch/…` or share URL. |
| `-v`, `--verbose` (global, count) | Repeat for more logging; default level `error`, one `-v` = `info`, two+ = `debug` (`RUST_LOG`/`EnvFilter` overrides). |
| `--help` / `--version` | Standard clap output (`version` comes from the workspace version). |

With no subcommand and no launch/share/URL, the binary prints help. A bare
non-option word that is not a known subcommand is a clap error; unknown flags
on the lenient app-side parser are ignored.

#### Top-level subcommands (`CliCommand` in `src/cli.rs`)

| Command | Description (from doc comments) |
|---|---|
| `setup` | First-time setup or finishing setup (`SetupArgs`). |
| `import <target>` | Import a modpack, a shared cluster, or another launcher's data. |
| `ps` | List running games. |
| `clusters …` | Collection-level cluster commands. |
| `cluster <CLUSTER> <command>` (alias `c`) | Commands for one cluster (id, folder name, or name). |
| `package …` (alias `pkg`) | Browse Modrinth/CurseForge (search/info/…). |
| `config …` | Launcher settings, and `config game …` for global game defaults. |
| `cloud …` | Cloud-synced clusters (`list`, `sync`). |
| `bundle …` | Top-level bundle catalog (`sync`, `available`). |
| `account …` | Minecraft accounts. |
| `java …` | Java runtimes. |
| `versions [MC_VERSION]` | List MC versions, or loaders for one version (`--all`). |
| `stats` | Global playtime/session stats. |
| `storage …` | Disk usage and data-folder move. |
| `recovery …` | Database snapshot restore/reset. |
| `terms [show|accept|decline]` | Read/accept/decline the ToS. |
| `changelog` | Latest release notes (`--all` for every release). |
| `info` | Version/system details for bug reports. |
| `self-update` | Check for a OneClient update (lowers to `Command::Update`). |
| `focus` | Bring the OneClient window forward (IPC). |
| `quit` | Quit OneClient (IPC). |

#### `setup` and `import`

```text
oneclient setup [--data-dir <DIR>] [--accept-terms] [--skip-import] [--skip-login]

oneclient import modpack <SOURCE> [--provider modrinth|curseforge]
                                [--version <ID>] [-n|--name <NAME>]
                                [--scan <DIR>...] [--force]
oneclient import share <CODE> [-n|--name <NAME>] [--scan <DIR>...] [--force]
oneclient import detect [--from <DIR>]
oneclient import instance <INSTANCE> [--from <DIR>] [--improve] [--scan <DIR>...]
oneclient import file <PATH> [--improve] [--scan <DIR>...]
oneclient import run <FOLDER> [--dedicated]   # copy an old OneClient/vanilla game folder
```

(`ImportTarget` in `cli.rs`; `ImportCommand` in `run/setup.rs`.)

#### `clusters` (collection level)

```text
oneclient clusters list [--filter all|custom|modpacks] [-l|--loader <LOADER>] [--json]
                        (alias ls)
oneclient clusters create <NAME> -V|--version <MC> [-l|--loader <LOADER>]
                        [--loader-version <V>] [--kind oneclient|vanilla|modded]
                        [-b|--bundle <BUNDLE>...] [-d|--description <TEXT>]
                        [-t|--tag <TAG>...] [--cover <PATH>] [--dedicated] [--install]
oneclient clusters launch --last [--account <A>] [--detach] [--logs]
oneclient clusters stop --all
oneclient clusters group list            (alias ls)
oneclient clusters group rm <GROUP> [--yes]   (aliases remove)
```

#### `cluster <CLUSTER>` scoped tree

The positional `<CLUSTER>` is a cluster id, folder name, or display name.
Scoped commands (`Scoped` + flattened `ClusterCommand` in `cli.rs` and
`run/cluster.rs`):

```text
cluster <C> info [--json]
cluster <C> edit [--name N] [-d D] [--clear-description] [-t T...] [--clear-tags]
                 [--cover P] [--clear-cover]
cluster <C> rename <NAME>
cluster <C> rm [--keep-files] [-y|--yes]          (aliases delete)
cluster <C> repair
cluster <C> reset [-y|--yes]
cluster <C> open [game|cluster|mods|resourcepacks|shaderpacks|saves|screenshots|logs|crash-reports|config]
cluster <C> path [same folder enum]
cluster <C> config [show|set <KEY> <VALUE>|reset <KEY>|unset <KEY>]
cluster <C> folder dedicated
cluster <C> folder shared [--group <G>] [--create]
cluster <C> renderer [default|opengl|vulkan]
cluster <C> loader <VERSION>
cluster <C> shortcut [--dir <DIR>]
cluster <C> updates
cluster <C> export [-o|--output <PATH>] [--compatible] [--settings] [--setting <PATH>...]
cluster <C> setting-files
cluster <C> sync [--from <GROUP>] [--worlds]
cluster <C> migrate --from <CLUSTER> [--configs] [--dry-run]

cluster <C> launch [--account <A>] [--detach] [--logs]
cluster <C> stop
cluster <C> stats

cluster <C> package ...     (alias pkg)
cluster <C> modpack ...     (alias mp)
cluster <C> bundle ...
cluster <C> world ...
cluster <C> screenshot ...
cluster <C> log ...
cluster <C> share ...
cluster <C> bisect ...
```

Notes: `dedicated`, `share`, `groups`, `delete-group`, `list`, and `create`
exist on `ClusterCommand` but are `#[command(skip)]` in the scoped grammar —
they are reached through `clusters …`, IPC, or internal lowering.

#### `package` — global browse vs. in-cluster management

Global browsing (`PackageBrowse`, top-level `package`/`pkg`):

```text
package search <QUERY...> [provider/kind/sort/side/filters in SearchArgs]
package categories [-p|--provider ...] [-k|--kind mod|resourcepack|shader|datapack|modpack]
package info <ID> [-p|--provider ...] [--json] [--no-pager]
package versions <ID> [-p|--provider ...] [-c|--cluster <C>] [--limit <N>]
package changelog <ID> [-p|--provider ...] [--version <VID>] [--no-pager]
```

In-cluster management (`PackageCommand` under `cluster <C> package`):

```text
package ls [-k|--kind <K>] [--json] [--export] [--sort name|size|added|updated]
package add <IDS...> [-p|--provider ...] [--version <VID>] [-w|--world <W>]
                     [--force] [--mod-id]            (alias install)
package import [FILES...] [-k|--kind <K>] [--from-minecraft]
package rm <PACKAGES...> [--yes]                    (aliases remove)
package restore <PACKAGES...>
package enable <PACKAGES...>
package disable <PACKAGES...> [--with-dependents] [--force]
package outdated [--check]
package update [PACKAGES...] [--all]
package skip <PACKAGE>
package path <PACKAGE>
```

#### `modpack`, `bundle`, `world`, `screenshot`, `log`

```text
cluster <C> modpack install ...     # install fields lowered from `import modpack`
cluster <C> modpack add ...
cluster <C> modpack list            (alias ls)
cluster <C> modpack rm <PACK> [--yes]   (aliases remove)
cluster <C> modpack check ...
cluster <C> modpack update ...
cluster <C> modpack repair ...

cluster <C> bundle list             (alias ls)
cluster <C> bundle choose <BUNDLE> <take:true|false>
cluster <C> bundle toggle <BUNDLE> <PACKAGE> <enabled:true|false>
cluster <C> bundle install <BUNDLE>
cluster <C> bundle outdated
cluster <C> bundle update
cluster <C> bundle optional [--enable <P>...] [--skip <P>...]
# top-level only:
bundle sync
bundle available -V|--version <MC> [-l|--loader fabric|...]

cluster <C> world list [--size]                     (alias ls)
cluster <C> world rm <WORLD> [--yes]                (aliases delete)
cluster <C> world open <WORLD>
cluster <C> world datapack list <WORLD>             (alias ls)
cluster <C> world datapack add <WORLD> <FILES...>
cluster <C> world datapack rm <WORLD> <NAME>        (aliases remove)

cluster <C> screenshot list                         (alias ls)
cluster <C> screenshot open [NAME]
cluster <C> screenshot rm <NAMES...>                (aliases delete)

cluster <C> log list                                (alias ls)
cluster <C> log show [FILE] [--level debug|info|warn|error] [-g|--grep <TEXT>]
                     [-n|--tail <N>] [--no-pager]
cluster <C> log follow
cluster <C> log rm <FILE> [--yes]                   (aliases delete)
cluster <C> log upload [FILE] [--keep-start]
```

#### `share` / `cloud` / `bisect`

```text
cluster <C> share publish [export flags] [--settings-only]
cluster <C> share status
cluster <C> share stop
cluster <C> share pull [--force]
cluster <C> share unlink
cluster <C> share collaborator list                 (alias ls)
cluster <C> share collaborator add <USERNAME>
cluster <C> share collaborator rm <PLAYER>         (aliases remove)
cluster <C> share cloud enable
cluster <C> share cloud disable
cluster <C> share cloud sync [CLUSTER]
cluster <C> share cloud resolve <local|cloud|both>
cluster <C> share cloud local-files [PATHS...] [--clear]
# top-level:
cloud list        (alias ls)
cloud sync

cluster <C> bisect status
cluster <C> bisect start
cluster <C> bisect broken
cluster <C> bisect works
cluster <C> bisect unsure
cluster <C> bisect continue
cluster <C> bisect keep-on [MODS...] [--cleared]
cluster <C> bisect skip
cluster <C> bisect undo
cluster <C> bisect restart
cluster <C> bisect stop [--disable-found]
```

#### `account`, `java`, `config`, `storage`, `recovery`, `terms`

```text
account list                                  (alias ls)
account login [--offline <USERNAME>]
account use <ACCOUNT>
account refresh [ACCOUNT] [--all]
account rm <ACCOUNT>                          (alias remove)

java list                                     (alias ls)
java install <MAJOR> [--vendor zulu|adoptium|corretto|liberica|microsoft|mojang]
java available <VENDOR>
java add <FOLDER>
java rm <RUNTIME>                             (alias remove)

config list [--json]                          (alias ls)
config get <KEY>
config set <KEY> <VALUE>                      (JSON or plain text)
config reset <KEY>
config game show
config game set <KEY> <VALUE>
config game reset <KEY>
config game unset <KEY>
# GameKey: memory, java, jvm-args, game-args, env, resolution, fullscreen,
#          hook-pre, hook-wrapper, hook-post, gpu, gamemode, mangohud, update-mode

storage report [--json]
storage clean [--cache] [--leftovers]
storage move [<DIR>] [--default] [--yes]
storage discard-old [--yes]
storage open

recovery snapshots
recovery restore [SNAPSHOT] [--yes]
recovery reset [--yes]

terms show | accept | decline
```

#### Execution model and IPC

`main.rs` parses the full command, resolves relative paths against the current
directory, and asks destructive confirmations (delete/reset/move/restore).
`dispatch` then:

1. For `focus`/`quit`, forwards a window `IpcCommand` to the running app.
2. Otherwise calls `ipc::claim(Request::Run(command))`:
   - **Forwarded** — an open app answers over the IPC endpoint and the CLI
     returns its exit code.
   - **Primary** — this process owns the endpoint and runs
     `headless::run(Some(listener), command)`.
   - **Busy** — another CLI task is in flight.
   - **Solo** — the endpoint could not be bound; it runs headless without IPC.
3. `Request::Run` is tagged with `CARGO_PKG_VERSION`; a version mismatch is
   rejected with "the running OneClient is a different version, restart it".

The endpoint implementation is the `imp` module inside `src/ipc.rs`; the
Windows manifest enables named-pipe/security features and the Unix integration
tests exercise domain sockets under a short `/tmp` path.

---

## Examples and tests

### Examples (`packages/*/examples/`)

13 runnable examples exist; none are in `oneclient_app` or `oneclient_cli`.

**`oneclient_core` (10):**

- `examples/auth_msa.rs` — Microsoft auth flow example.
- `examples/bundles_sync.rs` — bundle catalog synchronization.
- `examples/cluster_manage.rs` — cluster CRUD/management.
- `examples/detect_v1.rs` — detect a legacy OneClient v1 install.
- `examples/download_game.rs` — download Minecraft game files.
- `examples/import_launcher.rs` — detect/import Prism, MultiMC-family and
  Modrinth App instances into a throwaway launcher dir (documented in its
  header; honors `PRISM_DIR`/`MODRINTH_APP_DIR`).
- `examples/launch_game.rs` — launch a cluster.
- `examples/notifications.rs` — event-bus notification/progress example.
- `examples/package_project.rs` — fetch one package project.
- `examples/package_search.rs` — search package providers.

**`oneclient_java` (2):** `examples/list_providers.rs` (lists each vendor's
published JDK packages) and `examples/install_provider.rs` (downloads and
probes one vendor JDK into an in-memory store).

**`oneclient_discord` (1):** `examples/rpc.rs` — Discord presence demo.

### Integration tests (`packages/*/tests/`)

25 integration test files total:

- **`oneclient_core/tests/` — 19 files plus `common/mod.rs`:**
  `bisect.rs`, `bundle_updates.rs`, `cloud_sync.rs`, `cluster_share.rs`,
  `clusters.rs`, `download_verify.rs`, `install.rs`, `instance_archive.rs`,
  `local_pack_meta.rs`, `mods_folder_sync.rs`, `natives_storage.rs`,
  `package_updates.rs`, `packs_folder.rs`, `patch.rs`, `providers.rs`,
  `reinstall.rs`, `session_recovery.rs`, `shared_groups.rs`, `sharing.rs`.
  These are mostly `#[tokio::test]` workflows using `polyio/testing` scratch
  directories and the shared helpers in `tests/common/mod.rs`.
- **`oneclient_auth/tests/`:** `offline.rs`, `reload.rs`.
- **`oneclient_cli/tests/`:** `cli_forwarding.rs` and `ipc_handover.rs`,
  both `#![cfg(unix)]`; they spawn the real `oneclient` binary / real socket
  endpoints against a stand-in app.
- **`oneclient_content/tests/`:** `file_identity.rs` (CurseForge fingerprint
  stability).
- **`oneclient_java/tests/`:** `vendor_checksums.rs` (`#[ignore = "requires
  network"]`).

There are also substantial in-crate unit tests, notably:

- `oneclient_cli/src/cli.rs` (command lowering, cluster injection, lenient
  parsing) and `src/lib.rs` (URL/share parsing, `mutates()`).
- `oneclient_protocol/src/lib.rs` (URL round-trips and traversal rejection).
- `oneclient_db/src/migrate.rs` (fresh DB, idempotency, future migrations).
- `oneclient_polyplus/src/lib.rs` (error classification, base URL).
- `oneclient_discord/src/reconnect_tests.rs` (Unix-only reconnect logic).

`oneclient_app` has no `tests/` directory; UI testing uses the
`freya-testing` dev-dependency and in-module tests such as
`view/onboarding/test_support.rs`.

---

## Workspace dependency management

### Centralized versions

The root `Cargo.toml` is a virtual workspace. `[workspace.dependencies]` is
the single version source: internal crates are declared as `path`
dependencies, and nearly every third-party dependency is pinned with an exact
`=` requirement. Member manifests opt in with
`dep.workspace = true` (or `{ workspace = true, features = [...] }`).

Key pinned versions from the root manifest:

| Dependency | Version | Used for |
|---|---|---|
| `tokio` | `=1.53.1` (full) | async runtime everywhere |
| `reqwest` | `=0.13.5` | HTTP (rustls, http2, compression, proxy) |
| `reqwest-websocket` | `=0.6.0` | Poly+ WebSocket |
| `rustls` | `=0.23.45` | TLS with the `ring` provider |
| `sqlx` | `=0.9.0` | SQLite + migrations |
| `clap` | `=4.6.7` | CLI parsing |
| `serde` / `serde_json` | `=1.0.229` / `=1.0.151` | serialization |
| `freya` (+ `freya-core`, `freya-winit`, `freya-testing`) | `0.5.4` | GUI framework (patched, see below) |
| `freya-skia-safe` | `=0.104.0` | Skia bindings; also draws the plusrenderer model |
| `plusrenderer` | git tag `v1.3.2` | 3D player rendering in the app |
| `interfrost` | `=1.5.0` | Minecraft/loader metadata vocabulary |
| `discord-rich-presence` | `=1.1.0` | Discord IPC |
| `sentry` / `sentry-tracing` | `=0.49.3` | crash reporting |
| `tracing` / `tracing-subscriber` | `=0.1.44` / `=0.3.23` | logging |
| `image` | `=0.25.10` | image/thumbnail decoding |
| `p256` | `=0.14.0` (ecdsa, pkcs8) | declared centrally; **not currently referenced by any member `Cargo.toml`** in this revision |
| `uuid`, `chrono`, `url`, `bytes` | `=1.26.1`, `=0.4.45`, `=2.5.8`, `=1.12.1` | common data types |

A few dependencies are declared directly in member manifests because they are
front-end/platform specific:

- `cargo-packager-updater = "=0.2.3"` in both `oneclient_app` and
  `oneclient_cli`.
- `windows = "=0.62.2"` in `oneclient_app` and `oneclient_protocol` (the CLI
  uses the lighter `windows-sys =0.61.2` from the workspace).
- `zbus = "=5.19.0"` in `oneclient_app` and `oneclient_protocol` (Linux).
- `mimalloc = "=0.1.52"` in `oneclient_app` (macOS target).
- `winresource = "=0.1.31"` as a Windows build-dependency of `oneclient_app`.
- `async-tungstenite = "=0.35.0"` as a dev-dependency of `oneclient_core` and
  `oneclient_polyplus`.

### Profiles and build configuration

From the root `Cargo.toml`:

- `[profile.release]`: `opt-level = 3`, `lto = "fat"`,
  `codegen-units = 1`, `panic = "abort"`, `strip = true`,
  `debug = "line-tables-only"`, `split-debuginfo = "packed"`.
- `[profile.release.build-override]`: `debug = false`,
  `split-debuginfo = "unpacked"`, `strip = false` — the comment explains that
  stripping proc-macro dylibs with packed debuginfo produces a `LINKEDIT`
  section macOS 27's dyld rejects; build dependencies keep symbols while the
  shipped binary is unaffected.
- `release-profiling` inherits release with full debug info and no strip;
  `release-fastprofiling` disables fat LTO and uses 16 codegen units.
- Dev-profile `opt-level = 3` overrides for `image`, `png`, `zune-jpeg`,
  `image-webp`, `fdeflate`, and `miniz_oxide` so screenshot/gallery decoding
  stays fast in debug builds.
- `.cargo/config.toml` raises the Windows MSVC stack to 8 MiB
  (`/STACK:8388608`) for both x86_64 and aarch64.
- The workspace declares `rust-version = "1.97"` but there is **no
  `rust-toolchain.toml`/`rust-toolchain` file** at the repository root.

### The Freya `[patch.crates-io]` forks

The root manifest patches **18 Freya crates** to a single Polyfrost fork
revision:

```toml
[patch.crates-io]
freya = { git = "https://github.com/Polyfrost/freya", rev = "f3226e81115d31a3775293dda8b81b84ed0c3c9a" }
# ...and the same git/rev for:
# freya-android, freya-animation, freya-borderless-plugin, freya-clipboard,
# freya-components, freya-core, freya-edit, freya-engine, freya-markdown,
# freya-metrics-plugin, freya-query, freya-radio, freya-router,
# freya-router-macro, freya-sdk, freya-testing, freya-winit
```

Although `[workspace.dependencies]` asks for Freya `0.5.4`, the patch replaces
every matching crates.io source (including transitive Freya crates) with the
fork at that exact commit, so all members resolve one coherent fork.

### plusrenderer is a direct git dependency, not a patch

`plusrenderer` is **not** in `[patch.crates-io]`. It is a normal workspace
dependency:

```toml
plusrenderer = { git = "https://github.com/Polyfrost/plusrenderer", tag = "v1.3.2" }
```

and is consumed only by `oneclient_app` (alongside the exact
`freya-skia-safe = "=0.104.0"`, whose comment notes it draws the plusrenderer
player model). This means the app builds the pinned `v1.3.2` tag directly from
git rather than a crates.io release.

### Internal dependency graph (real path edges)

```text
oneclient_common ─┬─> (none)
oneclient_events ─┘
oneclient_db ───────> (none)
polyio ─────────────> (none)
oneclient_macro ────> (none; proc-macro)

oneclient_net ──────> common, events, polyio
oneclient_discord ──> common
oneclient_protocol ─> common
oneclient_auth ─────> common, events, net, polyio
oneclient_java ─────> common, events, net, polyio
oneclient_mc ───────> common, events, net, polyio
oneclient_cluster ──> common, db, net, polyio
oneclient_content ──> cluster, common, db, events, net, polyio
oneclient_polyplus ─> auth, common, events, net, polyio

oneclient_core ─────> auth, cluster, common, content, db, discord, events,
                      java, mc, net, polyplus, polyio
oneclient_cli ──────> auth, cluster, common, content, core, db, events,
                      java, protocol, polyio
oneclient_app ──────> auth, cli, cluster, common, content, core, db, events,
                      java, macro(freya), mc, net, polyplus, protocol, polyio
```

---

## See also

- [Architecture](./architecture.md) — runtime architecture, event flow and IPC design.
- [Getting started](./getting-started.md) — prerequisites and first run.
- [Development](./development.md) — building, testing and repository workflows.
- [Configuration and data](./configuration-and-data.md) — data directories, `settings.json`, `user_data.db`, logs and backups.
