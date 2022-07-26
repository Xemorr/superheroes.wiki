# Sorcerer Hero

Sorcerer is one of the 34 stock heroes within Superheroes2, and as of writing this, is by far the most complex.

Sorcerer is a hero composed of many different spells and is a hero going for the "jack of all trades, master of none" paradigm, the sorcerer can shoot arrows, snowballs, tridents, eggs, fireballs, lightning and TNT. While, Zeus can shoot lightning more often and without cost, this is made up for in the variety of abilities the Sorcerer has. The sorcerer can also place water, lava and fire and transmute ingot blocks into redstone blocks.

How is this balanced? The sorcerer must spend redstone to execute many of these spells and many of the spells have a cooldown. You also need to craft the spell books yourself, although the recipe for a book and quill is cheaper as a Sorcerer, only requiring three paper and they can be recycled by just putting them into a crafting table.

The default config (this config is from an unreleased version of the plugin as of writing, do not worry if the placeholders in this config are different to yours!)
```yml
Sorcerer:
  colouredName: <bold><dark_purple>Sorcerer
  description: You can create magical spell books and wield them using redstone
  skills:
    recyclable_book:
      skill: CRAFTING
      isShaped: false
      result:
        type: WRITABLE_BOOK
        amount: 1
      ingredients:
        WRITTEN_BOOK: 1
    cheap_writable_book:
      skill: CRAFTING
      isShaped: false
      result:
        type: WRITABLE_BOOK
        amount: 1
      ingredients:
        PAPER: 3
    arrow:
      skill: SPELL
      spell: ARROW
      fuel: REDSTONE
      cost: 3
      cooldown: 6
      spellName: Arrow
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    snowball:
      skill: SPELL
      spell: SNOWBALL
      fuel: REDSTONE
      cost: 0
      cooldown: 0
      spellName: Snowball
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    trident:
      skill: SPELL
      spell: TRIDENT
      fuel: REDSTONE
      cost: 4
      cooldown: 10
      spellName: Trident
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    egg:
      skill: SPELL
      spell: EGG
      fuel: REDSTONE
      cost: 1
      cooldown: 1
      spellName: Egg
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    fireball:
      skill: SPELL
      spell: FIREBALL
      fuel: REDSTONE
      cost: 4
      cooldown: 6
      spellName: Fireball
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    lightning:
      skill: SPELL
      spell: LIGHTNING
      fuel: REDSTONE
      cost: 6
      cooldown: 15
      spellName: Lightning
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    water:
      skill: SPELL
      spell: WATER
      fuel: REDSTONE
      cost: 0
      cooldown: 3
      spellName: Water
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    lava:
      skill: SPELL
      spell: LAVA
      fuel: REDSTONE
      cost: 4
      cooldown: 5
      spellName: Lava
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    fire:
      skill: SPELL
      spell: FIRE
      fuel: REDSTONE
      cost: 1
      cooldown: 1
      spellName: Fire
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    explosion:
      skill: SPELL
      spell: EXPLOSION
      fuel: REDSTONE
      cost: 12
      cooldown: 20
      spellName: Explosion
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
    transmutation:
      skill: SPELL
      spell: TRANSMUTATION
      fuel: REDSTONE
      cost: 0
      cooldown: 60
      spellName: Transmutation
      cooldownMessage: <gray><spellName> has <currentcooldown> seconds remaining.
      moreFuelMessage: <gray>This spell needs <fuelneeded> more <fuel>
      displayNameFormat: <dark_purple><spellName>
      loreFormat:
      - <white>This is a spell book, right-click to use!
      - '<white><fuel>: <cost>'
      - '<white>cooldown: <cooldown>'
      transmutationData:
        resultantBlock: REDSTONE_BLOCK
        transmutableBlocks:
        - IRON_BLOCK
        - DIAMOND_BLOCK
        - NETHERITE_BLOCK
        - GOLD_BLOCK
        - COAL_BLOCK
        - LAPIS_BLOCK
        - EMERALD_BLOCK
```