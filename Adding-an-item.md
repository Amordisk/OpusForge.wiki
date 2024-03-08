To add an item you first need to define a registry object, look at the other items in the [ModItems.java](https://github.com/Amordisk/OpusForge/blob/main/src/main/java/com/disk/opus/item/ModItems.java) file. 

Do the exact same thing but change the name of the item to fit your new item (the capitalized name is the registryobject name and the uncapitalized underscored name is the internal itemid). 

Then change the class (TestTube, ErlenmeyerFlask, RoundBottomFlask, Item) to Item or an already used flask class if you want it to mimic the behavior of one.

After that you need to add the localization for it, go to [en_us.json](https://github.com/Amordisk/OpusForge/blob/main/src/main/resources/assets/opus/lang/en_us.json) and add "item.opus.[itemid]": "[name you want to appear in game]"

Then to add a texture for your new item you need to go to [the models/item files](https://github.com/Amordisk/OpusForge/tree/main/src/main/resources/assets/opus/models/item), copy one of the pre-existing flask json files and replace the itemid in "layer0" with your items id

Finally put your texture as a png file in [textures/item](https://github.com/Amordisk/OpusForge/tree/main/src/main/resources/assets/opus/textures/item) and make sure its named the same as your itemid but with .png on the end