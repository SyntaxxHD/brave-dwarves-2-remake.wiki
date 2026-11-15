# Challenges and accuracy

Getting a familiar room on screen was only the beginning. Most of the work has been in rules that are easy to miss while watching a game and difficult to guess correctly afterwards.

## Small details with large effects

The original loop advances every 16 ms. Projectiles move and check hits twice per tick. Animation events decide when attacks happen. Changing any of those details can affect range, damage or the rhythm of a fight.

Visual details have similar dependencies. A JPEG mask, a sprite's colour key and the order of the lighting pass all affect the finished scene. The old code also contains oddities that may be bugs, including the cell sampled for the player's water-tinted light. These need checking before being treated as mistakes to fix.

Bosses made the dependencies especially clear. An attack could start in one class, move through a weapon handler and end by creating a different creature. Summons then needed correct teams, targets, lifetimes and room references. Boss death alone was not enough to finish an encounter if hostile summons remained.

Music introduced another kind of mismatch. Tracker restart positions had to become audio loop points, and the resulting browser playback still needs listening comparisons against the original mixer.

## What has been checked

At the controller-support checkpoint, 62 temporary regression checks passed along with TypeScript checks and the production build. The checks covered movement, stairs, damage, weapon and boss transitions, target selection, summon expiry, save compatibility, controller input and several item behaviours.

All 26 supplied episodes loaded. A pass visited 2,738 rooms and simulated six ticks in each, covering 19,266 placed creatures. Scenery frames, finite creature state and resource limits were checked. Save roundtrips covered both dwarves and older belt records without an `item` field.

Browser checks used both dwarves and exercised controller input through a virtual standard controller. Assisted runs through Forest, Mines and Castle collected keys through pickup logic, used the key gate and reached the completion screen after the normal countdown. Boss damage was accelerated in those runs.

The production preview rendered through WebGL2, and all 106 manifest audio entries decoded successfully. All manifest file references existed, and the 1,633 atlas frames fitted inside their 107 pages.

Temporary fixtures and diagnostic tools remain ignored by Git. The repository does not include a permanent test suite.

## What those checks do not establish

Short room simulations do not prove that every episode can be completed normally. Assisted boss runs do not establish difficulty, weapon balance or full playthrough timing. Successful audio decoding does not establish the right volume, panning or musical mix.

The original was already reported to crash during gameplay on Windows 11. During the latest comparison attempt it failed earlier, with a system-DLL relocation error before opening a game window. There was therefore no new side-by-side timing, lighting or audio comparison in that pass.

Normal full playthroughs, a physical controller and other browser engines still need hands-on checks. These pages should keep that distinction visible as development continues.

When reporting a mismatch, include the episode, room if known, chosen dwarf and weapon. A short clip of the original behaviour is particularly useful. The implementation notes in `docs/re` contain the detailed function mappings for revisiting those reports.
