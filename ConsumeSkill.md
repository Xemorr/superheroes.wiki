# ConsumeSkill
Extract from the stock hero, Floral. Material is the item that will be consumed, type is the (potion effect)[] that will be applied on consumption. Potency the potency, duration in seconds, and hunger that will be restored on consumption.

```yml
Floral:
  colouredName: <bold><green>Floral
  description: Wherever you look, you create flowers. Right-clicking with flowers
    consumes them.
  skills:
    poppy:
      skill: CONSUME
      material: POPPY
      type: REGENERATION
      potency: 1
      duration: 4
      hunger: 1
```