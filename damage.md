This function damages the executing entity by a specified amount of health. It ignores armour reduction, resistance and shield blocking but supports escaping death using totems of undying. Bypasses absorption hearts for players. The damage can be attributed to another entity, which can be useful for anger mechanisms and experience drops. Creative mode and spectator mode players are unaffected.

## Input

* `$in.damage aestd` score: defines the damage that is dealt to the executing entity. 100 corresponds to one health point, 200 corresponds to a full heart of damage.
* `aestd.damage.fire` tag: if the executing entity has this tag, it will be set on fire.
  * `$in.damage.fire_duration aestd` score: how long the fire should last in ticks.
* `aestd.damage.hurt_by_entity` tag: if the executing entity has this tag, the damage will be attributed to another entity.
  * `aestd:input Attacker` storage tag: the UUID of the attacker, as an int array.