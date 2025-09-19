**Networked Matching Pipes** are a kind of [[Networked Pipe|Introduction to Networked Pipes]] for sorting items into containers with matching items.

## Obtaining

There are three crafting recipes for Matching Pipes:

```
   │   │
───┼───┼───
 Q │ T │ Q  -> Networked Matching Pipe x8
───┼───┼───
   │ I │

Q = Quartz Block
T = Tinted Glass
C = Iron Ingot

 P │ P │ P
───┼───┼───
 P │ I │ P  -> Networked Matching Pipe x8
───┼───┼───
 P │ P │ P

P = Any Networked Pipe
C = Iron Ingot

   │   │  
───┼───┼───
 i │ P │ i  -> Networked Matching Pipe x1
───┼───┼───
   │   │  

i = Iron Nugget
P = Any Networked Pipe
```

Matching Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Like all Networked Pipes, Matching Pipes can be placed at the junctions of a network to route items to wherever they are required. They can connect to other Networked Pipes directly or via a connecting branch of [[Wooden|Wooden Pipe]] or [[Golden Pipes|Golden Pipe]] as long as the branch does not contain any junctions or breaks. When connected, the connecting side will turn green.

Matching Pipes are functionally identical to [[Routing Pipes|Networked Routing Pipe]], except instead of having an internal filter, Matching Pipes use the items in an adjacent container as their filter. When placed next to a container, an arrow will appear indicating that the Matching Pipe can match items in the container. When right-clicked, a GUI will be displayed, allowing the player to configure the pipe. The "Match Components" checkbox is the only option. This controls whether the pipe can match items with components that don't match those of the items in the container, such as enchantments, damage values, custom names, and so on.

If the Matching Pipe is adjacent to multiple containers, the container to match with can be configured by shift-right-clicking.

The [[Networked Storage Pipe]] combines the functions of the Provider Pipe and the Matching Pipe.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:matching_pipe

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
├ Boolean "match_components"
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