### Usage
* `/cs set <stat> <value>`

`<stat>` is one of `str`, `dex`, `con`, `int`, `wis`, `cha`

`<value>` is a positive integer in the range [5, 24]

### Description
`/cs set <stat> <value>` sets the given stat to the given value if this doesn't
result in having an invalid stat block, for example because it would cost too
many SP.

### Example

    /cs set str 15

This sets your strength to 15.
