**Diamond Fluid Pipes** are a kind of [[Fluid Pipe|Introduction to Fluid Pipes]] for sorting fluids.

## Obtaining

There are two recipes for Diamond Fluid Pipes:

```
   │   │
───┼───┼───
 D │ G │ D  -> Diamond Fluid Pipe x8
───┼───┼───
   │ H │

D = Diamond
G = Glass
H = Honeycomb

 P │ P │ P
───┼───┼───
 P │ H │ P  -> Diamond Fluid Pipe x8
───┼───┼───
 P │ P │ P

P = Diamond Pipe
H = Honeycomb
```

Diamond Fluid Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

When attached to a tank or another pipe, Diamond Fluid Pipes will show a coloured arrow corresponding to the attached direction:

* North: Yellow
* East: Red
* South: Blue
* West: White
* Up: Green
* Down: Magenta

When right-clicked, the Diamond Fluid Pipe will open a GUI containing a set of coloured filters. Placing fluid containers such as buckets into the coloured filter corresponding to the colour of one of the pipe's output sides will cause fluids matching the filter to be routed in that direction.

If multiple directional filters match the same incoming fluid, that fluid will be distributed evenly between them. If an incoming fluid matches none of the directional filters, the Diamond Fluid Pipe will attempt to send it down a direction with a blank filter. If there are no matching directions or blank directions, the pipe will distribute the fluid arbitrarily. The Diamond Fluid Pipe prefers not to send fluids back the way they came, but will do so if it is the only valid direction for a fluid.

Fluids can be dragged into the filters from the JEI item list if JEI is installed.

## Technical Information

Added in 0.0.7-alpha.

Block ID:

* classicpipes:diamond_fluid_pipe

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
├ List "filter"
│ └ Objects (item stack with slot)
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