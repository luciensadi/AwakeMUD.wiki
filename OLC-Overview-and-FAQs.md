_TODO:_
_- What is OLC?_
_- How do I use it?_
_- How do I load things?_
_- How do I test things?_

A **vnum** is a positive integer that the game uses to refer to anything in-game. 
- Rooms, objects, mobs, vehicles, and all other things in the game have vnums-- for instance, Grog's vnum is 35500, while Stacie's vnum is 35502. 
- Confusingly, the indexes for objects, mobs, vehicles, rooms, etc are separate, so the same vnum can refer to multiple things (vnum 35500 is Grog, and the room Grog's standing in, and a Dante's Inferno nightclub pass...)
- A vnum is only usable if it is contained within a **zone**.

A **zone** is a collection of vnums.
- By default, a zone contains 100 vnums, starting with its own number multiplied by 100. For example, zone 6 (Taxicabs and Standard Gear) contains vnums 600-699.
- Zones have their own reset logic, in which you can specify *zone commands* that cause certain things to happen in the zone on a specified schedule.
- They also specify concepts like jurisdiction, security level, and importantly, the ID numbers of the builders who are authorized to edit the zone.
For more information on zones, including the commands used to list and edit them, see [[the zones page|Zones]].

**[[Zone commands|Zone Commands]]** are the instructions you can write into a zone to specify what NPCs should be loaded where; whether doors should be closed/locked; where vehicles and items load; etc.