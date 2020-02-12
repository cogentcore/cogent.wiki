Here are some tips for editing.

* First, see [[Keyboard Shortcuts|Keyboard Shortcuts]]

* Use `Ctrl+G` to clear highlighting in a buffer (e.g., after a Find) -- it is the `CancelSelect` function and defined as this key by default on all platforms.  Some platforms also define `Shift+Control+A` to do this.

* The `Complete` key function (`Ctrl+.` in most cases) can be used on-demand to drive completion -- automatic continuous completion is only triggered when typing in new text.  It also will pull up a spelling correction menu on misspelled words.

* The `Lookup` key (`Ctrl+,` -- right next to Complete) will pull up the source code where any given entity is defined (e.g., the type of a variable, or method being called).  From there, you can also bring the file into the file tree view (as an external file if not under your current tree).

* To trigger a `Save All` of all edited files, just do `File/Save Project` which has the standard `Command+S` (Ctrl or the mac command key) shortcut.

* Use the `Recenter` command, which is `Ctrl+L` by default for all platforms, to trigger a re-highlight if anything gets out-of whack.

* The interactive "query-replace" function has a `Lexical Items` option, which is key for replacing short variable names like `i` which appear in many words etc -- it will only find cases of `i` that are separate lexical items (variables, etc).

* The full "kill ring" of prior cut / paste items is available with `Shift-Ctrl-Y` in a chooser -- very convenient to grab something you were pasting previously.  As in emacs, it moves any used item up to top so subsequent paste will be of that as well.

