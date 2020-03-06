_Behind the scenes, the editor handles settings as just another object, but with jsIsSettings set to true._

The "Settings" object is special; it will not be an object in your game, it is used to hold the settings for your game (it is very much like the "game" object in Quest 5). It also has its own unique set of tabs.


# Meta-Data

The _Meta-Data_ tab is for the title, author, etc.


# Game

The _Game_ tab allows you to make changes that affect game play.


# Start-up

Introductory text (i.e., text presented to the player when the game starts to introduce it) can be added on the _Start-up_ tab.


# Main Pane

The _Main pane_ and _Side Pane_ tabs allow you to customise the main and side panes (of the player, not the editor!).

If you do not want the player to type commands to take actions, untick the "Text input" box. Otherwise you can choose the cursor and where the player's commands are echoed to screen.

The "Typewriter effect" gives a delay of so many miliseconds between each character appearing, to give, as you might guess, a typewriter effect (this applies to text printed with `msg` and `heading`, but not the other msg functions). If ticked you can adjust the timing to suit.

You can set the style for the text; the font family, size, colour and background colour.

At the bottom is an area for Google fonts. Any fonts used anywhere in your game have to be available on the player's computer. This means you must use safe fonts everyone has or download Google fonts. To ensure they are downloaded, they must be listed here.


# Side Pane

The side pane can be set to "Left", "Right" or "None". Setting the value to "None" stops them getting draw at all, so will be faster (though doubtful anyone will notice).

You can turn the compass and status panes on or off.

If you have a status pane, you can set the name. The status values will be set out in a table to keep values neatly aligned; you can set the column widths.

You can set a "Divider", the name of an image file in the "images" folder. This will be inserted between each component of the panes.

At the bottom you can set the text style just as you can with the main pane.


# Notes

When the game is exported to JavaScript, this will result in a second file, "settings.js", being generated.

Currently no settings are imported from a Quest 5 game. The only ones that might be useful are "title" and "author", and we might want to grab "author" from a .ini file or something, so this will probably not change.