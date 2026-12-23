# CC: Wicked 1.131.0 (Minecraft 26.4.1)

Vanilla weapon upgrades and entity detection for robots. See the [wiki](https://github.com/vico93/cc-wicked/wiki) for how CC: Wicked differs from CC:Tweaked.

## What's new

- **New robot upgrades:** bow, crossbow, mace, spears (copper, iron, golden, diamond, netherite), trident (melee) and shears — each with recipe, model and adjective, following the existing material-tier durability rules. Bow/crossbow/mace/trident are enchantable and consume durability only when enchanted.
- **Options table for `turtle.use()`** (and `useUp`/`useDown`), keeping the old shortcut working:

  ```lua
  turtle.use("right")                                       -- unchanged
  turtle.use({ side = "right", power = 1, elevation = 15 }) -- aim!
  ```

  `power` is 0.1–1 (default 1), `elevation` is degrees, positive up (default 0). Ranged actions live in `use()`, melee in `attack()`.
- **Bow:** draw-and-fire in one robot action, arrows from the selected slot only (your script manages swapping). Infinity, tipped and spectral arrows behave as vanilla.
- **Crossbow:** first `use()` loads an arrow or firework rocket from the selected slot, second `use()` fires it regardless of the selected slot. Multishot, Piercing and Quick Charge preserved; `getEquippedLeft()`/`getEquippedRight()` now report a `charged` boolean. Charge persists across unequip/re-equip.
- **Mace, spears, trident:** melee via `attack()` with vanilla base damage (mace 6, spears 1–5 by material, trident 9) at normal robot reach. No smash or kinetic-charge bonuses.
- **Shears:** `use()` to shear (wool lands in the robot's inventory), `dig()` restricted to the vanilla shears-harvestable blocks. No melee.
- **`turtle.detectEntity([range])`** (plus `Up`/`Down`): returns `true, { name, distance, isPlayer, tamed }` for the nearest entity in the attack ray, or `false`. Range defaults to 1.5 blocks, up to 16 — rudimentary robot vision for guard programs that must not attack players or tamed wolves. Blocks obstruct the ray; chunks are never loaded by detection.
- Fixed `useUp()` aiming downward on Minecraft 26.4.1 (pitch clamp), and item-state write-back no longer depends on durability consumption.

## Compatibility

- Minecraft 26.4.1, Fabric (priority) and NeoForge (best effort).
- Existing programs keep working: `turtle.use()`, `turtle.use("left")`, `turtle.attack()` unchanged. Datapack tool definitions without the new optional `verbs` field keep all three actions.

## Known issues

- Trident throwing is not in yet (melee only); fishing rods, kinetic spear attacks and a guarded `attack()` are planned follow-ups. Detection and attack are separate commands, so an entity can still move into the ray between them.
- A few optional GameTests fail upstream-style (`loot_test.chest_contains_disk`, and `inventory_test.brewing_stand_item_limit` on NeoForge); all required tests pass on both loaders (159 per loader).
- Create compatibility is dormant until Create publishes a 26.4 build.
