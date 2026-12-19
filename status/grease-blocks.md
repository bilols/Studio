# Grease Blocks (classic, Unity)

**What:** the original Quake-style modular level kit: Blender master, deterministic Python generator with a C# twin, Unity
Level Creator, gameplay runtime (movers, lifts, keys, triggers, hazards, the `IGBActor` contract).
**Where:** `C:\Dev\Grease Blocks` (`bilols/GreaseBlocksDocs`) with the Unity project at `unity/GreaseBlocksURP`
(`bilols/GreaseBlocks`). Managed from its ChatGPT project; work by Claude Code agents.

**Stands (2026-11-16):** Phase 6 is the baseline (398 pieces). Phase 7 (anchor levels) was rolled back on 2026-10-22 for
z-fighting and missing faces; that led to the Dungeon Builder API work and KitFactory. Unity project cleaned by Bill on
2026-11-16. Root residue deleted on 2026-11-16 (all `_backup*` folders, generated batches, work, export,
Reports, loose Unity logs); `generated/examples` and `docs/local-evidence` kept. Two check scripts moved from `work/` to
`tools/`, not yet committed. The Production Artist's Guide and Production Art Requirements are saved outside the
project by Bill, to come back after the merge with updates.

Repos merged and pushed on 2026-12-05: `C:\Dev\Grease Blocks` is one repo (origin `bilols/GreaseBlocks`), both histories kept,
nothing moved on disk.

**Next:** the gameplay scripts moved to `com.greaseblocks.gameplay` (GreaseBlocksCore) on 2026-12-19, tests unchanged
(EditMode 607/620, PlayMode 52/147; the failures predate the move and mostly need the generated levels and batch
folders rebuilt). Bill plays a level to confirm. Rebuilding the generated levels so the full suites run again is open.