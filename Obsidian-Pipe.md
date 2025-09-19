**Obsidian Pipes** are a kind of [[Item Pipe|Introduction to Item Pipes]] for deleting items.

## Obtaining

The crafting recipe for Obsidian Pipes is:

```
   │   │
───┼───┼───
 O │ G │ O  -> Obsidian Pipe x8
───┼───┼───
   │   │

O = Obsidian
G = Glass
```

Obsidian Pipes have a hardness of 0.25. They can be mined quickly by hand, but are faster to mine with a pickaxe.

## Usage

Obsidian Pipes will permanently delete any item that passes into them. They should be used carefully.

Obsidian Pipes will not connect to other Obsidian Pipes. They cannot be used to link [[Networked Pipes|Introduction to Networked Pipes]] together.

## Technical Information

Added in 0.0.1-alpha.

Block ID:

* classicpipes:obsidian_pipe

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
└ List "items"
  └ Objects
    ├ Object "item" (item stack)
    ├ Short "speed"
    ├ Short "progress"
    ├ Byte "from_direction"
    ├ Byte "target_direction"
    ├ Boolean "ejecting"
    └ Short "age"
```