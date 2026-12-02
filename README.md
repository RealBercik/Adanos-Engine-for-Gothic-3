# Adanos Engine for Gothic 3

**A native 64-bit engine for Gothic 3. It runs the original game's world and gameplay on Direct3D 12.**

[![Latest release](https://img.shields.io/github/v/release/RealBercik/Adanos-Engine-for-Gothic-3?label=download)](https://github.com/RealBercik/Adanos-Engine-for-Gothic-3/releases/latest)
[![Nexus Mods](https://img.shields.io/badge/Nexus%20Mods-Adanos-d98f40)](https://www.nexusmods.com/gothic3/mods/120)
![Platform: Windows x64 and Steam Deck](https://img.shields.io/badge/platform-Windows%20x64%20%7C%20Steam%20Deck-0078d4)
![Direct3D 12](https://img.shields.io/badge/graphics-Direct3D%2012-107c10)

![A lighthouse at dusk](docs/screenshots/lighthouse-dusk.jpg)

Adanos is a from-scratch reimplementation of the engine behind *Gothic 3* (Piranha Bytes, 2006).
It reads the files of your installed copy of the game (its world, characters, animations,
dialogues, quests and saves) and runs them on a modern renderer and simulation. No original DLL
is loaded and no original file is included: you need your own copy of Gothic 3.

The goal is the original game, faithfully reproduced on modern hardware: the same world, rules and
look. Where exact parity would only reproduce the limits of a 2006 engine, Adanos uses a modern
equivalent instead.

Gothic 3 is playable from start to finish. Data mods (`.mod` archives) load as in the original;
script mods (`Script_*.dll`) do not run.

This repository holds the releases, the changelog and bug reports. The engine's source code is
private.

## Contents

- [Download and play](#download-and-play)
- [Controls and settings](#controls-and-settings)
- [Troubleshooting](#troubleshooting)
- [Reporting a bug](#reporting-a-bug)
- [Features](#features)
- [Screenshots](#screenshots)
- [Credits](#credits)
- [Licence and legal](#licence-and-legal)

## Download and play

**You need:**

- Windows 10 or 11, 64-bit, or a Steam Deck (through Proton).
- A Direct3D 12 graphics card (feature level 11_0 at least, 12_0 preferred). Ray tracing needs
  DXR tier 1.1.
- 16 GB of RAM, because the whole world stays loaded.
- Gothic 3 (Steam, GOG or a boxed copy), updated to **Community Patch 1.75.14**.

**To play:**

1. Download `Adanos-<version>-<commit>.7z` from the
   [latest release](https://github.com/RealBercik/Adanos-Engine-for-Gothic-3/releases/latest) or
   from [Nexus Mods](https://www.nexusmods.com/gothic3/mods/120). Both carry the same file.
2. Extract it anywhere, for example to your desktop. Windows 11 opens `.7z` files itself; on
   Windows 10 use [7-Zip](https://www.7-zip.org).
3. Optional, but recommended: double-click `Install-Extras.cmd`. It downloads what the archive
   may not include, asking about each one:
   - **FFmpeg**, which plays the original's videos (logos, intro, credits). Without it the videos
     are skipped.
   - **NVIDIA DLSS** and **Intel XeSS** upscaling. Pick them afterwards in Options > Display.
4. Run `adanos.exe`. It finds Gothic 3 by itself (Steam, GOG, or the folder you extracted it
   into) and asks for the game's folder if it cannot. Choose the game's root folder.

**On a Steam Deck:** add `adanos.exe` to Steam as a non-Steam game and run it with Proton.

**Updating:** extract the new version over the old one, or into a new folder. Settings and saves
are kept in `Documents\Adanos`, not in the game folder.

## Controls and settings

The original Gothic 3 controls apply. Options > Controls rebinds them and sets the camera style
and the controller. F5 quick saves, F9 quick loads, and Esc opens the game menu. Graphics
presets, upscaling, ray tracing and HDR are on the in-game Options pages.

The Community Patch's **Alternative Balancing** is chosen on the title menu before a new game, as
in the original.

**Marvin mode** is the original's test mode: the debug keys, a free camera and photo mode (F8),
and the original's cheat console. Type "marvin" in the game to turn it on or off, or put
`marvin-mode = on` in `Documents\Adanos\Settings.ini`. The console opens on the key left of 1;
`help` lists its commands.

`adanos.exe --help` lists the command-line options.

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
- **Your graphics card and driver**, and Windows or Steam Deck.
- **What you did and what you saw**, ideally with a screenshot (F12) and a save (F5).

The reference is Gothic 3 with Community Patch 1.75.14 and Alternative Balancing disabled: where
Adanos behaves differently from that game, it is a bug.

## Features

**World and rendering**

- **The whole map in one space:** Myrtana, Nordmar and Varant together, with about 169,000
  objects and over a million grass placements, and no loading screens between regions. The map
  loads once, in about 10 seconds; loading a save updates it in place.
- **A GPU-driven Direct3D 12 renderer** that keeps the original's distance and small-object
  culling rules.
- **Original materials:** Gothic 3's material graphs translated to modern shaders, compiled on all
  cores before the title menu and cached.
- **SpeedTree vegetation** read from the original data.
- **Lighting and atmosphere:** the original sky, sun and moon; automatic exposure; stable shadows;
  volumetric clouds and light shafts; ambient occlusion, screen-space global illumination, bloom,
  depth of field and the original colour grading. Characters, doors and chests cast shadows from
  nearby torches and candles.
- **Weather:** the original weather drives rain, snow, storms, fog and haze. Rain wets exposed
  surfaces and gathers in puddles; roofs give shelter.
- **Water:** reflections and refraction, sun glint, shore foam, rain ripples and colour that
  deepens with depth.
- **A world that moves:** windmills and water wheels turn, banners sway, hanging lamps swing, and
  trees and grass move in the wind.
- **Characters:** skin and hair shading, soft shadows, shadows from a held torch. Characters look
  at whoever they talk to, and blink.
- **Optional ray tracing:** shadows, global illumination, reflections and ambient occlusion, plus
  an experimental path-tracing mode.
- **Image quality and display:** AMD FSR (with optional frame generation), Intel XeSS and NVIDIA
  DLSS, or the built-in TAA; optional HDR10 output.

**Gameplay**

- **The hero:** the original controls and movement, in first or third person.
- **NPCs:** thousands follow their daily routines, perceive the hero, react to crimes, call for
  help and find their way around each other.
- **Combat:** combos, power attacks, parries, ranged weapons, sneak attacks, knock-downs, the
  original hit effects and ragdolls.
- **Magic:** every hero spell, including summons, transformations and Time Bubble.
- **Dialogue and quests:** the original dialogues with voices and lip sync, the quest log, arena
  fights, town uprisings and the endings.
- **World systems:** reputation and crimes; trade at the original prices; teachers, perks and
  shrines; smithing, cooking and alchemy; chests, locks and keys.
- **Interface:** the HUD, menus and title screen drawn from the game's own interface files, scaled
  for high resolutions.
- **Saves:** quick save and quick load, autosaves (Options > Game), and an importer for original
  Gothic 3 saves.
- **Audio:** situation music, ambient, animation, weather and water sound. Text and voice
  language follow the game's own settings.

**Modern engine**

- A native 64-bit process with no 32-bit memory limits.
- Gameplay runs on its own fixed 60 Hz thread; rendering interpolates between its steps.
- Loading, shader compilation and uploads are spread across all CPU cores.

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

## Credits

- **Piranha Bytes**, for Gothic 3, and **THQ Nordic**, who own it today.
- The **Community Patch team**, whose 1.75 is the version Adanos reproduces.
- The authors of **[g3dit](https://github.com/georgeto/g3dit)**,
  **[Rimy3D](https://github.com/baltram/rmtools)** and
  **[G3Archive](https://github.com/gekonnn/G3Archive)**, whose tools documented the file formats.
- The libraries Adanos is built with, among them [Jolt Physics](https://github.com/jrouwe/JoltPhysics),
  [Recast & Detour](https://github.com/recastnavigation/recastnavigation),
  [miniaudio](https://github.com/mackron/miniaudio), [SDL](https://github.com/libsdl-org/SDL),
  [meshoptimizer](https://github.com/zeux/meshoptimizer), [zlib](https://github.com/madler/zlib),
  AMD [FidelityFX](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) and NVIDIA
  [Streamline](https://github.com/NVIDIA-RTX/Streamline). Their licences are in
  `THIRD_PARTY_NOTICES.txt` and the `*.license.txt` files in the download.

## Licence and legal

Adanos is **closed-source freeware**, free to play under the terms in [LICENSE](LICENSE):
personal use with your own Gothic 3, no re-uploads, no modified versions, no sale. Link to this
page or the Nexus Mods page instead of re-uploading the download. Third-party components keep their
own licences.

Adanos is an unofficial fan project. It is not affiliated with or endorsed by Piranha Bytes,
THQ Nordic or any other rights holder. *Gothic* and *Gothic 3* are trademarks of their respective
owners. Neither this repository nor the download contains any of the original game's files; you
need a legally obtained copy of Gothic 3.
