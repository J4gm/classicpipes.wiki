**Flint Pipes** are a kind of [[Item Pipe|Introduction to Item Pipes]] for deploying items like a Dispenser would.

## Obtaining

The crafting recipe for Flint Pipes is:

```
   │   │
───┼───┼───
 F │ G │ F  -> Flint Pipe x8
───┼───┼───
   │   │

F = Flint
G = Glass
```

Flint Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

At a dead end, rather than ejecting items into the world, Flint Pipes will instead execute that item's Dispenser behaviour. For example, an arrow will be shot, or a bucket will place its liquid. This works with all Dispenser behaviours, including modded ones. Leftover items from the dispense action, such as the empty bucket left over from deploying a liquid, will be send back down the Flint Pipe.

Flint Pipes cannot connect to other Flint Pipes. Apart from their behaviour at dead ends, Flint Pipes function identically to [[Wooden Pipes|Wooden Pipe]].

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:flint_pipe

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