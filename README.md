<p align="center"><img src="docs/logo.png" alt="Adanos Engine logo" width="200"></p>

# Adanos Engine for Gothic 3

[![Latest release](https://img.shields.io/github/v/release/RealBercik/Adanos-Engine-for-Gothic-3?label=download)](https://github.com/RealBercik/Adanos-Engine-for-Gothic-3/releases/latest)
[![Nexus Mods](https://img.shields.io/badge/Nexus%20Mods-Adanos-d98f40)](https://www.nexusmods.com/gothic3/mods/120)
![Platform: Windows x64](https://img.shields.io/badge/platform-Windows%20x64-0078d4)
![Direct3D 12](https://img.shields.io/badge/graphics-Direct3D%2012-107c10)

![A lighthouse at dusk](docs/screenshots/lighthouse-dusk.jpg)

Adanos is a native 64-bit engine for Gothic 3, built from the ground up on Direct3D 12. It reads
your existing copy of the game to run the original world, quests and gameplay from start to
finish. It does not load the original DLLs or ship with any game assets.

The goal is the original game, faithfully reproduced on modern systems: the same world, rules and
feel. Achieving that is a balancing act, hence the name. Where exact parity would only reproduce
the technical limits of a 2006 engine, Adanos replaces them with modern equivalents.

This is not a renderer wrapper like the fantastic DX11 projects for Gothic 1 and 2, where the game
logic still runs on the original code. By completely replacing the original Genome engine,
Adanos drops its legacy limitations entirely.

As this is the first public release, please [report](#reporting-a-bug) any bugs, missing content
or unexpected behaviour.

This repository holds the releases, the changelog and bug reports. The engine's source code is
private.

## Contents

- [Main features](#main-features)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [Controls and settings](#controls-and-settings)
- [Mods](#mods)
- [Troubleshooting](#troubleshooting)
- [Reporting a bug](#reporting-a-bug)
- [Shout-outs](#shout-outs)
- [Licence and legal](#licence-and-legal)

## Main features

- A fully native, GPU-driven modern DX12 renderer built specifically for Gothic 3.
- Modern lighting, weather, water, shadows and global illumination, with optional ray tracing.
- Overhauled performance, with smooth, stable frame pacing.
- The whole world in one space, with no loading screens between regions.
- Original gameplay: NPC routines, combat, magic, dialogue with lip sync, quests, trade and
  crafting.
- A livelier world: mills turn, banners sway in the wind, and NPCs look at you and blink.
- Vastly improved NPC navigation, including followers.
- A huge number of new or improved effects, bug fixes and quality-of-life updates.
- The latest FSR (with frame generation), DLSS (with frame generation), XeSS and HDR10 support.
- Modern monitor resolution and aspect ratio support, including 21:9 ultra-wide.
- Quick save, quick load and autosaves, and an in-game importer for original saves.
- Support for all original languages, including mixing audio and text languages.
- Basic support for controllers (experimental for now).
- And much more! The [changelog](CHANGELOG.md) lists what each version changed.

## Screenshots

<table>
  <tr>
    <td><img src="docs/screenshots/forest-path.jpg" alt="The hero on a forest path at sunrise"></td>
    <td><img src="docs/screenshots/stone-bridge.jpg" alt="A stone bridge below a waterfall and a ruined fort"></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/lake-village.jpg" alt="A lakeside village under willows"></td>
    <td><img src="docs/screenshots/coastal-town.jpg" alt="A walled town on the coast, with chimney smoke"></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/palm-beach.jpg" alt="A sandy beach between palm trees"></td>
    <td><img src="docs/screenshots/desert-town.jpg" alt="A desert town in the evening"></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/desert-palms.jpg" alt="Palms on the dunes against a low sun"></td>
    <td><img src="docs/screenshots/highlands.jpg" alt="Green highlands above the sea"></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/cave.jpg" alt="The hero in a green-lit cave"></td>
    <td><img src="docs/screenshots/lava-cave.jpg" alt="A cave of glowing lava"></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/stone-hall.jpg" alt="A torch-lit stone hall in a cave"></td>
    <td><img src="docs/screenshots/arena-gate.jpg" alt="An orc in a stone gateway"></td>
  </tr>
</table>

## Installation

**Requirements:**

- Gothic 3 (Steam, GOG or boxed), updated to **Community Patch 1.75.14**.
- Windows 10 or 11, 64-bit.
- A DX12 graphics card (DXR 1.1 for ray tracing).
- 16 GB of RAM.

**To install:**

1. Install Gothic 3 with Community Patch 1.75.14.
2. Download `Adanos-<version>-<commit>.7z` from the
   [latest release](https://github.com/RealBercik/Adanos-Engine-for-Gothic-3/releases/latest) or
   from [Nexus Mods](https://www.nexusmods.com/gothic3/mods/120) (both carry the same file), and
   extract it anywhere on your machine. Windows 11 opens `.7z` files itself; on Windows 10 use
   [7-Zip](https://www.7-zip.org).
3. Run `Install-Extras.cmd` to add FFmpeg for the game's videos (without it, they will not play)
   and NVIDIA DLSS and Intel XeSS. These are proprietary files that I cannot distribute. The
   script asks which ones you want to download; I recommend all of them.
4. Run `adanos.exe`. It finds your Gothic 3 install (Steam, GOG or boxed) by itself, and asks for
   the folder if it can't. Please choose the game's root folder.
5. Enjoy!

**Updating:** extract the new version over the old one, or into a new folder. Settings and saves
are kept in `Documents\Adanos`, not in the Adanos folder.

## Controls and settings

The original Gothic 3 controls apply. Options > Controls rebinds them and sets the camera style
and the controller. F5 quick saves, F9 quick loads, F12 takes a screenshot, and Esc opens the game
menu. Graphics presets, upscaling, ray tracing and HDR are on the in-game Options pages, and
autosaves are under Options > Game.

The Community Patch's **Alternative Balancing** is chosen on the title menu before a new game, as
in the original.

**Marvin mode** is the original's test mode: the debug keys, a free camera and photo mode (F8),
and the original's cheat console. Type "marvin" in the game to turn it on or off, or put
`marvin-mode = on` in `Documents\Adanos\Settings.ini`. The console opens on the key left of 1;
`help` lists its commands.

`adanos.exe --help` lists the command-line options.

## Mods

Mod support remains experimental, and I will be looking for community feedback on how we can best
support mods. Nothing is off the table, but I want to get the core experience right before I move
on to mods. I have a few ideas in mind, and anything is possible.

- **Data mods** (`.mod` archives) should load as in the original, but none has been fully tested
  yet.
- **Script mods** (`Script_*.dll`) do not work, because Adanos replaces the original Genome engine
  completely.

## Troubleshooting

- **"Windows protected your PC" when starting it.** Adanos is not code-signed. Click
  **More info**, then **Run anyway**.
- **It cannot find the game.** Write your Gothic 3 folder into `game-path.txt` next to
  `adanos.exe`, or start it with `adanos.exe --game "<Gothic 3 folder>"`.
- **It closes while starting, or crashes.** The log is `%LOCALAPPDATA%\Adanos\Logs\viewer.log`.
  Its last line names the step it stopped in, and a crash leaves a `.dmp` file beside it. Send
  both with a [bug report](#reporting-a-bug).
- **It closed while building rain and snow.** The next start leaves that feature off and says so
  in the log. To turn it off yourself, put the line `precipitation=off` in
  `Documents\Adanos\Settings.ini`.
- **No intro videos.** Run `Install-Extras.cmd` and choose FFmpeg.

## Reporting a bug

[Open an issue](https://github.com/RealBercik/Adanos-Engine-for-Gothic-3/issues/new/choose) here,
or use the [Bugs tab on Nexus Mods](https://www.nexusmods.com/gothic3/mods/120?tab=bugs).
Please include:

- **The version**, shown in the bottom-right corner of the main menu.
- **The log**, `%LOCALAPPDATA%\Adanos\Logs\viewer.log` (paste `%LOCALAPPDATA%\Adanos\Logs` into
  the Explorer address bar to open the folder).
- **The crash dump**, if there is one: `crash-<date>-<time>.dmp`, next to the log.
- **Your graphics card and driver**, and your Windows version.
- **What you did and what you saw**, ideally with a screenshot (F12) and a save (F5).

The reference is Gothic 3 with Community Patch 1.75.14 and Alternative Balancing disabled: where
Adanos behaves differently from that game, it is a bug.

## Shout-outs

- **THQ Nordic**.
- **Piranha Bytes**, for the Gothic series and their underappreciated work on the Genome engine.
- The **Community Patch team**, whose 1.75 is the version Adanos reproduces.
- **[g3dit](https://github.com/georgeto/g3dit)** (georgeto),
  **[Rimy3D](https://github.com/baltram/rmtools)** (baltram) and
  **[G3Archive](https://github.com/gekonnn/G3Archive)** (gekonnn), whose tools documented the file
  formats.
- **[Jolt Physics](https://github.com/jrouwe/JoltPhysics)** (Jorrit Rouwe), for collision,
  movement and ragdolls.
- **[Recast & Detour](https://github.com/recastnavigation/recastnavigation)** (Mikko Mononen), for
  NPC navigation.
- **[meshoptimizer](https://github.com/zeux/meshoptimizer)** (Arseny Kapoulkine),
  **[SDL3](https://github.com/libsdl-org/SDL)** for controllers,
  **[miniaudio](https://github.com/mackron/miniaudio)** and
  **[stb_vorbis](https://github.com/nothings/stb)** for audio, and
  **[zlib](https://github.com/madler/zlib)**.
- **AMD FSR**, **NVIDIA DLSS/Streamline**, **Intel XeSS**, **FFmpeg** and Microsoft's **DirectX
  Shader Compiler**.
- **LLVM-MinGW**, **CMake**, **Ninja** and **Ghidra**, which helped build the engine and trace the
  original behaviour.
- **Claude** and **Codex**, without which projects of this scope and scale would not be possible!
- Friends who gave their time to help test this huge project!
- Finally, my fiancée, for her patience and the long nights I have spent on this project!

The licences of the libraries in the download are in `THIRD_PARTY_NOTICES.txt` and the
`*.license.txt` files beside `adanos.exe`.

## Licence and legal

Adanos is **closed-source freeware**, free to play under the terms in [LICENSE](LICENSE):
personal use with your own Gothic 3, no re-uploads, no modified versions, no sale. Link to this
page or the Nexus Mods page instead of re-uploading the download. Third-party components keep their
own licences.

Adanos is an unofficial fan project. It is not affiliated with or endorsed by Piranha Bytes,
THQ Nordic or any other rights holder. *Gothic* and *Gothic 3* are trademarks of their respective
owners. Neither this repository nor the download contains any of the original game's files; you
need a legally obtained copy of Gothic 3.

---

Bringing this project to life for our community has been an incredible journey. I hope you enjoy
playing it just as much as I enjoyed building it! — RealBercik

*"One thing is certain: everything will be fine."*
