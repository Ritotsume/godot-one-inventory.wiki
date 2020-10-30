# Other methods

There are some alternative ways to use the inventory.

## Using items out of inventory

Sometimes it is necessary to use an item out of inventory, for example, a key to open a door. To do this, use the `use_item_outside_inventory` method by passing the item key as a parameter.

`inventory.use_item_outside_inventory("bone_key")`

>The method will emit the corresponding signal: `used_consume_item` or `used_usable_item`.

## Erasing all inventory

You can delete the entire inventory if you wish. To do this, use the `delete_all_items` method.

`inventory.delete_all_items()`

>Attention! This will erase the **entire** inventory.

## Getting the equipped items

If you need to know which items are equipped, for example, when the player encounter such an enemy and has a certain item equipped, will receive +10% damage. Use the `get_equipped_items` method for this:

`inventory.get_equipped_items()`

The method will return a dictionary containing the item with all its attributes.

## Getting the amount of coins

If you need to know how many coins you have, use the `get_money` method.

`inventory.get_money()`

This method will return an integer containing the amount of coins.

## Getting an item

If you need to get an item, or check if an item is in the inventory, for example, the player has an artifact and when it finds a certain character it will trigger an alternative dialogue or action. Use the `get_item` method by passing the item key as a parameter:

`inventory.get_item("diamond_necklace")`

The method will return a dictionary containing the item and all its attributes, or an empty dictionary if the item does not exist.

>To get a dictionary containing all the items use `get_items`, like this:  
>`inventory.get_items()`
