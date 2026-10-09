# Crafting

Almost every secret block starts from two crafted items: **Camouflage Paste** and the **Dummy Block**. Make those first, then turn a Dummy Block into the secret version of a vanilla block by crafting the two together.

- Most recipes are shapeless: put the ingredients anywhere in the grid.
- Shapeless recipes with two or three ingredients also fit in your inventory's 2×2 grid. The 3×3 recipes need a crafting table.
- Every recipe makes one item unless it says otherwise.
- "Any wooden" means any of the nine vanilla woods: oak, spruce, birch, jungle, acacia, dark oak, mangrove, crimson or warped.

To learn how a crafted block picks up its look, see [How disguises work](How-Disguises-Work).

## Camouflage Paste

Makes **9** Camouflage Paste. Shaped, 3×3:

```
Dye   Dye        Dye
Dye   Clay Ball  Dye
Dye   Dye        Dye
```

- 8 dyes around 1 Clay Ball.
- Each dye can be any of the 16 colors. They do not have to match.

## Dummy Block

Makes **4** [Dummy Blocks](Building-Blocks). Shaped, 3×3:

```
Wool   Paste  Wool
Paste  Wool   Paste
Wool   Paste  Wool
```

- 5 wool and 4 Camouflage Paste: wool in the corners and the center, paste on the four edges.
- The wool can be any color, and the colors do not have to match.
- A Dummy Block on its own crafts nothing.

## Building Blocks

See [Building Blocks](Building-Blocks).

### Ghost Block

Makes **4** Ghost Blocks. Shaped, 3×3:

```
Scaffolding  Paste        Scaffolding
Paste        Scaffolding  Paste
Scaffolding  Paste        Scaffolding
```

- 5 Scaffolding and 4 Camouflage Paste, laid out like the Dummy Block recipe.

### Shapeless building blocks

| Result | Ingredients |
|---|---|
| Secret Stairs | Dummy Block + any stairs (wood, stone, brick, copper and every other vanilla stairs) |
| Secret Slab | Dummy Block + any slab (wood, stone, brick, copper and every other vanilla slab) |
| One Way Glass | Dummy Block + Camouflage Paste + Glass |
| Secret Clamber | Ghost Block + Ladder |

- The Secret Clamber is made from a Ghost Block, not a Dummy Block.

## Doors and Trapdoors

See [Doors and Trapdoors](Doors-and-Trapdoors).

| Result | Ingredients |
|---|---|
| Secret Door | Dummy Block + any wooden door |
| Secret Iron Door | Dummy Block + Iron Door |
| Secret Trapdoor | Dummy Block + any wooden trapdoor |
| Secret Iron Trapdoor | Dummy Block + Iron Trapdoor |

## Buttons and Levers

See [Buttons and Levers](Buttons-and-Levers).

| Result | Ingredients |
|---|---|
| Secret Button | Dummy Block + any wooden button |
| Secret Stone Button | Dummy Block + Stone Button or Polished Blackstone Button |
| Secret Lever | Dummy Block + Lever |
| Torch Lever | Torch + Lever |

- The Torch Lever needs no Dummy Block. One Torch Lever places on the floor or on a wall, like a torch.

## Pressure Plates

See [Pressure Plates](Pressure-Plates).

| Result | Ingredients |
|---|---|
| Secret Pressure Plate | Dummy Block + any wooden pressure plate |
| Secret Player Pressure Plate | Dummy Block + Stone Pressure Plate or Polished Blackstone Pressure Plate |
| Secret Light Weighted Pressure Plate | Dummy Block + Light Weighted Pressure Plate |
| Secret Heavy Weighted Pressure Plate | Dummy Block + Heavy Weighted Pressure Plate |

## Secret Redstone

See [Secret Redstone](Secret-Redstone).

| Result | Ingredients |
|---|---|
| Secret Redstone Dust | Dummy Block + Redstone Dust |
| Secret Redstone Wire | Dummy Block + Redstone Dust + Redstone Torch |
| Secret Repeater | Dummy Block + Redstone Repeater |
| Secret Comparator | Dummy Block + Redstone Comparator |

## Sensors

See [Sensors](Sensors).

| Result | Ingredients |
|---|---|
| Secret Observer | Dummy Block + Observer |
| Secret Daylight Detector | Dummy Block + Daylight Detector |
| Secret Sculk Sensor | Dummy Block + Sculk Sensor |

- A Sculk Sensor drops itself only when mined with Silk Touch, so you need Silk Touch to collect one for this recipe.

## Containers

See [Containers](Containers).

| Result | Ingredients |
|---|---|
| Secret Chest | Dummy Block + Chest |
| Secret Trapped Chest | Dummy Block + Trapped Chest |
| Secret Dispenser | Dummy Block + Dispenser |
| Secret Dropper | Dummy Block + Dropper |
| Secret Hopper | Dummy Block + Hopper |

