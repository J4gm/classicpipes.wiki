**Golden Pipes** can be used to accelerate items to faster speeds than other [[Item Pipes|Introduction to Item Pipes]].

## Obtaining

The crafting recipe for Golden Pipes is:

```
   │   │
───┼───┼───
 I │ G │ I  -> Golden Pipe x8
───┼───┼───
   │   │

I = Gold Ingot
G = Glass
```

Golden Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

In a [[Wooden Pipe]], an item traverses the length of a block in 32 game ticks (1.6 seconds). A Golden Pipe can accelerate items so that they traverse the same distance in just 2 game ticks (0.1 seconds). One Golden Pipe is not sufficient to reach these speeds; multiple pipes must be placed in sequence. After exiting a Golden Pipe, an accelerated item will maintain its speed for a while until slowed down by friction.

Golden Pipes are similar in function to powered rails, though they do not require a redstone signal to accelerate items.

Otherwise, Golden Pipes are identical to Wooden Pipes in functionality. Items ejected at a dead end will maintain their velocity.

## Technical Information

Block ID:

* classicpipes:golden_pipe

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

Block entity data:

```
Block entity data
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