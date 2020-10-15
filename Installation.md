This page describes how to download and install the addon, as well as how to
make backups of your save data.

# How to download
Go to the [releases page](https://github.com/Kumodatsu/CharacterSheet/releases).
Find the section of the version you want.
The latest version is always on top.
At the bottom of the section, there is a small "Assets" drop down.
Click on it, then click on "CharacterSheet.zip" to download (see image).

![download example](./images/download.png)

# How to install
The downloaded zip file contains a single folder called "CharacterSheet".
Drop this folder (not the zip file itself!) into your AddOns folder:

    World of Warcraft\_retail_\Interface\AddOns

If you run the game now, it should work.
You can check by running the command `/cs version` in game.
If the addon name and version are displayed in the chat, the addon was installed correctly.

# How to make backups
The addon saves your data into your World of Warcraft folder.
Account wide data is stored in:
    
    World of Warcraft\_retail_\WTF\Account\<account name>\SavedVariables\CharacterSheet.lua

Character specific data is stored in:

    World of Warcraft\_retail_\WTF\Account\<account name>\<server name>\<character name>\SavedVariables\CharacterSheet.lua

To make a backup of your data, copy these files somewhere safe.
To restore the data, copy the backup files back to the aforementioned locations.

As of version 0.4.3, the character specific files no longer contain any important data.
Backing up the account wide save file is sufficient.
However, if you still have saves created before 0.4.3, you will have to log in
and out once on each of the corresponding characters once to update the account wide file.
Saves made before 0.4.1 will not transfer properly.
0.4.1 is the earliest version for which its saves will load properly in newer versions.
