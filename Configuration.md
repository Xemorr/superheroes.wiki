# Config

The reroll item defines the item that will be used to reroll the equipped hero. Disable it by changing `isEnabled: true` to `isEnabled: false` or changing the `type` to an unobtainable block. The `type` has to part of the Material Enum of the spigot [documentation](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

`powerOnStart` determines if players joining for the first time will obtain a power. Set it to `false` if you do not want this.

Within `heroCommand`, there is a `cooldown` field, this is used to set the cooldown of the /hero command

```yml
reroll:
  item:
    type: DIAMOND_BLOCK
    amount: 1
  isEnabled: true
  eachHeroRequiresPermissions: false
  cooldown: 1
powerOnStart:
  isEnabled: true
  showHero: true
heroCommand:
  cooldown: 0 #cooldown in seconds
```