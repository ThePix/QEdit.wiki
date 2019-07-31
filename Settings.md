The editor handles settings as just another object, but with jsIsSettings set to true.

When the game is exported to JavaScript, this will result in a second file, "settings.js", being generated.

Currently no settings are imported from a Quest 5 game. The only ones that might be useful are "title" and "author", and we might want to grab "author" from a .ini file or something, so this will probably not change.