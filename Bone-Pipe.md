**Bone Pipes** are a kind of [[Item Pipe|Introduction to Item Pipes]] for routing items randomly at junctions. They have an animated texture resembling the faces of a die.

## Obtaining

The crafting recipe for Bone Pipes is:

```
   │   │
───┼───┼───
 B │ G │ B  -> Bone Pipe x8
───┼───┼───
   │   │

B = Bone Block
G = Glass
```

Bone Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Bone Pipes function identically to [[Wooden Pipes|Wooden Pipe]] except for their behaviour at junctions. While other pipes distribute items in a round-robin pattern, Bone Pipes distribute items in a uniform random pattern.

## Technical Information

Added in 0.0.5-alpha.

Block ID:

* classicpipes:bone_pipe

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