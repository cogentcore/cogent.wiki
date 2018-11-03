There are *three* forms of preferences relevant to Gide:
* `gide/Gide Preferences` -- specifies Gide-specific preferences (keymaps, [[Commands|Commands]], etc)
* `File/Project Preferences` -- actual preferences in effect for current project -- if a .gide file is saved for this project (do `File/Project Save As` to save this for the first time -- after that it will automatically be updated) then these prefs will automatically be saved and loaded every time you open the project.
* `gide/GoGi Preferences` -- general preferences for the GoGi gui system -- includes things like color scheme, font, and many of the keyboard shortcuts.  See the [GoGi Wiki](https://github.com/goki/gide/wiki) for more info.

You can set a variety of preferences in the `gide/Gide Preferences` menu.

The "core" prefs that show up on the main prefs window are all saved in a file in the OS-typical prefs directory, under a `gide` app dir, under the file `gide_prefs.json`.

You can also *optionally* save your own custom versions of the key maps, languages, and commands -- each of these goes in their own separate files, but the `Save...` options in the main prefs determines if they are saved, and loaded at startup.

**IMPORTANT:** we do not recommend setting custom key maps and languages at this time, as we will be adding / changing those frequently.  Please file a ticket for anything really important that is missing, and we'll add it that way.  If you have your own custom versions, you'll miss out on the new updates, etc.

For [[Commands|Commands]] (Cmds) it is *fine* to create your own custom ones, because it is organized so that there are always the standard ones built into the software, and then you're only defining extra custom ones on top of that.  This logic doesn't work with the others as well unfortunately.

Splits and registers are typically updated through their respective functions and menus in the main project, but you can edit them here too if you want.  They are always saved when updated.

# Project Preferences

The gide preferences are general across projects, and provide some defaults for new projects.  Each project has its own specific preferences, saved in its `.gide` project file, which you should configure separately using `File/Project Preferences...`.
