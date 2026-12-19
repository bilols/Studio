# Compatibility

Which version of each shared package a product needs. A product ships the newest package version any of its users
could also have from another product.

| Product | Unity | GreaseBlocksCore gameplay | Level build core |
|---|---|---|---|
| Grease Blocks (classic) | 6000.3 | 1.0.0 (local path, since 2026-12-19) | (planned) |
| FPS Reforge | 6000.3 | 1.0.0 (local path, since 2026-12-19) | n/a |
| Monolith (KitFactory) | 6000.3.21f1 | (planned: 1.0.0) | (planned) |
| Dungeon Builder | 6000.3 | (later) | (later) |

The gameplay package is `com.greaseblocks.gameplay` in `C:\Dev\GreaseBlocksCore`. Today FPS Reforge still vendors the gameplay runtime from Grease Blocks as `com.greaseblocks.kit` 0.6.1
(`Tools/greaseblocks/sync_kit.py`), and KitFactory has its own KitCore. Both move to the package in stages 2 and 3 of
`plans/2026-12-19_greaseblocks_core.md`.
