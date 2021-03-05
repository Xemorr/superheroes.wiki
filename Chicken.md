# Chicken Hero

Chicken is one of the 32 stock heroes within SuperHeroes2.

Chicken has two skills: [EGGLAYER]() and [POTIONEFFECT]().

Chicken has the slowfalling potion effect and speed 2. It also lays eggs every 15 seconds. This hero is a meme hero added as a joke.

Default Config
```yml
Chicken:
  colouredName: "&e&lChicken"
  description: "You're a chicken."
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