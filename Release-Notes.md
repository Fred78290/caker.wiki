# Release Notes

## 2026-03-31 (Git log summary - snapshot)

### Added
- See commit highlights below.

### Updated
- Parameterizes build artifact paths and aligns PKG notarization logic
- Parameterizes test execution and keychain setup in the release workflow
- Excludes auxiliary workflows from release triggers
- Updates Homebrew package for envsubst installation
- Grants write permissions to the release workflow
- Refines release automation and standardizes build infrastructure
- Enhances release workflow with DMG and Sparkle appcast automation
- Removes debug print statement from plist decoding
- Integrates Sparkle for automated macOS updates and releases
- Update .github/workflows/sync-docs-from-wiki.yaml
- Fix workflow input type and script formatting
- Improve local image detection in VMBuilder
- Renamed
- rename
- Remove
- Updates package directory references for CI consistency
- Pass keychain option through build and packaging steps
- Use dynamic discussion and import CakedLib
- Make provision profile structures and methods public
- Implement wiki-to-docs synchronization system
- Update release notes for 2026-03-26
- Refactor ensurePrivilegedBootstrapFiles call
- Update Sources/caker/Model/AppState.swift
- Terminate app and alert user on privileged bootstrap failure
- Use singleton pattern for AppState and automate bootstrap file check
- Clarify error message for IPSW usage on non-ARM architectures
- Use shared constant for the caked command name
- Improve error feedback for virtual machine loading failures
- Adjust daemon launch priority to background
- Refactor service management and introduce manual daemon control
- Refactor AppState service loading and mode switching logic
- Configure window title and toolbar style for HomeView
- Add run mode status indicator to the HomeView toolbar
- Group navigation toolbar items
- Finish shell stream when closing the interactive shell
- Hide background visibility for VM status toolbar items
- Update Sources/caker/MainApp.swift
- Update Sources/caker/Helpers/Authorization.swift
- Update Sources/caker/Helpers/Authorization.swift
- Update Sources/caker/Helpers/Authorization.swift
- Refactor privileged operations to use native Authorization Services
- Implement privileged bootstrap for system paths and sudoers configuration
- Update navigation categories to remove templates and images
- Implement dynamic versioning and standardize Info.plist configuration
- Update VM display resizing to use setScreenSize
- Refactor VNC client for synchronous execution and enhanced connection features
- Implement custom dock icon support and activation policy management
- Refactor gRPC command protocols to support synchronous execution
- Refactor gRPC command protocols and client lifecycle management
- Implement shared VNC client UI and enable vnc command in cakectl
- Move VNCConnectionLogger to cakedlib
- Move AboutCaker to cakedlib as AboutApplication
- Move LabelView and WindowAccessor to cakedlib
- Move SwiftUI notification extension to cakedlib
- Consolidate CI versioning logic into cakedlib
- Move VNC view components to cakedlib and decouple from VirtualMachineDocument
- Simplify ViewSize initializers by removing argument labels
- Include screen size in VNC information and rename VncURL to VncInfos
- Refactor VM launch to separate build and start phases
- Provide fallback VM information when guest agent is unreachable
- Update CloudImageCache scheme to qcow2
- Include IP address in VM launch reply
- Convert VM launch to a streaming RPC for progress reporting
- Align 'new' status assignment in service proto
- Enhance image source validation and selection in the VM wizard
- Set explicit file permissions for PID files
- Update raw image source description to match format name
- Introduce 'new' virtual machine status for initial state handling
- Restrict VM snapshot functionality to Apple Silicon architecture
- Update network configuration retrieval to use shell execution
- Transition ARP parsing to use direct subprocess execution
- Adjust network configuration logic for macOS 26 compatibility
- Automate Grand Central update lifecycle during VM state transitions
- Unify SSH authentication logic across architectures
- Use remote URL host as identifier for image caches
- Remove unused throwing behavior from stopGrandCentralUpdate
- Lower log level for unavailable guest agent status
- Use DHCP lease for IP detection during initial VM installation
- Initialize cakeagent configuration file during service installation
- Refactor logger usage and add GCD startup log in VMRun
- Remove architecture guards for VM features
- Add IPSW and ISO caches to management handlers
- Add autoinstall option to build requests
- Remove redundant state update in VM launch error handler
- Correct typo in GrandCentralUpdater variable name
- Require foreground mode for ISO and IPSW launches
- Include ISO and IPSW caches in purge operations
- Refine scheme detection for remote ISO and IPSW images
- Remove unused schemes variable from VMBuilder
- Enhance scheme handling for OCI and remote image downloads
- Expand image source handling and support remote ISO/IPSW downloads
- Remove MainActor isolation from InteractiveShell
- Improve color handling and memory management in terminal view
- Ensure MainActor isolation and consistent lifecycle for InteractiveShell
- Sync configuration changes before saving in settings view
- Use conditional CPU count in VM configuration
- Remove unused import in VirtualMachineSettingsView
- Set black background for VNC view
- Manage VM display modes based on agent and VNC availability
- Manage interactive shell lifecycle based on agent status

