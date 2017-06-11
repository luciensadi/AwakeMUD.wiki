## Usage
`STAT [player|object|mobile|file] <name>`

## Description
The `stat` command is used to display information about players,
monsters, and objects in the game. The type argument is optional.

`stat player` will search only for players; useful for players with
potentially ambigous names like Snake.

`stat object` will search only for objects.

`stat mobile` will search only for NPCs.

`stat file` is used to stat players who are not logged in; the information
displayed comes from the DB.

## Example
`stat Puppet`  
`stat player Snake`  
`stat mobile Greg`  
`stat file Shadow`  
`stat object Fairlight`

## See also
[[VSTAT|VSTAT]]