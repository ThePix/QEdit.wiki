So you want to create a text adventure in Quest 6...

The editor is currently under construction, so be prepared for it to change. It is in a state when you can play around and get an idea of what it will be like - and perhaps give me some feedback too. The underlying format of the file should be stable, so you should be able to upgrade to new versions without a problem, however _I cannot guarantee that as yet._

Note that I am using "location" to refer to a place a player can go to, "item" to mean an object that can be manipulated in some way, and "object" to refer to both. In Quest 6 everything in the game world is an object; either a "room" or an "item". 


# New Game

The app opens up to look broadly like Quest 5, with a menu bar across the top, a hierarchy of objects down the left and the main area for the current object in the centre, with different features accessed via tabs.

_If you see three panes, the one on the right is for development, and can be turned off by going to_ View - Toggle Developer Tools.

If you already have a game open, go _File - New_ to start a new game.

Your new game already has a room, the lounge, and an object, the player, as well as a Settings object. Click on the lounge in the hierarchy on the left; it will be highlighted in yellow, and its details will appear in the main pane.

Chances are that your game does not start in the lounge, so firstly, we will rename this object. We will call it "parlour". You will see that the location's name changes in the title and hierarchy as you type.

_You will find you can only use letters, numbers and underscores for name. I suggest using lower case letters and substituting spaces for underscores; use a capital at the start of a proper noun. 

_Names must be unique. Quest 6 updates even as you edit the name - you can see the name of the object change in the hierarchy and the title as you type. The downside is that you can get stuck when renaming if there is another object with the edited name (say there is already a "_new_room", and you create "_new_room0"; you will find you cannot just delete the "0" as that would leave you with two rooms with the same name). The solution is to edit the start of the name (perhaps temporarily). For this reason, new items and locations have names starting with an underscore._

We also need a description. Go to the _Text_, and type a description in the upper box.

# New Location

Perhaps we should add a kitchen. Go to _Object - Add location_ (or [ctrl]-L) to create a new location. Give it a name and a description.

[Need to sort out exits]

# New Items

We will create a rolling pin and put it on a table in the kitchen.

Select the kitchen, then go to _Object - Add item_ (or [ctrl]-I). When creating an object it gets placed in the currently selected location or item. Name this item "table" and give it a description. Items have a lot of options, and these depend on the templates we apply to them. This item is already set to be immobile (i.e., the player cannot pick it up), which we want, but we also want it to be a surface, so select that from the container drop-down. You will see a new tab appears where options for containers can be set, but there are none we are interested in here.

With the table selected, go to _Object - Add item_ (or [ctrl]-I). This will assign the new item to the table, which Quest will understand to mean thatthe item is on the table, as the table is a surface. Give it a name and a description.

# Saving, Exporting and Playing

It is a good idea to save your progress frequently.

The editor saves in a format that cannot be played (similar to the format Quest 5 used in fact). To be able to play the game, you need to export it to JavaScript. Behind the scenes, this is a complicated process that creates some folders, copies a bunch of standard files, then creates four files specific to your game, but you will probably never have to worry about any of that.

To run your game, go into the export folder. This will have the same name as your game file (but without the .asl6 extension). Inside it you should see a file called page.html. Double click that, and you game should appear.

You will want to play your game innumerable times while you create your game. Once you have opened it up in a browser, the easiest way is, after _Export to JavaScript_, reloading or refreshing the page.

It is often useful to press F12 in your browser to see the console, as error messages may appear there.
