# AuraSkill

Grants potion effect to nearby players with a configurable duration and potency

```yml
ExampleHero:
  colouredName: "Example"
  description: ""
  skills:
    aura:
      skill: AURA # Specifying the AuraSkill
      type: DOLPHINS_GRACE # potion type, check https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html for all types
      potency: 1 # potency of minecraft potion
      duration: 5 # in minecraft seconds
      radius: 10 # in minecraft blocks
```