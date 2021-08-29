## Remove OP stone trade
```yaml
    remove-stone-trade:
      desc: Removes stone trades from masons
      when:
        villager: profession = mason
        ingredient-0:
          matches:
           - type = stone
      do:
        remove: true
```
## Balance crops trades
```yaml
    farmer-crops:
      desc: Make farmer trades require more crop produce
      when:
        villager: profession = farmer
        ingredient-0:
          matches:
           - type matches ^wheat|potato|carrot|beetroot$
      do:
        set:
          ingredient-0: amount >= 64 # <-- Your custom amount here
```
## Balance clay trades
```yaml
    balance-clay:
      desc: Ensure that clay trades from masons require at least 32 clay balls
      when:
        villager: profession = MASON
        ingredient-0:
          matches:
            - type = clay_ball
      do:
        set:
          ingredient-0: 
            amount: '>= 32'
          apply-discounts: false
```

## Remove mending book trades
```yaml
    remove-mending-books:
      desc: Remove mending book trades completely!!!1
      when:
        villager: profession = LIBRARIAN
        result:
          matches:
            - type = enchanted_book
            - enchantments contains mending
      do:
        remove: true
```

## Cripple diamond tools & armor
```yaml
    damage-diamond-items:
      desc: Nerf diamond armor and tool trades by damaging them slightly
      enabled: true
      when:
        villager: profession matches ^armorer|toolsmith$
        result:
          matches:
            - type matches ^diamond_.+$
      do:
        set:
          result:
            damage: 100
```

## OP diamond tools & armor
```yaml
    overpowered-diamond-items:
      desc: Buff diamond tools & armor
      enabled: true
      when:
        villager: profession matches ^armorer|toolsmith$
        result:
          matches:
            - type matches ^diamond_.+$
      do:
        set:
          result:
            enchantments:
              protection: 4
              thorns: 3
            unbreakable: true
```

## Per-world trades (since 2.0-beta5)
```yaml
    glowstone-only-in-nether-1:
      desc: Disable glowstone trade outside the nether
      when:
        villager.profession: cleric
        not:
          villager.world.environment: NETHER
        result.type: minecraft:glowstone
      do:
        set:
          ingredient-0:
            type: BARRIER
            name: '§4This trade is only available in the nether!'
    glowstone-only-in-nether-2:
      desc: Reenable glowstone trade in the nether
      when:
        villager.profession: cleric
        villager.world.environment: NETHER
        result.type: minecraft:glowstone
        ingredient-0.type: minecraft:barrier
      do:
        set:
          ingredient-0:
            type: emerald
            name: null # Remove name
```