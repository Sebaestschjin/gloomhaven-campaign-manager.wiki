# Saving/Loading

First make sure that everything is setup according to the requirements listed below (e.g. some components need to be in specific places).
Then additively load the [workshop mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2163619993) into you Gloomhaven - Fantasy Setup campaign. This will spawn a component that has a `Save` button. Hit that button and wait until you see a green chat message `Savefile created!`. There's now a floopy disc like token at the center of the table. Save this object by right clicking it using the menu entry `Save Object`. Alternatively you can copy the content from the notebook called `New Savefile` (you can find notebooks in the menu bar at the top of TTS).

Now load a fresh instance of the Gloomhaven - Fantasy Setup mod. Either spawn the floopy disc token you saved (go to `Objects -> Saved Objects` from the top menu), or create a new notebook `Savefile` and paste the copied content from the previous notebook. Then again spawn the workshop mod and this time hit the `Load` button. Everything will now be setup according to the save file (might take a while) and you are ready to continue your campaign. :-)


# Requirements/Limitations
The whole process of saving and loading makes some assumptions of the game components, e.g. how they are named, where they are placed, etc. This section shall describe those assumptions and limitations.

Make sure that all components belonging to a player are placed somewhere inside their player area, e.g. don't keep ability cards on the play mat or in the scenario area.

## Events
The event decks of available events must be placed on the deck for for active events above the scenario. There's a spot for each event deck. Otherwise the events won't be saved. Note that Rift Events aren't supported at the moment and will be neither saved nor loaded.

## Character Abilities
The ability cards a player has in their hand will be saved and loaded again (the order might be different though). Every other ability above level 2 is considered unlocked when it's not part of the `Advanced Abilities` anymore. Every unlocked ability (which includes the starting abilities) that is not in a players hand will be put into their secondary hand during load.

## Enhancements
Enhancements will be saved for active characters, characters that are currently boxed and the characters inside the class boxes where you draw from. If there's ever a conflicting enhancement active characters take precedence over boxed charachters which take precedence over the class boxes. E.g. an active Brute character has enhanced the first spot of "Eye for an Eye" with "+1". If a boxed character has enhanced that spot with "Curse" only the "+1" will be saved and "Curse" will be ignored.

## Party
Only 4 characters can be saved and loaded. If more characters are currently created they have to be kept in multiple save files and loaded on demand. This also means that the 5 player variant of the mod is currently unsupported.

## Items
The position of items is only saved for items on the player mat. All other items are considered unequipped and will be put onto a separate deck during loading. This is a bit a bit inconvenient for bag items, as the player mat only as 3 bag slots but characters can have more than 3 bag items.

## Envelopes
Only the contents of Envelope B is saved. All other envelopes won't be considered yet.

## Scenario
Nothing from the active scenario will be saved.


# Custom content
## Scenario Tree
After the save is done you can find a notebook named `Scenario Tree`. You can use that content and import at into the [Gloomhaven Scenario Tree](https://dmungin.github.io/gloomhaven-scenario-tree-ng/) for a nice overview of your scenario progress.

## Custom Classes
Some custom classes are supported as well. During save you don't have to do something special. However if you want to load a save file containing a supported custom class first load the class box into you game. Place it somewhere onto the board.
The following classes are supported:
* [Witcher](https://steamcommunity.com/sharedfiles/filedetails/?id=2163619993)

If you'd like your class to be supported as well simply leave a note and I'll include it.