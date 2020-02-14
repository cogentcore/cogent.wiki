The debugger (currently only supported for Go) runs through a Debug Tab, which provides full access to the running process information.

* `Debug` operates on the current `RunExec` (the same thing that is `Run` with that button).  It starts by building the executable in debug mode, so you typically have to wait a few secs (in Go) until the status says "Ready".

* `Debug Test` operates on the file in the active editor view, to determine the directory to debug tests in.

* `Debug Attach` in the Command menu allows you to attach to a running process.

In general, everything works through double-clicking.  If you want to move to a different frame in the Stack, double click on it.  If you want detail on a specific variable, double-click on it, etc..

# Breakpoints

**Breakpoints can only be set once the debugger has started**

**Breakpoints only 'take' when the debugger is Stopped**

If you set or modify a breakpoint when the process is running, it will show up in the Breaks list, but that will not reflect the actual set breakpoints until after you hit Stop or it stops on another breakpoint.  At which point, you'll likely have to *activate* any new breakpoints by toggling the On flag.  When you do `Cont` or `Step`, the breaks will update with more info indicating that they've been set in the debugger.

You set / delete breakpoints in the text editor, by double-clicking on a given line (or via the context menu).

All breakpoints will be auto-deleted when you close the debugger tab to quit a debugging session.

If you toggle a breakpoint On / Off in the Breaks view, that just tells the debugger whether to actually use a given breakpoint, but doesn't officially "delete" it -- it will still show up in the textview.  If you want to fully delete it, you can toggle it off in the textview.

# Find Frames
 
Particularly in Go, there can be a large number of Tasks (Go routines), most of which are at `runtime.gopark` as they wait for one thing or another, making it impossible to see from the `Task` list where something of interest might be (note: it does already try to avoid showing the runtime frames in the Task list, but that does not guarantee showing the frames of particular interest).

Find Frames, which you access via the context menu on a file you're viewing, will show you exactly those Frames across all the Tasks / Threads that have some stack frame which is in that file.  The frames are sorted in order of how close they are to the line you clicked on when you did Find Frames.  This makes it very easy to find the frames of interest.

# Params

See the `Project Prefs` for `Debug` params that control how much detail is returned about variables, and optional args you can pass to the debugger as needed.
