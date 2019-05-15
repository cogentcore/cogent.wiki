Here are some tips for editing.

* First, see [[Keyboard Shortcuts|Keyboard Shortcuts]]

* The syntax highlighting after initial file loading is updated locally on a line-by-line basis.  If you edit e.g., comments spanning multiple lines using /* */ syntax, you may need to trigger a full re-highlight.  Use the `Recenter` command, which is `Ctrl+L` by default for all platforms, to do so.

* Use `Ctrl+G` to clear highlighting in a buffer (e.g., after a Find) -- it is the `CancelSelect` function and defined as this key by default on all platforms.  Some platforms also define `Shift+Control+A` to do this.

* The `Complete` key function (`Ctrl+.` in most cases) can be used on-demand to drive completion if you don't want to have automatic continuous completion.  It also will pull up a spelling correction menu on misspelled words.
    + Currently, completion knows about the types of explicitly declared variables, including the receiver in a method, the args to the method, and any `var` declarations.  It does not yet know how to infer the type of variables initialized with the `:=` construct.  It should show reasonable completions for those variables that it knows about.  It will also do sensible lookup of anything in a `package` *that has been imported already* in the code.  This includes being able to lookup elements of types in another package, e.g., typing `os.FileInfo.*` and hitting the Complete key at the `*` there will pull up all the methods on that type.

* To trigger a `Save All` of all edited files, just do `File/Save Project` which has the standard `Command+S` (Ctrl or the mac command key) shortcut.

