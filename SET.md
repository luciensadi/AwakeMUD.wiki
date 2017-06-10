## Usage
`set  [file|player] <character> <field> <value>`

## Description
The `set` command is a staff member's Swiss Army knife. It is used to set dozens of aspects of
characters, both players and mobiles.

`set <player>` forces set to look for a player and not a mobile; useful for
players with lame names such as "guard".

`set <file>` lets you change players who are not logged on.

For toggled fields, the value must be ON, OFF, YES, or NO.

Possible values:

|Value|Description|
|:---|:---|        
|connlog|Toggles visibility of connlog. Works only on staff|
|invstart|Sets whether players enters game wizinvis.|
|title|Sets a player's title. Useless on mobs.|
|afk|Toggles player's AFK flag. Useless on mobs.|
|maxphysical|Sets maximum physical value.|
|maxmental|Set maximum mental value.|
|physical|Sets current physical value.|
|mental|Sets current mental value.|
|align|FIXME -- What's it do?|
|str|Sets Strength attribute.|
|ess|Sets Essence value.|
|int|Sets Intelligence attribute.|
|wil|Sets Willpower attribute.|
|qui|Sets Quickness attribute.|
|bod|Sets Body attribute.|
|sex|Sets gender. Possible values are 'male', 'female' or 'neutral'|
|ballistic|Sets Ballistic value.|
|nuyen|Sets nuyen in inventory.|
|bank|Sets nuyen in bank account.|
|reputation|Sets Reputation value.|
|initdice|FIXME -- Seems bugged.|
|initroll|FIXME -- Seems bugged.|
|invis|Sets invisibility level.|
|nohassle|Sets NOHASSLE flag. FIXME -- What's it do?|
|frozen|Sets FROZEN flag.|
|karma|Sets Karma value. Value must include two decimals without the point.|
|drunk|Sets DRUNK flag. Either 'off' or value from 0 to 24.|
|hunger|Sets HUNGER level ('off', 0 to 24).|
|thirst|Sets THIRST level ('off', 0 to 24).|
|killer|Sets the KILLER flag. Useless on mobs.|
|level|Sets a player's level. Useless on mobs.|
|room|Sets current room. Works like teleport.|
|roomflag|FIXME -- What's it do?|
|siteok|FIXME -- What's it do?|
|deleted|Sets DELETED flag.|
|nowizlist|FIXME -- Not implemented?|
|loadroom|Sets the room  a player loads in.|
|color|FIXME -- What's it do?|
|idnum|FIXME -- Does nothing?|
|passwd|FIXME -- Seems bugged.|
|nodelete|Sets NODELETE flag.|
|cha|Sets Charisma attribute.|
|mag|Sets Magic attribute. Value must include two decimals without the point.|
|rea|Sets Reaction value.|
|impact|Sets Impact value.|
|newbie|FIXME -- Seems bugged.|
|skillpoints|Sets a player's skillpoints. useless on mobs.|
|totem|Sets a player's totem. Expects numeric value. Works only on shamen.|
|zone|Sets a player's current OLC zone. Useless on mobs.|
|olc|Sets OLC flag.|
|nostat|FIXME -- What's it do?|
|pretitle|Sets a player's pretitle. Useless on mobs.|
|whotitle|Sets a player's whotitle. Useless on mobs.|
|pker|Sets a player's PKER flag. Useless on mobs.|
|index|FIXME -- What's it do?|
|tradition|Sets a player's magic tradition. Expects numeric value.|
|nosnoop|Sets NOSNOOP flag.|
|holylight|Sets HOLYLIGHT flag.|
|wanted|Sets WANTED flag.|
|authorize|FIXME -- What's it do?|
|edcon|Sets the ability to edit rooms in connected zones.|
|notoriety|Sets Notoriety value.|
|pg|Not implemented.|
|rpe|Sets RPE flag.|
|quest|Sets a player's hired toggle.|
|questor|Sets a player's questor toggle.|
|aspect|Sets a player's aspect. Expects numeric value.|
|helper|Sets a player's helper toggle.|
|blacklist|Sets a player's BLACKLIST flag.|

## Example
`set Puppet olc on`

## See also
No related topics