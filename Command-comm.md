### Usage
* `/cs comm <channel> <msg>`

where `<channel>` is one of `PARTY`, `RAID`, `GUILD`, `OFFICER`, `BATTLEGROUND`, `WHISPER`;

`<msg>` is any string without spaces

### Description
`/cs comm <channel> <msg>` sends an addon comm message through the specified channel.
If the channel is `WHISPER`, it will be sent only to your current target.
These comm messages will only be received by other players who have the addon.
This command is here for debugging purposes only and should not be used.

### Example

    /cs comm PARTY stat|10:10:10:10:10:10:3

This sends the addon comm message describing a stat block to all party members that have the addon.
