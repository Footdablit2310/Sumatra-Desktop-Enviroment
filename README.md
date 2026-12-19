# Sumatra Desktop Environment

Sumatra Desktop Environment (SDE) is a minimal, modular Linux desktop environment inspired by the design principles of traditional UNIX and Plan 9.

The project aims to keep its systems small, predictable and independently understandable. Components communicate through explicit interfaces, and dependencies are kept to a minimum. SDE is designed around direct control of its graphical session rather than relying on a large desktop or compositor framework.

> **Project status:** Early development and architecture definition. The interfaces, build system and runtime are not yet implemented. This README describes the current design goals, not a claim that the features are already available.

## Design goals

- **Minimal and modular:** Keep components independent, with clear responsibilities and interfaces.
- **UNIX and Plan 9 influence:** Prefer composable tools, explicit communication and uniform interfaces where practical.
- **Performance first:** Avoid redundant work, unnecessary allocations and avoidable frame latency. Optimize the GPU rendering path without sacrificing responsiveness.
- **Small dependency stack:** Every external dependency must be actively maintained, justified and compatible with the project's GPL-2.0 licensing.
- **Configurable:** Use JSON configuration and support user-customizable GUI controls and extensions.
- **Recoverable:** Keep a text-mode recovery path available if the graphical session cannot start.

## Planned platform

SDE is intended for Linux systems using:

- C23, compiled with LLVM Clang.
- glibc.
- Vulkan for final visible desktop composition.
- Wayland for native graphical clients, with XWayland support for X11 clients.
- libinput, handled directly by SDE.
- GNU Make as the user-facing build interface, with CMake as the canonical build configuration.
- GAWK for configuration processing, including the reusable `json_awk.awk` JSON parser.
- systemd-journald for system and diagnostic logs.

The Vulkan runtime requirement is Vulkan 1.4 support. The project also targets the Vulkan 1.4.335 development/tooling baseline; the SDK/header version and the Vulkan API version reported by the runtime driver are distinct things.

Applications may use their own graphics APIs. SDE's desktop composition path is designed to finish through Vulkan. OpenGL may be used for suitable off-screen workloads.

## Graphics and GUI

The planned GUI pipeline renders the general interface at an internal 1080p resolution and upscales it for the target display. Text is handled separately so it remains sharp at the display's native resolution, using SVG or the configured default font library.

GUI preparation is intended to happen ahead of time rather than introducing avoidable work during frame presentation. The GPU/rendering data and CPU/I/O/action data are compiled separately. The exact compiled bundle format is still to be finalized; a file extension alone does not make a resource GPU-optimized.

GUI icons use SVG. SVG parsing/preparation is kept out of the real-time rendering loop; the renderer consumes prepared geometry and resources.

## Configuration and extensions

Configuration files use JSON. The shared GAWK parser is named `json_awk.awk`. Configuration is validated before GUI compilation; invalid configuration should produce a useful error rather than being silently replaced with defaults.

The GUI extension system is configured through:

```text
/etc/desktop_manager_gui/extensions.json
```

An extension entry can identify a shell script, GAWK script and/or C source file. Paths are absolute. File access and execution are governed by normal Linux filesystem permissions; there is no comment-based permission declaration.

Extensions can depend on libraries and other extensions. They are intended to be compiled statically into the GUI rather than loaded dynamically at runtime. Independent extension work can run in parallel while dependency ordering is respected.

Each extension has an integer priority from `0` (lowest) through `4294967295` (highest). Higher-priority output wins conflicts. When priorities are equal, the extension appearing first in `extensions.json` wins.

## GUI compilation and recovery

`de_precompile` is the supported command for preparing a new GUI build. The planned process reads the configured extensions, performs CPU and GPU compilation separately, and uses temporary storage (tmpfs) for intermediate work. It respects `MAKEFLAGS` and runs independent extension tasks in parallel.

A failed compilation must not replace the currently active GUI or destroy existing snapshots. A successful build is validated before activation.

The active GUI is planned to live under:

```text
/var/desktop_manager_gui/compiled_gui
```

A protected default build is also kept as `default_compiled_gui`. Its containing directory must be protected by root-owned filesystem permissions so an unprivileged user cannot remove the default file. Actual root privileges are required to remove it.

`de_switch_to_gui` switches from the text-mode environment to the graphical session. If the active compiled GUI is invalid, SDE attempts to use the default compiled GUI. A failed GUI switch reports an error and leaves the user in the text-mode environment.

The default virtual-terminal key bindings are retained. Switching to a TTY terminates GUI-related processes, including processes using X11, Wayland or Vulkan directly. If the compositor dies, the graphical session is terminated and control returns to a TTY.

## Application responsiveness

An unresponsive application should not bring down the entire desktop. SDE plans to display an **App Not Responding** action when an application remains at approximately 0.1 FPS for 10 seconds, allowing the user to terminate that application. Around 10 FPS is not, by itself, considered a failure.

A compositor failure is different: it ends the graphical session and triggers TTY recovery.

## Logging

SDE integrates with systemd-journald; logs can be inspected with `journalctl`. Normal logs cover startup and shutdown, compilation, extension failures, application failures, compositor crashes, TTY transitions, recovery and graphics errors.

Detailed diagnostic logging is disabled by default and can be enabled when investigating problems. Logging must not block the rendering thread.

## Build

The build system is not yet available. The intended interfaces are:

- Users: GNU Make.
- Developers: CMake, using Clang to compile native C23 code.

Once implemented, the expected user workflow will be documented here. Do not treat the commands below as available until the build system lands.

## Documentation

- [ROADMAP.md](ROADMAP.md) — planned implementation phases.
- [DEPENDENCY.md](DEPENDENCY.md) — dependency requirements and evaluation policy.

## License

SDE is distributed under the GNU General Public License, version 2.0. See [LICENSE](LICENSE).
