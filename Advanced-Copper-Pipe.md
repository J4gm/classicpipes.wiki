**Advanced Copper Pipes** are a more powerful version of the regular [[Copper Pipe]], with an item filter and the ability to extract up to a stack at a time. They also come in an inverted variant with opposite redstone behaviour.

## Obtaining

Advanced Copper Pipes can be crafted in two ways:

```
   │   │
───┼───┼───
 C │ G │ C  -> Advanced Copper Pipe x8
───┼───┼───
   │ D │

C = Copper Ingot
G = Glass
D = Diamond (Netherite Ingot before version 1.0.9)

 P │ P │ P
───┼───┼───
 P │ D │ P  -> Advanced Copper Pipe x8
───┼───┼───
 P │ P │ P

P = Copper Pipe
D = Diamond (Netherite Ingot before version 1.0.9)
```

There are also two recipes for Inverted Advanced Copper Pipes:

```

 P │ P │ P
───┼───┼───
 P │ D │ P  -> Inverted Advanced Copper Pipe x8
───┼───┼───
 P │ P │ P

P = Inverted Copper Pipe
D = Diamond


 P │ P │ P
───┼───┼───
 P │ R │ P  -> Inverted Advanced Copper Pipe x8
───┼───┼───
 P │ P │ P

P = Advanced Copper Pipe
R = Redstone Torch
```

Advanced Copper Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Advanced Copper Pipes can connect to any other item pipe, and will also attach to containers. When attached to a container, an arrow will appear on the side facing the container. When powered by a redstone signal, the copper pipe will pull a stack of items out of the container every 8 game ticks (0.4 seconds).

Right-clicking the Advanced Copper Pipe will open a filtering screen. When empty, the filter will allow the pipe to extract any item. When items are placed in the filter, the pipe will only be able to extract matching items. The "Match Components" checkbox can be used to determine whether the pipe will care about item components, such as enchantments, damage values, custom names, and so on. The filter can be set using items from the inventory, or items can be dragged in from the JEI item menu if JEI is installed. A [[Tag Label]] or [[Mod Label]] can also be used in the filter.

When an Advanced Copper Pipe is attached to more than one container, it can be shift-right-clicked to change which container it will pull from.

At junctions and dead ends, Advanced Copper Pipes behave identically to [[Wooden Pipes|Wooden Pipe]].

Advanced Copper Pipes will not attach to other Advanced Copper Pipes (or regular Copper Pipes), to make it easier to build one-block-wide tileable systems.

Redstone Comparators attached to an Advanced Copper Pipe will output a signal strength equivalent to the number of stacks currently traversing the pipe.

## Technical Information

Added in 0.0.7-alpha.

Block ID:

* classicpipes:advanced_copper_pipe
* classicpipes:inverted_advanced_copper_pipe

Item tags:

* #classicpipes:pipes/item

Block tags:

* #minecraft:mineable/pickaxe

Block state properties:

* north (true/false)
* east (true/false)
* south (true/false)
* west (true/false)
* up (true/false)
* down (true/false)
* facing (north/east/south/west/up/down/none)
* enabled (true/false)

Block entity data:

```
Block entity data
├ List "filter"
│ └ Objects (item stack with slot)
├ Boolean "match_components"
├ Byte "cooldown"
├ Byte "next_direction"
├ List "items"
│ └ Objects
│   ├ Object "item" (item stack)
│   ├ Short "speed"
│   ├ Short "progress"
│   ├ Byte "from_direction"
│   ├ Byte "target_direction"
│   ├ Boolean "ejecting"
│   └ Short "age"
├ Object "north_pos" (block position)
├ Object "east_pos" (block position)
├ Object "south_pos" (block position)
├ Object "west_pos" (block position)
├ Object "up_pos" (block position)
├ Object "down_pos" (block position)
├ Integer "north_distance"
├ Integer "east_distance"
├ Integer "south_distance"
├ Integer "west_distance"
├ Integer "up_distance"
└ Integer "down_distance"
```