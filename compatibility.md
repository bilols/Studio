# Compatibility

Which version of each shared package a product needs. A product ships the newest package version any of its users
could also have from another product.

| Product | Unity | GreaseBlocksCore gameplay | Level build core |
|---|---|---|---|
| Grease Blocks (classic) | 6000.3 | 1.2.1 (local path) | (planned) |
| FPS Reforge | 6000.3 | 1.2.1 (local path; its kit says 1.0.0 minimum) | n/a |
| Monolith (KitFactory) | 6000.3.21f1 | 1.2.0 (local path; KitCore needs 1.2.0) | (planned) |
| Dungeon Builder | 6000.3 | (later) | (later) |

The gameplay package is `com.greaseblocks.gameplay` in `C:\Dev\GreaseBlocksCore`. FPS Reforge still vendors the level
runtime, import rules and test scenes as `com.greaseblocks.kit` 0.7.0 (`Tools/greaseblocks/sync_kit.py`), but no longer
the gameplay scripts. KitFactory's KitCore no longer has its own doors, keys, exit or actor contract.

Package versions: 1.0.0 the move out of Grease Blocks; 1.1.0 adds `IGBKeyConsumer`; 1.2.0 fixes doors staying open after
an actor warps out of their trigger; 1.2.1 stops a crusher hitting an actor that warped out from under it. All three projects use the package by path, so all three have 1.2.1. How to make a
version and how a product ships its copy: `C:\Dev\GreaseBlocksCore\RELEASING.md`. Every product ships it unchanged
in `Assets/GreaseBlocks/Gameplay`.
