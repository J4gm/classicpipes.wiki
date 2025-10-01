**Networked Storage Pipes** are a kind of [[Networked Pipe|Introduction to Networked Pipes]] combining the functionality of a [[Networked Provider Pipe]] and a [[Networked Matching Pipe]].

## Obtaining

There are two crafting recipes for Storage Pipes:

```
   │   │
───┼───┼───
 Q │ T │ Q  -> Networked Storage Pipe x8
───┼───┼───
   │ C │

Q = Quartz Block
T = Tinted Glass
C = Copper Chest (regular Chest before 1.21.9)

 P │ P │ P
───┼───┼───
 P │ C │ P  -> Networked Storage Pipe x8
───┼───┼───
 P │ P │ P

P = Any Networked Pipe
C = Copper Chest (regular Chest before 1.21.9)
```

Storage Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Like all Networked Pipes, Storage Pipes can be placed at the junctions of a network to route items to wherever they are required. They can connect to other Networked Pipes directly or via a connecting branch of [[Wooden|Wooden Pipe]] or [[Golden Pipes|Golden Pipe]] as long as the branch does not contain any junctions or breaks. When connected, the connecting side will turn green.

When placed next to a container, an arrow will appear indicating that the Storage Pipe can provide items from the container to the network, and match items from the network to be sorted into the container. When right-clicked, a GUI will be displayed, allowing the player to configure the pipe. 

"Match Components" works the same way as it does in a Matching Pipe. "Leave One" works the same way as it does in a Provider Pipe. Unlike either of those other pipes, a Storage Pipe can also be made a default route, meaning that items will be routed to the adjacent container when they have nowhere else to go.

If the Storage Pipe is adjacent to multiple containers, the container to provide from can be configured by shift-right-clicking. It's a bad idea to connect more than one Storage Pipe to a single container, since this will confuse the network and make it think it has access to extra containers.

## Technical Information

Added in 0.0.5-alpha.

Block ID:

* classicpipes:storage_pipe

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
├ Boolean "leave_one"
├ Boolean "default_route"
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