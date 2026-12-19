# SDE Roadmap

This roadmap describes the intended development order for Sumatra Desktop Environment (SDE). It is a plan, not a statement that these features are already implemented. Phases may be split into smaller milestones as interfaces and implementation details become concrete.

## Phase 0 — Architecture and project foundation

- [ ] Document project goals, system boundaries and dependency policy.
- [ ] Establish the C23/Clang toolchain and canonical CMake build.
- [ ] Add the GNU Make user-facing build interface.
- [ ] Define shared naming, error-reporting and logging conventions.
- [ ] Establish a small test and validation strategy.
- [ ] Define module boundaries and stable interfaces before adding large subsystems.

## Phase 1 — Core utilities and configuration

- [ ] Implement the reusable GAWK JSON parser, `json_awk.awk`.
- [ ] Support nested objects and arrays, strings and escapes, numbers, booleans and null.
- [ ] Provide clear errors for malformed JSON and invalid configuration.
- [ ] Define configuration validation and reload behavior.
- [ ] Integrate normal and diagnostic logging with systemd-journald.

## Phase 2 — Session and recovery foundation

- [ ] Implement TTY-based session startup and shutdown.
- [ ] Implement `de_switch_to_gui` and the TTY-to-GUI transition.
- [ ] Preserve default virtual-terminal key bindings.
- [ ] Implement cleanup of GUI-related processes during TTY transitions.
- [ ] Define compositor-failure handling and recovery behavior.
- [ ] Verify the active compiled GUI before launching it and use the protected default build when the active build is invalid.

## Phase 3 — Display, input and compositor

- [ ] Implement display discovery and output configuration.
- [ ] Integrate libinput directly.
- [ ] Implement the compositor's core window and surface lifecycle.
- [ ] Support native Wayland clients.
- [ ] Add XWayland support for X11 applications.
- [ ] Define client buffer import, synchronization and fallback behavior.
- [ ] Implement Vulkan-based final visible desktop composition.
- [ ] Profile frame pacing, latency and resource management.

## Phase 4 — Renderer and GUI foundations

- [ ] Establish the Vulkan renderer and required runtime capability checks.
- [ ] Implement the 1080p internal GUI rendering target and display upscaling.
- [ ] Keep text rendering sharp at native display resolution.
- [ ] Establish the SVG parsing and preparation pipeline.
- [ ] Define the compiled GUI bundle format and separate GPU/rendering data from CPU/I/O/action data.
- [ ] Ensure preparation and parsing do not add avoidable work to the presentation loop.

## Phase 5 — Desktop manager GUI

- [ ] Implement configurable buttons, layouts, themes, icons and actions.
- [ ] Support user-defined GUI customization without requiring a full SDE rebuild.
- [ ] Implement application mode and system mode.
- [ ] Read the switch-key configuration from `/etc/desktop_manager_gui/switchkeys.keys`.
- [ ] Support both a single key and a two-key combination.
- [ ] Define and implement key press/release transition semantics.

## Phase 6 — Extension compilation

- [ ] Define and validate `/etc/desktop_manager_gui/extensions.json`.
- [ ] Implement extension input handling for shell scripts, GAWK scripts and C source.
- [ ] Respect filesystem permissions when reading, executing and compiling extension inputs.
- [ ] Resolve extension dependencies and detect dependency cycles.
- [ ] Implement priority ordering and deterministic conflict resolution.
- [ ] Compile independent extensions in parallel while respecting dependencies.
- [ ] Implement `de_precompile` using tmpfs for intermediate work.
- [ ] Compile CPU and GPU outputs separately and validate both before activation.
- [ ] Preserve the active GUI and snapshots when compilation fails.

## Phase 7 — Snapshots and safe updates

- [ ] Implement GUI snapshot creation and retention.
- [ ] Add the `agressive-snapshots` configuration option.
- [ ] Verify the configured retention behavior:
  - Default: keep only the default snapshot.
  - `true` or `-1`: keep every edit.
  - A numeric count: keep the default snapshot, that many retained snapshots, and the active snapshot.
  - `false` and `0`: use the default behavior.
- [ ] Ensure snapshot cleanup happens only after a successful compilation and activation.

## Phase 8 — Application supervision and diagnostics

- [ ] Monitor application responsiveness without letting a slow application stall the compositor.
- [ ] Show **App Not Responding** after approximately 0.1 FPS is sustained for 10 seconds.
- [ ] Allow the user to terminate an unresponsive application.
- [ ] Distinguish application failures from compositor failures.
- [ ] Add opt-in detailed diagnostics for frame timing, input dispatch, IPC, configuration, extension compilation, Vulkan resources and process lifecycle.

## Phase 9 — Integration, performance and release readiness

- [ ] Test Wayland and XWayland application compatibility.
- [ ] Test TTY transitions, compositor crashes and GUI recovery.
- [ ] Test malformed configuration and failed extension builds.
- [ ] Profile CPU usage, GPU usage, memory, frame pacing and input latency.
- [ ] Remove redundant work and optimize measured bottlenecks.
- [ ] Document installation, configuration, troubleshooting and recovery.
- [ ] Define release criteria and supported platform requirements.

## Roadmap principles

- Keep each subsystem independently understandable and maintainable.
- Prefer measurable performance improvements over speculative micro-optimizations.
- Do not add a dependency unless it is actively maintained, license-compatible and clearly useful.
- Do not silently substitute defaults when configuration is invalid.
- Never replace a working GUI build with a failed or unvalidated build.
