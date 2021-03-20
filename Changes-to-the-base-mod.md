When using the Gloomhaven Campaign Manager some components and behaviour will be altered in the Fantasy Setup mod. This is done to ensure that all 

## Removing/Adding a character
When you remove an exisiting character the objects of a player's zone will no longer be put into a character box. Instead a new character box will be created and moved to the bottom of the party sheet. The box will only contain the items and quests cards of the character that was packed up. All other items will be destroyed. The items and quests are kept in the box because those are limited, even though the character is inactive.
The information about the character before pack up will be attached to the box and is not lost (as part of its `script_state` which is invisible on the UI and has to be shown via scripting).
When such a character box is later moved onto a player sheet, the character information will be restored. This behaviour is the same as during loading from a save file.

Also when a character is removed its enhancements will be added to the characters class box, so that all future characters of that class automatically contain the enhancements earned by the removed character. You don't have to add them manually to the box. This feature is also useful when you retire a character.

This also means the whole process of packing up a character is slower than in the regular base mod.

