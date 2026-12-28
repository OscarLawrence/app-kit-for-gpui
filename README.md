# App Kit for GPUI

> **This kit has moved.** It is now developed in [App Kit](https://github.com/OscarLawrence/app-kit), in
> [`kits/gpui`](https://github.com/OscarLawrence/app-kit/tree/main/kits/gpui), with its full history. This repository is
> archived and stays available for existing links and releases.

An opinionated Rust development kit for building local-first GPUI desktop
applications with people and coding agents. Counter demonstrates the shared
palette and GPUI startup. Focus exercises the standalone scaffold in a
working application.

The workflow for generating standalone projects and sharing code across
reference apps draws on [App Kit for Qt](https://github.com/OscarLawrence/app-kit-for-qt).

## Start a standalone app

The first-release target is x86-64 Linux. Install Rust and Cargo 1.100.1 or
later. On Arch or Omarchy, install the native build dependencies:

```sh
sudo pacman -S --needed gcc binutils pkgconf fontconfig libxcb libxkbcommon libxkbcommon-x11 wayland
```

On Debian-based distributions, the corresponding build packages are
`build-essential pkg-config libfontconfig1-dev libxcb1-dev libxkbcommon-dev
libxkbcommon-x11-dev libwayland-dev`. Launch from a Wayland or X11 desktop
session with installed fonts and a working Vulkan or OpenGL driver.

From the kit checkout, run the disposable starter check:

```sh
scripts/verify-generated-app.sh starter --run
```

The check generates `sample-tool` in a fresh directory, builds and tests it
with its lockfile, then launches it. Close the window to finish and clean up.
To keep a project for development, use an existing parent directory on disk:

```sh
cargo run --locked -- doctor
cargo run --locked -- new sample-tool --parent "$PWD/.."
```

Use a name that starts with a lowercase ASCII letter and contains only
lowercase letters, digits, or hyphens. The doctor exits with a failure
status for missing build prerequisites and reports suggested fixes.
Its font and display checks are advisory so the same command can run on a
headless builder. Launching the starter verifies that the compositor and
graphics driver work together. Confirm that the window displays
`sample-tool` and that closing it exits the process.

The generator refuses to overwrite an existing directory, file, or symlink.
The generated project includes a minimal GPUI window, the kit appearance
palette, a Cargo manifest with pinned dependencies, and a lockfile. It builds
independently of this checkout using the normal Cargo registry or an existing
local cache.

The workflow passed in a fresh x86-64 Arch container using Rust 1.100.1
and software Vulkan on Omarchy's Hyprland Wayland session. Clean-environment
checks on Debian-based distributions, X11, OpenGL, and hardware Vulkan are
pending. See the [verification details](docs/HANDOFF.md#clean-linux-onboarding).

## Package a generated app for Arch Linux

From the kit checkout, run `scripts/verify-generated-app.sh arch` for a
disposable build and archive check.

New projects include `packaging/arch/PKGBUILD` and a desktop entry. Follow
the generated README to install Arch's `base-devel` and native dependencies,
and use the same Rust toolchain as for development. From the generated project:

```sh
cargo build --locked
cargo test --locked
cd packaging/arch
makepkg
sudo pacman -U "$(makepkg --packagelist)"
gio launch /usr/share/applications/sample-tool.desktop
```

Replace `sample-tool` with the generated app name. The local recipe fetches
dependencies using `Cargo.lock`, then builds and tests the release binary
offline. Pacman installs the executable under `/usr/bin` and its desktop
entry under `/usr/share/applications`. Close the installed window to exit.

On x86-64 Omarchy 4.6.1, a fresh `gpui-package-smoke` project passed the
locked build and test. The verification used `CARGO_NET_OFFLINE=true
makepkg --force` with a populated Cargo cache, installed the resulting
`0.1.0-1` package using `pkexec /usr/bin/pacman -U --noconfirm "$archive"`,
and ran `gio launch /usr/share/applications/gpui-package-smoke.desktop`.
Hyprland 0.57.2 reported a native Wayland window, and the installed process
exited with status 0 when closed. Cold-cache packaging, other desktops, and
package upgrade and removal remain unverified. See the
[verification commands and results](docs/HANDOFF.md#first-release-milestone-2).

## Run Counter

From this repository, with Rust and Cargo installed and a graphical session:

```sh
cargo run --locked --example counter
```

Click **Count** or press **Space** to increment. Press **R** to reset. Closing
the window exits the app. A fresh launch starts at zero.
Counter uses a light or dark palette based on the desktop appearance
reported by GPUI.

## Run Focus

```sh
cd examples/focus
cargo run --locked
```

Start, pause, resume, or reset the timer using the on-screen controls. Use
**Tab** and **Shift+Tab** to move between controls, **Enter** or **Space**
to activate, and **R** to reset. Each finished interval stays on screen
until you start the next one or reset. Adjust the durations while idle.
Focus reloads your saved durations at launch and starts idle.

The [Focus project](examples/focus/README.md) includes its own manifest,
lockfile, and tests and can be copied outside this checkout.

See [development](docs/DEVELOPMENT.md) for checks and [handoff](docs/HANDOFF.md)
for the current checkpoint. The [roadmap](docs/ROADMAP.md) defines the first
release and the order of work.

App Kit for GPUI is [MIT-licensed](LICENSE). GPUI and other dependencies have their own terms.
