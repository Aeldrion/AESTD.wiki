Returns the distance between the executing entity and the executing position, with a scale of 50. Caps at 926 blocks.

## Output

* `$out aestd` score: the distance. 50 = 1 metre.

## Example

The following functions display the distance in metres of every player to the nearest creeper, if there is one in a 32 blocks radius.
```mcfunction
# mypack/main.mcfunction
execute as @a at @s if entity @e[type=minecraft:creeper, distance=..32] run function mypack:distance_to_nearest_creeper

# mypack/distance_to_nearest_creeper.mcfunction
execute at @e[type=minecraft:creeper, sort=nearest, limit=1] run function aestd1:entity/get_distance
scoreboard players operation $out aestd /= $50 aestd.const
tellraw @s actionbar {"score": {"name": "$out", "objective": "aestd"}}
```