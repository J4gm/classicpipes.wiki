**Brick Pipes** are a kind of [[Item Pipe|Introduction to Item Pipes]] identical to [[Wooden Pipes|Wooden Pipe]] except for the fact that they will never attach to containers.

## Obtaining

The recipe for Brick Pipes is:

```
   │   │
───┼───┼───
 B │ G │ B  -> Brick Pipe x8
───┼───┼───
   │   │

B = Bricks (block)
G = Glass
```

Brick Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Brick Pipes will only attach to other item pipes; they will never attach to containers. This is useful as it allows pipes to be run through tight gaps without forming unwanted connections. Otherwise, Brick Pipes are functionally identical to Wooden Pipes.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:brick_pipe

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