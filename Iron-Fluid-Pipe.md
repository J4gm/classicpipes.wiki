**Iron Fluid Pipes** are a kind of [[Fluid Pipe|Introduction to Fluid Pipes]] that act as a valve, routing fluids in a single direction at junctions.

## Obtaining

There are two recipes for Iron Fluid Pipes:

```
   │   │
───┼───┼───
 I │ G │ I  -> Iron Fluid Pipe x8
───┼───┼───
   │ H │

I = Iron Ingot
G = Glass
H = Honeycomb

 P │ P │ P
───┼───┼───
 P │ H │ P  -> Iron Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Iron Pipe
H = Honeycomb
```

Iron Fluid Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

When an Iron Fluid Pipe is placed, an arrow will appear on one side of the pipe. This indicates the direction that fluids entering this pipe will be sent. The direction can be changed by right-clicking the pipe. When a redstone signal is applied, the direction will change to the opposite direction, similar to a rail junction.

## Technical Information

Block ID:

* classicpipes:iron_fluid_pipe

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
* facing (north/east/south/west/up/down)
* enabled (true/false)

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