# Compatibility

Which version of each shared package a product needs. A product ships the newest package version any of its users
could also have from another product.

| Product | Unity | GreaseBlocksCore gameplay | Level build core |
|---|---|---|---|
| Grease Blocks (classic) | 6000.3 | 1.0.0 (local path, since 2026-12-19) | (planned) |
| FPS Reforge | 6000.3 | 1.0.0 (local path, since 2026-12-19) | n/a |
| Monolith (KitFactory) | 6000.3.21f1 | (planned: 1.0.0) | (planned) |
| Dungeon Builder | 6000.3 | (later) | (later) |

The gameplay package is `com.greaseblocks.gameplay` in `C:\Dev\GreaseBlocksCore`. FPS Reforge still vendors the level
runtime, import rules and test scenes as `com.greaseblocks.kit` 0.7.0 (`Tools/greaseblocks/sync_kit.py`), but no longer
the gameplay scripts. KitFactory has its own KitCore until stage 3 of `plans/2026-12-19_greaseblocks_core.md`.
