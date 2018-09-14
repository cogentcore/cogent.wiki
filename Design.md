Design notes

# Goals / Features

* Pure opensource Go (golang) implementation, built on top of brand new, very clean, lightweight, fast cross-platform GUI framework: GoGi (https://github.com/goki/gi).

* Designed from the ground up to handle a very wide range of use-cases, from core coding to scientific computing to writing documents, etc.

* A powerful text editor with advanced completion / code awareness is the core, but as in `JupyterLab` and other such scientific computing frameworks (`nteract`, R studio, etc), you can easily pop up advanced 2D and 3D graphic, and powerful interactive GUI interfaces to all manner of data types and structures.  The standard IDE tools (debugging, etc) are just one instance of the wide range of add-on functionality that easily be accessed within the gide system.

* Another critical design element is the world's best tab-view framework for holding and efficiently finding and using all the those extra displays and tools.

* Although implemented in Go, and that will obviously have most-favored status for language support, the goal is to make it as general as possible, with REPL support for various interpreted languages, and Go via https://github.com/cosmos72/gomacro (similar to https://github.com/gopherdata/gophernotes for `Jupyter` and `nteract`).

* Initially will be relying on basic syntax highlighting via https://github.com/alecthomas/chroma, but to provide more advanced IDE-level functionality, a flexible dynamic parsing framework is envisioned, based on the GoKi tree (ki) structures.  This will provide multi-pass robust AST (abstract syntax tree) level parsing of supported languages, and the goal is to make the parser fully GUI editable to support "easy" extension to new languages.

# Overall GUI Structure

* Leverage current wide aspect ratio screens, using multiple vertical panes arranged horizontally across window.

* Try to minimize amount of fiddling and adjusting necessary to get stuff done.  Some IDE's have way too many little panels all over the place and it is often hard to figure out where things are, and you spend half your time clicking things into and out of view.

* Core elements: file tree on left, one or more text editors in middle, and tab viewer on right, which shows output of commands, graphs, dynamic interactive gui elements, etc.  The debugger is just a single tab here.  Build output is another. etc.

* For basic coding, the above core elements should be sufficient.  Debugging refers back to editor, and you can see both at the same time, etc.

* For more advanced data exploration / simulation modeling / etc, you may need MULTIPLE tab-view elements in focus.  

* Given the major advantages of having well-defined place where new tabs are created, from both a programming and a user perspective, a reasonable tradeoff for all the above considerations would be to have a *Primary* tab window, which shows build output, debugger, interactive REPL console, etc.  And then a Secondary tab window, to the far right, which is likely to be collapsed in many cases, which mainly holds graphical / visualization elements.  We can call this the VisTabs, and the primary ones the MainTabs, and whatever creates these tabs will specify which one to use.  Also, it will ALWAYS be possible to pull a tab out into its own separate window, to handle special cases.  But the idea here is to cover the vast majority of everyday use-cases.

* Then, we can have a "named splitter settings" function with a quick keyboard shortcut for switching it -- you can easily save a given splitter setting with a name, and then easily restore that setting from a popup, by name.  This will facilitate easy mode-switching.  With this, it would then be possible to always have a single fixed set of panels, and just quickly update what is where.

* To summarize: we always have 5 panels: `| File Tree | Editor 1 | Editor 2 | MainTabs | VisTabs |`  and an easy way to quickly switch between different splits.

# Preferences / Languages / Commands

* Unlike some IDE's, we want to say more on the text editor end of the spectrum, without a lot of complicated language-specific logic baked into the system.  Go makes this easy, as you just need to type "go build" etc.  For C etc, you need to just rely on Makefiles / CMake etc.  We're not going reinvent a build system here!

* Projects can have many different language elements within them, so it really doesn't make sense to think in terms of a single overall "Project type" (despite having just coded this up in the first pass!).

* Instead, we just have the notion of Language types, and Commands can be tagged as specific to some languages or others (or general, like git).  Preferences can be customized for each language, and commands available more generally.  These are not stored directly in a project, so each user can have their own overall prefs about what to do with each language type, etc.