## Pistons and Gates

See [Pistons and Gates](Pistons-and-Gates).

| Result | Ingredients |
|---|---|
| Secret Piston | Dummy Block + Piston |
| Secret Sticky Piston | Dummy Block + Sticky Piston |
| Secret Gate | Dummy Block + Piston + Redstone Dust |

- The Secret Gate needs the Redstone Dust. A Dummy Block and a Piston alone make a Secret Piston.
- **Secret Gate Segments** have no item and cannot be crafted. A Secret Gate builds them, and they drop nothing when broken.
- The **Secret Piston Head** has no item either. It appears when a Secret Piston or Secret Sticky Piston pushes out, and drops nothing.

## Tools

See [Tools](Tools).

### Secret Goggles

Makes **1** pair of Secret Goggles. Shaped, 3×3:

```
Eye of Ender     Paste              Prismarine Shard
Paste            Heart of the Sea   Paste
Prismarine Shard Paste              Eye of Ender
```

- 2 Eyes of Ender, 4 Camouflage Paste, 2 Prismarine Shards and 1 Heart of the Sea.
- The Heart of the Sea goes in the center, with paste on the four edges and the Eyes of Ender in opposite corners.
- The mirrored layout (Eyes of Ender top right and bottom left) works too.
- You can also find Secret Goggles in End City chests: each chest has a 10% chance to hold a pair.

### Switch Probe

Makes **1** Switch Probe. Shaped:

```
Secret Goggles
Trident
```

- The Secret Goggles go directly above the Trident, in any column.
- It fits in your inventory's 2×2 grid.
- The recipe uses up the Secret Goggles.

### Rotator Probe

The Rotator Probe has no recipe. Hold a Switch Probe, sneak and use it while pointing at nothing (at the sky, for example), and it becomes a Rotator Probe. Do the same to switch back.

- The probe forgets any block it had stored when you switch it.
- The Rotator Probe is also in the Secret Blocks tab of the creative inventory.

### Builder's Goggles and Camouflage Wand

These two have no recipe and are not found in chests. Get them from the Secret Blocks tab of the creative inventory, or with `/give`.

## For commands

The item ids, for `/give` and other commands. For example: `/give @p secretblocks:camouflage_wand`

- Camouflage Paste: `secretblocks:camouflage_paste`
- Dummy Block: `secretblocks:solid_block`
- Ghost Block: `secretblocks:ghost_block`
- Secret Stairs: `secretblocks:stair_block`
- Secret Slab: `secretblocks:slab_block`
- One Way Glass: `secretblocks:one_way_glass`
- Secret Clamber: `secretblocks:secret_clamber`
- Secret Door: `secretblocks:door_block`
- Secret Iron Door: `secretblocks:iron_door_block`
- Secret Trapdoor: `secretblocks:trapdoor_block`
- Secret Iron Trapdoor: `secretblocks:iron_trapdoor_block`
- Secret Button: `secretblocks:wooden_button`
- Secret Stone Button: `secretblocks:stone_button`
- Secret Lever: `secretblocks:secret_lever`
- Torch Lever: `secretblocks:torch_lever`
- Secret Pressure Plate: `secretblocks:pressure_plate`
- Secret Player Pressure Plate: `secretblocks:player_pressure_plate`
- Secret Light Weighted Pressure Plate: `secretblocks:light_weighted_pressure_plate`
- Secret Heavy Weighted Pressure Plate: `secretblocks:heavy_weighted_pressure_plate`
- Secret Redstone Dust: `secretblocks:secret_redstone`
- Secret Redstone Wire: `secretblocks:secret_redstone_wire`
- Secret Repeater: `secretblocks:secret_repeater`
- Secret Comparator: `secretblocks:secret_comparator`
- Secret Observer: `secretblocks:secret_observer`
- Secret Daylight Detector: `secretblocks:secret_daylight_detector`
- Secret Sculk Sensor: `secretblocks:secret_sculk_sensor`
- Secret Chest: `secretblocks:secret_chest`
- Secret Trapped Chest: `secretblocks:secret_chest_trapped`
- Secret Dispenser: `secretblocks:secret_dispenser`
- Secret Dropper: `secretblocks:secret_dropper`
- Secret Hopper: `secretblocks:secret_hopper`
- Secret Piston: `secretblocks:secret_piston`
- Secret Sticky Piston: `secretblocks:secret_sticky_piston`
- Secret Gate: `secretblocks:secret_gate`
- Secret Goggles: `secretblocks:secret_goggles`
- Switch Probe: `secretblocks:switch_probe`
- Rotator Probe: `secretblocks:switch_probe_rotation_mode`
- Builder's Goggles: `secretblocks:builders_goggles`
- Camouflage Wand: `secretblocks:camouflage_wand`
