This function angers the executing entity against another one, if possible.

The following mobs can execute this function as intended:
* Zombie piglins
* Piglins
* Bees
* Wolves
* Endermen
* Iron golems

Other neutral and hostile mobs can also be angered using this function, but will be damaged for technical purposes (the mob will flash red but its health will stay the same). Furthermore, the anger duration can only be defined for mobs in the list above.

Passive mobs and non-mob entities cannot be forcibly angered.

## Input

* `aestd:input AngerTarget` storage tag: the UUID of the anger target as an int array
* `$in.anger_time aestd` score: the anger duration in ticks, if applicable

## Example

```mcfunction
# This function will force all bees to attack a random player for 20 minutes
data modify storage aestd:input AngerTarget set from entity @r UUID
scoreboard players set $in.anger_time aestd 24000
execute as @e[type=minecraft:bee] run function aestd1:entity/anger
```

Another example: get iron golems to attack nearby sheep
```mcfunction
# mypack/main.mcfunction
scoreboard players set $in.anger_time aestd 6000
execute as @e[type=minecraft:iron_golem] at @s run function mypack:attack_sheep

# mypack/attack_sheep.mcfunction
execute if entity @e[type=minecraft:sheep, distance=..20] run tag @s add angered
execute unless entity @e[type=minecraft:sheep, distance=..20] run tag @s remove angered
execute if entity @s[tag=angered] run data modify storage aestd:input AngerTarget set from entity @e[type=minecraft:sheep, distance=..20, sort=nearest, limit=1] UUID
execute if entity @s[tag=angered] run function aestd1:entity/anger
```

## 