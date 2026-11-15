# Development history

The work grew in small checkpoints. The commit history is a better record of the order than a polished story written afterwards, so the hashes below point to the milestones behind this account.

## From files to a room on screen

The first substantial checkpoint was the asset pipeline, WebGL renderer and level viewer (`cdba31d`). Before worrying about combat, the project needed to read the old formats, combine images with their transparency and place scenery at the right coordinates.

Tracker music followed (`9af880d`). The decision was to render it ahead of time and keep loop points, rather than add a live module player to the browser runtime.

A playable dwarf came next (`6bdc487`), including the original walking, jumping, collision and room transitions. Pickups, the HUD, sound and damage followed in `d68bef4`. At that point the rooms were becoming a game rather than just a viewer.

## Combat and the connected world

Weapons, projectiles, monsters, loading progress and episode music arrived together in `e2d14cd`. Flying and special monsters then needed their own rules, alongside particles, coronas and fire (`d6b87f6`).

Lifts, teleports and message scrolls connected more of the original level logic (`8719df8`). Additional projectile launch and movement types followed (`f834cab`), then breakable blocks, secret platforms and hidden gems (`a019c8c`).

The world map, minimap, pause menu, game over and episode completion were added in `e134200`. This gave the game a way to explain progress and finish an episode.

## Menus, saves and the shop

Title, main menu, hero and episode selection, completion screens and scores came in `a059503`. Options, help, credits and the ending followed in `6470985`.

Save and load support arrived in `0e5b2c9`. The shop, timed belt equipment, weapon-belt display and slot machine followed in `13ca40c`.

I started the project with Claude Code and continued in Codex when I hit the usage limit. The existing code, notes, decompilation and converted assets made it possible to pick up where the earlier work stopped.

## Bosses and the remaining gaps

Bosses, the helicopter and summoned ally combat were completed in `d995aff`. This included dedicated boss behaviour, shared golem AI, the combined boss health display, projectile transformations and friendly target selection. It also needed cleanup rules so summons could not survive indefinitely or interfere with episode completion.

Parent-mode visuals, dig hints and surprise bags followed in `fe5f4ec`. Some investigation ended with a decision to leave things alone. An unused message and a dormant item movement state did not justify inventing triggers for them.

Controller support, MRV behaviour and the wider validation pass came in `50a6d42`. That pass also fixed music volume changes during playback and cleared stale input on focus loss. Scene drawing was separated from the growing `game.ts` file.

The validation loaded all 26 episodes, briefly simulated every supplied room, checked save compatibility and exercised assisted progression through Forest, Mines and Castle. The limits of those checks are recorded in [Challenges and accuracy](Challenges-and-accuracy).
