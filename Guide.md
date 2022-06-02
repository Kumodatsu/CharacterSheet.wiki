To begin using the addon, click the Character Sheet button on your minimap.

![minimap icon](./images/minimap-icon.png)

This will open the minimap menu, from which you can access the settings menu and
all of the addon's UI:

![minimap menu](./images/minimap-menu.png)

## Editing your character sheet

Click on "Edit frame" in the minimap menu.
This will toggle the edit frame, which you can use to edit your character sheet.

![edit frame](./images/edit-frame.png)

Click on the power level in the top of the frame (by default, it's "Adept") to
change your power level, affecting how many base HP and skill points you have.
Use the arrow buttons to distribute your skill points across your attributes to
your liking.
The SP value in the bottom of the frame shows how many skill points you have
left to spent.
The addon won't let you create invalid stat blocks (for example, one where you
have more points than allowed), so you don't have to worry about that.

## Using your character sheet

Click on "Stats frame" in the minimap menu.
This will toggle the stats frame, which allows you to use the character sheet
that you made using the edit frame.

![stats frame](./images/stats-frame.png)

The green bar in the top represents your health.
Use the `-` and `+` buttons to decrement and increment your health.
Click on an attribute name to roll that stat.
You will automatically roll 1-20, and the total result (roll + attribute value)
is displayed in your chat, like this:

![roll](./images/roll.png)

If raid rolls are enabled, the total will be displayed in party or raid chat
when you are in a party or raid, so that other group members can see. This is
disabled by default, but you can enable it through the options menu, which you
can access fromt he minimap menu.

Coming back to the stats frame, below your attributes is the heal button.
Click on it to perform a heal roll.
This is either a safe (out of combat) heal or a combat heal.
You can switch between the two by clicking the combat icon to the left of the
heal button.

![safe heal](./images/safe-heal.png)
![combat heal](./images/combat-heal.png)

## Using pets

You can toggle the pet UI to by clicking "Pet" in the minimap menu.
This adds a pet health bar and pet attack button to the stats frame.

![stats frame with pet](./images/stats-frame-pet.png)

Use the `-` and `+` buttons to decrement and increment your pet's health.
Click the pet attack button to roll a pet attack roll.
The total damage number is displayed in your chat (or party/raid chat if raid
rolls are enabled).

![pet attack roll](./images/pet-attack-roll.png)

## Adding a custom resource

Some events may use event specific mechanics, such as cold resistance or sanity.
The addon allows you to keep track of these custom resources as well.
Click "Manage resource" in the minimap menu to open the resource frame.

![resource frame](./images/resource-frame.png)

Fill in a name, minimum value and maximum value for the custom resource.
You can also choose a background and text color for the resource bar in the UI.
You will get a new bar underneath your health bar in the stats frame.

![custom resource](./images/custom-resource.png)

To remove the resource, click "Disable resource" in the resource frame.

## TRP

If you have TRP3 installed, you can choose to have your stats be displayed in
your TRP tooltip.
This is useful to show your health to other players, for example.
By default, this behavior is off, but you can enable it through the options
menu (click "Options" in the minimap menu).
Set the "TRP Stats" option to "Currently" or "OOC" to display your stats in
either your Currently or OOC information respectively.
It will display in your TRP tooltip like this:

![TRP stats](./images/trpstats.png)

It is automatically updated when any of the displayed values change.
If the information doesn't immediately appear in your TRP after enabling the
option, you may have to force it to update first by temporarily changing some
value, such as your health.

## Commands

If you prefer, you can also use the addon entirely with slash commands.
See the [Commands](Commands) page.
