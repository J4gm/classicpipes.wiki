**Nether Brick Fluid Pipes** are a kind of [[Fluid Pipe|Introduction to Fluid Pipes]] identical to [[Wooden Fluid Pipes|Wooden Fluid Pipe]] except for the fact that they can only attach to containers, Wooden Fluid Pipes, and [[Brick Fluid Pipes|Brick Fluid Pipe]]. They will never attach to other types of pipe.

## Obtaining

There are two recipes for Nether Brick Fluid Pipes:

```
   │   │
───┼───┼───
 B │ G │ B  -> Nether Brick Fluid Pipe x8
───┼───┼───
   │ H │

B = Nether Bricks (block)
G = Glass
H = Honeycomb

 P │ P │ P
───┼───┼───
 P │ H │ P  -> Nether Brick Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Nether Brick Pipe
H = Honeycomb
```

Nether Brick Fluid Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Nether Brick Fluid Pipes will only attach to containers, Wooden Fluid Pipes, and Brick Fluid Pipes. They will never attach to other types of pipe. This is useful as it allows pipes to be run through tight gaps without forming unwanted connections. Otherwise, Nether Brick Fluid Pipes are functionally identical to Wooden Fluid Pipes.

## Technical Information

Added in 1.1.0.

Block ID:

* classicpipes:nether_brick_fluid_pipe

Item tags:

* #classicpipes:pipes/fluid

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
├ List "fluid_packets"
│ └ Objects
│   ├ Integer "amount"
│   ├ Short "speed"
│   ├ Short "progress"
│   ├ Byte "from_direction"
│   ├ Byte "target_direction"
│   └ Short "age"
└ Object "fluid" (fluid)
```