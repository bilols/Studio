# KitFactory

**What:** the reusable kit factory (API-generated Blender pieces, theme contracts, QA tools, Claude skills) and its first
theme, Grease Blocks: Monolith (sci-fi brutalist, Unity first).
**Where:** `C:\Dev\KitFactory`, `bilols/KitFactory`. Managed from the Claude project "Grease Blocks API Driven".
Session files in `docs/sessions/`.

**Stands (2026-11-16):** Monolith generates Free, Slots and Interior layouts with doors, keycards and an exit; Bill's
interior materials are in. Latest: the actor contract, the surface check (no missing faces), and gameplay markers (the
data seam). 590 generated levels clean; 15 of 15 Play Mode tests.

**Cleanup (2026-12-18):** about 9 GB of ignored residue deleted: working screenshots and scratch in `reference/`, the
Monolith reference study material (Quake Brutalist Jam and Brutalist Volumes sources and screenshots), generator test
output and QA logs. Kit exports kept. Rules moved to `AGENTS.md` with the cleanup rule; `CLAUDE.md` loads it.
Three commits to push (Bill).

**Core (2026-12-19):** Monolith's doors, gates, keycards and exit use `com.greaseblocks.gameplay`; KitCore's duplicates
are deleted. Report: `docs/sessions/2026-12-19_core_stage3_report.md`. Bill plays a Monolith level.

**Next:** cleanup plan step 5: move Monolith's doors, keys and exit onto `GreaseBlocksCore` and remove KitCore's
duplicates. Then the level build core (collision modes, `-colonly`, lightmap UVs, staged builds).

**Watch for in game testing:** one-way drops (a story down with no stair back up).
