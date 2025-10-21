**Networked Request Pipes** are a kind of [[Networked Pipe|Introduction to Networked Pipes]] for requesting items from a network.

## Obtaining

There are three crafting recipes for Request Pipes:

```
   │   │
───┼───┼───
 Q │ T │ Q  -> Networked Request Pipe x8
───┼───┼───
   │ G │

Q = Quartz Block
T = Tinted Glass
G = Gold Ingot

 P │ P │ P
───┼───┼───
 P │ G │ P  -> Networked Request Pipe x8
───┼───┼───
 P │ P │ P

P = Any Networked Pipe
C = Gold Ingot

   │   │  
───┼───┼───
 g │ P │ g  -> Networked Request Pipe x1
───┼───┼───
   │   │  

g = Gold Nugget
P = Any Networked Pipe
```

Request Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Like all Networked Pipes, Request Pipes can be placed at the junctions of a network to route items to wherever they are required. They can connect to other Networked Pipes directly or via a connecting branch of [[Wooden|Wooden Pipe]] or [[Golden Pipes|Golden Pipe]] as long as the branch does not contain any junctions or breaks. When connected, the connecting side will turn green.

When right clicked, a GUI will open enabling the player to request any item provided by a [[Provider Pipe|Networked Provider Pipe]], [[Storage Pipe|Networked Storage Pipe]], or [[Recipe Pipe|Networked Recipe Pipe]]. The GUI displays all of the available items along with their amounts, or a yellow plus symbol (+) if the item is absent but can be crafted. The item list can be searched by item name. Preceding the search with a hash symbol (#) will match items by tag. Preceding the search with an at symbol (@) will match items by mod. The item list can be sorted by amount, name, mod, and crafting status, in ascending or descending order.

Left-clicking an item in the menu allows the player to choose the amount of that item to request. The scroll wheel can be used in this menu to quickly select a value, or the arrow buttons can be used. Holding shift causes the arrow buttons to change the requested amount by 10 instead of just 1. Right-clicking an item in the menu will quick-request a single item, and shift-clicking an item will quick-request a full stack of that item.

When a requested item reaches the Request Pipe, it will be sent down an unlinked side, for example into an adjacent chest. If the pipe has no unlinked sides, the requested item will be ejected into the world.

A Request Pipe can be used to craft a [[Pipe Slicer]]. A Pipe Slicer can be used on any Networked Pipe to bring up the Request Pipe GUI, even if that Networked Pipe is not a Request Pipe.

## Advancements

Requesting an item from a Request Pipe grants the [["Any Requests?"|Advancements]] advancement.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:request_pipe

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

Block entity data:

```
Block entity data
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