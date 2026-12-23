# Differences from CC: Tweaked

CC: Wicked started as a port of CC: Tweaked to Minecraft 26.4.1, then diverged on purpose. The mod id (`computercraft`), Java packages and most of the Lua API are unchanged, so datapacks and scripts mostly carry over. What changed:

## Robots, not turtles

Turtles are called **robots** in every language. Internal ids still say `turtle` — only display names changed.

## No advanced variants

The golden "advanced" computer, pocket computer and robot are gone. The single surviving computer/robot has the advanced functionality: colour terminal, mouse input, and the higher robot fuel limit (100,000). The advanced monitor and ender modem remain.

## New recipes

Recipes were redesigned with more modern materials. For example, the computer is now crafted from iron, quartz, copper, redstone, gold and a glass pane — no more stone box. The robot recipe accepts any container in the `computercraft:robot_containers` tag (chests, trapped chests, barrels, shulker boxes, copper chests). Disk drives are built around a jukebox; speakers around a note block.

## Native tool sets

Robots accept tools of every vanilla material — copper, iron, golden, diamond and netherite, five tools each — not just diamond. Each material behaves according to its quality: netherite tools are enchantable and never consume durability; diamond, iron and golden tools consume durability only when enchanted; copper tools reject enchantments and always consume durability. Wooden and stone tools are deliberately not supported: you have to mine before your robot can.

Damage scales with the tool's vanilla attack damage.

## turtle.use()

`turtle.use()`, `turtle.useUp()` and `turtle.useDown()` perform a right-click action, separate from `dig()` which now only breaks blocks. A shovel robot makes grass paths with `use()` and breaks grass blocks with `dig()` — no more ambiguity. The optional side argument accepts `"left"`, `"right"`, or `"inventory"` (use the selected inventory item). `place()` still exists and falls back to using the item when it cannot be placed.

## Opt-in chunk loading

Computers and robots can keep their own chunk loaded, controlled by two server config options, both off by default: `computer.chunk_loading` (normal block computers only; command computers are excluded) and `turtle.chunk_loading` (robots). Activation is lazy: a device in an unloaded chunk starts forcing it once that chunk loads for any reason, and devices already forcing chunks before a restart come back loaded with the server. With both options off, behaviour matches CC: Tweaked.

## Weapon upgrades and entity detection

Robots can equip a bow, crossbow, mace, spears (copper to netherite), trident and shears. Ranged actions use an options table: `turtle.use({ side = "right", power = 1, elevation = 15 })`, with ammunition from the selected slot only; the crossbow loads on one `use()` and fires on the next, and `getEquippedLeft()`/`getEquippedRight()` report its `charged` state. `turtle.detectEntity([range])` (plus `Up`/`Down`, up to 16 blocks) returns `true, { name, distance, isPlayer, tamed }` or `false`, so guard robots can tell players and tamed wolves from hostiles.

Robots throw tridents with `turtle.use()` (aim with the options table elevation). Loyalty tridents return to the robot, re-equipping into the original side or falling back to inventory/drop; Riptide is rejected.

## Other changes

- Parrots dance near a disk drive playing a record, like they do near jukeboxes.
- REI is the supported recipe viewer; JEI support was removed.
- Upstream publishing, Crowdin and CI infrastructure were removed; this isn't aiming to be a "production" fork, and was developed mostly for personal purposes.
