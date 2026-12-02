# DevilTouch

<p align="center">
  <img src="platform/ios/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="DevilTouch app icon">
</p>

<p align="center">
  <img alt="iPadOS 15+" src="https://img.shields.io/badge/iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Native ARM64" src="https://img.shields.io/badge/native-ARM64-5E5CE6">
  <a href="https://github.com/diasurgical/DevilutionX"><img alt="DevilutionX 1.5.5 source port" src="https://img.shields.io/badge/source%20port-DevilutionX%201.5.5-FF9F0A"></a>
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="DevilTouch setup in PadMint" src="https://img.shields.io/badge/PadMint-guided%20setup-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the DevilTouch Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Diablo and Hellfire on iPad through DevilutionX, rebuilt around direct touch.**
Tap where you want to go, tap what you want to fight, and keep the original
game and HUD on screen. Screen touch, Magic Keyboard, trackpad and mouse can be
alternated without changing an input mode, and an optional D-pad and action
overlay is there if you prefer it. A native Files picker imports the game
archives from a copy you legally own.

DevilTouch is a focused iPad integration for
[DevilutionX](https://github.com/diasurgical/DevilutionX), the modern source port
of the original Diablo engine. DevilutionX 1.5.5 is pinned as a submodule, and
the iPad changes live in a pinned, upstream-connected
[maintained fork](https://github.com/chrissotraidis/DevilutionX/tree/deviltouch/ios-mpqfs-release).
The renderer, game rules, pathfinding, saves and content support remain
DevilutionX. DevilTouch owns the iPad-specific edges: direct input, native
import, app identity, signing workflow and current Apple toolchain support.

> [!NOTE]
> **AI disclosure:** DevilTouch uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns DevilTouch's workflow, not the authorship of its upstream projects.

![DevilTouch running in Tristram on iPad](doc/images/deviltouch-tristram.webp)

<a id="install-on-an-ipad"></a>
## Get DevilTouch

The IPA on the [releases page](https://github.com/chrissotraidis/deviltouch/releases)
contains no game data, so no build is needed. You add your own game files in the
app. [PadMint](https://github.com/chrissotraidis/padmint) lists DevilTouch with
the same steps.

1. Download `DevilTouch-1.5.6-build7.ipa` from
   [1.5.6 Preview 3](https://github.com/chrissotraidis/deviltouch/releases/tag/v1.5.6-preview.3)
   and check it against the release's `SHA256SUMS`.
2. Install it with AltStore Classic, SideStore or Sideloadly, signed with your
   own Apple ID.
3. Open DevilTouch. When no base game archive is present, it opens the Files
   picker. Select one base archive from your own copy of Diablo:
   - `DIABDAT.MPQ`, the full original game
   - `spawn.mpq`, the shareware data archive

   For Hellfire, select any of these files you own alongside the base archive:
   `hellfire.mpq`, `hfmonk.mpq`, `hfmusic.mpq` and `hfvoice.mpq`.

DevilTouch checks recognized filenames and MPQ headers, copies canonical
lowercase files into its Files-visible Documents folder and then lets
DevilutionX perform its normal content validation. It never copies executables,
movies, manuals or unrelated installation files.

**Updating:** install the new IPA over the old one with the same signing
identity. Don't uninstall first. iPadOS removes the app's container, including
Documents, when the app itself is deleted, so back up saves and game data
through Files before deleting the app.

To build DevilTouch yourself with Xcode, see the
[build instructions](doc/BUILDING.md).

## Current status

DevilTouch **1.5.6 Preview 3** (build 7) is the current release. It shows the
game the right way up and full screen when iPadOS puts it on a TV or monitor as
an extended display. Xbox-style controllers get DevilTouch's default layout,
with Speedbook on B so A attacks. DevilTouch also answers
`padmint-deviltouch://`, so **Play** in PadMint's iPhone and iPad library opens
it. A build of this release was installed in place on an iPad Pro (iPadOS
27.2.1) on 26 November 2026, opened from PadMint over a TV and played with an
Xbox controller.

The `v1.5.5-preview.1` IPA has a minimum iOS version of 13.0. Later releases,
starting with `v1.5.5-preview.2` (build 3), and current source builds default to iOS 15.0 for Xcode 27 compatibility. Neither minimum is a claim of complete testing
across every compatible iPad.

On a physical iPad, testing has covered signing, installation, in-place
updates, first-launch import, Diablo and Hellfire detection, hero creation,
Tristram, Cathedral entry, combat, death, save loading, item pickup, direct
touch with the unobstructed original HUD, and select-then-confirm menus across
representative screens.

Still open:

- the complete physical-iPad touch, Magic Keyboard, trackpad and mouse matrix
  across the full game
- all store variants, confirmation dialogs, targeted spells and
  inventory and stash edge cases
- long-session stability, suspend and resume, thermal behavior, audio and
  120 Hz verification
- software-keyboard behavior for every text and numeric field on hardware
- modern iPadOS scene lifecycle and windowing behavior
- multiplayer, which is disabled while the single-player input experience is
  stabilized

An unsigned IPA preview is public, as described in
[Install on an iPad](#install-on-an-ipad). TestFlight, an AltStore source and
App Store distribution remain outside the verified preview route. The full
evidence and retest list is in the [playtest record](doc/PLAYTEST.md), and
release goals are in the [product requirements](doc/PRD.md).

## Frequently asked questions

<details>
<summary><strong>Is DevilTouch an emulator?</strong></summary>

No. DevilTouch is a native ARM64 iPadOS app built with CMake and Xcode from the
DevilutionX source port. It doesn't stream a desktop session or repackage a
copy of the game.

</details>

<details>
<summary><strong>Where do I find the MPQ files?</strong></summary>

Locate the installed game directory from a copy you legally own. Steam, GOG and
original-media installations may arrange their folders differently, but the
required filenames are the same. Don't commit them to this repository.

</details>

<details>
<summary><strong>How do the controls work?</strong></summary>

The screen is the primary controller. Tap the world to walk or act on a
monster, NPC, object, door, chest or item. Press and hold keeps Diablo's held
left-click behavior. Tap an inventory item to lift it, then tap the destination
slot. A two-finger tap on an item performs its context action. In menus, the
first tap moves the red selector and a second tap confirms. A mouse or trackpad
secondary click is Diablo's right-click action.

For a traditional overlay, enable **Settings → Controller → Touch Controls**.
See all [controls](doc/CONTROLS.md).

</details>

<details>
<summary><strong>The game asks for data or will not pass the splash screen</strong></summary>

Import `DIABDAT.MPQ` or `spawn.mpq` through the first-run picker. A renamed
unrelated file will fail validation. Hellfire archives are optional and do not
replace the required base archive.

</details>

<details>
<summary><strong>A red or gold silhouette appears above the INV panel</strong></summary>

That is Diablo's original low-durability warning. It appears when equipped gear
has five durability or less and disappears after the item is repaired or
replaced.

</details>

<details>
<summary><strong>I deleted the app and my data disappeared</strong></summary>

Installing a new build over the existing app preserves its container. Deleting
the app removes its sandbox, including Documents. Use Files to back up your
MPQs, saves and configuration before deletion.

</details>

## Report a problem

[Open an issue](https://github.com/chrissotraidis/deviltouch/issues) with:

1. the exact iPad model, iPadOS version and attached input hardware
2. a short reproduction path and the expected original Diablo behavior
3. whether it happens with direct touch, pointer, keyboard or the optional
   overlay
4. the app version and any useful logs

Start app-specific and uncertain issues here. A confirmed upstream issue goes
to DevilutionX only after isolating it against upstream. Never upload MPQs,
saves or signing material to issues, pull requests or build artifacts.

## Build and contribute

Development uses a Mac with a current Xcode, CMake 3.21 or newer and Git. Keep
changes small and upstream-friendly, and include a regression check against
nearby controls or menus. Before opening a change:

```sh
./scripts/check-no-proprietary-assets.sh
git diff --check
```

[Build instructions](doc/BUILDING.md) · [Source maintenance](doc/SOURCE_MAINTENANCE.md) ·
[Rebuilding from the source archive](doc/REBUILDING.md) · [Playtest record](doc/PLAYTEST.md) ·
[Product requirements](doc/PRD.md) · [Feasibility study](FEASIBILITY.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for DevilTouch and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup and installing, share how it runs on your device, and
hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/deviltouch/issues)
with your device, its OS version and the steps that led to it.

## License

DevilTouch is free of charge and non-commercial. The engine and DevilTouch
integration retain the [Sustainable Use License](LICENSE.md), including its
non-commercial distribution limits. Dependencies retain their own licenses, and
this is not a blanket license for the combined app. Modified distributions must
preserve the license, upstream notices and the prominent modification notice in
[`NOTICE.md`](NOTICE.md).

The AltStore Classic release uses MIT mpqfs in place of GPL libmpq. Its full
nested source archive and LGPL rebuild route accompany the IPA. See
[component terms](doc/RELEASE_RIGHTS.md), [release validation](doc/IPA_VALIDATION.md)
and [rebuilding](doc/REBUILDING.md).

DevilTouch builds on the work of the
[DevilutionX contributors](https://github.com/diasurgical/DevilutionX/graphs/contributors),
the original Devilution reverse-engineering community, the SDL, CMake and
Apple-platform projects, and the players testing every awkward menu, potion,
inventory slot, shop list, keyboard prompt and dungeon interaction.

## Legal

DevilTouch and DevilutionX do **not** ship Diablo or Hellfire game data. You
must supply files from a legally obtained copy. Do not upload MPQs to issues,
pull requests, build artifacts, mirrors, or release bundles.

DevilTouch is an unofficial modified distribution workflow built on
[DevilutionX](https://github.com/diasurgical/DevilutionX). It is not affiliated
with or endorsed by the DevilutionX maintainers, Blizzard Entertainment,
GOG.com, or Valve. Diablo and Hellfire are trademarks of Blizzard Entertainment.
