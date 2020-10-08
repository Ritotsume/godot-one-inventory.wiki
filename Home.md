# Home

Hi, thanks for taking an interest in my plugin, I hope it can be useful.

In this wiki it will be explained how you can use this plugin, something like:

- Manage the inventory.
- Use an item out of inventory.
- Use reference items.

## Get a plugin instance

Just do the following:  
`onready var inventory = load("res://addons/godot-one-inventory/inventory.tscn").instance()`


## Connecting signals

After obtaining the plugin instance, you need to connect some signals that are necessary for the plugin to work correctly, there are only 3 signals:

`inventory.connect("used_consume_item", self, "_on_consumed_item")`  
`inventory.connect("used_usable_item", self, "_on_used_usable")`  
`inventory.connect("equipped_item", self, "_on_equipped_item")`

- **used_consume_item:** It is emitted every time an item of the type `attrib.type` **consumable** is used. For example: potions, food, etc.
- **used_usable_item:** It is emitted every time an item of the `attrib.type` **usable** is used. For example: a key, a throwing knife, etc.
- **equipped_item:** It is emitted every time an item of the `attrib.type` **equipment** is equipped or the inventory is loaded with a previously equipped item.

## Adding to the scene

It is then necessary to add the plugin to the viewport (or to the scene):  
`add_child(inventory)`
