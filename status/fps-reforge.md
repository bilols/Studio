# FPS Reforge (Unity)

**What:** a commercial FPS framework: kinematic Quake/DUSK-style controller on tunable presets at 125 Hz, weapons, items,
UI, saves, Mirror multiplayer. Integrates with Grease Blocks through `IGBActor`.
**Where:** `C:\Dev\FPS Reforge\Unity\FPSReforge`, `bilols/FPSReforge`. Managed from its ChatGPT project.

**Stands (2026-11-16):** M1 to M11 delivered (M11: escape fix, LAN rejoin, first-weapon guide). Committed 2026-11-15.
Open: device gates (gamepad, Debian, Steam Deck, Linux/Vulkan, internet). The `__Game` folder (enemies, the game's
player prefab) is the start of the game, not the framework.

**Cleanup (2026-12-06):** old builds deleted (kept `Windows_M11`, `Windows_M10_IconSquares_Final`, `Windows_M9`,
`Linux_M9`, `Packages`), plus `Reports/`, `TestResults/` and stray logs. `AGENTS.md` updated (Studio pointer, agents
delete their own residue, two-milestone build rule) and a one-line `CLAUDE.md` added; Bill commits those.

**Core (2026-12-19):** the gameplay scripts now come from `com.greaseblocks.gameplay` (GreaseBlocksCore); the vendored
kit is 0.7.0 without them, and `sync_kit.py` no longer copies them. Tests unchanged; committed and pushed; a fresh M11 build played fine (Pump Station, LAN yard).

**Next:** cleanup plan step 4: reference `GreaseBlocksCore` instead of vendoring the gameplay files. Decide where
`__Game` lives.
