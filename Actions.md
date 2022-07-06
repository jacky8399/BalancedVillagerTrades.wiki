TODO

## Lua script
You can use Lua to further customize the outcome. All fields are available inside `trade`.

The following modules are available:

    base
    bit32
    math
    package
    string
    table

Additionally, the following utility methods are available:
```lua
    -- Returns the min and max price in emeralds for the given enchantment level
    enchantments.get_cost(level, is_treasure)
    -- Checks whether the given enchantment (key) is a treasure enchantment
    enchantments.is_treasure(enchantment)
```
## Examples
To remove a trade (permanently):

    do:
      remove: true

To disable discounts:

    do:
      set:
        apply-discounts: false

To make the trade only give 1 emerald:

    do:
      set:
        result: 
          amount: '<= 1'

Or, more concisely:

    do:
      set:
        result.amount: '<= 1'

To run a Lua script:

    do:
      lua: |-
        trade.result.name = trade.result.type .. " x" .. trade.result.amount