# Doomfist Hero

Doomfist is one of the 34 stock heroes within Superheroes2. 

Doomfist has two skills: [SLAM]() and [DAMAGERESISTANCE]()

Slam allows Doomfist to launch himself to the air when they punch the air and when they land, they deal 8 damage to any mob within 5 blocks from the landing spot. This requires 6 hunger bars and cost 3 hunger bars on use.

Damage Resistance prevents Doomfist to take damage from the fall.

## Default Config
```yml
Doomfist:
  colouredName: <bold><dark_gray>Doomfist
  description: You are Doomfist.
  skills:
    punch:
      skill: SLAM
      item:
        type: AIR
      cooldown: 10
      airCooldown: 1
      foodCost: 3
      minimumFood: 6
      diameterRadius: 5
      damage: 8
      cooldownMessage: '<bold><#ff00ff>S</#ff00ff><#bf00bf>l</#bf00bf><#800080>a</#800080><#400040>m</#400040><black>
        </black></bold><white>Cooldown: <currentcooldown> seconds'
    noFallDamage:
      skill: DAMAGERESISTANCE
      damageMultiplier: 0
      damageCause:
      - FALL
```