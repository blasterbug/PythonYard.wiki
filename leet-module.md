# leet module

This module is design to deal with a sort of leet (1337) language.

### conversion table

char  | 1337
:------:|:------:
space | empty
`a`   | `4`
`b`   | `6`
`c`   | `c`
`e`   | `3`
`i`   | `!`
`l`   | `1`
`o`   | `0`
`s`   | `5`
`t`   | `7`
`z`   | `2`

### Functions reference

#### `char char2leet( plain )`
Convert a char to a leet one.

###### Parameters
`plain` a char to convert to leet.

###### Returns
`char` the leet char matching with the plain one.

#### `char leet2char( leet )`
Convert a char to a leet one.

###### Parameters
`leet` a leet char.

###### Returns
`char` the plain char matching with the leet one.

#### `leet plain2leet( plain )`
Convert a plain string to a leet one.

###### Parameters
`plain` a plain string.

###### Returns
`leet` the plain string converted to leet.

#### `plain leet2plain( leet )`
_Unleet_ a string.

###### Parameters
`leet` a leet string

###### Returns
`plain` the matching plain string.
