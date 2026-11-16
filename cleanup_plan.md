# Cleanup plan (2026-11-16)

The full plan, with every project's checklist, is the living doc
[Studio cleanup plan](https://claude.ai/artifact/Nu9w6nJQ64EhryCPPduwiW). It's kept there, not copied here, so there's
one version. The project map board: [Project map and cleanup decisions](https://claude.ai/artifact/N2PgjWNbKEpZmiQ6xBKmpE).

## Order of work

1. **Studio hub** (this repo). Share the plan into each project's workspace.
2. **Grease Blocks:** delete residue more than two phases old, then merge its two repos. Stop: Bill plays a level.
3. **GreaseBlocksCore,** and Grease Blocks uses it. Tests before and after must match. Stop: Bill plays a level.
4. **FPS Reforge uses it.** Checks before and after must match. Stop: Bill plays the Pump Station and the multiplayer yard.
5. **KitFactory uses it.** Monolith's doors move onto the shared mover; KitCore's duplicates go. Stop: Bill plays a level.
6. **Dungeon Builder:** rename and a fresh chat. Any time after step 1.
7. **Godot path updates,** after step 2.
8. **Side tools and `_archive`,** any time, one at a time.

Nothing in steps 2 to 5 starts while another project has uncommitted work.
