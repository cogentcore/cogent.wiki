Gide is based on the notion of a "project",  which is just a directory containing files.

* Use `File/Open Path...` to open an existing directory (e.g., a github project repository, etc).
* Or `File/New Project...` to create a new directory for a new project.

It is not intended to just do e.g., Open Path in your home directory and randomly access files from there..

You can use Gide just as an editor / file viewer -- it will automatically save the size of the window (automatic in GoGi) but if you want to save any of the other parameters for your project, you need to save a `.gide` project file in the top-level of your project directory, which saves everything you see in `File/Project Prefs..`.

Unlike some IDE's, Gide is specifically "polymorphic" wrt languages within a project -- each file is associated with its appropriate language based on file extension, and that enables relevant commands that are specific to files in that language.  See the [[Gide Preferences|Gide Preferences]] for configuring the language properties.

A major design goal for Gide is to replicate the `emacs`-like ability to use relatively-easy-to-remember keyboard sequences to do just about everything, without ever touching the mouse.  See [[Keyboard Shortcuts|Keyboard Shortcuts]] for more info and tips.  Once you become facile with this way of working, you'll save your tendons a lot of wear-and-tear, and also work a lot faster in general.  The shortcuts are all editable in the [[Gide Preferences|Gide Preferences]] (in the "gide" app menu).

There are 4 (and only 4!) panels in a Gide project.  You can use the `Splits` menu to configure these in different customizable ways depending on what you're working on.

* __File Browser__ (on the left) -- click on files here to edit / run / view etc.  Use the [[Context Menu]] (hint: *always check the context menu!* -- i.e., right-mouse-click or whatever it is on your Mac) to run commands, or delete, rename, etc files (multiple files can be operated on at once).  You can also use drag-and-drop to move files into other subdirectories etc.

    + It knows about your VCS (version control system, e.g., git or svn) and color-codes files according to whether they are under VCS control or not, and have been edited since last commit.  File actions automatically work through the VCS (e.g., rename, move, delete etc).

    + The folders that are currently open in the File Browser determine which files are searched in Find / Replace!  So you can regulate that scope dynamically I that way (you can also tell Find to only look in the current Directory or other options too).

    + You can open files outside of the scope of the current file tree (e.g., using the Open action, or through Lookup or Debugging) -- they will show up at the top of the list under `[external files]`.  These are automatically excluded from any file operations.

* __Text Editor(s)__ (up to 2) -- this is obviously where you do your editing.  Many functions work on the *active* text view, which is brighter than the other one (e.g., the `Open`, `Save`, `Edit` etc buttons.

    + A key design feature (borrowed from emacs) is that either editor window can view any given underlying file (buffer), and that a typical workflow involves jumping frequently between these two editors and loading different files between each (including looking at two different regions of the same file).  This is different from the typical tabs-based design where each editor window has a fixed set of file tabs associated with it.  Once you learn the relevant shortcuts for switching between panels and selecting files to view in a given panel, it becomes a very fluid and powerful way of working.

    + The right-most editor window is "special" in that actions in the Tab views always operate on it.

* __Tabs__ -- contains all special-purpose "views" (Find, Debug, Symbols..), and where the output of commands goes -- e.g., the output of your `make` or `build` commands, etc.  You can hit the `x` on a tab to kill a running process if you need to, and that's also how you close the debugger.

As discussed in the [[Design]] page, the idea here is to have a really simple overall plan, with easy customization of what panels are visible for different use-cases, so you know exactly where to look for anything.  We rely on tabs to hold all the many different kinds of output etc, and support multi-row tabs and a menu so you can really load them up (TBD).

The overall `Build` and `Run` commands are defined in the `File/Project Prefs...` (along with many other important project settings) -- strongly suggest setting all those.  You can also select the executable to run (and debug) from the file tree context menu or in the Command menu.  Also both the `GoGi` and `Gide Preferences` has many important general settings that will also be used as defaults for new projects.

