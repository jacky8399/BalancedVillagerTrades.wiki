# Not updated for v2.0-beta5 yet!

Predicates are preconditions that determine whether the action of a recipe will be applied. Currently, predicates can be based on villager information, items of individual trades or basic Boolean logic.

Predicates are usually in a `when:` block.

## Boolean logic
There are three Boolean logic predicates: `and`, `or`, `not`.
`and` and `or` takes a list of other predicate blocks.

    when: # Example 1
        and: # both predicate blocks 1 and 2 must be fulfilled
         # predicate block 1
         - villager: profession = LIBRARIAN
         # predicate block 2
         - result: type = ENCHANTED_BOOK
         # you can add more predicate blocks to the list

    when: # Example 2
        or: # only one of the predicate blocks needs to be fulfilled
         # predicate block 1
         - villager: profession = ARMORER
         # predicate block 2
         - villager: profession = WEAPONSMITH
         # you can add more predicate blocks to the list

Of course, the `when:` block implicitly `and`s predicates inside the block for you.
(i.e. all predicates in a `when:` block must be fulfilled)
Therefore, example 1 is equivalent to the following:

    when: # both predicates must be fulfilled
        villager: profession = LIBRARIAN
        result: type = ENCHANTED_BOOK
        # you can add more predicates to the block

`not` takes a single predicate block.

    when: # predicate must not be fulfilled
        not:
            villager: profession = LIBRARIAN

## Villager information
Usage: `villager: <target> <=/matches> <string>`
(`matches` enables regular expression matching)
### Targets
`profession` - the profession of a villager

All professions as of 1.16:

    NONE,
    ARMORER,
    BUTCHER,
    CARTOGRAPHER,
    CLERIC,
    FARMER,
    FISHERMAN,
    FLETCHER,
    LEATHERWORKER,
    LIBRARIAN,
    MASON,
    NITWIT,
    SHEPHERD,
    TOOLSMITH,
    WEAPONSMITH

`type` - villager biome

All types as of 1.16:

    DESERT,
    JUNGLE,
    PLAINS,
    SAVANNA
    SNOW,
    SWAMP,
    TAIGA

### Examples
To match a fletcher villager:

    when:
        villager: profession = LIBRARIAN

To match both toolsmith and weaponsmith villagers:

    when:
        or:
         - villager: profession = TOOLSMITH
         - villager: profession = WEAPONSMITH

Or, with a regular expression: (Don't use regular expressions if you don't know how to write them!)

    when:
        villager: profession matches ^(TOOL|WEAPON)SMITH$

## Items
You can match items in the 2 ingredient slots and the result slot.

Slot IDS: `ingredient-0`, `ingredient-1`, `result`

Currently, you can check the item type and item amount in these slots. You will be able to check name or compare them against complex plugin items in the future!

    when:
        <slot id>:
            matches:
             - type <=/matches> <type>
             - amount > (greater than) / < (less than) / >= (greater than or equal to) / <= ( less than or equal to) / = (equals) / <> (not equals) <number>
             # or
             - amount between <lower (inclusive)> and <upper (inclusive)>

### Examples
To match trades with sticks:

    when:
        ingredient-0:
            matches:
             - type = STICK

To match trades with diamond gear:

    when:
        or:
         - ingredient-0:
               matches:
                - type = DIAMOND_HELMET
         - ingredient-0:
               matches:
                - type = DIAMOND_CHESTPLATE
         - ingredient-0:
               matches:
                - type = DIAMOND_LEGGINGS
         - ingredient-0:
               matches:
                - type = DIAMOND_BOOTS
         # other diamond tools...

Or, with the power of regular expressions:

    when:
        ingredient-0:
            matches:
             - type matches ^DIAMOND_.+$