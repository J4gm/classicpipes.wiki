**Networked Pipes** are a complex kind of [[Item Pipe|Introduction to Item Pipes]] with logistical capabilities, including item retrieval, sorting, auto-crafting, and auto-stocking. They are more complex to use than regular Item Pipes, but in the right hands they can be a powerful tool.

## Getting started

Networked Pipes are made from Quartz and Tinted Glass (which requires Amethyst), so you will need to visit the Nether and find a Geode before you can begin playing with these pipes.

Networked Pipes can be connected together to form a network. While the junctions of this network must be some kind of Networked Pipe, the sections of pipe linking the junctions together can be [[Wooden|Wooden Pipe]] or [[Golden|Golden Pipe]]. You will know that two Networked Pipes are properly connected when their connected directions turn from red to green. If two Networked Pipes are failing to connect, then you probably have a junction between them, or an incompatible pipe such as an [[Iron Pipe]]. You can fix this by replacing the junction or incompatible pipe with another Networked Pipe. The basic [[Networked Routing Pipe]] is the best option for junctions where specific functionality is not needed.

The **VITAL** first step of setting up a network is to set a default route. Failing to do this can result in items being sent in unpredictable directions, possibly including getting stuck in a loop and despawning. A default route is easy to set up. Just attach a Networked Routing Pipe to a chest or other container, open its GUI, and check the box that says "Default Route". Now, any items that have nowhere else to go will end up in this chest. Make sure the default route stays connected to the rest of your network while you are building it.

### Item Retrieval

To begin with, you will need to provide a way for your network to access some items. You can do this by connecting a [[Networked Provider Pipe]] or a [[Networked Storage Pipe]] to any containers you want to include in the network. Check the GUI of the Provider/Storage Pipe and set the filter and settings according to your requirements.

To access your network on demand, make a [[Networked Request Pipe]]. Right-clicking on this will display every item available to your network. Left-click an item to choose how many of that item you want to request. After clicking "Request", the item will be retrieved and routed to the Request Pipe. You can also right-click an item to quick-request one, or you can shift-click to quick-request a stack.

Requesting can be automated using a [[Networked Stocking Pipe]]. Attach the Stocking Pipe to a container or machine that you want to keep stocked with a particular item. Use the GUI to set the item to keep stocked in the filter.

Requests will expire after 20 minutes if the network fails to fulfil them.

### Item Sorting

The filter in a [[Networked Routing Pipe]] can be set to determine which items should be routed there. When an item matching the filter arrives, the Routing Pipe will pass it down any unlinked direction, such as into an adjacent chest.

[[Networked Matching Pipes|Networked Matching Pipe]] can also be used to sort items. Instead of having an internal filter, Matching Pipes will treat the contents of an adjacent container as its filter. This means that if a chest adjacent to a Matching Pipe contains Diamonds, then Diamonds will be sent to that chest. [[Networked Storage Pipes|Networked Storage Pipe]] have the same behaviour for item sorting.

### Auto-crafting

Auto-crafting can be performed using a [[Networked Recipe Pipe]]. Recipe Pipes can be programmed with a crafting or processing recipe. When a network receives a request for an item that is not available, it will check to see if any of the network's Recipe Pipes know how to make the item. It will then send the recipe's ingredients to the Recipe Pipe.

On its own, the Recipe Pipe cannot craft anything. It must be attached to a machine or processing system capable of turning the ingredients into the result, such as a vanilla Crafter. When attached directly to the front of a Crafter, the Recipe Pipe will automatically configure the Crafter's slots and trigger it to craft once all the ingredients have been delivered. Other machines or processing systems will need to be properly set up by the player.

If a Recipe Pipe needs to send different ingredients to different locations (e.g. sending fuel to the side of a furnace and the actual ingredient to the top of a furnace) then the direction of each ingredient can be configured in the GUI. The player can also configure the direction from which the Recipe Pipe should expect the result. If there is a container in that direction, then the Recipe Pipe will attempt to extract the result from that container.

## List

* [[Networked Routing Pipe]]
* [[Networked Provider Pipe]]
* [[Networked Request Pipe]]
* [[Networked Stocking Pipe]]
* [[Networked Matching Pipe]]
* [[Networked Storage Pipe]]
* [[Networked Recipe Pipe]]