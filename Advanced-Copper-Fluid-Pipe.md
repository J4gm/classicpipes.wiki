**Advanced Copper Fluid Pipes** are a more powerful version of the regular [[Copper Fluid Pipe]], with a filter and a larger extraction rate. They also come in an inverted variant with opposite redstone behaviour.

## Obtaining

Advanced Copper Fluid Pipes can be crafted in two ways:

```
 C │ C │ C
───┼───┼───
 C │ D │ C  -> Advanced Copper Fluid Pipe x8
───┼───┼───
 C │ C │ C

C = Copper Fluid Pipe
D = Diamond (Netherite Ingot before version 1.0.9)

 A │ A │ A
───┼───┼───
 A │ H │ A  -> Advanced Copper Fluid Pipe x8
───┼───┼───
 A │ A │ A

A = Advanced Copper Pipe
H = Honeycomb
```

There are three recipes for Inverted Advanced Copper Fluid Pipes:

```
 P │ P │ P
───┼───┼───
 P │ H │ P  -> Inverted Advanced Copper Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Inverted Advanced Copper Pipe
H = Honeycomb


 P │ P │ P
───┼───┼───
 P │ D │ P  -> Inverted Advanced Copper Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Inverted Copper Fluid Pipe
D = Diamond


 P │ P │ P
───┼───┼───
 P │ R │ P  -> Inverted Advanced Copper Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Advanced Copper Fluid Pipe
R = Redstone Torch
```

Advanced Copper Fluid Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

When an Advanced Copper Fluid Pipe is attached to a tank, an arrow will appear on the side facing the tank. When powered by a redstone signal, the pipe will pull 500 millibuckets (40,500 Fabric droplets) from the tank every 8 ticks (0.4 seconds).

Right-clicking the Advanced Copper Fluid Pipe will open a filtering screen. When empty, the filter will allow the pipe to extract any fluid. When fluids are present in the filter, only those fluids will be extracted. The fluid filter can be set using fluid-carrying items from the inventory, such as buckets or portable tanks, or the fluid can be directly dragged in from the JEI item menu if JEI is installed.

When an Advanced Copper Fluid Pipe is attached to more than one tank, it can be shift-right-clicked to change which tank it will pull from.

Advanced Copper Fluid Pipes will not attach to other Advanced Copper Fluid Pipes (or regular Copper Fluid Pipes), to make it easier to build one-block-wide tileable systems.

## Technical Information

Added in 0.0.7-alpha.

Block ID:

* classicpipes:advanced_copper_fluid_pipe
* classicpipes:inverted_advanced_copper_fluid_pipe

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
├ List "filter"
│ └ Objects (item stack with slot)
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