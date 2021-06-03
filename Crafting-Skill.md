# Crafting Skill

This skill allows you to add custom crafting recipes that are exclusive to one of your heroes!

Here is an example of a shapeless recipe that can turn a single rotten flesh into a single leather item.
The result field is a ItemStackData field, and therefore can support whatever ItemStackData supports.
```yaml
    rotten_flesh:
      skill: CRAFTING
      isShaped: false
      result:
        type: LEATHER
        amount: 1
      ingredients:
        ROTTEN_FLESH: 1
```

Here is an example of a shaped recipe.
```yaml
    bow:
      skill: CRAFTING
      isShaped: true
      result:
        type: BOW
        amount: 1
        metadata:
          displayName: "&6Scavenger's Bow"
      recipe:
        - " SS"
        - "S S"
        - " SS"
      recipeKeys:
        STICK: "S"
```
