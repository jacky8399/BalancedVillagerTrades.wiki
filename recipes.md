# Recipes
Recipes are stored in `recipes.yml`. Each recipe has an ID, a description, a [[predicate]] and an [[action]].

The format is as follows:

    id: # id
        desc: Description
        when:
            ... # predicate
        do:
            ... # action
