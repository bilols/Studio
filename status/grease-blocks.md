# Grease Blocks (classic, Unity)

**What:** the original Quake-style modular level kit: Blender master, deterministic Python generator with a C# twin, Unity
Level Creator, gameplay runtime (movers, lifts, keys, triggers, hazards, the `IGBActor` contract).
**Where:** `C:\Dev\Grease Blocks` (`bilols/GreaseBlocksDocs`) with the Unity project at `unity/GreaseBlocksURP`
(`bilols/GreaseBlocks`). Managed from its ChatGPT project; work by Claude Code agents.

**Stands (2026-11-16):** Phase 6 is the baseline (398 pieces). Phase 7 (anchor levels) was rolled back on 2026-10-22 for
z-fighting and missing faces; that led to the Dungeon Builder API work and KitFactory. Unity project cleaned by Bill on
2026-11-16; the root still holds 14 `_backup*` folders.

**Next:** cleanup plan step 2 (delete residue more than two phases old, merge the two repos), then step 3 (its gameplay
runtime moves to `GreaseBlocksCore`).
