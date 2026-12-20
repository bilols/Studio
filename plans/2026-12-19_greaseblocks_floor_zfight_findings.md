# Findings: z-fighting between floors and walls in Grease Blocks

2026-12-19. Nothing changed yet. These are findings for Bill's decision.

## What the tests found

The EditMode checks that build levels fresh from the generator find same-facing coincident faces (z-fighting)
between floor pieces and wall pieces:
- all three phase 5 outdoor examples (for example `FLR_064x064_TECH` against `WAL_128x064`);
- two phase 6 levels (floors against the low `WAL_128x016` and `WAL_064x016` walls, 28 and 39 spots);
- the older phase 2 and 3 levels.

Every spot is a strip at most 2 QU (6 cm) tall. The areas reported are 2 to 31 QU2, which is 2 QU tall by up to about
16 QU long.

## Cause: the Oct 18 floor fix

The commit "Fixes for holes in the floor" (2026-10-18, in the Unity repo's history) rebuilt the six floor pieces that
show up in every failure:
- `FLR_064x064_TECH`, `FLR_064x064_FLAG_A` and `FLR_064x064_FLAG_B`;
- `FLR_128x128_TECH`, `FLR_128x128_FLAG_A` and `FLR_128x128_FLAG_B`.

The old floors had large gaps, and the fix closed them by giving each floor plate solid sides all the way around its
edge. `tools/check_floor_seams.py` checks exactly that.

I measured the meshes in a background Blender, with yours left alone. For `FLR_064x064_TECH`:

| | Floor plate | Sides at the edge (x or y = +-32 QU) |
|---|---|---|
| Before Oct 18 | 2 QU thick (top at 0, bottom at -2), 17 faces | none: the plate's edges were open |
| After | the same plate, 37 faces | four outward-facing sides, each 64 x 2 QU, from -2 to 0 |

A wall's render mesh is a single face standing **on the cell edge**: its origin is at the wall face
(`wall_face_bottom_center`). `WAL_128x064` runs from 0 to 64 QU high and faces into its room.

So wherever a wall rises from a lower floor up to the edge of a higher one, the two meet in a ledge:
- the drop from a terrace or walkway in the outdoor levels;
- a step or riser (the `_016` walls in phase 6);
- the lip of a pit or lower room.

At a ledge, the top 2 QU of the wall and the higher floor's new side are in the same plane and face the same way, so
they flicker. That's a 6 cm band along the top of every such drop, seen from below. Where nothing covered the plate's
edge, the new sides are exactly the fix you wanted. The problem is only where a wall already covered it.

(The floors' collision meshes didn't change. They were already closed boxes.)

## Ways to fix it at the source

The rules say to fix it in the pieces or the grid rules, not with offsets in the generator. Each option changes how
ledges look or are built, so it's your call:

1. **Floor sides only where they're needed.** The floors go back to open edges, and the generator places a thin edge
   piece (a lip) only on floor edges that no wall covers. That's the usual modular-kit answer and fixes both problems
   properly. It's a grid rule change plus a few new pieces, and the Python generator and the C# port change together.
2. **Walls stop 2 QU short.** Any wall that reaches up to a higher floor ends 2 QU below that floor's top, and the
   floor's side fills the rest. Only pieces change, but many of them: every wall height that can meet a ledge, or a set
   of ledge variants.
3. **Leave it.** The band is 6 cm tall and only shows from below a drop. The tests stay red, so they stop guarding
   against new z-fighting.

My suggestion is 1. It keeps the gap fix where it mattered and removes the doubled faces everywhere else.

## Not covered

- I didn't render the spots in Unity to see how bad the flicker looks. A screenshot from the bottom of a terrace
  would show it, if you'd like to see it first.
- The other old-scene failures, which per your call are throwaway.

## Done (2026-12-19)

Measuring further showed a smaller fix than option 1, and Bill agreed: the Oct 18 change did two things, capping the
groove ends at the tile edge (that closed the slits) and adding sides all around (those z-fight). The sides were removed
from the six tiles in `GreaseBlocks.blend` and the FBX files re-exported; the groove caps stay. No new pieces, no
generator change. Grease Blocks `7bf70b0`. EditMode 730 of 732, every coincident-face test passing.

Copies updated the same day:
- FPS Reforge: only the two tech tiles are used; the two model files and their manifest counts were swapped in its kit
  copy (it had the pre-Oct 18 tiles, so it gets the slit fix too). EditMode 257 of 257.
- Grease Blocks Godot: the six `.glb` tiles re-pinned in both checksum manifests (Bill's commit `b5bd803`). Import
  check 180 of 180, full kit check 5,323 of 5,323.
- FPS Reforge Godot: re-pinned to Grease Blocks Godot `b5bd803` with a new `git archive` (made the same way as the G6
  one, which it reproduces byte for byte) and `tools/gb_package.gd --install`. Grease Blocks checks 65 of 65.
