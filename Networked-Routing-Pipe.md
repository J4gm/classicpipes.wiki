**Networked Routing Pipes** are the most basic kind of [[Networked Pipe|Introduction to Networked Pipes]]. They can be used to sort items within a network.

## Obtaining

The crafting recipe for Routing Pipes is:

```
   │   │
───┼───┼───
 Q │ T │ Q  -> Networked Routing Pipe x8
───┼───┼───
   │   │

Q = Quartz Block
T = Tinted Glass
```

Routing Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Like all Networked Pipes, Routing Pipes can be placed at the junctions of a network to route items to wherever they are required. They can connect to other Networked Pipes directly or via a connecting branch of [[Wooden|Wooden Pipe]] or [[Golden Pipes|Golden Pipe]] as long as the branch does not contain any junctions or breaks. When connected, the connecting side will turn green.

When right-clicked, a GUI will be displayed, allowing the player to configure the pipe and its filter. Checking the "Default Route" option will cause items to be routed here whenever they have nowhere else to go. Ideally, every pipe network should contain at least one default route.

Items placed in the filter will be routed to this pipe whenever they are encountered elsewhere in the network. Requests for items take priority over this sorting behaviour. The "Match Components" checkbox can be used to configure whether the filter will match items with mismatched components, such as enchantments, damage values, custom names, and so on. [[Tag Labels|Tag Label]] and [[Mod Labels|Mod Label]] can be used in the filter. The filter can be configured using items from the player's inventory, or by dragging items from the JEI item list if JEI is installed.

When an item that was routed to this pipe arrives, it will be routed to an unlinked side; for example, an adjacent chest. If there are multiple unlinked sides, the pipe will choose between them randomly. If there are no unlinked sides, the item will be ejected into the world.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:routing_pipe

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
├ List "filter"
│ └ Objects (item stack with slot)
├ Boolean "match_components"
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