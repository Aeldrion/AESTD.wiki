This function fakes damage on the executing entity, meaning that it will be hurt (flash red, play hurt sound and panick if its behaviour supports it), but will not lose any health.

== Example ==

This function will hurt every player stepping on green concrete, instantly turning it into red concrete:
```mcfunction
execute as @a at @s if block ~ ~-1 ~ minecraft:green_concrete run function aestd1:entity/fake_damage
execute as @a at @s if block ~ ~-1 ~ minecraft:green_concrete run setblock ~ ~-1 ~ minecraft:red_concrete
```

== Technical details ==

If the executing entity is undead, it is given an Instant Healing effect with an amplifier of 31. With this amplifier, Instant Healing and Harming effects do not actually deal any damage. Likewise, if the executing entity is not undead, it is given an Instant Harming effect. Finally, if the executing entity is a boss mob and is therefore immune to `effect` commands, an area effect cloud is used instead.

Triggers `minecraft:entity_hurt_player` advancement criteria.