**Brick Fluid Pipes** are a kind of [[Fluid Pipe|Introduction to Fluid Pipes]] identical to [[Wooden Fluid Pipes|Wooden Fluid Pipe]] except for the fact that they will never attach to tanks.

## Obtaining

There are two recipes for Brick Fluid Pipes:

```
   │   │
───┼───┼───
 B │ G │ B  -> Brick Fluid Pipe x8
───┼───┼───
   │ H │

B = Bricks (block)
G = Glass
H = Honeycomb

 P │ P │ P
───┼───┼───
 P │ H │ P  -> Brick Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Copper Pipe
H = Honeycomb
```

Brick Fluid Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Brick Fluid Pipes will only attach to other Fluid Pipes; they will never attach to tanks. This is useful as it allows pipes to be run through tight gaps without forming unwanted connections. Otherwise, Brick Fluid Pipes are functionally identical to Wooden Fluid Pipes.

## Technical Information

Added in 0.0.7-alpha.

Block ID:

* classicpipes:brick_fluid_pipe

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
├ Byte "cooldown"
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