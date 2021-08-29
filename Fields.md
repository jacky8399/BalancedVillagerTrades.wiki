## Fields
Fields are properties of a trade that can be compared and tested in predicates and modified with a `set:` action.
Fields may also contain properties themselves.

## All fields
`apply-discounts` (boolean) - whether player discounts (due to player reputation) should apply to this trade.

`max-uses` (integer) - maximum number of uses this trade has before it is locked.

`uses` (integer) - current number of uses

`award-experience` (boolean) - whether players are given XP for this trade

`villager-experience` (integer) - XP villager gains for this trade

`ingredient-0` (ItemStack) - item in the first buy slot

`ingredient-1` (ItemStack) - item in the second buy slot

`result` (ItemStack) - item in the result slot

`villager` (Villager) - the villager

###  ItemStack properties
`amount` (integer) - amount of items in this ItemStack

(NOTE: when modifying `ingredient-0.amount`, stacks that exceed the max stack size of the item will be split into two and put in `ingredient-0` and `ingredient-1`)

`type` (string) - type of the item (namespaced like `minecraft:stone`)

`name` (string) - custom name of the item

`unbreakable` (boolean) - whether the item is unbreakable

`damage` (integer) - damage of the item

`enchantments` (map) - enchantments (stored enchantments for enchanted books)

#### Enchantments properties
`size` (**read-only** integer) - number of enchantments present

*any valid enchantment ID* (integer) - level of that enchantment

#### Examples
To match diamond helmets with 2 or more enchantments:
```yaml
    when:
      result:
        type: minecraft:diamond_helmet
        enchantments:
          size: '>= 2'
```
Or:
```yaml
    when:
      result.type: minecraft:diamond_helmet
      result.enchantments.size: '>= 2'
```
To give all diamond items curse of vanishing and a custom name:
```yaml
    when:
      result.type: contains DIAMOND_
    do:
      result:
        name: "§4CURSED DIAMOND ITEM"
        enchantments.vanishing_curse: 1
```
### Villager properties
(Note: all villager properties are currently read-only)

`type` (string) - type of the villager (usually the biome of their village)

`profession` (string) - profession of the villager

`level` (integer) - level of the villager (between 1 - 5)

`experience` (integer) - experience of the villager

`recipe-count` (integer) - number of recipes the villager has

`world` (world) - the world the villager is in

#### World properties
(Note: all world properties are currently read-only)

`name` (string) - name of the world

`environment` (string) - environment of the world (`NORMAL`/`NETHER`/`THE_END`/`CUSTOM`)

`time` (integer) - current time of the world

`full-time` (integer) - total time of the world

`is-day-time` (boolean) - whether it is currently daytime

`weather` (string) - weather (`clear`/`rain`/`thunder`)

#### Examples
To match a librarian:
```yaml
    when:
      villager:
        profession: LIBRARIAN
```
To match an weaponsmith or toolsmith with concise syntax:
```yaml
    when:
      villager.profession: contains SMITH
```
### Operating on different types of fields
#### Integers
In predicates, you can use `< / <= / > / >= / = / == / <> integer` or `between a and b` or `in a..b` (accepts 3 dots). These obviously compare values using the operator supplied.

For example, to target really expensive trades:
```yaml
    when:
      ingredient-0.amount: between 32 and 64 # Or just '>= 32'
```
You can also use these operators when assigning values. They will simply try to clamp the value into the range.
In addition, you can also use `+= / -= / *= / /= / %= integer` to perform simple arithmetic. (division and modulo operations are rounded down just like  in Java)
Of course you can simply use assign an integer.

For example, to decimate your economy:
```yaml
    when: # paper trade
      ingredient-0.type: minecraft:paper
    do:
      ingredient-0.amount: 1
```
To fix your economy:
```yaml
    when: # paper trade
      ingredient-0.amount: '< 8'
    do:
      ingredient-0.amount: 64
```
#### Strings
In predicates, you can check whether a string is equal or contains another string, or whether the string matches a regular expression.

For example, to match books, bookshelves, book and quills, written books and enchanted books:
```yaml
    when:
      ingredient-0.type: contains book
```
To match paper:
```yaml
    when:
      ingredient-0.type: minecraft:paper
      # or
      ingredient-0.type: '= minecraft:paper'
```
Note that string comparisons (apart from regular expression matching) is case insensitive by default. To require case sensitivity, quote the operand.
To match item with weird name:
```yaml
    when:
      ingredient-0.name: contains "WeIrD cApItAlIzAtIoN"
```
You can currently only assign a predefined value to a string field.
To give item with weird name:
```yaml
    set:
      ingredient-0.name: I have WeIrD cApItAlIzAtIoN
```
#### Booleans
It's just true or false.

#### Maps
In predicates, you can check whether a predefined key exists.
For example, to match item with mending:
```yaml
    when:
      result.enchantments: contains mending
```
You cannot assign to maps.