### Notes
- Summary generated automatically from recent git commits on branch `snapshot`.
- Command used: `git log --no-merges --oneline -n 100 -- Sources wiki .github/workflows`.


## 2026-03-26 (Git log summary - main)

### Added
- See commit highlights below.

### Updated
- Refactor ensurePrivilegedBootstrapFiles call
- Update Sources/caker/Model/AppState.swift
- Terminate app and alert user on privileged bootstrap failure
- Use singleton pattern for AppState and automate bootstrap file check
- Clarify error message for IPSW usage on non-ARM architectures
- Use shared constant for the caked command name
- Improve error feedback for virtual machine loading failures
- Adjust daemon launch priority to background
- Refactor service management and introduce manual daemon control
- Refactor AppState service loading and mode switching logic
- Configure window title and toolbar style for HomeView
- Add run mode status indicator to the HomeView toolbar
- Group navigation toolbar items
- Finish shell stream when closing the interactive shell
- Hide background visibility for VM status toolbar items
- Update Sources/caker/MainApp.swift
- Update Sources/caker/Helpers/Authorization.swift
- Update Sources/caker/Helpers/Authorization.swift
- Update Sources/caker/Helpers/Authorization.swift
- Refactor privileged operations to use native Authorization Services

### Notes
- Summary generated automatically from recent git commits on branch `main`.
- Command used: `git log --no-merges --oneline -n 20 -- Sources wiki`.


## 2026-03-03 (Git log summary - main)

### Added
- See commit highlights below.

### Updated
- Adds helper for consistent virtual machine document creation
- Adds handler for retrieving VM infos and configuration
- Refactors agent helper creation for consistency
- Refactors command handlers to use provider instead of client
- Adds utility to instantiate agent helpers with varied inputs
- Simplifies init call syntax for data conversion
- Refactors info retrieval to support VMLocation input
- Removes runMode check when selecting gRPC client usage
- Adds option to include VM config in list output
- Adds option to include VM config in list commands
- Use display.cgSize for document view sizing
- Add Codable conformance to SupportedPlatform
- Make enum codable and remove unused conformances
- Simplifies console config to use String instead of struct
- Standardizes display size types across the application
- Refactors `InfosHandler` file structure
- Adds optional VM configuration to list requests
- Refactor config mapping and introduce public model
- Refactors VM hardware identifier storage
- Centralizes VM configuration and image source types

### Notes
- Summary generated automatically from recent git commits on branch `main`.
- Command used: `git log --no-merges --oneline -n 20 -- Sources wiki`.


## 2026-02-26 (Git log summary - main)

### Added
- Grand Central Dispatch capabilities for live VM/system status streaming (including `gcd` command and updater flow).
- gRPC methods for Grand Central dispatcher/update paths and related status stream handling.
- Additional project dependencies and test plan scaffolding.

### Updated
- Service startup/shutdown behavior refined.
- VM start command help/descriptions improved.
- CLI help request and error handling improved.
- VM/network runtime reliability improved (status updates, gRPC stability, network startup logic).
- Shell command handling improved (including safer argument quoting).

### Notes
- Summary generated from recent commits on branch `main`.
- See git history for full details: `git log --oneline`.

## 2026-02-26

### Added
- Initial wiki structure published.
- Getting Started, Architecture, Development, Troubleshooting, and FAQ pages.
- Wiki publishing script: `Scripts/publish-wiki.sh`.

### Updated
- Contribution guidance aligned to base branch `main`.
- Wording and structure polished across core wiki pages.

### Notes
- Wiki publication requires GitHub Wiki access on the target repository.
- For private repositories, use `GH_TOKEN`/`GITHUB_TOKEN` or `USE_SSH=1`.

## How to update this wiki

1. Edit pages in the local `wiki/` directory.
2. Review changes and keep navigation in sync (`Home.md` and `_Sidebar.md`).
3. (Optional) Create a dated release note entry automatically with:
	- `./Scripts/new-wiki-release-entry.sh`
	- or `./Scripts/new-wiki-release-entry.sh YYYY-MM-DD`
4. Publish with:
	- `GH_TOKEN="${GITHUB_TOKEN}" ./Scripts/publish-wiki.sh Fred78290 caker`
	- or `USE_SSH=1 ./Scripts/publish-wiki.sh Fred78290 caker`
5. Add notable documentation updates in the new dated entry.

## Entry template

Copy/paste this block for the next update:

```markdown
## YYYY-MM-DD

### Added
- ...

### Updated
- ...

### Notes
- ...
```
