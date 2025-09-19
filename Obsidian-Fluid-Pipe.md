**Obsidian Fluid Pipes** are a kind of [[Fluid Pipe|Introduction to Fluid Pipes]] for deleting fluids.

## Obtaining

There are two recipes for Obsidian Fluid Pipes:

```
   │   │
───┼───┼───
 O │ G │ O  -> Obsidian Fluid Pipe x8
───┼───┼───
   │ H │

O = Obsidian
G = Glass
H = Honeycomb

 P │ P │ P
───┼───┼───
 P │ H │ P  -> Obsidian Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Obsidian Pipe
H = Honeycomb
```

Obsidian Fluid Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Obsidian Fluid Pipes will permanently delete any fluid that passes into them. They should be used carefully.

Obsidian Fluid Pipes will not connect to other Obsidian Fluid Pipes.

## Technical Information

Added in 0.0.7-alpha.

Block ID:

* classicpipes:obsidian_fluid_pipe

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