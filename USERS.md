## Usage
`users [-k|-o|-p|-d|-n|-h]`

## Description
The `users`command is used to display a list of all sockets (i.e., connections)
currently active on the MUD. The multi-column display shows the socket number
(used by [[DC|DC]]) and name of the player connected, connection state,
idle time, and hostname.

The following switches are available:  
`-k` or `-o` Show only killers/outlaws  
`-p` Show only sockets in state 'Playing'  
`-d` Show only non-playing (deadweight) sockets  
`-n <name>` Show the socket with `<name>` associated with it  
`-h <host>` Show all sockets from `<host>`

## Example
`users`  
`users -p`

## See also
[[DC|DC]]