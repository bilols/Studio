# Plan: GreaseBlocksCore, the shared gameplay package

2026-12-19. The short version of KitFactory's `docs/sessions/2026-11-15_shared_gameplay_package_plan.md`, updated for
what's been decided and done since (decisions 1 and 2 in `decisions.md`, the cleanups).

## The goal

Grease Blocks' gameplay code (doors, lifts, buttons, keys, the exit, teleporters, hazards, the actor contract and the
events) moves into one package that Grease Blocks, FPS Reforge and KitFactory all use. One copy instead of three.
Nothing about how doors, lifts and keys behave changes: this moves code and connects it.

## Settled

- **Repo:** `C:\Dev\GreaseBlocksCore`, `bilols/GreaseBlocksCore`. The gameplay package is its first package; the level
  build core comes later.
- **The two blockers are gone:** FPS Reforge is committed and pushed, and Grease Blocks is one repo.
- **What moves** is unchanged since November (checked 2026-12-19): about 27 `GB...` scripts from Grease Blocks'
  `Runtime` folder. The generator and level-building code (`GBLevelRoot`, `GBPiece`, `GBCollisionMode` and the rest)
  stay in Grease Blocks.

## Proposed (Bill to confirm)

- **Names:** package `com.greaseblocks.gameplay`, assembly `GreaseBlocks.Gameplay`. The namespace (`GreaseBlocks`), the
  class names (`GB...`) and each script's ID (its `.meta` file) stay the same, so every scene and prefab that uses them
  keeps working.
- **While developing,** each project points at the package folder on disk, so a fix lands in all three at once. A
  released product ships its own copy of the package, with the same files and IDs.

## Stages, each ending with a stop for Bill

1. **Make the package, and Grease Blocks uses it.** *Done 2026-12-19 (GreaseBlocksCore `1b62f69`, Grease Blocks
   `e72122e`); Bill's play check passed.* Run Grease Blocks' tests first and record the totals. Create the
   repo, move the scripts (moved, not copied, so nothing exists twice), point Grease Blocks at the package, rerun the
   tests: same totals. Stop: Bill opens Grease Blocks and plays a level.
2. **FPS Reforge uses it.** *Done 2026-12-19 (EditMode 257/257, PlayMode 308 passed and 2 skipped, the same before
   and after). A fresh `Builds/Windows_M11` was made; Bill played the Pump Station and the LAN yard with no errors.* Its kit sync stops copying the gameplay scripts and the project uses the package instead.
   Same tests before and after. FPS Reforge's own rule is that Bill commits there. Stop: Bill plays the Pump Station and
   the multiplayer yard.
3. **KitFactory uses it.** *Done 2026-12-19 (KitFactory `96901fd`, GreaseBlocksCore `73e2a0e`, package 1.1.0;
   Play Mode 15/15, generator 590/590, surface check unchanged). Report: KitFactory
   `docs/sessions/2026-12-19_core_stage3_report.md`. Waiting on Bill's play check, and his OK on a GBDoor fix: a
   player who warps out of a door's trigger leaves it open.* Monolith's doors, gates, keycards and exit become Grease Blocks components, and KitCore's
   duplicates (`KitDoor`, `KitKeyring`, `KitPickup`, `KitExit`, `KitActor` and the rest) are deleted. Tests ported, the
   generator test and surface check rerun. Stop: Bill plays a Monolith level.
4. **Release notes:** which package version each product needs, and how a product ships its copy.
   *Written 2026-12-19: GreaseBlocksCore `RELEASING.md`, `compatibility.md`, and a line in KitFactory's `kit-release`
   draft. Bill chose the folder: `Assets/GreaseBlocks/Gameplay`. Also 1.2.0, the GBDoor warp-out fix Bill OK'd after his play
   check (Play Mode: KitFactory 16/16, Grease Blocks 52 passing as before).*

## Not in this plan

The Godot ports (their split follows later), the level build core, and any change to gameplay behavior.

## Cost

No API spend. Unity test runs go through Blender's MCP, so each one needs Bill's OK on Blender. Grease Blocks' full
test suites take about 15 minutes.
