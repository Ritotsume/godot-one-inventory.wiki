# Reference items

Sometimes it may be necessary to confirm that the player has already visited a specific NPC, or has already passed through a certain region. To do this, use the *ref items*.

>Attention! *Ref items* are not shown in the inventory and do not have the same structure. They are for reference only.

## Adding a *ref item*

To add a *ref item* use the `add_ref_item` method by passing a key as a parameter:

`inventory.add_ref_item("coliseum_visited")`

## Using or removing a *ref item*

To use or remove a *ref item* use the `use_ref_item` method by passing the key as a parameter:

`inventory.use_ref_item("gunsmith_checked")`
