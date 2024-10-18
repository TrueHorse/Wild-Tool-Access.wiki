# The wta-command

With the wta-command, you determine exactly what your access bar should contain by changing what items are included in what access type.

The first parameter of the command is the name of the type you want to interact with.  
The next argument is for determining what you want to do with that type. You can choose between one of the following actions:  

* list: requires no additional parameters and will list all items currently included in "stuff" in the chat.
* add: requires either an item id, an access type or "inventory" as a additional parameter and will add that item/the items of the type/in your inventory to "stuff".
* remove: requires either an item id, an access type or "inventory" as a additional parameter and will remove that item/the items of the type/in your inventory from "stuff".
* reset: (No longer available as of 1.5.0) requires no additional parameters and will reset "stuff" to containing the default items (torch, ladder, bucket, cobblestone).

Note: Since Forge only has client side commands since 1.18, the command doesn't work client side only in the Forge 1.16.5 version.