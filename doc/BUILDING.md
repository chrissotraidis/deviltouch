# Building DevilTouch

These are the developer build steps. Players can install the published IPA as
described in the [README](../README.md#install-on-an-ipad). To rebuild from a
release's complete source archive or replace its LGPL libraries, see
[REBUILDING.md](REBUILDING.md).

## What you need

- A Mac with a current Xcode installation
- CMake 3.21 or newer and Git
- An Apple ID configured for development signing in Xcode
- A paired iPad with Developer Mode enabled
- `DIABDAT.MPQ` from a legally obtained copy of Diablo. Hellfire files are optional

The earlier pre-release baseline was verified with an Apple silicon Mac, Xcode 26.6, an iPad Pro 12.9-inch (6th generation), and iPadOS 26.5.2.

## 1. Clone everything

```sh
git clone --recurse-submodules https://github.com/chrissotraidis/deviltouch.git
cd deviltouch
```

If you already cloned without submodules:

```sh
git submodule update --init --recursive
```

## 2. Prepare the iPad

1. Open **Xcode → Settings → Accounts** and sign in with your Apple ID.
2. Connect and trust the iPad, then enable **Settings → Privacy & Security → Developer Mode** on the device.
3. Keep the iPad connected, unlocked, and visible to Xcode.

## 3. Build, sign, install, and launch

Use the 10-character team identifier associated with your Apple Development signing identity:

```sh
DEVELOPMENT_TEAM=YOURTEAMID ./scripts/run-ios-device.sh
```

The script configures the pinned engine, verifies the maintained engine pin and prepares two compiler-only dependency fixes, builds a Release ARM64 app, asks Xcode to provision it, verifies the signature, finds the paired iPad, installs the app, and launches it.

If more than one iPad is connected, select one explicitly:

```sh
DEVELOPMENT_TEAM=YOURTEAMID \
DEVICE_ID=YOUR-COREDEVICE-IDENTIFIER \
./scripts/run-ios-device.sh
```

> [!NOTE]
> A free Apple Personal Team can sign apps for your own devices, but Apple applies a short provisioning lifetime and a three-development-app device limit. A paid Apple Developer Program membership removes those free-team restrictions. Neither option makes DevilTouch an App Store build.

## 4. Import your game on first launch

The app opens the Files picker on first launch, as described in the
[README](../README.md#install-on-an-ipad). In-place development updates preserve
the app's Documents container. Back up saves and game data through Files before
deleting the app. iPadOS removes the app container when the app itself is deleted.

`ref/`, build output, and proprietary archive formats are deliberately excluded from Git.

## Run in Simulator

Simulator is the fastest way to inspect the build and contribute to the project. It does not replace physical touch, signing, performance, or lifecycle testing.

```sh
git clone --recurse-submodules https://github.com/chrissotraidis/deviltouch.git
cd deviltouch
./scripts/run-ios-simulator.sh /path/to/your/Diablo
```

If you keep a local Steam export in this repository's ignored `ref/Diablo` directory:

```sh
./scripts/run-ios-simulator.sh ref/Diablo
```

The runner builds the app, boots or reuses an iPad Simulator, installs recognized MPQs into that app's Documents container, and launches in landscape. If Simulator remains portrait, rotate it once from the Simulator toolbar.

For real pointer and keyboard testing in Simulator:

- Enable **I/O → Input → Send Pointer to Device** for native mouse/trackpad buttons and wheel events.
- Enable **I/O → Keyboard → Connect Hardware Keyboard** for keyboard shortcuts and text entry.

Without pointer forwarding, Simulator converts every host click, including a host right-click, into a one-finger screen tap. That is a Simulator limitation, not a valid secondary-click test.

## How it is built

DevilTouch is intentionally a thin integration layer. The renderer, game rules, pathfinding, saves, and content support remain DevilutionX. DevilTouch owns the iPad-specific edges: direct input, native import, app identity, signing workflow, and current-Apple-toolchain compatibility. The device build is a thin Mach-O ARM64 iPadOS app produced with CMake and Xcode.

```mermaid
flowchart LR
    U["Pinned DevilutionX 1.5.5"] --> P["Maintained iPad source commits"]
    N["Native Objective-C Files import"] --> X["CMake and Xcode workflow"]
    P --> X
    X --> A["Native ARM64 iPadOS app"]
    D["Your legally owned MPQs"] --> F["iPad Files picker"]
    F --> A
```

The upstream base remains DevilutionX `7223eeac9e8274fbf665b4de86fda26d3b22c52f` (1.5.5). The selected maintained commit is `2af20470c28c1632f6e3b7963d5935063f9d3956`, recorded in the gitlink and [`sources.lock.json`](../sources.lock.json). Engine changes are ordinary commits retaining upstream history. See [source maintenance](SOURCE_MAINTENANCE.md) for exact pins, the unchanged upstream base, historical patch mapping, source archives and rollback.

| Path | Purpose |
|---|---|
| [`upstream/DevilutionX`](../upstream/DevilutionX) | Pinned upstream-connected maintained engine submodule |
| [`patches/ios`](../patches/ios) | Historical engine patches, with no production replay |
| [`patches/dependencies`](../patches/dependencies) | Narrow Xcode 26 compatibility fixes for pinned dependencies |
| [`platform/ios`](../platform/ios) | Native document picker, copy progress, validation bridge, and app icon |
| [`scripts`](../scripts) | Reproducible configure, build, import, install, launch, and asset-safety commands |
| [`doc/PLAYTEST.md`](PLAYTEST.md) | Evidence ledger for verified behavior and remaining physical-device gates |
| [`doc/PRD.md`](PRD.md) | Product goals, constraints, acceptance loop, and roadmap |
| [`FEASIBILITY.md`](../FEASIBILITY.md) | Original technical, legal, and distribution feasibility study |

## Developer commands

```sh
# Configure or build
./scripts/configure-ios-simulator.sh
./scripts/build-ios-simulator.sh
./scripts/configure-ios-device.sh
./scripts/build-ios-device.sh

# Import owned data into a booted Simulator
./scripts/import-game-data.sh /path/to/your/Diablo

# Verify no proprietary archives are tracked
./scripts/check-no-proprietary-assets.sh
```

Generated apps are written to:

```text
build/ios-simulator/Release-iphonesimulator/devilutionx.app
build/ios-device/Release-iphoneos/devilutionx.app
```

The device builder produces an unsigned ARM64 app when `DEVELOPMENT_TEAM` is omitted, which is useful for compile verification. Supplying a team enables Xcode-managed signing and an installable development build.

## Earlier physical-iPad baseline evidence

- Native ARM64 Simulator and physical-iPad compilation
- Xcode-managed development signing, strict signature verification, installation, and launch
- In-place update with the same Documents container and retained configuration/game data
- First-launch native Files import with filename, MPQ-header, and engine content validation
- Diablo and Hellfire detection, hero creation, Tristram, Cathedral entry, combat, death, save loading, and item pickup
- Direct touch as the default with the unobstructed original HUD
- Menu select-then-confirm behavior across representative front-end, settings, pause, NPC, shop, and death screens
- Simulator keyboard text entry and core hardware-keyboard shortcuts
- A no-proprietary-assets guard for tracked repository content

The complete, continuously updated evidence and retest list lives in [PLAYTEST.md](PLAYTEST.md).

## Troubleshooting

<details>
<summary><strong>The build says CMake or Xcode command-line tools are missing</strong></summary>

Confirm both tools are available:

```sh
xcode-select -p
cmake --version
```

Launch Xcode once to complete its first-run setup. Install CMake from [cmake.org](https://cmake.org/download/) or with your preferred package manager.

</details>

<details>
<summary><strong>No paired iPad was found</strong></summary>

Connect the iPad, unlock it, accept the trust prompt, enable Developer Mode, and confirm it appears under **Xcode → Window → Devices and Simulators**. If several iPads are connected, pass the intended CoreDevice identifier through `DEVICE_ID`.

</details>

<details>
<summary><strong>Signing or provisioning failed</strong></summary>

Verify that Xcode is signed into the intended Apple ID and that `DEVELOPMENT_TEAM` is the matching 10-character team ID. Free Personal Teams are limited to three active development apps per device. Remove an unneeded development app if that limit has been reached.

</details>

<details>
<summary><strong>Right-click acts like a normal tap in Simulator</strong></summary>

Enable **I/O → Input → Send Pointer to Device**. Without it, Simulator synthesizes touch input and does not deliver a real secondary mouse button to the app.

</details>
