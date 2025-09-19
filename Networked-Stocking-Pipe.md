**Networked Stocking Pipes** are a kind of [[Networked Pipe|Introduction to Networked Pipes]] for keeping a container stocked with a certain number of items.

## Obtaining

There are two crafting recipes for Stocking Pipes:

```
   │   │
───┼───┼───
 Q │ T │ Q  -> Networked Stocking Pipe x8
───┼───┼───
   │ L │

Q = Quartz Block
T = Tinted Glass
L = Lapis Lazuli

 P │ P │ P
───┼───┼───
 P │ L │ P  -> Networked Stocking Pipe x8
───┼───┼───
 P │ P │ P

P = Any Networked Pipe
L = Lapis Lazuli
```

Provider Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Like all Networked Pipes, Stocking Pipes can be placed at the junctions of a network to route items to wherever they are required. They can connect to other Networked Pipes directly or via a connecting branch of [[Wooden|Wooden Pipe]] or [[Golden Pipes|Golden Pipe]] as long as the branch does not contain any junctions or breaks. When connected, the connecting side will turn green.

When placed next to a container, an arrow will appear indicating that the Stocking Pipe can access the container. When right-clicked, a GUI will be displayed, allowing the player to configure the pipe and set the items to keep stocked. 

The amount of each item to keep stocked can be increased by right-clicking the item, and decreased by left-clicking. The "Match Components" checkbox can be used to configure whether the pipe will stock items with mismatched components, such as enchantments, damage values, custom names, and so on. [[Tag Labels|Tag Label]] and [[Mod Labels|Mod Label]] can be used in the filter. The filter can be configured using items from the player's inventory, or by dragging items from the JEI item list if JEI is installed.

The "Active Stocking" option controls whether the Stocking Pipe will actively request items from the network. In active mode, the pipe can request items, including by making use of [[Recipe Pipes|Networked Recipe Pipe]] to auto-craft missing items. In passive mode, the Stocking Pipe will only stock its container when the correct items happen to pass through the network.

If the Stocking Pipe is adjacent to multiple containers, the container to stock can be configured by shift-right-clicking.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:stocking_pipe

Item tags:

* #classicpipes:pipes/item
* #classicpipes:pipes/networked

Block tags:

* #minecraft:mineable/pickaxe

Block state properties:

* north (linked/unlinked/none)
* east (linked/unlinked/none)
* south (linked/unlinked/none)
* west (linked/unlinked/none)
* up (linked/unlinked/none)
* down (linked/unlinked/none)
* facing (north/east/south/west/up/down/none)

Block entity data:

```
Block entity data
├ List "filter"
│ └ Objects (item stack with slot)
├ Boolean "match_components"
├ Boolean "active_stocking"
├ Boolean "controller"
├ Byte "sorting_mode"
├ List "requested_items"
│ └ Objects
│   ├ Object "item" (item stack)
│   ├ Object "destination" (block position)
│   └ String "player"
├ Object "synced_network_pos" (block position)
├ List "routing_schedule"
│ └ Objects (item stack with slot)
├ Byte "next_direction"
├ List "items"
│ └ Objects
│   ├ Object "item" (item stack)
│   ├ Short "speed"
│   ├ Short "progress"
│   ├ Byte "from_direction"
│   ├ Byte "target_direction"
│   ├ Boolean "ejecting"
│   └ Short "age"
├ Object "north_pos" (block position)
├ Object "east_pos" (block position)
├ Object "south_pos" (block position)
├ Object "west_pos" (block position)
├ Object "up_pos" (block position)
├ Object "down_pos" (block position)
├ Integer "north_distance"
├ Integer "east_distance"
├ Integer "south_distance"
├ Integer "west_distance"
├ Integer "up_distance"
└ Integer "down_distance"
```