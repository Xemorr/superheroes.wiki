# Chicken Hero

Chicken is one of the 34 stock heroes within SuperHeroes2.

Chicken has two skills: [EGGLAYER]() and [POTIONEFFECT](https://github.com/Xemorr/superheroes/wiki/PotionEffect).

Chicken has the slowfalling potion effect and speed 2. It also lays eggs every 15 seconds. This hero is mostly a joke, but its Speed II shouldn't be underestimated.

Default Config
```yml
Chicken:
  colouredName: <bold><yellow>Chicken
  description: You're a chicken.
  skills:
    eggLayer:
      skill: EGGLAYER
      type: EGG
      quantity: 1
      delay: 15
    speed:
      skill: POTIONEFFECT
      type: SPEED
      potency: 2
    slowfall:
      skill: POTIONEFFECT
      type: SLOW_FALLING
      potency: 1
```