**Lapis Pipes** are a kind of [[Item Pipe|Introduction to Item Pipes]] for prioritising insertion into containers.

## Obtaining

The crafting recipe for Lapis Pipes is:

```
   │   │
───┼───┼───
 L │ G │ L  -> Lapis Pipe x8
───┼───┼───
   │   │

L = Lapis Lazuli
G = Glass
```

Lapis Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

When attached to a container, an arrow will appear on the side facing the container. When an item passes through a Lapis Pipe, it will first be routed towards the container. If the container rejects the item, it will then be re-routed in another direction.

Lapis Pipes will not route items in the direction they initially came from, unless there are no other options. If there are multiple options for the third direction, the pipe will distribute between them according to a round-robin pattern.

When a Lapis Pipe is attached to more than one container, it can be right-clicked to change which container it will insert into.

The behaviour of Lapis Pipes at dead ends and junctions not involving a container is identical to that of [[Wooden Pipes|Wooden Pipe]].

Redstone Comparators attached to a Lapis Pipe will output a signal strength equivalent to the number of stacks currently traversing the pipe.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:lapis_pipe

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

Block entity data:

```
Block entity data
├ Byte "entry_direction"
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