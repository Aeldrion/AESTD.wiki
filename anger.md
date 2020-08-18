This function angers the executing entity against another one, if the specified target is a valid target and is within reach.

The following mobs can execute this function as intended:
* Zombie piglins
* Piglins
* Bees
* Wolves
* Endermen
* Iron golems
* Polar bears

Other neutral and hostile mobs can also be angered using this function, but will be damaged for technical purposes (the mob will flash red but its health will stay the same). Furthermore, the anger duration can only be defined for mobs in the list above, and other mobs are not guaranteed to change their anger target if they already have a target that is within reach.

Passive mobs and non-mob entities cannot be forcibly angered.

## Input

* `aestd:input AngerTarget` storage tag: the UUID of the anger target as an int array
* `$in.anger_time aestd` score: the anger duration in ticks, if applicable

## Examples

The following function will force all bees to attack a random player for 20 minutes:
```mcfunction
data modify storage aestd:input AngerTarget set from entity @r UUID
scoreboard players set $in.anger_time aestd 24000
execute as @e[type=minecraft:bee] run function aestd1:entity/anger
```

The following functions will get iron golems to attack nearby sheep:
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

## Technical details

Mobs in the list above, except piglins, have since 1.16 `AngryAt` and `AngerTime` NBT tags. Piglins have a `"minecraft:angry_at"` memory in `Brain.memories` that works the same way. For all these mobs, everything there is to do is copy a UUID and store a score to the executing entity's NBT data.

Other neutral and hostile mobs are dealt using an older and less convenient method. A lingering potion's area effect cloud is summoned at the executing entity's position, and its owner is set to the specified anger target. The area effect cloud has Instant Healing and Instant Harming effects with an amplifier of 31, so that the executing entity does not take actual damage. When hurt, it will try to retaliate against the entity that is the presumed lingering potion thrower.