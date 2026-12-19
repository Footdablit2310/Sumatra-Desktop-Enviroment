# Dependency Policy

SDE is intended to have a small, actively maintained dependency stack. A dependency must solve a real problem, fit the architecture, and be compatible with the project's GNU GPL version 2.0 license.

This document distinguishes planned platform requirements from libraries that have not yet been selected. Listing a tool or system interface here does not mean that an implementation or version has already been pinned.

## Project implementation constraints

- **Language:** C23. C++ is not part of the project.
- **Compiler:** LLVM Clang.
- **C library:** glibc.
- **Build:** CMake is the canonical build configuration; GNU Make is the user-facing build interface.
- **Configuration processing:** GAWK, with the shared parser `json_awk.awk`.
- **Graphics:** Vulkan is mandatory for final visible desktop composition.
- **Input:** SDE handles libinput directly.
- **Display protocols:** Wayland clients and X11 clients through XWayland.
- **Logging:** systemd-journald integration.

## Planned requirements

| Component | Requirement | Purpose |
|---|---|---|
| C compiler | LLVM Clang with C23 support | Compile native SDE code |
| C library | glibc | Linux userspace runtime |
| Build configuration | CMake | Canonical build graph and configuration |
| User build interface | GNU Make | Familiar user-facing build commands |
| Graphics API | Vulkan 1.4-capable runtime | Final visible desktop composition |
| Input | libinput | Input device event handling |
| Client protocols | Wayland and XWayland | Native Wayland and legacy X11 applications |
| Configuration tooling | GAWK | JSON configuration processing |
| Logging | systemd-journald | System and diagnostic logs |

The project targets the Vulkan 1.4.335 development/tooling baseline. This number must not be confused with a driver's reported Vulkan API version: the runtime device must advertise support for the required Vulkan API level. Exact SDK, headers and driver checks will be pinned in the build and platform documentation once the implementation is established.

## Dependency selection rules

Every proposed external dependency must pass these checks:

1. **Active maintenance:** The project must have credible ongoing maintenance, with a usable release and issue/security response process.
2. **License compatibility:** The exact version and all required transitive dependencies must be compatible with GPL-2.0 distribution. GPL-3.0-only dependencies are not acceptable for this GPL-2.0 project.
3. **C compatibility:** It must integrate with the C23 codebase without requiring C++ source, wrappers or a mandatory C++ runtime.
4. **Small scope:** Prefer a focused library over a framework that brings unrelated systems.
5. **No duplication:** Do not add a library when SDE already provides the required functionality.
6. **Performance:** Evaluate runtime cost, memory use, startup cost, allocation behavior and impact on frame latency.
7. **Security and correctness:** Prefer well-tested implementations with clear error handling and a reasonable security history.
8. **Portability within the target:** It must work with the intended Linux/glibc and Clang environment.

A dependency should be rejected if it fails a hard requirement. If two candidates meet the requirements, prefer the smaller and more maintainable option, based on evidence rather than size alone.

## Runtime versus development dependencies

Keep build-time tools separate from runtime requirements.

- Clang, CMake and GNU Make are build/development tools; they are not required merely to run an already-built SDE installation.
- GAWK is required by planned configuration and extension-processing workflows unless those responsibilities are later compiled into a standalone component.
- Vulkan-capable graphics drivers and the required Linux session interfaces are runtime platform requirements.
- XWayland is needed for X11 application compatibility, but not for native Wayland-only sessions.
- Diagnostic and testing tools should not become runtime dependencies unless there is a concrete reason.

The final packaging work must document which packages are mandatory, optional, build-only or needed only for X11 compatibility.

## Graphics and rendering

Vulkan is the required API for final visible desktop composition. Applications are not restricted to Vulkan; they may use other graphics APIs through the supported client/display stack. OpenGL may be used for appropriate off-screen workloads.

GPU shaders and compiled GUI resources are different artifacts. SPIR-V is shader intermediate representation, not a complete GUI bundle. The compiled GUI format will be designed around efficient loading and GPU resource preparation; a filename extension does not itself optimize data for a GPU or reduce SSD wear.

## SVG

GUI icons and vector assets use SVG. The parser and rendering pipeline must be evaluated separately:

- Parsing and asset preparation should happen outside the real-time presentation loop.
- Prepared geometry and resources should be reusable.
- Curve and path processing should use efficient algorithms that meet visual quality requirements.
- Any external SVG library must pass the same maintenance, C compatibility and license checks.

No external SVG library is mandated at this stage. The project should not claim complete SVG specification support until that support has been implemented and tested.

## Internal utilities

The shared GAWK JSON parser is `json_awk.awk`. It is an internal project component, not an external dependency. It should be reused instead of creating separate JSON parsers for individual modules.

## Dependency inventory

Before a dependency is adopted, record:

- Name and upstream project.
- Exact version or version range.
- License of the dependency and relevant transitive dependencies.
- Whether it is build-time, runtime, optional or test-only.
- Which SDE component uses it.
- Maintenance and security review.
- Reason the functionality is not implemented internally.

The inventory should be updated whenever dependencies are added, removed or replaced.
