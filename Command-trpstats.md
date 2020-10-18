This command only exists if TRP3 is installed.

### Usage
* `/cs trpstats <mode>`

`<mode>` is one of `off`, `cur`, `ooc`

### Description
`/cs trpstats <mode>` is used to set how the addon interacts with your TRP
information.
When set to `off`, nothing is ever altered.
This is the default mode.
`/cs trpstats cur` and `/cs trpstats ooc` set the addon to overwrite your TRP
Currently or OOC respectively with your HP and stats (see image).
Any time your HP or stats change, it will automatically be updated in your TRP.
Only change the mode if you are absolutely certain you are alright with the
addon overwriting your TRP information!

![TRP stats example](./images/trpstats.png)

### Example

    /cs trpstats off

This disables the addon from overwriting your TRP information (this is the
default).
