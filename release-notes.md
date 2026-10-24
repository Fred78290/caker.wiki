## 2026-10-24 (Git log summary - v1.0.3849)

### Added
- See commit highlights below.

### Updated
- feat: handle asif disk format and OS metadata for applevz Multipass imports
- fix: use correct multipass setting key "local.driver"
- Trim whitespace and newlines from stdout output
- feat: support importing Multipass VMs using the applevz driver
- feat: add `compose edit` to caked and cakectl
- fix: rebuild the compose editor seed from the stored definition
- fix: disable display refit for fixed-display Windows guests
- docs: the French Windows ISO was checked
- docs: any Windows language can be installed (the image's language is used)
- feat: fixed-display Windows guests hide the display size picker and always use 1024x768
- feat: caked vnc, cakectl vnc and Caker's VNC view keep a stock-driver Windows window fixed
- feat: the VM window of a Windows guest with the stock display driver is not resizable
- feat: WINDOWS_WHQL_ONLY provisioning variable and wizard toggle (no sound, no display resizing)
- feat: list Windows guests as unavailable in the sandboxed (App Store) build
- feat: install or update the agent in a Windows guest (VMLocation.installAgent)
- chore: bump CAKEAGENT_SNAPSHOT to e0dbef5c (one display for a Windows guest)
- feat: WINDOWS_AUTOLOGON provisioning variable and wizard toggle for Windows guests
- fix: keep a Windows guest's display width a multiple of 4 in the VM view
- fix: run the Windows agent without async preemption on every x64 guest
- fix: set testIgnoreEntitlementChecks right before validate()
- fix: call the explicit setter for _testIgnoreEntitlementChecks
- docs: list the Windows provisioning variables in the command summary
- feat: install a sound driver in Windows guests
- fix: send guest audio to the host's output device
- feat: choose the Windows display buffer size (16-256 MB) in the wizard
- feat: carry windowsFrameSegmentMiB through the VirtualMachineConfiguration protocol and gRPC
- chore: bump CAKEAGENT_SNAPSHOT to 4dbfdb00 (retry and fallback for a refused display size)
- feat: ship the 32 MiB frame segment build of the Windows GPU driver
- fix: keep a Windows guest's display inside what its driver can hold
- feat: bypass VM entitlement checks in unsigned debug builds
- chore: make WindowsInstaller.doInstall internal
- feat: let the VM wizard collect and validate the Windows product key
- feat: use the WINDOWS_KEY provisioning variable as the Windows product key
- fix: Windows Server agent start: retry for 5 minutes, no asyncpreemption on 2022, agent wait with deadlines
- chore: bump CAKEAGENT_SNAPSHOT to c82445b8 (display following in the agent)
- feat: let cakeagent follow the display size instead of a PowerShell script
- fix: post WinPETerminatedNotification when the Windows installer stops
- fix: widen the VM wizard window to fit the Windows options
- fix: shut a Windows guest down through its agent instead of requestStop
- fix: start cakeagent 15 s after boot on Windows Server, retrying until it runs
- feat: add a keyboard shortcut to toggle the host cursor in the VM view
- docs: document Windows support and that the ISO name must contain windows
- docs: record the x64 GPU driver result and update the Windows docs
- feat: ship caker's patched virtio GPU driver for x64 guests too
- chore: ship the opt-in build of the Windows GPU driver
- chore: rebuild the Windows GPU driver from the reviewed upstream change
- feat: make Windows ARM64 guests follow the host's display size again
- revert: stop special-casing Windows guests for window and display sizing
- feat: install a patched virtio GPU driver in Windows ARM64 guests
- feat: give the window of a Windows guest a fixed size
- fix: don't resize the screen or window of a Windows guest
- fix: stop following host resizes in Windows guests, and fix the agent marker check
- feat: split Windows install completion from the first-boot setup step
- fix: make Windows guests follow VZVirtualMachineView resizes
- fix: patch graphics outputs in place instead of replacing the GOP in the Windows framebuffer driver
- feat: install and start the OpenSSH server in Windows guests
- feat: report Windows install progress via substep/provisioned handlers
- feat: widen ISO field and bump disk size for Windows images
- chore: use cakeagent snapshot 2fb8030a (Windows vsock listener, service support, Execute)
- fix: use NVMe for Windows block-device attachments
- feat: build the Windows EFI helpers for x64 and pick them by guest architecture
- feat: make the Windows installer architecture-neutral (arm64/amd64 guests)
- feat: install cakeagent in Windows guests, listening on vsock with the agent certificates
- feat: install the virtio-vsock (viosock) driver in Windows guests
- feat: include viostor and viorng drivers from the virtio-win ISO
- feat: disable Windows 11 ISO installation in the App Store build
- feat: load the GPU driver in WinPE and install WinFsp + virtio-fs for shared folders
- test: follow the Windows installer refactor (static computerName, os == .windows root disk)
- fix: register the WIM sources in the Xcode projects; log install progress in WinPE
- feat: edit WinPE's boot.wim in Swift instead of with wimlib
- feat: show live Windows install progress and support cancellation
- feat: add Windows as a first-class VirtualizedOS across the gRPC API
- feat: add human-readable description for VZVirtualMachine.State
- feat: install Windows 11 for ARM unattended on Virtualization.framework
- wip: Windows boot helpers (UEFI framebuffer driver, loader) and CPU features
- revert: restore the English-only Windows 11 PackerLite template
- feat: French Windows 11 ISO support in the PackerLite template
- feat: Windows 11 ISO install via PackerLite with LabConfig TPM/Secure Boot bypass
- fix: include vncURL and screenSize when rendering VM info
- chore: move App Store build artifacts under appstore/build/
- fix(caker): don't force-unwrap the selected network in HomeView's detail pane
- fix: lower min requirements for Ubuntu 26.10 Server images
- fix(ui): widen VM wizard sheet to fit content
- fix(ui): add horizontal padding to sidebar status icon
- fix(vm): always show Cancel button in wizard footer
- fix(vm): Correctly apply display scaling to VNC render layer
- refactor(vm): remove dedicated scaling logic for OCR rendering
- fix(packer): ignore IP address detection for OpenSUSE builds
- fix(vm): log provisioning task cancellation for easier debugging
- fix(packer): handle opensuse installer mode selection screen in boot command
- fix(vm): Only enable automatic display refit in normal mode
- fix(grpc): append the image name fields instead of renumbering
- fix(dhcp): allow missing hostname when parsing DHCP leases
- fix(packer): replace coordinate click with keyboard shortcut in opensuse boot command
- fix(vm): always fall back to ARP lookup regardless of network type
- fix(ui): constrain provisioned VM preview to configured display aspect ratio
- fix(packer): match SupportedPlatform against full image URL
- fix(ui): tighten spacing and field widths across VM settings detail views
- fix(ui): fix sheet sizing for editable list edit views
- fix(ui): use circular glass buttons for editable list controls

### Notes
- Summary generated automatically from recent git commits on branch `v1.0.3849`.
- Command used: `git log --no-merges --oneline -n 100 -- Sources wiki .github/workflows`.

<!-- markdownlint-disable MD033 MD024 -->

<div class="lang-fr" style="display:none" markdown="1">

# Notes de version

## 2026-08-01

### Ajouté
- **PackerLite** : avec `--autoinstall`, après toute installation depuis un `.ipsw`, `caked` pilote désormais automatiquement le Setup Assistant macOS de façon totalement non interactive — plus besoin de cliquer manuellement dans la VM ni de dépendre du binaire `packer` externe et du plugin `packer-plugin-tart`. Pour macOS, le template à utiliser est résolu dans l'ordre : `--template` explicite → détection automatique de la version macOS depuis le nom du fichier IPSW → `--macos-version` (`monterey`, `ventura`, `sonoma`, `sequoia`, `tahoe`, `goldengate`) explicite → échec avec message d'erreur explicite si rien ne correspond. Cinq templates intégrés sont fournis (`monterey`, `ventura`, `sonoma`, `sequoia`, `tahoe`) ; voir la section [PackerLite](command-summary#packerlite-fr) du résumé des commandes.
- **PackerLite pour Linux** : PackerLite pilote maintenant aussi le premier démarrage d'une VM Linux installée depuis une `.iso`, pour les distributions sans autoinstall natif (tout ce qui n'est pas Ubuntu) — nécessite `--autoinstall` **et** `--template` explicites, aucun template Linux n'étant fourni par défaut. L'assistant de création de VM de Caker.app propose désormais un sélecteur de fichier YAML de provisioning pour ces sources ISO.
- **`provision <vm>`** : nouvelle commande pour relancer le provisioning PackerLite sur une VM déjà construite qui l'a sauté au moment du build — macOS (résolution automatique depuis la version/plateforme stockée, ou `--template`) comme Linux (idem, avec les cinq templates intégrés désormais fournis pour Fedora/CentOS Stream/RHEL/openSUSE/Debian). Disponible en local (`caked provision`, avec fenêtre visible pour suivre le déroulement) et à distance via `cakectl provision` (gRPC en flux continu, comme `build`/`launch` — le contenu du template est envoyé au serveur, pas seulement son chemin).
- Nouvelles options `build`/`create`/`launch` : `--template <chemin>`, `--macos-version <version>`, `--var <clé=valeur>`.

### Notes
- Le compte créé pendant le provisioning utilise toujours les identifiants `--user`/`--password` du build — jamais une valeur déclarée dans le template — afin de garder une source de vérité unique.
- Aucun template intégré n'existe encore pour `goldengate` (macOS 27) ni pour aucune distribution Linux ; fournissez le vôtre avec `--template` dans ces cas.

## 2026-06-20 (Résumé du log Git - main)

### Ajouté
- Voir les points marquants des commits ci-dessous.

### Mis à jour
- feat: Enable macOS 27+ guest installation in App Store builds
- feat: Correct conditional compilation for VirtualInstallSPI backend
- feat: Enhance VM creation reliability and error reporting
- feat: Conditionally compile IPSW installer for arm64
- feat: Update DFU restore mode setting label
- feat: Expand tilde in build option file paths
- feat: Propagate build errors via build stream
- feat: enable virtual install backend and DFU mode for App Store builds
- fix: Ensure reliable IPSW installer cancellation in async contexts
- fix: Correct VZMacOSInstaller lifecycle for queued IPSW installs
- Potential fix for pull request finding
- Potential fix for pull request finding
- Discard unneeded import
- refactor: Reset gcdStarted state early during GrandCentral termination
- refactor: Enhance GrandCentral state management and watcher logic
- feat: Set VM status to running on external process detection
- refactor: Make DirWatcher callback non-throwing
- feat: Enhance VM directory watcher for robustness and detailed logging
- feat: Monitor VM directories in app mode
- refactor: Simplify CodableError userInfo key handling

### Notes
- Résumé généré automatiquement à partir des commits Git récents sur la branche `main`.
- Commande utilisée : `git log --no-merges --oneline -n 20 -- Sources wiki .github/workflows`.


## 2026-06-17

### Ajouté
- **Backend d'installation macOS 27 (Golden Gate)** (builds hors App Store, Apple Silicon uniquement) : Caker installe désormais les invités macOS 27 en utilisant le framework privé `AppleMobileDeviceRestore` (AMRestore) au lieu de `VZMacOSInstaller`. Cela contourne la régression de `VZMacOSInstaller` qui se bloque vers 78 % lors de l'installation d'invités macOS 27 sur un hôte macOS 26 ([utmapp/UTM#7746](https://github.com/utmapp/UTM/issues/7746)). Le nouveau chemin est sélectionné automatiquement dès que l'IPSW cible macOS 27 ou une version ultérieure, et peut être forcé sur n'importe quelle version avec la clé UserDefaults `CakerForceVirtualInstallBackend`.

### Notes
- AMRestore communique avec des démons système (`com.apple.mobile.restored`) bloqués par l'App Sandbox ; cette fonctionnalité est donc intentionnellement absente du build App Store.
- Les journaux de restauration sont écrits dans `~/Library/Application Support/Caker/VirtualInstall/Logs/`.
- Voir les pages [FAQ](faq) et [Dépannage](troubleshooting) pour les conseils de diagnostic.

## 2026-05-29

### Ajouté
- **API REST LXD** : `caked service listen --rest` active un serveur API HTTP/HTTPS compatible LXD sur `/1.0/instances`, `/1.0/networks`, `/1.0/images`, `/1.0/operations`, `/1.0/certificates`, `/1.0/identities` et `/1.0/auth-groups`. Ports par défaut : 8443 (HTTPS/mTLS), 8080 (HTTP). Modifiable avec `--rest-port`.
- **Interface Web** : `caked service listen --web-ui <path>` sert le frontend React/Vite fourni sur `/ui`. Accepte un répertoire ou une archive `.zip`.
- **Commande `caked convert`** : convertit des images disque QCOW2 ou VMDK au format raw grâce à une implémentation pure Swift (aucun outil externe requis). Options : `--source-format qcow2` (par défaut) ou `--source-format vmdk`.
- **Commande `cakectl vnc`** : ouvre une fenêtre de client VNC native connectée à l'affichage d'une VM en cours d'exécution. Établit automatiquement un tunnel de connexion VNC via `caked`.
- Support du script de build **Ubuntu 26.04 (Resolute Rhino)** mis à jour.

### Mis à jour
- Renforcement de la gestion des certificats TLS : suppression du force-unwrap, certificat CA mTLS requis pour le contournement par mot de passe.
- Les identifiants d'authentification de base sont désormais stockés en mémoire (plus écrits dans `sessionStorage`).
- Vue « À propos » mise à jour pour refléter les capacités de contrôle à distance (CLI, GUI et API Web).

### Notes
- L'API REST est compatible LXD ; les clients et outils LXD existants peuvent se connecter directement à `caked`.
- Le proxy de développement de l'interface Web (`VITE_API_TARGET`) pointe par défaut vers `http://127.0.0.1:8080`.

## 2026-03-26 (Résumé du log Git - main)

### Ajouté
- Voir les points marquants des commits ci-dessous.

### Mis à jour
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
- Résumé généré automatiquement à partir des commits Git récents sur la branche `main`.
- Commande utilisée : `git log --no-merges --oneline -n 20 -- Sources wiki`.


## 2026-03-03 (Résumé du log Git - main)

### Ajouté
- Voir les points marquants des commits ci-dessous.

### Mis à jour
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
- Résumé généré automatiquement à partir des commits Git récents sur la branche `main`.
- Commande utilisée : `git log --no-merges --oneline -n 20 -- Sources wiki`.


## 2026-02-26 (Résumé du log Git - main)

### Ajouté
- Capacités Grand Central Dispatch pour le streaming en direct de l'état des VM/du système (incluant la commande `gcd` et le flux de mise à jour).
- Méthodes gRPC pour le dispatcher Grand Central/les chemins de mise à jour et la gestion associée des flux de statut.
- Dépendances de projet supplémentaires et échafaudage de plan de tests.

### Mis à jour
- Comportement de démarrage/arrêt du service affiné.
- Aide/descriptions de la commande de démarrage de VM améliorées.
- Gestion des demandes d'aide CLI et des erreurs améliorée.
- Fiabilité d'exécution des VM/réseau améliorée (mises à jour de statut, stabilité gRPC, logique de démarrage réseau).
- Gestion des commandes shell améliorée (y compris un échappement plus sûr des arguments).

### Notes
- Résumé généré à partir des commits récents sur la branche `main`.
- Voir l'historique Git pour tous les détails : `git log --oneline`.

## 2026-02-26

### Ajouté
- Structure initiale du wiki publiée.
- Pages Démarrage, Architecture, Développement, Dépannage et FAQ.
- Script de publication du wiki : `Scripts/publish-wiki.sh`.

### Mis à jour
- Consignes de contribution alignées sur la branche de base `main`.
- Formulation et structure améliorées sur les principales pages du wiki.

### Notes
- La publication du wiki nécessite l'accès au wiki GitHub sur le dépôt cible.
- Pour les dépôts privés, utilisez `GH_TOKEN`/`GITHUB_TOKEN` ou `USE_SSH=1`.

## Comment mettre à jour ce wiki

1. Modifiez les pages dans le répertoire local `wiki/`.
2. Passez en revue les modifications et gardez la navigation synchronisée (`Home.md` et `_Sidebar.md`).
3. (Optionnel) Créez automatiquement une entrée de notes de version datée avec :
	- `./Scripts/new-wiki-release-entry.sh`
	- ou `./Scripts/new-wiki-release-entry.sh YYYY-MM-DD`
4. Publiez avec :
	- `GH_TOKEN="${GITHUB_TOKEN}" ./Scripts/publish-wiki.sh Fred78290 caker`
	- ou `USE_SSH=1 ./Scripts/publish-wiki.sh Fred78290 caker`
5. Ajoutez les mises à jour de documentation notables dans la nouvelle entrée datée.

## Modèle d'entrée

Copiez/collez ce bloc pour la prochaine mise à jour :

```markdown
## YYYY-MM-DD

### Ajouté
- ...

### Mis à jour
- ...

### Notes
- ...
```

</div>

<div class="lang-en" style="display:block" markdown="1">

# Release Notes

## 2026-08-01

### Added
- **PackerLite**: with `--autoinstall`, after any `.ipsw`-based build, `caked` now automatically drives macOS's Setup Assistant completely unattended — no more manually clicking through the VM, and no dependency on the external `packer` binary or the `packer-plugin-tart` plugin. For macOS, the template to use is resolved in order: an explicit `--template` → macOS version auto-detected from the IPSW filename → an explicit `--macos-version` (`monterey`, `ventura`, `sonoma`, `sequoia`, `tahoe`, `goldengate`) → failure with a clear error message if nothing matches. Five built-in templates ship out of the box (`monterey`, `ventura`, `sonoma`, `sequoia`, `tahoe`); see the [PackerLite](command-summary#packerlite) section of the command summary.
- **PackerLite for Linux**: PackerLite now also drives the first boot of a Linux VM installed from an `.iso`, for distros without native autoinstall (anything other than Ubuntu) — requires both `--autoinstall` and an explicit `--template`, since no Linux template ships built in. Caker.app's VM creation wizard now offers a provisioning YAML file picker for these ISO sources.
- **`provision <vm>`**: new command to re-run PackerLite provisioning against an already-built VM that skipped it at build time — macOS (auto-resolves from the stored version, or `--template`) as well as Linux (same, now with five built-in templates shipping for Fedora/CentOS Stream/RHEL/openSUSE/Debian). Available both locally (`caked provision`, with a visible window so you can watch it run) and remotely via `cakectl provision` (streaming gRPC, like `build`/`launch` — the template's content, not just its path, is sent to the server).
- New `build`/`create`/`launch` options: `--template <path>`, `--macos-version <version>`, `--var <key=value>`.

### Notes
- The account provisioning creates always uses the build's `--user`/`--password` credentials — never a template-declared value — keeping a single source of truth.
- There is no built-in template yet for `goldengate` (macOS 27) or for any Linux distro; provide your own with `--template` in those cases.

## 2026-06-20 (Git log summary - main)

### Added
- See commit highlights below.

### Updated
- feat: Enable macOS 27+ guest installation in App Store builds
- feat: Correct conditional compilation for VirtualInstallSPI backend
- feat: Enhance VM creation reliability and error reporting
- feat: Conditionally compile IPSW installer for arm64
- feat: Update DFU restore mode setting label
- feat: Expand tilde in build option file paths
- feat: Propagate build errors via build stream
- feat: enable virtual install backend and DFU mode for App Store builds
- fix: Ensure reliable IPSW installer cancellation in async contexts
- fix: Correct VZMacOSInstaller lifecycle for queued IPSW installs
- Potential fix for pull request finding
- Potential fix for pull request finding
- Discard uneeded import
- refactor: Reset gcdStarted state early during GrandCentral termination
- refactor: Enhance GrandCentral state management and watcher logic
- feat: Set VM status to running on external process detection
- refactor: Make DirWatcher callback non-throwing
- feat: Enhance VM directory watcher for robustness and detailed logging
- feat: Monitor VM directories in app mode
- refactor: Simplify CodableError userInfo key handling

### Notes
- Summary generated automatically from recent git commits on branch `main`.
- Command used: `git log --no-merges --oneline -n 20 -- Sources wiki .github/workflows`.


## 2026-06-17

### Added
- **macOS 27 (Golden Gate) installation backend** (non-App Store builds, Apple Silicon only): Caker now installs macOS 27 guests using the private `AppleMobileDeviceRestore` (AMRestore) framework instead of `VZMacOSInstaller`. This works around the `VZMacOSInstaller` regression that stalls at ~78% when installing macOS 27 guests on a macOS 26 host ([utmapp/UTM#7746](https://github.com/utmapp/UTM/issues/7746)). The new path is selected automatically whenever the IPSW targets macOS 27 or later, and can be force-enabled on any version with the `CakerForceVirtualInstallBackend` UserDefaults key.

### Notes
- AMRestore talks to system daemons (`com.apple.mobile.restored`) that are blocked by the App Sandbox, so this feature is intentionally absent from the App Store build.
- Restore logs are written to `~/Library/Application Support/Caker/VirtualInstall/Logs/`.
- See the [FAQ](faq) and [Troubleshooting](troubleshooting) pages for diagnosis guidance.

## 2026-05-29

### Added
- **LXD REST API**: `caked service listen --rest` enables an LXD-compatible HTTP/HTTPS API server at `/1.0/instances`, `/1.0/networks`, `/1.0/images`, `/1.0/operations`, `/1.0/certificates`, `/1.0/identities`, and `/1.0/auth-groups`. Default ports: 8443 (HTTPS/mTLS), 8080 (HTTP). Override with `--rest-port`.
- **Web UI**: `caked service listen --web-ui <path>` serves the bundled React/Vite frontend at `/ui`. Accepts a directory or a `.zip` archive.
- **`caked convert` command**: converts QCOW2 or VMDK disk images to raw format using a pure-Swift implementation (no external tools required). Flags: `--source-format qcow2` (default) or `--source-format vmdk`.
- **`cakectl vnc` command**: opens a native VNC client window connected to a running VM's display. Automatically tunnels the VNC connection through `caked`.
- **Ubuntu 26.04 (Resolute Rhino)** build script support updated.

### Updated
- TLS certificate handling hardened: force-unwrap removed, mTLS CA certificate required for password bypass.
- Basic Auth credential moved to in-memory storage (no longer written to `sessionStorage`).
- `About` view updated to reflect remote control (CLI, GUI, and Web API) capabilities.

### Notes
- The REST API is LXD-compatible; existing LXD clients and tooling can connect directly to `caked`.
- The Web UI development proxy (`VITE_API_TARGET`) defaults to `http://127.0.0.1:8080`.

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

</div>
