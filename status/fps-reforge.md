# FPS Reforge (Unity)

**What:** a commercial FPS framework: kinematic Quake/DUSK-style controller on tunable presets at 125 Hz, weapons, items,
UI, saves, Mirror multiplayer. Integrates with Grease Blocks through `IGBActor`.
**Where:** `C:\Dev\FPS Reforge\Unity\FPSReforge`, `bilols/FPSReforge`. Managed from its ChatGPT project.

**Stands (2026-11-16):** M1 to M11 delivered (M11: escape fix, LAN rejoin, first-weapon guide). Committed 2026-11-15.
Open: device gates (gamepad, Debian, Steam Deck, Linux/Vulkan, internet). The `__Game` folder (enemies, the game's
player prefab) is the start of the game, not the framework.

**Next:** cleanup plan step 4: reference `GreaseBlocksCore` instead of vendoring the gameplay files. Decide where
`__Game` lives.
