## Usage
`ban [<ALL | NEW | SELECT>] <site>`

## Description
The `ban` command is used to prevent anyone from a site with a hostname containing the
site substring from logging in to the game. A site may be banned to ALL, NEW
or SELECT players. Banning a site to NEW players prevents any new players
from registering. Banning a site to ALL players disallows ANY connections
from that site. Banning a site SELECTively allows only players with site-ok
flags to log in from that site. Ban with no argument returns a list of
currently banned sites.

Notice: The banning of domains is not effective in times of dynamic IPs and VPNs.

## Example
`ban new ai.mit.edu`

Prohibits new players from that domain.

## See also
[[UNBAN|UNBAN]]
