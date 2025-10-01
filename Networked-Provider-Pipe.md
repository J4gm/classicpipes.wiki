**Networked Provider Pipes** are a kind of [[Networked Pipe|Introduction to Networked Pipes]] for connecting containers to a network.

## Obtaining

There are three crafting recipes for Provider Pipes:

```
   │   │
───┼───┼───
 Q │ T │ Q  -> Networked Provider Pipe x8
───┼───┼───
   │ C │

Q = Quartz Block
T = Tinted Glass
C = Copper Ingot

 P │ P │ P
───┼───┼───
 P │ C │ P  -> Networked Provider Pipe x8
───┼───┼───
 P │ P │ P

P = Any Networked Pipe
C = Copper Ingot

   │   │ 
───┼───┼───
 c │ P │ c  -> Networked Provider Pipe x8
───┼───┼───
   │   │  

c = Copper Nugget
P = Any Networked Pipe
```

Provider Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Like all Networked Pipes, Provider Pipes can be placed at the junctions of a network to route items to wherever they are required. They can connect to other Networked Pipes directly or via a connecting branch of [[Wooden|Wooden Pipe]] or [[Golden Pipes|Golden Pipe]] as long as the branch does not contain any junctions or breaks. When connected, the connecting side will turn green.

When placed next to a container, an arrow will appear indicating that the Provider Pipe can provide items from the container to the network. When right-clicked, a GUI will be displayed, allowing the player to configure the pipe and its filter. 

If the filter is left blank, the Provider Pipe will provide any item from the container. Otherwise, the Provider Pipe can only provide items matching those in the filter. The "Match Components" checkbox can be used to configure whether the filter will match items with mismatched components, such as enchantments, damage values, custom names, and so on. [[Tag Labels|Tag Label]] and [[Mod Labels|Mod Label]] can be used in the filter. The filter can be configured using items from the player's inventory, or by dragging items from the JEI item list if JEI is installed. The "Leave One" checkbox will hide one instance of each item from the network. This is useful if at least one of each item type needs to remain in the container, such as when used in conjunction with a [[Networked Matching Pipe]].

If the Provider Pipe is adjacent to multiple containers, the container to provide from can be configured by shift-right-clicking. It's a bad idea to connect more than one Provider Pipe to a single container, since this will confuse the network and make it think it has access to extra containers.

The [[Networked Storage Pipe]] combines the functions of the Provider Pipe and the Matching Pipe.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:provider_pipe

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
├ Boolean "leave_one"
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