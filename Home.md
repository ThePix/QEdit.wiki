This is a first step for creating an editor for Quest 6.

The Quest framework considers room and items to be the same - the only difference is their properties. The editor, however, differentiates the two, and something is either an item or a room. The situation where you want something to be both is very rare, and I feel it is easier for users to keep the two distinct.

Nevertheless, there is still quite a bit of overlap, and where I talk about "objects", I mean both items and rooms.

# The Side Pane

The pane on the left shows a hierarchy of items and rooms, so you can see what item is in what room. Click on an object to see its details on the right. You will see it is highlighted in yellow.

If an object contains other objects (such as a a room or container with items inside, or the player or an NPC holding some items), there will be a small triangle left of the name. Click on the triangles to expand or collapse the list of objects inside this one. This will be saved with your game, by the way.

Use the edit menu to create a new room or item. An item will be added to the currently selected object, a room will be added to the end of the list.

You can also delete the current object or duplicate it.

# The Main Pane

The main pane shows details for the currently selected object. The information is split between different tabs, and what is shown will depend on the object.

# Home

The _Home_ tab shows general information.

The name is a unique identifier for this object. It can only contain letters, numbers and underscores; you will not be able to type in anything else. If there is already an object with the same name, the editor will warn you with a yellow strip across the top.

The location is obviously where the object is; select from a list of current objects. It will not let you select the current object as its own location!

### Editor controls

There are two controls for the editor; this allows you to modify the list on the left to make it easier to find things if you are writing a big game. You can tag a room as a zone, to have the border in white. A zone is a room that contains other rooms; so one zone could be the cave system, another zone the castle and another the forest. There is no effect on your game (though you could make it so there is!), but it makes it easier to work on the castle if the other two zones are collapsed.

You can also change the colour of objects in the side pane too, perhaps to highlight those that need work.

### Templates

The other controls on this tab set the templates, and are only visible for items.

Certain templates are considered mutually exclusive, so are lumped together. Either an item is the player _OR_ an NPC _OR_ is something that can be picked up _OR_ is none of them.

# _Texts_ tab

The first box is the "examine" tab for items or "desc" for rooms. Tick the box if you want this to be a script, a new box will appear where you can list parameters, separated by commas. You will see yellow if it does not compile (though this is not completely reliable as yet).

The second box is for comments. These will be stored as JavaScript comments in the file, so have no effect on the game, but can be useful for making TODO notes or whatever.

# _Exits_ tab

This is where you create a link from the current room to another room (so is not present for items). At the top, you will see all the directions. If the direction is in grey, there is no exit that way. Click a direction to select it; it will become bright yellow.

In the lower section you can work on a specific exit. If there is no exit, you can create one. If there is you can set the destination or delete the exit or go to the destination room.

Note that you can choose whether the list of exits has all objects or just rooms via the _Options_ menu. If you set an exit to go to an item, then change the options to show only rooms, you might find problems when you look at this exit.

Exits can have four types, depending on what you want them to do. The default has no options; just a destination. The "Message script" option allows you to add a message that fires when the player (on NPC) uses the exit. It is called "Message script" because it is most useful to describe the character using the exit.

The "Custom script" option is the most flexible; it fires if the character tries to use the exit. You can set it to decide whether the character can go through, send her to a random destination, anything you want.

The "Standard door script" is a built in script for handling exits with door objects. Link to the door and give it a name.
