Gide is based on the notion of a "project",  which is just a directory containing files.

* Use `File/Open Path...` to open an existing directory (e.g., a github project repository, etc).
* Or `File/New Project...` to create a new directory for a new project.

It is not intended to just do e.g., Open Path in your home directory and randomly access files from there..

You can use Gide just as an editor / file viewer -- it will automatically save the size of the window (automatic in GoGi) but if you want to save any of the other parameters for your project, you need to save a `.gide` project file in the top-level of your project directory, which saves everything you see in `File/Project Prefs..`.

Unlike some IDE's, Gide is specifically "polymorphic" wrt languages within a project -- each file is associated with its appropriate language based on file extension, and that enables relevant commands that are specific to files in that language.  See the [[Gide Preferences|Gide Preferences]] for configuring the language properties.

A major design goal for Gide is to replicate the `emacs`-like ability to use relatively-easy-to-remember keyboard sequences to do just about everything, without ever touching the mouse.  See [[Keyboard Shortcuts|Keyboard Shortcuts]] for more info and tips.  Once you become facile with this way of working, you'll save your tendons a lot of wear-and-tear, and also work a lot faster in general.  The shortcuts are all editable in the [[Gide Preferences|Gide Preferences]] (in the "gide" app menu).

There are 5 (and only 5!) panels in a Gide project.  You can use the `Splits` menu to configure these in different customizable ways depending on what you're working on.

* __File Browser__ (on the left) -- click on files here to edit / run / view etc.  Use the [[Context Menu|Context Menu]] (hint: *always check the context menu!* -- i.e., right-mouse-click or whatever it is on your Mac) to run commands, or delete, rename, etc files (multiple files can be operated on at once).  You can also use drag-and-drop to move files into other subdirectories etc.

* __Text Editor(s)__ (up to 2) -- this is obviously where you do your editing.  Many functions work on the *active* text view, which is brighter than the other one (e.g., the `Open`, `Save`, `Edit` etc buttons.

* __Main Tabs__ -- this is where the output of the commands goes -- e.g., the output of your `make` or `build` commands, etc.  Also, `Find` and other such functions open interactive gui's there.  In the future, the debugger will open a tab there.  You can hit the `x` on a tab to kill a running process if you need to. 

* __Vis Tabs__ -- these are used for visualization output, for example viewing images, or output from programs you're running interactively within gide that do things like plot data or provide more complex interactive guis.  All of these are TBD, including planned 3D visualization support within GoGi.

As discussed in the [[Design|Design]] page, the idea here is to have a really simple overall plan, with easy customization of what panels are visible for different use-cases, so you know exactly where to look for anything.  We rely on tabs to hold all the many different kinds of output etc, and support multi-row tabs and a menu so you can really load them up (TBD).

The overall `Build` and `Run` commands are defined in the `File/Project Prefs...` (along with many other important project settings) -- strongly suggest setting all those.  Also the `Gide Preferences` has many important general settings that will also be used as defaults for new projects.

# Subtopics

* [[Editing|Editing]] -- tips for editing files
