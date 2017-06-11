## Usage
`STAT [player|object|mobile|file] <name>`

## Description
The `stat` command is used to display information about players,
monsters, and objects in the game. The type argument is optional.

STAT PLAYER will search only for players; useful for players with
potentially ambigous names like Snake.

STAT OBJECT will search only for objects.

STAT MOBILE will search only for NPCs.

STAT FILE is used to stat players who are not logged in; the information
displayed comes from the DB.

## Example
`stat Puppet`  
`stat player Snake`  
`stat mobile Greg`  
`stat file Shadow`  
`stat object Fairlight`

## See also
[[VSTAT|VSTAT]]