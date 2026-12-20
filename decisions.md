# Decisions

Newest first. Each with its date and reason.

## 2026-12-19: who commits (Bill)

- **Agents commit their own work; Bill pushes.** Every project: the agent stages only its task's files, checks
  `git status` and commits after each working step, with Bill's permission. Bill pushes to GitHub. Replaces the
  rule in FPS Reforge and the Godot pair that Bill made the commits himself. Why: Bill's call; he manages the pushes.

## 2026-12-19: shipping the shared gameplay package (Bill)

- **Every product ships `com.greaseblocks.gameplay` unchanged in `Assets/GreaseBlocks/Gameplay`,** the newest version,
  same GUIDs. Why: it's sure to work in itch.io packages and the Asset Store, and one fixed folder means two products in
  a buyer's project overwrite identical files instead of conflicting. It can't easily move once a product sells.
- **GBDoor 1.2.0:** a door forgets an actor that warps or respawns out of its trigger, and closes.

## 2026-11-16: the reorganization (Bill)

1. **Grease Blocks becomes one repo.** `GreaseBlocksDocs` (Blender, docs) and `GreaseBlocks` (Unity) merge, keeping both
   histories. Why: a piece and its Unity import should change in one commit.
2. **One `GreaseBlocksCore` repo for shared code.** The gameplay package first, the level build core later. Why: one repo
   is less for one developer to version than two.
3. **QuakeGeo becomes DungeonBuilder.** Renamed when its chat restarts. Why: the name should match the product.
4. **This Studio hub.** Why: the projects outgrew what any one chat or person can keep in mind.
5. **The Godot ports stay two repos,** mirroring Unity; the package split follows there later.
6. **Side tools stay as they are,** handled one at a time; prototypes go to `_archive`.
7. **No backups in repos:** delete backups, old phase output and temporary leftovers more than two phases old. Why: git
   holds the history.

## 2026-11-14 and 15: shared gameplay (Bill, from the KitFactory chat)

- **Option B: one shared gameplay package** instead of each product growing its own doors, keys and lifts. Why: FPS
  Reforge and Grease Blocks keep maturing, and everything built on them benefits; a fix lands once.
- **Shared, not renamed copies.** Why: with copies, support can't tell which product got which fix.
- **The game uses FPS Reforge as its player.** Monolith as a standalone asset may ship a stripped-down controller.
- **The seam between geometry and behavior is data,** not code: kits carry no code; gameplay markers say what
  placements do.
- **Separate packages where possible,** geometry apart from behavior. Which pieces become separate products is decided
  at release.
- **Collision:** derived from the render mesh, written as one `-colonly` mesh per piece (Godot reads it natively); three
  collision modes (Per Piece, Combined Static, Fully Combined Static), also at runtime.
- **Lightmap UVs in kits now,** before baking starts.
