# Goals / Features

* Pure opensource Go (golang) implementation, built on top of brand new, clean, lightweight, fast cross-platform GUI framework: GoGi (https://github.com/goki/gi).

* Designed from the ground up to handle a very wide range of use-cases, from core coding to scientific computing to writing documents, etc.

* A powerful text editor with advanced completion / code awareness is the core.

* Another critical design element is the world's best tab-view framework for holding and efficiently finding and using all the those extra displays and tools.

* Uses [GoPi](https://github.com/goki/pi) interactive parsing system to perform syntax highlighting and more advanced completion and other structural functionality (variable renaming, etc).  Also can use [chroma](https://github.com/alecthomas/chroma) as a backup for as-yet unsupported languages.

* Maybe not (see discussion below): in `JupyterLab` and other such scientific computing frameworks (`nteract`, R studio, etc), you can easily pop up advanced 2D and 3D graphic, and powerful interactive GUI interfaces to all manner of data types and structures.  The standard IDE tools (debugging, etc) are just one instance of the wide range of add-on functionality that easily be accessed within the gide system.
    + Although implemented in Go, and that will obviously have most-favored status for language support, the goal is to make it as general as possible, with REPL support for various interpreted languages, and Go via https://github.com/cosmos72/gomacro (similar to https://github.com/gopherdata/gophernotes for `Jupyter` and `nteract`).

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

# Computational usage and Server-Client Issues

Now that it is time to actually start implementing something other than gide itself, the nature of the workflow for integrating gide with other tasks (e.g., computational modeling / gonum etc, ala Jupyter) is not so clear.  The key problem arises from the fact that Go code is *compiled*, not *interpreted*.  Interpreted code can all be run within a stable compiled outer framework, that persists and hosts the interpreter etc.  That is how Jupyter, emergent, etc work.  In all such cases, the IDE environment can easily insert hidden code into the interpreter that establishes the connection to the IDE from your interpreted code, so that e.g., matplotlib sends its plots to the right place.  But once you start compiling the code, this logic all breaks down.  In this case, the outer IDE framework (gide) should continue running, while you repeatedly build and run your model code.  They are two entirely separate programs, and it is not clear whether or how you would want to establish a connection between them!  Thus, the use of gide as a host infrastructure for computational models, which is entirely natural for interpreted systems and the REPL (read-eval-print loop) structure, does not obviously generalize to the compiled Go case.

A major overarching question is whether there is really a strong benefit to having the IDE and the model code all running in the same window in the first place?  We are already anticipating having to switch the splitters when switching between running a model and editing -- perhaps it would actually be simpler and more efficient to just flip between two separate windows?

In the specific case of a Jupyter notebook, the tight integration of code and output all in one big stream is very compelling, but for a more standalone neural network or other simulation model, a separate window and GUI and runtime likely makes more sense anyway.

There is also the question of whether we want to support python and other interpreted languages within gide, and then just have a different workflow for Go models?

There are several (non-mutually exclusive) potential directions forward:

* Gide and the model remain entirely separate.  You use gide to compile your model program, and then run it as a separate thing (with debugger support under future gide versions).  Each model is entirely responsible for whatever GUI interface it supports, and we could definitely provide various canned GUI frameworks, but they wouldn't generally require the coding functionality of gide, as a separate persistent gide session would be used for most editing tasks.
    + Pros: This would simplify both gide (which no longer needs a visualization tab) and the model code; the model code would remain fully independent of gide, and people could use whatever editor / IDE they want to work on the model.
    + Cons: major code duplication and overhead -- each model program would have implement its entire GUI.  The key advantage of the IDE shell structure is that you then get a "free" automatic GUI on top of your model code.  We would inevitably use a package based on the View system in GoGi here, but this introduces direct dependencies and potential for subsequent incompatibilities etc (bit rot) as we update that package.  OTOH, given the reflection-based nature of the view system, we could really work to make these dependencies as absolutely minimal as possible..

* Gide hosts the [gomacro](https://github.com/cosmos72/gomacro) Go interpreter, which serves as a glue-like interpreted element to actually run your model code.  In this case, you build your model as a separate package, and then gomacro imports that (key limitation: only works for linux and mac) and calls the relevant functions / methods to actually run the model.  However, it is not clear exactly how the GoGi gui views can access stuff from other packages if everything is loaded dynamically -- need to investigate this further.  Overall, let's cross this bridge when we need to get to it..
    + Pros: interactive use may be desirable, but unclear exactly once you have a gui with things like "Run" and "Step" buttons..
    + Cons: significantly more complexity in gide, and dependencies -- is this a new sub-version of gide or do we bake gomacro dependency directly into base gide?  
        
* Gide graphs / shows files created by the model.  For some basic use-cases, and general file browsing, it might be useful if gide can show svg and bitmap images natively.  But if this is a relatively rare use-case, and external viewers are likely to be more useful, then perhaps this is not really worth it?

* Gide provides a simple api for exposing `Viewport2D`'s to the client, and the client then renders everything to the viewport.
    + Cons: requires event interface for interactive work.  server (gide) has to cleanup windows after client dies.  again, main question is whether there is any real benefit to having the model integrated directly into gide, as opposed to running separately.


# General Design Principles for Gide

Here is an attempt to go back to really basic principles, grounded in human cognitive function, to inform overall design choices: [[Design Principles]].  Applying these principles to gide:

* We should provide general-purpose solutions only when they are compact, focused, and support compositional mixin power with other such elements.  Otherwise, we should rely to the greatest extent possible on standard primitive language features, standard libraries, and other widely-supported libraries (e.g., gonum, numpy, pytorch, etc).

* "Give people the power they need, while also leaving them as much control as possible, without an excessive multiplication of options and switches, etc"  i.e., seek to find the simple, elegant compositional dimensions along which problems can be naturally carved..

* We should strenuously avoid any attempt to turn gide into a giant complex hairball of code that nobody understands and yet their specific domain programs depend upon (i.e., emergent).  Indeed, ideally, all end-user code should be fully independent of gide per-se, and yet somehow facilitated by it.  Logically, compositionally, this really means that gide should remain narrowly focused on editing, building, and debugging programs (and managing files), instead of becoming a more central dependency for a large set of programs.

* For maximum control etc, each program should be able to explicitly specify its own GUI elements in some way.  But we should also provide useful templates for typical use-cases, which can be copy / pasted etc to bootstrap new apps.

* For interpreted languages (gomacro, python), perhaps gide can remain as a REPL console host, but having looked into the Jupyter framework, it has a LOT of infrastructure to support the intermixing of code and output, and though surely useful, it does not seem like it is probably worth trying to just recreate all that in gide.

* Instead, our effort should be directed toward providing those compositional focused elements, which include:

    + model running gui, including cluster run..

    + parameter management GUI, ala ParamSet in emergent -- revisit key desiderata.  use CSS-like Props as core data element: params are "styles".
    
    + datatable "logs" and graphing -- maybe based on apache arrow datatable-like structure?

    + 3D interactive network viewer
    
    + 3D virtual reality environment: key for many apps that need programatic control over env, and relatively straightforward once 3D framework is incorporated into GoGi.
    
    + Docs / Help browser -- some kind of minimal html viewer.. 

