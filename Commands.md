# Commands
The addon adds various slash commands to interact with its features.
All commands added by the addon start with `/cs` followed by a space and the name of the command.
Some commands take extra arguments, which are separated with spaces.
See the command list given below.

## Core commands

### `/cs help`
* `/cs help` shows the list of commands.
* `/cs help <command>` shows an explanation of the specified command.

### `/cs set`
* `/cs set <stat> <value>` sets the given stat to a given value.

For example: `/cs set str 15`

### `/cs roll`
* `/cs roll <stat>` rolls with the given stat modifier.

For example: `/cs roll str`

### `/cs stats`
* `/cs stats` shows the stats you have and their values.

### `/cs heal`
* `/cs heal combat` performs a combat heal roll (d14 + CHA mod).
* `/cs heal safe` performs an out of combat heal roll (d18 + CHA mod).
* `/cs heal` does the same as `/cs heal combat`.

### `/cs level`
* `/cs level <name>` sets your character's power level to the specified level.

Accepted values for the `<name>` parameter are:
* `novice`
* `apprentice`
* `adept`
* `expert`
* `master`

### `/cs validate`
* `/cs validate` checks whether your stat block is valid.

This command will calculate the number of SP points you have given your level, and determine whether or not you have correctly spent that number on your stats.
If your stats are invalid, a message will be displayed describing why.

### `/cs hp`
* `/cs hp max` sets your current HP to your max HP.
* `/cs hp <value>` sets your current HP to the given value.

### `/cs addpet`
* `/cs addpet <name>` adds a pet with the given name.

You can not have more than one pet with the same name.

### `/cs pets`
* `/cs pets` shows a list of your pets and their stats.

### `/cs removepet`
* `/cs removepet <name>` removes the pet with the given name.

### `/cs pethp`
* `/cs pethp <name> max` sets the pet with the given name's current HP to their max HP.
* `/cs pethp <name> <value>` sets the pet with the given name's current HP to the given value.

### `/cs half`
* `/cs half <x> up` shows half the value of `<x>`, rounded up.
* `/cs half <x> down` shows half the value of `<x>`, rounded down.
* `/cs half <x>` does the same as `/cs half <x> up`.

For example:
* `/cs half 5 up` results in the value 3, as 5 / 2 = 2.5 is rounded up.
* `/cs half 5 down` results in the value 2, as 5 / 2 = 2.5 is rounded down.

### `/cs raidrolls`
* `/cs raidrolls` toggles raid roll messages on and off.

When raid roll messages are on, the results of rolls including modifier are sent to Party/Raid chat after rolling.
By default, this setting is **off**.
This setting is saved, so if you turn this on and restart the game, it will still be on (and same for off).

## Extension commands

### `/cs trp`
**Requires Total RP 3.**

* `/cs trp` toggles whether your stats are allowed to overwrite your TRP's OOC information.

By default, this setting is **off**.
If you turn this on, your TRP's OOC section is replaced by your HP and stats whenever one of them is updated.
This overwrites anything else you had in there, so make sure this is actually what you want!
This setting is saved, so if you turn this on and restart the game, it will still be on (and same for off).
