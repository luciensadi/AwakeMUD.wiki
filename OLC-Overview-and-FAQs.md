# Overview

**OLC** is short for On-Line Creation, which is the name of the system we use for modifying the game world.

If this is your first time using OLC, welcome! We have a menu-based system that we've tried to make intuitive.
- todo: explain concepts such as vnums
- todo: link to policies etc

Please see the [[index|The-Definitive-Builder's-Guide]] for information on the specific commands that can be used.


# FAQ

## How do I get started?

Contact the head builder, Vile. It may take him awhile to get back to you-- it's a volunteer job and we're all in it for the fun.

## How do I load the things I've created?

### Rooms
These exist the moment you finish editing them. You can travel to any room you can access with `goto <vnum>`, like `goto 12345`.

### Objects
Objects may be loaded on a temporary basis with `iload <vnum>` or `wizload object <vnum>` (these commands do the same thing). In order to make the object load on a permanent basis, you will need to [[write zone commands|All-About-Zone-Commands]] to load them into the game.

### Mobs
Mobs may be loaded on a temporary basis with `wizload mob <vnum>`. If you want them to load permanently, you'll want to use a [[zone command|All-About-Zone-Commands]] to do so.

### Vehicles
Vehicles may be loaded without an owner by using `wizload veh <vnum>`. If you want to set its owner, use `vset <vehicle> owner <your ID number>` (your ID number can be seen with `stat self`). Alternatively, you can wizload the vehicle in a vehicle shop's storeroom such as room 10022 or 1398, then purchase the vehicle at the corresponding shop (10021 or 1399, respectively). If you want your vehicle to be permanently for sale in that shop, talk to Vile to get it added.

## How do I test things?

You'll want to use a mortal (non-staff) character for testing out your new areas. Staff characters have extra perks and settings that interfere with proper testing. It's recommended to have your staff character online as well so you can simplify movement of your test character-- for example, `transfer <target>` will summon the target to you, or `teleport <target> <destination vnum>` will send them to the specified destination.

## I'm done, what do I do now?

Double check your own zone with audit <zonenum> command to see potential common issues, and take a moment to walk through your zone to look for any final spellchecking issues or other changes you want to make. Once you're satisfied, use `audit submit` to lock your zone and notify staff that it's ready for review.

## What if I have additional questions not answered here?

Feel free to join our Discord server at https://discord.gg/bKBpvNj and ask there!

# Glossary

A **vnum** is a positive integer that the game uses to refer to anything in-game. 
- Rooms, objects, mobs, vehicles, and all other things in the game have vnums-- for instance, Grog's vnum is 35500, while Stacie's vnum is 35502. 
- Confusingly, the indexes for objects, mobs, vehicles, rooms, etc are separate, so the same vnum can refer to multiple things (vnum 35500 is Grog, and the room Grog's standing in, and a Dante's Inferno nightclub pass...)

A **zone** is a collection of vnums.
- By default, a zone contains 100 vnums (0-99), starting with its own number multiplied by 100. For example, zone 6 (Taxicabs and Standard Gear) contains vnums 600-699.
- Zones have their own reset logic, in which you can specify *zone commands* that cause certain things to happen in the zone on a specified schedule.
- They also specify concepts like jurisdiction, security level, and importantly, the ID numbers of the builders who are authorized to edit the zone.
For more information on zones, including the commands used to list and edit them, see [[the zone editing page|Zone-Editing]].

**[[Zone commands|All-About-Zone-Commands]]** are the instructions you can write into a zone to specify what NPCs should be loaded where; whether doors should be closed/locked; where vehicles and items load; etc.