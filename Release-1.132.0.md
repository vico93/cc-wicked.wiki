# CC: Wicked 1.132.0 (Minecraft 26.4.1)

Trident throwing, with Loyalty. See the [wiki](https://github.com/vico93/cc-wicked/wiki) for how CC: Wicked differs from CC:Tweaked.

## What's new

- **Robots can throw tridents** via `turtle.use()` (and `useUp`/`useDown`), with the options table for aiming:

  ```lua
  turtle.use({ side = "right", elevation = 15 }) -- throw!
  ```

  A successful throw transfers the actual trident to the projectile — exactly one physical trident exists at all times, and a failed throw leaves the upgrade untouched. Channeling behaves as vanilla. Riptide tridents are rejected before use (no spin attack).
- **Loyalty returns to the robot.** The returning trident steers to the robot's current position, even if it moved while the trident was out, and re-equips into the original side — or lands in the inventory, or drops, if that side is occupied. A replacement upgrade is never overwritten. Ownership survives chunk unloading and server restarts; if the robot is removed while its trident is out, the trident drops cleanly instead of being lost or duplicated.

## Compatibility

- Minecraft 26.4.1, Fabric (priority) and NeoForge (best effort).
- Existing programs keep working. Trident melee via `turtle.attack()` is unchanged; throwing is the new `use()` behavior.

## Known issues

- Fishing rods, kinetic spear attacks and a guarded `attack()` are planned follow-ups. Detection and attack are separate commands, so an entity can still move into the ray between them.
- A few optional GameTests fail upstream-style (`loot_test.chest_contains_disk`, and `inventory_test.brewing_stand_item_limit` on NeoForge); all required tests pass on both loaders (163 per loader).
- Create compatibility is dormant until Create publishes a 26.4 build.
