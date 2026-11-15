# Reverse engineering

The executable and data files are the reference. A screenshot can show where a monster stands, but it does not explain when it becomes vulnerable, which animation frame fires its weapon or why it stops chasing. Those rules had to be traced separately.

## Getting readable code

The supplied executable was packed. The initial work produced a memory dump and rebuilt the executable structure so Ghidra could analyse the game code. The handoff notes record 2,546 analysed functions.

Ghidra's output is a starting point. It contains generic names such as `FUN_0041bd50`, guessed types and expressions that need checking against the disassembly. It does not recreate the original source code, comments or variable names.

The useful next step was to connect functions to things visible in the game. String references, imported API calls, constructor tables, animation names and weapon dispatch tables provided entry points. From there, repeated field accesses helped identify position, health, movement state, reload timers and team ownership.

The dumps and working decompilation stay in the ignored `.re` directory. The findings needed to explain the implementation are recorded under `docs/re` in the main repository.

## Working from data and code together

The level loader revealed the binary room layout. Each record could then be parsed and checked against the source file's length. All 2,738 supplied room files matched their parsed sizes.

Creature scripts supplied animation names and events. Following those events into the update code explained attack timing and state changes. Weapon definitions supplied names such as `ballistic`, `storm` and `gribarus`, which could be matched to the executable's dispatch tables.

For example, the dwarf update is mapped to `FUN_0041bd50`, with common creature physics in `FUN_00403bc0`. Projectile hit checks are in `FUN_0042d200`. Having those mappings written down makes it possible to revisit a behaviour without rediscovering the whole subsystem.

Bosses needed a longer chain of investigation. Their constructors, update methods, animation events, weapon launch code and death cleanup all affect an encounter. Looking at only the boss update would miss attacks that transform into other projectiles or creatures.

## Deciding what to reproduce

Some odd behaviour is deliberate. Some is a bug. The default is to preserve what this executable does unless a browser-specific change is needed and documented.

One example is an item parser that can reuse the previous line's value when a setting has no value of its own. Another is MRV projectile movement, which increments age before calling the ordinary ballistic handler. A cleaner implementation can still be the wrong reconstruction.

Unused data needs care too. A text string does not prove a message is displayed. A weapon definition does not prove any enemy carries it. The knockback label has no extra effect handler in this executable, so the remake does not invent a push-back effect for it.

Claude Code was used for the earlier implementation and analysis. Work later continued in Codex. The development record here is based on the repository, commit history and saved findings, rather than a complete transcript of either conversation.
