You can customize your keyboard shortcuts in the `gide/Gide Preferences` setting (see [[Gide Preferences|Gide Preferences]]).

# Emacs mode

Not *everything* in emacs is intended to be supported, but the most important keyboard functions are there, including a few that work slightly differently.  In general for the `Ctrl-X` and `Ctrl-C` execute / command prefixes, the subsequent key sequence can be *either* with a Ctrl or not, just because sometimes it is easier to keep the ctrl key down...

* `Ctrl-X o` -- go to *next* panel to the right, looping around at the end back to the first panel.  Within the tabs panels, use `Ctrl+N` to quickly go down into the content of the tab.

* `Ctrl-X p` -- to to *previous* panel on the left.

* `Ctrl-X b` (choose buffer), `Ctrl-X f` (open file), `Ctrl-X s` (save file), `Ctrl-X w` (save as file) all work as expected.

* `Ctrl-C c` executes command on active file

* `Ctrl-X x / g` register copy / paste supported.  registers are saved with the .gide project and thus persistent across sessions.

* `Ctrl-J` is also jump to line (Ctrl-X version also avail for muscle memory).

* `Ctrl-U` is page up, in complement to `Ctrl-V` -- this is super convenient, and the "universal" arg thing in emacs isn't supported anyway.  Likewise, Esc-x command stuff is not supported.  This is NOT full emacs :)
