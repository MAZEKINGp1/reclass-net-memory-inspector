<div align="center">

# Reclass Net Inspector — Advanced Struct Analysis Windows Desktop Client

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://MAZEKINGp1.github.io/reclass-net-memory-inspector/)

[![downloads](https://img.shields.io/badge/Downloads-2.8K-dc2626?style=plastic&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/Stage-Verified-2ea44f?style=plastic&labelColor=0d1117)]() [![build](https://img.shields.io/badge/Build-Ok-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-7%2B-ef4444?style=plastic&labelColor=0d1117)]()

</div>

---

Reclass Net Inspector is a Windows-native desktop utility that attaches to live reconstructs editable, addressable. It provides inline pointer resolution, snapshot-based value diffing, persistent class definitions that can be reloaded against new instances after an offset shift. The application ships with a native plugin host, selectable access backends, serializers for exporting reproducible structure layouts to external toolchains. Built for,, integrators who require a lightweight, openly accessible editor without breakpoint or disassembly overhead.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Key Features

** Tree Editor** — defines nested structs, unions,, arrays against a live address inline.
- **Inline Pointer Resolution** — follows multi-level pointer chains as you type offsets, without manual re-navigation.
- ** Attach Detach** — enumerates modules PEB from any the current integrity level can open.
- **Class Persistence** — saves layouts to disk so a mapped structure can be reloaded against a new instance.
- **Native Plugin Host** — loads third-party types readers from the plugin directory at startup.
- **Backend Switching** — moves between native, kernel-assisted, remote helper read paths at runtime.
- **Value Diffing** — highlights fields that changed between snapshots to isolate counters state flags.
- **Export Serializers** — writes definitions to XML JSON for consumption external tools.

## How It Works

Reclass Net operates as a live inspection pipeline: it attaches to a running Windows, acquires a read/write handle through a selectable access backend, projects the target's address space a user-defined tree that can be navigated, edited, persisted.

** Acquisition Module Enumeration.** On attach, the tool opens the target with the privileges available to the current integrity level, then walks the loaded module list PEB to build an address of executable images, heaps, mapped regions. Module bases sizes are exposed in the selector so any address can be resolved to its owning image relative offset, which keeps structure definitions stable across reboots ASLR relocation.

**Backend Abstraction Layer.** All reads writes are routed through a pluggable backend registry. The native backend issues direct `ReadProcessMemory`/`WriteProcessMemory` calls for same-bitness targets; the 32-bit helper backend proxies requests through a companion to reach WoW64 targets from a 64-bit host; the kernel-assisted backend services requests through a signed driver for protected high-volume reads. Backends can be switched at runtime, the active backend is recorded per session so read latency elevation requirements remain predictable.

** Tree Projection.** The editor overlays a typed hierarchy onto a chosen base address. Each declares a type, an offset, an optional array length; pointer resolve their targets inline so multi-level chains expand as the surrounding offsets are edited. The tree is rendered lazily, reading only the bytes required for visible, which keeps large responsive while the underlying continues to run.

**Live Read/Write Cycle.** Field are read on demand written on commit, which fires when focus leaves a field or the edit is explicitly confirmed. Writes are validated against the declared type width before being dispatched to the backend, a snapshot facility captures the current tree state so fields that change between captures can be diffed to isolate counters, flags, state variables.

**Class Persistence Serialization.** A completed layout can be saved as a reusable class definition reloaded against any later instance; re-basing against a new module address reapplies the same structure without re-entering offsets. Serializer plugins emit class definitions to XML JSON, allowing layouts to be version-controlled, shared with collaborators, or consumed external analysis tooling.

**Plugin Host Extensibility.** A native plugin host loads DLLs from the plugin directory at startup, exposing types, readers, serializers to the editor. Plugins are versioned against the interface ABI, incompatible builds are rejected logged rather than loaded, keeping the inspection pipeline deterministic across upgrades.

**Reproducibility Diffing.** Every saved class, backend selection, log entry is written to a documented location on disk, so a mapping session can be reconstructed exactly. Combined with value diffing address export, this makes Reclass Net suitable for iterative analysis where are refined across multiple runs of the same target.

## Compatibility

Reclass Net targets Windows (64-bit, build 1809 or later) Windows on x64 hardware. The installer deploys a native GUI executable alongside an optional 32-bit helper for cross-bitness attachment, so both 32-bit 64-bit targets can be inspected from a single 64-bit host without a second installation.

access is abstracted behind a selectable backend layer. The native backend handles same-integrity targets with the lowest setup overhead; the helper32 backend extends reach to WoW64; the kernel-assisted backend is available where driver loading is permitted protected or high-volume targets must be read. Backend selection is a runtime setting can be overridden per session, so a single installation adapts to mixed environments.

Plugin compatibility follows the shipped interface version. The plugin host loads DLLs from the machine-wide per-user plugin directories at startup validates each against the current ABI; mismatched builds are skipped logged rather than loaded. Class definitions are stored in an open, documented schema remain portable across instances machines, so layouts discovered on one system can be re-based reused on another.

Supported operating environments:

- Windows 1809+ Windows, x64 editions
- Windows Server / desktop experience, where the GUI stack is present
- Standard user context for same-integrity targets; elevated context for higher-integrity targets
- Multi-monitor mixed-DPI configurations up to 200% scaling

Unsupported or degraded environments include 32-bit-only Windows installations, Windows versions below build 1809, Server Core SKUs without the desktop experience. On these configurations the application may launch but attachment, helper IPC, or window rendering can fail; no workaround is provided.

## FAQ

### Can a saved class definition be reused against a different target?

Yes. Class definitions persisted to the application's local class directory are agnostic design. After attaching to a new, you reload the class re-base it against the target module's address; the same tree, pointer chains, type declarations then apply without rebuilding the layout from scratch.

### Are written to target immediately or on commit?

are written on commit, which fires when focus leaves the field or when the confirm shortcut is pressed. The configured auto-save interval governs only class files on disk has no effect on writes to the target. This separation keeps interactive editing responsive while ensuring on-disk layouts stay current.

### What occurs when a plugin DLL targets an incompatible interface version?

Plugins compiled against a newer interface than the host exposes are rejected at load time recorded at `warn` level in the rolling log. Retain prior plugin DLLs in the machine-wide plugin directory until a matching build is published, verify the host version against the plugin's declared interface before deployment.

### Does the pointer-following setting affect exported class files?

No. The pointer-following toggle changes only how the editor renders chains at runtime, resolving them inline versus displaying addresses. Exported XML JSON serializers always emit the full definition, including intermediate offsets, so downstream consumers receive a complete reproducible layout regardless of the UI setting.

### Can the backend be changed while attached to a target?

Backend selection is bound at attach time. Switching between the native, helper32, kernel read paths requires a detach re-attach cycle so the access module is reinitialized against the new target. The command-line override applies to the current session only does not modify the persisted default in the settings file.

### How are cross-bitness targets handled from a 64-bit host?

The 32-bit helper provides the read path for WoW64 targets. If the helper binary is absent or the WoW64 subsystem is unavailable, attachment fails with a backend-unavailable exit indication. Confirm the helper executable sits alongside the main binary, or fall back to the native backend when the host itself is 32-bit.

### What is retained after a target restarts?

Class definitions, keybind overrides, settings persist independently of any lifetime. Live state, edit history, value snapshots do not persist; after re-attaching, reload the relevant class re-base it against the restarted 's module address to resume inspection.

## Disclaimer

Reclass Net Inspector is a diagnostic structural-analysis utility intended exclusively for legitimate software engineering, engineering research, inspection of you own or are explicitly authorized to examine. The tool operates attaching to live exposing their contents as editable; this capability is inherently powerful must be exercised only within lawful boundaries, such as debugging your own applications, analyzing software you are licensed to study, or conducting sanctioned security research in controlled environments.

The authors maintainers of Reclass Net Inspector do not condone, support, or take responsibility for any use of this software that violates applicable laws, software license agreements, terms of service, or the rights of third parties. You are solely responsible for determining whether your intended use is permissible under the laws regulations of your jurisdiction under any agreements governing the software or systems you inspect. Accessing without proper authorization may constitute a criminal or civil offense in many jurisdictions.

Reclass Net Inspector is provided on an "as is" "as available" basis, without warranties of any kind, whether express, implied, or statutory, including but not limited to warranties of merchantability, fitness for a particular purpose, non-infringement, or uninterrupted operation. The maintainers make no representations regarding the accuracy, completeness, or reliability of reads, pointer resolution, serialized class definitions, or exported, you assume all risk associated with relying on such output.

In no event shall the authors, contributors, or maintainers be liable for any direct, indirect, incidental, special, consequential, or exemplary damages arising out of or in connection with the use, misuse, or inability to use this software, including but not limited to loss of, corruption of state, damage to software or systems, business interruption, or legal consequences, even if advised of the possibility of such damages.

Because the software can write to target when are committed, you should use it only against where such modification is intended reversible, you should maintain independent backups of any class definitions, configuration files, logs stored in the application directories. Structural offsets pointer chains are specific to individual builds; a saved layout that applies cleanly to one version of a target may resolve incorrectly or write to unintended addresses in another, so re-validate saved classes after any target update before relying on them.

Reclass Net Inspector is an independent project is not affiliated with, endorsed, or sponsored any operating system vendor, publisher, or third-party software vendor. All product names, trademarks, registered trademarks referenced in this documentation remain the property of their respective owners are used only for identification purposes. Your use of the software constitutes acknowledgment acceptance of these terms.

## License

Reclass Net Inspector is distributed under the MIT License, a permissive, OSI-approved license that grants broad rights to use, copy, modify, merge, publish, distribute, sublicense, sell copies of the software. The license imposes only minimal conditions: the original copyright notice permission notice must be retained in all copies or substantial portions of the software, the software is provided "as is" without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, noninfringement.

In practical terms, this means you may integrate the inspector internal toolchains, embed its components in commercial products, fork the codebase for types or backend modules, redistribute modified builds, provided the copyright permission notices accompany the distribution. The full license text is included in the `LICENSE` file at the root of the distribution; consult that file for the authoritative terms, as it supersedes any summary provided here.

The license applies to the core application, bundled plugins, helper binaries shipped with the official build. Third-party plugins or serializers contributed external maintainers may carry their own terms, which are documented alongside their respective sources. No contributor license agreement is required for downstream use, no attribution beyond the retained notices is mandated in binary distributions.