# Build, Packaging & Release

This guide is the authoritative map of how OneClient / OneLauncher `v2.16.1`
is compiled, bundled, signed, published, and updated. Every command, path,
format, workflow name, and secret name below was taken from the repository
files themselves — primarily the root [`Cargo.toml`](../Cargo.toml),
[`packages/oneclient_app/Cargo.toml`](../packages/oneclient_app/Cargo.toml),
[`knope.toml`](../knope.toml), [`.github/workflows/`](../.github/workflows),
[`.github/actions/`](../.github/actions), [`.signpath/`](../.signpath),
[`flake.nix`](../flake.nix) / [`nix/package.nix`](../nix/package.nix), and
[`distribution/`](../distribution).

It covers local release builds, the cargo-packager configuration, the Nix
flake, every CI workflow, changeset-driven versioning, code signing and
notarization, the updater/changelog manifests, and a step-by-step release
runbook.

> Related docs: [Getting Started](./getting-started.md) ·
> [Development](./development.md) ·
> [Configuration & Data](./configuration-and-data.md) ·
> [FAQ](./faq.md)

## Table of contents

1. [Build architecture at a glance](#1-build-architecture-at-a-glance)
2. [Compilation profiles](#2-compilation-profiles)
3. [Building the binaries](#3-building-the-binaries)
4. [cargo-packager configuration](#4-cargo-packager-configuration)
5. [Packaging locally (per OS)](#5-packaging-locally-per-os)
6. [Nix flake and `nix/`](#6-nix-flake-and-nix)
7. [The `distribution/` directory](#7-the-distribution-directory)
8. [CI/CD inventory](#8-cicd-inventory)
9. [The release pipeline in detail](#9-the-release-pipeline-in-detail)
10. [Nightly builds and the nightly-to-release bridge](#10-nightly-builds-and-the-nightly-to-release-bridge)
11. [Versioning, changesets and changelogs](#11-versioning-changesets-and-changelogs)
12. [Code signing, notarization and updater signatures](#12-code-signing-notarization-and-updater-signatures)
13. [Update and changelog manifests](#13-update-and-changelog-manifests)
14. [Caching and build performance](#14-caching-and-build-performance)
15. [Release runbook](#15-release-runbook)
16. [Secrets and variables reference](#16-secrets-and-variables-reference)
17. [Caveats and steps that cannot be traced from the tree](#17-caveats-and-steps-that-cannot-be-traced-from-the-tree)
18. [See also](#18-see-also)

---

## 1. Build architecture at a glance

The repository is a Cargo workspace (`resolver = "3"`, edition `2024`,
`rust-version = "1.97"`) with 17 crates under `packages/`. Two crates produce
shipped executables:

| Crate | Binary | Kind |
|---|---|---|
| `oneclient_app` | `oneclient_app` (`.exe` on Windows) | The Freya/Skia desktop application; default `src/main.rs` target |
| `oneclient_cli` | `oneclient` (`.exe` on Windows) | The `oneclient` command-line interface, also linked into the app (`oneclient_app` depends on `oneclient_cli`) |

Installers are **not** produced by Cargo. They are produced by
[cargo-packager](https://github.com/crabnebula-dev/cargo-packager) from the
`[package.metadata.packager]` table in
[`packages/oneclient_app/Cargo.toml`](../packages/oneclient_app/Cargo.toml),
plus one extra format (RPM) produced by `cargo-generate-rpm`.

```mermaid
flowchart LR
  subgraph src["Rust workspace (single version 2.16.1)"]
    APP["oneclient_app<br/>(GUI binary)"]
    CLI["oneclient_cli<br/>(oneclient binary)"]
    CORE["oneclient_core<br/>(build.rs compiles offline-skin Java agent)"]
  end

  APP --> CP["cargo packager 0.11.8"]
  CP --> NSIS["Windows: NSIS setup.exe"]
  CP --> DMG["macOS: .app + .dmg"]
  CP --> DEB["Linux: .deb + .AppImage"]
  DEB --> RPM["cargo generate-rpm → .rpm"]

  NSIS --> SP["SignPath (binary + installer)"]
  CLI --> SPC["SignPath (CLI, Windows)"]
  DMG --> APPLE["Developer ID sign + notarize"]
  CLI --> APPLEC["codesign + notarytool (macOS CLI)"]

  SP --> GH["GitHub Release oneclient-X.Y.Z<br/>installers + latest.json + downloads.json"]
  APPLE --> GH
  RPM --> GH
  SPC --> GH
  APPLEC --> GH
  GH --> PKG["AUR / COPR / Flatpak / Nix updater"]
  GH --> UPD["App auto-updater (latest.json + .sig)"]
  GH --> CL["Launcher changelog UI (changelog.json)"]
```

The canonical release channel is a **draft GitHub Release** tagged
`oneclient-<version>` created by the manually dispatched
`OneClient Release Build` workflow. Publishing that draft fans out to the
changelog publisher and the Linux package repositories.

---

## 2. Compilation profiles

All profile configuration lives in the root
[`Cargo.toml`](../Cargo.toml). The workspace ships a heavily optimized
`release` profile, two profiling variants, a build-script override, and
per-package `dev` overrides for image codecs.

### 2.1 The shipped `release` profile

From [`Cargo.toml` lines 191–198](../Cargo.toml):

```toml
[profile.release]
codegen-units = 1
debug = "line-tables-only"
lto = "fat"
opt-level = 3
panic = "abort"
split-debuginfo = "packed"
strip = true
```

What each setting means here, and its trade-off:

| Setting | Value | Effect and trade-off |
|---|---|---|
| `opt-level` | `3` | Maximum normal optimization. |
| `lto` | `"fat"` | Whole-workspace link-time optimization across **all** crates. Produces the smallest, fastest binary (a committed changeset is literally titled *“Release binary is roughly half the size with fat LTO and a single codegen unit”*, `.changeset/release_binary_fat_lto.md`), but the final link re-optimizes the entire dependency graph single-threaded and cannot be skipped by any build cache. |
| `codegen-units` | `1` | Each crate is compiled as one codegen unit, giving LLVM maximum cross-function optimization. Compiles slower than the default 16 units; the cost is paid in CI release builds. |
| `panic` | `"abort"` | Panics abort the process instead of unwinding, removing unwinding tables and shrinking the binary. Top-level errors are handled via `anyhow`/the crash reporter; there is no in-process panic recovery. |
| `strip` | `true` | Strips symbols from the shipped binary. Stack traces rely on the split debug files uploaded to Sentry (see [§9.6](#96-debug-symbols-sentry)). |
| `debug` | `"line-tables-only"` | Keeps line-number tables (enough for file/line backtraces) but not full variable/type debug info in the binary. |
| `split-debuginfo` | `"packed"` | Debug info is packed into separate artifacts — `.dSYM` bundles on macOS, `.pdb` on Windows, `.dwp` on Linux — instead of remaining in the executable. CI collects these for Sentry. |

The release workflow builds this exact profile. The nightly workflow does
**not** — see [§2.5](#25-how-nightlies-override-the-profile) and
[§14](#14-caching-and-build-performance).

### 2.2 Build-dependency override (`release.build-override`)

[`Cargo.toml` lines 186–189](../Cargo.toml):

```toml
[profile.release.build-override]
debug = false
split-debuginfo = "unpacked"
strip = false
```

This applies to **build scripts and procedural macros** (host artifacts), not
the shipped binary. They keep their symbols (`strip = false`) with unpacked
debuginfo. The preceding comment in `Cargo.toml` explains why stripping host
dylibs is unsafe on newer macOS:

> Proc macros are dylibs rustc loads during the build, and stripping them with
> packed debuginfo produces a LINKEDIT section that macOS 27's dyld refuses to
> open. Build dependencies keep their symbols; the shipped binary is
> unaffected.

### 2.3 Profiling profiles

[`Cargo.toml` lines 200–212](../Cargo.toml):

```toml
[profile.release-profiling]
inherits = "release"

debug = true
strip = false

[profile.release-fastprofiling]
inherits = "release"

codegen-units = 16
debug = true
lto = false
strip = false
```

- **`release-profiling`** keeps all of fat-LTO/`codegen-units = 1`
  optimization but emits full debug info and does not strip — for accurate
  profiler symbols on a true release-equivalent binary. Build with
  `cargo build --profile release-profiling -p oneclient_app`.
- **`release-fastprofiling`** trades runtime fidelity for iteration speed:
  it disables LTO (`lto = false`), restores 16 codegen units, keeps full
  debug info, and does not strip. Use it for local profiling sessions where
  rebuild time matters more than matching production codegen. Build with
  `cargo build --profile release-fastprofiling -p oneclient_app`.

Neither profiling profile is referenced by CI; they are developer tools.

### 2.4 Dev-package optimization overrides

Even in `dev` builds, the image-decoding stack is compiled at `opt-level = 3`
([`Cargo.toml` lines 168–184](../Cargo.toml)):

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

The reason is performance of screenshot thumbnails and gallery tiles, which
decode through these crates and are “too slow unoptimized.” Only those
dependencies are optimized; the workspace crates themselves stay in the fast
dev profile.

The PR test workflow additionally sets `CARGO_PROFILE_DEV_DEBUG=0`
([`.github/workflows/tests.yml`](../.github/workflows/tests.yml)) to skip
debuginfo generation for test builds.

### 2.5 How nightlies override the profile

The nightly workflow exports Cargo profile environment variables
([`oneclient_nightly.yml` lines 25–27](../.github/workflows/oneclient_nightly.yml)):

```yaml
env:
  CARGO_PROFILE_RELEASE_LTO: thin
  CARGO_PROFILE_RELEASE_CODEGEN_UNITS: '16'
```

These are Cargo's documented profile-override environment variables, so
output still lands in `target/release/` and every packaging path stays the
same. The workflow comment explains the trade-off: fat LTO + one codegen unit
force a single-threaded whole-graph re-optimization on every run that no
cache can skip; thin LTO + 16 units recover most runtime performance while
using all runner cores. Because the dependency fingerprints differ, nightly
and release use **different cache namespaces** (`nightly-cache` vs the default
`release-cache`).

---

## 3. Building the binaries

### 3.1 Prerequisites

Verified from the workflow setup steps and build scripts:

- **Rust ≥ 1.97** (workspace `rust-version`), stable toolchain with
  `cargo`, `clippy`, `rustfmt` and any required targets. The reusable
  [`setup-rust` action](../.github/actions/setup-rust/action.yml) installs
  `dtolnay/rust-toolchain` stable with the matrix target.
- **Python 3** and **JDK 17+** (`javac --release 8`; CI installs Temurin 21).
  [`packages/oneclient_core/build.rs`](../packages/oneclient_core/build.rs)
  runs `distribution/offline-skin/build.py` on **every** build of
  `oneclient_core` (which both the app and CLI depend on) to compile the
  offline-skin Java agent. It honors `PYTHON`, `JAVA_HOME`, `JAVAC`, and
  `ONEFORALL_ASM_JAR` and emits `offline-skin.jar` plus a bootstrap bridge
  into `OUT_DIR`. See [`distribution/offline-skin/README.md`](../distribution/offline-skin/README.md).
- **Linux system libraries** (from the release/nightly `Install system
  dependencies` step on `ubuntu-22.04`):

  ```text
  build-essential cmake pkg-config clang python3
  libfontconfig-dev libfreetype-dev
  libgl1-mesa-dev libx11-dev libxcursor-dev libxi-dev libxrandr-dev
  libxkbcommon-dev libxkbcommon-x11-dev libwayland-dev libdbus-1-dev
  libfuse2
  ```

  `libfuse2` is required to run AppImages; the rest cover Skia/Freya,
  Wayland/X11, DBus and font discovery.
- **Windows (ARM64 cross/native leg only):** LLVM (`clang-cl`) for Skia and a
  Visual Studio installation. The workflow creates a
  `…\2022\BuildTools` junction to the detected VS install and puts LLVM on
  `PATH`.
- **macOS:** full Xcode command-line tooling — `xcrun actool` for the icon
  catalog, `codesign`, `notarytool`, `vtool`, `ditto`.

[`.cargo/config.toml`](../.cargo/config.toml) raises the Windows MSVC stack
to 8 MiB for both x86_64 and aarch64:

```toml
[target.x86_64-pc-windows-msvc]
rustflags = ["-C", "link-arg=/STACK:8388608"]
[target.aarch64-pc-windows-msvc]
rustflags = ["-C", "link-arg=/STACK:8388608"]
```

### 3.2 The GUI binary (`oneclient_app`)

The documented developer command ([`README.md`](../README.md),
[`CONTRIBUTING.md`](../CONTRIBUTING.md)):

```sh
cargo run -p oneclient_app

# Optimized binary only:
cargo build -p oneclient_app --release
```

CI uses the equivalent explicit-bin form
([`oneclient_release.yml` lines 230–234](../.github/workflows/oneclient_release.yml)):

```sh
# Native runner (linux x64, windows x64):
cargo build --release --bin oneclient_app

# Cross target (macOS arches, Windows ARM64):
cargo build --release --bin oneclient_app --target aarch64-apple-darwin
cargo build --release --bin oneclient_app --target x86_64-apple-darwin
cargo build --release --bin oneclient_app --target aarch64-pc-windows-msvc
```

The Windows build script
([`packages/oneclient_app/build.rs`](../packages/oneclient_app/build.rs))
embeds `icons/icon.ico` and version metadata (`ProductName = OneClient`,
`OriginalFilename = oneclient_app.exe`, `FileVersion`/`ProductVersion` from
`CARGO_PKG_VERSION`) via `winresource`.

### 3.3 The CLI binary (`oneclient`)

[`packages/oneclient_cli/Cargo.toml`](../packages/oneclient_cli/Cargo.toml)
declares an explicit binary whose **file name is `oneclient`**, not
`oneclient_cli`:

```toml
[[bin]]
name = "oneclient"
path = "src/bin/oneclient/main.rs"
```

CI builds it with
([`oneclient_release.yml` line 759](../.github/workflows/oneclient_release.yml)):

```sh
cargo build --release -p oneclient_cli --bin oneclient \
  [--target <triple>]
```

The CLI exposes the launcher's headless surface (`setup`, `import`,
`clusters`/`cluster`, `package`, `config`, `account`, `java`, `versions`,
`changelog`, `self-update`, `info`, `focus`, `quit`, … — see
[`packages/oneclient_cli/src/cli.rs`](../packages/oneclient_cli/src/cli.rs)).
Its self-updater is described in [§13](#13-update-and-changelog-manifests).

### 3.4 Output locations

For a native build, Cargo writes to the workspace target directory:

```text
target/release/oneclient_app          # Linux/macOS GUI
target/release/oneclient_app.exe      # Windows GUI
target/release/oneclient              # Linux/macOS CLI
target/release/oneclient.exe          # Windows CLI
```

With `--target <triple>`, outputs move under:

```text
target/<triple>/release/...
```

cargo-packager writes bundles into that same release directory and keeps
intermediate AppDir/deb roots under
`target/release/.cargo-packager/` (the RPM step reads the generated desktop
file from
`target/release/.cargo-packager/deb/*/data/usr/share/applications/oneclient_app.desktop`).

**Windows ARM64 path-length workaround:** on `windows-11-arm` CI maps the
workspace to a short `T:` drive and sets `CARGO_TARGET_DIR=T:/target`
([`oneclient_release.yml` lines 226–229](../.github/workflows/oneclient_release.yml)).
Because `subst T:` points at `$GITHUB_WORKSPACE`, `T:/target` is the same
directory as the workspace `target/`, so all later steps that use
`target/aarch64-pc-windows-msvc/release` still find the artifacts.

### 3.5 Cross-compilation actually used

Only the following non-native targets are built (there is **no Linux
cross-compilation** — Linux x64 is built natively on `ubuntu-22.04`):

| Runner | Rust target | Notes |
|---|---|---|
| `macos-latest` | `aarch64-apple-darwin` | Native Apple Silicon leg. |
| `macos-latest` | `x86_64-apple-darwin` | Intel cross-target; `MACOSX_DEPLOYMENT_TARGET=10.14` is exported and the binary's `minos` is verified with `vtool`. |
| `windows-latest` | native x86_64-pc-windows-msvc | |
| `windows-11-arm` | `aarch64-pc-windows-msvc` | Native ARM runner; LLVM/VS setup and `T:` subst. |
| `ubuntu-22.04` | native x86_64-unknown-linux-gnu | |

The deployment-target verification
([`oneclient_release.yml` lines 236–247](../.github/workflows/oneclient_release.yml))
fails the Intel macOS leg if `vtool -show-build` reports a higher `minos`
than the advertised `10.14`.

---

## 4. cargo-packager configuration

All packaging metadata is in
[`packages/oneclient_app/Cargo.toml` lines 99–206](../packages/oneclient_app/Cargo.toml).
There is **no** packager table in the CLI crate; the CLI ships as a raw
signed binary, not an installer.

### 4.1 Base table `[package.metadata.packager]`

```toml
[package.metadata.packager]
product-name = "OneClient"
identifier = "org.polyfrost.OneClient"
category = "Game"
publisher = "Polyfrost Inc."
copyright = "© 2026 Polyfrost Inc."
homepage = "https://polyfrost.org/projects/oneclient"
long-description = "Next-generation open source Minecraft launcher"
formats = ["nsis", "app", "dmg", "deb", "appimage"]
binaries = [{ path = "oneclient_app", main = true }]
icons = [
  "icons/32x32.png",
  "icons/64x64.png",
  "icons/128x128.png",
  "icons/128x128@2x.png",
  "icons/icon.icns",
  "icons/icon.ico",
]
resources = [
  { src = "icons/generated/Assets.car", target = "Assets.car" },
  # >>> CRT_RESOURCES >>>
  # <<< CRT_RESOURCES <<<
]
```

Key facts:

- **Version is not set explicitly.** cargo-packager inherits the package
  version, which is `version = { workspace = true }` → the single workspace
  version `2.16.1` in the root `Cargo.toml`.
- **`product-name = "OneClient"`** drives bundle file names
  (`OneClient_<version>_<arch>.dmg`, `OneClient_<version>_x64-setup.exe`,
  …). The internal binary remains `oneclient_app`.
- **`identifier = "org.polyfrost.OneClient"`** is the macOS bundle identifier
  and the reverse-DNS desktop/Flatpak/AppStream ID. It matches
  `distribution/flatpak/org.polyfrost.OneClient.{yml,desktop,metainfo.xml}`
  and the Linux desktop template.
- **Only the GUI binary is bundled** (`main = true`). The CLI is uploaded as
  a separate release asset.
- **Icons** are package-relative (the `icons/` directory next to
  `Cargo.toml`). All six listed files exist. `icons/512x512.png` also exists
  but is consumed by the RPM asset table and AUR packaging rather than the
  packager icon list.
- **Resources:**
  - `icons/generated/Assets.car` is the compiled macOS asset catalog. It is
    **not checked in**; CI generates it with `xcrun actool` from
    `icons/OneClient.icon` before packaging on macOS (see [§5.4](#54-macos)).
  - The `CRT_RESOURCES` marker block is empty in git. On Windows CI,
    `distribution/windows/bundle-crt.py` rewrites this block to embed the
    app-local Visual C++ runtime DLLs (see [§5.2](#52-windows)).

### 4.2 macOS section

```toml
[package.metadata.packager.macos]
minimum-system-version = "10.14"
entitlements = "distribution/App.entitlements"
info-plist-path = "distribution/Info.plist"
```

- [`distribution/Info.plist`](../packages/oneclient_app/distribution/Info.plist)
  sets `CFBundleIconName = OneClient` and camera/microphone usage strings for
  voice features.
- [`distribution/App.entitlements`](../packages/oneclient_app/distribution/App.entitlements)
  enables `disable-library-validation` (to load Minecraft libraries),
  `allow-dyld-environment-variables`, and audio-input/camera entitlements.
- The `signing-identity` key is **not committed**. The release workflow
  injects it into this table at build time after importing the Developer ID
  certificate (see [§12.2](#122-macos-app-and-cli)).

### 4.3 DMG section

```toml
[package.metadata.packager.dmg]
background = "distribution/dmg-background.tiff"
window-size = { width = 600, height = 400 }
app-position = { x = 160, y = 190 }
application-folder-position = { x = 440, y = 190 }
```

The background TIFF (plus `dmg-background.png` and `@2x` variants) lives in
[`packages/oneclient_app/distribution/`](../packages/oneclient_app/distribution).

### 4.4 Windows / NSIS sections

```toml
[package.metadata.packager.windows]
digest-algorithm = "sha256"
timestamp-url = "https://timestamp.digicert.com"
```

```toml
[package.metadata.packager.nsis]
preinstall-section = """ ... """
```

The custom NSIS pre-install section contains three logical blocks:

1. **`-OneClientWaitForExit`** — in passive/silent installs (the updater
   launches the installer unattended), polls for
   `${MAINBINARYNAME}.exe` to exit for up to ~10 seconds (40 × 250 ms)
   before continuing, because cargo-packager's own running-app check only
   waits a fixed 500 ms.
2. **`-OneClientTauriMigration`** — removes the stale Tauri root Start Menu
   shortcut (`$SMPROGRAMS\${PRODUCTNAME}.lnk`) and the old
   `$INSTDIR\OneClient.exe` (with `/REBOOTOK` for a locked file), since the
   binary was renamed to `oneclient_app.exe`.
3. **`-VCRedist`** between `VC_REDIST_SECTION` markers — checks the
   `HKLM\SOFTWARE\Microsoft\VisualStudio\14.0\VC\Runtimes\X64` registry value
   for runtime `14.40+` and, for interactive installs, shows a message
   pointing at `https://aka.ms/vs/17/release/vc_redist.x64.exe`.

`distribution/windows/bundle-crt.py` **empties the third block** (between the
`VC_REDIST_SECTION` markers) when it injects app-local CRT DLLs into the
resources block, so CI installers carry the runtime beside the exe instead of
relying on the system redistributable.

### 4.5 Linux deb / AppImage sections

```toml
[package.metadata.packager.deb]
depends = ["libdecor-0-plugin-1-cairo"]
desktop-template = "distribution/linux/org.polyfrost.oneclient.template"

[package.metadata.packager.appimage]
excluded-libraries = ["libwayland-*"]
```

- The deb declares one extra dependency, `libdecor-0-plugin-1-cairo`
  (the base dependency set is derived automatically).
- The desktop template
  [`org.polyfrost.oneclient.template`](../packages/oneclient_app/distribution/linux/org.polyfrost.oneclient.template)
  uses `{{exec}}` / `{{icon}}` placeholders and sets
  `StartupWMClass={{exec}}`; the AUR source package renders the same template
  to `oneclient_app.desktop` (the desktop file name must match the app ID for
  KDE taskbar icons).
- The AppImage excludes bundled `libwayland-*` libraries so the host
  Wayland stack is used.

### 4.6 RPM table (cargo-generate-rpm, not cargo-packager)

```toml
[package.metadata.generate-rpm]
auto-req = "builtin"
assets = [
  { source = "target/release/oneclient_app", dest = "/usr/bin/oneclient_app", mode = "755" },
  { source = "target/release/oneclient_app.desktop", dest = "/usr/share/applications/oneclient_app.desktop", mode = "644" },
  { source = "icons/32x32.png", ... },
  { source = "icons/64x64.png", ... },
  { source = "icons/128x128.png", ... },
  { source = "icons/512x512.png", ... },
]
```

RPM is therefore a **separate toolchain**: `cargo generate-rpm -p
packages/oneclient_app` (CI pins `cargo-generate-rpm` `0.21.0`). The
`oneclient_app.desktop` source is not built by Cargo; CI copies it out of the
deb payload first (see [§5.3](#53-linux-deb--appimage--rpm)).

### 4.7 Configured bundle formats per OS

The committed default `formats` list is:

```toml
formats = ["nsis", "app", "dmg", "deb", "appimage"]
```

There is **no MSI/WiX and no Pacman format** configured anywhere in the
repository. The formats actually produced per CI matrix leg are narrower
than the default list:

| OS leg | cargo-packager formats | Extra format |
|---|---|---|
| Windows x64 | `nsis` | — |
| Windows ARM64 | `nsis` | — |
| macOS arm64 | `app,dmg` | — |
| macOS x64 | `app,dmg` | — |
| Linux x64 | `deb,appimage` | `rpm` via cargo-generate-rpm |

---

## 5. Packaging locally (per OS)

### 5.1 Common commands

Install the packager (README/CONTRIBUTING):

```sh
cargo install cargo-packager --locked
```

CI pins **cargo-packager `0.11.8`** and installs it from prebuilt binaries
via the [`install-cargo-tool` action](../.github/actions/install-cargo-tool/action.yml)
with a source-build fallback. To reproduce CI exactly, install that version:

```sh
cargo install cargo-packager --version 0.11.8 --locked
```

Build first, then bundle. The documented form includes `-p oneclient_app`
([`README.md` lines 86–93](../README.md),
[`CONTRIBUTING.md` lines 63–65](../CONTRIBUTING.md)):

```sh
cargo build --release -p oneclient_app
cargo packager --release -p oneclient_app --formats <targets>
#   Windows: nsis      macOS: app,dmg      Linux: deb,appimage
```

Concrete examples:

```sh
# Windows (NSIS installer)
cargo packager --release -p oneclient_app --formats nsis

# macOS (app bundle + DMG)
cargo packager --release -p oneclient_app --formats app,dmg

# Linux (deb + AppImage)
cargo packager --release -p oneclient_app --formats deb,appimage
```

> **CI invocation note:** the workflows run `cargo packager --release
> --formats …` **without** `-p` from the repository root (for example
> [`oneclient_release.yml` line 285](../.github/workflows/oneclient_release.yml)
> and [line 468](../.github/workflows/oneclient_release.yml)). The README and
> CONTRIBUTING forms with `-p oneclient_app` are the documented local
> commands. See [§17](#17-caveats-and-steps-that-cannot-be-traced-from-the-tree).

### 5.2 Windows

A plain local NSIS bundle:

```powershell
cargo build --release -p oneclient_app
cargo packager --release -p oneclient_app --formats nsis
```

Output: `target/release/OneClient_<version>_x64-setup.exe` (the SignPath
config comment cites the historical pattern
`OneClient_1.1.6_x64-setup.exe`).

To reproduce the CI **app-local CRT** layout, run the staging script before
packaging (Windows only; requires Visual Studio + `vswhere.exe`):

```powershell
python distribution/windows/bundle-crt.py --arch x64     # or arm64
```

[`distribution/windows/bundle-crt.py`](../distribution/windows/bundle-crt.py):

1. Locates the newest `Microsoft.VC*.CRT` redist directory via `vswhere`.
2. Copies every CRT DLL to `target/crt/`.
3. Rewrites the `CRT_RESOURCES` block in
   `packages/oneclient_app/Cargo.toml` so the DLLs are packaged next to
   `oneclient_app.exe`.
4. Empties the `VC_REDIST_SECTION` NSIS block (app-local deployment replaces
   the system-redist check).

CI then verifies every staged DLL has a **Valid** Authenticode signature whose
subject matches `O=Microsoft Corporation` before packaging, and silently
installs the NSIS bundle to `C:\oneclient-smoke` (`/S /D=…`) to assert
`oneclient_app.exe` and all CRT DLLs land at the install root.

### 5.3 Linux (deb + AppImage + RPM)

Install the system libraries from [§3.1](#31-prerequisites), then:

```sh
cargo build --release -p oneclient_app
cargo packager --release -p oneclient_app --formats deb,appimage
```

The AppImage step in CI pre-seeds a known-good executable `AppRun` into
`~/.cache/.cargo-packager/AppImage/AppRun-x86_64` with mode `0755`
([`oneclient_release.yml` lines 268–276](../.github/workflows/oneclient_release.yml))
because cargo-packager writes it `0764` and current `appimagetool` rejects
that. If local AppImage packaging fails on AppRun permissions, do the same.

To build the RPM exactly like CI:

```sh
cargo install cargo-generate-rpm --version 0.21.0 --locked

# cargo-packager must have produced the deb first; its payload contains the
# desktop file the RPM asset table references:
cp target/release/.cargo-packager/deb/*/data/usr/share/applications/oneclient_app.desktop \
   target/release/oneclient_app.desktop

cargo generate-rpm -p packages/oneclient_app
# output: target/generate-rpm/oneclient_app-<version>-1.x86_64.rpm
```

### 5.4 macOS

The DMG resource references a compiled asset catalog that is not in git.
Generate it first (the exact CI command,
[`oneclient_release.yml` lines 640–654](../.github/workflows/oneclient_release.yml)):

```sh
out="packages/oneclient_app/icons/generated"
mkdir -p "$out"
xcrun actool packages/oneclient_app/icons/OneClient.icon \
  --compile "$out" \
  --app-icon OneClient \
  --output-partial-info-plist "$out/partial.plist" \
  --platform macosx \
  --minimum-deployment-target 26.0 \
  --errors --warnings --notices
rm -f "$out/OneClient.icns"
```

Then:

```sh
cargo build --release -p oneclient_app --target aarch64-apple-darwin   # or x86_64
cargo packager --release -p oneclient_app --formats app,dmg \
  --target aarch64-apple-darwin
```

The `actool --minimum-deployment-target 26.0` flag concerns the **icon
catalog compiler**; the application's own deployment target remains `10.14`
via the packager table / `MACOSX_DEPLOYMENT_TARGET`.

Without Apple secrets the result is an unsigned `.app`/`.dmg` (the nightly
configuration). Signed + notarized packaging is described in
[§12.2](#122-macos-app-and-cli).

---

## 6. Nix flake and `nix/`

### 6.1 `flake.nix`

[`flake.nix`](../flake.nix) is a small flake pinned to
`github:NixOS/nixpkgs/nixos-unstable`, evaluating only
`x86_64-linux` with `allowUnfree = true`. It calls
[`nix/package.nix`](../nix/package.nix) and exposes:

| Output | Attribute | What it is |
|---|---|---|
| `packages.x86_64-linux.oneclient` | the package | The wrapped AppImage derivation |
| `packages.x86_64-linux.default` | `oneclient` | Same package as the default |
| `apps.x86_64-linux.default` | app | `program = "${oneclient}/bin/oneclient"` |
| `overlays.default` | overlay | Adds `oneclient` via `final.callPackage ./nix/package.nix { }` |

There is **no `devShells` output** and no formatter/nixos-module output.

Verified commands (the updater workflow itself uses the build/eval forms):

```sh
# Build the package (also the default package):
nix build .#oneclient
nix build

# Run the default app:
nix run .

# Inspect the packaged version:
nix eval --raw .#oneclient.version
```

`nix build` produces a `result` symlink to a store path containing
`bin/oneclient` (the wrapped AppImage executable).

### 6.2 `nix/package.nix`

[`nix/package.nix`](../nix/package.nix) is a **binary repackaging**, not a
source build:

- `pname = "oneclient"`, `version = "2.16.1"`.
- `src = fetchurl` of
  `https://github.com/Polyfrost/OneLauncher/releases/download/oneclient-${version}/OneClient_${version}_linux_x86_64.AppImage`
  with a pinned SRI `hash`.
- Uses `appimageTools.extract` + `appimageTools.wrapType2`.
- `extraPkgs` supplies runtime libraries: `libgpg-error`, `libgcrypt`,
  `vulkan-loader`, `libxkbcommon`, `wayland`, `jdk8`, `jdk17`, `jdk21`,
  `libGL`, `openal`, `libpulseaudio`, `libxcursor`, `libxrandr`,
  `libxxf86vm`.
- Installs a generated desktop entry (`makeDesktopItem`,
  `Exec=oneclient %U`, `MimeType=x-scheme-handler/oneclient`, category
  `Game`), extracts a PNG icon into `share/pixmaps`, and wraps the program
  with `wrapProgram … --unset GIO_EXTRA_MODULES`.
- `meta.sourceProvenance = [ lib.sourceTypes.binaryNativeCode ]`,
  `platforms = [ "x86_64-linux" ]`, `mainProgram = "oneclient"`.

### 6.3 Automatic Nix updates

[`.github/workflows/nix-updater.yml`](../.github/workflows/nix-updater.yml)
runs every 6 hours (`0 */6 * * *`) and on manual dispatch. It:

1. Queries the newest non-draft, non-prerelease release whose tag starts with
   `oneclient-` from `itsNasif/OneLauncher-Offline`.
2. Compares it to the `version` string in `nix/package.nix`.
3. Downloads that release's
   `OneClient_<version>_linux_x86_64.AppImage`, computes its SRI hash
   (`sha256-<base64>`), and `sed`-updates `version` and `hash` in
   `nix/package.nix`.
4. Runs `nix build .#oneclient --print-build-logs` to validate.
5. Commits `oneclient: update to <version>` and pushes.

See [§17](#17-caveats-and-steps-that-cannot-be-traced-from-the-tree) for the
URL-owner mismatch between the committed `fetchurl` (`Polyfrost/OneLauncher`)
and the updater's API/download host (`itsNasif/OneLauncher-Offline`).

---

## 7. The `distribution/` directory

The root [`distribution/`](../distribution) holds downstream packaging and
release-tooling assets. Note there is a **second**, app-local distribution
directory at
[`packages/oneclient_app/distribution/`](../packages/oneclient_app/distribution)
referenced directly by the packager table.

### 7.1 Root `distribution/`

```text
distribution/
├── downloads.json
├── windows/
│   └── bundle-crt.py
├── offline-skin/
│   ├── README.md
│   ├── LICENSE-ASM.txt
│   ├── build.py
│   ├── agent_build.py
│   └── src/oneforall/localskin/
│       ├── LocalSkinAgent.java
│       ├── LocalSkin.java
│       ├── LocalTextures.java
│       └── SkinServer.java
├── aur/
│   ├── oneclient/PKGBUILD
│   └── oneclient-bin/PKGBUILD
├── copr/
│   └── oneclient-bin.spec
└── flatpak/
    ├── org.polyfrost.OneClient.yml
    ├── org.polyfrost.OneClient.desktop
    └── org.polyfrost.OneClient.metainfo.xml
```

| Path | Purpose |
|---|---|
| [`downloads.json`](../distribution/downloads.json) | Template for the download center / release manifest. Defines platforms (`windows-x64`, `windows-arm64`, `macos-arm64`, `macos-x64`, `linux-x64`), install methods and editions (GUI + CLI), with `{repo}`, `{tag}`, `{version}` placeholders and exact asset names/URLs plus install instructions. The release `manifest` job renders it and uploads the result to the release. |
| [`windows/bundle-crt.py`](../distribution/windows/bundle-crt.py) | Stages Microsoft VC++ CRT DLLs and patches the packager resources/NSIS sections; see [§5.2](#52-windows). |
| [`offline-skin/`](../distribution/offline-skin) | Auditable Java agent that provides local skins/capes for **offline accounts** (loopback-only texture server, ASM relocation, Java 8+ agent). `build.py` + `agent_build.py` compile the agent and a bootstrap bridge JAR; invoked automatically by `oneclient_core/build.rs`. `LICENSE-ASM.txt` covers the relocated ASM dependency. |
| [`aur/oneclient/PKGBUILD`](../distribution/aur/oneclient/PKGBUILD) | Source AUR package `oneclient`: downloads the tag tarball, `cargo fetch --locked`, builds `cargo build --release --frozen --bin oneclient_app`, installs the binary + `oneclient` symlink + rendered desktop file + hicolor icons. `options=('!lto' '!debug')`. |
| [`aur/oneclient-bin/PKGBUILD`](../distribution/aur/oneclient-bin/PKGBUILD) | Binary AUR package `oneclient-bin`: downloads the release `.deb`, extracts it with `bsdtar`, and symlinks `/usr/bin/oneclient` → `oneclient_app`. `provides/conflicts` the source package; `options=('!strip')`. |
| [`copr/oneclient-bin.spec`](../distribution/copr/oneclient-bin.spec) | Fedora COPR spec for `oneclient-bin`. Repackages the upstream release RPM with `bsdtar`, disables debug/strip, requires `libxdo` and `dbus-libs`, and creates the `oneclient` symlink. Submitted to COPR project `polyfrost/OneClient`. |
| [`flatpak/org.polyfrost.OneClient.yml`](../distribution/flatpak/org.polyfrost.OneClient.yml) | Flatpak manifest (GNOME Platform/Sdk `51`, command `oneclient_app`, X11/Wayland/PulseAudio/DRI, Discord IPC filesystem access). Builds a tiny `xrandr` module and extracts the prebuilt `.deb` into `/app`. The committed URL/SHA point at an older `2.8.0` deb; CI rewrites them per release. |
| [`flatpak/org.polyfrost.OneClient.desktop`](../distribution/flatpak/org.polyfrost.OneClient.desktop) | Reference desktop entry (`Exec=oneclient_app`, `Icon=org.polyfrost.OneClient`, `MimeType=x-scheme-handler/oneclient`, `StartupWMClass=org.polyfrost.OneClient`). The Flatpak build itself regenerates a desktop file from the deb's entry. |
| [`flatpak/org.polyfrost.OneClient.metainfo.xml`](../distribution/flatpak/org.polyfrost.OneClient.metainfo.xml) | AppStream metadata (ID, summary, GPL-3.0 license, provides binary `oneclient_app`, OARS rating). |

### 7.2 App-local `packages/oneclient_app/distribution/`

```text
packages/oneclient_app/distribution/
├── App.entitlements
├── Info.plist
├── dmg-background.png
├── dmg-background@2x.png
├── dmg-background.tiff
└── linux/
    └── org.polyfrost.oneclient.template
```

These are the files the packager table points at (entitlements, plist, DMG
background, deb desktop template). Application icons live one level up in
[`packages/oneclient_app/icons/`](../packages/oneclient_app/icons), including
the `OneClient.icon/` asset catalog source compiled by `actool`,
`icon.icns`, `icon.ico`, PNGs at 32/64/128/512 and `@2x`, plus `tray.png`
and `StoreLogo.png`.

---

## 8. CI/CD inventory

All workflows are in [`.github/workflows/`](../.github/workflows). Third-party
actions are pinned by full commit SHA in the release/nightly workflows.

| Workflow file (`name:`) | Triggers | Key jobs | Outputs / artifacts |
|---|---|---|---|
| [`oneclient_release.yml`](../.github/workflows/oneclient_release.yml) (`OneClient Release Build`) | `workflow_dispatch` only | `prepare` → `package` (5-target matrix) → `windows-sign` (2), `macos-sign` (2), `cli` (5); then `manifest` | Draft GitHub Release `oneclient-X.Y.Z`; signed installers + raw binaries + CLI binaries uploaded to it; `latest.json`, rendered `downloads.json`, manifest fragments; Sentry symbols |
| [`oneclient_nightly.yml`](../.github/workflows/oneclient_nightly.yml) (`OneClient Nightly (Unsigned)`) | Push to `main` or `second`; `workflow_dispatch` | `build` (5-target matrix), `cli` (5-target matrix), `prune-caches` | 14-day Actions artifacts: raw binaries, dmg/deb/rpm/AppImage, CLI binaries (no installers for Windows, no signatures/manifests) |
| [`tests.yml`](../.github/workflows/tests.yml) (`Tests`) | `pull_request` | `bundles` | Test results only: `oneclient_content` + `oneclient_db`, `oneclient_core --test bundle_updates`, `oneclient_discord` |
| [`changeset_check.yml`](../.github/workflows/changeset_check.yml) (`Changeset Check`) | PR opened/synchronized/reopened/labeled/unlabeled | `changeset` | Pass/fail gate requiring a new `.changeset/*.md` unless the PR has the `no changeset` label |
| [`changelog_publish.yml`](../.github/workflows/changelog_publish.yml) (`Publish Changelog`) | Release `published`/`edited`; `workflow_dispatch` | `publish` | Merged `changelog.json` uploaded to the triggering/latest release |
| [`publish_nightly_to_release.yml`](../.github/workflows/publish_nightly_to_release.yml) (`Publish Artifacts to Release`) | `workflow_dispatch` with `run_id`, optional `fallback_run_id`, `tag` inputs | `publish` | Renamed `OneLauncher-<version>-*` assets + `SHA256SUMS.txt` + `changelog.json` uploaded to an existing release tag |
| [`aur_publish.yml`](../.github/workflows/aur_publish.yml) (`Publish AUR Packages`) | Release `published`; `workflow_dispatch` with `tag` | `resolve`, `publish-source`, `publish-bin` | Updated `oneclient` and `oneclient-bin` AUR packages |
| [`copr_publish.yml`](../.github/workflows/copr_publish.yml) (`Publish COPR Package`) | Release `published`; `workflow_dispatch` with `tag` | `resolve`, `publish-bin` (Fedora container) | SRPM submitted to COPR `polyfrost/OneClient` |
| [`flatpak_publish.yml`](../.github/workflows/flatpak_publish.yml) (`Publish Flatpak Bundle`) | Release `published`; `workflow_dispatch` with `tag` | `resolve`, `bundle` (GNOME 51 Flatpak container), `upload` | `OneClient_<version>_linux_x86_64.flatpak` attached to the release |
| [`nix-updater.yml`](../.github/workflows/nix-updater.yml) (`Nix Updater`) | Cron `0 */6 * * *`; `workflow_dispatch` | `update` | Auto-commit updating `nix/package.nix` version + AppImage hash |
| [`crowdin.yml`](../.github/workflows/crowdin.yml) (`Crowdin`) | Push to `main` touching `lang/en_us.json`/Crowdin config; daily `05:00` cron; dispatch with `all`/`sync`/`publish` | `sync`, `publish` | Source strings uploaded to Crowdin; compiled translations + manifest published to the R2 bucket path `oneclient/v1` |

### 8.1 Reusable actions

[`.github/actions/setup-rust/action.yml`](../.github/actions/setup-rust/action.yml)
(composite):

- Installs stable Rust via `dtolnay/rust-toolchain` (pinned SHA) with the
  requested comma-separated targets and components `cargo, clippy, rustc,
  rustfmt`.
- Restores/saves the Cargo cache via `Swatinem/rust-cache` `v2.9.3` with:
  - `prefix-key: v1-rust` (bump to invalidate all caches),
  - `shared-key: <cache-namespace>[-<target>]`, default namespace
    `release-cache`,
  - `save-if` bound to the `save-cache` input,
  - `cache-on-failure: false` (a cancelled run must not pin a partial cache).
- Inputs: `target`, `save-cache` (default false), `restore-cache` (default
  true), `cache-namespace` (default `release-cache`). The description
  explicitly warns that workflows compiling with different profile settings
  must use different namespaces because Cargo fingerprints by profile.

[`.github/actions/install-cargo-tool/action.yml`](../.github/actions/install-cargo-tool/action.yml)
(composite):

- Inputs `tool` and exact `version`.
- Skips installation when `cargo install --list` already reports
  `<tool> v<version>:` (the Rust cache restores `$CARGO_HOME/bin`).
- Otherwise runs `cargo-bins/cargo-binstall` `v1.21.1` to fetch a prebuilt
  binary, falling back to
  `cargo install <tool> --version <version> --locked --force` so a missing
  prebuilt artifact cannot break a release.

---

## 9. The release pipeline in detail

[`oneclient_release.yml`](../.github/workflows/oneclient_release.yml) is the
only path that creates a version, tag, and release. It is manually
dispatched (`workflow_dispatch`, no inputs), uses a non-cancelling
concurrency group `oneclient-release`, and has four stages.

### 9.1 Stage `prepare` — version, tag, draft release

Runs on `ubuntu-latest` with `contents: write`, full history
(`fetch-depth: 0`, required so Knope can find the commit/PR author that added
each changeset), and the Rust action with `restore-cache: false`.

1. Installs **Knope `0.23.0`** via the cargo-tool action.
2. If any `.changeset/*.md` exists, runs `knope prepare-release`, then
   `cargo update --workspace --offline || cargo update --workspace` to refresh
   `Cargo.lock`.
3. Reads the version directly from `[workspace.package]` in `Cargo.toml`
   with `sed` and computes `TAG=oneclient-$VERSION`.
4. **Guards:**
   - Fails if the remote tag `refs/tags/oneclient-<version>` already exists.
   - If a GitHub release for the tag exists and is **published**, fails
     (refuses to overwrite); an existing **draft** is reused.
5. Commits only after the guards pass:
   `git add -A Cargo.toml Cargo.lock .changeset CHANGELOG.md` and
   `git commit -m "chore: release $VERSION"`, pushed to
   `HEAD:${GITHUB_REF_NAME}` (the branch the workflow was dispatched from).
6. Creates or edits the **draft** release:
   - Extracts the current version's section from `CHANGELOG.md` with `awk`
     (everything after a heading beginning `## <version> ` until the next
     `## ` heading) into `notes.md`; fails if the section is empty.
   - `gh release create "$TAG" --draft --target "$SHA" --title "OneClient
     $VERSION" --notes-file notes.md`. Creating the release also creates the
     `oneclient-<version>` tag at the resolved commit.
7. Exports `version`, `tag`, and `sha` (the post-bump commit) for the matrix.
   Every later checkout uses `ref: ${{ needs.prepare.outputs.sha }}` so the
   build is pinned to the version commit even though `github.sha` still
   points at the pre-bump dispatch commit.

### 9.2 Stage `package` — build binaries and Linux packages

Matrix (same five legs as [§3.5](#35-cross-compilation-actually-used)).
Every leg installs Java 21 and Python, then the Rust action with
`save-cache: true` / `restore-cache: true` in the default `release-cache`
namespace.

- **All legs:** `cargo build --release --bin oneclient_app [--target …]`.
- **Windows legs:** upload the unsigned `oneclient_app.exe` as
  `oneclient-windows-<arch>-binary-unsigned` (the actual NSIS packaging is
  deferred to `windows-sign`).
- **macOS legs:** upload the raw binary as
  `oneclient-macos-<arch>-binary` (packaging deferred to `macos-sign`).
- **Linux leg only:**
  1. Pre-seed the AppRun cache file.
  2. `cargo packager --release --formats deb,appimage --verbose` with the
     packager signing key env vars present (so updater `.sig` sidecars are
     produced).
  3. Install `cargo-generate-rpm 0.21.0`, copy the deb-generated desktop
     file, run `cargo generate-rpm -p packages/oneclient_app`, and copy the
     RPM into the output directory.
  4. Upload debug symbols to Sentry (see [§9.6](#96-debug-symbols-sentry)).
  5. Run [`.github/scripts/upload-release-assets.sh`](../.github/scripts/upload-release-assets.sh)
     and upload a `manifest-linux-x86_64` fragment artifact.

### 9.3 Stage `windows-sign` — sign binary, bundle CRT, build + sign installer

Two matrix legs (x64, arm64), `contents: write` + `actions: read` (SignPath
downloads the build artifact).

1. Finds the `oneclient-windows-<arch>-binary-unsigned` artifact ID through
   the Actions API.
2. Submits the **app binary** to SignPath:
   - project slug `onelauncher`, policy `release-signing`, artifact
     configuration slug **`onelauncher-binary`**, waits up to 3600 s,
     downloads to `signed-bin/`.
3. Copies `signed-bin/oneclient_app.exe` over the build output and verifies
   the Authenticode signature is not `NotSigned`.
4. Runs `python distribution/windows/bundle-crt.py --arch x64|arm64`, then
   verifies every `target/crt/*.dll` is Valid and Microsoft-signed.
5. Installs cargo-packager and runs
   `cargo packager --release --formats nsis [--target …] --verbose` with the
   updater key env vars.
6. Locates `*-setup.exe`, silently installs it to `C:\oneclient-smoke`, and
   asserts the exe and CRT DLLs are at the install root.
7. Uploads the unsigned installer as
   `oneclient-windows-<arch>-installer-unsigned`, waits for the artifact to
   become visible in the run's artifact list (SignPath looks it up there),
   then submits it with artifact configuration slug
   **`onelauncher-installer`** → `signed/`.
8. Replaces the installer with the signed one and **recomputes the updater
   signature over the signed installer**:

   ```bash
   cargo packager signer sign \
     --private-key "$CARGO_PACKAGER_SIGN_PRIVATE_KEY" \
     --password "$CARGO_PACKAGER_SIGN_PRIVATE_KEY_PASSWORD" \
     "<signed-setup.exe>"
   ```

9. Runs `upload-release-assets.sh` and uploads the
   `manifest-windows-<arch>` fragment.

### 9.4 Stage `macos-sign` — sign/notarize app and DMG

Two matrix legs. It downloads the raw binary artifact, restores the
executable bit, installs cargo-packager, then:

1. Decodes `APPLE_CERTIFICATE` into a temporary keychain, imports the
   Developer ID Application certificate, and extracts its identity.
2. **Injects `signing-identity = "<identity>"` into
   `[package.metadata.packager.macos]` with a Python edit.** The workflow
   comment is explicit: cargo-packager only signs when `signing-identity` is
   present in its config and does not read `APPLE_SIGNING_IDENTITY`.
3. Compiles `Assets.car` with `actool`.
4. Runs

   ```bash
   cargo packager --release --formats app,dmg --target <triple> --verbose
   ```

   with `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID` and the packager
   signing key env vars. cargo-packager performs the codesign and
   notarization of the `.app`/`.dmg` using those credentials (the workflow
   does not call `notarytool` directly for the app bundle; it does so for the
   standalone CLI — see [§12.2](#122-macos-app-and-cli)).
5. Runs `upload-release-assets.sh` and uploads
   `manifest-darwin-<arch>`.

### 9.5 Stage `cli` — standalone CLI binaries

Five matrix legs, `needs: prepare` only (it runs in parallel with packaging).

1. Builds `oneclient` with
   `cargo build --release -p oneclient_cli --bin oneclient [--target …]`.
2. Copies it to `dist/oneclient-cli-<os>-<arch>[.exe]` (the exact release
   asset naming, e.g. `oneclient-cli-windows-x86_64.exe`,
   `oneclient-cli-darwin-aarch64`, `oneclient-cli-linux-x86_64`).
3. **Windows:** uploads the unsigned CLI, submits it to SignPath with
   artifact configuration slug **`onelauncher-cli`**, verifies the signature,
   and swaps the signed `oneclient.exe` into `dist/`.
4. **macOS:** manually signs and notarizes the CLI:

   ```bash
   codesign --force --options runtime --timestamp --sign "$CERT_ID" \
     "dist/$CLI_NAME"
   codesign --verify --strict --verbose=2 "dist/$CLI_NAME"
   ditto -c -k "dist/$CLI_NAME" notarize.zip
   xcrun notarytool submit notarize.zip \
     --apple-id "$APPLE_ID" --password "$APPLE_PASSWORD" \
     --team-id "$APPLE_TEAM_ID" --wait
   ```

   The job fails unless notarization returns `Accepted`.
5. Uploads the CLI directly to the draft release with
   `gh release upload "$TAG" "dist/$CLI_NAME" --clobber`.

### 9.6 Debug symbols (Sentry)

Both release and nightly run the “Upload debug symbols to Sentry” step using
[`.github/scripts/install-sentry-cli.sh`](../.github/scripts/install-sentry-cli.sh),
which downloads **sentry-cli `3.8.2`** for the runner platform and verifies
a pinned SHA-256 digest. It collects `oneclient_app[.exe]`, `*.pdb`, `*.dwp`,
and `*.dSYM` from the output directory and runs:

```bash
sentry-cli debug-files upload --include-sources "$SYMS"
```

The step skips silently unless all of `SENTRY_AUTH_TOKEN` (secret) and
`SENTRY_ORG` / `SENTRY_PROJECT` (variables) are configured.

### 9.7 The `manifest` stage: `downloads.json` and `latest.json`

After `package`, `windows-sign`, `macos-sign`, and `cli` succeed, the
`manifest` job:

1. Lists all assets on the draft release.
2. Reads
   [`distribution/downloads.json`](../distribution/downloads.json), replaces
   `{version}`, `{tag}`, `{repo}`, prepends a generated `version` and
   `pub_date`, writes the rendered root `downloads.json`, warns (does not
   fail) about referenced assets not yet present — the Flatpak is attached
   later — and uploads it to the release.
3. Downloads all `manifest-*` fragment artifacts and merges them into
   `latest.json`:

   ```json
   {
     "version": "2.16.1",
     "pub_date": "<UTC ISO-8601>",
     "platforms": {
       "windows-x86_64":  { "signature": "…", "url": "…", "format": "nsis" },
       "windows-aarch64": { "…": "…" },
       "linux-x86_64":    { "…": "…", "format": "appimage" },
       "darwin-aarch64":  { "…": "…", "format": "app" },
       "darwin-x86_64":   { "…": "…", "format": "app" },
       "macos-aarch64":   { "…": "…" },
       "macos-x86_64":    { "…": "…" }
     }
   }
   ```

   The macOS entries are duplicated under both `darwin-<arch>` and
   `macos-<arch>` keys by the upload script.
4. Uploads `latest.json` to the release.

### 9.8 Asset naming and the upload script

[`.github/scripts/upload-release-assets.sh`](../.github/scripts/upload-release-assets.sh)
is the single place that decides release asset names. It locates the
**updater artifact** (the bundle with a sibling `.sig`):

| OS | Updater file | Format key | Renamed updater base |
|---|---|---|---|
| Windows | `*-setup.exe` | `nsis` | `OneClient_<ver>_windows_<arch>.exe` (+ `.sig`) |
| macOS | `*.app.tar.gz` | `app` | `OneClient_<ver>_darwin_<arch>.app.tar.gz` (+ `.sig`) |
| Linux | `*.AppImage` | `appimage` | `OneClient_<ver>_linux_x86_64.AppImage` (+ `.sig`) |

It also normalizes the package names:

- `oneclient_app_<ver>_amd64.deb` →
  `OneClient_<ver>_linux_x86_64.deb`
- `oneclient_app-<ver>-1.x86_64.rpm` →
  `OneClient_<ver>_linux_x86_64.rpm`

It uploads the human-facing installers (DMG, renamed deb/rpm, AppImage,
signed setup exe), the renamed updater bundle and its `.sig`, then writes a
`fragments/<os>-<arch>.json` manifest fragment containing the signature,
download URL, format, and target keys. The stable renamed URLs are what
`distribution/downloads.json`, the AUR packages, and the Flatpak/COPR
workflows reference.

---

## 10. Nightly builds and the nightly-to-release bridge

### 10.1 `OneClient Nightly (Unsigned)`

[`oneclient_nightly.yml`](../.github/workflows/oneclient_nightly.yml) runs on
every push to `main` or `second` and on manual dispatch, with per-ref
cancellation. It uses the thin-LTO profile overrides from
[§2.5](#25-how-nightlies-override-the-profile) and the
`nightly-cache` namespace.

The `build` matrix performs the same compile/package steps as release
(Linux deb/AppImage/RPM, Windows NSIS smoke test, macOS `actool` + unsigned
packaging, CRT staging, Sentry upload) but **never signs anything and never
runs SignPath or Apple notarization**. Its `Collect installers` step copies
only human-facing `*.dmg`, `*.deb`, `*.rpm`, `*.AppImage` plus the raw
`oneclient_app-<os>-<arch>[.exe]` binary into `dist/`; notably it does **not**
collect the Windows `*-setup.exe` (the comment says the `.sig`-paired updater
bundles are skipped because no updater manifest is produced for unsigned
nightlies). Each file is uploaded as an uncompressed artifact
(`archive: false`) with **14-day retention**.

The parallel `cli` job uploads raw
`oneclient-cli-<os>-<arch>[.exe]` artifacts.

Finally `prune-caches` (always runs, `actions: write`) lists `v1-rust-`
caches for the ref, groups them by key prefix, and deletes all but the newest
of each group to stay within the repository cache quota.

### 10.2 `Publish Artifacts to Release`

[`publish_nightly_to_release.yml`](../.github/workflows/publish_nightly_to_release.yml)
is a **manual, input-driven bridge** (it does not run automatically after a
nightly). Inputs:

- `run_id` — the Nightly workflow run whose artifacts to copy (the committed
  default points at a specific historical run).
- `fallback_run_id` — optional second run for missing artifacts such as the
  CLI.
- `tag` — the **existing** release tag to upload to (committed default
  `oneclient-2.16.1`).

It downloads artifacts **sequentially through the API** with retries and
pauses (parallel downloads get connections reset by the blob store, and
`archive: false` artifacts must not be unzipped), then renames them into a
different, archive-oriented scheme:

```text
OneLauncher-<version>-windows-x64.exe
OneLauncher-<version>-windows-arm64.exe
OneLauncher-<version>-macos-arm64.dmg
OneLauncher-<version>-macos-x64.dmg
OneLauncher-<version>-macos-arm64-bin
OneLauncher-<version>-macos-x64-bin
OneLauncher-<version>-linux-x64.AppImage
OneLauncher-<version>-linux-x64.deb
OneLauncher-<version>-linux-x64.rpm
OneLauncher-<version>-linux-x64-bin
OneLauncher-<version>-cli-{windows-x64,windows-arm64,macos-arm64,macos-x64,linux-x64}[.exe]
SHA256SUMS.txt
changelog.json   (copied from the repository root if present)
```

It generates `SHA256SUMS.txt` with `sha256sum`, then uploads everything to
the chosen tag with `gh release upload --clobber`. The version is derived
from the tag by stripping an optional `v-` prefix and the `oneclient-`
prefix.

---

## 11. Versioning, changesets and changelogs

### 11.1 Single workspace version

The only canonical version is in the root
[`Cargo.toml` lines 7–19](../Cargo.toml):

```toml
[workspace.package]
edition = "2024"
rust-version = "1.97"
version = "2.16.1"
```

Every member crate inherits it with `version = { workspace = true }` (the
app and CLI do). A release therefore changes exactly one version line plus
`Cargo.lock`.

### 11.2 Knope configuration

[`knope.toml`](../knope.toml):

```toml
[package]
versioned_files = ["Cargo.toml"]
changelog = "CHANGELOG.md"

[changes]
ignore_conventional_commits = true

[release_notes]
change_templates = [
  "- $summary by [$pr_author_login](https://github.com/$pr_author_login)",
  "- $summary",
]

[github]
owner = "Polyfrost"
repo = "OneLauncher"

[[workflows]]
name = "prepare-release"
[[workflows.steps]]
type = "PrepareRelease"

[[workflows]]
name = "document-change"
[[workflows.steps]]
type = "CreateChangeFile"
```

- Conventional commits are ignored; **changeset files are the source of
  truth**.
- `knope document-change` runs the `document-change` workflow and creates a
  change file; `knope prepare-release` runs `PrepareRelease` (consumes
  `.changeset/*.md`, bumps `Cargo.toml`, updates `CHANGELOG.md`).
- Release-note bullets prefer PR attribution and fall back to a plain
  summary.

### 11.3 Changeset file format

Change files are Markdown with a YAML front matter containing a single
`default` bump level. Real examples from [`.changeset/`](../.changeset):

```markdown
---
default: patch
---

# Release binary is roughly half the size with fat LTO and a single codegen unit in the release profile
```

```markdown
---
default: minor
---

# Added offline wardrobe with local skins, capes and outfits for offline accounts, plus an offline username check and Load Skin preview when adding an offline account
```

```markdown
---
default: patch
---

# Added overrides in modpacks browser
```

`CONTRIBUTING.md` documents the convention: use `patch` for fixes, `minor`
for features, `major` for breaking changes; the `# Title` becomes the
changelog line. Eight change files are currently present, all using
`default: patch` except `offline_wardrobe_local_skins.md` which uses
`minor`.

### 11.4 The PR gate

[`changeset_check.yml`](../.github/workflows/changeset_check.yml) runs on PR
open/sync/reopen/label changes. It fails unless the diff adds at least one
new `.changeset/*.md` file:

```bash
git diff --name-only --diff-filter=A "origin/$BASE_REF...HEAD" -- '.changeset/*.md'
```

A maintainer can bypass it with the **`no changeset`** label (for
non-user-facing work).

### 11.5 `CHANGELOG.md`

[`CHANGELOG.md`](../CHANGELOG.md) is the human-readable, curated history.
The current top entry is:

```markdown
## 2.16.1 (2026-12-24)

### Features
- …

### Fixes
- The back button now names the page it goes to … by [simply-sunny](…)
- …
```

Knope writes the version heading/date and entries during
`prepare-release`; the file can also be curated by hand (the `2.16.1` entry
was heavily merged/curated, per git history). The release workflow extracts
exactly the section for the new version to use as the GitHub release body,
and that body is what the launcher's changelog UI ultimately displays.

### 11.6 `changelog.json` and the changelog publisher

The root [`changelog.json`](../changelog.json) is a compact,
newline-terminated JSON array of `{ "version", "body" }` entries (the
committed file is a curated seed/history, ~59 KB, currently led by `2.16.1`).

[`changelog_publish.yml`](../.github/workflows/changelog_publish.yml) runs
when a release is **published or edited** (and on manual dispatch). It checks
out `main`, fetches up to 100 releases via `gh api`, and rebuilds
`changelog.json`:

1. Skips drafts and tags not starting with `oneclient-`; derives the version
   by stripping the prefix.
2. Cleans legacy release-body scaffolding: removes a leading
   `Automated release for OneClient …` line and any trailing `---` footer.
3. Uses live GitHub release bodies first (newest release order), then appends
   versions present only in the repository's `changelog.json`, preserving
   curated history.
4. Writes at most **50** entries with compact separators.
5. Uploads the result to the triggering release (on a non-prerelease
   `published` event) or to the current latest release. It does **not**
   commit the regenerated file back to git.

The launcher consumes this asset directly
([`packages/oneclient_core/src/changelog.rs`](../packages/oneclient_core/src/changelog.rs)):

```rust
const CHANGELOG_URL: &str =
  "https://github.com/itsNasif/OneLauncher-Offline/releases/latest/download/changelog.json";
```

It is fetched through the cached HTTP layer with ETag commit-now semantics
and cached at `<cache_dir>/changelog.json`. The CLI also exposes
`oneclient changelog [--all]`.

### 11.7 The role of tags

- Release tags have the exact form **`oneclient-<version>`** (for example
  `oneclient-2.16.1`), created with the draft release.
- Every downstream workflow parses that pattern with
  `^oneclient-(.+)$` and errors on anything else.
- The changelog publisher and Nix updater specifically filter for the
  `oneclient-` prefix and ignore drafts/prereleases.
- The AUR source tarball URL is
  `…/archive/refs/tags/oneclient-<version>.tar.gz`.
- The `publish_nightly_to_release` workflow accepts the same tag form (and
  tolerates a legacy `v-` prefix when deriving the version).

---

## 12. Code signing, notarization and updater signatures

### 12.1 Windows — SignPath

Windows binaries and installers are signed by
[SignPath.io](https://signpath.io) under the SignPath Foundation certificate
(acknowledged in the [README](../README.md)). The release workflow uses
`signpath/github-action-submit-signing-request@…` (pinned `v1.3` SHA) with:

- `api-token: ${{ secrets.SIGNPATH_API_TOKEN }}`
- `organization-id: ${{ secrets.SIGNPATH_ORGANIZATION_ID }}`
- `project-slug: onelauncher`
- `signing-policy-slug: release-signing`
- per-artifact `artifact-configuration-slug`
- `wait-for-completion: true`, timeout 3600 s

The [`.signpath/`](../.signpath) directory contains the trusted-build
artifact configurations (GitHub wraps artifacts in ZIPs, so the root element
is `<zip-file>`):

| File | SignPath slug it corresponds to | Signs |
|---|---|---|
| [`oneclient-binary.artifact-configuration.xml`](../.signpath/oneclient-binary.artifact-configuration.xml) | `onelauncher-binary` (used by the app-binary step) | `<pe-file path="oneclient_app.exe">` inside the ZIP |
| [`oneclient.artifact-configuration.xml`](../.signpath/oneclient.artifact-configuration.xml) | `onelauncher-installer` (per its header comment) | `<pe-file path="*-setup.exe" min-matches="1" max-matches="unbounded">` |

The CLI step references a third slug, **`onelauncher-cli`**, for which no XML
file exists in `.signpath/` (see [§17](#17-caveats-and-steps-that-cannot-be-traced-from-the-tree)).

Signing order matters: the app binary is signed **before** the NSIS bundle is
built (so the installer contains the signed exe and the signed CRT layout),
then the installer itself is signed, and finally the cargo-packager updater
signature is recomputed over the signed installer.

### 12.2 macOS app and CLI

Secrets used: `APPLE_CERTIFICATE` (base64 `.p12`),
`APPLE_CERTIFICATE_PASSWORD`, `KEYCHAIN_PASSWORD`, `APPLE_ID`,
`APPLE_PASSWORD` (an app-specific password for `notarytool`), and
`APPLE_TEAM_ID`.

- **App/DMG:** the Developer ID identity is imported into a temporary
  keychain and injected as `signing-identity` into the packager macOS table;
  `cargo packager` then signs the `.app`, builds/signs the DMG, and submits
  notarization using the Apple ID credentials in its environment.
- **Standalone CLI:** signed manually with the hardened runtime
  (`codesign --options runtime --timestamp`), strictly verified, zipped with
  `ditto`, and notarized via `xcrun notarytool submit --wait`; the job
  requires status `Accepted`.

Nightly macOS builds are unsigned and unnotarized by design.

### 12.3 Updater signatures (minisign)

cargo-packager's updater artifacts (`.app.tar.gz`, `.AppImage`,
`*-setup.exe` renamed copies) carry a `.sig` sidecar produced with the
cargo-packager signer. The private key and password are supplied only to the
steps that need them:

- `CARGO_PACKAGER_SIGN_PRIVATE_KEY`
- `CARGO_PACKAGER_SIGN_PRIVATE_KEY_PASSWORD`

The release workflow header explains why these are deliberately **not**
declared at workflow level: `Swatinem/rust-cache` folds every
`CARGO*`-prefixed environment variable into its cache key, which previously
gave the release workflow an unpopulable cache namespace.

The matching **public** key is embedded in source as
[`UPDATER_PUBKEY`](../packages/oneclient_cli/src/update.rs) (a minisign
public key constant) and compiled into both the CLI and the app (the app
re-uses the CLI's update module).

---

## 13. Update and changelog manifests

### 13.1 `latest.json` (auto-updater)

- Produced by the release `manifest` job (structure in [§9.7](#97-the-manifest-stage-downloadsjson-and-latestjson)).
- Uploaded to every release, but the app always reads it from the
  **latest** release:

  ```rust
  // packages/oneclient_cli/src/update.rs
  pub const UPDATER_ENDPOINT: &str =
      "https://github.com/itsNasif/OneLauncher-Offline/releases/latest/download/latest.json";
  ```

- Consumed by `cargo-packager-updater` `0.2.3`
  ([`oneclient_cli/Cargo.toml`](../packages/oneclient_cli/Cargo.toml) and
  [`oneclient_app/Cargo.toml`](../packages/oneclient_app/Cargo.toml)).
  [`check_for_update`](../packages/oneclient_cli/src/update.rs) builds a
  `Config` with the endpoint and embedded public key, plus Windows installer
  args `["/NS"]` (silent NSIS update without recreating shortcuts the user
  deleted).
- Target selection includes a special case: an **emulated x64 Windows build
  on ARM64 Windows** prefers the native `windows-aarch64` manifest target
  (`native_update_target`), falling back to the default target lookup on
  `TargetNotFound`.
- Self-update is disabled in debug builds, when
  `ONECLIENT_DISABLE_AUTOUPDATE=1`, and on Linux unless running as an
  AppImage (`APPIMAGE` env var). Non-self-updatable installs (deb/rpm)
  receive a manual-update notification instead
  ([`packages/oneclient_app/src/updater.rs`](../packages/oneclient_app/src/updater.rs)).

### 13.2 `downloads.json` (download center)

Rendered from [`distribution/downloads.json`](../distribution/downloads.json)
and uploaded to the release. It is not fetched by the Rust app (only
`latest.json` and `changelog.json` are referenced from code); it describes
the same assets for the website/download experience and downstream
documentation.

### 13.3 `changelog.json`

Described in [§11.6](#116-changelogjson-and-the-changelog-publisher).

---

## 14. Caching and build performance

Verified performance mechanisms in the workflows and actions:

1. **Swatinem/rust-cache `v2.9.3`** via the shared `setup-rust` action.
   - Prefix key `v1-rust`; shared key
     `release-cache[-<target>]` for release and PR-test setup,
     `nightly-cache[-<target>]` for nightlies.
   - Release and nightly must not share a namespace: their release-profile
     fingerprints differ (fat LTO/CGU 1 vs thin LTO/CGU 16), so a shared
     cache would only thrash.
   - `cache-on-failure: false` prevents cancelled runs from pinning a partial
     cache under an exact key.
   - The release `prepare` job disables restore entirely
     (`restore-cache: false`); PR tests also disable restore so PR caches do
     not evict release/nightly caches under the repository quota.
2. **Tool binary caching:** `install-cargo-tool` skips
   cargo-packager/cargo-generate-rpm/Knope installation when the exact
   version is already in the cached `$CARGO_HOME/bin`, and uses
   cargo-binstall prebuilts (seconds) instead of compiling cargo-packager
   from source (minutes per matrix leg), with a source fallback.
3. **Nightly profile tuning:** thin LTO + 16 codegen units
   ([§2.5](#25-how-nightlies-override-the-profile)) dramatically cut the
   uncached final link while keeping `target/release` paths stable.
4. **Cache pruning:** the nightly `prune-caches` job deletes duplicate
   `v1-rust-*` caches per ref, keeping the newest of each key.
5. **No `sccache`, `ccache`, or remote build cache** is configured anywhere
   in `.github/` or `.cargo/config.toml`; the only Cargo configuration is the
   Windows stack size.
6. **Windows ARM `T:` subst + short target dir** avoids path-length and
   Skia build issues.
7. **Artifact uploads are uncompressed** (`archive: false`) for nightly
   binaries to speed upload/download, which is also why the bridge workflow
   downloads them as raw files rather than ZIPs.
8. **Concurrency controls** cancel superseded runs for nightly/tests/PR
   checks/changelog, while release runs are never cancelled
   (`cancel-in-progress: false`).

---

## 15. Release runbook

This is the practical, ordered checklist derived from the workflows and
`knope.toml`.

### Phase A — Before the release day

1. **Land user-facing changes with changesets.** Every PR must add
   `.changeset/<name>.md` (`knope document-change`, or hand-write the
   front matter + `# Title` per [§11.3](#113-changeset-file-format)), or be
   labeled `no changeset`. Confirm the `Changeset Check` and `Tests`
   workflows are green on `main`/`second`.
2. **Confirm the tree builds locally** for the change you made:
   `cargo build -p oneclient_app --release` (and
   `cargo build -p oneclient_cli --bin oneclient` if CLI code changed).
   Remember the first build compiles the Java offline-skin agent and needs
   Python 3 + JDK 17+.
3. **Review pending changesets** and decide the bump level Knope will compute
   (`minor` if any `default: minor`, otherwise `patch`; `major` if present).
   The current workspace version is `2.16.1`.
4. **Check external prerequisites** (maintainer settings, not in the repo):
   SignPath organization/token, Apple secrets, packager signing key, Sentry
   variables, AUR/COPR/Crowdin/R2 secrets listed in
   [§16](#16-secrets-and-variables-reference).

### Phase B — Cut the release (automated)

5. **Dispatch `OneClient Release Build`**
   (Actions → *OneClient Release Build* → Run workflow, from the intended
   branch — normally `main`). It has no inputs. Equivalent CLI:
   `gh workflow run oneclient_release.yml --ref main`.
6. **Watch `prepare`.** It consumes the changesets, bumps the version,
   updates `Cargo.lock` and `CHANGELOG.md`, pushes
   `chore: release <version>`, and creates the **draft** release
   `oneclient-<version>` with the extracted changelog body. If it fails with
   “tag already exists” or “release already published”, that version has
   shipped — add a new changeset and let Knope compute the next version
   rather than forcing the tag.
7. **Watch the matrix.** Expect 5 package legs, 2 Windows signing legs,
   2 macOS signing legs, and 5 CLI legs. Typical failure points and their
   in-workflow remedies:
   - Linux AppImage `AppRun` mode — pre-seeded automatically.
   - Windows CRT signature verification — fails if the runner's CRT is not
     Microsoft-signed; do not bypass.
   - Windows installer smoke test — fails if CRT DLLs are not beside the exe.
   - macOS `vtool` deployment-target check — Intel leg only.
   - macOS notarization — CLI job fails unless `Accepted`; app notarization
     runs inside cargo-packager.
   - SignPath timeouts — the action waits up to one hour per request.
8. **Review the draft release assets.** Expected set:
   - Windows: `OneClient_<v>_windows_x86_64.exe` and
     `OneClient_<v>_windows_aarch64.exe` (renamed signed NSIS installers),
     the original `*-setup.exe` names, plus `.sig` sidecars.
   - macOS: `OneClient_<v>_aarch64.dmg`, `OneClient_<v>_x64.dmg`,
     `OneClient_<v>_darwin_{aarch64,x86_64}.app.tar.gz` (+ `.sig`).
   - Linux: `OneClient_<v>_linux_x86_64.AppImage` (+ `.sig`),
     `OneClient_<v>_linux_x86_64.deb`, `OneClient_<v>_linux_x86_64.rpm`.
   - CLI: `oneclient-cli-{windows-x86_64,windows-aarch64,darwin-aarch64,darwin-x86_64,linux-x86_64}[.exe]`.
   - Manifests: `latest.json`, `downloads.json`.
9. **Sanity-check the manifests** on the draft: `latest.json` must contain
   every platform key with non-empty `signature`/`url`, and
   `downloads.json` should reference the asset names above. The manifest job
   only *warns* about missing Flatpak assets because the Flatpak is attached
   after publishing.
10. **Edit the draft release notes if needed.** The body came from the
    `CHANGELOG.md` section; any edit made **before publishing** is what
    ships. (Edits after publishing re-trigger the changelog publisher.)

### Phase C — Publish and fan out

11. **Click “Publish release”** (do not mark it as a prerelease for a stable
    release). Publishing creates the final release state and triggers, in
    parallel:
    - `Publish Changelog` → builds and uploads `changelog.json` to the
      release (and therefore to `releases/latest/download/changelog.json`
      consumed by launchers).
    - `Publish AUR Packages` → updates `oneclient` (source tarball SHA) and
      `oneclient-bin` (deb SHA).
    - `Publish COPR Package` → builds the SRPM in Fedora and submits to
      `polyfrost/OneClient`.
    - `Publish Flatpak Bundle` → rewrites the Flatpak manifest with the
      release deb URL/SHA, builds
      `OneClient_<v>_linux_x86_64.flatpak`, and attaches it to the release.
12. **Verify downstream within their normal lag:**
    - `changelog.json` is downloadable from
      `…/releases/latest/download/changelog.json` and contains the new
      version.
    - `latest.json` is reachable at the same `/latest/download/` path and the
      app's updater accepts the signatures (the public key is compiled in).
    - AUR `oneclient` / `oneclient-bin` show the new `pkgver`; COPR build
      succeeds; the Flatpak asset appears on the release (the manifest job's
      warning clears once it is attached).
    - The Nix updater picks up the stable release within ~6 hours and opens
      an auto-commit updating `nix/package.nix` (or trigger
      `Nix Updater` manually).
13. **Post-release:** the next PRs add fresh changesets. If the curated
    root `changelog.json` needs older/extra entries, edit and commit it
    directly — the publisher preserves repository-only versions.

### Phase D — Nightly / hotfix channel operations

14. **Nightlies are automatic** from pushes to `main`/`second`; no action is
    needed. They are unsigned, retain artifacts 14 days, and do not update
    clients (no `latest.json`).
15. **To promote a nightly build onto a release page**, run
    `Publish Artifacts to Release` with the nightly `run_id` (and optional
    `fallback_run_id`) and the target `tag`. This only copies/renames
    artifacts and adds checksums; it does not sign them or change
    `latest.json`.
16. **For a hotfix**, repeat Phases A–C from the maintained branch: add a
    patch changeset, dispatch the release workflow **from that branch** (the
    version commit is pushed back to `GITHUB_REF_NAME`), and publish. The
    tag guard prevents reusing an already-shipped version.

---

## 16. Secrets and variables reference

Names only — values are stored in GitHub Actions secrets/variables and are
never written into the repository.

### 16.1 Secrets

| Name | Used by | Purpose |
|---|---|---|
| `GITHUB_TOKEN` | all workflows | Built-in token for checkout, `gh`, artifact and release operations |
| `CARGO_PACKAGER_SIGN_PRIVATE_KEY` | release packaging/signing steps | Minisign private key for updater `.sig` files and `cargo packager signer sign` |
| `CARGO_PACKAGER_SIGN_PRIVATE_KEY_PASSWORD` | same | Password for the packager private key |
| `SIGNPATH_API_TOKEN` | release Windows/CLI signing | SignPath API token |
| `SIGNPATH_ORGANIZATION_ID` | release Windows/CLI signing | SignPath organization ID |
| `APPLE_CERTIFICATE` | release macOS app/CLI | Base64-encoded Developer ID `.p12` |
| `APPLE_CERTIFICATE_PASSWORD` | release macOS app/CLI | `.p12` password |
| `KEYCHAIN_PASSWORD` | release macOS app/CLI | Temporary build keychain password |
| `APPLE_ID` | release macOS app/CLI | Apple ID for notarization |
| `APPLE_PASSWORD` | release macOS app/CLI | Apple app-specific password |
| `APPLE_TEAM_ID` | release macOS app/CLI | Developer team ID |
| `SENTRY_AUTH_TOKEN` | release + nightly | Sentry CLI debug-file upload token |
| `AUR_USERNAME` | AUR publish | AUR commit username |
| `AUR_EMAIL` | AUR publish | AUR commit email |
| `AUR_SSH_PRIVATE_KEY` | AUR publish | SSH key for AUR push |
| `COPR_CONFIG` | COPR publish | Contents of `~/.config/copr` (copr-cli credentials) |
| `CROWDIN_PROJECT_ID` | Crowdin | Crowdin project identifier |
| `CROWDIN_PERSONAL_TOKEN` | Crowdin | Crowdin API token |
| `R2_ACCESS_KEY_ID` | Crowdin publish | Cloudflare R2 / S3 access key |
| `R2_SECRET_ACCESS_KEY` | Crowdin publish | Cloudflare R2 / S3 secret |

### 16.2 Variables (non-secret configuration)

| Name | Used by | Purpose |
|---|---|---|
| `SENTRY_ORG` | release + nightly | Sentry organization slug |
| `SENTRY_PROJECT` | release + nightly | Sentry project slug |
| `R2_ENDPOINT` | Crowdin publish | S3-compatible R2 endpoint URL |
| `R2_BUCKET` | Crowdin publish | R2 bucket; translations publish to `s3://<bucket>/oneclient/v1` |

No secrets are referenced by the test, changeset-check, Nix, or
nightly-build jobs (nightly's Sentry step only activates when its secret and
variables exist).

---

## 17. Caveats and steps that cannot be traced from the tree

These are points a release operator should verify in external systems
because the repository alone does not fully determine them:

1. **SignPath `onelauncher-cli` configuration is not in `.signpath/`.**
   The release CLI job requests artifact configuration slug
   `onelauncher-cli`, but the directory only contains the `onelauncher-binary`
   and `onelauncher-installer` configurations. The CLI configuration is
   presumably maintained in the SignPath portal. The exact portal mapping of
   `oneclient-binary.artifact-configuration.xml` → slug `onelauncher-binary`
   is inferred from the workflow slug and the installer file's explicit
   comment (which names `onelauncher-installer`).
2. **Workflow-level approval gates are not visible.** No workflow uses a
   GitHub `environment:` block, so required reviewers, branch protection,
   and dispatch permissions for `OneClient Release Build` live in repository
   settings and cannot be verified from the tree.
3. **CI invokes cargo-packager without `-p`.** The release/nightly workflows
   run `cargo packager --release --formats …` from the workspace root, while
   README/CONTRIBUTING document `cargo packager --release -p oneclient_app
   …`. The root `Cargo.toml` is a virtual workspace with no
   `[package.metadata.packager]`; the CI form therefore depends on
   cargo-packager's workspace package discovery (or an implicit default) in
   version `0.11.8`. This guide documents both forms exactly as written;
   only the `-p` form is documented for local use.
4. **Repository URL ownership drift.** The workspace
   `repository`/update/changelog URLs and the Nix updater API host point at
   `itsNasif/OneLauncher-Offline`, while `knope.toml`'s
   `[github]` table, `nix/package.nix`'s `fetchurl`, the Flatpak/AUR/COPR
   URLs, and README links reference `Polyfrost/OneLauncher`. A release
   operator should confirm which remote actually hosts the tag and release
   assets before running downstream publishers (the workflows use
   `GITHUB_REPOSITORY` for uploads, but the Nix derivation and AUR/Flatpak
   URLs hard-code `Polyfrost/OneLauncher`).
5. **The release is published manually.** The release workflow creates a
   **draft**; nothing in `.github/workflows` automatically publishes it. The
   `release: published` fan-out therefore waits for a human (or an external
   API call).
6. **`distribution/offline-skin/README.md` references test scripts**
   (`test_agent.py`, `test_matrix.py`, `test_elyby.py`) that are not present
   in this snapshot's `distribution/offline-skin/` directory (only
   `build.py`, `agent_build.py`, `LICENSE-ASM.txt`, `README.md`, and the
   four Java sources are tracked). The agent build itself is fully wired
   through `oneclient_core/build.rs`.
7. **macOS notarization of the app/DMG is delegated to cargo-packager.**
   The workflow passes the Apple credentials to `cargo packager`; the exact
   notarization polling behavior is inside cargo-packager `0.11.8`, not
   scripted in the repository (unlike the CLI, whose `notarytool` call is
   explicit).
8. **The committed Flatpak manifest and AUR/COPR versions are stale
   placeholders** (`2.8.0` in the Flatpak URL/SHA; `2.0.1` in PKGBUILD/spec
   `pkgver`/`Version`). They are rewritten by the publish workflows at
   release time; do not interpret those numbers as the current release.
9. **Windows nightly installers are not archived.** Nightly collects only the
   raw `.exe` and the Linux/macOS bundles; the NSIS setup is smoke-tested but
   not uploaded. To distribute a Windows nightly installer, use a release
   build or the signing pipeline.

---

## 18. See also

- [Getting Started](./getting-started.md) — first-run setup and installation.
- [Development](./development.md) — workspace layout, running from source,
  tests, formatting and local tooling.
- [Configuration & Data](./configuration-and-data.md) — data directories,
  caches (including the cached `changelog.json`), and settings.
- [FAQ](./faq.md) — common build, signing, update and runtime questions.

External references:

- [cargo-packager](https://github.com/crabnebula-dev/cargo-packager) and its
  [updater](https://github.com/crabnebula-dev/cargo-packager) crate.
- [Knope](https://knope.tech) changeset-based release tooling.
- [SignPath trusted build systems / GitHub integration](https://docs.signpath.io/trusted-build-systems/github).
- [Nix flakes](https://nixos.wiki/wiki/Flakes) and
  [`appimageTools.wrapType2`](https://nixos.org/manual/nixpkgs/stable/).
