`/air <targets> (set | add) <amount>`

Sets the air of the targets or adds to it. When adding, the amount is allowed to be below zero, allowing you to subtract air. If the air of a target is increased to a value its maximum, it is automatically set to its maximum air value.


`/calculate (value <value> | command <command>) (+ | - | * | / | % | =) (value <value2> | command <command2>)`

Runs a calculation using two values and a specified operation (addition, subtraction, multiplication, division, modulo, or comparison). The value can either be an integer or a quoted string, representing a command that is parsed, executed, and its result integer used as the value in the operation. Note that even `calculate` can be used as the command, which allows one to nest calculations. The comparison operation (`=`) returns 1 if the two values are equivalent or 0 if they are not.
This is one of the mod's older commands and will be expanded upon in the future.


`/damage ...`
* `... fire -> damage` - plays the fire sound effect and counts as fire damage. players are invulnerable to this damage when the relevant gamerule is set to false or when the Fire Resistance effect is applied
* `... explosion -> damage` - counts as explosive damage
* `... magic -> damage` - counts as magic damage
* `... projectile -> damage` - counts as projectile damage
* `... aggroless -> damage` - will not make the targets angry if they are neutral mobs
* `... headhurt -> damage` - deals extra damage to the targets' helmets where applicable
* `... scaled -> damage` - sets the damage value to scale with difficulty
* `... fall -> damage` - counts as fall damage and damage value is reduced by Feather Falling. players are invulnerable to this damage when the relevant gamerule is set to false
* `... pierce (magic | invulnerability | armor) -> damage` - damage value is unaffected by specified things, magic meaning enchantments and status effects. invulnerability-piercing damage will violate gamemode and gamerules
* `... from <sourceEntity> <thorns> -> damage` - damage will now have a source entity specified by `<sourceEntity>`. knockback etc. will be applied to the targets, and any damage modifiers the source entity has will apply as well. the damage is always scaled with difficulty. if `<thorns>` is true, the damage will count as thorns damage and will play the thorns sound effect
* `... run <targets> <amount> <sourceString>` - executes the damage on specified targets at a float amount. the death message is in the format `death.attack.<sourceString>`. if `from` has been set for this damage, `player` or `item` will be appended to the death message's translation key where applicable, so plan accordingly if you are making your own death messages.


`/damageitem <targets> <amount> <slot>`

Damages the items in the targets' slots for a given integer amount of damage points. It respects rules of item damage, such as the Unbreaking enchantment or the gamemode of the target. When the item is damaged to below 0, it will break.


`/dreameffect {vanilla arguments} [<hideIcon>] [<isAmbient>]`

Upgraded version of `/effect` which has options to set the icon displaying or the effect being ambient. Ambient effects have a blue border around them and their particles are barely visible (vanilla's beacon effects are an example).


`/dreamexecute ...`
* `... {vanilla arguments} -> dreamexecute`
* `... store ({vanilla arguments} -> dreamexecute | player <player> ...)`
* * `... item <slot> <path> (int | float | short | long | double | byte) <scale> -> dreamexecute` - like `execute store result data`, but for a player's item. note this means the path is for a tag within the item's NBT, not the player's (don't do `SelectedItem.tag.<your target>`, for example)
* * `... motion (x | y | z) -> dreamexecute` - store value into one of the player's motion values
* * `... health -> dreamexecute` - store into the player's health
* * `... food -> dreamexecute` - store into player's hunger bar level
* * `... saturation -> dreamexecute` - store into player's saturation value
* * `... exhaustion -> dreamexecute` - store into player's exhaustion
* * `... air -> dreamexecute` - you get the idea
* * `... fire -> dreamexecute` - store into player's time on fire, in ticks
* * `... freeze -> dreamexecute` - store into player's time frozen, in ticks
* * `... effect <effect> (duration | amplifier) -> dreamexecute` - stores into the duration or amplifier of the specified effect's instance on the player


`/exhaust <targets> <amount>`

Increases the targeted players' exhaustion by a float amount.


`/feed <targets> <foodLevel> [<saturation>]`

simulates the targeted players eating food with specified benefits. saturation defaults to 0.0


`/freeze <targets> <ticks>`

Freezes the targets for specified tick time. This respects leather armor rules.


`/health (add | set) <targets> <amount>`

Sets the health of the targets or adds to it. Negative amounts are not allowed. Amount is a float value.


`/ignite <targets> <seconds>`

Sets targets on fire for a given number of seconds


`/motion <targets> <value> (x | y | z)`

Sets the motion for the target's specified axis.


`/randomnumber` or `/rng` `<maximum>`

Returns a random integer between 0 and the maximum given (uses Java's `Random.nextInt()`).