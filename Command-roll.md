### Usage
* `/cs roll`
* `/cs roll <stat>`
* `/cs roll <stat> <bonus>`

`<stat>` is one of `str`, `dex`, `con`, `int`, `wis`, `cha`

`<bonus>` is an integer

### Description
`/cs roll` rolls 1d20.
If a stat is specified, that stat's value is added to the roll.
If a bonus is also specified, that bonus is added as well.
The final result is displayed in the chat.

### Example

    /cs roll int 5

This rolls 1d20 + 5 + INT and displays the result in the chat.
