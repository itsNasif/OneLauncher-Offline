# Getting Started

Welcome to the OneClient / OneLauncher monorepo. This guide takes you from a fresh
clone to a running development build of the **OneClient** desktop app and the
`oneclient` command-line interface (CLI).

It was written against workspace version **2.16.1** (`[workspace.package]` in the
root [`Cargo.toml`](../Cargo.toml)). Commands and package lists below were checked
against files in this repository; when something is true only for CI, that is called
out explicitly.

## Contents

- [What this repository is](#what-this-repository-is)
- [Prerequisites](#prerequisites)
  - [Rust toolchain](#rust-toolchain)
  - [Python 3 and a JDK (required by a build script)](#python-3-and-a-jdk-required-by-a-build-script)
  - [Windows](#windows)
  - [macOS](#macos)
  - [Linux](#linux)
  - [Optional tooling](#optional-tooling)
- [Get the source](#get-the-source)
- [Build and run the app](#build-and-run-the-app)
  - [What the dev-profile overrides do](#what-the-dev-profile-overrides-do)
- [Use the command-line interface](#use-the-command-line-interface)
  - [Global flags](#global-flags)
  - [Subcommands](#subcommands)
  - [Examples](#examples)
- [First launch and where data lives](#first-launch-and-where-data-lives)
- [Editor setup](#editor-setup)
- [Verify it works](#verify-it-works)
- [If something goes wrong](#if-something-goes-wrong)
- [Next steps](#next-steps)

## What this repository is

This is a **private fork/mirror** of the OneClient / OneLauncher monorepo. The
original upstream project is [**Polyfrost/OneLauncher**](https://github.com/Polyfrost/OneLauncher)
(see the links in [`README.md`](../README.md) and the clone URL in
[`CONTRIBUTING.md`](../CONTRIBUTING.md)).

- **What it contains:** the OneClient Minecraft launcher and its core backend as a
  single Rust workspace. The workspace has 17 crates under
  [`packages/`](../packages/), including:
  - `oneclient_app` — the Freya/Skia/Winit desktop GUI (the app you run).
  - `oneclient_cli` — the command-line interface; its binary is named **`oneclient`**.
  - Libraries such as `oneclient_core`, `oneclient_common`, `oneclient_db`,
    `oneclient_content`, `oneclient_cluster`, `oneclient_java`, `oneclient_mc`,
    `oneclient_net`, `oneclient_protocol`, and `polyio`.
- **Language/toolchain:** Rust **edition 2024**, declared minimum version
  **Rust 1.97** (`rust-version = "1.97"` in the root [`Cargo.toml`](../Cargo.toml)).
- **GUI stack:** [Freya](https://freyaui.dev/) 0.5.4 rendered with Skia via
  `freya-skia-safe`/`freya-winit`. The `freya*` crates are **git-patched** to a
  Polyfrost fork in the root `Cargo.toml` (`[patch.crates-io]`, pinned to revision
  `f3226e81115d31a3775293dda8b81b84ed0c3c9a`), and `plusrenderer` is a git
  dependency pinned to tag `v1.3.2`.
- **License:** the code is **GPL-3.0-only** (`license = "GPL-3.0-only"` in the root
  `Cargo.toml`; full text in [`LICENSE`](../LICENSE)). Read
  [`ATTRIBUTION.md`](../ATTRIBUTION.md) for copyright and third-party notices. Note
  that Polyfrost branding assets (logos, images) are **all rights reserved** even
  though the code is GPL.
- **No Node.js build is involved.** The root [`package.json`](../package.json) is a
  dependency-free stub; everything is built with Cargo.

## Prerequisites

### Rust toolchain

Install Rust with [rustup](https://rustup.rs/). The workspace requires **Rust 1.97
or newer** (root [`Cargo.toml`](../Cargo.toml), and the "Requirements" section of
[`README.md`](../README.md)).

> **There is no `rust-toolchain.toml` file in this repository** (checked at the
> repository root and in every subdirectory), so rustup will not automatically
> select a version for you. Make sure your default toolchain is current:
>
> ```sh
> rustup update stable
> rustc --version   # must report 1.97.0 or newer
> ```

CI installs the `stable` toolchain with the `cargo`, `clippy`, `rustc`, and
`rustfmt` components through the shared composite action
[`.github/actions/setup-rust/action.yml`](../.github/actions/setup-rust/action.yml).
You only need `clippy` and `rustfmt` if you intend to run the lint/format commands
below (recommended for contributors).

### Python 3 and a JDK (required by a build script)

This is easy to miss because the top-level README only mentions Rust. The crate
`oneclient_core` has a build script,
[`packages/oneclient_core/build.rs`](../packages/oneclient_core/build.rs), that
compiles the "offline skin" Java agent from source via
[`distribution/offline-skin/build.py`](../distribution/offline-skin/build.py).
Because both `oneclient_app` and `oneclient_cli` depend on `oneclient_core`,
**building either one requires these tools**:

- **Python 3** (`python`/`python3` on `PATH`, or set the `PYTHON` environment
  variable). The build script searches for `python`/`python3` and fails with
  *"Building the Java agents requires Python 3"* if none works.
- **A full JDK 17 or newer** — `javac` is required; a JRE alone is not enough. The
  script compiles with `javac --release 8` (the resulting agent still runs on Java
  8). You can point at a specific install with `JAVA_HOME` or `JAVAC`.

What CI does (verified in
[`oneclient_release.yml`](../.github/workflows/oneclient_release.yml) and
[`oneclient_nightly.yml`](../.github/workflows/oneclient_nightly.yml)):

- `actions/setup-python` with Python `3.x`.
- `actions/setup-java` with the **Temurin 21** distribution.

On the **first** build,
[`distribution/offline-skin/agent_build.py`](../distribution/offline-skin/agent_build.py)
also downloads a checksum-pinned ASM jar
(`org.ow2.asm:asm:9.10.1` from Maven Central) and caches it under
`target/offline-skin`. If you build offline, set `ONEFORALL_ASM_JAR` to a local copy
of that exact jar (see
[`distribution/offline-skin/README.md`](../distribution/offline-skin/README.md)).

### Windows

The release and nightly workflows build on `windows-latest` (x86_64) and
`windows-11-arm` (ARM64) using the **MSVC** toolchain. The workspace's
[`.cargo/config.toml`](../.cargo/config.toml) only configures
`x86_64-pc-windows-msvc` and `aarch64-pc-windows-msvc` targets (an 8 MB stack flag),
which confirms the MSVC ABI is expected.

For a local build you need:

1. **Visual Studio C++ Build Tools** (or Visual Studio 2022 with the *Desktop
   development with C++* workload), providing MSVC and the Windows SDK. This is the
   standard rustup `msvc` prerequisite.
2. **LLVM / clang** for Skia's `bindgen` step. The x86_64 CI runner already includes
   it, so the workflow installs nothing there. For **Windows on ARM64**, the
   workflow explicitly verifies `C:\Program Files\LLVM\bin\clang-cl.exe`, puts LLVM
   on `PATH`, and sets `LLVM_HOME` (see the "(Windows ARM) Set up Skia build
   environment" step in
   [`oneclient_release.yml`](../.github/workflows/oneclient_release.yml)). If an
   x86_64 local build cannot find `libclang`, install LLVM from
   <https://llvm.org/builds/> (or `winget install LLVM.LLVM`).

> The VC++ runtime DLL staging performed by
> [`distribution/windows/bundle-crt.py`](../distribution/windows/bundle-crt.py) is
> only for producing the installer in CI; a normal `cargo run` does not need it.

### macOS

CI builds on `macos-latest` for both `aarch64-apple-darwin` (Apple Silicon) and
`x86_64-apple-darwin` (Intel). No Homebrew packages are installed by the workflows.

- Install the **Xcode Command Line Tools**, which provide `clang`, the macOS SDK,
  and `libclang`:

  ```sh
  xcode-select --install
  ```

  This is also the documented fix in the "Common Errors" section of
  [`CONTRIBUTING.md`](../CONTRIBUTING.md).
- The `MACOSX_DEPLOYMENT_TARGET=10.14` setting and the `xcrun actool` icon-catalog
  step in the release workflow are **packaging/release concerns** for Intel builds;
  a local `cargo run` does not need them.

### Linux

The authoritative list is the "(Linux) Install system dependencies" step, identical
in both [`oneclient_release.yml`](../.github/workflows/oneclient_release.yml) and
[`oneclient_nightly.yml`](../.github/workflows/oneclient_nightly.yml), run on
`ubuntu-22.04`:

```sh
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  build-essential cmake pkg-config clang python3 \
  libfontconfig-dev libfreetype-dev \
  libgl1-mesa-dev libx11-dev libxcursor-dev libxi-dev libxrandr-dev \
  libxkbcommon-dev libxkbcommon-x11-dev libwayland-dev libdbus-1-dev \
  libfuse2
```

What these are for, based on the build files:

| Packages | Why they are present |
| --- | --- |
| `build-essential`, `cmake`, `clang` | C/C++ build tooling for native/`-sys` and Skia-related builds; `clang` also provides `libclang` for the Skia `bindgen` step. |
| `pkg-config` | Native library discovery (the Skia bindings and other `-sys` crates query it). |
| `python3` | Required by the offline-skin agent build script (see [above](#python-3-and-a-jdk-required-by-a-build-script)). |
| `libfontconfig-dev`, `libfreetype-dev` | Font discovery/rendering used by the GUI/Skia stack. |
| `libgl1-mesa-dev` | OpenGL development headers for the graphics stack. |
| `libx11-dev`, `libxcursor-dev`, `libxi-dev`, `libxrandr-dev` | X11 windowing, cursor, input, and monitor handling (winit/Skia). |
| `libxkbcommon-dev`, `libxkbcommon-x11-dev` | Keyboard handling. |
| `libwayland-dev` | Wayland windowing support. |
| `libdbus-1-dev` | D-Bus integration (the app depends on `zbus` on Linux). |
| `libfuse2` | FUSE runtime used when running/packaging **AppImages**; not needed just to compile and run via Cargo. |

**No GTK development package is required or installed.** The resolved dependency
list for the file-dialog crate `rfd` 0.17.2 in [`Cargo.lock`](../Cargo.lock)
contains `wayland-*` crates and **no `gtk-sys`/GTK crate**. The list above is the
complete set the project's own CI installs; do not add GTK packages "just in case".

For Fedora/RHEL/Arch/etc., install the equivalents of those `-dev`/`-devel`
packages with your package manager. The exact mapping varies by distribution and is
not documented in this repository, so the Debian/Ubuntu list is the only
repository-verified source.

**Nix users:** [`flake.nix`](../flake.nix) does **not** define a development shell
(`devShell`); its only package,
[`nix/package.nix`](../nix/package.nix), wraps the prebuilt release **AppImage**.
Its `extraPkgs` list is therefore a useful cross-check of the AppImage's *runtime*
libraries rather than build dependencies: `vulkan-loader`, `libxkbcommon`,
`wayland`, `libGL`, `openal`, `libpulseaudio`, `libxcursor`, `libxrandr`,
`libxxf86vm`, `libgpg-error`, `libgcrypt`, plus `jdk8`, `jdk17`, and `jdk21`.

### Optional tooling

These tools are referenced by the repository. Install them only when you need the
matching job.

| Tool | Used for | Verified references |
| --- | --- | --- |
| [`cargo-packager`](https://github.com/crabnebula-dev/cargo-packager) | Bundling installers (`nsis` on Windows, `app`/`dmg` on macOS, `deb`/`appimage` on Linux). Config is `[package.metadata.packager]` in [`packages/oneclient_app/Cargo.toml`](../packages/oneclient_app/Cargo.toml). | [`README.md`](../README.md) ("Packaging / Releasing"); release/nightly workflows pin **0.11.8**. README install command: `cargo install cargo-packager --locked`. |
| [Knope](https://knope.tech) | Managing `.changeset/` change files, bumping the shared version, and generating [`CHANGELOG.md`](../CHANGELOG.md). | [`knope.toml`](../knope.toml), [`README.md`](../README.md), [`CONTRIBUTING.md`](../CONTRIBUTING.md); the release workflow pins **0.23.0** and runs `knope prepare-release`. README install command: `cargo install knope`. |
| `cargo-generate-rpm` | Building the standalone RPM in the release workflow (packaging only). | `oneclient_release.yml` pins **0.21.0** via the shared [`install-cargo-tool`](../.github/actions/install-cargo-tool/action.yml) action. |

The shared `install-cargo-tool` action uses `cargo-binstall` with a source-build
fallback; that is CI plumbing, not a prerequisite for development.

**Not referenced:** no configuration or workflow mentions `cargo-nextest`,
`cargo-watch`, or `sqlx-cli`. Tests run with plain `cargo test` (see
[Verify it works](#verify-it-works)), and the
[`.sqlx/`](../.sqlx/) directory present in the repository holds the offline SQLx
query cache (it is not listed in [`.gitignore`](../.gitignore)), so normal builds
and tests do **not** need a database server or `sqlx-cli`. The only `DATABASE_URL`
mention is a commented-out line in
[`packages/oneclient_db/.env.template`](../packages/oneclient_db/.env.template).

## Get the source

Clone the private repository (your GitHub account must have been granted access;
an HTTP 404 or authentication prompt here means the account lacks access):

```sh
git clone https://github.com/behindofficial/OneLauncher-website.git
cd OneLauncher-website
```

### Relationship to `origin` and upstream

The original upstream is the public Polyfrost repository:

```text
https://github.com/Polyfrost/OneLauncher
```

If you also sync upstream changes, add it as a remote (the conventional name is
`upstream`):

```sh
git remote add upstream https://github.com/Polyfrost/OneLauncher.git
git fetch upstream
```

Remote **names are local to each clone**, so they may not match what you expect. In
the working copy used to write this guide, [`.git/config`](../.git/config) contains:

- `origin` → `https://github.com/itsNasif/OneLauncher-Offline.git`
- `website` → `https://github.com/behindofficial/OneLauncher-website.git`

A fresh clone of `OneLauncher-website.git` will instead call that URL `origin`. Use
`git remote -v` in your own clone to see the actual names and URLs, and rename or
add remotes as needed.

## Build and run the app

From the repository root:

```sh
# Debug build and launch of the GUI app
cargo run -p oneclient_app
```

The first build takes a long time: Cargo compiles the whole workspace, builds the
Freya/Skia stack (downloading prebuilt Skia binaries when available), and runs the
Java agent build. Subsequent builds are incremental.

For an optimized build:

```sh
# Compile a release binary only
cargo build --release -p oneclient_app

# Compile and run it
cargo run --release -p oneclient_app
```

The release binary is `target/release/oneclient_app` (`.exe` on Windows). The
release profile in the root [`Cargo.toml`](../Cargo.toml) uses fat LTO,
`codegen-units = 1`, `opt-level = 3`, and `panic = "abort"`, so release builds are
noticeably slower to compile than debug builds.

### What the dev-profile overrides do

The root [`Cargo.toml`](../Cargo.toml) contains per-package overrides under
`[profile.dev.package.*]`:

```toml
[profile.dev.package.image]
opt-level = 3
[profile.dev.package.png]
opt-level = 3
[profile.dev.package.zune-jpeg]
opt-level = 3
[profile.dev.package.image-webp]
opt-level = 3
[profile.dev.package.fdeflate]
opt-level = 3
[profile.dev.package.miniz_oxide]
opt-level = 3
```

Dependencies are normally compiled in debug mode (`opt-level = 0`), which makes
image decoding very slow. The comment in `Cargo.toml` explains that screenshot
thumbnails and gallery tiles decode through these crates and are "too slow
unoptimized". Compiling just these image codecs at `opt-level = 3` keeps the rest of
your debug build fast while making images usable in development. You do not need to
set anything yourself; Cargo applies these automatically.

## Use the command-line interface

The CLI lives in [`packages/oneclient_cli`](../packages/oneclient_cli) and produces a
binary named **`oneclient`** (see its `[[bin]]` table in
[`packages/oneclient_cli/Cargo.toml`](../packages/oneclient_cli/Cargo.toml)). It is a
library plus one binary, so pass `--bin oneclient` explicitly when using `cargo run`:

```sh
cargo run -p oneclient_cli --bin oneclient -- --help
cargo run -p oneclient_cli --bin oneclient -- --version
```

The `--` separates Cargo's arguments from arguments passed to `oneclient`. The
release workflow builds it with:

```sh
cargo build --release -p oneclient_cli --bin oneclient
# produces target/release/oneclient (or oneclient.exe)
```

The CLI's own help text states: *"Commands run inside OneClient when it is open, and
on their own otherwise."* If the GUI app is running, most commands are forwarded to
it over a local IPC socket; otherwise the CLI runs headless
([`src/bin/oneclient/main.rs`](../packages/oneclient_cli/src/bin/oneclient/main.rs)).
`--help` and `--version` are handled by clap before any IPC.

### Global flags

Defined on the `Cli` struct in
[`packages/oneclient_cli/src/lib.rs`](../packages/oneclient_cli/src/lib.rs):

| Flag | Meaning |
| --- | --- |
| `--launch <FOLDER>` | Launch a cluster by its folder name. |
| `--share <CODE>` | Import a shared cluster by its share code. |
| `-v`, `--verbose` | Repeatable count (`-v`, `-vv`); raises CLI logging from `error` to `info`/`debug` on stderr. |
| `--help` / `--version` | Standard clap help and version (the version comes from the workspace version). |

A hidden positional `URL` also accepts `oneclient://launch/<folder>` and
`oneclient://share/<code>` links.

### Subcommands

The complete top-level grammar is the `CliCommand` enum in
[`packages/oneclient_cli/src/cli.rs`](../packages/oneclient_cli/src/cli.rs). These
are the real subcommands (descriptions condensed from their doc comments):

| Command | Purpose |
| --- | --- |
| `setup` | First-time setup, or finish setup (`--data-dir`, `--accept-terms`, `--skip-import`, `--skip-login`). |
| `import` | Import a modpack (`import modpack`), a shared cluster (`import share`), or another launcher's data (`import detect/instance/file/run`). |
| `ps` | List running games. |
| `clusters` | Work with all clusters: `list`/`ls`, `create`, `launch --last`, `stop --all`, and `group list/rm`. |
| `cluster <CLUSTER>` (alias `c`) | Everything about one cluster: `launch`, `stop`, `stats`, `package` (alias `pkg`), `modpack` (alias `mp`), `bundle`, `world`, `screenshot`, `log`, `share`, `bisect`, plus settings/folder/info actions. |
| `package` (alias `pkg`) | Browse/search mods, resource packs, shaders, and data packs. |
| `config` | Launcher settings, and `config game` for the default game settings. |
| `cloud` | Cloud-synced clusters: `list`/`ls`, `sync`. |
| `bundle` | Bundle catalog: `sync`, `available --version <MC> [--loader ...]`. |
| `account` | Manage Minecraft accounts. |
| `java` | Manage Java runtimes: `list`/`ls`, `install <major>`, `available <vendor>`, `add <folder>`, `remove <runtime>`. |
| `versions [MC_VERSION]` | List Minecraft versions, or loaders for one version; `-a`/`--all` includes snapshots. |
| `stats` | Playtime and session statistics. |
| `storage` | Disk usage and moving the data folder. |
| `recovery` | Restore or reset a damaged database. |
| `terms` | Read, accept, or decline the terms of service. |
| `changelog` | Show the latest release notes; `--all` for every release. |
| `info` | Print version and system details for bug reports. |
| `self-update` | Check for a OneClient update. |
| `focus` | Bring the OneClient window to the front. |
| `quit` | Quit OneClient. |

Every command and its flags are documented in the binary's own help, which always
matches the checked-in code:

```sh
cargo run -p oneclient_cli --bin oneclient -- clusters --help
cargo run -p oneclient_cli --bin oneclient -- cluster --help
```

### Examples

These invocations use command shapes verified in the clap definitions and the
parser tests in
[`packages/oneclient_cli/src/cli.rs`](../packages/oneclient_cli/src/cli.rs):

```sh
# Print the version, e.g. oneclient 2.16.1
cargo run -p oneclient_cli --bin oneclient -- --version

# System/version information for a bug report
cargo run -p oneclient_cli --bin oneclient -- info

# List clusters (alias: ls), as JSON
cargo run -p oneclient_cli --bin oneclient -- clusters ls --json

# List Minecraft versions, including snapshots
cargo run -p oneclient_cli --bin oneclient -- versions --all

# List detected Java runtimes
cargo run -p oneclient_cli --bin oneclient -- java list

# Non-interactive first-run setup
cargo run -p oneclient_cli --bin oneclient -- setup \
  --accept-terms --skip-login --skip-import

# Launch a specific cluster and search packages
cargo run -p oneclient_cli --bin oneclient -- cluster MyWorld launch
cargo run -p oneclient_cli --bin oneclient -- package search sodium
```

## First launch and where data lives

When the app starts, a window titled **OneClient** opens (the title is the
`WINDOW_TITLE` constant in
[`packages/oneclient_app/src/constants.rs`](../packages/oneclient_app/src/constants.rs)).

On a genuinely fresh profile it shows the **onboarding wizard**, implemented in
[`packages/oneclient_app/src/view/onboarding/`](../packages/oneclient_app/src/view/onboarding/).
Its steps are: welcome, choosing the data location (only when no settings/database
exist), terms of service, importing from another launcher, language, signing in,
choosing bundles, preferences, and a summary. After onboarding, startup also syncs
the bundle catalog and cloud data, checks sessions, and may auto-install a Java
runtime
([`packages/oneclient_app/src/main.rs`](../packages/oneclient_app/src/main.rs)).
Expect network traffic on first launch; Java for Minecraft itself is also
downloaded on first game launch.

The app enforces a single running instance via a local IPC endpoint (a Unix domain
socket on Linux/macOS; the Windows build enables named-pipe support in
`oneclient_cli`) and registers the `oneclient://` URL scheme.

### Data, config, logs, and crashes

All paths are computed in
[`packages/oneclient_common/src/paths.rs`](../packages/oneclient_common/src/paths.rs).
The default root is:

```text
<platform data directory>/Polyfrost/<application name>
```

The application name is **`OneClient`** in release builds and **`OneClient-dev`** in
debug builds, so `cargo run` uses a separate profile from an installed release and
will not touch your real launcher data.

| Platform | Base data directory (`directories::BaseDirs::data_dir`) |
| --- | --- |
| Windows | `%APPDATA%` (Roaming) — the in-repo path tests explicitly assert a `Roaming` component |
| macOS | `~/Library/Application Support` |
| Linux | `$XDG_DATA_HOME` if set, otherwise `~/.local/share` |

So a debug build stores data at:

- Windows: `%APPDATA%\Polyfrost\OneClient-dev\`
- macOS: `~/Library/Application Support/Polyfrost/OneClient-dev/`
- Linux: `~/.local/share/Polyfrost/OneClient-dev/`

Inside that root:

| Path | Contents |
| --- | --- |
| `settings.json` | Launcher settings (including a custom data-directory relocation). |
| `user_data.db` | Main SQLite database. |
| `auth.json` | Account credentials/tokens. |
| `logs/` | Log files (release builds only — see note below). |
| `clusters/` | Per-cluster game folders and instances. |
| `metadata/java/` | Downloaded Java runtimes. |
| `ipc.sock`, `ipc.lock` | Single-instance/CLI IPC files (`ipc.sock` is the Unix socket path from `paths.rs`). |

Older versions used a different per-user local directory; if that location already
contains `settings.json`, it is adopted/migrated automatically
(`legacy_dir()` and the startup migration in `main.rs`).

**Logs:** in **release** builds, a timestamped file is written to
`logs/<RFC-3339 timestamp>.log`
([`packages/oneclient_core/src/logger.rs`](../packages/oneclient_core/src/logger.rs)).
In **debug** builds (including `cargo run`), the file layer is compiled out
(`#[cfg(not(debug_assertions))]`); logs are printed to the terminal instead. The
`RUST_LOG` environment variable overrides the built-in filter in both cases. The CLI
logs to stderr and honors `-v`/`-vv`.

**Crash reports:** a panic writes `OneClient-crash.txt` to the Linux cache
directory (`$XDG_CACHE_HOME` or `~/.cache`) and to the system temp directory on
other platforms
([`packages/oneclient_app/src/crash_report.rs`](../packages/oneclient_app/src/crash_report.rs)).

The data folder can be relocated from settings or with `oneclient storage move`.
For the full configuration and data-directory reference, see
[`configuration-and-data.md`](./configuration-and-data.md).

## Editor setup

The repository has an [`.editorconfig`](../.editorconfig) at its root. Its actual
settings are:

- All files: **tabs** for indentation, `indent_size = 4`, LF line endings, trailing
  whitespace trimmed, final newline inserted, UTF-8.
- `*.rs`: **`insert_final_newline = false`** (the one exception to the global
  final-newline rule).
- `*.nix`: spaces, width 2.
- `*.{yaml,yml}`: spaces, width 2.

There is **no committed `.vscode/` directory, `rustfmt.toml`, `.rustfmt.toml`,
`clippy.toml`, or `.clippy.toml`** (all checked). Rust formatting therefore uses
rustfmt's defaults with the edition inherited from the workspace (`2024`), and
Clippy uses its default lint levels. CI installs the `rustfmt` and `clippy`
components but does not currently run them as a workflow step;
[`CONTRIBUTING.md`](../CONTRIBUTING.md) asks contributors to run them locally:

```sh
cargo fmt
cargo clippy
```

Recommended setup:

1. Install **rust-analyzer** (for VS Code: the `rust-lang.rust-analyzer` extension;
   other editors have equivalent LSP support).
2. Let rust-analyzer use the same Rust toolchain. Remember that its background
   checks run build scripts, so Python 3 and a JDK must be installed (and visible to
   the GUI app launching your editor — restart the editor after installing them).
3. Enable format-on-save and Clippy checks. A minimal *personal*
   `.vscode/settings.json` (not committed by this repository) consistent with the
   EditorConfig looks like:

   ```json
   {
     "editor.formatOnSave": true,
     "rust-analyzer.check.command": "clippy",
     "files.eol": "\n"
   }
   ```

   The EditorConfig extension applies the tab/width rules automatically. Do not
   commit editor-local files unless the team agrees to add shared workspace
   settings.

## Verify it works

1. **GUI:** run `cargo run -p oneclient_app`. After the initial compile, a window
   titled **OneClient** appears and the onboarding flow starts (or the main window
   opens if a profile already exists).
2. **CLI version:**

   ```sh
   cargo run -p oneclient_cli --bin oneclient -- --version
   ```

   Expected output is the binary name and workspace version, for example
   `oneclient 2.16.1`.
3. **CLI help:**

   ```sh
   cargo run -p oneclient_cli --bin oneclient -- --help
   ```

   You should see the top-level options and the full subcommand list.
4. **Optional — run the same test subsets as CI**
   ([`.github/workflows/tests.yml`](../.github/workflows/tests.yml)):

   ```sh
   cargo test --locked --no-fail-fast -p oneclient_content -p oneclient_db
   cargo test --locked --no-fail-fast -p oneclient_core --test bundle_updates
   cargo test --locked --no-fail-fast -p oneclient_discord
   ```

## If something goes wrong

Start with the full troubleshooting page: [**`faq.md`**](./faq.md). The three most
common first-build failures are:

1. **Rust version / edition errors** (`edition 2024 is not supported`, or a
   `rust-version` requirement failure). There is no `rust-toolchain.toml` pin, so
   update manually:

   ```sh
   rustup update stable
   rustc --version
   ```

   You need 1.97 or newer.

2. **Missing native or build-tool dependencies.**
   - Linux: install the exact `apt-get` package set in [Linux](#linux)
     (`pkg-config`, `clang`/`libclang`, fontconfig/freetype, X11/Wayland/xkbcommon
     dev packages, etc.).
   - Windows: install the MSVC C++ Build Tools; on ARM64 also install LLVM/clang.
   - macOS: run `xcode-select --install`.
   - All platforms: the `oneclient_core` build script needs **Python 3** and a
     **JDK 17+ with `javac`** (a JRE is insufficient). Read the panic message from
     `packages/oneclient_core/build.rs`; set `PYTHON`, `JAVA_HOME`, or `JAVAC` as
     needed.

3. **Failures fetching git dependencies, Skia, or the ASM jar.** The build fetches
   the git-patched Freya crates and `plusrenderer` from GitHub (pinned revisions in
   the root `Cargo.toml`), prebuilt Skia archives for `freya-skia-bindings`, and the
   pinned ASM jar from Maven Central. Install Git, ensure network/proxy access to
   `github.com`, `crates.io`, `static.crates.io`, and `repo.maven.apache.org`, then
   retry. `cargo fetch` can pre-download Cargo dependencies; for an offline Java
   build set `ONEFORALL_ASM_JAR` (see
   [`distribution/offline-skin/README.md`](../distribution/offline-skin/README.md)).
   If the initial clone of `OneLauncher-website.git` fails, the GitHub account
   simply lacks access to the private repository.

## Next steps

- [**Development guide**](./development.md) — daily workflow, workspace layout,
  testing, and contributing a change.
- [**Build & release**](./build-and-release.md) — release profiles,
  cargo-packager bundles, installers, signing, and the CI release pipeline.
- [**Architecture**](./architecture.md) — how the app, CLI, IPC, core services, and
  data layer fit together.
- [**Configuration & data**](./configuration-and-data.md) — settings, data
  directories, relocation, logs, and the database.
- [**FAQ**](./faq.md) — answers to common build, runtime, and packaging questions.
