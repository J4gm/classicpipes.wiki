**Wooden Pipes** are the most basic kind of item transport pipe. They are available in all twelve vanilla wood types.

## Obtaining

The recipe for Wooden Pipes is:

```
   │   │
───┼───┼───
 P │ G │ P  -> Wooden Pipe x8
───┼───┼───
   │   │

P = Planks
G = Glass
```

The planks can be any vanilla wood type.

Wooden Pipes can be insta-mined by hand.

## Usage

Wooden Pipes will attach to other item pipes and to containers. They won't connect to other types of Wooden Pipe. For example, an Oak Pipe won't connect to a Spruce Pipe. This allows multiple Wooden Pipes to be run in parallel. Wooden Pipes can be used to connect together [[Networked Pipes|Introduction to Networked Pipes]], as long as there is not a junction or break between the two Networked Pipes.

Items can be passed into a Wooden Pipe from another pipe, such as a [[Copper Pipe]]. They can also be passed in by Hoppers, Droppers, and any modded block capable of pushing items to an adjacent inventory. Wooden Pipes can pass items into other pipes, or into any inventory they are attached to.

At junctions, Wooden Pipes will distribute items in a round-robin pattern; each output direction will receive an equal number of items. At dead ends, Wooden Pipes will dump items onto the ground.

Items in a pipe will despawn after 20 minutes if they have not exited the pipe system.

## Data for nerds

Block IDs:

* classicpipes:oak_pipe
* classicpipes:birch_pipe
* classicpipes:spruce_pipe
* classicpipes:jungle_pipe
* classicpipes:acacia_pipe
* classicpipes:dark_oak_pipe
* classicpipes:warped_pipe
* classicpipes:crimson_pipe
* classicpipes:cherry_pipe
* classicpipes:mangrove_pipe
* classicpipes:pale_oak_pipe
* classicpipes:bamboo_pipe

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
├ List "items"
│ └ Objects
│   ├ Object "item" (item stack object)
│   ├ Short "speed"
│   ├ Short "progress"
│   ├ Byte "from_direction"
│   ├ Byte "target_direction"
│   ├ Boolean "ejecting"
│   └ Short "age"
├ Object "north_pos" (block position object)
├ Object "east_pos" (block position object)
├ Object "south_pos" (block position object)
├ Object "west_pos" (block position object)
├ Object "up_pos" (block position object)
├ Object "down_pos" (block position object)
├ Integer "north_distance"
├ Integer "east_distance"
├ Integer "south_distance"
├ Integer "west_distance"
├ Integer "up_distance"
└ Integer "down_distance"
```