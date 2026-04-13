**Networked Recipe Pipes** are a kind of [[Networked Pipe|Introduction to Networked Pipes]] for auto-crafting items.

## Obtaining

There are two crafting recipes for Recipe Pipes:

```
   │   │
───┼───┼───
 Q │ T │ Q  -> Networked Recipe Pipe x8
───┼───┼───
   │ C │

Q = Quartz Block
T = Tinted Glass
C = Crafter (Crafting Table before 1.21.1)

 P │ P │ P
───┼───┼───
 P │ C │ P  -> Networked Recipe Pipe x8
───┼───┼───
 P │ P │ P

P = Any Networked Pipe
C = Crafter (Crafting Table before 1.21.1)
```

Recipe Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Like all Networked Pipes, Recipe Pipes can be placed at the junctions of a network to route items to wherever they are required. They can connect to other Networked Pipes directly or via a connecting branch of [[Wooden|Wooden Pipe]] or [[Golden Pipes|Golden Pipe]] as long as the branch does not contain any junctions or breaks. When connected, the connecting side will turn green.

Right-clicking the Recipe Pipe will open a GUI where the pipe can be programmed with a crafting or processing recipe. When a network receives a request for an item that is not available, it will check to see if any of the network's Recipe Pipes know how to make the item. It will then send the recipe's ingredients to the Recipe Pipe.

The ingredients and result can be set using items from the player's inventory, or they can be dragged in from the JEI item list if JEI is installed. Recipe pipes also support JEI recipe transfer using the plus button (+) while looking at a recipe in JEI. The amount of each item in the programmed recipe can be increased by right-clicking or decreased by left-clicking. A [[Tag Label]] can be used in an ingredient slot to tell the Recipe Pipe to request any item matching that tag.

On its own, the Recipe Pipe cannot craft anything. It must be attached to a machine or processing system capable of turning the ingredients into the result, such as a vanilla Crafter. When attached directly to the front of a Crafter, the Recipe Pipe will automatically configure the Crafter's slots and trigger it to craft once all the ingredients have been delivered. Other machines or processing systems will need to be properly set up by the player.

If a Recipe Pipe needs to send different ingredients to different locations (e.g. sending fuel to the side of a furnace and the actual ingredient to the top of a furnace) then the direction of each ingredient can be configured in the GUI. Ingredients can be sent in any direction not linked to the network. The player can also configure the direction from which the Recipe Pipe should expect the result. If there is a container in that direction, then the Recipe Pipe will attempt to extract the result from that container.

The "One at a time" option in the Recipe Pipe GUI controls whether the pipe will send ingredients as soon as it receives them, or if it will wait for the previous set of ingredients to be converted into the result. For a general purpose crafting system using vanilla Crafters, it is recommended to leave this option enabled in all your Recipe Pipes. Disabling it is risky; for example, if you disable the option in a pipe attached to a Crafter and then send more than a stack of ingredients, some of the ingredients won't be accepted by the Crafter and the network will get stuck waiting for the results until the request times out. But for situations where you are confident your machines or processing systems won't be overwhelmed by a large request, disabling this option will significantly speed up crafting.

For versions of Classic Pipes available for Minecraft 1.20.1, before the Crafter was added to the game, you will need to use an auto-crafting system from another mod if you want to use the Recipe Pipe for crafting. Recipe Pipes are compatible with Quark's Crafter backport.

## Advancements

There are two [[advancements]] involving the Recipe Pipe. "How Perverse" is awarded for crafting a Recipe Pipe using a Recipe Pipe. "Master of Logistics" is rewarded for using Recipe Pipes to craft an item requiring at least eight unique crafting steps.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:recipe_pipe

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
├ List "slot_directions"
│ └ Bytes
├ List "filter"
│ └ Objects (item stack with slot)
├ List "held_items"
│ └ Objects (item stack with slot)
├ Integer "waiting_for_craft"
├ Boolean "crafter_ticked"
├ Byte "cooldown"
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