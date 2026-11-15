# Compatibility

## Requirements

| Download | Loaders | Minecraft | Also needs |
|---|---|---|---|
| `secret-blocks-fabric-26.3-2.2.0` | Fabric, Quilt | 26.3 | Fabric Loader 0.19.5 or later, or Quilt Loader 0.30.2 or later; Fabric API 0.160.5 or later |
| `secret-blocks-neoforge-26.3-2.2.0` | NeoForge | 26.3 | NeoForge 26.3.0.76 or later |
| `secret-blocks-forge-26.3-2.2.0` | Forge | 26.3 | Forge 66.1.0 or later |
| `secret-blocks-fabric-26.2-2.2.0` | Fabric, Quilt | 26.2 | Fabric Loader 0.19.5 or later, or Quilt Loader 0.30.2 or later; Fabric API 0.152.0 or later |
| `secret-blocks-neoforge-26.2-2.2.0` | NeoForge | 26.2 | NeoForge 26.2.0.90 or later |
| `secret-blocks-forge-26.2-2.2.0` | Forge | 26.2 | Forge 65.1.0 or later |
| `secret-blocks-fabric-26.1.2-2.2.0` | Fabric, Quilt | 26.1.1, 26.1.2 | Fabric Loader 0.19.5 or later, or Quilt Loader 0.30.2 or later; Fabric API 0.145.3 or later |
| `secret-blocks-neoforge-26.1.2-2.2.0` | NeoForge | 26.1.2 | NeoForge 26.1.2.114 or later |
| `secret-blocks-forge-26.1.2-2.2.0` | Forge | 26.1.2 | Forge 64.1.0 or later |
| `secret-blocks-fabric-1.21.11-2.2.0` | Fabric, Quilt | 1.21.11 | Fabric Loader 0.19.5 or later, or Quilt Loader 0.30.2 or later; Fabric API 0.140.0 or later |
| `secret-blocks-neoforge-1.21.11-2.2.0` | NeoForge | 1.21.11 | NeoForge 21.11.42 or later |
| `secret-blocks-forge-1.21.11-2.2.0` | Forge | 1.21.11 | Forge 61.2.0 or later |
| `secret-blocks-fabric-1.21.4-2.2.0` | Fabric, Quilt | 1.21.4 | Fabric Loader 0.19.5 or later, or Quilt Loader 0.30.2 or later; Fabric API 0.119.4 or later |
| `secret-blocks-neoforge-1.21.4-2.2.0` | NeoForge | 1.21.4 | NeoForge 21.4.121 or later |
| `secret-blocks-forge-1.21.4-2.2.0` | Forge | 1.21.4 | Forge 54.1.0 or later |
| `secret-blocks-fabric-1.21.1-2.2.0` | Fabric, Quilt | 1.21, 1.21.1 | Fabric Loader 0.19.5 or later, or Quilt Loader 0.30.2 or later; Fabric API 0.100.5 or later |
| `secret-blocks-neoforge-1.21.1-2.2.0` | NeoForge | 1.21, 1.21.1 | NeoForge 21.0.143 or later (1.21), or NeoForge 21.1 (1.21.1) |
| `secret-blocks-forge-1.21.1-2.2.0` | Forge | 1.21.1 | Forge 52.1.2 or later |
| `secret-blocks-fabric-1.20.1-2.2.0` | Fabric, Quilt | 1.20, 1.20.1 | Fabric Loader 0.19.5 or later, or Quilt Loader 0.30.2 or later; Fabric API 0.83.0 or later (on Quilt, Fabric API or Quilted Fabric API) |
| `secret-blocks-neoforge-1.20.1-2.2.0` | NeoForge, Forge | 1.20.1 | NeoForge 47.1, or Forge 47.1 or later |
| `secret-blocks-1.19.2-2.2.0` | Fabric | 1.19.2 | Fabric Loader 0.14.21 or later; Fabric API |

- Minecraft 26.1 and later need Java 25.
- From 2.2.0 the Fabric download for 1.20.1 and later needs Fabric Loader 0.19.5 or later (Quilt Loader 0.30.2 or later). Earlier versions of the mod ran on older loaders.
- Minecraft versions not in this table have no download.

## Sodium (Fabric and Quilt; NeoForge from 1.21.1)

On **Minecraft 1.21 and later**, Sodium 0.6 and later draw secret blocks by themselves: you need nothing extra. Tested with:

| Minecraft | Sodium | Loaders |
|---|---|---|
| 26.3 | 0.9.3 (beta 5) | Fabric, NeoForge |
| 26.1.2, 26.2 | 0.9.2 | Fabric, NeoForge |
| 1.21.11 | 0.8.14 | Fabric, NeoForge |
| 1.21.4 | 0.6.13 | Fabric, NeoForge |
| 1.21.1 | 0.8.13 | Fabric, Quilt, NeoForge |

On **1.20.1 and 1.19.2**, Sodium needs **Indium**:


Secret blocks draw their disguises through the Fabric Rendering API. Fabric's own renderer has it built in. Sodium replaces that renderer, and **Indium** adds the API back.

- With Sodium, install Indium too.
- Without Indium, Sodium cannot draw secret blocks, and they would be invisible.
- So the game refuses to start with Sodium and no Indium. It stops before the window opens, with a message that says Secret Blocks needs Indium and links to it.
- To fix it, install Indium for your Minecraft version, or remove Sodium.
- Works with Sodium 0.4.4 and Indium 1.0.9 (1.19.2), and Sodium 0.5.13 and Indium 1.0.36 (1.20.1).
- Without Sodium you need nothing extra.

## Embeddium (NeoForge and Forge)

