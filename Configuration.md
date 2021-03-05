# Config

The reroll item defines the item that will be used to reroll the equipped hero. Disable it by changing `isEnabled: true` to `isEnabled: false` or changing the `type` to an unobtainable block. The `type` has to part of the Material Enum of the spigot [documentation](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

`powerOnStart` determines if players joining for the first time will obtain a power. Set it to `false` if you do not want this.

```yml
reroll:
  item:
    ==: org.bukkit.inventory.ItemStack #this must be here, don't remove it.
    type: DIAMOND_BLOCK
    amount: 1
  isEnabled: true
  eachHeroRequiresPermissions: false
  cooldown: 1
powerOnStart:
  isEnabled: true
```