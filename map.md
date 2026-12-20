# Project map

Tools make kits; kits are data; shared code reads them.

## Layers

| Layer | Projects | Sold? |
|---|---|---|
| Tools that make the kits | KitFactory, MaterialGenerator, ImagePrompter, MeshLathe | No (internal) |
| Kits: geometry and data, no code | Monolith (from KitFactory), Dungeon Builder, Grease Blocks (classic) | Yes |
| Code packages that read the kits' data | GreaseBlocksCore: the gameplay package, later the level build core | Shared, in every kit |
| Player and weapons | FPS Reforge | Yes |
| What gets played | The game (Unity first, FPS Reforge as its player); Godot ports trail the Unity work | Yes |

**The seam is data.** A kit describes itself: what each piece is (the kit manifest: parts, colliders, lights) and what
each placement does in a level (gameplay markers: a door here, locked with the blue key). Shared code reads that data.
A kit never depends on a particular runtime.

**Shared code ships in every kit,** the same files and IDs each time, so two products in one buyer's project overwrite
identical files instead of conflicting. One version number; `compatibility.md` says which is needed.

**FPS Reforge** plugs into the gameplay package through the actor contract (`IGBActor`), which it already implements.

## Repos

| Repo | Folder | Holds | Managed from |
|---|---|---|---|
| `bilols/Studio` | `C:\Dev\Studio` | This hub | KitFactory chat |
| `bilols/GreaseBlocksCore` (planned) | `C:\Dev\GreaseBlocksCore` | Gameplay package; later the level build core | KitFactory chat, with Bill's OK per repo touched |
| `bilols/GreaseBlocks` (after merge) | `C:\Dev\Grease Blocks` | Classic kit: Blender, docs, Unity | Grease Blocks ChatGPT project |
| `bilols/DungeonBuilder` (renamed from QuakeGeo) | `C:\Dev\DungeonBuilder` | Dungeon kit | Its own chat (to restart) |
| `bilols/KitFactory` | `C:\Dev\KitFactory` | Kit factory, skills, Monolith | Claude project "Grease Blocks API Driven" |
| `bilols/FPSReforge` | `C:\Dev\FPS Reforge\Unity\FPSReforge` | Unity player and weapons framework | FPS Reforge ChatGPT project |
| `bilols/GreaseBlocksGodot`, `bilols/FPSReforgeGodot` | `C:\Dev\Grease Blocks Godot`, `C:\Dev\FPS Reforge Godot` | Godot ports | Godot ChatGPT project |

Side tools (`C:\Dev\ImagePrompter`, `C:\Dev\MaterialGenerator`, `C:\Work\MeshLathe`) stay as they are. Old prototypes
go to `_archive` until they're mined.

## How work is done

Bill manages each project from a chat workspace (ChatGPT for Grease Blocks, FPS Reforge and the Godot pair; Claude for
KitFactory). The work itself is done by Claude Code agents on Bill's PC, and by Bill. Agents commit their own work, with
Bill's permission; Bill pushes to GitHub.
