You can customize your keyboard shortcuts in the `gide/Gide Preferences` setting (see [[Gide Preferences|Gide Preferences]]).

# Emacs mode

Not *everything* in emacs is intended to be supported, but the most important keyboard functions are there, including a few that work slightly differently.  In general for the `Ctrl-X` and `Ctrl-C` execute / command prefixes, the subsequent key sequence can be *either* with a Ctrl or not, just because sometimes it is easier to keep the ctrl key down (except where there is a precedent for each use).

* `Esc`-based commands are *not* supported. Esc is used widely for abort throughout the Gi gui, and it is really awkward to hit.. it is time to fix that and just use Alt or another option!

* `Ctrl-X o` -- go to *next* panel to the right, looping around at the end back to the first panel.  Within the tabs panels, use `Ctrl+N` to quickly go down into the content of the tab.

* `Ctrl-X p` -- to to *previous* panel on the left.

* `Ctrl-X Ctrl-o` clones buffer in other textview -- very handy for looking up some other stuff in another place in same file.

* `Ctrl-X b` (choose buffer), `Ctrl-X f` (open file), `Ctrl-X s` (save file), `Ctrl-X w` (save as file) all work as expected.

* `Ctrl-C c` executes command on active file

* `Ctrl-X x / g` register copy / paste supported.  registers are saved with the .gide project and thus persistent across sessions.

* `Shift+Ctrl-Y` is Paste History, which works like `Esc Ctrl+Y` (with a chooser), avoiding Esc..

* `Ctrl-J` or `Ctrl-X Ctrl-J` is `goto-line` (i.e., jump to line).  never had a good emacs default and people mapped it differently..

* `Ctrl-U` is page up, in complement to `Ctrl-V` -- this is super convenient, and the "universal" arg thing in emacs isn't supported anyway.  Likewise, Esc-x command stuff is not supported.  This is NOT full emacs :)

* `Ctrl+/` = `Undo` -- this is one of several "standard" keys for undo.  Set the `Emacs Undo` option to enable the "undo the undo" native behavior of emacs, where typing any non-undo key causes all the undo actions to be added to the undo stack, so you can then do redo by just doing more undos at that point.

* `Ctrl-X Ctrl-X` -- rectangle cut is *TBD* but high priority.

* `mark-ring` -- the emacs native commands for going to previous marks (set-mark-command) doesn't have a good default key, so we're using the web standard `Command+[` and `Command+]` for prev / next history.  cursor positions are saved "heuristically" at important junctures, not just mark sets (i.e., select toggle, `Ctrl+space`).  these can be extremely handy!  they are also stored with the buffer.

* `Ctrl-S` -- interactive search works just like in emacs.  this is great for within-file searching.  Use "standard" Command+F for cross-file find / replace.

* `M-%` -- query-replace is mapped to `Ctrl-R` by default as more mnemonic and easier to type -- it is avail directly in TextView, so has a single-length sequence.  doesn't need full Gide.

* `Ctrl-L` -- works with 3 different modes as you repeat, as in emacs.
