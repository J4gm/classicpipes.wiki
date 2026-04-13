**Copper Pipes** are a kind of [[Item Pipe|Introduction to Item Pipes]] for extracting items from containers. They also come in an inverted variant with opposite redstone behaviour.

## Obtaining

The crafting recipe for Copper Pipes is:

```
   │   │
───┼───┼───
 C │ G │ C  -> Copper Pipe x8
───┼───┼───
   │   │

C = Copper Ingot
G = Glass
```

There are two recipes for Inverted Copper Pipes:

```
   │   │
───┼───┼───
 C │ G │ C  -> Inverted Copper Pipe x8
───┼───┼───
   │ R │

C = Copper Ingot
G = Glass
R = Redstone Torch

 P │ P │ P
───┼───┼───
 P │ R │ P  -> Inverted Copper Pipe x8
───┼───┼───
 P │ P │ P

P = Copper Pipe
R = Redstone Torch
```

Copper Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Copper Pipes can connect to any other item pipe, and will also attach to containers. When attached to a container, an arrow will appear on the side facing the container. When powered by a redstone signal, the copper pipe will pull one item out of the container every 8 game ticks (0.4 seconds) which is the same speed as a Hopper.

When a Copper Pipe is attached to more than one container, it can be right-clicked to change which container it will pull from.

At junctions and dead ends, Copper Pipes behave identically to [[Wooden Pipes|Wooden Pipe]].

Copper Pipes will not attach to other Copper Pipes (including Advanced Copper Pipes), to make it easier to build one-block-wide tileable systems.

Redstone Comparators attached to a Copper Pipe will output a signal strength equivalent to the number of stacks currently traversing the pipe.

The [[Advanced Copper Pipe]] is a more expensive version of this pipe, capable of extracting whole stacks at a time alongside other functions.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:copper_pipe
* classicpipes:inverted_copper_pipe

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