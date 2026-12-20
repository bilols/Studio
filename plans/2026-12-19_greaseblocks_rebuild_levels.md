# Plan: rebuild Grease Blocks' generated levels so its tests run again

2026-12-19. Project: Grease Blocks (`C:\Dev\Grease Blocks`, Unity project `unity\GreaseBlocksURP`).

## Where the tests stand

Play Mode: 53 of 148 pass. EditMode: 607 of 620 pass. At the end of Phase 6 they all passed.

## What's missing, and why

The test levels are build output, and Git ignores all of it, so the cleanup's residue deletions (or an earlier one)
took most of it. Git has nothing to restore it from. It has to be rebuilt.

| What | Where | Ignored by Git | Failures it causes |
|---|---|---|---|
| Generated level data (layout files, combined meshes) | `Assets/GreaseBlocks/Generated/<scene>/`: 4 folders left of about 55 | yes | 86 Play Mode, 2 EditMode |
| The test scenes | `Assets/GreaseBlocks/Scenes/` (55 scenes, still on disk; 48 last saved 2026-10-22) | yes | they point at the missing data above |
| Golden comparison cases (the Python generator against the C# port) | `generated/golden/` | yes | 1 EditMode |
| The batch output folder | `generated/batch/` | yes | 2 EditMode: the test writes there but doesn't create the folder |

## Failures that aren't missing files

These may be stale scenes, or real defects. The rebuild will tell which.

- **7 EditMode coincident-face (z-fighting) failures:** floor pieces against walls (for example `FLR_064x064_TECH` /
  `WAL_128x064`) in the phase 2, 3, 5 and 6 levels. If they're still there after the rebuild, they're real. Per the
  rules, they get fixed in the pieces or the grid rules, not with offsets. That's a look and scope decision, so I'll
  report it and won't fix it.
- **6 movement fixture Play Mode failures** and **3 pit trap Play Mode failures** ("the player sank walking across the
  closed leaves"). These are the same kind of thing: rebuild first, then look.

## Steps

**S1: no Unity, nothing visible.**
- The batch test creates its own output folder (a one-line test fix).
- Run `tools/golden_compare.py` (Python and the C# harness, through Blender's Python and dotnet). It writes only to the
  ignored `generated/golden/`.

**S2: rebuild the scenes, using the scene builders only.**
- A small new editor entry point, `GBBatch.RebuildTestScenes`, calls the existing builders in order:
  - phase 2
  - phase 3
  - the ramp course and phase 4 showcase
  - phase 5
  - phase 6 (with its UV showcase)
  - the movement fixtures
- The FPS Reforge, door test and window test scenes still have their data, so they're left alone.
- **What it writes:**
  - `Assets/GreaseBlocks/Generated/` (ignored)
  - the scene files in `Assets/GreaseBlocks/Scenes/` (ignored)
  - the generator presets in `Assets/GreaseBlocks/Presets/` (tracked: `git diff` will show any change, and I'll stop
    if there is one)
  - stats files in `docs/local-evidence/` (ignored)
- **What it doesn't run:** `ImportAndBuild`, which rebuilds the materials, remaps the models and rebuilds every piece
  prefab. Your materials, textures, models, piece prefabs, URP asset, Project Settings and camera work aren't touched.
- **The one risk:** the scenes are ignored by Git, so hand edits made in them since Oct 22 would be lost with no
  backup.

**S3: run both suites** and compare them with the totals above.

**S4: commit** the test fix and the new entry point. The levels themselves stay local, as before. Then report what's
still failing and why.

## Cost

No API spend. Unity and Blender time only: the rebuild maybe 10 to 20 minutes, the two suites about 15.

## Question for Bill

Have you changed any scene under `Assets/GreaseBlocks/Scenes/` by hand since Oct 22 that you want kept? If so, which
ones? I'll leave those alone, or copy them outside the project first.

## Bill's answer (2026-12-19)

The old scenes are likely garbage and not worth keeping: generate new scenes and test those. Generated scenes aren't
reused. So S2 overwrites them with no copy.

## Changed (2026-12-19, Bill): test generation, don't rebuild every scene

No scene rebuild. Done: the batch test makes its own folder, and the golden cases were regenerated (113 of 113 match).
EditMode 722 of 732. Generation passes. Left: the fresh-build exterior check finds coincident faces (floors against
walls) in all three phase 5 examples, a real defect, waiting on Bill; 7 other failures need the old scenes' data.
