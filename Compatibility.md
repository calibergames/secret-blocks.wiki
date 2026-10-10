# Compatibility

## Requirements

- Minecraft 1.19.2
- Fabric Loader 0.14.21 or later
- Fabric API

## Sodium needs Indium

Secret blocks draw their disguises through the Fabric Rendering API. Fabric's own renderer has it built in. Sodium replaces that renderer, and **Indium** adds the API back.

- With Sodium, install Indium too.
- Without Indium, Sodium cannot draw secret blocks, and they would be invisible.
- So the game refuses to start with Sodium and no Indium. It stops before the window opens, with a message that says Secret Blocks needs Indium and links to it.
- To fix it, install Indium for Minecraft 1.19.2, or remove Sodium.
- Works with Sodium 0.4.4 and Indium 1.0.9.
- Without Sodium you need nothing extra.

## Shader packs (Iris)

- Secret blocks draw normally under a shader pack. Their disguises look like the rest of the world.
- Iris runs on Sodium, so you need Indium with it too.
- The [Builder's Goggles](Tools) still work under a shader pack. Each secret block shows as a light glass ghost instead of a faded copy of its disguise. The light-blue outline and the real block inside look the same as without a pack.

## Connected textures (Continuity)

- Secret blocks work with **Continuity** and connected-texture resource packs. A secret block disguised as glass joins up with real glass and with other secret glass around it, as real glass would, so a secret block in a glass wall shows no border.
- Other blocks a pack connects, bookshelves for one, join up the same way.
- Works with Continuity 2.0.x, with or without Sodium and Indium. With another version of Continuity, secret blocks still join up with each other and with real blocks around them, but real blocks may not join up toward a secret block, so it can show a border on that side.
- Faces turned with the Rotator Probe, or showing another side of their block, do not join up.

## Carpet

- Secret Blocks works alongside **Carpet** (tested with Carpet 1.4.84 for 1.19.2). Pistons move secret blocks with their disguises, as they do without it.
- Carpet's `movableBlockEntities` rule has not been tested with secret blocks.

## Multiplayer and servers

- Install Secret Blocks on the server and on every player's game.
- The server picks every disguise and sends it to each player who can see the block. Everyone sees the same look.
- Disguises stay the same after a player leaves and joins again, and after the server restarts.
- Changes made with the [Switch Probe](Tools), Rotator Probe or Camouflage Wand are made on the server, so every player sees them.
- The Camouflage Wand works only for players in creative mode and for operators.
- The Secret Goggles and Builder's Goggles change only what their wearer sees.
- Secret blocks hide things from sight only. Every player's game knows which blocks are secret and what they really are. The F3 debug screen, for example, names the block you are looking at.

## Worlds from Secret Blocks 1.2.0

- Worlds made with Secret Blocks 1.2.0 load in this version.
- Secret blocks keep their disguises, and Secret Chests keep their contents.
- In 1.2.0, hoppers and droppers could push items into plain secret blocks, where they were lost. Those items drop when you break the block.
