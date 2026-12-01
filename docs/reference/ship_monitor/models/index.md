# ship_monitor.models

Admin-editable adjustments to the landing navigation registry, and the visits its band ranks.

## Definition

- **Type:** Module
- **Module:** Ship Monitor
- **Namespace:** `ship_monitor.models`

## Remarks

Lives next to `ship_monitor/landing_nav.py` on purpose: `TREE` stays the only
place a node is defined, and a row here can only adjust one of its nodes or
point at one.

## Classes

| Class | Description |
| :--- | :--- |
| [NavNodeOverride](classes/NavNodeOverride/index.md) | One admin adjustment to one static node or group of `landing_nav.TREE`. |
| [PageVisit](classes/PageVisit/index.md) | How often one person opened one page on one day: what the "Quick Access" band ranks. |
| [QuickAccessPin](classes/QuickAccessPin/index.md) | One node of `landing_nav.TREE` offered in the "Quick Access" band to everyone who holds one role, at an order. |

## Functions

| Function | Description |
| :--- | :--- |
| [carry_pins_to_merged_role](functions/carry_pins_to_merged_role.md) | The holders of a merged role keep its pins: they go to `target`, the lower order winning where it pins the node too. |
| [copy_pins_to_duplicated_role](functions/copy_pins_to_duplicated_role.md) | A role made by Duplicate starts with the pins of the role it copies. |
| [override_key_choices](functions/override_key_choices.md) | Keys of the nodes an override may address, read from `TREE` on demand. |
| [pinnable_key_choices](functions/pinnable_key_choices.md) | Keys of the nodes a band may pin: the static nodes that open a page. A group opens none, and a node with no`url_name` draws no card, so neither is offered. |
