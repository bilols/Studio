# Compatibility

Which version of each shared package a product needs. A product ships the newest package version any of its users
could also have from another product.

| Product | Unity | GreaseBlocksCore gameplay | Level build core |
|---|---|---|---|
| Grease Blocks (classic) | 6000.3 | (planned: 1.0.0) | (planned) |
| FPS Reforge | 6000.3 | (planned: 1.0.0) | n/a |
| Monolith (KitFactory) | 6000.3.21f1 | (planned: 1.0.0) | (planned) |
| Dungeon Builder | 6000.3 | (later) | (later) |

Today FPS Reforge vendors the gameplay runtime from Grease Blocks as `com.greaseblocks.kit` 0.6.1
(`Tools/greaseblocks/sync_kit.py`), and KitFactory has its own KitCore. Both move to `GreaseBlocksCore` in the cleanup
plan's steps 3 to 5.
