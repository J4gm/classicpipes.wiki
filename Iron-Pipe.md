**Iron Pipes** are a kind of [[Item Pipe|Introduction to Item Pipes]] for routing items in a single direction at junctions.

## Obtaining

The crafting recipe for Iron Pipes is:

```
   │   │
───┼───┼───
 I │ G │ I  -> Iron Pipe x8
───┼───┼───
   │   │

I = Iron Ingot
G = Glass
```

Iron Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Iron Pipes can connect to any other item pipe, and will also attach to containers. An arrow will appear on one side of the pipe. This indicates the direction that items entering this pipe will be sent. The direction can be changed by right-clicking the pipe. When a redstone signal is applied, the direction will change to the opposite direction, similar to a rail junction.

Redstone Comparators attached to an Iron Pipe will output a signal strength equivalent to the number of stacks currently traversing the pipe.

Iron Pipes cannot be used to connect [[Networked Pipes|Introduction to Networked Pipes]].

## Technical Information

Block ID:

* classicpipes:iron_pipe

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
* facing (north/east/south/west/up/down)
* enabled (true/false)

Block entity data:

```
Block entity data
└ List "items"
  └ Objects
    ├ Object "item" (item stack)
    ├ Short "speed"
    ├ Short "progress"
    ├ Byte "from_direction"
    ├ Byte "target_direction"
    ├ Boolean "ejecting"
    └ Short "age"
```