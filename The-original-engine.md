# The original engine

The copy used for this project is Brave Dwarves 2 Deluxe, version 1.40. There is no original source tree here. What follows comes from the executable, its resources and the reverse-engineering notes.

## What can be identified

The executable is a native 32-bit Windows program. It contains C++ type information, virtual method tables and a Microsoft Visual C++ runtime message. That is strong evidence for C++ built with Microsoft's compiler tools.

The initial analysis identified a Visual Studio 2003-era runtime. That is a toolchain clue, not proof of the exact editor or IDE used by the developers. A release PDB path survives in the binary, but the PDB itself was not available to recover the original symbols.

The rendering code uses DirectDraw with an 800 by 600, 16-bit display. A Direct3D path handles lighting, and there is a software lighting fallback. Input goes through DirectInput. BASS handles sound effects and tracker music. The existing analysis also identifies FreeType, zlib and JPEG decoding code.

C++ type names include a `Colosseum` namespace around graphics, streams and a JPEG decoder. This may name an internal engine or support library. It is not enough evidence to identify a particular commercial engine. The game-specific animation scripts, level format and creature system are consistent with a custom engine built around those libraries.

## How the game is put together

An episode is a grid of rooms. Each room has an 800 by 544 play area, leaving space for the HUD in the full 800 by 600 display. The supplied data contains 26 episodes and 2,738 rooms.

Room files describe scenery, lights, creatures, items and sound objects. Scenery definitions decide which images are solid, act as stairs, contain water or hide gems. Collision uses a grid of 16-pixel cells rather than a general-purpose physics engine.

Much of the content is driven by text files. Creature scripts define sprite surfaces, animations, frame delays and events. Weapon definitions provide damage, speed, reload time and named movement handlers. Episode settings describe starts, lifts, teleports and key requirements.

The usual game-speed setting is 60, but the loop uses integer division to calculate its interval. That produces a 16 ms tick, or 62.5 updates per second. Several behaviours depend on that detail.

The data is available in loose files and in a zlib-compressed resource archive. The supplied archive has 5,577 entries. Graphics include BMP sprites, JPEG scenery with separate alpha masks, PCX sheets and TrueType fonts. Music includes MO3 and IT tracker modules.

## What is still a guess

The runtime files do not tell us which painting, modelling or animation applications produced the art. They also do not establish which tracker editor the composer used. Naming Photoshop, 3ds Max or a particular music editor would be speculation.

The remake's Ghidra analysis and conversion tools should not be confused with tools used by the original team. Those belong to the reconstruction process described in [Reverse engineering](Reverse-engineering).
