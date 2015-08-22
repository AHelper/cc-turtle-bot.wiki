Schematic files are formatted so that turtles can easily process them, but are read in from Python.

## Format
The schematic is made up of multiple parts.  The building is specified with a Yaml file accompanied by an octree storing all blocks.

## Yaml
```
name: <str, name of building>
mk: <int, mk>
size: <dict>
  x: <int, length in blocks x16>
  y: <int, height in blocks>
  z: <int, length in blocks x16>
depth: <int, blocks below ground level to start>
octree: <str, path to octree>
block_map:
  <str, MC block name>: <int, octree id>
tags:
  <str, unique name>: <dict>
    x: <int, pos>
    y: <int, pos>
    z: <int, pos>
    type: <str, tag type>
```

## Tags
* `spawn`
This indicates a place where turtles are placed and activated.  Mainly next to a floppy drive in a settlement.
* `floppy`
Mainly for use with a floppy drive, indicates that a floppy should be placed in this container with boot1 loaded.
* `chest`
Indicates a chest should be used as an inventory space
* `miner_home`
Indicates a home for a mining turtle
* `crafting_home`
Indicates a home for a crafting turtle (usually the crafting turtle crafts at home)
* `forester_home`
Indicates a home for a forestry turtle
* `tree_dense_sapling`
A sapling that has no space requirements should get planted here
* `tree_sparse_sapling`
A sapling that requires space around it to grow should get planted here
* `furnace`
Indicates a furnace that should be used for smelting