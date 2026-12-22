# CC: Wicked 1.130.0 (Minecraft 26.4.1)

CC: Wicked is an AI-assisted fork of CC:Tweaked. This release collects the fork's first round of changes on top of the 26.4.1 port. See the [wiki](https://github.com/vico93/cc-wicked/wiki) for how it differs from CC:Tweaked.

## Highlights

- **Robots, not turtles.** Turtles are renamed to robots in display names (Robô in pt-BR, Robot in en-US, equivalents in other languages). Internal IDs are unchanged, so existing programs and data keep working.
- **No more advanced/golden tier.** The advanced computer, pocket computer and robot are gone; the regular ones now have colour terminals, mouse input and the 100,000 robot fuel limit. Recipes were redesigned around circuit-board-like materials (iron, copper, gold, quartz, redstone, glass pane), and the robot recipe accepts any container in the new `computercraft:robot_containers` tag (chests, trapped chests, barrels, shulker boxes, copper chests).
- **`turtle.use()` is finally here.** New `turtle.use()`, `turtle.useUp()` and `turtle.useDown()` perform a real right-click with the equipped tool (`"left"`/`"right"`) or with the selected inventory item (`"inventory"`): shovels make grass paths, hoes till, axes strip logs, buckets fill and empty. `turtle.dig()` is now purely left-click and only breaks blocks — no more accidental grass paths. `turtle.place()` keeps working and falls back to the inventory use path for usable non-placeable items. (This was first requested upstream in 2018.)
- **Native tool sets for robots.** Copper, iron, golden, diamond and netherite tool upgrades (sword, axe, pickaxe, shovel, hoe) are built in, each tier behaving according to its material: netherite never consumes durability, diamond/iron/golden consume only when enchanted, copper rejects enchanted tools and always consumes.
- **Parrots dance to `dj`.** Parrots near a disk drive playing a record dance, just like near a jukebox.
- **REI instead of JEI.** JEI integration was removed; REI is the recipe viewer (Fabric). Core libraries were updated to the versions shipping with Minecraft 26.4.

## Compatibility

- Minecraft 26.4.1, Fabric (priority) and NeoForge (best effort).
- Mod ID and Java packages are unchanged from CC:Tweaked (`computercraft`, `dan200.computercraft.*`); advanced-variant items/blocks no longer exist, so worlds containing them will lose those blocks.
- Advanced monitors, ender modems and command computers are unchanged in this release.

## Known issues

- A few optional GameTests fail upstream-style (`loot_test.chest_contains_disk`, `turtle_test.place_use_reach_limit`, and `inventory_test.brewing_stand_item_limit` on NeoForge); all required tests pass on both loaders.
- Create compatibility is dormant until Create publishes a 26.4 build.
