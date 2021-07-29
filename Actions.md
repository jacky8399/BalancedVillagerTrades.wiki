TODO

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