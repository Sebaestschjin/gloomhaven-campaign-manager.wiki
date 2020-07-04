# Creating a save file

## From the current Gloomhaven save
This is probably the easiest and most common use case. Simply load the workshop component into your current Gloomhaven game and hit its `Save` button. After a few seconds a new Notebook will be added named `New Savefile`. This notebook contains the created save file. Simply copy the content of this notebook somewhere you will find again later.

### Requirements/Limitations
* Enhancements can only be saved for characters in the current party.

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
## Limitations
* Enhancements can only be loaded for classes in the active party.
* Only 4 characters can be loaded. If more characters are currently created they have to be kept in multiple save files and loaded on demand.