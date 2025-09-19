**Wooden Fluid Pipes** are the most basic kind of [[Fluid Pipe|Introduction to Fluid Pipes]]. They are available in all twelve vanilla wood types.

## Obtaining

There are two recipes for Wooden Fluid Pipes:

```
   │   │
───┼───┼───
 P │ G │ P  -> Wooden Fluid Pipe x8
───┼───┼───
   │ H │

P = Planks
G = Glass
H = Honeycomb

 I │ I │ I
───┼───┼───
 I │ H │ I  -> Wooden Fluid Pipe x8
───┼───┼───
 I │ I │ I

I = Wooden Pipe
H = Honeycomb
```

The planks can be any vanilla wood type.

Wooden Fluid Pipes can be insta-mined by hand.

## Usage

Wooden Fluid Pipes will attach to other fluid pipes and to tanks. They won't connect to other types of Wooden Fluid Pipe. For example, an Oak Fluid Pipe won't connect to a Spruce Fluid Pipe. This allows multiple Wooden Fluid Pipes to be run in parallel.

## Technical Information

Added in 0.0.7-alpha.

Block IDs:

* classicpipes:oak_fluid_pipe
* classicpipes:birch_fluid_pipe
* classicpipes:spruce_fluid_pipe
* classicpipes:jungle_fluid_pipe
* classicpipes:acacia_fluid_pipe
* classicpipes:dark_oak_fluid_pipe
* classicpipes:warped_fluid_pipe
* classicpipes:crimson_fluid_pipe
* classicpipes:cherry_fluid_pipe
* classicpipes:mangrove_fluid_pipe
* classicpipes:pale_oak_fluid_pipe
* classicpipes:bamboo_fluid_pipe

Item tags:

* #classicpipes:pipes/fluid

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