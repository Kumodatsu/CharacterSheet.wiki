The addon adds various slash commands to interact with its features.
All commands added by the addon start with `/cs` followed by a space and the
name of the command.
If you have other addons installed, it is possible `/cs` is taken by one of
them.
In that case, you can use `/charsheet` instead to run this addon's commands.
Some commands take extra arguments, which are separated with spaces.

Below is an exhaustive list of all the commands available.
Click on a command for information on what it does and how to use it.
You can also use `/cs help` in game to see the list of commands, and
`/cs help <command>` for information about a specific command.

# Index
These commands are included as of [version 0.6.0][version].

## Core commands
* [`/cs addresource`](#addresource)
* [`/cs heal`](#heal)
* [`/cs help`](#help)
* [`/cs hp`](#hp)
* [`/cs level`](#level)
* [`/cs pet`](#pet)
* [`/cs petatk`](#petatk)
* [`/cs pethp`](#pethp)
* [`/cs raidrolls`](#raidrolls)
* [`/cs removeresource`](#removeresource)
* [`/cs roll`](#roll)
* [`/cs set`](#set)
* [`/cs setpetatk`](#setpetatk)
* [`/cs setresource`](#setresource)
* [`/cs stats`](#stats)
* [`/cs toggle`](#toggle)
* [`/cs validate`](#validate)
* [`/cs version`](#version)

## Extension commands
These commands are only available when another addon is installed.

### TRP3
These commands require TRP3.

* [`/cs trpclearstats`](#trpclearstats)
* [`/cs trpcur`](#trpcur)
* [`/cs trpooc`](#trpooc)
* [`/cs trpstats`](#trpstats)

# Commands
## `addresource`

    /cs addresource <name> <min> <max> <color> <textcolor>

 argument      | description
---------------|----------------------------------------------------------
 `<name>`      | any name without spaces
 `<min>`       | any integer
 `<max>`       | any integer greater than min
 `<color>`     | an optional the background color for the display bar
 `<textcolor>` | an optional text color for the display bar

Adds a resource with the given name and minimum and maximum values.
If colors are specified, the UI bar will use those.
Accepted colors are `red`, `green`, `blue`, `yellow`, `cyan`, `magenta`,
`white`, `black`, `grey` or `gray`, `lightblue`, `purple` and `orange`.

### Example

    /cs addresource Sanity 0 10 purple white

This adds a sanity resource with values ranging from 0 to 10, with the following
UI bar:

![resource bar](./images/resource-bar.png)

## `heal`

    /cs heal
    /cs heal <combat-state>

 argument         | description
------------------|----------------------------------------------------------
 `<combat-state>` | one of `safe`, `combat`

Performs a heal roll.
Uses either a d14 or d10 depending on `<combat-state>`.
If `<combat-state>` isn't provided, defaults to a combat roll (d10).

### Example

    /cs heal safe

Performs a d10 heal roll.

## `help`

    /cs help
    /cs help <command>

 argument    | description
-------------|----------------------------------------------------------
 `<command>` | a command name

Displays an exhaustive list of all commands provided by the addon.
If `<command>` is provided, displays the given command's description.

### Example

    /cs help addresource

Shows the description for the command `/cs addresource`.

## `hp`

    /cs hp max
    /cs hp <value>

 argument  | description
-----------|----------------------------------------------------------
 `<value>` | an integer greater or equal to -5 and smaller or equal to your maximum health

`/cs hp max` sets your HP to its maximum value.
If you provide a value, your HP is set to that value.

### Example

    /cs hp 15

Sets your HP to 15, assuming your maximum health is not lower than that.

## `level`

    /cs level <power-level>

 argument        | description
-----------------|----------------------------------------------------------
 `<power-level>` | one of `novice`, `apprentice`, `adept`, `expert`, `master`

Sets your character's power level.
If the new power level results in your skill point distribution becoming
invalid, points are automatically deducted from your attributes until it becomes
valid again.

### Example

    /cs level master

Sets your power level to Master.

## `pet`

    /cs pet

Toggles the pet UI in your stats frame.

## `petatk`

    /cs petatk

Performs a pet attack roll and displays the final damage number.

## `pethp`

    /cs pethp max
    /cs pethp <value>

 argument  | description
-----------|----------------------------------------------------------
 `<value>` | an integer greater or equal to -5 and smaller or equal to your pet's maximum health

`/cs pethp max` sets your pet's HP to its maximum value.
If you provide a value, your pet's HP is set to that value.

### Example

    /cs pethp 15

Sets your pet's HP to 15, assuming their maximum health is not lower than that.

## `raidrolls`

    /cs raidrolls

Toggles raid roll messages on and off.

## `removeresource`

    /cs removeresource

Removes your custom resource if it exists.

## `roll`

    /cs roll <stat> <mod>

 argument | description
----------|----------------------------------------------------------
 `<stat>` | an attribute name, one of `str`, `dex`, `con`, `int`, `wis`, `cha`
 `<mod>`  | an integer value to be added to the roll's result

Rolls with a given stat.
If a bonus modifier `<mod>` is provided, this value is added to the roll's
result.
This modifier can also be negative.

### Example

    /cs roll str -5

Rolls a Strength check with a -5 penalty.

## `set`

    /cs set <stat> <value>

 argument  | description
-----------|----------------------------------------------------------
 `<stat>`  | an attribute name, one of `str`, `dex`, `con`, `int`, `wis`, `cha`
 `<value>` | an integer greater or equal to 5 and smaller or equal to 24

Sets the given attribute to a value, if you have enough skill points to do so.

### Example

    /cs set str 24

Sets your Strength to 24, assuming you have enough skill points.

## `setpetatk`

    /cs setpetatk <stat>

 argument | description
----------|----------------------------------------------------------
 `<stat>` | an attribute name, one of `str`, `dex`, `con`, `int`, `wis`, `cha`

Sets your pet attack attribute.
Note that you should not change this from the default (Charisma) without the
game master's permission.

### Example

    /cs setpetatk int

Sets your pet attack attribute to Intelligence.

## `setresource`

    /cs setresource <value>

 argument  | description
-----------|----------------------------------------------------------
 `<value>` | an integer within the valid range of your custom resource

Sets your resource value to the specified value, assuming it is within the valid
range.

### Example

    /cs setresource 5

Sets your custom resource to 5 assuming this is within range.

## `stats`

    /cs stats

Displays your stats in the chat.

## `toggle`

    /cs toggle <frame>

 argument  | description
-----------|----------------------------------------------------------
 `<frame>` | one of `stats`, `edit`, `resource`

Toggles the specified UI frame on or off.

### Example

    /cs toggle stats

Toggles the stats frame.

## `validate`

    /cs validate

Checks whether your stat block is valid.
This command is somewhat useless now, because it's not possible to create
invalid stat blocks.
However, it will still tell you if you have any unspent skill points remaining.

## `version`

    /cs version

Displays the addon's current version number.

## `trpclearstats`
**Requires TRP3.**

    /cs trpclearstats

Removes your stats from your TRP info if they are there, leaving the rest of the
contents intact.

## `trpcur`
**Requires TRP3.**

    /cs trpcur <content>

 argument    | description
-------------|----------------------------------------------------------
 `<content>` | any text

Sets your TRP Currently information to the given content.

### Example

    /cs trpcur Minding their own business.

Sets your TRP Currently to "Minding their own business.".

## `trpooc`
**Requires TRP3.**

    /cs trpooc <content>

 argument    | description
-------------|----------------------------------------------------------
 `<content>` | any text

Sets your TRP OOC information to the given content.

### Example

    /cs trpooc Walkups welcome!

Sets your TRP OOC to "Walkups welcome!".

## `trpstats`
**Requires TRP3.**

    /cs trpstats off
    /cs trpstats <section>

 argument    | description
-------------|----------------------------------------------------------
 `<section>` | a TRP section, one of `cur` and `ooc`

`/cs trpstats off` will make your stats not appear in your TRP information.
This is the default.
`/cs trpstats <section>` will make your stats appear in the given section of
your TRP information.
This will not overwrite anything else you've written there; it will simply be
added onto the beginning.

### Example

    /cs trpstats ooc

Makes your stats appear in your TRP's OOC section.

[version]: <https://github.com/Kumodatsu/CharacterSheet/releases/tag/v0.6.0>
