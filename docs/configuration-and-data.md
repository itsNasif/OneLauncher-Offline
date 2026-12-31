# Configuration, Data & Runtime

This is the reference for **where OneClient/OneLauncher stores files, what its
`settings.json` keys mean, which environment variables change behavior, how
logging and crash reporting work, how the SQLite database and its migrations
are managed, how Java runtimes are discovered and installed, and how network
services, updates, reset, and uninstall behave**.

Everything here was taken from the source in this repository (workspace
version **2.16.1**). Paths and keys are cited to their defining files; when a
location is only the conventional default of a library, it is explicitly
labelled **conventional**. This guide is about the *shipped application*; for
build-time configuration see [development.md](./development.md) and
[build-and-release.md](./build-and-release.md), for first-run setup see
[getting-started.md](./getting-started.md), and for how the pieces fit
together see [architecture.md](./architecture.md).

## Contents

- [1. Filesystem layout](#1-filesystem-layout)
  - [1.1 The two name spaces: packager ID vs on-disk folder](#11-the-two-name-spaces-packager-id-vs-on-disk-folder)
  - [1.2 How the root directory is resolved](#12-how-the-root-directory-is-resolved)
  - [1.3 Actual default locations per OS](#13-actual-default-locations-per-os)
  - [1.4 Complete on-disk map](#14-complete-on-disk-map)
  - [1.5 Config directory vs data directory (relocation)](#15-config-directory-vs-data-directory-relocation)
  - [1.6 Legacy locations and automatic adoption](#16-legacy-locations-and-automatic-adoption)
  - [1.7 Portable mode](#17-portable-mode)
  - [1.8 IPC and URL-scheme integration files](#18-ipc-and-url-scheme-integration-files)
- [2. Configuration files](#2-configuration-files)
  - [2.1 `settings.json`](#21-settingsjson)
  - [2.2 Launcher settings key reference](#22-launcher-settings-key-reference)
  - [2.3 Environment overrides of settings (`ONECLIENT_SETTING_*`)](#23-environment-overrides-of-settings-oneclient_setting_)
  - [2.4 Game settings profiles (memory, Java, JVM/game args)](#24-game-settings-profiles-memory-java-jvmgame-args)
  - [2.5 `auth.json`](#25-authjson)
  - [2.6 Themes and other JSON state](#26-themes-and-other-json-state)
  - [2.7 Changing settings from the CLI](#27-changing-settings-from-the-cli)
- [3. Environment variables](#3-environment-variables)
  - [3.1 Runtime variables read by the app/CLI](#31-runtime-variables-read-by-the-appcli)
  - [3.2 Proxy variables (read by the HTTP stack)](#32-proxy-variables-read-by-the-http-stack)
  - [3.3 Variables explicitly **not** used](#33-variables-explicitly-not-used)
  - [3.4 Compile-time / build-only variables](#34-compile-time--build-only-variables)
- [4. Logging, diagnostics and crash reporting](#4-logging-diagnostics-and-crash-reporting)
  - [4.1 Log targets and files](#41-log-targets-and-files)
  - [4.2 Filter directives and `RUST_LOG` examples](#42-filter-directives-and-rust_log-examples)
  - [4.3 Panics, crash files and Sentry](#43-panics-crash-files-and-sentry)
  - [4.4 Collecting logs for a bug report](#44-collecting-logs-for-a-bug-report)
- [5. Database (`user_data.db`)](#5-database-user_datadb)
  - [5.1 Location, connection and journaling](#51-location-connection-and-journaling)
  - [5.2 Migrations and the `.sqlx` cache](#52-migrations-and-the-sqlx-cache)
  - [5.3 Tables and entities](#53-tables-and-entities)
  - [5.4 Automatic backups, restore and reset](#54-automatic-backups-restore-and-reset)
  - [5.5 Manual backup and reset](#55-manual-backup-and-reset)
- [6. Java runtime discovery and management](#6-java-runtime-discovery-and-management)
- [7. Network and services](#7-network-and-services)
  - [7.1 Built-in hosts and URLs](#71-built-in-hosts-and-urls)
  - [7.2 HTTP client behavior, proxies and TLS](#72-http-client-behavior-proxies-and-tls)
  - [7.3 Terms-of-service network gating](#73-terms-of-service-network-gating)
- [8. Updates](#8-updates)
- [9. Reset, cleanup and uninstall](#9-reset-cleanup-and-uninstall)
  - [9.1 In-app / CLI reset and cleanup](#91-in-app--cli-reset-and-cleanup)
  - [9.2 Full manual clean reset per OS](#92-full-manual-clean-reset-per-os)
  - [9.3 What uninstallers remove vs leave behind](#93-what-uninstallers-remove-vs-leave-behind)
- [10. See also](#10-see-also)

---

## 1. Filesystem layout

### 1.1 The two name spaces: packager ID vs on-disk folder

There are **two different identifiers** in the project; do not confuse them:

| Identifier | Value | Source | Used for |
| --- | --- | --- | --- |
| Packager / bundle / reverse-DNS ID | **`org.polyfrost.OneClient`** (lowercase `polyfrost`) | `identifier` in [`packages/oneclient_app/Cargo.toml`](../packages/oneclient_app/Cargo.toml) (`[package.metadata.packager]`) | Windows installer metadata, macOS bundle ID, Linux desktop/Flatpak/AppStream ID, Windows named-pipe name |
| On-disk organization folder | **`Polyfrost`** (capital `P`) | `ORGANIZATION` in [`packages/oneclient_common/src/paths.rs`](../packages/oneclient_common/src/paths.rs) | The real data/config directory |
| On-disk application folder (release) | **`OneClient`** | `APPLICATION` in [`paths.rs`](../packages/oneclient_common/src/paths.rs) (`#[cfg(not(debug_assertions))]`) | The real data/config directory |
| On-disk application folder (debug) | **`OneClient-dev`** | `APPLICATION` in [`paths.rs`](../packages/oneclient_common/src/paths.rs) (`#[cfg(debug_assertions)]`) | Keeps `cargo run` data separate from an installed release |
| Path qualifier constant | `"org"` | `QUALIFIER` in [`paths.rs`](../packages/oneclient_common/src/paths.rs) | Only passed to `ProjectDirs::from` for the *legacy* location (see [1.6](#16-legacy-locations-and-automatic-adoption)); it is **not** part of the active path |

The URL protocol scheme follows the same release/debug split: **`oneclient`**
in release builds and **`oneclient-dev`** in debug builds
([`oneclient_protocol/src/lib.rs`](../packages/oneclient_protocol/src/lib.rs)).

### 1.2 How the root directory is resolved

All active paths are computed by
[`packages/oneclient_common/src/paths.rs`](../packages/oneclient_common/src/paths.rs).
The active root is **not** built with `ProjectDirs`; it is built from
`directories::BaseDirs::data_dir()` plus two explicit components:

```rust
const QUALIFIER: &str = "org";
const ORGANIZATION: &str = "Polyfrost";
// APPLICATION = "OneClient" (release) or "OneClient-dev" (debug)

fn organization_dir() -> PathBuf {
    BaseDirs::new().data_dir().join(ORGANIZATION)        // <data_dir>/Polyfrost
}
pub fn standard_dir() -> PathBuf {
    organization_dir()?.join(APPLICATION)                // <data_dir>/Polyfrost/OneClient[-dev]
}
```

`directories` is pinned to **6.0.0** (workspace
[`Cargo.toml`](../Cargo.toml), confirmed in `Cargo.lock`). In that version
`BaseDirs::data_dir()` resolves to:

| OS | `BaseDirs::data_dir()` (library behavior) |
| --- | --- |
| Windows | `{FOLDERID_RoamingAppData}` = **`%APPDATA%`** (the Roaming profile) |
| macOS | **`~/Library/Application Support`** |
| Linux | **`$XDG_DATA_HOME`** if set to an absolute path, otherwise **`~/.local/share`** |

The Windows choice is deliberate: an in-repo test
(`a_windows_install_roams_with_the_user` in `paths.rs`) asserts the resolved
organization path contains a `Roaming` component, so settings and saves roam
with the Windows user profile instead of living under non-roaming `Local`.

`default_dir()` is cached in a `OnceLock` and has one special case: if the
**legacy** `ProjectDirs` directory already contains `settings.json`, that
legacy directory is used instead of the standard one
(`resolve_default_dir` in `paths.rs`). The GUI then performs a one-time
migration out of it (see [1.6](#16-legacy-locations-and-automatic-adoption)).

### 1.3 Actual default locations per OS

These are the **real, code-derived** default roots for a release build. Debug
builds append `-dev` to the final folder name.

| OS | Default config + data root (release) | Debug root |
| --- | --- | --- |
| Windows 10/11 | `C:\Users\<you>\AppData\Roaming\Polyfrost\OneClient` (`%APPDATA%\Polyfrost\OneClient`) | `%APPDATA%\Polyfrost\OneClient-dev` |
| macOS | `/Users/<you>/Library/Application Support/Polyfrost/OneClient` | `…/Polyfrost/OneClient-dev` |
| Linux | `$XDG_DATA_HOME/Polyfrost/OneClient`, usually `/home/<you>/.local/share/Polyfrost/OneClient` | `…/Polyfrost/OneClient-dev` |

Important consequences:

- On **Linux the app does not use `~/.config` (`XDG_CONFIG_HOME`)** for its
  settings. `settings.json` lives under the XDG *data* directory, in the same
  root as the database.
- On **macOS the app does not use `~/Library/Preferences`,
  `~/Library/Caches`, or `~/Library/Logs`** for its own data. Everything is
  under `Application Support/Polyfrost/OneClient` (the one exception is the
  crash file, [4.3](#43-panics-crash-files-and-sentry)).
- On **Windows the active root is Roaming `%APPDATA%`**, not `%LOCALAPPDATA%`.
  `%LOCALAPPDATA%` only appears in the legacy `ProjectDirs` path and the
  system temp directory.

### 1.4 Complete on-disk map

Every function below is in
[`paths.rs`](../packages/oneclient_common/src/paths.rs). "Root" means the
effective config/data root (identical by default; see
[1.5](#15-config-directory-vs-data-directory-relocation) for the split after
relocation).

#### Root-level files

| Path (relative to root unless absolute) | Helper | Purpose |
| --- | --- | --- |
| `settings.json` | `settings_file()` / `SETTINGS_FILE` | Launcher settings ([§2.1](#21-settingsjson)) |
| `settings.json.corrupt` | `damaged_settings_file()` | A syntactically invalid `settings.json` is moved aside to this name |
| `auth.json` | `auth_file()` | Credential/account store ([§2.5](#25-authjson)) |
| `user_data.db` | `database_file()` / `DATABASE_FILE` | Main SQLite database ([§5](#5-database-user_datadb)) |
| `ipc.sock` | `ipc_socket()` | Unix domain socket for single-instance/CLI IPC (Unix only) |
| `ipc.lock` | `ipc_lock()` / `IPC_LOCK` | `flock`-style lock guarding the Unix socket (Unix only) |

#### Root-level directories

| Directory | Helper | Purpose |
| --- | --- | --- |
| `logs/` | `logs_dir()` | Launcher log files (release builds; [§4.1](#41-log-targets-and-files)) |
| `shaders/` | `shader_cache_dir()` | Freya/Skia shader cache (passed to `LaunchConfig::with_shader_cache_dir`) |
| `themes/` | `themes_dir()` | Custom theme JSON files, `<id>.json` ([§2.6](#26-themes-and-other-json-state)) |
| `local-skins/<account-uuid>/` | `local_skin::directory()` in [`local_skin.rs`](../packages/oneclient_core/src/local_skin.rs) | Offline-account skin/cape wardrobe (`wardrobe.json`, `skin.json`, PNGs) |
| `clusters/` | `clusters_dir()` | One folder per cluster/instance (`clusters/<folder_name>/`) |
| `.trash/` | `cluster_trash_dir()` | Cluster folders deleted from the UI are moved here first |
| `.import/` | `import_staging_dir()` | Staging area for modpack/archive imports |
| `.reset-backups/` | `cluster_reset_backups_dir()` | Files moved aside by a cluster reset, named `<cluster-id>-<folder>-<timestamp>` |
| `.minecraft/` | `shared_minecraft_dir()` | The shared Minecraft game directory used by non-isolated clusters |
| `shared/<group>/` | `shared_groups_dir()` / `shared_group_dir()` | Per shared-folder-group game directories |
| `metadata/` | `metadata_dir()` | All downloaded game/Java/package data |
| `metadata/java/` | `java_dir()` | Managed Java runtimes and downloaded archives ([§6](#6-java-runtime-discovery-and-management)) |
| `metadata/packages/` | `packages_cache_dir()` | Content-addressed package cache (`<type>/<provider>/<project>/<version>/…`) |
| `metadata/caches/` | `caches_dir()` | General caches |
| `metadata/caches/bundles/` | `bundles_dir()` | Bundle catalog cache (`metadata.json`, downloaded bundles) |
| `metadata/caches/images/` | `images_cache_dir()` | Cached remote images; `images/local/` holds user-imported icons |
| `metadata/caches/profiles/` | `profiles_cache_dir()` | Cached provider profiles |
| `metadata/caches/translations/` | `translations::cache_dir()` in [`translations.rs`](../packages/oneclient_app/src/translations.rs) | Downloaded language manifests (`manifest.json`, `oneclient.json`) |
| `metadata/versions/` | `versions_dir()` | Minecraft version manifest cache (`versions.json`, `version-arts.json`) |
| `metadata/libraries/` | `libraries_dir()` | Minecraft/loader libraries (also `libraries/oneforall/local-skin/` agents) |
| `metadata/natives/` | `natives_dir()` | Extracted LWJGL natives |
| `metadata/assets/` | `assets_dir()` | Minecraft assets (`indexes/`, `objects/`) |
| `metadata/resources/` | `legacy_assets_dir()` | Legacy (pre-assets) resources |
| `shares/` | `sharing::sharing_dir()` in [`sharing/mod.rs`](../packages/oneclient_core/src/sharing/mod.rs) | Share export state: `published.json`, `linked.json`, `published/`, `incoming/` |
| `sync/` | `sync::sync_dir()` in [`sync/mod.rs`](../packages/oneclient_core/src/sync/mod.rs) | Cloud-sync ledgers: `state.json`, `settings.json`, `deleted.json` |
| `backups/` (next to the DB) | `backup::dir()` in [`backup.rs`](../packages/oneclient_db/src/backup.rs) | Pre-migration and reset database snapshots ([§5.4](#54-automatic-backups-restore-and-reset)) |

Cluster folders additionally contain Minecraft's own layout when a cluster is
**isolated/dedicated** (a `.dedicated_directory` marker file makes the cluster
folder its game directory): `mods/`, `config/`, `saves/`, `screenshots/`,
`logs/latest.log`, `crash-reports/`, `options.txt`, etc. Non-isolated clusters
run against the shared `.minecraft/` or a `shared/<group>/` directory. Marker
files `.shared_group`, `.shared_packs`, and `.instance.json` are documented in
`paths.rs`.

### 1.5 Config directory vs data directory (relocation)

`paths.rs` keeps two overridable roots:

- `config_dir()` — holds `settings.json`, `auth.json`, themes, local skins,
  logs, shaders, and IPC files.
- `data_dir()` — holds the database, clusters, `metadata/`, shares, sync, etc.
  It defaults to `config_dir()`.

In normal operation only the **data** root is ever redirected at runtime:

- `LauncherSettings.data_dir` (an absolute path or `null`) is read during
  startup and applied with `paths::set_data_dir(...)` in
  [`oneclient_app/src/main.rs`](../packages/oneclient_app/src/main.rs) and in
  the CLI's headless `locate()`
  ([`oneclient_cli/src/bin/oneclient/headless.rs`](../packages/oneclient_cli/src/bin/oneclient/headless.rs)).
- The user picks this folder in onboarding or settings, or via
  `oneclient setup --data-dir <PATH>` / `oneclient storage move <PATH>`.
  Validation and the "pick a subfolder called `OneClient` if the chosen folder
  is non-empty" rule live in
  [`settings/data_dir.rs`](../packages/oneclient_core/src/settings/data_dir.rs)
  (`FOLDER_NAME = "OneClient"`).
- The actual copy is performed by
  [`relocate.rs`](../packages/oneclient_core/src/relocate.rs). It copies the
  tree, writes a consistent database copy with `VACUUM INTO`, rewrites Java
  paths in the copy, repoints symlinks, and records
  `data_dir` + `previous_data_dir` in settings. A `.oneclient_migrating`
  marker in the destination marks an interrupted move.

The relocation code explicitly treats these as **config-owned names that stay
in the original config folder** (`config_owned_names` in `relocate.rs`):
`settings.json`, `settings.json.corrupt`, `auth.json`, `logs/`, `shaders/`,
`ipc.sock`, `ipc.lock`. The UI copy states it directly: *"Your settings and
sign-in stay where they are."* Therefore, after relocating the game data:

- the **config root** remains the default
  `%APPDATA%\Polyfrost\OneClient` (or OS equivalent) and still contains
  `settings.json` (which records the new data path) and `auth.json`;
- the chosen **data folder** contains `user_data.db`, `clusters/`,
  `metadata/`, etc.

`oneclient info` prints both `Data folder` and `Config folder`
([`run/about.rs`](../packages/oneclient_cli/src/run/about.rs)); use it when
unsure which root a machine is using.

`paths::set_launcher_dir()` overrides **both** roots, but in production code
it is only used by tests and dev helpers — there is **no CLI flag or
environment variable that changes the config root** (see
[§3.3](#33-variables-explicitly-not-used)).

### 1.6 Legacy locations and automatic adoption

Two older layouts exist in code:

1. **Legacy `ProjectDirs` location (auto-adopted).**
   `paths::legacy_dir()` is
   `ProjectDirs::from("org", "Polyfrost", "OneClient[-dev]").data_local_dir()`.
   With `directories` 6.0.0 the platform expansions are:

   | OS | `legacy_dir()` expansion (conventional per the `directories` 6 source) |
   | --- | --- |
   | Windows | `%LOCALAPPDATA%\Polyfrost\OneClient\data` (the crate appends `data` to the local project path) |
   | macOS | `~/Library/Application Support/org.Polyfrost.OneClient` (the crate builds the `org.Polyfrost.OneClient` bundle id as one path component) |
   | Linux | `$XDG_DATA_HOME/oneclient` (the Linux backend lowercases the application name and ignores qualifier/organization) |

   If that folder contains `settings.json` and the saved settings do not
   already choose a custom `data_dir`, the GUI calls
   `relocate::adopt_legacy_dir()` **before loading settings**
   (`main.rs`). It moves the whole folder to the standard root, rewrites Java
   paths in the database, repoints symlinks, and removes empty ancestor
   folders. On Unix it refuses to move while an `ipc.sock` there answers.

2. **OneClient v1 / old OneLauncher folder (import only).**
   The v1 importer looks at `BaseDirs::data_dir()/OneClient` — e.g.
   `%APPDATA%\OneClient` on Windows — and expects an old `user_data.db`
   ([`migration/oneclient_v1.rs`](../packages/oneclient_core/src/migration/oneclient_v1.rs)).
   It is **not** auto-moved; it is offered as an import source. Its root can
   be overridden with `ONECLIENT_V1_DIR` ([§3.1](#31-runtime-variables-read-by-the-appcli)).

The NSIS installer also contains a one-time **Tauri-era cleanup** (deleting an
old root Start Menu shortcut and a locked `OneClient.exe`, scheduled for
reboot removal) — see
[`packages/oneclient_app/Cargo.toml`](../packages/oneclient_app/Cargo.toml)
`[package.metadata.packager.nsis]` and
[build-and-release.md](./build-and-release.md#44-windows--nsis-sections).

### 1.7 Portable mode

**The launcher has no portable mode.** No code resolves data next to
`current_exe()`; `std::env::current_exe()` is used only to locate the binary
for shortcuts and the URL handler
([`oneclient_protocol/src/shortcut/mod.rs`](../packages/oneclient_protocol/src/shortcut/mod.rs),
[`oneclient_cli/src/run/cluster.rs`](../packages/oneclient_cli/src/run/cluster.rs)).
The only "portable" handling in the tree concerns **other** launchers'
portable installs (Prism/MultiMC `UserData/`, user-picked folders) during
import. To make OneClient's data live on another drive, use **Settings →
Launcher Folder → Change** or `oneclient storage move`, which relocates the
*data* root while config stays in the profile (see
[1.5](#15-config-directory-vs-data-directory-relocation)).

### 1.8 IPC and URL-scheme integration files

- **Unix:** the primary instance binds `<config>/ipc.sock` and holds
  `<config>/ipc.lock`
  ([`oneclient_cli/src/ipc.rs`](../packages/oneclient_cli/src/ipc.rs), `imp`
  module). The socket is created owner-only.
- **Windows:** IPC uses a named pipe, not `ipc.sock`:
  `\\.\pipe\org.polyfrost.OneClient.ipc-<user>` in release and
  `\\.\pipe\org.polyfrost.OneClient-dev.ipc-<user>` in debug, where `<user>`
  is the current SID with `USERNAME` as fallback (`ipc.rs`).
- **Linux URL handler:** at startup the app writes
  `$XDG_DATA_HOME/applications/oneclient-url-handler.desktop` (default
  `~/.local/share/applications/`) and runs `update-desktop-database` /
  `xdg-mime`
  ([`oneclient_protocol/src/register/linux.rs`](../packages/oneclient_protocol/src/register/linux.rs)).
  Under Flatpak (`FLATPAK_ID` set) registration is skipped.
- **Windows URL handler:** registration is per-user in
  `HKCU\Software\Classes\oneclient` (or `oneclient-dev`), including the
  `shell\open\command` value
  ([`register/windows.rs`](../packages/oneclient_protocol/src/register/windows.rs)).
- **macOS:** the scheme is declared by the bundled `Info.plist` and handled
  through LaunchServices.

---

## 2. Configuration files

### 2.1 `settings.json`

The launcher's own settings are a single **pretty-printed JSON** file named
**`settings.json`** in the **config root**
([`SETTINGS_FILE`](../packages/oneclient_common/src/paths.rs),
[`settings/store.rs`](../packages/oneclient_core/src/settings/store.rs)).

- Format: JSON, UTF-8, written atomically (`polyio::write_atomic`).
- Schema: [`LauncherSettings`](../packages/oneclient_core/src/settings/launcher.rs)
  with `#[serde(default)]`; unknown fields are ignored and missing fields get
  defaults. Field names are **snake_case exactly as written in Rust** (there
  is no `rename_all` on the struct).
- Versioning: `settings_version` is currently **`3`**
  (`CURRENT_SETTINGS_VERSION`). `migrate()` performs:
  - `< 2`: resets `allow_parallel_running_clusters` to `true`;
  - `< 3`: forgets a stored default heap size (`4096` or the machine-derived
    pre-v3 default) so memory is auto-detected again.
- Corruption handling (`store.rs`):
  - If the file is invalid JSON it is renamed to
    **`settings.json.corrupt`** and the launcher starts on defaults.
  - If the JSON parses but individual fields are wrong, each field is
    validated on its own (`salvaged_settings`): bad keys reset to default while
    valid keys — including `data_dir` — survive.
- Environment overrides are merged in memory and **never written back** to the
  file ([§2.3](#23-environment-overrides-of-settings-oneclient_setting_)).
- The CLI reads the same file through the same loader, so GUI and
  `oneclient config` always agree.

A minimal hand-written file can be as small as `{}`; every key is optional.

### 2.2 Launcher settings key reference

All keys below are fields of `LauncherSettings` in
[`settings/launcher.rs`](../packages/oneclient_core/src/settings/launcher.rs),
which is also the source of every default shown. "Restart" notes come from the
settings UI strings in
[`oneclient_app/lang/en_us.json`](../packages/oneclient_app/lang/en_us.json).

#### Core, privacy and updates

| Key | Type / default | Meaning |
| --- | --- | --- |
| `settings_version` | integer, `3` | Schema version; migrated automatically, do not hand-edit. |
| `log_debug` | bool, `false` | Use the `debug` log directives instead of the default `info`/`warn` set. Applied at logger init, so **requires a restart** (UI: "Log Debug Info"). See [§4.2](#42-filter-directives-and-rust_log-examples). |
| `auto_update` | bool, `true` | Startup update behavior. When `true`, the startup check runs with auto-install enabled (no in-app prompt before download/install); when `false`, the user is prompted first. Manual "Check for updates" always prompts. See [§8](#8-updates). |
| `crash_reporting` | bool, `true` | Send crash/error events to Sentry. Applied when reporting initializes at startup (restart to change). Also forced off when ToS were declined. |
| `discord_enabled` | bool, `true` | Enable Discord Rich Presence (`DiscordRpc::spawn(settings.discord_enabled)`). |
| `max_concurrent_requests` | integer, `25` | Persisted concurrency setting. **Note:** the HTTP client's own in-flight semaphore is a fixed **64** (`MAX_INFLIGHT_REQUESTS` in [`oneclient_net/src/service.rs`](../packages/oneclient_net/src/service.rs)); this key is stored and env-overridable but is not currently wired to that semaphore. |
| `cloud_sync` | bool or `null`, `null` | User's cloud-sync preference (`null` = not chosen). The sync engine itself is only built for signed-in Microsoft accounts. |
| `nightly_bundles` | bool, `false` | Content channel switch: bundle catalog is fetched from `oneclient/bundles/nightly/metadata.json` instead of `…/stable/…` ([`bundles/manager.rs`](../packages/oneclient_content/src/bundles/manager.rs)). This is **not** the app-update channel. |

#### Launching and window/UI behavior

| Key | Type / default | Meaning |
| --- | --- | --- |
| `global_game_settings` | object | The default [`GameSettingsProfile`](#24-game-settings-profiles-memory-java-jvmgame-args) inherited by every cluster. |
| `allow_parallel_running_clusters` | bool, `true` | Allow more than one cluster/game to run at once (v1→v2 migration resets this to `true`). |
| `launch_behaviour` | string enum, `"keep_visible"` | What the launcher window does while a game runs: `keep_visible`, `hide_while_playing`, or `close_launcher` (`LaunchBehaviour`). |
| `open_game_log_on_launch` | bool, `true` | Switch the UI to the live game-log view when a cluster starts. |
| `live_log_lines` | integer, `20000` | Newest game log lines kept in the in-memory live view; `0` keeps the whole session. The full game log is always on disk (`DEFAULT_LIVE_LOG_LINES`). |
| `run_in_background` | bool, `true` on macOS, `false` elsewhere | Keep the launcher alive after all windows close. (Mac apps stay in the Dock by platform convention.) |
| `show_tray_icon` | bool, `true` | Show the system tray icon/menu. |
| `dynamic_background_enabled` | bool, `true` | Enable the animated/parallax home background. |
| `start_maximized` | bool, `false` | Open the main window maximized (restart to apply). |
| `hide_title_bar_buttons` | bool, `false` | Hide min/max/close buttons (for tiling window managers). |
| `window_frame_fix` | bool or `null`, `null` | **Windows only.** `null` auto-detects the GPU frame workaround; `true`/`false` forces it. |
| `animations_enabled` | bool, `true` | Enable UI animations/transitions. |
| `theme` | string, `"dark"` | Active theme id; built-ins include `dark` and system-aware ids such as `system:minecraft-dark`; custom ids come from `themes/*.json`. |
| `accent_color` | string or `null`, `null` | Optional accent color override (CSS/hex-style string consumed by the theme engine). |
| `language` | string or `null`, `null` | Language code (e.g. `en_us`, `de_DE`); `null` follows the system locale via `sys-locale`. |
| `view_states` | object map, `{}` | Per-view UI state: `{ "<view-key>": { "layout": "grid"|"list", "sort": "<id>?", "filters": { … } } }` (`ViewState`). |

#### Onboarding, terms and release bookkeeping

These keys record UI/onboarding state rather than tuning runtime behavior:

| Key | Default | Meaning |
| --- | --- | --- |
| `seen_onboarding` | `false` | Whether the first-run wizard was completed. |
| `skip_microsoft_java` | `false` | User opted out of the Microsoft-Java migration/offer. |
| `microsoft_java_migrated` | `false` | One-time Microsoft-Java auto-install migration completed. |
| `accepted_tos_version` | `0` | Accepted terms-of-service version. |
| `accepted_privacy_version` | `0` | Accepted privacy-policy version. |
| `declined_tos` | `false` | User declined the terms; enables the network gate in [§7.3](#73-terms-of-service-network-gating). |
| `seen_versions` | `[]` | MC versions the user has already seen in onboarding/version lists. |
| `seen_changelog_version` | `null` | Last launcher version whose changelog was shown. |
| `acknowledged_disable_warnings` | `[]` | Warning dialogs the user dismissed permanently. |
| `pending_release_migrations` | `[]` | Content/release migrations not yet applied. |

#### API keys and custom endpoints

| Key | Type / default | Meaning |
| --- | --- | --- |
| `modrinth_api_key` | string or `null`, `null` | Optional Modrinth personal token; sent as `Authorization` on Modrinth requests (`NetConfig::modrinth_headers`). |
| `curseforge_api_key` | string or `null`, `null` | Override for the built-in CurseForge API key; sent as `x-api-key` only to `curseforge.com`/`forgecdn.net` hosts. Blank falls back to the embedded key. The embedded key value is a secret and is intentionally not reproduced here; see `CURSEFORGE_API_KEY` in [`constants.rs`](../packages/oneclient_common/src/constants.rs). |
| `custom_api_endpoint` | string or `null`, `null` | Overrides the **metadata API** base (`METADATA_API_URL`, default `https://meta.polyfrost.org`). Despite the generic name, in [`settings/mod.rs`](../packages/oneclient_core/src/settings/mod.rs) it is passed as the `metadata_api_url` argument. |
| `custom_meta_url_base` | string or `null`, `null` | Overrides the **bundles/versions/TOS data host** (`META_URL_BASE`, default `https://data-v2.polyfrost.org`); trailing `/` is trimmed. |
| `custom_plus_endpoint` | string or `null`, `null` | Overrides the **Poly+ backend** (`PLUS_BACKEND_URL`, default `https://plus.polyfrost.org`) used for chat, friends, cosmetics and its websocket. |

Blank/whitespace values are treated as absent and restore the compiled
defaults (`NetConfig::with_overrides` in
[`oneclient_net/src/config.rs`](../packages/oneclient_net/src/config.rs)).

#### Data location

| Key | Type / default | Meaning |
| --- | --- | --- |
| `data_dir` | path string or `null`, `null` | The relocated **data** root ([§1.5](#15-config-directory-vs-data-directory-relocation)). `null` means the default root. |
| `previous_data_dir` | path string or `null`, `null` | The old root kept after a move, used by **Storage → Discard old files** and leftover reporting. |

### 2.3 Environment overrides of settings (`ONECLIENT_SETTING_*`)

Every `settings.json` key can be overridden **for the running process** with an
environment variable of the form:

```text
ONECLIENT_SETTING_<UPPER_SNAKE_CASE_KEY>
```

The prefix is `ENV_PREFIX = "ONECLIENT_SETTING_"` in
[`settings/store.rs`](../packages/oneclient_core/src/settings/store.rs).
Values are parsed as JSON first and fall back to a plain string, so both of
these work:

```powershell
$env:ONECLIENT_SETTING_THEME = "light"
$env:ONECLIENT_SETTING_MAX_CONCURRENT_REQUESTS = "10"
$env:ONECLIENT_SETTING_LOG_DEBUG = "true"
```

```sh
ONECLIENT_SETTING_THEME=light oneclient_app
ONECLIENT_SETTING_VIEW_STATES='{"Home":{"layout":"list"}}' oneclient_app
```

Rules from `with_overrides`:

- The key must match a real `LauncherSettings` field after lowercasing; an
  invalid value is ignored with a warning and the saved value is kept.
- Overrides live only in memory. When settings are next saved, overridden
  keys keep whatever the file already had (or are removed if the file never
  had them) — environment overrides are **never persisted**.
- Nested fields (for example inside `global_game_settings`) must be supplied
  as a complete JSON object for that top-level key; there is no
  double-underscore nesting syntax.

### 2.4 Game settings profiles (memory, Java, JVM/game args)

Per-cluster game settings and the global default are the same struct,
[`GameSettingsProfile`](../packages/oneclient_cluster/src/profile.rs). The
global profile is serialized inside `settings.json` as
`global_game_settings`; each cluster profile is a row in the
`setting_profiles` table ([§5.3](#53-tables-and-entities)). Clusters reference
a profile by name (`clusters.setting_profile_name`); missing fields inherit
from the global profile via `merge_global`.

| Field | Stored as | Default (global) | Meaning |
| --- | --- | --- | --- |
| `name` | `setting_profiles.name` (PK) | `"Global"` (`GLOBAL_PROFILE_NAME`) | Profile name. |
| `java_path` | `java_path` (FK → `java_versions.absolute_path`) | `null` = auto-select | Path to a Java executable or Java home; `"auto"` clears it in the CLI. |
| `resolution` | JSON text `{width,height}` | `null` | Override game window size; the standalone `Resolution` type itself defaults to 854×480 when constructed without data. |
| `force_fullscreen` | integer bool | `Some(false)` | Start fullscreen. |
| `mem_max` | integer MB | `null` → auto | Maximum heap in **MiB** (`-Xmx<mem>M`). When `null`, the launcher computes a default from total RAM: 1536 MB under 6 GB, 2048 MB under 8 GB, 3072 MB under 12 GB, otherwise 4096 MB (`default_mem_max_for_total` in [`memory.rs`](../packages/oneclient_common/src/memory.rs)). |
| `launch_args` | text | `null` | Extra **JVM** arguments, whitespace-split (e.g. `-Xss4M`). |
| `game_args` | text | `null` | Extra **Minecraft** arguments appended after the version's own game args. |
| `launch_env` | text | `null` | Extra child-process environment as whitespace-separated `KEY=value` pairs (`FOO=1 BAR=two`). |
| `hook_pre` | text | `null` | Command run before the game starts (in the game directory). |
| `hook_wrapper` | text | `null` | Wrapper command the Java invocation is run through (e.g. `gamescope`). |
| `hook_post` | text | `null` | Command run after the game exits. |
| `os_extra` | JSON text | object | OS-specific extras: `gpu` (GPU preference id), Linux-only `enable_gamemode` (default `true`) and `enable_mangohud` (default off), plus a flattened `unknown` map that preserves keys from newer builds. |
| `browser_update_mode` | text | `"prompt"` | Update behavior for browser-installed packages: `automatic`, `skip`, or `prompt` (`PackageUpdateMode`). |
| `copy_mod_files` | integer bool | `Some(false)` | Copy mods into the instance instead of hard-linking from the cache. |

How these reach the JVM (see
[`oneclient_mc/src/arguments.rs`](../packages/oneclient_mc/src/arguments.rs)
and
[`oneclient_core/src/game/launch.rs`](../packages/oneclient_core/src/game/launch.rs)):

- `-Xmx<mem_max>M` is always appended; `-Xms<min(mem_max,512)>M` is added by
  the performance-flag builder.
- The launcher chooses G1GC for Java 8+ unless the user supplied a collector
  flag, and may choose ZGC for Java 21+ on big heaps/many cores with enough
  headroom. User JVM args are appended after the generated flags, so explicit
  `-Xmx`/collector options win.
- Java 21+ gets `--add-modules=jdk.incubator.vector`.
- The child environment has `_JAVA_OPTIONS` **removed**, AppImage-injected
  variables stripped, and `LC_ALL=C.UTF-8` set on Unix; `launch_env` pairs
  are applied afterwards, followed by `POLYPLUS_TOKEN` /
  `POLYPLUS_TOKEN_PROFILE` when Poly+ launch auth exists.
- A JVM crash log path is forced to
  `<cluster>/crash-reports/hs_err_pid<pid>.log` via `-XX:ErrorFile=…`.
- On Linux, Wayland-only JVM flags are added based on `DISPLAY` /
  `WAYLAND_DISPLAY`.

The same keys are scriptable with `oneclient config game`
(`memory`, `java`, `jvm-args`, `game-args`, `env`, `resolution`,
`fullscreen`, `hook-pre`, `hook-wrapper`, `hook-post`, `gpu`, `gamemode`,
`mangohud`, `update-mode`), defined in
[`oneclient_cli/src/run/settings.rs`](../packages/oneclient_cli/src/run/settings.rs).

### 2.5 `auth.json`

[`oneclient_auth/src/store.rs`](../packages/oneclient_auth/src/store.rs)
persists a `CredentialsStore` to **`auth.json`** in the config root:

```json
{
  "users": { "<account-uuid>": { "…MinecraftAccount fields…": "…" } },
  "default_user": "<uuid or null>"
}
```

It contains Microsoft/Minecraft tokens and offline accounts, so it is written
with owner-only permissions (`write_json_atomic_private` /
`polyio::set_owner_only`). A missing or unreadable file yields an empty store
rather than an error. Treat this file as a secret when sharing diagnostics;
the launcher's log redaction censors tokens and secret-looking environment
keys, but `auth.json` itself should never be uploaded.

### 2.6 Themes and other JSON state

- **Themes:** each custom theme is `<config>/themes/<id>.json` containing a
  serialized `Theme` (dark/light variants). Themes are created, imported,
  exported and deleted from Settings → Appearance
  ([`oneclient_app/src/theme/mod.rs`](../packages/oneclient_app/src/theme/mod.rs)).
- **Local skins:** `<config>/local-skins/<uuid>/wardrobe.json` and
  `skin.json` plus PNG textures
  ([`local_skin/library.rs`](../packages/oneclient_core/src/local_skin/library.rs)).
- **Caches (not configuration):** `metadata/caches/` holds regenerable JSON
  such as `changelog.json`, `TERMS.json`, `improvements.json`,
  `disable-warnings.json`, bundle/version manifests, and translation
  manifests. Deleting the cache subdirectories only forces re-downloads.
- **Share/sync ledgers:** `shares/published.json`, `shares/linked.json`,
  `sync/state.json`, `sync/settings.json`, `sync/deleted.json` track
  import/export and cloud-sync state.

### 2.7 Changing settings from the CLI

```sh
oneclient config list            # all settings (add --json)
oneclient config get theme
oneclient config set theme light
oneclient config set max_concurrent_requests 10
oneclient config reset theme
oneclient config game show
oneclient config game set memory 4096
oneclient config game set java auto
```

These operate on the same `settings.json` and `setting_profiles` rows as the
GUI. `oneclient info` prints the version, OS/kernel, CPU, total RAM, and the
resolved data/config folders.

---

## 3. Environment variables

The app does **not** use a `.env` file at runtime. The only `.env` files in
the repository are the commented-out developer templates
[`packages/oneclient_db/.env`](../packages/oneclient_db/.env) and
[`.env.template`](../packages/oneclient_db/.env.template) for sqlx-cli.
Variables below are read from the process environment.

### 3.1 Runtime variables read by the app/CLI

| Variable | Default when unset | Effect | Read at |
| --- | --- | --- | --- |
| `RUST_LOG` | built-in directives (see [§4.2](#42-filter-directives-and-rust_log-examples)) | Full tracing filter; when set and non-empty it **replaces** the built-in directives entirely. Also honored by the CLI's stderr logger. | [`oneclient_core/src/logger.rs:182`](../packages/oneclient_core/src/logger.rs), [`oneclient_cli/src/bin/oneclient/main.rs:178`](../packages/oneclient_cli/src/bin/oneclient/main.rs) |
| `ONECLIENT_SETTING_<KEY>` | none | In-memory override of any `settings.json` key; never saved. See [§2.3](#23-environment-overrides-of-settings-oneclient_setting_). | [`settings/store.rs:28`](../packages/oneclient_core/src/settings/store.rs) |
| `ONECLIENT_DISABLE_AUTOUPDATE` | unset (updates enabled) | Set to `1` to make `can_self_update()` false; the app then only shows a manual-update notice. Also used by the CLI integration tests. | [`oneclient_cli/src/update.rs:15`](../packages/oneclient_cli/src/update.rs) |
| `ONECLIENT_DISABLE_JAVA_AUTOINSTALL` | unset | Set to `1` to disable the startup Microsoft-Java silent auto-install. | [`oneclient_app/src/microsoft_java.rs:293`](../packages/oneclient_app/src/microsoft_java.rs) |
| `ONECLIENT_GPU_CACHE_BYTES` | `134217728` (128 MiB) | Freya/Skia GPU resource cache size in bytes (parsed as `usize`). | [`oneclient_app/src/main.rs:331`](../packages/oneclient_app/src/main.rs) |
| `ONECLIENT_LAUNCHER_EXE` | `current_exe()` | Absolute path of the launcher binary used when writing shortcuts and registering the URL handler (must be absolute). | [`oneclient_protocol/src/shortcut/mod.rs:75`](../packages/oneclient_protocol/src/shortcut/mod.rs) |
| `ONECLIENT_PLUS_URL` | compiled `https://plus.polyfrost.org` | **Debug builds only** (`cfg!(debug_assertions)`): overrides the Poly+ base URL. Release builds ignore it; use the `custom_plus_endpoint` setting instead. | [`oneclient_polyplus/src/lib.rs:244`](../packages/oneclient_polyplus/src/lib.rs) |
| `ONECLIENT_SHARE_DIR` | unset → HTTP share backend | If set to a non-empty directory, share import/export uses a **local folder store** instead of the remote service. | `SHARE_DIR_ENV` in [`sharing/mod.rs:35`](../packages/oneclient_core/src/sharing/mod.rs) |
| `ONECLIENT_SYNC_DIR` | unset → HTTP sync backend | If set to a non-empty directory, cloud sync uses a **local folder store** instead of the remote service. | `SYNC_DIR_ENV` in [`sync/mod.rs:36`](../packages/oneclient_core/src/sync/mod.rs) |
| `ONECLIENT_FAKE_STORAGE` | unset | **Debug builds only.** `empty`, `clean`, or `full` returns a fixture storage report and skips cleanup, for UI development. | [`storage.rs:454,564`](../packages/oneclient_core/src/storage.rs) |
| `ONECLIENT_V1_DIR` | `<BaseDirs data>/OneClient` | Override the old OneClient v1 / old OneLauncher root scanned by the importer. | [`migration/oneclient_v1.rs:17`](../packages/oneclient_core/src/migration/oneclient_v1.rs) |
| `VANILLA_MC_DIR` | platform `.minecraft` (`%APPDATA%\.minecraft`, `~/Library/Application Support/minecraft`, `~/.minecraft`) | Override the vanilla Minecraft root used by the importer. | [`migration/vanilla.rs:64`](../packages/oneclient_core/src/migration/vanilla.rs) |
| `PRISM_DIR` | standard PrismLauncher/PolyMC roots (`<data>/PrismLauncher`, `<data>/PolyMC`, Flatpak paths) | Add an extra Prism-family launcher root for import detection. | [`migration/launchers/prism.rs:30`](../packages/oneclient_core/src/migration/launchers/prism.rs) |
| `MODRINTH_APP_DIR` | `<data>/ModrinthApp` | Override the Modrinth App root for import. | [`migration/launchers/modrinth_app.rs:27`](../packages/oneclient_core/src/migration/launchers/modrinth_app.rs) |
| `THESEUS_CONFIG_DIR` | `<data>/com.modrinth.theseus` | Older Theseus/Modrinth App config root override for import. | [`modrinth_app.rs:28`](../packages/oneclient_core/src/migration/launchers/modrinth_app.rs) |
| `JAVA_HOME` | unset | A Java home probed during system-Java discovery (`<JAVA_HOME>/bin/javaw.exe` or `bin/java`). | [`oneclient_java/src/locate.rs:109`](../packages/oneclient_java/src/locate.rs) |
| `PATH` | system PATH | Scanned for `java(.exe)` during Java discovery; also used to find `gamemoderun`/`mangohud` on Linux. The game process inherits the environment (with AppImage entries cleaned). | [`locate.rs:116,209`](../packages/oneclient_java/src/locate.rs), [`game/launch.rs:1337`](../packages/oneclient_core/src/game/launch.rs) |
| `USERPROFILE` | Windows profile | Adds `~/.jdks`, `~/.gradle/jdks`, `~/.m2/wrapper/dists`, `~/scoop/apps` to the Windows Java search roots. | [`locate.rs:87`](../packages/oneclient_java/src/locate.rs) |
| `HOME` | Unix home | Adds `~/Library/Java/JavaVirtualMachines`, `~/.jdks`, `~/.sdkman/...` (macOS) and `~/.jdks`, `~/.gradle/jdks`, `~/.sdkman/...` (Linux) to Java search roots. | [`locate.rs:144,185`](../packages/oneclient_java/src/locate.rs) |
| `SystemRoot` | `C:\Windows` fallback | Used by Windows Java platform probing when unset. | [`oneclient_java/src/platform.rs:235`](../packages/oneclient_java/src/platform.rs) |
| `USERNAME` | none | Fallback suffix for the Windows named-pipe endpoint if the current SID cannot be read. | [`oneclient_cli/src/ipc.rs:379`](../packages/oneclient_cli/src/ipc.rs) |
| `XDG_SESSION_TYPE` | unset | Set to `wayland` to detect a Wayland session (used for renderer/window workarounds). | [`oneclient_app/src/utils.rs:402`](../packages/oneclient_app/src/utils.rs) |
| `DISPLAY`, `WAYLAND_DISPLAY` | inherited | Read to decide Linux Wayland-only JVM arguments; the variables are otherwise inherited by the game. | [`game/launch.rs:667-668`](../packages/oneclient_core/src/game/launch.rs) |
| `APPIMAGE` | set by the AppImage runtime | Presence marks an AppImage install: required for Linux self-update and used to locate the real executable for shortcuts. | [`oneclient_cli/src/update.rs:23`](../packages/oneclient_cli/src/update.rs), [`shortcut/mod.rs:88`](../packages/oneclient_protocol/src/shortcut/mod.rs) |
| `APPDIR` | set by the AppImage runtime | When present, AppImage-injected variables (`LD_LIBRARY_PATH`, `PATH`, `XDG_DATA_DIRS`, Python/Qt/GStreamer vars, …) are stripped of `$APPDIR` entries before launching Java. | [`oneclient_common/src/process.rs:15-49`](../packages/oneclient_common/src/process.rs) |
| `FLATPAK_ID` | set inside Flatpak | Disables writing the `oneclient://` desktop handler and resolves the Flatpak wrapper executable for shortcuts. | [`register/linux.rs:19`](../packages/oneclient_protocol/src/register/linux.rs), [`shortcut/mod.rs:100`](../packages/oneclient_protocol/src/shortcut/mod.rs) |
| `PAGER` | built-in pager | Pager used by long CLI output (changelog, logs). | [`oneclient_cli/src/bin/oneclient/term.rs:73`](../packages/oneclient_cli/src/bin/oneclient/term.rs) |
| `LESS` | unset | If absent, the CLI supplies its own default `LESS` options for the pager. | [`term.rs:90`](../packages/oneclient_cli/src/bin/oneclient/term.rs) |

Standard Rust variables also apply even though the app does not read them by
name:

- **`RUST_BACKTRACE`** — the custom panic hook always force-captures a
  backtrace (`Backtrace::force_capture()` in
  [`logger.rs:245`](../packages/oneclient_core/src/logger.rs)), and the
  default hook output (which honors `RUST_BACKTRACE=1/full`) still runs after
  it. Setting `RUST_BACKTRACE=full` adds the standard verbose backtrace to
  stderr.
- **`RUST_LIB_BACKTRACE`** is not referenced.

### 3.2 Proxy variables (read by the HTTP stack)

The application code never constructs a proxy itself. The shared
[`RequestClient`](../packages/oneclient_net/src/service.rs) builds reqwest
0.13.5 clients with default system-proxy behavior, and the workspace enables
reqwest's **`system-proxy`** feature
([`Cargo.toml`](../Cargo.toml)). In the resolved dependency
(`hyper-util` 0.1.21 `client-proxy-system`), the system matcher reads the
standard variables:

- `HTTP_PROXY` / `http_proxy`
- `HTTPS_PROXY` / `https_proxy`
- `ALL_PROXY` / `all_proxy`
- `NO_PROXY` / `no_proxy`

and, when the `system-proxy` feature is on, also consults the **Windows
registry Internet Settings** and **macOS System Configuration** proxy
settings. On Linux, environment variables are the system-proxy source (there
is no GNOME/KDE proxy reader in this stack). There is no in-app proxy
setting; configure proxies through the OS or these variables.

### 3.3 Variables explicitly **not** used

To prevent documentation folklore:

- **`DATABASE_URL` is not read by the application or CLI.** The SQLite path is
  always derived from `paths::database_file()` and the connection string is
  built in code (`sqlite://<path>?mode=rwc`). The only `DATABASE_URL` mention
  is a **commented-out** line in
  [`packages/oneclient_db/.env.template`](../packages/oneclient_db/.env.template)
  for developers running sqlx-cli.
- **There is no `ONECLIENT_DATA_DIR` / `ONECLIENT_CONFIG_DIR` environment
  variable.** Data location is changed through `settings.json`
  (`data_dir`), `oneclient setup --data-dir`, or `oneclient storage move`.
  `ONECLIENT_SETTING_DATA_DIR` technically works as a process-only settings
  override ([§2.3](#23-environment-overrides-of-settings-oneclient_setting_)),
  but it is not a path bootstrap: the config file itself is still read from
  the default config root.
- **There is no `ONECLIENT_JAVA` / `JAVA_PATH` variable.** Java discovery
  uses `JAVA_HOME`, `PATH`, and hard-coded vendor locations; a specific
  runtime is chosen per profile (`java_path`).
- **There is no app-update channel variable.** The updater has one endpoint
  ([§8](#8-updates)); `nightly_bundles` is a content setting, not an
  environment variable.
- **`CI` is not read** anywhere in `packages/`.
- **`RUST_LOG` is the only logging environment variable** the code reads
  directly; there is no `ONECLIENT_LOG`/`ONECLIENT_DEBUG` variable (the
  `log_debug` setting is the persistent switch).

### 3.4 Compile-time / build-only variables

These are evaluated at build time via `env!` / `option_env!` and are not
runtime configuration:

| Variable | Effect | Source |
| --- | --- | --- |
| `ONECLIENT_SENTRY_DSN` | If set at compile time, overrides the baked-in Sentry DSN. Debug builds without it skip Sentry entirely. The default DSN is compiled into [`constants.rs`](../packages/oneclient_common/src/constants.rs) but is intentionally **not reproduced in this document**; treat any DSN as a secret. | `option_env!` in [`constants.rs:25`](../packages/oneclient_common/src/constants.rs), check in [`reporting.rs:54`](../packages/oneclient_core/src/reporting.rs) |
| `CARGO_PKG_VERSION`, `CARGO_PKG_HOMEPAGE` | Embedded into the user agent, log banner, IPC version check, Sentry release (`oneclient@<version>`), and UI labels. | multiple, e.g. [`service.rs:116`](../packages/oneclient_net/src/service.rs) |
| `CARGO_MANIFEST_DIR`, `OUT_DIR` | Build-script/codegen paths only. | [`oneclient_core/build.rs`](../packages/oneclient_core/build.rs), [`oneclient_app/build.rs`](../packages/oneclient_app/build.rs) |
| `PYTHON`, `JAVA_HOME`, `JAVAC`, `ONEFORALL_ASM_JAR` | Build-time only: build the offline-skin Java agent. See [development.md](./development.md). | [`oneclient_core/build.rs:11-36`](../packages/oneclient_core/build.rs) |

---

## 4. Logging, diagnostics and crash reporting

### 4.1 Log targets and files

Logging is initialized once by
[`oneclient_core/src/logger.rs`](../packages/oneclient_core/src/logger.rs)
(`init()` / `init_debug()`), called from the GUI's `main` **after** settings
are loaded so `log_debug` can choose the filter.

- **Stdout:** a `tracing_subscriber::fmt` stdout layer is always installed.
  On Windows the release GUI is built with `windows_subsystem = "windows"`,
  so there is no console window and stdout is generally not visible; the
  file and in-app console are the useful sinks.
- **File (release GUI only):** in `#[cfg(not(debug_assertions))]` builds the
  logger creates `<config>/logs/` and appends to

  ```text
  logs/<local RFC-3339 timestamp with ':' replaced by '-'>.log
  ```

  for example `logs/2026-12-31T15-04-05.123+01-00.log`. Files are plain text
  with ANSI disabled. A **new file is created on every launch**; the logger
  performs **no rotation, size cap, or deletion of old logs** (no cleanup code
  exists in `logger.rs`), so the folder can grow over time and can be cleared
  manually.
- **Debug GUI:** the file layer is compiled out
  (`#[cfg(debug_assertions)]` branch only installs stdout, the in-app console
  layer, and Sentry). `cargo run` therefore logs to the terminal, not
  `logs/`.
- **In-app console:** `logger::console` is a broadcast ring buffer feeding
  the developer **Log Console** window (Settings → Developer → Log Console).
  Nothing is captured while that window is closed.
- **CLI (`oneclient`):** the CLI binary does **not** use the file logger. It
  writes formatted logs to **stderr**, with `-v`/`-vv` selecting
  `info`/`debug` defaults and `RUST_LOG` overriding everything
  ([`bin/oneclient/main.rs:172-183`](../packages/oneclient_cli/src/bin/oneclient/main.rs)).
- **Game logs are separate:** Minecraft's own `logs/latest.log` lives in the
  game directory (shared `.minecraft` or the cluster folder), and the launcher
  additionally captures game stdout to
  `<clusters>/<folder>/cluster-output.log` (truncated each launch). These are
  not the launcher's `logs/` files.

### 4.2 Filter directives and `RUST_LOG` examples

When `RUST_LOG` is unset, the filter is built by `directives()` in
`logger.rs`:

- base level: **`info`** for normal startup, **`debug`** when
  `log_debug` is on (which also raises the base for unlisted dependencies to
  `info`);
- the launcher's own crates (`oneclient_app`, `oneclient_core`,
  `oneclient_net`, `oneclient_db`, `oneclient_java`, `oneclient_mc`,
  `oneclient_cluster`, `oneclient_auth`, `oneclient_content`,
  `oneclient_polyplus`, `oneclient_protocol`, `oneclient_discord`,
  `oneclient_events`, `oneclient_common`, `polyio`) are pinned to the app
  level;
- noisy dependencies (`reqwest`, `hyper`, `rustls`, `h2`, `sqlx::query`,
  `winit`, `zbus`, `quinn`, …) are pinned to `warn`;
- Freya/Torin/Ragnarok UI crates are pinned to `info`, with a few
  high-frequency UI targets forced back to `warn`.

Because `RUST_LOG` **replaces** the generated string, a bare `RUST_LOG=debug`
turns on debug for *everything* (including dependencies). More targeted
examples:

```sh
# Launcher crates at debug, dependencies left quiet
RUST_LOG="warn,oneclient_core=debug,oneclient_net=debug,oneclient_java=debug" oneclient_app

# Database troubleshooting (sqlx migrations/pool)
RUST_LOG="info,sqlx=debug,sqlx::query=info" oneclient_app

# HTTP request/response tracing
RUST_LOG="info,oneclient_net=trace,reqwest=debug" oneclient_app

# Everything the launcher would normally emit at debug, but via RUST_LOG
RUST_LOG="debug" oneclient_app
```

Invalid directives are caught: the app prints a warning and falls back to the
built-in default filter rather than failing to start. The active directive
string is exposed through `logger::active_directives()` and can be reloaded at
runtime with `set_filter` (the in-app console uses this).

### 4.3 Panics, crash files and Sentry

There are three layers of failure capture:

1. **Tracing panic hook** (`logger.rs`): logs the panic message and a
   force-captured backtrace with `tracing::error!(sentry = false, …)`. The
   `sentry = false` field prevents that specific event from being duplicated
   as a Sentry issue.
2. **Crash report file**
   ([`oneclient_app/src/crash_report.rs`](../packages/oneclient_app/src/crash_report.rs)),
   installed first in `main()`:
   - **Linux:** `$XDG_CACHE_HOME/OneClient-crash.txt`, usually
     `~/.cache/OneClient-crash.txt` (explicit `BaseDirs::cache_dir()`).
   - **Windows and macOS:** `std::env::temp_dir()/OneClient-crash.txt` —
     `%TEMP%\OneClient-crash.txt` on Windows, `$TMPDIR/OneClient-crash.txt`
     on macOS.
   The file contains the launcher version, OS/architecture, the startup
   **stage** (e.g. "finding the data folder", "opening the log file"), the
   panic, and a backtrace. On Windows release builds a native message box
   points the user at the file; Windows `abort()`/invalid-parameter failures
   are also captured via a native signal handler.
3. **Sentry**
   ([`oneclient_core/src/reporting.rs`](../packages/oneclient_core/src/reporting.rs)):
   initialized only when `crash_reporting` is enabled, ToS were not declined,
   and — in debug builds — `ONECLIENT_SENTRY_DSN` was provided at compile
   time. Options include release `oneclient@<version>`, environment
   `production`/`development`, `attach_stacktrace = true`, and
   `send_default_pii = false`. Dependency errors are attached as breadcrumbs
   but not reported as standalone events; events carrying `sentry = false`
   are dropped. The Sentry DSN is compiled into
   [`constants.rs`](../packages/oneclient_common/src/constants.rs) (override
   with the `ONECLIENT_SENTRY_DSN` build variable); **no DSN value is
   reproduced here**.

### 4.4 Collecting logs for a bug report

Recommended bundle of information:

1. Run **`oneclient info`** and include its output (version, OS kernel, CPU,
   RAM, data/config folders).
2. **Launcher log:** open the logs folder from the app with
   **Ctrl/Cmd+Shift+O** (shortcut in
   [`layout/animated_outlet.rs`](../packages/oneclient_app/src/layout/animated_outlet.rs)),
   which opens `<config>/logs/`, and attach the newest `.log`. Alternatively
   navigate to the folder in [§1.3](#13-actual-default-locations-per-os).
3. **Game log for a specific cluster:** in the cluster's **Logs** page use
   *Open folder*, or from the CLI:

   ```sh
   oneclient cluster "My World" log list
   oneclient cluster "My World" log show --tail 200
   oneclient cluster "My World" log upload        # uploads to mclo.gs and prints the link
   oneclient cluster "My World" log follow
   ```

   This covers `logs/latest.log`, `cluster-output.log`, and crash reports.
   The mclo.gs endpoint is `https://api.mclo.gs/1/log`
   ([`oneclient_cluster/src/logs/mclogs.rs`](../packages/oneclient_cluster/src/logs/mclogs.rs)).
4. If the launcher itself vanished, attach **`OneClient-crash.txt`** from the
   path in [4.3](#43-panics-crash-files-and-sentry).
5. Note whether the problem reproduces with a fresh
   `ONECLIENT_SETTING_LOG_DEBUG=true` run (or the **Log Debug Info** setting
   plus restart), which produces `debug`-level launcher logs.

Logs are passed through a censor layer
(`oneclient_cluster::logs::censor`) that masks usernames and secret-looking
environment values in generated command lines, but still review files before
posting them publicly. Never attach `auth.json`.

---

## 5. Database (`user_data.db`)

### 5.1 Location, connection and journaling

- **File:** **`user_data.db`** in the **data root**
  (`DATABASE_FILE` in `paths.rs`, opened from
  [`LauncherState::new`](../packages/oneclient_core/src/state.rs) via
  `oneclient_db::connect(paths::database_file()?)`).
- Default full path examples:
  - Windows: `%APPDATA%\Polyfrost\OneClient\user_data.db`
  - macOS: `~/Library/Application Support/Polyfrost/OneClient/user_data.db`
  - Linux: `~/.local/share/Polyfrost/OneClient/user_data.db`
  - After a data-folder move: `<chosen-data-folder>\user_data.db`.
- Sidecar files `user_data.db-wal`, `user_data.db-shm`, and
  `user_data.db-journal` are normal SQLite WAL artifacts in the same folder.
- Connection setup
  ([`oneclient_db/src/pool.rs`](../packages/oneclient_db/src/pool.rs)):
  - URL `sqlite://<canonical path>?mode=rwc`, `create_if_missing(true)`;
  - **WAL journal mode**;
  - **30-second busy timeout** (the comment notes antivirus/slow-disk
    contention);
  - pool size **4**;
  - parent directory created automatically;
  - migrations run immediately after the pool connects.

### 5.2 Migrations and the `.sqlx` cache

- Migrations are the **28 SQL files** in
  [`packages/oneclient_db/migrations/`](../packages/oneclient_db/migrations),
  embedded at compile time with `sqlx::migrate!()` and executed by
  [`oneclient_db/src/migrate.rs`](../packages/oneclient_db/src/migrate.rs).
  There is no other migrations directory in the workspace.
- Each migration runs inside sqlx's own migration bookkeeping table
  **`_sqlx_migrations`**. The migrator is configured with
  `set_ignore_missing(true)`, so a database touched by a **newer** build (which
  has migration versions this build does not ship) can still be opened by an
  older build.
- If pending migrations exist, the migrator first takes a **consistent
  snapshot** ([§5.4](#54-automatic-backups-restore-and-reset)); migration
  execution failures are retried up to **3 attempts** for
  `ExecuteMigration` errors.
- The repository-root **[`.sqlx/`](../.sqlx/)** directory contains **120
  offline query metadata files** (`query-<hash>.json`). These support the
  compile-time checked `sqlx::query!` / `query_as!` macros used throughout
  `oneclient_db` (and elsewhere) **without a live database** (SQLx offline
  mode). They are build-time artifacts only; the running app uses the
  embedded migrations and the real `user_data.db`, and the `.sqlx` folder is
  never read at runtime. The only `DATABASE_URL` in the repo is the commented
  developer template in `packages/oneclient_db/.env(.template)`.

### 5.3 Tables and entities

The initial schema is
[`20260525104022_initial_migration.sql`](../packages/oneclient_db/migrations/20260525104022_initial_migration.sql);
later migrations add columns, indexes and the tables below. Row structs live
in [`oneclient_db/src/models/`](../packages/oneclient_db/src/models) and SQL
in [`oneclient_db/src/dao/`](../packages/oneclient_db/src/dao).

| Table | Introduced | Purpose |
| --- | --- | --- |
| `java_versions` | initial | Known Java runtimes: `absolute_path` (PK), `major`, `version`, `vendor`, `os_arch`, plus later `is_jdk` and `probe_version` columns. |
| `setting_profiles` | initial | Named game-settings profiles (global + per cluster): Java path, resolution, fullscreen, `mem_max`, JVM/game args, env, hooks, OS extras, update mode, copy-mod-files; later migrations add `game_args`, `graphics_backend`, and `copy_mod_files`. The current `SettingProfileRow` maps all except `graphics_backend`; the live graphics backend is read/written through Minecraft `options.txt` (`game/game_options.rs`). |
| `clusters` | initial | Instances: id, name, `folder_name`, profile FK, MC version/loader/stage, timestamps, play time, linked modpack hash; later migrations add `kind`, `user_created`, `description`, `tags`, `cover_path`, bundle-takeover state and more. |
| `artifacts` | initial | Content-addressed artifact cache: hash PK, content type, disk path, file name, size. |
| `provider_releases` | initial | Provider (Modrinth/CurseForge) project/version metadata keyed to an artifact hash. |
| `cluster_artifacts` | initial | Links artifacts into clusters with enabled state, bundle/package provenance and timestamps; later adds seen-status and `added_at`. |
| `bundles` | initial | Remote bundle catalog cache (remote path, MC/loader, file names, etag, sync time). |
| `cluster_bundle_overrides` | initial | Per-cluster bundle package enable/disable/version overrides. |
| `package_metadata` | initial | Cached provider project metadata (title, author, icon, summary). |
| `game_sessions` | initial | Play sessions: cluster FK, start/end, exit code, allocated RAM, mod count, Java vendor/version. |
| `game_session_servers` | initial | Servers joined during a session. |
| `applied_migrations` | `20260715120000` | Application-level one-time migration markers (distinct from sqlx's `_sqlx_migrations`); some historical markers were later converted into `cluster_flags`. |
| `browser_package_updates` | `20260801120000` | Tracked updates for browser-installed packages. |
| `provider_release_dependencies` | `20260803140000` | Dependency edges between provider releases. |
| `cluster_optional_mods` | `20260817120000` | The optional-mod decision queue per cluster. |
| `release_migration_waitlist` | `20260918120000` (+ enabled flag migration) | Clusters waiting on a release/content migration. |
| `dismissed_provisions` | `20260930120000` | Provision prompts the user dismissed. |
| `cluster_bundle_type_opt_outs` | `20261001120000` | Per-cluster opt-outs for bundle content types. |
| `cluster_bundle_choices` | `20261005120000` | User's bundle choices for a cluster. |
| `cluster_bisect_sessions` | `20261009120000` | Mod-bisect sessions (the "find the problematic mod" feature). |
| `cluster_bisect_mods` | `20261009120000` | Mods participating in a bisect session. |
| `cluster_bisect_edges` | `20261010120000` | Enable/disable graph edges between bisect mods. |
| `cluster_bisect_suggestions` | `20261011120000` | Suggested next bisect steps. |
| `cluster_flags` | `20261024120000` | Generic per-cluster key/value flags (e.g. `reset-unfinished`, `bundle-java-override`). |

SQLx also creates and maintains **`_sqlx_migrations`** itself; it is not in
the migrations folder.

### 5.4 Automatic backups, restore and reset

[`oneclient_db/src/backup.rs`](../packages/oneclient_db/src/backup.rs)
implements the safety net:

- **Pre-migration snapshots:** before applying pending migrations, the
  database is copied with `VACUUM INTO` to

  ```text
  <data-root>/backups/user_data-YYYYMMDD-HHMMSS.db
  ```

  and only the newest **5** (`KEEP = 5`) are retained. A failed snapshot does
  not block startup.
- **Reset / restore never delete the old database outright.**
  - `reset()` moves the live DB to
    `backups/user_data-replaced-<timestamp>.db` and removes the
    `-wal`/`-shm`/`-journal` sidecars, leaving no database at the live path
    (the app recreates and migrates an empty one).
  - `restore()` first moves the current DB aside the same way, then copies
    the chosen snapshot into place.
- CLI equivalents
  ([`oneclient_cli/src/run/storage.rs`](../packages/oneclient_cli/src/run/storage.rs)):

  ```sh
  oneclient recovery snapshots
  oneclient recovery restore [SNAPSHOT] [--yes]   # newest when omitted
  oneclient recovery reset [--yes]
  ```

  The GUI has the same actions on the startup recovery/error screen
  ([`oneclient_app/src/recovery.rs`](../packages/oneclient_app/src/recovery.rs)).
  `recovery reset` only resets the **database**; game files in `clusters/`
  and the shared `.minecraft` are not deleted.

### 5.5 Manual backup and reset

**Back up while the app is closed** for a guaranteed-consistent copy:

1. Quit OneClient (and ensure `oneclient_app.exe` / `oneclient_app` is not
   running; the CLI/IPC single-instance lock otherwise indicates a live
   process).
2. Copy the entire data root, or at minimum `user_data.db` **together with**
   `user_data.db-wal` and `user_data.db-shm` if present. Copying only the
   `.db` while a WAL exists can lose the latest transactions.
3. The built-in `backups/` folder already contains consistent
   `VACUUM INTO` snapshots and is the preferred restore source.

**Manual reset:** with the app closed, delete (or rename) `user_data.db` and
its `-wal`/`-shm`/`-journal` sidecars. On next start the schema is recreated
empty and migrations run again; clusters/accounts in the database are gone,
but the on-disk `clusters/`, `metadata/`, and `.minecraft/` files remain
(orphaned content can be reclaimed with `oneclient storage clean`). For a
**full** reset including game files and settings, follow
[§9.2](#92-full-manual-clean-reset-per-os).

> **Warning:** deleting `user_data.db` is irreversible unless you have a
> snapshot or file backup. Accounts, cluster definitions, play sessions,
> per-cluster settings and bisect state live only in this database. The
> launcher's automatic reset moves the file into `backups/` instead of
> deleting it — prefer `oneclient recovery reset`.

---

## 6. Java runtime discovery and management

Java support lives in
[`packages/oneclient_java/`](../packages/oneclient_java).

**System discovery**
([`locate.rs`](../packages/oneclient_java/src/locate.rs)) scans, validates
(runs the runtime probe in `checker.rs`), de-duplicates and ranks candidates:

- **Windows:** `C:\Program Files\Java`, `C:\Program Files (x86)\Java`,
  Eclipse Adoptium, Amazon Corretto, Zulu, OpenJDK, Microsoft,
  `C:\ProgramData\chocolatey\lib`, plus `%USERPROFILE%\.jdks`,
  `~\.gradle\jdks`, `~\.m2\wrapper\dists`, `~\scoop\apps`, then `JAVA_HOME`
  and every `PATH` entry. The binary is `bin\javaw.exe` (the constant
  `JAVA_BIN` in `constants.rs`).
- **macOS:** `/Library/Java/JavaVirtualMachines`,
  `/System/Library/Java/...`, the JavaApplet plugin, Homebrew Cellar/opt,
  `~/Library/Java/JavaVirtualMachines`, `~/.jdks`, `~/.sdkman/...`, then
  `PATH`. The executable is `Contents/Home/bin/java`.
- **Linux:** `/usr/lib/jvm`, `/usr/lib64/jvm`, `/usr/lib32/jvm`, `/usr/java`,
  `/opt/jdk`, `/opt/jdks`, `/app/jdk`, `~/.jdks`, `~/.gradle/jdks`,
  `~/.sdkman/...`, then `PATH`.

Ranking (`compare_candidates`): builds with known GC bugs (below a vendor
patch floor) sort last, native architecture beats emulated, a JDK beats a
JRE, then newer version wins. A newer major never substitutes for the
requested major (`best_for_major`).

**Managed downloads**
([`install.rs`](../packages/oneclient_java/src/install.rs),
[`vendors/`](../packages/oneclient_java/src/vendors)):

- Providers, in order: **Microsoft, Zulu, Adoptium (Temurin), Corretto,
  Liberica, GraalVM, Mojang** (`runtime_providers()`).
- Vendor metadata endpoints are compiled into each provider, for example:
  - Adoptium: `https://api.adoptium.net/v3/...`
  - Zulu/Azul: `https://api.azul.com/metadata/v1/zulu/packages/`
  - Liberica: `https://api.bell-sw.com/v1/liberica/releases`
  - Corretto: `https://corretto.github.io/corretto-downloads/...` and
    `https://corretto.aws/...`
  - Microsoft: `https://aka.ms/download-jdk/microsoft-jdk-...`
  - GraalVM: `https://download.oracle.com/graalvm/...`
  - Mojang: `https://piston-meta.mojang.com/v1/products/java-runtime/.../all.json`
- The archive is downloaded to
  **`<data-root>/metadata/java/<package.name>`**, verified against the
  vendor checksum when one is published (missing/malformed checksums install
  unverified with a warning), extracted to
  **`<data-root>/metadata/java/<archive-stem>/`** via a `.extracting` staging
  directory, and the archive is deleted. On Unix missing executable bits are
  restored (`restore_executable_bits`).
- The chosen executable and metadata are upserted into the
  **`java_versions`** table. A recorded runtime whose executable disappeared
  is forgotten automatically.
- Removing a runtime from the UI/CLI calls
  `remove_installed_package`: only runtimes whose canonical path is inside
  `metadata/java/` are launcher-managed and have their files deleted;
  user-added JDKs elsewhere are removed from the list/DB but **never deleted
  from disk**.

**Selection per cluster/profile**
([`game/launch.rs`](../packages/oneclient_core/src/game/launch.rs),
[`service.rs`](../packages/oneclient_java/src/service.rs)):

1. `setting_profiles.java_path` (the profile's `java` setting) pins a runtime;
   `null` means auto. `runtime_for_profile` validates the pin.
2. If the pinned runtime has the wrong architecture for the game's natives,
   or no pin exists, the launcher resolves the required major from the
   Minecraft/loader metadata (`effective_java_major`) and calls
   `JavaService::prepare(major, native_ok, search_system, auto_install, …)`,
   which prefers a good recorded runtime, then a system scan, then a
   download/prompt.
3. A startup task may silently install the **Microsoft** runtime
   (`microsoft_java::spawn_auto_install`); it is gated by
   `ONECLIENT_DISABLE_JAVA_AUTOINSTALL=1`, the `skip_microsoft_java` setting,
   onboarding state, and the default vendor being Microsoft.
4. The CLI exposes the same management: `oneclient java list`,
   `java available [vendor]`, `java install <major>`, `java add <folder>`,
   `java remove <runtime>`.

Memory and JVM arguments are profile settings, not Java-folder settings —
see [§2.4](#24-game-settings-profiles-memory-java-jvmgame-args).

---

## 7. Network and services

### 7.1 Built-in hosts and URLs

The canonical constants are in
[`oneclient_common/src/constants.rs`](../packages/oneclient_common/src/constants.rs);
vendor-specific hosts are listed in [§6](#6-java-runtime-discovery-and-management).

| Service | Base URL / host | Constant / source |
| --- | --- | --- |
| Modrinth API | `https://api.modrinth.com` | `MODRINTH_API_URL` |
| Modrinth CDN | `https://cdn.modrinth.com/data/` | `MODRINTH_CDN_PREFIX` |
| CurseForge API | `https://api.curseforge.com/v1` (game id `432`) | `CURSEFORGE_API_URL` |
| Polyfrost metadata API | `https://meta.polyfrost.org` | `METADATA_API_URL` (overridable via `custom_api_endpoint`) |
| Polyfrost data/bundles/versions | `https://data-v2.polyfrost.org` | `META_URL_BASE` (overridable via `custom_meta_url_base`); bundle manifests under `/oneclient/bundles/{stable,nightly}/metadata.json`, TOS at `/oneclient/tos.json` |
| Poly+ backend (chat/friends/cosmetics + websocket) | `https://plus.polyfrost.org` | `PLUS_BACKEND_URL` (overridable via `custom_plus_endpoint`; debug env `ONECLIENT_PLUS_URL`); websocket at `<base>/session/.../websocket` |
| mclo.gs log paste | `https://api.mclo.gs/1` | `MCLOGS_API_URL` |
| SkyblockClient repo | `https://raw.githubusercontent.com/SkyblockClient/SkyblockClient-REPO/refs/heads/main/v1` | `SKYCLIENT_BASE_URL` |
| Crash-data rules | `https://raw.githubusercontent.com/Polyfrost/CrashData/refs/heads/main/crashes.json` | `CRASH_DATA_URL` |
| Terms / privacy | `https://polyfrost.org/legal/terms`, `/legal/privacy` | `TOS_URL`, `PRIVACY_URL` |
| Discord invite | `https://discord.com/invite/polyfrost` (also `https://discord.gg/polyfrost` in help UI) | `DISCORD_URL` |
| Discord Rich Presence | Local Discord IPC socket using the embedded public application id (`DISCORD_CLIENT_ID`); no remote gateway is opened by the launcher | [`oneclient_discord/src/lib.rs`](../packages/oneclient_discord/src/lib.rs) |
| Microsoft identity | `https://login.microsoftonline.com/consumers/oauth2/v2.0/{devicecode,authorize,token}` | [`oneclient_auth/src/msa.rs`](../packages/oneclient_auth/src/msa.rs) |
| Xbox Live | `https://user.auth.xboxlive.com/user/authenticate`, `https://xsts.auth.xboxlive.com/xsts/authorize` | `msa.rs` |
| Minecraft services | `https://api.minecraftservices.com/authentication/login_with_xbox`, `/minecraft/profile`, `/entitlements/mcstore` | `msa.rs` |
| Mojang | `https://sessionserver.mojang.com/session/minecraft/join`, `https://api.mojang.com/users/profiles/minecraft`, `https://textures.minecraft.net/texture/…` | `polyplus/session.rs`, `auth/online_username.rs`, `polyplus/api.rs` |
| Connectivity probes | `https://cp.cloudflare.com/generate_204`, `https://api.minecraftservices.com/`, `https://status.polyfrost.org/index.json` | [`oneclient_net/src/status.rs`](../packages/oneclient_net/src/status.rs) (8 s probe timeout) |
| Translations CDN | `https://translations.r2.polyfrost.org/oneclient/v1` | [`translations.rs`](../packages/oneclient_app/src/translations.rs) |
| App updates | `https://github.com/itsNasif/OneLauncher-Offline/releases/latest/download/latest.json` | `UPDATER_ENDPOINT` in [`oneclient_cli/src/update.rs`](../packages/oneclient_cli/src/update.rs) |
| Sentry ingest | Host derived from the compiled DSN (`…ingest.us.sentry.io`) | `SENTRY_DSN` in `constants.rs` (value redacted) |

Minecraft game downloads themselves come from the Mojang metadata hosts
resolved through the version manifests (libraries, `resources.download.minecraft.net`,
etc.).

### 7.2 HTTP client behavior, proxies and TLS

[`RequestClient::new`](../packages/oneclient_net/src/service.rs) builds two
reqwest clients (normal and HTTP/1-only) with:

- **connect timeout 10 s**, **read timeout 30 s**, overall request timeout
  **10 minutes**;
- user agent `OneClient <version> (<homepage>)`;
- rustls TLS (`tls_backend_rustls()`) with the **ring** crypto provider
  installed explicitly (`install_crypto_provider`); reqwest's
  `rustls-no-provider` feature uses the platform certificate verifier, while
  SQLx independently uses `tls-rustls-ring-native-roots`;
- system proxy enabled via the `system-proxy` feature — see
  [§3.2](#32-proxy-variables-read-by-the-http-stack);
- a global **64-slot** in-flight semaphore;
- retries: one transport-level retry by default (`RequestOptions.max_retries`),
  plus up to **6** retries on HTTP `429`/5xx with `Retry-After` (capped at
  60 s) or exponential backoff (500 ms × 2^n, capped at 30 s, plus jitter);
- CurseForge `x-api-key` injection restricted to `curseforge.com` /
  `forgecdn.net` hosts, with the header marked sensitive;
- runtime-replaceable `NetConfig` (API keys and custom bases) via `ArcSwap`,
  applied on every settings save.

### 7.3 Terms-of-service network gating

When the user declines the terms (`declined_tos = true`, mirrored into the
consent atomic at startup), the HTTP layer withholds requests to gated hosts
([`oneclient_common/src/consent.rs`](../packages/oneclient_common/src/consent.rs)):

- gated domains: **`polyfrost.org`** and **`sentry.io`** (including
  subdomains such as `plus.polyfrost.org` and the Sentry ingest host);
- explicitly allowed even after declining: **`data-v2.polyfrost.org`**,
  **`meta.polyfrost.org`**, **`status.polyfrost.org`** (needed for core
  version/bundle data and status);
- all other hosts (Modrinth, CurseForge, Microsoft/Xbox/Mojang, GitHub, …)
  are unaffected;
- unparseable/non-HTTP URLs fail closed.

---

## 8. Updates

The application self-updates through **`cargo-packager-updater` 0.2.3**
([`oneclient_cli/src/update.rs`](../packages/oneclient_cli/src/update.rs),
[`oneclient_app/src/updater.rs`](../packages/oneclient_app/src/updater.rs)):

- **Manifest:** a single endpoint,
  `…/releases/latest/download/latest.json` on the
  `itsNasif/OneLauncher-Offline` GitHub repository, verified with the
  embedded minisign public key (`UPDATER_PUBKEY`). There is **no beta/stable
  channel selector for the app itself**; the endpoint always points at the
  repository's *latest* release. (CI has separate nightly workflows and
  `nightly` build artifacts, and the **content bundle** channel is switched by
  the `nightly_bundles` setting, but neither changes this updater URL.)
- **When it runs:** after successful launcher startup
  (`events.rs` calls `spawn_update_check(settings.auto_update, …)`), from the
  CLI `oneclient self-update`, from the IPC `CheckUpdate` command, and from
  the debug page. With `auto_update = true` the startup check proceeds to
  download/install without the in-app prompt; manual checks always prompt.
  Startup failure also triggers a non-auto check that surfaces a rescue
  prompt.
- **Who can self-update** (`can_self_update`):
  - disabled in debug builds;
  - disabled when `ONECLIENT_DISABLE_AUTOUPDATE=1`;
  - on Linux, only when running as an **AppImage** (`APPIMAGE` env); deb/rpm
    installs get a manual-download notification instead;
  - Windows and macOS packaged installs are self-updatable.
- **Downloaded artifacts:**
  - **Windows:** the manifest's NSIS installer is downloaded into memory,
    written to **`%TEMP%\oneclient-update-<uuid>.exe`**, stale
    `oneclient-update-*.exe` files in temp are removed first, and the
    installer is launched with the updater's NSIS arguments (including
    `/NS`, plus passive/silent flags), after which the launcher sends itself
    a `Quit` IPC command. There is **no persistent downloaded-update folder
    inside the data directory**; the temp exe is the artifact location.
  - **macOS/Linux AppImage:** `Update::install(bytes)` lets
    cargo-packager-updater replace the bundle/AppImage in place.
- The NSIS installer's custom sections (wait-for-exit, old Tauri shortcut
  cleanup, VC++ redist check) are documented in
  [build-and-release.md](./build-and-release.md#44-windows--nsis-sections).

---

## 9. Reset, cleanup and uninstall

### 9.1 In-app / CLI reset and cleanup

| Goal | Mechanism | What is preserved / removed |
| --- | --- | --- |
| Reset one cluster | Cluster settings → Reset, or `oneclient cluster <c> reset` | Saves/screenshots/logs/crash-reports and dotfiles are kept; other changed files are moved to `.reset-backups/<id>-<folder>-<ts>/`; content is reinstalled. See [`clusters/reset.rs`](../packages/oneclient_core/src/clusters/reset.rs). |
| Delete a cluster | UI delete / `oneclient cluster rm` | Folder is moved to **`.trash/`** first (recoverable), not permanently deleted immediately. |
| Reclaim disk | Settings → Storage → Clean, or `oneclient storage clean [--cache] [--leftovers]` | Removes unreferenced package-cache files, unused natives and leftovers from old cluster content; `oneclient storage report [--json]` shows sizes per category. |
| Move data folder | Settings → Launcher Folder → Change, or `oneclient storage move <DIR>` / `--default` | Copies data root, migrates DB and Java paths; config/sign-in stay in place; old folder kept until `oneclient storage discard-old` / the settings "Old location" action. |
| Reset database | Recovery screen or `oneclient recovery reset` | DB moved to `backups/user_data-replaced-*.db`; game files untouched ([§5.4](#54-automatic-backups-restore-and-reset)). |
| Restore database | `oneclient recovery restore` | Current DB moved aside, snapshot copied into place. |
| Clear logs | Delete files in `<config>/logs/` manually | No built-in log rotation/cleanup; game logs can be removed via `oneclient cluster <c> log rm`. |

### 9.2 Full manual clean reset per OS

For a completely fresh state, quit the app and remove the folders below that
exist. **First run `oneclient info` if you used a custom data folder**, and
also remove that custom data directory (it contains the database,
`clusters/`, and `metadata/`).

**Windows (PowerShell paths):**

```text
%APPDATA%\Polyfrost\OneClient\                 # active config + default data root
%APPDATA%\Polyfrost\OneClient-dev\             # only if you ran debug builds
%LOCALAPPDATA%\Polyfrost\OneClient\            # legacy ProjectDirs location (if present)
%APPDATA%\OneClient\                           # old v1/OneLauncher data (import source; optional)
%TEMP%\OneClient-crash.txt                     # crash file
%TEMP%\oneclient-update-*.exe                  # leftover update installers
```

Optional per-user protocol registration: remove the
`HKCU\Software\Classes\oneclient` key (and `oneclient-dev` for debug). The
NSIS installer's program directory (typically under
`%LOCALAPPDATA%\Programs\…` or `Program Files`, depending on the installer
mode used by cargo-packager) is separate and removed by the uninstaller.

**macOS:**

```text
~/Library/Application Support/Polyfrost/OneClient/
~/Library/Application Support/Polyfrost/OneClient-dev/
~/Library/Application Support/org.Polyfrost.OneClient/   # legacy ProjectDirs location
$TMPDIR/OneClient-crash.txt
```

Drag **OneClient.app** to Trash to remove the program; the data folder above
is left behind by design. The `oneclient://` handler is registered by the app
bundle's `Info.plist` and disappears with the app.

**Linux:**

```text
${XDG_DATA_HOME:-~/.local/share}/Polyfrost/OneClient/
${XDG_DATA_HOME:-~/.local/share}/Polyfrost/OneClient-dev/
${XDG_DATA_HOME:-~/.local/share}/oneclient/               # legacy ProjectDirs location
${XDG_DATA_HOME:-~/.local/share}/applications/oneclient-url-handler.desktop
${XDG_CACHE_HOME:-~/.cache}/OneClient-crash.txt
```

If using the unofficial Flatpak manifest
([`distribution/flatpak/org.polyfrost.OneClient.yml`](../distribution/flatpak/org.polyfrost.OneClient.yml)),
the sandbox redirects XDG data/cache into
`~/.var/app/org.polyfrost.OneClient/`; remove that directory for a Flatpak
reset. Note the Flatpak manifest is not one of the shipped packager formats
(`nsis`, `app`, `dmg`, `deb`, `appimage`).

After deleting the active root, the next launch behaves like a fresh install
(onboarding, new empty `user_data.db`).

### 9.3 What uninstallers remove vs leave behind

- The cargo-packager **NSIS uninstaller** removes the installed program
  files, Start Menu/desktop shortcuts it created, and its registry
  uninstall entry. The committed NSIS configuration contains only a
  **pre-install** custom section ([`Cargo.toml`](../packages/oneclient_app/Cargo.toml));
  there is **no custom uninstall section and no instruction to delete
  `%APPDATA%\Polyfrost`**, so user data, `auth.json`, the database, clusters,
  logs and custom data folders are **left behind**.
- The **macOS `.app`/DMG** and **Linux deb/AppImage** packages likewise
  remove program files (the deb removes `/usr/bin/oneclient_app`, icons and
  the desktop file listed in the RPM/deb assets); they do not remove the
  per-user data directories above. The runtime-written
  `~/.local/share/applications/oneclient-url-handler.desktop` is user data
  and is not owned by the deb package.
- The Windows per-user URL-handler registry key
  (`HKCU\Software\Classes\oneclient`) is written by the app at runtime, not by
  the installer, and is therefore also left unless removed manually.
- This separation is intentional: uninstalling or upgrading the application
  never touches worlds, accounts, or the database; use [§9.2](#92-full-manual-clean-reset-per-os)
  when you explicitly want a clean slate.

---

## 10. See also

- [Getting Started](./getting-started.md) — first run, CLI overview, and the short "where data lives" summary.
- [FAQ](./faq.md) — common runtime, login, Java and launch problems.
- [Architecture](./architecture.md) — how the app, CLI, IPC, core services, database and crates interact.
- [Development](./development.md) — building, testing, `sqlx` offline data, and build-time environment variables.
- [Build & Release](./build-and-release.md) — installers, NSIS sections, signing, `latest.json`, and the release pipeline.
