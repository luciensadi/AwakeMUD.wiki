Welcome to the builder's guide! If you're reading this, you're probably looking to contribute content to CE or one of its successors, so let me start out by saying THANK YOU! By adding content, you're helping players around the world discover the magic of Shadowrun and the joy of being part of a hobbyist community.

If this is your first time building on any MUD, we recommend [getting familiar with the On-Line Creation (OLC) system](https://github.com/luciensadi/AwakeMUD/wiki/OLC-Overview-and-FAQs) before you dive in. In brief, we have a menu-based OLC system that gives you a list of fields to fill in for each created thing.

If you're already familiar with OLC systems, the Technical Guide section of [the Builder's Guide index](https://github.com/luciensadi/AwakeMUD/wiki/The-Definitive-Builder%27s-Guide) lists the currently-available editing tools. You can click into those headings for info on how to use each tool.

# Tips on Having a Successful Build

## Have a theme, narrative, and minimum viable area

When building, it's critically important to start with a **clearly defined** theme, narrative, and minimum viable area. If you simply dive in and start building without knowing what you want to accomplish and what it will look like when it's done, you run a very high risk of writing yourself into a corner and burning out.

Thankfully, this isn't all that much work to do!
- A **theme** can be something as simple as "a sprawling jungle full of old-growth trees and predators", "a creaky abandoned factory full of rust and pitfalls that's been taken over by a local gang", or "a sterile cubicle farm, clean and discomforting".
- A **narrative**... TODO ADD INFO ABOUT WHAT A NARRATIVE AND GOAL LOOK LIKE HERE
- The **minimum viable area** (MVA, aka [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product)) defines the minimum set of rooms, mobs, etc needed to convey your narrative. It lets you know when your base area is done, after which you can choose to expand on it as desired. 

Having all three of the above points makes you orders of magnitude more likely to succeed with your build.

#### ***Burnout from not having the above is extremely common, so please take this seriously!***

## Map it out

Many of our builders see more success when they map out their zone before they start building it. This can be on paper, on a draw document, in a spreadsheet-- wherever works best for you. This helps with visualizing and understanding your zone, which makes explaining it to others and laying it out in the game much easier.

All you have to do is draw boxes for your rooms, draw lines between them for exits, and add a little information about them. "Sewer pipe with aggro rats", "dojo with head of sect", etc is just fine.

## Consolidate VNUMs

> "If I had more time, I would have written a shorter letter."

We recommend minimizing the rooms/objects/etc you use to tell your story. For example, while it can be realistic to have a 20-room-long winding path in your zone, players are likely to speedwalk through that path, so you'll have written 20 winding-path descriptions for little benefit. Instead, write only a few rooms for your path and convey its length through the descriptions.

This also applies to adding those extra nooks and crannies to areas. We recommend starting with the smallest area that will tell your story (aka minimum viable product or MVP), building that out completely, and then adding side rooms and other cool concepts once you have a solid core of completed work to extend from.

## Audit often

We've added an **AUDIT <zonenum>** command to the buildport that will run checks for common issues on your area. By running it early and often, you can adjust your build strategy to match what the game expects, saving you from going back and making many changes later.

## Clone is your friend

We have zones with canon items (TODO: list them, and tell players to directly reference them, or clone if they want to change something), template mobs (TODO: list), etc. Using a clone command such as `iclone`, `mclone` etc allows you to copy these templated things into your zone, saving you time on re-entering the same data. You can also clone things within your zone, but please take care to edit them to be different from each other if you do so.