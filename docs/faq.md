# FAQ & Troubleshooting

Answers to common questions about **OneClient / OneLauncher**, plus symptom-first
fixes for building, running, launching games, databases, networking, Discord,
updates and bug reporting.

This page is written from the source in this checkout (workspace version
**2.16.1**, see `[workspace.package]` in the root `Cargo.toml`). When a path,
environment variable or error message is quoted, it was taken directly from the
code. Items that could **not** be verified in this checkout are explicitly
marked.

For step-by-step setup see [Getting Started](getting-started.md), for hacking on
the code see [Development](development.md), for packaging details see
[Build & Release](build-and-release.md), for the full data/settings reference see
[Configuration & Data](configuration-and-data.md), and for the big picture see
[Architecture](architecture.md) and [Crates](crates.md).

---

## Contents

**FAQ**

1. [What are OneClient and OneLauncher?](#1-what-are-oneclient-and-onelauncher)
2. [How does this repository relate to Polyfrost and upstream OneLauncher?](#2-how-does-this-repository-relate-to-polyfrost-and-the-upstream-onelauncher-project)
3. [What is the private website repository?](#3-what-is-the-private-website-repository-onelauncher-website)
4. [Is it open source, and what does GPL-3.0 mean?](#4-is-oneclient-open-source-and-what-does-gpl-30-mean-for-me)
5. [What is it built with, and why Rust?](#5-what-is-it-built-with-and-why-rust)
6. [Which OSes, architectures and package formats are supported?](#6-which-operating-systems-architectures-and-package-formats-are-supported)
7. [What are clusters, profiles, bundles and content?](#7-is-this-a-minecraft-launcher-what-are-clusters-profiles-bundles-and-content)
8. [What are one-click modpacks and bundled content?](#8-what-are-one-click-modpacks-and-bundled-content)
9. [Do I have to install Java myself?](#9-do-i-have-to-install-java-myself)
10. [Where do releases and changelogs come from, and how does versioning work?](#10-where-do-releases-and-changelogs-come-from-and-how-does-versioning-work)
11. [Is there a command-line interface?](#11-is-there-a-command-line-interface)
12. [How do I contribute?](#12-how-do-i-contribute)
13. [How do I report a bug or request a feature?](#13-how-do-i-report-a-bug-or-request-a-feature)
14. [Where are my data, settings and logs stored?](#14-where-are-my-data-settings-and-logs-stored)
15. [Does it collect telemetry? Is Sentry used?](#15-does-oneclient-collect-telemetry-is-sentry-used)
16. [Are the builds code-signed?](#16-are-the-windows-and-macos-builds-code-signed)
17. [Can I build from source?](#17-can-i-build-oneclient-from-source)
18. [Where are the architecture and crate docs?](#18-where-can-i-read-the-architecture-and-crate-documentation)

**Troubleshooting**

- [Build and compilation](#build-and-compilation)
- [First run, window and rendering](#first-run-window-and-rendering)
- [Java and game launch](#java-and-game-launch)
- [Database, settings and migration](#database-settings-and-migration)
- [Network, accounts and downloads](#network-accounts-and-downloads)
- [Discord Rich Presence](#discord-rich-presence)
- [Updates and installers](#updates-and-installers)
- [Collecting logs and system information](#collecting-logs-and-system-information)

> **Path convention.** Throughout this page, `<data>` means the active data
> directory printed by `oneclient info` (or shown in **Settings → Launcher →
> Launcher Folder**). Its default location is listed in
> [FAQ 14](#14-where-are-my-data-settings-and-logs-stored). Debug builds use a
> different folder name (`OneClient-dev` instead of `OneClient`).

---

## A. Frequently asked questions

### 1. What are OneClient and OneLauncher?

The root [`README.md`](../README.md) describes this as **"the monorepo
containing the code for OneLauncher, OneClient, and their core backend"**, and
OneClient itself as **"a Minecraft client featuring fully 100% open-source
components, offering many packaged and pre-configured mods in one click."**

In practice:

- **OneClient** is the player-facing desktop application. The GUI crate is
  `oneclient_app` ("OneClient Freya App"), its binary is `oneclient_app`, and
  the packaged product name is **OneClient**
  (`packages/oneclient_app/Cargo.toml`, `[package.metadata.packager]`).
- **OneLauncher** is the older launcher/project name and the name of the
  upstream codebase. The Windows installer script in the same Cargo manifest
  still migrates an old Tauri-era `OneClient.exe` to the current
  `oneclient_app.exe`.
- The workspace also ships a separate command-line binary, **`oneclient`**
  (`packages/oneclient_cli`), and a set of backend/library crates.

So: **OneClient is the app you install; OneLauncher is the launcher project and
codebase it grew from.**

### 2. How does this repository relate to Polyfrost and the upstream OneLauncher project?

The code is Polyfrost's. The workspace authors are `"Polyfrost", "Polyfrost
Contributors"` (root `Cargo.toml`), source headers and
[`ATTRIBUTION.md`](../ATTRIBUTION.md) carry the Polyfrost copyright, and
[`knope.toml`](../knope.toml) still configures releases against
`owner = "Polyfrost"`, `repo = "OneLauncher"`. The upstream project is
**<https://github.com/Polyfrost/OneLauncher>** (linked from
[`CONTRIBUTING.md`](../CONTRIBUTING.md) and the README's release badges).

This particular checkout is the **`itsNasif/OneLauncher-Offline`** fork:

- `.git/config` sets `origin` to
  `https://github.com/itsNasif/OneLauncher-Offline.git`, with `main` and
  `second` branches.
- The top [`CHANGELOG.md`](../CHANGELOG.md) entry (2.16.1) says it **"merged all
  changes from OneLauncher Second 2.15.1, 2.16.0, 2.16.1 … while preserving
  offline accounts (without requiring Microsoft sign-in), offline wardrobe
  (local skins, capes, outfits, and Java skin agent) … and fat LTO release
  builds."** It is therefore an offline-account-friendly fork of the Polyfrost
  launcher line.

You will see a mix of URLs in the repository, and that is expected in this
fork:

| Where | Points at |
|---|---|
| README install/release links, `CONTRIBUTING.md`, `knope.toml`, `nix/package.nix` | `Polyfrost/OneLauncher` |
| In-app updater endpoint (`packages/oneclient_cli/src/update.rs`) | `itsNasif/OneLauncher-Offline/releases/latest/download/latest.json` |
| In-app changelog (`packages/oneclient_core/src/changelog.rs`) | `itsNasif/OneLauncher-Offline/releases/latest/download/changelog.json` |
| App "report issue" menu (`packages/oneclient_app/src/platform.rs`) and root `package.json` bugs URL | `itsNasif/OneLauncher-Offline/issues` |

If you are using a build produced from this fork, the **behindofficial**
releases/issues are the ones that match your installed updater and changelog.

### 3. What is the private website repository (`OneLauncher-website`)?

What can be **verified in this checkout** (`.git/config`):

```ini
[remote "origin"]
    url = https://github.com/itsNasif/OneLauncher-Offline.git
[remote "website"]
    url = https://github.com/behindofficial/OneLauncher-website.git
```

A remote-tracking ref `refs/remotes/website/main` exists, so the website
repository was fetched at some point. However:

- The website repository is **not checked out into this working tree**. This
  folder is the Rust monorepo: there is no website framework manifest
  (`astro.config.*`, `next.config.*`, `docusaurus.config.*`, `vite.config.*`
  are all absent), and the root `package.json` is a dependency-free stub.
- Under this task's read-only/no-network constraint, the contents of the
  private `behindofficial/OneLauncher-website` repository **could not be
  inspected**, so its exact pages and deployment are **not verified here**.

Based on its name and the remote layout, it is the **separate project website**
(likely the marketing/download site behind the README's
<https://polyfrost.org/projects/oneclient> link), while `origin`
(`One-Launcher-offline`) holds the actual launcher source and produces the
GitHub releases, `latest.json` updater manifest and `changelog.json`. Treat any
deeper claim about the website repo as unverified until checked in that
repository itself.

### 4. Is OneClient open source, and what does GPL-3.0 mean for me?

Yes. The workspace declares `license = "GPL-3.0-only"` (root `Cargo.toml`), the
full text is in [`LICENSE`](../LICENSE), and
[`ATTRIBUTION.md`](../ATTRIBUTION.md) contains the GPL headers for both
OneLauncher and OneClient.

Practical meaning (a summary, not legal advice):

- You may use, study, modify and redistribute the code.
- If you distribute a modified version, the GPL requires you to make the
  corresponding source available under the same **GPL-3.0-only** terms and to
  preserve copyright/license notices.
- **Polyfrost branding is not covered by the code license.**
  `ATTRIBUTION.md` states that Polyfrost logos, landing/background images and
  similar branding are **"All rights reserved. Copyright (C) 2022~CURRENT
  Polyfrost"** (see also the branding policy linked there). A fork can use the
  code but should replace the branding assets.
- Some vendored/copied components carry their own notices (for example the
  Gamemode attribution in `ATTRIBUTION.md`); those keep their original licenses.

### 5. What is it built with, and why Rust?

The workspace is **Rust edition 2024, `rust-version = "1.97"`** (root
`Cargo.toml`). Major components, all pinned in the workspace dependencies:

| Area | Technology (verified in `Cargo.toml`) |
|---|---|
| Native UI | **Freya 0.5.4** (Polyfrost-patched git revision), `freya-winit`, `freya-skia-safe 0.104` (Skia rendering), `plusrenderer` git tag `v1.3.2` for the 3D player model |
| Async runtime | `tokio` (full features), `tokio-util`, `futures-*` |
| Database | **SQLx 0.9** with SQLite, WAL mode, compile-time checked queries and embedded migrations |
| HTTP | `reqwest` 0.13 with **rustls** (`ring` provider, native roots), HTTP/2, gzip/brotli, system proxy; `reqwest-websocket` |
| Auth | Microsoft/Xbox/Minecraft device + browser OAuth in `oneclient_auth` |
| Logging | `tracing` + `tracing-subscriber` (env filter, JSON support), Sentry layer |
| Crash reporting | `sentry` 0.49 + `sentry-tracing` |
| Discord | `discord-rich-presence` 1.1 over local IPC |
| CLI | `clap` 4 with env support |
| Packaging | `cargo-packager` 0.11.x metadata + `cargo-packager-updater` |

The repository does not contain an official "why Rust" essay, so the rationale
below is **inferred from the code and build setup**, not quoted: Rust gives a
single native binary with no bundled launcher runtime, memory safety for a
codebase that handles archives, downloads and SQLite data, first-class
cross-platform support (Windows/macOS/Linux from one codebase), and compile-time
SQL/JSON correctness via SQLx and serde. For the module breakdown see
[Architecture](architecture.md) and [Crates](crates.md).

### 6. Which operating systems, architectures and package formats are supported?

The authoritative matrix is the release workflow
(`.github/workflows/oneclient_release.yml`) plus the packager metadata in
`packages/oneclient_app/Cargo.toml`.

| OS | Architectures built in CI | Formats | Built on |
|---|---|---|---|
| Windows | **x86_64** and **ARM64** (`aarch64-pc-windows-msvc`) | NSIS installer (`*-setup.exe`), signed | `windows-latest`, `windows-11-arm` |
| macOS | **x86_64** (Intel) and **aarch64** (Apple Silicon) | `.app` + **DMG**, plus `.app.tar.gz` used by the updater | `macos-latest`; Intel leg pins `MACOSX_DEPLOYMENT_TARGET=10.14` |
| Linux | **x86_64 only** | **AppImage**, **deb**, **RPM**, plus Flatpak bundle, COPR and AUR | `ubuntu-22.04` |

The README's install table additionally lists:

- **COPR** (Fedora/RHEL family): `sudo dnf copr enable polyfrost/OneClient`
  then `sudo dnf install oneclient-bin`.
- **AUR**: [`oneclient-bin`](https://aur.archlinux.org/packages/oneclient-bin).
- **Flatpak**: a `.flatpak` bundle and manifest under
  `distribution/flatpak/` (the manifest is x86_64-only and uses the GNOME 51
  runtime). The README shows installing a downloaded bundle with
  `flatpak install ./OneClient_<version>_linux_x86_64.flatpak`.
- A **Nix flake** (`flake.nix`, `nix/package.nix`) for x86_64-linux.

Notes:

- 🔄 in the README means the format supports the built-in autoupdater. On
  Linux that is effectively the **AppImage**; deb/RPM/COPR/AUR/Flatpak update
  through their package managers (see
  [Update 1](#update-1-the-in-app-updater-is-disabled-or-fails)).
- The packager declares `minimum-system-version = "10.14"` for macOS. Apple
  Silicon machines in practice require macOS 11 or later; the repo does not
  declare a specific minimum **Windows** version, so none is claimed here.
- Linux ARM, 32-bit and other architectures are **not** built or packaged by
  the workflows in this checkout.

### 7. Is this a Minecraft launcher? What are clusters, profiles, bundles and content?

Yes — it downloads Minecraft versions, libraries, assets, natives and Java,
manages instances, and launches the game. The domain vocabulary is worth
knowing because the UI, CLI and database all use it:

- **Cluster** — one Minecraft instance. It is a database row (the `clusters`
  table/model) **and** a folder under `<data>/clusters/<folder_name>/`. A
  cluster records Minecraft version, mod loader (Vanilla/Fabric/Forge/NeoForge/
  Quilt/Ornithe), loader version, account and settings. A cluster can be
  *isolated* (its own game directory, marked by a `.dedicated_directory` file)
  or share a game directory (the shared `<data>/.minecraft` or a named group
  under `<data>/shared/`, marked by `.shared_group` / `.shared_packs`). See
  `packages/oneclient_common/src/paths.rs`.
- **Profile / settings profile** — a named set of game settings: Java path,
  min/max memory, JVM and game arguments, resolution, fullscreen, pre/post
  launch hooks, wrapper command, GPU choice, etc. There are global defaults and
  per-cluster overrides (`setting_profiles` tables;
  `packages/oneclient_cluster`).
- **Content** — the things installed into instances. `ContentType`
  (`packages/oneclient_common/src/domain.rs`) defines **mods** (`mods/`),
  **resource packs** (`resourcepacks/`), **shaders** (`shaderpacks/`),
  **data packs** (`datapacks/`) and **modpacks**. Providers are **Modrinth**
  and **CurseForge**.
- **Bundle** — a curated, versioned set of mods/config that OneClient can
  provision and keep updated for a cluster (the "one-click packaged mods" from
  the README). Bundle catalogs are synced from Polyfrost metadata; the
  implementation lives in `oneclient_content` and `oneclient_core`.

### 8. What are one-click modpacks and bundled content?

Two related features:

1. **Bundles** are Polyfrost-curated mod sets attached to supported Minecraft
   versions/loaders. Onboarding and the home screen offer them as ready-to-play
   setups; the launcher downloads the mods from Modrinth/CurseForge, lays them
   into the cluster, and keeps them updated. Bundle sync runs after startup
   (`sync_bundles` in `packages/oneclient_app/src/main.rs`).
2. **Modpack import** accepts Modrinth/CurseForge packs, local `.mrpack`/`.zip`
   files, shared cluster codes/links, and imports from other launchers. The CLI
   mirrors this: `oneclient import modpack <source> --provider modrinth|curseforge`
   and `oneclient import share <code>`
   (`packages/oneclient_cli/src/cli.rs`).

CurseForge packs can contain files the launcher is not allowed to redistribute;
the importer has a `--scan` option for folders containing manually downloaded
files and a `--force` flag for packs with known problems or unchecked mods.

### 9. Do I have to install Java myself?

**Not necessarily.** OneClient can download and manage Java runtimes itself:

- Managed runtimes live under `<data>/metadata/java`
  (`paths::java_dir()`), with the exact build folder name preserved.
- The Java service locates existing installs first (see the scan paths in
  `packages/oneclient_java/src/locate.rs`), probes each one with a bundled
  `JavaInfo` class, and only offers download when nothing suitable exists.
- When a cluster needs a Java major version that no installed runtime provides,
  the app prompts:

  > **Java required** — "No Java {major} runtime was found. Download it
  > automatically, choose an existing installation folder, or cancel?"

  (`packages/oneclient_java/src/service.rs`).

- On startup the app may also offer an optimized **Microsoft** Java migration
  (`packages/oneclient_app/src/microsoft_java.rs`). Set
  `ONECLIENT_DISABLE_JAVA_AUTOINSTALL=1` to suppress that automatic offer.

You can still install Java yourself. The locator checks `JAVA_HOME`, `PATH`,
common Windows install roots (`C:\Program Files\Java`, Eclipse Adoptium,
Amazon Corretto, Zulu, Microsoft, `%USERPROFILE%\.jdks`, Scoop, …), macOS
JVM folders and Homebrew, and Linux `/usr/lib/jvm`, `/usr/java`, `/opt/jdk(s)`,
SDKMAN and `~/.jdks`. The required major version depends on the Minecraft
version (for example older versions need Java 8, modern versions Java 17/21);
the launcher picks the exact major and will not substitute a newer JDK for a
missing one.

### 10. Where do releases and changelogs come from, and how does versioning work?

**Versioning.** The whole workspace shares one version in the root
`Cargo.toml` under `[workspace.package]` (currently `2.16.1`). There is no
per-crate versioning.

**Changesets.** User-facing changes are described by Markdown files in
[`.changeset/`](../.changeset) with a front-matter bump type, for example:

```md
---
default: patch
---

# Fixed the thing players noticed
```

`patch` = fix, `minor` = feature, `major` = breaking change. Create one with
`knope document-change` (`cargo install knope`, CI uses Knope 0.23.0) or add the
file by hand. PRs without a change file fail the **Changeset Check** workflow
unless a maintainer adds the `no changeset` label
(`.github/workflows/changeset_check.yml`).

**Release flow** (`.github/workflows/oneclient_release.yml`, dispatched
manually):

1. Knope consumes `.changeset/*.md`, bumps the workspace version, updates
   `CHANGELOG.md` and `Cargo.lock`, and commits `chore: release <version>`.
2. The tag is **`oneclient-<version>`** (for example `oneclient-2.16.1`).
3. A **draft** GitHub release is created whose body is the new `CHANGELOG.md`
   section — "the body is what the launcher's changelog page shows" (workflow
   comment).
4. Matrix jobs build, sign and upload installers plus a per-platform
   `latest.json` fragment; the final job assembles **`latest.json`** (the
   updater manifest) and uploads it to the release.
5. The separate **Publish Changelog** workflow builds **`changelog.json`** from
   release bodies plus the repo's curated `changelog.json` and attaches it to
   the latest release. The app downloads
   `…/releases/latest/download/changelog.json` and caches it at
   `<data>/metadata/caches/changelog.json`.

**Nightlies.** Pushes to `main` and `second` run **OneClient Nightly
(Unsigned)** (`.github/workflows/oneclient_nightly.yml`), which uses thin LTO
and 16 codegen units for speed; artifacts can be published to a release with
the manual **Publish Artifacts to Release** workflow.

### 11. Is there a command-line interface?

Yes. The `oneclient_cli` crate builds the **`oneclient`** binary
(`packages/oneclient_cli/Cargo.toml`). The release workflow attaches standalone
binaries named like **`oneclient-cli-windows-x86_64.exe`**,
**`oneclient-cli-darwin-aarch64`**, **`oneclient-cli-linux-x86_64`** to each
release (rename the downloaded file to `oneclient`/`oneclient.exe` for
convenience). Build/run it from source with:

```sh
cargo run -p oneclient_cli -- --help
```

Useful command groups (from `packages/oneclient_cli/src/cli.rs`):

```text
oneclient info                 # version, kernel, CPU, RAM, resolved data/config folders
oneclient clusters list        # list clusters
oneclient cluster <c> info
oneclient cluster <c> launch
oneclient cluster <c> log list|show|follow|upload|delete
oneclient cluster <c> repair   # verify game files, re-download missing/damaged ones
oneclient cluster <c> reset    # reset a cluster, moving its changes aside
oneclient cluster <c> open logs
oneclient cluster <c> bisect   # find a problematic mod by toggling halves
oneclient storage report|clean|move|open
oneclient recovery snapshots|restore|reset
oneclient java …
oneclient config …
oneclient import modpack|share|…
oneclient changelog [--all]
oneclient self-update
```

When the GUI is running, most commands are forwarded to it over local IPC;
otherwise the CLI runs headless. The GUI executable itself only understands
`--launch <folder>`, `--share <code>` and `oneclient://` URLs (lenient parsing
in `packages/oneclient_cli/src/lib.rs`); full subcommands require the `oneclient`
binary.

### 12. How do I contribute?

Read [`CONTRIBUTING.md`](../CONTRIBUTING.md) and the
[Code of Conduct](../CODE_OF_CONDUCT.md) first. The short version:

1. Install Rust **1.97+** (the project targets stable; CI uses
   `dtolnay/rust-toolchain` stable) via <https://rustup.rs>.
2. Clone and run:

   ```sh
   git clone https://github.com/Polyfrost/OneLauncher   # upstream; or your fork
   cd OneLauncher
   cargo run -p oneclient_app
   ```

3. On Linux install the GUI/graphics dev packages (see
   [Build 2](#build-2-missing-linux-system-libraries)); on macOS run
   `xcode-select --install`.
4. After editing, run `cargo fmt` and `cargo clippy`. The CI test job runs:

   ```sh
   cargo test --locked --no-fail-fast -p oneclient_content -p oneclient_db
   cargo test --locked --no-fail-fast -p oneclient_core --test bundle_updates
   cargo test --locked --no-fail-fast -p oneclient_discord
   ```

5. Add a `.changeset/*.md` file for user-facing changes (or ask a maintainer for
   the `no changeset` label), fill in the PR template, and link the issue.

Conduct issues can be emailed to **coc@polyfrost.org**
([`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md)).

### 13. How do I report a bug or request a feature?

Search first — both the issue forms and the templates ask you to look for
duplicates. Then use the forms in
[`.github/ISSUE_TEMPLATE/`](../.github/ISSUE_TEMPLATE):

- **Bug report** (`bug_report.yml`, label `bug`): Project (Core / OneClient /
  OneLauncher), description, steps to reproduce, expected behavior, **Operating
  System information**, and additional context.
- **Enhancement** (`enhancement.yml`, label `enhancement`).
- Questions and feature ideas are also welcome on **Discord**:
  <https://polyfrost.org/discord> (the in-app constant is
  `https://discord.com/invite/polyfrost`).

File issues against the tracker matching your build. This fork's app links to
**<https://github.com/itsNasif/OneLauncher-Offline/issues/new/choose>**;
upstream issues live at
**<https://github.com/Polyfrost/OneLauncher/issues>**.

The current bug form has **no dedicated log-attachment field**, so paste a
short log excerpt, a `mclo.gs` link, or attach the files described in
[Collecting logs](#collecting-logs-and-system-information).

### 14. Where are my data, settings and logs stored?

The resolver is `packages/oneclient_common/src/paths.rs`. The root is the OS
user-data directory plus `Polyfrost/OneClient` (release) or
`Polyfrost/OneClient-dev` (debug):

| OS | Default `<data>` |
|---|---|
| Windows | `%APPDATA%\Polyfrost\OneClient` (typically `C:\Users\<you>\AppData\Roaming\Polyfrost\OneClient`) |
| macOS | `~/Library/Application Support/Polyfrost/OneClient` |
| Linux | `${XDG_DATA_HOME:-~/.local/share}/Polyfrost/OneClient` |

The Windows Roaming location is asserted by a unit test in `paths.rs`
("a_windows_install_roams_with_the_user"). A legacy folder from older versions
(`ProjectDirs::from("org", "Polyfrost", "OneClient")` local data directory) is
automatically moved to the standard location on first launch when it contains
`settings.json` and no custom data directory is configured
(`oneclient_core::relocate::adopt_legacy_dir`).

Important files and folders inside `<data>`:

| Path | Contents |
|---|---|
| `settings.json` | All launcher settings (renamed to `settings.json.corrupt` if unparseable) |
| `auth.json` | Saved Minecraft/Microsoft accounts and refresh tokens |
| `user_data.db` | SQLite database (clusters, profiles, Java runtimes, sessions, …), plus `user_data.db-wal` / `-shm` |
| `backups/` | Pre-migration DB snapshots and reset/replace copies |
| `logs/` | Launcher log files, one per launch (release builds) |
| `clusters/<folder>/` | Instance files: `logs/latest.log`, `crash-reports/`, `cluster-output.log`, mods, saves, … |
| `.minecraft/`, `shared/` | Shared game directories and named shared groups |
| `metadata/java/` | Managed Java runtimes |
| `metadata/versions/`, `metadata/libraries/`, `metadata/assets/`, `metadata/natives/` | Downloaded Minecraft files |
| `metadata/packages/`, `metadata/caches/` | Mod/artifact store, bundle/image/profile caches |
| `themes/`, `shaders/` | Custom themes and the Skia shader cache |
| `ipc.sock`, `ipc.lock` | Single-instance IPC on Unix (Windows uses a named pipe) |

You can change the data folder in **Settings → Launcher → Launcher Folder →
Change** (the folder is moved for you), or headlessly with
`oneclient storage move <dir>` (the CLI refuses to move while the GUI is open).
`oneclient info` prints the resolved **Data folder** and **Config folder**.
The full reference is [Configuration & Data](configuration-and-data.md).

### 15. Does OneClient collect telemetry? Is Sentry used?

**Sentry crash reporting is integrated** (`sentry` 0.49 in the workspace
dependencies; initialization in
`packages/oneclient_core/src/reporting.rs`). It is gated by **two** conditions:

1. the **Crash Reporting** setting (`settings.crash_reporting`, toggled in
   Settings; the English label is "Crash Reporting" with description *"Send
   anonymous crash and error reports to help fix bugs. Applies on restart."*),
   and
2. acceptance of the Terms of Service / Privacy Policy — if you decline,
   reporting stays off (`oneclient_common::consent`).

Additional privacy properties verified in code:

- `send_default_pii(false)` is set on the Sentry client.
- In **debug builds**, Sentry is skipped unless the build was compiled with an
  explicit `ONECLIENT_SENTRY_DSN` (a compile-time `option_env!`). Release builds
  fall back to the DSN hard-coded in
  `packages/oneclient_common/src/constants.rs`; it can also be overridden at
  compile time with `ONECLIENT_SENTRY_DSN`.
- Individual log calls can opt out with `sentry = false`, and dependency errors
  are only kept as breadcrumbs, not reported as standalone events
  (`logger.rs`).
- Release CI uploads debug symbols to Sentry only when `SENTRY_AUTH_TOKEN`,
  `SENTRY_ORG` and `SENTRY_PROJECT` are configured.

Other network-facing services are **functional**, not generic analytics:
Modrinth/CurseForge/Polyfrost metadata and content downloads, Microsoft/Xbox
auth, Poly+ social/playtime services (`oneclient_polyplus`), mclo.gs log
upload (only when you explicitly upload a log), and a read-only
[`CrashData`](https://github.com/Polyfrost/CrashData) JSON of known crashes and
fixes. The only error-reporting dependency in `Cargo.lock` is `sentry`; no
PostHog/Amplitude/Mixpanel/Bugsnag dependency is present. Declining the ToS
blocks Polyfrost-hosted requests entirely with a `ConsentRequired` error.

### 16. Are the Windows and macOS builds code-signed?

**Windows — yes, via SignPath.** The release workflow
(`.github/workflows/oneclient_release.yml`) submits the app binary, CLI and NSIS
installer to SignPath (project slug `onelauncher`, policy `release-signing`,
artifact configurations `onelauncher-binary`, `onelauncher-installer`,
`onelauncher-cli`; configs in [`.signpath/`](../.signpath)). The workflow
verifies the Authenticode signature and refuses to ship an unsigned
`oneclient_app.exe`. The README thanks [SignPath.io](https://signpath.io) and the
[SignPath Foundation](https://signpath.org) for free OSS code signing. The
installer also stages Microsoft-signed VC++ runtime DLLs beside the app
(`distribution/windows/bundle-crt.py`) and verifies their signatures.

**macOS — yes, Developer ID + notarization.** The release workflow imports the
Apple certificate, signs the `.app`/CLI with `codesign --options runtime
--timestamp`, and submits the CLI (and app via packager) to `notarytool`;
packager signing identity is injected into the macOS metadata at build time.

**Linux** packages are not code-signed (the formats do not use Authenticode),
but the **autoupdater artifacts** carry minisign-style signatures produced by
`cargo packager signer` with the CI `CARGO_PACKAGER_SIGN_PRIVATE_KEY`; the
updater verifies them against the public key pinned in
`packages/oneclient_cli/src/update.rs`.

### 17. Can I build OneClient from source?

Yes. The short version from the README:

```sh
cargo run -p oneclient_app
cargo build --release -p oneclient_app
```

There are additional **build-time prerequisites** (Python 3 and a JDK for the
embedded skin agent, plus platform graphics libraries) and several known
build pitfalls — all covered in
[Troubleshooting → Build and compilation](#build-and-compilation) and in
[Development](development.md) / [Build & Release](build-and-release.md).

### 18. Where can I read the architecture and crate documentation?

- [Architecture](architecture.md) — process model, startup sequence, IPC,
  services, events, data flow.
- [Crates](crates.md) — per-crate reference. The 17 workspace members are:
  `oneclient_app` (Freya UI), `oneclient_cli` (CLI + IPC), `oneclient_core`
  (launcher core), `oneclient_common` (paths/constants/domain types),
  `oneclient_db` (SQLx layer), `oneclient_cluster` (instances/profiles/files),
  `oneclient_content` (providers/artifacts/bundles), `oneclient_java` (Java
  locate/probe/install), `oneclient_mc` (Minecraft assets/launch args),
  `oneclient_auth` (Microsoft auth + credential store), `oneclient_net`
  (HTTP/downloads), `oneclient_discord` (Rich Presence), `oneclient_polyplus`
  (Poly+ services), `oneclient_protocol` (`oneclient://` scheme/shortcuts),
  `oneclient_events` (event bus), `oneclient_macro` (procedural macros) and
  `polyio` (filesystem/IO helpers).

---

## B. Troubleshooting

Work through the group that matches your symptom. Commands assume the
`oneclient` CLI is on your `PATH`; if you only have the GUI installed, use the
equivalent in-app screens or run the downloaded CLI binary by path.

### Build and compilation

#### Build 1: Wrong Rust or edition version

**Symptom:** errors about edition 2024, `rust-version`, or unstable features
that the code expects.

The workspace requires **Rust 1.97+** (`rust-version = "1.97"` in the root
`Cargo.toml`) and edition 2024. Check and update:

```sh
rustc --version
rustup update stable
rustup default stable
```

CI installs the current stable toolchain with `dtolnay/rust-toolchain`
(`.github/actions/setup-rust/action.yml`); there is no `rust-toolchain.toml`
pinning a version in this checkout, so a stale local toolchain is the usual
cause. If you have multiple toolchains, make sure `cargo` in your shell is the
rustup shim (`rustup which cargo`).

#### Build 2: Missing Linux system libraries

**Symptom:** `pkg-config` errors, missing `glib`/`fontconfig`/`xkbcommon`/
`wayland`/`dbus` headers, or linker errors while building Freya/Skia.

The exact package set the release and nightly workflows install on
`ubuntu-22.04` is:

```sh
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  build-essential cmake pkg-config clang python3 \
  libfontconfig-dev libfreetype-dev \
  libgl1-mesa-dev libx11-dev libxcursor-dev libxi-dev libxrandr-dev \
  libxkbcommon-dev libxkbcommon-x11-dev libwayland-dev libdbus-1-dev \
  libfuse2
```

`libfuse2` is also needed at **runtime** by AppImages. On Fedora/Arch the
equivalent development packages provide the same `.pc` files (for example
`fontconfig-devel`, `freetype-devel`, `libX11-devel`, `libxkbcommon-devel`,
`wayland-devel`, `dbus-devel`; the AUR runtime dependency list in
`distribution/aur/oneclient-bin/PKGBUILD` is a useful checklist: `fontconfig`,
`freetype2`, `libglvnd`, `libxcursor`, `libxrandr`, `libxi`, `libxkbcommon`,
`wayland`, `dbus`).

The Freya project's own setup guide is linked from `CONTRIBUTING.md`:
<https://book.freyaui.dev/setup.html>.

#### Build 3: Missing macOS build tools

**Symptom:** `clang`/`linker` errors, missing headers, or codesign/actool
failures.

Install the Xcode Command Line Tools:

```sh
xcode-select --install
```

`CONTRIBUTING.md` also advises updating macOS if the tools are already
installed. The build additionally runs a Python build script and compiles a
Java agent, so have **Python 3** and a **JDK 17+** available (CI uses Temurin
21; see [Build 5](#build-5-python-or-jdk-failure-building-the-offline-skin-agent)).
The release builds both `aarch64-apple-darwin` and `x86_64-apple-darwin`; on
Apple Silicon, cross-compiling the Intel target works with the normal Rust
target install (`rustup target add x86_64-apple-darwin`).

#### Build 4: Missing Windows build tools (and ARM64)

**Symptom:** the MSVC linker or Windows SDK is missing, or Skia/plusrenderer
native code fails to compile.

Install the **Visual Studio C++ Build Tools** (MSVC + Windows SDK). The
workspace also sets an 8 MB stack for the MSVC targets in
[`.cargo/config.toml`](../.cargo/config.toml), so do not remove that file.

For **Windows ARM64** (`aarch64-pc-windows-msvc`), the release workflow
additionally requires **LLVM/clang-cl** on `PATH` and creates a Visual Studio
BuildTools junction plus a short `T:` target directory to avoid path-length
issues (see the "(Windows ARM) Set up Skia build environment" step in
`.github/workflows/oneclient_release.yml`). Enable long paths with
`git config --global core.longpaths true` if you hit checkout/path errors.
Ordinary x86_64 builds only need the standard MSVC toolchain.

#### Build 5: Python or JDK failure building the offline-skin agent

**Symptom:** the build panics in `oneclient_core`'s build script with:

```text
Could not compile the offline appearance agent. Install Python 3 and JDK 17+
(or set JAVA_HOME/JAVAC).
```

`packages/oneclient_core/build.rs` runs `distribution/offline-skin/build.py` to
compile and package the Java skin agent (no prebuilt JAR is checked in). Fixes:

- Install **Python 3** and a **JDK 17 or newer** (the agent itself targets
  Java 8 with `javac --release 8`, but the build script requires JDK 17+).
- Point the build at specific tools with the environment variables the script
  watches: `PYTHON`, `JAVA_HOME`, `JAVAC`, or `ONEFORALL_ASM_JAR`.
- The first build downloads/checks ASM into `target/offline-skin`. For an
  **offline build**, pre-populate that cache or set `ONEFORALL_ASM_JAR` to an
  existing pinned ASM jar (documented in
  `distribution/offline-skin/README.md`).

CI installs Temurin Java 21 and Python 3.x before building.

#### Build 6: Freya or plusrenderer git dependency fails to fetch

**Symptom:** Cargo fails cloning `https://github.com/Polyfrost/freya` or
`https://github.com/Polyfrost/plusrenderer`, or reports a missing revision.

The root `Cargo.toml` pins:

- all `freya*` crates to
  `https://github.com/Polyfrost/freya` revision
  `f3226e81115d31a3775293dda8b81b84ed0c3c9a` via `[patch.crates-io]`;
- `plusrenderer` to
  `https://github.com/Polyfrost/plusrenderer` tag `v1.3.2`.

`Cargo.lock` contains the resolved git sources. The first build therefore
needs **git and network access to github.com**; do not pass `--offline` until
the git checkouts are cached. If a fetch was interrupted and the Cargo git
cache is corrupt, remove the relevant checkout under
`~/.cargo/git/db` and `~/.cargo/git/checkouts` (Windows:
`%USERPROFILE%\.cargo\git\`) and retry. Behind a restrictive proxy, configure
git/cargo to use the proxy (the build itself does not vendor these
dependencies).

#### Build 7: sqlx offline cache and database URL errors

**Symptom:** `sqlx::query!` / `query_as!` macros fail asking for
`DATABASE_URL`, or complain about missing prepared-query data.

The repository commits its query cache in the root [`.sqlx/`](../.sqlx)
directory (many `query-*.json` files), and CI compiles and tests
`oneclient_db` **without** setting a database URL, so a normal build should use
that cache. If your environment forces live preparation, build in offline mode:

```sh
# bash / macOS / Linux
SQLX_OFFLINE=true cargo build -p oneclient_app

# PowerShell
$env:SQLX_OFFLINE="true"
cargo build -p oneclient_app
```

Alternatively, point `DATABASE_URL` at a local SQLite file. The crate ships a
template at `packages/oneclient_db/.env.template`:

```text
#DATABASE_URL=sqlite:///tmp/OneClient/user_data.db
```

Uncomment it (or export the variable yourself), create the database, and let
the embedded migrator create the schema (`sqlx::migrate!()` in
`packages/oneclient_db/src/migrate.rs`; SQL files live in
`packages/oneclient_db/migrations/`). If you change queries, regenerate the
cache with the sqlx CLI (`cargo sqlx prepare --workspace`, using the same
`DATABASE_URL`) and commit the updated `.sqlx/` files.

#### Build 8: Very slow or OOM release builds (fat LTO)

The shipped release profile in the root `Cargo.toml` is intentionally
aggressive:

```toml
[profile.release]
codegen-units = 1
lto = "fat"
opt-level = 3
panic = "abort"
strip = true
debug = "line-tables-only"
```

Fat LTO with one codegen unit re-optimizes the whole dependency graph at link
time on a single thread; it is slow and memory-hungry. Options:

- For a faster local release-like build, use the workspace's custom profile:

  ```sh
  cargo build --profile release-fastprofiling -p oneclient_app
  ```

  (`release-fastprofiling` inherits release but sets `lto = false` and
  `codegen-units = 16`; `release-profiling` keeps full debug info.)

- Or mirror the nightly workflow's overrides:

  ```sh
  CARGO_PROFILE_RELEASE_LTO=thin \
  CARGO_PROFILE_RELEASE_CODEGEN_UNITS=16 \
    cargo build --release -p oneclient_app
  ```

  PowerShell: set `$env:CARGO_PROFILE_RELEASE_LTO="thin"` and
  `$env:CARGO_PROFILE_RELEASE_CODEGEN_UNITS="16"`.

- Close memory-heavy programs, increase swap/page file, or build only the
  crate you need (`-p oneclient_cli` is much smaller than the GUI).

**Debug-build note:** the root manifest deliberately compiles the image
decoder stack (`image`, `png`, `zune-jpeg`, `image-webp`, `fdeflate`,
`miniz_oxide`) at `opt-level = 3` even in dev profile, because screenshot
thumbnails and gallery tiles are unusably slow unoptimized. The first `cargo
build` therefore spends extra time in those crates; this is intentional and
should not be removed to "speed up" builds. Debug builds also give the Tokio
runtime a 3 MB stack because unoptimized async code can overflow the default
2 MB stack (`packages/oneclient_app/src/main.rs`).

### First run, window and rendering

#### UI 1: The window never appears, is black, or rendering glitches

Freya renders through Skia/winit. Work through these:

1. **Start from a terminal** so stdout logs stay visible (release builds also
   write a log file — see [Report 2](#report-2-launcher-log-files-and-the-crash-file)).
2. **Update your GPU drivers.** The changelog records fixes for *"a black
   launcher window on some Windows OpenGL drivers"*, AMD OpenGL stutter, and
   Vulkan flicker, so older drivers are a known source of trouble.
3. **Try the alternate renderer.** On Windows ARM64 the app defaults to Vulkan
   unless `FREYA_RENDERER` is set (`packages/oneclient_app/src/platform.rs`).
   Setting `FREYA_RENDERER` overrides the automatic choice; the accepted values
   are defined by Freya's `RendererPreference` (not enumerated in this repo —
   **not verified here**), so try the renderer names from the installed Freya
   version's documentation. On other platforms the preference is `Auto`.
4. **Toggle the Windows frame workaround.** The app auto-detects problematic
   GPU/driver combinations and applies a custom window frame
   (`FramePlugin` in `platform.rs`, driven by the `window_frame_fix` setting).
   There is no English settings label for this key in this checkout, but the
   generic settings override works:

   ```powershell
   $env:ONECLIENT_SETTING_WINDOW_FRAME_FIX="false"
   oneclient_app.exe
   ```

   (or `"true"` to force it). `ONECLIENT_SETTING_<KEY>` maps to any
   `settings.json` field, parsed as JSON first and then as a plain string
   (`packages/oneclient_core/src/settings/store.rs`).
5. **Clear the shader cache.** With the app closed, delete the contents of
   `<data>/shaders/` (`paths::shader_cache_dir()`) and restart. The GPU
   resource cache is capped at 128 MiB by default; override with
   `ONECLIENT_GPU_CACHE_BYTES` (bytes).
6. If the process dies before the window opens, check for
   `OneClient-crash.txt` ([UI 5](#ui-5-the-app-crashes-before-any-window-or-log-file-exists)).

The minimum window size is 800×600 and the default is 1200×800; the app
auto-fits to small/scaled screens on Windows and X11 (`platform::fit`).

#### UI 2: Missing shared libraries when running a local build

A locally built binary needs the same runtime libraries as the packages. On
Linux, check what the loader cannot resolve:

```sh
ldd target/release/oneclient_app | grep "not found"
```

Install the corresponding packages (see
[Build 2](#build-2-missing-linux-system-libraries)). For the **AppImage**,
install FUSE 2 (`libfuse2`); if FUSE cannot be used, extract it instead:

```sh
./OneClient_*.AppImage --appimage-extract
./squashfs-root/AppRun
```

(The extraction fallback is standard AppImage behavior, not launcher-specific
code — **not verified in this repo**.) The **deb** package declares a dependency
on `libdecor-0-plugin-1-cairo` (`[package.metadata.packager.deb]` in the app
Cargo.toml); a minimal Debian/Ubuntu install may need that package added
manually.

#### UI 3: Wayland vs X11, clipboard and in-game Wayland

The launcher itself runs on both Wayland and X11 through winit:

- It detects a Wayland session with `XDG_SESSION_TYPE=wayland`
  (`packages/oneclient_app/src/utils.rs`).
- Clipboard support uses `arboard` with its **`wayland-data-control`** feature
  enabled (root `Cargo.toml`). On locked-down or unusual compositors,
  clipboard copy can fail; a standard wlroots/KDE/GNOME session with a working
  D-Bus/portal environment is expected. The app reads the desktop color scheme
  through the XDG settings portal via `zbus`; if the portal is unavailable it
  simply logs at debug level and keeps the selected theme.
- For the **game**, the launcher adds `-DMC_DEBUG_ENABLED=true
  -DMC_DEBUG_PREFER_WAYLAND=true` only when `WAYLAND_DISPLAY` is set **and**
  `DISPLAY` is empty (a pure Wayland session) — see
  `wayland_only_jvm_args` in
  `packages/oneclient_core/src/game/launch.rs`. If Minecraft has input,
  cursor or rendering problems under Wayland, log into an **X11/Xorg session**
  for that desktop and launch again; the presence of `DISPLAY` makes the
  launcher omit those flags.
- The Flatpak manifest grants `--socket=wayland`, `--socket=x11`,
  `--share=ipc` and `--device=dri`, so a Flatpak launcher should have graphics
  access; a hand-restricted Flatpak override can break the window.

#### UI 4: A second launch only focuses the old window

OneClient is single-instance. A second start claims the IPC endpoint and
forwards its request (focus, `--launch`, `--share`) to the running instance,
then exits (`packages/oneclient_app/src/main.rs`,
`packages/oneclient_cli/src/ipc.rs`). The window also closes **to the
background/tray** depending on settings, so the app may still be running with
no visible window — use the tray icon (or relaunch, which focuses it).

If you see a warning that *"the endpoint kept changing hands"* or a refusal
dialog, two installs (for example a portable copy and an installed copy, or a
release and `OneClient-dev` debug build) are fighting over the same data
folder. Fully quit all instances from the tray or Task Manager/`pkill
oneclient_app`, then start one. On Unix the endpoint is
`<data>/ipc.sock` (with `ipc.lock`); with the app closed you may remove a stale
`socket`/lock file. On Windows the endpoint is the per-user named pipe
`\\.\pipe\org.polyfrost.OneClient.ipc-<user>` (release; `-dev` for debug),
which disappears when the process exits.

#### UI 5: The app crashes before any window or log file exists

Very early panics (before the file logger starts) are captured by
`packages/oneclient_app/src/crash_report.rs`:

- **Linux:** `$XDG_CACHE_HOME/OneClient-crash.txt`, usually
  `~/.cache/OneClient-crash.txt`.
- **Windows and macOS:** the OS temp directory:
  `%TEMP%\OneClient-crash.txt` on Windows, `"$TMPDIR"/OneClient-crash.txt`
  (often `/var/folders/.../T/`) on macOS.

The file contains the launcher version, OS/arch, the startup stage
(`finding the data folder`, `opening the log file`, …), the panic message and a
forced backtrace. On Windows a native abort/invalid-parameter handler also
writes this file and shows a message box. Attach it to your issue.

#### UI 6: `oneclient://` links do not open the app

The URL scheme is **`oneclient://`** in release builds and **`oneclient-dev://`**
in debug builds (`packages/oneclient_protocol/src/lib.rs`). The app registers
the handler on startup (`oneclient_protocol::register`); Linux installs use the
`.desktop` `x-scheme-handler/oneclient` MIME type (the Flatpak manifest adds
it explicitly). If the browser asks to choose an app, pick `oneclient_app`
(or the installed OneClient). Portable/non-installed copies may not register a
handler; the `ONECLIENT_LAUNCHER_EXE` environment variable can point shortcut
generation at a specific executable (`packages/oneclient_protocol/src/shortcut/mod.rs`).
Only `oneclient://launch/<folder>` and share URLs are accepted; the folder
must be a single safe path component.

### Java and game launch

#### Java 1: "No Java runtime was found"

Use the in-app prompt's **Download** action to let the launcher install a
managed runtime into `<data>/metadata/java`, or **Choose folder** to point at
an existing JDK/JRE home (the folder that contains `bin/java` or
`bin/javaw.exe`). You can also:

- set `JAVA_HOME` to a JDK root and ensure `%JAVA_HOME%\bin` /
  `$JAVA_HOME/bin` is on `PATH`;
- install a vendor build the locator recognizes (Adoptium/Temurin, Microsoft
  OpenJDK, Amazon Corretto, Azul Zulu, Oracle/OpenJDK, SDKMAN, Homebrew,
  `/usr/lib/jvm`, … — full list in `packages/oneclient_java/src/locate.rs`);
- run `oneclient java …` from the CLI to list/manage runtimes.

If automatic installation is being suppressed, check that
`ONECLIENT_DISABLE_JAVA_AUTOINSTALL` is **not** set to `1`, and that you have
passed onboarding (the automatic Microsoft-Java offer also requires the
default vendor to be Microsoft and `skip_microsoft_java` to be off).

#### Java 2: Wrong Java major version or `UnsupportedClassVersionError`

The launcher requires the **exact major version** the Minecraft version needs;
a newer JDK never stands in for a missing older one
(`best_for_major` in `locate.rs`). A mismatch records:

```text
selected java is version {found}, but version {expected} is required
```

and a game crash containing `java.lang.UnsupportedClassVersionError` or *"has
been compiled by a more recent version of the Java Runtime"* is classified as
**"This Java version cannot run the game"** by the crash diagnosis
(`packages/oneclient_core/src/game/diagnosis.rs`).

Fix: open the cluster's Java settings (or global game settings) and select the
matching runtime, or let the launcher download it. The crash dialog offers an
**Open Java Settings** remedy. Old Minecraft (1.16.5 and earlier, and many
1.8.9 packs) typically needs Java 8; modern versions need Java 17 or 21
depending on the version — trust the major the launcher requests rather than
guessing.

#### Java 3: "not a valid java installation", missing AWT, or probe timeout

Before accepting a runtime the launcher runs a small bundled `JavaInfo` probe
with a **15-second timeout** (`packages/oneclient_java/src/checker.rs`). Common
failures:

- `selected path is not a valid java installation: {path}` — the chosen folder
  does not contain a working `java`/`javaw` binary, or the probe did not print
  `java.version`. Reinstall the JDK or pick the real JDK root (not the `bin`
  folder and not a downloaded archive).
- `java installation at '{path}' has no usable java.awt (the java.desktop
  module or its native libraries are missing)` — this is a **headless JRE**
  (common on minimal Linux servers). Install a full JDK, for example
  `sudo apt install openjdk-21-jdk` instead of a headless-only package.
- `java probe timed out, killed it` — antivirus scanning, a network-mounted
  home, or a broken `java` wrapper is slowing startup. Test the binary manually
  with `java -version`, exclude the Java folder from real-time scanning, or
  choose another runtime.
- The probe removes `_JAVA_OPTIONS`, `JAVA_TOOL_OPTIONS` and
  `JDK_JAVA_OPTIONS` so globally injected agents cannot corrupt detection. If
  you rely on those variables for the game itself, configure the arguments in
  the cluster settings instead.

#### Java 4: Memory, heap and JVM argument problems

The default maximum heap is chosen from total RAM
(`packages/oneclient_common/src/memory.rs`):

| Total RAM | Default `-Xmx` |
|---|---|
| under ~6 GB | 1536 MB |
| 6–8 GB | 2048 MB |
| 8–12 GB | 3072 MB |
| 12 GB and up | 4096 MB |
| unknown | 2048 MB |

Override it per cluster or in the global game settings (Memory field /
`mem_max`). Guidance from the built-in crash diagnosis:

- `java.lang.OutOfMemoryError: Java heap space` → **raise the memory
  allocation** or reduce the mod count.
- `There is insufficient memory for the Java Runtime Environment`,
  `Could not reserve enough space for …`, or native OOM → the **whole PC** ran
  out of memory: close other programs, and if the heap is more than roughly
  half your physical RAM, lower it.
- `Unrecognized VM option` / *"Java does not accept the … flag"* → fix or
  remove the flag in **JVM Arguments** (`launch_args`). Experimental flags
  require `-XX:+UnlockExperimentalVMOptions` before them; an invalid `-Xmx`
  value is called out separately. The launcher's diagnosis names the offending
  option.
- Custom **game arguments** go in the game-arguments field (`game_args`);
  custom pre/post-launch commands and a **wrapper command** (for example
  `gamemoderun`/`mangohud`, which the launcher can also insert automatically on
  Linux when installed and enabled) are separate settings. A bad wrapper
  produces:

  ```text
  the wrapper command '{program}' could not be started: {reason}.
  Check the Wrapper Command setting.
  ```

#### Java 5: The game process exits or crashes immediately

Every launch writes a full record to
**`<data>/clusters/<folder>/cluster-output.log`**
(`cluster_output_log` in `packages/oneclient_cluster/src/logs/manage.rs`). Its
header contains the launcher version, OS/kernel/arch, Minecraft version,
loader, Java major/vendor, working directory and the **complete command line**
(`packages/oneclient_core/src/game/launch.rs`), followed by the game's combined
stdout/stderr.

Also check:

- **`<cluster>/logs/latest.log`** (and rotated `.log.gz`) — Minecraft's own
  log.
- **`<cluster>/crash-reports/`** — Minecraft crash reports and JVM fatal logs.
  The launcher passes `-XX:ErrorFile=<cluster>/crash-reports/hs_err_pid%p.log`,
  so native JVM crashes land there.
- The in-app **Logs** tab for the cluster (live game output, level filters,
  search, upload).

The launcher classifies common crashes itself (`game/diagnosis.rs`) with titles
like *"A damaged file crashed the game"*, *"Minecraft ran out of memory"*,
*"This Java version cannot run the game"*, *"A mod does not fit this version of
Minecraft"*, *"The game could not start graphics"* and *"The game crashed
outside Java"*, and shows a notification such as *"{name} exited with {code}"*
when the process ends. If the process could not even be spawned you get
`failed to spawn the game process: {error}` — usually a bad Java path, a
missing executable, or antivirus blocking it.

#### Java 6: Mod conflicts, damaged jars, and Verify Files

For crashes caused by mods:

- Read the diagnosis card: mod-load failures list the suspected mods and
  missing dependencies; **Open Mods** jumps to the cluster's content.
- Use **Bisect** to find the culprit by disabling half the mods per launch:

  ```sh
  oneclient cluster "<cluster>" bisect --help
  ```

- If the diagnosis says a file is damaged (`java.util.zip.ZipException`,
  `Invalid or corrupt jarfile`, `zip END header not found`,
  `java.lang.ClassFormatError`, `Invalid signature file digest`, …), use
  **Verify Files** (the `VerifyFiles` remedy) or the CLI equivalent:

  ```sh
  oneclient cluster "<cluster>" repair
  ```

  This re-checks game files and re-downloads anything missing or hash-invalid.
  A download that failed a checksum also surfaces as
  `download hash mismatch for {path}: expected {expected}, got {actual}`.
- `couldn't put {file} into this instance's mods folder; something may be
  locking it (antivirus, or another copy of the game)` means a file lock or
  failed hard link: close the game and other launchers, allow the OneClient
  data folder in your antivirus, ensure free disk space, or enable **Copy Mod
  Files** in the cluster settings instead of linking.
- `couldn't copy {file} into this instance's mods folder; check free disk
  space or turn off Copy Mod Files` is the disk-space variant.

#### Java 7: Resetting a broken cluster or its settings

If an instance is unrecoverable, reset it from its settings screen (**Reset
Instance**) or the CLI:

```sh
oneclient cluster "<cluster>" reset          # asks for confirmation
oneclient cluster "<cluster>" reset --yes
```

Reset restores the cluster to its initial state and reinstalls its modpack if
it had one, while **keeping worlds, screenshots and logs**; everything removed
is moved to `<data>/clusters/<folder>/.reset-backups/` (the reset flow uses a
`ResetClaim` and refuses to launch while a reset/copy is in progress). Related
launch blockers and their fixes:

- *"this instance is being reset or copied; wait for that to finish before
  launching it"* — let the operation finish (or clear an abandoned claim by
  restarting the app).
- *"this instance's last reset didn't finish; run Reset Instance again"* —
  redo the reset.
- *"this instance is syncing from the shared folder"* — wait for the shared
  folder sync.
- *"another cluster is already running in the same directory"* / *"{group} is
  already running in the shared game directory"* — only one cluster may use a
  shared game directory at a time; stop the other game.
- *"the shared folder {path} is missing; pick a folder for this instance in
  its settings"* — re-point the shared directory.

### Database, settings and migration

#### Data 1: A migration error at startup

The database is `<data>/user_data.db`, opened in WAL mode with a 30-second busy
timeout and a 4-connection pool (`packages/oneclient_db/src/pool.rs`). Before
applying pending migrations, `packages/oneclient_db/src/migrate.rs` takes a
consistent snapshot with `VACUUM INTO` into `<data>/backups/` (keeping the
newest 5). Migration execution errors are retried up to 3 times. The migrator
also sets `set_ignore_missing(true)`, so opening a database touched by a
**newer** build (a migration this build does not ship) is tolerated.

If a migration still fails:

1. Read the error and the surrounding `migration failed, retrying` lines in
   `<data>/logs/`.
2. Do **not** delete the database yet — list the automatic snapshots:

   ```sh
   oneclient recovery snapshots
   ```

3. Restore the newest pre-upgrade snapshot if the new version is at fault:

   ```sh
   oneclient recovery restore            # newest snapshot
   oneclient recovery restore <file.db>  # specific file
   ```

   The current database is moved aside (never deleted) before the copy is
   restored.

#### Data 2: Database locked, slow disk or antivirus interference

SQLite is configured with a **30 s busy timeout** specifically because bundle
updates can write from several installs at once and antivirus/slow disks can
stall a write (`pool.rs` comment). If you still see `database is locked` /
`SQLITE_BUSY`:

- Close other OneClient windows/installs and any tool holding the database
  (DB browsers, backup software syncing the folder).
- Exclude `<data>` from real-time antivirus scanning, or at least from
  network-synced folders. The app explicitly warns when the data folder is
  inside **OneDrive** (`oneclient_core::settings::data_dir::in_onedrive`),
  because syncing thousands of small files and locked game files breaks
  installs. Move the folder out of OneDrive with **Settings → Launcher →
  Launcher Folder** (or `oneclient storage move`).
- Check disk health and free space; ENOSPC/Windows error 112/39 are treated as
  transient IO errors by the Java layer and can also corrupt in-flight writes.
- The WAL sidecars (`user_data.db-wal`, `user_data.db-shm`) are normal; do not
  copy the database without them while the app is running.

#### Data 3: A corrupt `user_data.db` and recovery

Symptoms include startup database errors, `database disk image is malformed`,
or the app repeatedly failing to load clusters/accounts. The recovery commands
run **before** the full launcher state starts
(`packages/oneclient_cli/src/bin/oneclient/headless.rs`):

```sh
oneclient recovery snapshots     # list <data>/backups/user_data-*.db
oneclient recovery restore       # restore the newest snapshot
oneclient recovery reset         # move the live DB aside and start empty
```

`reset` moves `user_data.db` to
`backups/user_data-replaced-<timestamp>.db` and removes the `-wal`, `-shm` and
`-journal` sidecars; **nothing is deleted**
(`packages/oneclient_db/src/backup.rs`). The next launch creates a fresh
database. Note the CLI's own confirmation: *"Start over with an empty database?
Clusters and accounts need setting up again."* The game files on disk remain,
and clusters can often be re-imported or re-pointed at their folders.

Manual equivalent (app fully closed):

```text
1. Copy user_data.db, user_data.db-wal, user_data.db-shm to a safe folder.
2. Either copy a file from backups/ over user_data.db,
   or move all three user_data.db* files out of <data>.
3. Start OneClient; it creates and migrates a new database.
```

If the app itself cannot start far enough to run the CLI from the installed
location, use the standalone `oneclient` CLI binary from the release assets
(see [FAQ 11](#11-is-there-a-command-line-interface)).

#### Data 4: Corrupt `settings.json`

If `settings.json` is invalid JSON, the launcher logs
`settings file is not valid JSON`, moves the bad file to
**`settings.json.corrupt`** (`paths::damaged_settings_file()`), and starts with
defaults while trying to salvage individual fields
(`settings/store.rs`). Your accounts and database are untouched. Review the
`.corrupt` file if you had custom endpoints or memory settings, then re-enter
them in Settings or via `ONECLIENT_SETTING_*` variables.

Any settings key can be overridden at startup with
**`ONECLIENT_SETTING_<KEY>`**; values are parsed as JSON and then as a plain
string. Verified examples from the source:

```sh
ONECLIENT_SETTING_THEME=light
ONECLIENT_SETTING_MAX_CONCURRENT_REQUESTS=10
```

### Network, accounts and downloads

#### Net 1: Microsoft / browser sign-in fails

The auth layer has built-in guidance
(`packages/oneclient_auth/src/diagnostics.rs`). Match your symptom:

- **Browser window closed or expired** — *"The Microsoft sign-in window was
  closed or expired before sign-in finished."* Start sign-in again, complete it
  in the browser, and allow the redirect back to OneClient. Device-code flow
  can also expire (`device authorization expired before the user signed in`);
  retry promptly.
- **Xbox first-step failure / clock skew** — *"This is most often caused by
  your system clock or time zone being out of sync."* Enable automatic
  date/time, sync the clock, restart OneClient.
- **HTTP 429 on the Minecraft token step** — too many attempts; wait about an
  hour before retrying.
- **Minecraft profile missing** — the account may not own Java Edition, the
  profile may still be generating after purchase, or the wrong Microsoft
  account was used. Sign into the official Minecraft Launcher once and launch
  Java Edition there, wait up to an hour for a recent purchase, then retry.
- **Xbox restriction codes** (family settings, region, age verification,
  suspended account, no Xbox profile) are mapped to specific instructions with
  support links in `diagnostics.rs`.

#### Net 2: Saved session expired or refresh fails

A stored refresh token can expire or be revoked. The refresh path treats
`invalid_grant` as a normal re-login requirement
(`packages/oneclient_auth/src/store.rs`). Fix: sign **out** of the affected
account in Settings → Accounts, sign in again, then launch. If the browser
loopback server cannot start (`failed to start the loopback redirect server`),
check that nothing blocks localhost ports and that security software is not
intercepting the redirect; the device-code flow is the fallback.

`auth.json` in `<data>` holds credentials; protect it and do not upload it to
logs or issues (the log layer also censors the Minecraft username in game logs).

#### Net 3: Download hash, checksum or incomplete-file errors

Verified error strings:

```text
download hash mismatch for {path}: expected {expected}, got {actual}
{source_desc} hashed to {actual}, expected {expected}
{source_desc} ended after {actual} of {expected} bytes
```

These mean a downloaded file is corrupt or truncated (unstable connection,
proxy/antivirus interference, disk problem). Fixes:

1. Retry the download — the launcher supports pause/cancel/resume with
   persistent `.part` files (noted in the 2.16.1 changelog).
2. Run **Verify Files** / `oneclient cluster "<c>" repair` for game files.
3. Check free disk space and exclude `<data>` from antivirus real-time
   scanning or cloud sync.
4. If it always fails on the same file/host, test the network path (see
   [Net 4](#net-4-proxy-tls-antivirus-https-scanning-or-vpn)).
5. For CurseForge packs, some files must be downloaded manually in a browser;
   place them where the importer scans (`--scan` folders) and retry.

#### Net 4: Proxy, TLS, antivirus HTTPS scanning or VPN

HTTP uses reqwest with **rustls + the OS native root store**
(`tls-rustls-ring-native-roots`) and the **system-proxy** feature. The network
classifier (`packages/oneclient_net/src/error.rs`) produces specific guidance:

- **Certificate interception** — *"Something on this network or machine is
  intercepting secure connections … usually antivirus HTTPS scanning, a school
  or workplace filter, or a VPN. Try another network, turn off HTTPS/SSL
  scanning in your antivirus, or ask your network administrator to allow
  OneClient."*
- **Handshake failure** — a proxy/filter with outdated TLS; try another
  network or disable HTTPS scanning.
- **DNS failure** — check connectivity, disable VPN/proxy, or try a resolver
  such as `1.1.1.1`.
- **Generic unreachable** — check firewall/proxy/VPN.

Because native roots are used, a corporate TLS-inspection root installed in the
**OS certificate store** is trusted by the launcher; a root installed only into
a browser's own store is not. Standard proxy environment variables
(`HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY` and their lowercase forms) and system
proxy settings are honored by the underlying client.

If requests fail with `ConsentRequired`, the Terms/Privacy have been declined;
accept them in Settings to re-enable Polyfrost-hosted services.

#### Net 5: Custom API endpoints and Poly+ websocket problems

Settings → **APIs** exposes overrides for the Modrinth/CurseForge API keys and
three endpoints (`custom_api_endpoint`, `custom_meta_url_base`,
`custom_plus_endpoint` in `LauncherSettings`; UI in
`packages/oneclient_app/src/view/app/settings/apis.rs`). Blank values restore
the defaults:

| Setting | Default constant |
|---|---|
| Metadata API | `https://meta.polyfrost.org` |
| Meta/data base | `https://data-v2.polyfrost.org` |
| Poly+ backend | `https://plus.polyfrost.org` |
| Modrinth | `https://api.modrinth.com` |
| CurseForge | `https://api.curseforge.com/v1` (game id 432) |
| Log upload | `https://api.mclo.gs/1` |

The same fields can be set with `ONECLIENT_SETTING_CUSTOM_API_ENDPOINT`,
`ONECLIENT_SETTING_CUSTOM_META_URL_BASE` and
`ONECLIENT_SETTING_CUSTOM_PLUS_ENDPOINT`. In **debug builds only**,
`ONECLIENT_PLUS_URL` overrides the Poly+ base URL
(`packages/oneclient_polyplus/src/lib.rs`).

Poly+ social/session features use a websocket at
`<plus-base>/session/.../websocket` (`oneclient_polyplus/src/session.rs`). A
handshake **401** is treated as an authorization problem — re-login to the
Poly+/Minecraft account; other handshake failures usually mean a proxy blocks
WebSocket upgrades. Poly+ is also disabled by the ToS consent gate.

### Discord Rich Presence

#### Discord 1: Rich Presence does not appear

The integration (`packages/oneclient_discord/src/lib.rs`) connects to the local
Discord IPC using client ID `1426999264633946334`, shows **"Playing Minecraft"**
with the cluster and version while a game runs, and **"Idle / In the launcher"**
otherwise. It retries a failed connection every **60 seconds** and polls
liveness every 60 seconds.

Checklist:

1. **Enable the toggle:** Settings → Launcher → **Discord RPC** ("Enable
   Discord Rich Presence."). It applies on the next presence update; restarting
   the app is the surest way.
2. **Run the Discord desktop client** on the same machine and user. Browser
   Discord does not expose the local IPC socket. The debug log line is
   `Discord RPC connect failed (is Discord running?)` — enable **Log Debug
   Info** in Settings → Developer (or `RUST_LOG=debug`) to see it; normal
   filters hide that debug message.
3. **Linux socket visibility:** Discord IPC is a Unix socket under
   `$XDG_RUNTIME_DIR` named `discord-ipc-0`. If Discord runs in a **Flatpak**,
   its socket lives under `$XDG_RUNTIME_DIR/app/com.discordapp.Discord/`; the
   OneClient Flatpak manifest already grants
   `--filesystem=xdg-run/discord-ipc-0` and
   `--filesystem=xdg-run/app/com.discordapp.Discord:create`. If you installed
   OneClient as a Flatpak but Discord natively (or vice versa) and tightened
   permissions, verify those paths are visible inside the sandbox
   (`flatpak override --show org.polyfrost.OneClient`). Snap Discord uses its
   own runtime directory; the reconnect tests in the crate explicitly account
   for `SNAP` and `XDG_RUNTIME_DIR`.
4. **Wait a minute after restarting Discord** — the changelog notes that
   presence returns within a couple of minutes after Discord restarts.
5. Activity only updates while OneClient is running; fully quitting the
   launcher clears the presence. A stuck stale presence in Discord usually
   clears when the IPC connection drops.

### Updates and installers

#### Update 1: The in-app updater is disabled or fails

The updater (`packages/oneclient_cli/src/update.rs`,
`packages/oneclient_app/src/updater.rs`) fetches
`…/releases/latest/download/latest.json` and verifies the artifact signature
against the public key pinned in `UPDATER_PUBKEY`. Self-update is possible only
when **all** of these hold:

- release build (debug builds never self-update);
- `ONECLIENT_DISABLE_AUTOUPDATE` is **not** `1`;
- on Linux, the app is running as an **AppImage** (`APPIMAGE` environment
  variable present).

On Linux **deb/RPM/COPR/AUR/Flatpak** installs the app deliberately does not
replace system-managed files; it shows a notification with the releases link
instead. Update through your package manager (`sudo apt upgrade`,
`sudo dnf upgrade`, your AUR helper, `flatpak update`).

If an in-app download fails, the update card switches to a manual-download
message pointing at the releases page; the failure is also logged as
`update check failed: …`. You can disable update checks entirely with
`ONECLIENT_DISABLE_AUTOUPDATE=1` (used by the CLI's own tests).

#### Update 2: Windows NSIS installer and the VC++ runtime prompt

The Windows release is an NSIS `*-setup.exe` (x86_64 and ARM64), signed by
SignPath. The installer script in the app Cargo.toml:

- waits up to ~10 seconds for a running `oneclient_app.exe` to exit during
  silent/passive updates (the updater starts the installer and then tells the
  app to quit);
- removes the stale Tauri-era `OneClient.exe` (with reboot fallback if
  locked) and an old root Start Menu shortcut;
- checks for the **Microsoft Visual C++ Redistributable 14.40+** (x64 registry
  key) and, in interactive installs, tells you to install it from
  <https://aka.ms/vs/17/release/vc_redist.x64.exe> and re-run. The release
  pipeline also places app-local, Microsoft-signed CRT DLLs next to
  `oneclient_app.exe`, so most installs do not need the system redistributable.

For a silent install (used and smoke-tested in CI):

```powershell
.\OneClient_*-setup.exe /S /D=C:\OneClient
```

`/S` is silent and `/D=<dir>` sets the install directory and must be the last
argument. If the updater-launched installer cannot close the running app, quit
OneClient from the tray first and run the downloaded installer manually.

#### Update 3: macOS DMG, Intel/Apple Silicon and Gatekeeper

Releases provide signed, notarized DMGs and `.app` bundles for both
`aarch64-apple-darwin` and `x86_64-apple-darwin` (Intel deployment target
10.14). The updater uses the `.app.tar.gz` artifact. If macOS blocks a manually
downloaded build, the normal Gatekeeper flow applies because the artifact is
notarized; if a specific build is notarized incorrectly, the release workflow
would have failed its `notarytool` wait — verify you downloaded the asset from
the official release and not a third-party mirror. Rosetta is not required:
choose the `x86_64` asset for Intel and `aarch64` for Apple Silicon; the
updater can also move an emulated Windows x64 install to ARM64, but on macOS
the architecture is fixed per asset.

#### Update 4: AppImage, deb, RPM/COPR, AUR and Flatpak

- **AppImage:** mark executable (`chmod +x OneClient_*.AppImage`) and run;
  requires FUSE 2 (`sudo apt install libfuse2`). The updater replaces the
  AppImage in place.
- **deb:** install with `sudo apt install ./OneClient_*_linux_x86_64.deb`;
  it depends on `libdecor-0-plugin-1-cairo`.
- **RPM:** `sudo dnf install ./OneClient_*_linux_x86_64.rpm`; the COPR route is
  `sudo dnf copr enable polyfrost/OneClient && sudo dnf install oneclient-bin`.
  The COPR spec (`distribution/copr/oneclient-bin.spec`) also lists `libxdo`
  and `dbus-libs` runtime requirements.
- **Arch/AUR:** install `oneclient-bin` with your AUR helper; the PKGBUILD
  extracts the release deb and symlinks `/usr/bin/oneclient` to the app.
- **Flatpak:** install the downloaded bundle with
  `flatpak install ./OneClient_*_linux_x86_64.flatpak`; updates come from the
  bundle/remote, not the in-app updater. The manifest is x86_64-only.

The packaging metadata versions in `distribution/copr/*.spec` and the AUR
`PKGBUILD` can lag the workspace version; the release workflow renames the
uploaded deb/rpm to the `OneClient_<version>_linux_x86_64.*` scheme those
recipes expect.

#### Update 5: Manual update, rollback and clean reinstall

- **Manual update:** download the asset for your platform from the releases
  page (this fork's updater uses
  <https://github.com/itsNasif/OneLauncher-Offline/releases/latest>;
  the README also links upstream Polyfrost releases) and install over the
  existing copy. Your data directory is untouched by installers.
- **Rollback:** install an older release asset. Before first launch of the
  older build, note that the database may already have newer migrations
  applied; the migrator tolerates *missing* migration records
  (`set_ignore_missing(true)`), but a much older build may not understand newer
  schema. For a clean rollback, restore a pre-upgrade snapshot with
  `oneclient recovery restore` (see [Data 1](#data-1-a-migration-error-at-startup)).
- **Clean reinstall:** uninstall the package/app, optionally rename
  `<data>` to a backup (do **not** delete it if you want saves), reinstall,
  and let the app create a fresh data directory. Copy back only the
  `clusters/<folder>/saves` and `screenshots` you need; keep `auth.json` and
  `user_data.db` out if they were the source of corruption.

### Collecting logs and system information

#### Report 1: Use the in-app log viewer and mclo.gs

For game problems, open the cluster's **Logs** tab:

- browse `logs/latest.log`, rotated logs and crash reports;
- filter by level, search, and tail live output;
- use **Upload** to send the log to **mclo.gs** and get a public link. The
  confirmation dialog warns that the log is public; the uploader trims
  over-long logs (keeping start+end by default, or start only with
  `--keep-start` in the CLI) and the log reader censors the username.
- the **Thread dump** button captures what every game thread is doing for a
  frozen game (requires a full JDK with `jcmd`; a JRE without `jcmd` reports
  `this Java installation has no jcmd`).

Settings → **Developer** additionally provides **Log Debug Info** (raises the
filter to debug; the UI notes a restart), a live **Log Console**, and a
**Debug** page.

#### Report 2: Launcher log files and the crash file

- **Launcher logs (release builds):** `<data>/logs/<timestamp>.log`, one file
  per launch. The filename is the local RFC 3339 timestamp with `:` replaced by
  `-` (`packages/oneclient_core/src/logger.rs`). Debug builds log to stdout and
  the in-app console only — no file layer is installed in debug.
- **Open the launcher log folder quickly:** press
  **Ctrl+Shift+O** (**Cmd+Shift+O** on macOS) in the app
  (`packages/oneclient_app/src/layout/animated_outlet.rs`).
  On Linux the tray menu also has **Show logs**; that tray item is disabled on
  Windows/macOS in this version, so use the shortcut or the folder directly.
- **Early crash file:** `OneClient-crash.txt` in `~/.cache` on Linux or the OS
  temp directory elsewhere (see
  [UI 5](#ui-5-the-app-crashes-before-any-window-or-log-file-exists)).
- **Game logs:** `<data>/clusters/<folder>/cluster-output.log`,
  `<data>/clusters/<folder>/logs/latest.log`, and
  `<data>/clusters/<folder>/crash-reports/`.

#### Report 3: Use the `oneclient` CLI for diagnostics

```sh
# Version + kernel + CPU + RAM + resolved data/config folders
oneclient info

# Disk usage and reclaimable caches
oneclient storage report
oneclient storage report --json

# List clusters and their logs
oneclient clusters list
oneclient cluster "<name-or-id>" log list
oneclient cluster "<name-or-id>" log show --tail 200
oneclient cluster "<name-or-id>" log follow
oneclient cluster "<name-or-id>" log upload latest.log

# Database snapshots / repair
oneclient recovery snapshots
oneclient cluster "<name-or-id>" repair
```

The CLI's own verbosity is controlled by repeating `-v` (`-v` info, `-vv`
debug) or by `RUST_LOG`. For the GUI app, `RUST_LOG` wins over the built-in
filter at startup; for example:

```sh
RUST_LOG=oneclient_core=debug,oneclient_java=trace cargo run -p oneclient_app
```

The default filter already pins noisy dependencies (`hyper`, `reqwest`,
`rustls`, `winit`, `sqlx::query`, …) to `warn` while keeping the launcher's own
crates at `info`/`debug` (`logger.rs`).

#### Report 4: What to put in a bug report

The bug form asks for a description, reproduction steps, expected behavior and
**Operating System information**. A high-quality report includes:

1. **OneClient version** — from the title/settings, `oneclient info`, or the
   installer filename (for example `2.16.1`), and whether it is a release,
   nightly or source build.
2. **OS and architecture** — Windows 11 x64/ARM64, macOS version + Intel/Apple
   Silicon, or Linux distro + desktop (Wayland/X11). `oneclient info` prints
   kernel, CPU and RAM.
3. **The relevant log** — launcher `<data>/logs/*.log` for startup/update/network
   issues; `cluster-output.log` + `logs/latest.log` + the newest
   `crash-reports/*` for game issues; `OneClient-crash.txt` for launch crashes.
   Upload game logs to mclo.gs or attach the files; **remove tokens/personal
   paths if needed** (the launcher already censors usernames in game logs, but
   launcher logs may contain local paths).
4. **Reproduction steps**, the cluster's Minecraft version/loader, and whether
   the issue happens with a fresh cluster.
5. **What you already tried** from this guide (Verify Files, Java change,
   recovery restore, renderer toggle, …).

File it at the tracker matching your build — this fork's
[bug report form](https://github.com/itsNasif/OneLauncher-Offline/issues/new/choose)
or upstream [Polyfrost/OneLauncher issues](https://github.com/Polyfrost/OneLauncher/issues)
— or ask first in [Discord](https://polyfrost.org/discord).

---

*Some operational details (exact Freya renderer names, third-party AppImage
extraction behavior, and the contents of the private website repository) are
flagged in the text as not directly verified in this checkout. When in doubt,
prefer the in-app screens and `oneclient info` output of the build you are
actually running.*
