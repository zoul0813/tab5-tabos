# TabOS

TabOS is a Zeal OS-inspired, keyboard-first operating environment for the M5Stack Tab5 and Tab5 Keyboard. It runs on ESP-IDF and FreeRTOS while presenting applications with a small TabOS-owned API.

## Get started

Open [TabOS Releases](https://github.com/zoul0813/tab5-tabos/releases) and
download **two files from the same pre-release** under **Assets**.

1. **`tabos-tfcard.tar.gz`** contains the shell, apps and data for every device.
2. Choose **one** simulator or firmware package below. No build is required.

| I want to… | Download | Next step |
| --- | --- | --- |
| Try TabOS on an Apple Silicon Mac | `tabos-macos-arm64.tar.gz` | [Extract and run the simulator](docs/installation.md#macos) |
| Try TabOS on Linux x86-64 | `tabos-linux-x64.tar.gz` | [Extract and run the simulator](docs/installation.md#linux) |
| Install TabOS on an M5Stack Tab5 | `tabos-tab5-release.tar.gz` | [Prepare the TF card and flash the firmware](docs/installation.md#install-on-a-tab5) |

Extract the TF card archive into **`rootfs/T/` inside the simulator folder**
or copy its contents to the **root of a FAT32 microSD card** for Tab5.
The shell must end up at `rootfs/T/bin/shell` in the simulator or `bin/shell`
on the physical card. Only the Tab5 needs a physical card.

There is no native Windows or Intel Mac simulator package.
See the [installation and troubleshooting guide](docs/installation.md)
or browse [all documentation](docs/README.md).

## Build from source

For development, install Git and Python 3, then run these commands in a terminal.
Setup uses Homebrew on macOS or apt on supported Linux systems. It installs
ESP-IDF because even the simulator runs applications compiled for RISC-V.

```sh
git clone https://github.com/zoul0813/tab5-tabos.git
cd tab5-tabos
./tools/tabos setup
./apps/build.sh
```

Choose the command for your computer. It builds and starts the simulator.

```sh
./tools/tabos macos debug run  # macOS
./tools/tabos linux debug run  # Linux
```

For hardware, copy the contents of `.local/rootfs/T/` to the
[TF card root](docs/installation.md#prepare-the-tf-card), insert the card,
connect the Tab5 USB-C programming port and run the following from the repository root.
Flashing replaces the existing firmware.

```sh
./tools/tabos tab5 build
./tools/tabos tab5 flash
```

For later app updates on macOS, see [USB storage mode](docs/installation.md#update-tabos).
The default startup app is `T:/bin/shell`. No configuration step is required.

## Targets

- `tab5`: ESP32-P4 firmware built with ESP-IDF v5.4.4.
- `macos`: Native macOS development target using SDL3.
- `linux`: Native Linux development target using SDL3.

macOS and Linux build the same portable core and shared host backend. Native host builds are development tools, not complete hardware emulators.

## Prerequisites

Install host build dependencies and a project-local ESP-IDF toolchain with:

```sh
./tools/tabos setup
```

On macOS, setup uses Homebrew. On Debian and Ubuntu Linux, setup uses `apt-get`
and `sudo` when needed. It checks each prerequisite first, installs only missing
tools, and skips the package manager entirely when host tools are ready. Before
installing packages or downloading ESP-IDF, setup shows the commands and requires
explicit confirmation; Enter alone aborts. All host builds require:

- Python 3
- CMake 3.22 or newer
- Ninja
- C17 compiler
- SDL3 installed as a system package
- OpenSSL development headers and libraries

Install SDL3 on macOS:

```sh
brew install sdl3 openssl@3
```

On Ubuntu 26.10:

```sh
sudo apt-get install build-essential cmake ninja-build libsdl3-dev libssl-dev python3
```

Ubuntu 24.04 LTS requires SDL3 from source. See [Linux development](docs/linux-development.md)
for supported distributions, serial access, storage permissions, and complete prerequisites.

Tab5 builds require ESP-IDF v5.4.4. Setup installs a project-local copy and its
tools under `.local/`:

```sh
./tools/tabos setup
```

Setup uses a depth-one clone of the v5.4.4 tag and shallow submodule clones to
avoid downloading ESP-IDF history.

Tab5 build and flash commands automatically activate this copy when a supported
ESP-IDF environment is not already active. To activate it in the current interactive
Bash shell for direct use of ESP-IDF commands:

```sh
eval "$(./tools/tabos activate-idf)"
```

The build rejects other ESP-IDF versions until they have been validated deliberately.
Tab5 commands use the committed component lockfile and skip ESP-IDF's optional
check for newer component versions by default.

## Optional Configuration

Defaults provide a working shell-first host and Tab5 system. To override TabOS-owned
host or device behavior, run:

```sh
./tools/tabos config
```

The interactive command stores project-local settings in ignored
`.local/tabos.config`. Settings include separate host and Tab5 startup applications,
bitmap font file and dimensions, terminal scale, scrollback capacity, and cursor
blink interval. Every build and flash passes these values explicitly, so they survive
`fullclean` and never depend on stale CMake cache state.

ESP-IDF's own `menuconfig` remains separate for advanced hardware configuration.
Activate the local ESP-IDF environment with `eval "$(./tools/tabos activate-idf)"`
before invoking it directly.

## Build

Use the project wrapper from the repository root:

Target commands use `./tools/tabos <target> [debug|release] <action>`. Configuration
defaults to `debug` when omitted.

```sh
./tools/tabos macos debug build
./tools/tabos macos release build
./tools/tabos linux debug build
./tools/tabos linux release build
./tools/tabos tab5 debug build
./tools/tabos tab5 release build
```

A host target must be built on its matching operating system. Build output goes under `build/<target>-<configuration>/`.

## Test

Run host tests with:

```sh
./tools/tabos macos debug test
./tools/tabos linux debug test
```

Tests currently cover portable runtime bootstrap, bitmap font and terminal rendering, colored cell history, scrollback navigation, cursor and scale reflow, console ownership and controls, keyboard translation and queue behavior, Tab5 display rotation, headless SDL host integration, target-selection rejection, and platform-header boundaries.

## Run and Flash

Run host display:

```sh
./tools/tabos macos debug run
./tools/tabos linux debug run
```

Host executable opens a resizable window containing the shared 1280x720 RGB565 boot console.
It remembers its last window position in the SDL per-user preferences directory. If that position is no longer visible on a connected display, normal system placement is used instead.
Cmd+Shift+F12 captures the logical framebuffer to a timestamped PNG under
`screenshots/`; plain F12 remains available to TabOS applications.

Tab5 firmware initializes the built-in display and presents the same structured boot report shown over serial. See the [display system guide](docs/display.md) for the current contract and hardware-validation procedure.

Flash Tab5 only through explicit command:

```sh
./tools/tabos tab5 debug flash
```

When firmware was built using the ESP-IDF container, flash the generated image using a local `esptool` installation:

```sh
./tools/flash.sh
./tools/flash.sh release
```

The script defaults to `debug` and automatically selects the serial port when exactly one supported device is connected. Set `ESPPORT=/dev/cu.usbmodem...` when automatic selection is ambiguous.

Ordinary Tab5 builds never flash hardware.

## Development packages

The [build workflow](https://github.com/zoul0813/tab5-tabos/actions/workflows/build.yml)
packages the TF card contents, both simulators and the Tab5 firmware separately.
For a branch or pull request, download the TF card and platform artifacts from the same successful run
while signed in to GitHub. Follow the [installation guide](docs/installation.md)
with those two archives. Only use builds from sources you trust.

After all build and test jobs pass on a push to `main`, the workflow publishes
the four archives as a [GitHub pre-release](https://github.com/zoul0813/tab5-tabos/releases)
tagged `preview-<run number>-<attempt>` at the tested commit.

## Architecture Boundaries

See the [directory structure guide](docs/directory-structure.md) for repository layout and ownership.
Project identity, version, window title, preference names, target display names,
and log tags live in `config/Identity.cmake`. CMake generates a private C header
from these values for every platform build.

- Portable TabOS code lives in subsystem directories such as `kernel/`, `fs/`, and `graphics/`; bundled applications, including the shell, live under `apps/`.
- SDL3 stays inside `platform/host/`.
- ESP-IDF and FreeRTOS stay inside `platform/esp32p4/` and `targets/tab5/`.
- Application-facing headers belong in `sdk/include/tabos/`.
- Current bootstrap interfaces are internal and unstable.
- Empty subsystem directories are placeholders for future work, not settled APIs.

Keep user and contributor documentation in `docs/` current as the project evolves. The `agents/` directory contains coding-agent context and is not user documentation.
