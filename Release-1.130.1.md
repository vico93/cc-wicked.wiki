# CC: Wicked 1.130.1 (Minecraft 26.4.1)

Small follow-up to [1.130.0](https://github.com/vico93/cc-wicked/releases/tag/v26.4-1.130.0), adding opt-in chunk loading. See the [wiki](https://github.com/vico93/cc-wicked/wiki) for how CC: Wicked differs from CC:Tweaked.

## What's new

- **Opt-in chunk loading for computers and robots.** Two new server config options, both **off by default**:
  - `computer.chunk_loading` — normal block computers keep their own chunk loaded. Command computers are excluded.
  - `turtle.chunk_loading` — robots keep the chunk they are in loaded while present in it.
- Each device only forces its own current chunk. Tickets are aggregated per dimension/chunk, released cleanly when a device is broken, removed or the option is turned off, and reconciled on config reload and server restart so nothing leaks.
- Activation is lazy: a pre-existing device in an unloaded chunk starts forcing it once that chunk loads for any reason (a player nearby, spawn chunks, another force-load). Devices already forcing chunks before a restart come back loaded with the server.
- Robot movement rules are unchanged: moving into a new chunk still requires the destination chunk to be loaded.

## Compatibility

- Minecraft 26.4.1, Fabric (priority) and NeoForge (best effort).
- No Lua API changes, no new items or blocks; existing worlds and programs keep working. With both options off (the default), behaviour is identical to 1.130.0.

## Known issues

- A few optional GameTests fail upstream-style (`loot_test.chest_contains_disk`, `turtle_test.place_use_reach_limit`, and `inventory_test.brewing_stand_item_limit` on NeoForge); all required tests pass on both loaders.
- Create compatibility is dormant until Create publishes a 26.4 build.