- Secret blocks draw normally with **Embeddium**. Nothing else is needed.
- Tested with Embeddium 0.3.31 on NeoForge 47.1.106, and on Forge 47.4.26 alongside Sinytra Connector (Minecraft 1.20.1). On 1.21.1, Sodium runs on NeoForge itself (above); neither has a Forge build for 1.21.1.

## Shader packs (Iris, Oculus)

- Secret blocks draw normally under a shader pack (Iris on Fabric and Quilt, Oculus on NeoForge and Forge). Their disguises look like the rest of the world.
- Iris runs on Sodium, so on 1.20.1 and 1.19.2 you need Indium with it too. Tested with Iris 1.8.14 on Minecraft 1.21.1 (Fabric, Quilt and NeoForge).
- The [Builder's Goggles](Tools) still work under a shader pack. Each secret block shows as a light glass ghost instead of a faded copy of its disguise. The light-blue outline and the real block inside look the same as without a pack.
- On Minecraft 1.20.1 with Sodium, the Builder's Goggles show the same glass ghosts even without a shader pack.

## Connected textures

Secret blocks work with connected-texture mods and their resource packs. A secret block disguised as glass joins up with real glass and with other secret glass around it, as real glass would, so a secret block in a glass wall shows no border. Other blocks a pack connects, bookshelves for one, join up the same way.

Tested with:

| Minecraft | Loader | Mod |
|---|---|---|
| 26.2, 26.3 | Fabric | Continuity 3.0.1 |
| 26.1.2 | Fabric | Continuity 3.0.1 (beta 2) |
| 26.1.2 | NeoForge, Forge | Fusion 1.3.16 (with a Fusion resource pack, such as Fusion Connected Glass) |
| 1.21.11 | Fabric | Continuity 3.0.1 (beta 1) |
| 1.21.4 | Fabric | Continuity 3.0.0 |
| 1.21.1 | Fabric, Quilt | Continuity 3.0.0 |
| 1.21.1 | NeoForge, Forge | Fusion 1.3.16 (with a Fusion resource pack, such as Fusion Connected Glass) |
| 1.20.1 | Fabric, Quilt | Continuity 3.0.0 |
| 1.20.1 | NeoForge | Fusion 1.3.16 (with a Fusion resource pack, such as Fusion Connected Glass) |
| 1.20.1 | Forge | Continuity 3.0.0 through Sinytra Connector, except One Way Glass (below) |
| 1.19.2 | Fabric | Continuity 2.0.x |

- Not tested yet: Fusion on Forge 1.20.1 (the same download as NeoForge, so it is expected to work the same way); Fusion on 1.21.4, 1.21.11, 26.2 and 26.3; Continuity on Quilt from 1.21.4 on; and connected textures on Minecraft 1.20, 1.21 and 26.1.1.

- **One Way Glass** joins up too. From 2.0.1 (1.19.2) and 2.1.1 (1.20.1 and 1.21.1), the faces between One Way Glass blocks are hidden with or without a connected-texture mod, so a wall of them looks like one window from the glass side.
- **With Continuity on 1.21.11,** 2.1.2 joined a secret block's face only when the block's bottom face showed the same block, so One Way Glass with glass on one side did not join up. Fixed in 2.2.0.
- Faces turned with the Rotator Probe, or showing another side of their block, do not join up.
- Fusion reads only Fusion resource packs. A Continuity or OptiFine pack connects nothing under Fusion, not even real glass.
- **Continuity on Forge (through Sinytra Connector):** a secret block's face joins up only when the block's bottom face shows the same block, so One Way Glass does not join up there (the faces between One Way Glass blocks are still hidden). Fusion is the connected-texture mod to try on Forge.
- On 1.19.2 with a Continuity version other than 2.0.x, secret blocks still join up with each other and with real blocks around them, but real blocks may not join up toward a secret block, so it can show a border on that side.

## Carpet

- Secret Blocks works alongside **Carpet** (tested with Carpet 1.4.84 for 1.19.2, 1.4.112 for 1.20.1 and 1.4.147 for 1.21.1). Pistons move secret blocks with their disguises, as they do without it.
- With Carpet's `movableBlockEntities` rule turned on, pistons also move Secret Chests, with their contents. Before 2.0.1 (1.19.2) and 2.1.1 (1.20.1), a block pushed with the rule on lost its disguise.

## Multiplayer and servers

- Install Secret Blocks on the server and on every player's game, with the download for that loader.
- The server picks every disguise and sends it to each player who can see the block. Everyone sees the same look.
- Disguises stay the same after a player leaves and joins again, and after the server restarts.
- Changes made with the [Switch Probe](Tools), Rotator Probe or Camouflage Wand are made on the server, so every player sees them.
- The Camouflage Wand works only for players in creative mode and for operators.
- The Secret Goggles and Builder's Goggles change only what their wearer sees.
- Secret blocks hide things from sight only. Every player's game knows which blocks are secret and what they really are. The F3 debug screen, for example, names the block you are looking at.

## Worlds from earlier versions

- Worlds made with Secret Blocks 1.2.0 or 2.0.0 load in later versions, on any loader.
- Worlds from Minecraft 1.20.1 upgrade to 1.21.1, and worlds from 1.21.1 upgrade to 1.21.4, 1.21.11, 26.1.2, 26.2 and 26.3, with their secret blocks, disguises, container contents and locks. Back the world up first, as Minecraft asks.
- From Minecraft 1.21.4 on, Secret Redstone follows the default redstone rules; worlds with the experimental redstone setting are not supported.
- Secret blocks keep their disguises, and Secret Chests keep their contents.
- In 1.2.0, hoppers and droppers could push items into plain secret blocks, where they were lost. Those items drop when you break the block.
