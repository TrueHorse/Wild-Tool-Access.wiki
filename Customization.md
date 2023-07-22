# Customization

**This information might not be applicable to older version of Wild Tool Access.**

## Config Options
The following options can be adjusted in your/minecraft/folder/config/wild_tool_access/wild_tool_access.properties or, with the help of [Mod Menu](https://www.curseforge.com/minecraft/mc-mods/modmenu), in game (requires [Cloth Config API](https://www.curseforge.com/minecraft/mc-mods/cloth-config)):
* **toggleMode**: If enabled, you don't need to hold down the key to keep the access bar open.
* **leftClickSelect**: If set to true and the access bar is open, you can use left click to select the current item.
* **escClose**: If set to true and the access bar is open, you can press esc to close it without selecting an item.
* **scrollWithNumberKeys**: If set to true, you can use the number keys to scroll to items in the access bars like you can in your hotbar
* **selectSound1**: This determines the sound that plays, when you select an item in bar 1. This can be set to a value between 0 and 3, with 0 being no sound.
* **selectSound2**: See selectSound1, but for bar 2.
* **barTexture1**: This determines the texture of bar 1. If you don't use your own textures 0 will be the default texture and 1 the one made by my brother.
* **barTexture2**: See barTexture1, but for bar 2.
* **xOffset**: This can be used to offset the bars horizontally from their default position.
* **yOffset**: This can be used to offset the bars vertically from their default position.
* **spaceBetweenSlots**: This determines how much space should be between the respective slots of the bars.
* **leadingEmptySlot**: If set to true, the left most slot of every bar will be empty.
* **heldItemSelected**: If set to true, when opening a bar your currently held item is selected, if it is contained in the bar.
* **itemInfoShown**: This determines what information should be shown about the current item. This can be set to:  
     - non: No Information is shown.  
     - name: The name of the item is shown.  
     - enchantments: The enchantments/potion effects and name of the item are shown.  
     - all: All relevant information about the item should be shown, including for example how much damage it does, if it is a tool.
* **lastSwappedOutFirst**: If set to true and you select an item out of an access bar and you have an item in hand that is contained in that access bar, that item will be in the first slot of that access bar the next time you open it.
* **putToTheRightIfPossible**: If set to true, the item that would be swapped out of your hotbar goes in the slot to the right instead, if that slot is empty.
* **lockSwappingToSlot**: If set to a number between 1 and the size of your hotbar (usually 9), the item swapping will be locked to that hotbar slot. Other numbers disable this option.
* **hotbarSlotAfterSwap**: If set to a number between 1 and the size of your hotbar (usually 9), after swapping your selected hotbar slot will be that hotbar slot. Other numbers disable this option.
* **typeToAccess1**: This determines what items are contained in bar 1. This can be set to tools, swords, ranged weapons, potions, buckets and stuff with stuff being [customizable](https://github.com/TrueHorse/Wild-Tool-Access/wiki/Customization#customizing-what-items-are-contained-in-the-bars).
* **typeToAccess2**: See typeToAccess1, but for bar 2.

## Customizing what items are contained in the bars
As mentioned above, typeToAccess1 and 2 determine what is contained in your access bars. The types tools, swords, ranged weapons, potions and buckets are more or less hard coded (If an item belongs to them is determined by if that item derives from a certain Minecraft class), while stuff can be freely defined.  
To do that you can use the build in [wta-command](https://github.com/TrueHorse/Wild-Tool-Access/wiki/The-wta-command) to add items to stuff, remove items from stuff and list its current content, or you can edit the stuff.json file manually, which can be found at your/minecraft/folder/config/wild_tool_access/stuff.json.

## Textures and Sounds
If you want to replace the build-in textures and sounds by using a resource pack you can find the original files [here](https://github.com/TrueHorse/Wild-Tool-Access/tree/master/src/main/resources/assets/wildtoolaccess) for reference.