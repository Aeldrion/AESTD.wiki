This function damages the executing entity by a specified amount of health. It ignores armour reduction, resistance and shield blocking but supports escaping death using totems of undying. Bypasses absorption hearts for players. The damage can be attributed to another entity, which can be useful for anger mechanisms and experience drops. Creative mode and spectator mode players are unaffected.

Due to technical limitations, this function removes any Bonus Health effects from executing players. This however does not affect `generic.maximum_health` attribute modifiers.

## Input

* `$in.damage aestd` score: defines the damage that is dealt to the executing entity. 100 corresponds to one health point, 200 corresponds to a full heart of damage.
* `aestd.damage.fire` tag: if the executing entity has this tag *and is not a player*, it will be set on fire.
  * `$in.damage.fire_duration aestd` score: how long the fire should last in ticks.
* `aestd.damage.hurt_by_entity` tag: if the executing entity has this tag, the damage will be attributed to another entity.
  * `aestd:input Attacker` storage tag: the UUID of the attacker, as an int array.

## Examples

This function deals two hearts of damage to every zombie in the world as a random player, and sets them on fire for 2.5 seconds:
```mcfunction
scoreboard players set $in.damage aestd 400

# Fire damage
scoreboard players set $in.damage.fire_duration aestd 50
tag @e[type=minecraft:zombie] add aestd.damage.fire

# Deal damage as a random player
data modify storage aestd:input Attacker set from entity @r UUID
tag @e[type=minecraft:zombie] add aestd.damage.hurt_by_entity

execute as @e[type=minecraft:zombie] run function aestd1:entity/damage
```

## Technical details

### How it works for mobs

First, the function calculates how much health the mob has and distinguishes three cases: either the executing entity should survive the damage, or it should die from damage, or it should be saved using a totem of undying.

If the mob should survive damage, its health is reduced directly by modifying its `Health` tag. Then, it is given Instant Healing and Instant Harming effects with an amplifier of 31, so that it is hurt without having an effect on its remaining health. If the executing entity is a boss mob and is therefore immune to `effect` commands, or if it has the `aestd.damage.hurt_by_entity` tag and should be hurt "as" another entity, an area effect cloud is used instead.

If the mob should *not* survive damage, it is either killed, or - if it has the `aestd.damage.hurt_by_entity` tag - its health is greatly reduced, it is neutralised with `NoAI: 0b` and killed with a wither area effect cloud. The cloud's owner is the specified attacker, so that the kill is attributed to the correct entity.

If the entity is holding a totem of undying and takes more damage than it has health, its health is greatly reduced and Instant Healing or Instant Harming is dealt so to trigger the totem. Again, if it has the `aestd.damage.hurt_by_entity` tag, the effects are dealt using an area effect cloud.

### How it works for players

If the player should survive damage, the remaining health is calculated and the player's maximum health is set to that amount, using binary `generic.max_health` attribute modifiers. Health is updated to the maximum health by giving and clearing a Bonus Health effect. The previous attribute modifiers are then removed. Instant Harming with an amplifier of 31 is dealt, so to hurt the player without actually further reducing health.

If the player should not survive damage, it is killed using the `kill` command.