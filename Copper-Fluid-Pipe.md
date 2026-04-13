**Copper Fluid Pipes** are a kind of [[Fluid Pipe|Introduction to Fluid Pipes]] for extracting fluids from tanks. They also come in an inverted variant with opposite redstone behaviour.

## Obtaining

There are two recipes for Copper Fluid Pipes:

```
   │   │
───┼───┼───
 C │ G │ C  -> Copper Fluid Pipe x8
───┼───┼───
   │ H │

C = Copper Ingot
G = Glass
H = Honeycomb

 P │ P │ P
───┼───┼───
 P │ H │ P  -> Copper Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Copper Pipe
H = Honeycomb
```

There are also two recipes for Inverted Copper Fluid Pipes:

```

 P │ P │ P
───┼───┼───
 P │ H │ P  -> Inverted Copper Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Inverted Copper Pipe
H = Honeycomb

 P │ P │ P
───┼───┼───
 P │ R │ P  -> Inverted Copper Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Copper Fluid Pipe
R = Redstone Torch
```

Copper Fluid Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

When a Copper Fluid Pipe is attached to a tank, an arrow will appear on the side facing the tank. When powered by a redstone signal, it will pull 125 millibuckets (10,125 Fabric droplets) from the tank every 8 ticks.

When a Copper Fluid Pipe is attached to more than one tank, it can be right-clicked to change which tank it will pull from.

Copper Fluid Pipes will not attach to other Copper Fluid Pipes (including Advanced Copper Fluid Pipes), to make it easier to build one-block-wide tileable systems.

The [[Advanced Copper Fluid Pipe]] is a more expensive version of this pipe, with a filter and a faster extraction rate.

## Technical Information

Added in 0.0.7-alpha.

Block ID:

* classicpipes:copper_fluid_pipe
* classicpipes:inverted_copper_fluid_pipe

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
* enabled (true/false)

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