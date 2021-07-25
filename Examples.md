## Remove OP stone trade

    remove-stone-trade:
      desc: Removes stone trades from masons
      when:
        villager: profession = mason
        ingredient-0:
          matches:
           - type = stone
      do:
        remove: true

## Balance crops trades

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

## Balance clay trades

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

## Remove mending book trades

    remove-mending-books:
      desc: Remove mending book trades completely!!!1
      when:
        villager: profession = LIBRARIAN
        ingredient-1:
          matches:
            - type = enchanted_book
            - enchantments contains mending
      do:
        remove: true

## Cripple diamond tools & armor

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

## OP diamond tools & armor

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