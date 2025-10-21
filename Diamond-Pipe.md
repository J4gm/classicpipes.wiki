**Diamond Pipes** are a kind of [[Item Pipe|Introduction to Item Pipes]] for sorting items.

## Obtaining

The crafting recipe for Diamond Pipes is:

```
   │   │
───┼───┼───
 D │ G │ D  -> Diamond Pipe x8
───┼───┼───
   │   │

D = Diamond
G = Glass
```

Diamond Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

When attached to a container or another pipe, Diamond Pipes will show a coloured arrow corresponding to the attached direction:

* North: Yellow
* East: Red
* South: Blue
* West: White
* Up: Green
* Down: Magenta

When right-clicked, the Diamond Pipe will open a GUI containing a set of coloured filters. Placing items into the coloured filter corresponding to the colour of one of the pipe's output sides will cause items matching the filter to be routed in that direction. The "Match Components" checkbox can be used to determine if the Diamond Pipe should only route items matching the exact components of the item in the filter, such as enchantments, damage values, custom names, and so on. [[Tag Labels|Tag Label]] and [[Mod Labels|Mod Label]] can also be used in the filter to match items by tag or mod.

If multiple directional filters match the same incoming item, items of that type will be distributed in a round-robin pattern. If an incoming item matches none of the directional filters, the Diamond Pipe will attempt to send it down a direction with a blank filter. If there are no matching directions or blank directions, the pipe will distribute the item arbitrarily. The Diamond Pipe prefers not to send items back the way they came, but will do so if it is the only valid direction for an item.

Items can be dragged into the filters from the JEI item list if JEI is installed.

Redstone Comparators attached to a Diamond Pipe will output a signal strength equivalent to the number of stacks currently traversing the pipe.

Diamond Pipes cannot eject items from unconnected sides. They also cannot be used to connect [[Networked Pipes|Introduction to Networked Pipes]] together.

Diamond Pipes can be used to craft Tag Labels.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:diamond_pipe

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

Block entity data:

```
Block entity data
├ List "filter"
│ └ Objects (item stack with slot)
├ Boolean "match_components"
├ Byte "next_direction"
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