# The browser remake

The new version is TypeScript running in the browser. It has a small custom engine rather than a game framework. Vite provides the development server and production build.

The code is split between `src/engine`, which handles browser-facing work such as rendering, input and audio, and `src/game`, which implements the rules of Brave Dwarves 2. Conversion tools live under `tools`.

## Drawing and sound

A WebGL2 sprite renderer draws the original images from texture atlases. The game keeps its original coordinates while the canvas scales to fit the window. Transparent sprites, additive effects and a light-grid multiply pass reproduce the original rendering approach.

Draw order matters. Background scenery, effects and message scrolls are lit before items and creatures are drawn. Moving a sprite to the wrong side of the lighting pass can change its appearance even when the image and position are correct. Creature offsets, direction flips and animation frames also come from the original definitions.

Web Audio plays effects and music. Tracker modules are rendered to audio during asset conversion, so the browser does not need to run a tracker player. Each music entry keeps loop points alongside the converted file.

## Rules and simulation

The simulation advances in fixed 16 ms steps. Rendering follows the browser's animation frames. Keeping a fixed simulation step makes walking, jumps, weapon reloads and animation events independent of the display's refresh rate.

Rooms are assembled from the converted level data and the original element definitions. The current room and its four direct neighbours update their monsters. Only the active room fires projectiles or creates combat summons into the visible encounter.

Creature animations are more than pictures. A strike event can release a projectile, while another event ends the attack or changes vulnerability. Generic monsters share movement and targeting rules. Bosses add dedicated behaviour where the original code does.

Projectiles retain the original pool of 100 slots and two movement and collision passes per tick. Temporary creatures share a 32-slot room limit with placed monsters. These limits affect busy fights, so they are part of the gameplay being preserved.

## Browser-specific changes

Saves, settings, high scores and episode progress use local storage. Standard controller input is polled through the Gamepad API. Keyboard bindings remain separate, so controller buttons cannot accidentally reassign them.

Quit returns to the title screen. Old registration screens, publisher links and online score submission are not recreated. The original editor is also outside this project's scope.

The current implementation reuses the original content and follows the recovered rules closely. It should still be treated as a reconstruction with documented verification limits. See [Challenges and accuracy](Challenges-and-accuracy).
