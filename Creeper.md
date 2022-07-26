# Creeper Hero

Creeper Hero is one of the 34 stock heroes within Superheroes2.

Imitating the abilities of a creeper, the Creeper Hero will explode and be launched upwards after holding shift for 2 consecutive seconds.

The creeper has one ability consisting of three parts: [CREEPER](), [REMOTEDETONATION]() and [DAMAGERESISTANCE]().

Creeper causes an explosion at the hero's feet after a sneaking for 2 seconds (default) damaging anyone nearby and sending the hero flying into the air.

Remote Detonation allows the hero to detonate any creeper it looks at by sneaking 

Damage Resistance prevents the hero from being damaged by explosions.

Default Config
```yml
Creeper:
  colouredName: <bold><dark_green>Creeper
  description: You're a creeper.
  skills:
    explosion:
      skill: CREEPER
      cooldown: 18
      fuse: 2
      creeper_power: 1
      upwards_velocity: 2.5
      cooldownMessage: '<bold><dark_green>Creeper </dark_green></bold><white>Cooldown:
        <currentcooldown> seconds'
      slowfall_duration: 7
    remoteDetonation:
      skill: REMOTEDETONATION
      cooldown: 10
      cooldownMessage: <gray>You have <currentcooldown> seconds until you can remote
        detonate again!
      explosionStrength: 3
      explodable:
      - CREEPER
      spawnsFire: false
      breakBlocks: true
      removeDetonatedEntity: true
    explosionImmunity:
      skill: DAMAGERESISTANCE
      damageMultiplier: 0
      damageCause:
      - ENTITY_EXPLOSION
      - BLOCK_EXPLOSION
```