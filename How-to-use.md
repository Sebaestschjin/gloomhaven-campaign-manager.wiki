# Creating a save file

## From the current Gloomhaven save
This is probably the easiest and most common use case. Simply load the workshop component into your current Gloomhaven game and hit its `Save` button (or enter `~save~` in the chat window). After a few seconds a new notebook will be added named `New Savefile`. This notebook contains the created save file. Simply copy the content of this notebook somewhere you will find again later.

## Using an UI
There's an (auto-generated) UI, where you can fill different forms to generate a save file. This might be useful if you want to convert your physical board game into TTS. I don't know if that's really faster then doing everything in TTS but at least you don't have to worry, where everything is. :-)

Here's a description on how you access the UI:
* Copy the content of the [schema file](https://raw.githubusercontent.com/Sebaestschjin/gloomhaven-saveloader/master/docs/gloomhaven.schema.json)
* Open [this tool](https://json-editor.github.io/json-editor/), which generates the UI from the schema file
* Scroll down until there's a section called `Schema`. 
* Replace the whole content of the textbox there with the copied content from step 1.
* Hit the Button `Update Schema`
* Scroll up again. There are now different forms you can use to input you campaign progress.
* When done, copy the content on the right side (the text box under the button `Update Form`). This is your save file.

# Loading a save file
Load the workshop component into a fresh Gloomhaven game. Create a new notebook named `Savefile` and paste the save you want to load into its content. Then hit the `Load` button on the workshop component (or enter `~load~` in the chat window). The game will now auto setup according to the save.


# Requirements/Limitations
The whole process of saving and loading makes some assumptions of the game components, e.g. how they are named, where they are placed, etc. This section shall describe those assumptions and limitations.

## Unlocked abilities
Every ability card that is not part of a deck named `Advanced Abilities` or in any bag is considered unlocked.

## Enhancements
Enhancements can only be saved for characters in the current party. They can also only be loaded for classes in the active party.

## Party
Only 4 characters can be saved and loaded. If more characters are currently created they have to be kept in multiple save files and loaded on demand. This also means that the 5 player variant of the mod is currently unsupported.

## Items
The position of items is only saved for items on the player mat. All other items are considered unequipped and will be put onto a separate deck during loading. This is a bit a bit inconvenient for bag items, as the player mat only as 3 bag slots but characters can have more than 3 bag items (#58).

## Events
The event decks of currently available events must be placed on their respective mats above the scenario. Otherwise the events can't be found. Note that Rift Events aren't supported at the moment and will not be saved or loaded.

## Custom components
Components that where added by the user (e.g. clocks, counters, etc.) are currently not saved and thus can not be loaded again. They have to be saved manually.