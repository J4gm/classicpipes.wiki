**Lapis Fluid Pipes** are a kind of [[Fluid Pipe|Introduction to Fluid Pipes]] for prioritising insertion into tanks.

## Obtaining

There are two recipes for Lapis Fluid Pipes:

```
   │   │
───┼───┼───
 L │ G │ L  -> Lapis Fluid Pipe x8
───┼───┼───
   │ H │

L = Lapis Lazuli
G = Glass
H = Honeycomb

 P │ P │ P
───┼───┼───
 P │ H │ P  -> Lapis Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Lapis Pipe
H = Honeycomb
```

Lapis Fluid Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

When attached to a tank, an arrow will appear on the side facing the tank. When a fluid passes through a Lapis Pipe, it will first be routed towards the tank. If the tank rejects the fluid, it will then be re-routed in another direction.

Lapis Fluid Pipes will not route fluids in the direction they initially came from, unless there are no other options. If there are multiple options for the third direction, the pipe will split the fluid evenly between them.

When a Lapis Fluid Pipe is attached to more than one tank, it can be right-clicked to change which tank it will insert into.

## Technical Information

Added in 0.0.7-alpha.

Block ID:

* classicpipes:lapis_fluid_pipe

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
* facing (north/east/south/west/up/down/none)

Block entity data:

```
Block entity data
├ Byte "entry_direction"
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