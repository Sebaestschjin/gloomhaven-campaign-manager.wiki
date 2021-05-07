# Saving/Loading

First make sure that everything is setup according to the requirements listed below (e.g. some components need to be in specific places).
Then additively load the [workshop mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2163619993) into you Gloomhaven - Fantasy Setup campaign. This will spawn a component that has a `Save` button. Hit that button and wait until you see a green chat message `Savefile created!`. There's now a floopy disc like token at the center of the table. Save this object by right clicking it using the menu entry `Save Object`. Alternatively you can copy the content from the notebook called `New Savefile` (you can find notebooks in the menu bar at the top of TTS).

Now load a fresh instance of the Gloomhaven - Fantasy Setup mod. Either spawn the floopy disc token you saved (go to `Objects -> Saved Objects` from the top menu), or create a new notebook `Savefile` and paste the copied content from the previous notebook. Then again spawn the workshop mod and this time hit the `Load` button. Everything will now be setup according to the save file (might take a while) and you are ready to continue your campaign. :-)


# Requirements/Limitations
The whole process of saving and loading makes some assumptions of the game components, e.g. how they are named, where they are placed, etc. This section shall describe those assumptions and limitations.

Make sure that all components belonging to a player are placed somewhere inside their player area, e.g. don't keep ability cards on the play mat or in the scenario area.

## Events
The event decks of active events must be placed on the deck for active events above the scenario. There's a spot for each event deck. Otherwise the events won't be saved. Events that are not part of the available event deck anymore (the one where events 31- start at) they are considered removed. Those events will then be places next to the available event deck when loading again.
Note that Rift Events aren't supported at the moment and will be neither saved nor loaded.

## Character Abilities
The ability cards a player has in their hand will be saved and loaded again (the order might be different though). Every other ability above level 2 is considered unlocked when it's not part of the `Advanced Abilities` anymore. Every unlocked ability (which includes the starting abilities) that is not in a players hand will be put into their secondary hand during load.

Some characters have revised abilities in the Forgotten Circles expansion. Those will be exchanged automatically for all characters once you load a game.

## Enhancements
Enhancements will be saved for active characters, and the characters inside the class boxes where you draw from. If there's ever a conflicting enhancement, the active characters take precedence over once from the class boxes. E.g. an active Brute character has enhanced the first spot of "Eye for an Eye" with "+1". If a boxed character has enhanced that spot with "Curse" only the "+1" will be saved and "Curse" will be ignored.

When you use the "Remove Player" button to pack up a character, all its enhancements will be applied to the character in the class box. This means all new characters will then automatically have the enhancements of your packed character.

## Party
The regular variant as well as [this 5 player variant](https://steamcommunity.com/workshop/filedetails/discussion/1301493206/2138588424848943387/?ctp=5#c3105766250701339156) are supported. If you create a save from the 5 player variant and load it into a 4 player variant, the fifth character will be created as an inactive character.
When you use the "Remove Player" button the currently active character will be packed up and its box will be moved to the bottom of the party sheet. The packed character will contain all of the item cards and quests cards that have been present at the time of packing. All other objects will be destroyed!

## Items
The position of items is only saved for items on the player mat. All other items are considered unequipped and will be put onto a separate deck during loading. When using the "Add Player" button the player mat will also have 4 additional bag slots on the left side of the player mat. There's no visual mat, but cards will snap to those positions. The position of the items snapped to those positions will also be saved and loaded.

## Envelopes
The contents of envelope B is saved and loaded. The reward for envelope X is also saved and loaded. All other envelopes won't be considered yet.
Note that the envelopes itself are still part of the gamebox after loading and with all its content still intact.

## Scenario
Nothing from the active scenario will be saved.

# Custom content
## Custom Objects
You can save and load any additional object as part of the savefile. Do achieve this, add the tag `Gloom Extension Object` to the object you want to save (right click the object and use the menu `Tags`). All objects with this tag will be saved and loaded at the exact same position with the exact same state.
Some examples I thought about:
* Class boxes of custom characters, so that they will also be loaded.
* A timer object that keeps track of your playing time you want to move over.
* The player reference cards.
* The [Gloomhaven Campaign Tracker](https://steamcommunity.com/sharedfiles/filedetails/?id=2223774734&searchtext=gloomhaven+scenario)

## Scenario Tree
After the save is done you can find a notebook named `Scenario Tree`. You can use that content and import at into the [Gloomhaven Scenario Tree](https://dmungin.github.io/gloomhaven-scenario-tree-ng/) for a nice overview of your scenario progress.

## Custom Classes
Some custom classes are supported as well. During save you don't have to do something special. However if you want to load a save file containing a supported custom class first load the class box into you game. Place it somewhere onto the board.
The following classes are supported:
* all JotL classes
* [Witcher](https://steamcommunity.com/sharedfiles/filedetails/?id=2163619993)

If you'd like a specific class to be supported as well simply leave a note and I'll include it.