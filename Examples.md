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