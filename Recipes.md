# Recipes
Recipes are stored in `recipes.yml`. Each recipe has an ID, a description, a [[predicate|predicates]] and an [[action|actions]].

The format is as follows:

    id: # id
        desc: Description
        when:
            ... # predicate
        do:
            ... # action
