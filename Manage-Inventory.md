# Managing Inventory

## Adding an item to the inventory

To add an item to the inventory, we will consider the following structure where we have the item dictionary:

```
var items = {
		"bone_key": {
			"icon": "res://sprites/bone_key.png",
			"name": "Bone Key",
			"info": "Open any lock.",
			"value": 12,
			"amount": 1,
			"attrib": {
				"type": 2,
				"affect": null,
				"effect": null,
				"value": null
			}
		},
		"ugrok-i": {
			"icon": "res://sprites/ugrok_potion.png",
			"name": "Ugrok +1",
			"info": "Restores ENERGY by 3 points.",
			"value": 5,
			"amount": 15,
			"attrib": {
				"type": 0,
				"affect": "energy_ability",
				"effect": "restore",
				"value": 3
			}
		}
  }
```

To add the bone key to the inventory use the `add_item` method, like this:

`inventory.add_item("bone_key", items["bone_key"])`, where:

The first parameter is the item key, the second parameter is the dictionary that contains information about the item (the item).

## Deleting an item from the inventory

To delete an item use the `dec_item` method, like this:

`inventory.dec_item("bone_key", 1)`, where:

The first parameter is the item key, the second parameter is the quantity of that item that will be deleted.

>This method will return:
>- 0, if the item does not exist or the quantity entered in the second parameter extinguishes the item.
>- An integer, which will represent the remaining quantity of the item.

## Managing coins

### Adding coins

To add coins to the inventory use the `save_money` method, like this:

`inventory.save_money(30)`

This will add 30 coins to the inventory.

### Pay or remove coins.

To remove coins from the inventory or pay some money, use the `pay` method, like this:

`inventory.pay(6)`

This will remove 6 coins from the inventory.

>This method will return:
>- 1, if the player has coins in the inventory in quantity greater than or equal to that informed in the parameter.
>- 0, if the player don't have enough coins.
