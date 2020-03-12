So you want to create a text adventure in Quest 6...

The editor is currently under construction, so be prepared for it to change. It is in a state when you can play around and get an idea of what it will be like - and perhaps give me some feedback too. The underlying format of the file should be stable, so you should be able to upgrade to new versions without a problem, however _I cannot guarantee that as yet._

Note that I am using "location" to refer to a place a player can go to, "item" to mean an object that can be manipulated in some way, and "object" to refer to both. In Quest 6 everything in the game world is an object; either a "room" or an "item". 


* New Game

The app opens up to look broadly like Quest 5, with a menu bar across the top, a hierarchy of objects down the left and the main area for the current object in the centre, with different features accessed via tabs.

_If you see three panes, the one on the right is for development, and can be turned off by going to_ View - Toggle Developer Tools.

If you already have a game open, go _File - New_ to start a new game.

Your new game already has a room, the lounge, and an object, the player, as well as a Settings object. Click on the lounge in the hierarchy on the left; it will be highlighted in yellow, and its details will appear in the main pane.

Chances are that your game does not start in the lounge, so firstly, we will rename this object. We will call it "parlour". You will see that the location's name changes in the title and hierarchy as you type.

_You will find you can only use letters, numbers and underscores for name. I suggest using lower case letters and substituting spaces for underscores; use a capitial at the start of a proper noun._

We also need a description. Go to the _Text_, and type a description in the upper box.

* New Location

Perhaps we should add a kitchen. Go to _Object - Add location_ (or [ctrl]-L) to create a new location. Give it a name and a description.

[Sorry, that is all so far!]
