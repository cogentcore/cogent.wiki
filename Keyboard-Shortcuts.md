You can customize your keyboard shortcuts in the `gide/Gide Preferences` setting (see [[Gide Preferences|Gide Preferences]]).

Important: there is a [[Context Menu|Context Menu]] option for the key shortcut fields, to `Clear` the field if you e.g., don't want a two-key sequence and just want a single key.

# Emacs mode

The KeyMaps "MacEmacs" & "LinuxEmacs" include the following emacs mappings.

Not *everything* in emacs is intended to be supported, but the most important keyboard functions are there, including a few that work slightly differently.  In general for the `Ctrl-X` and `Ctrl-C` execute / command prefixes, the subsequent key sequence can be *either* with a Ctrl or not, just because sometimes it is easier to keep the ctrl key down (except where there is a precedent for each use).

* `Esc`-based commands are *not* supported. Esc is used widely for abort throughout the Gi gui, and it is really awkward to hit.. it is time to fix that and just use Alt or another option!

* `Ctrl-X o` -- go to *next* ("other") panel to the right, looping around at the end back to the first panel.  Within the tabs panels, use `Ctrl+N` to quickly go down into the content of the tab.

* `Ctrl-X p` = go to *previous* panel on the left.

* `Ctrl-X Ctrl-o` = clone buffer in other textview -- very handy for looking up some other stuff in another place in same file.

* `Ctrl-X b` = choose buffer, `Ctrl-X f` = open file, `Ctrl-X s` = save file, `Ctrl-X w`  = save as file,  all work as expected.

* `Ctrl-C c` = execute command on active file

* `Ctrl-X x / g` = register copy / paste supported.  registers are saved with the .gide project and thus persistent across sessions.

* `Shift+Ctrl-Y` = Paste History, which works like `Esc Ctrl+Y` (yank previous), avoiding Esc, and adding a nice chooser.

* `Ctrl-J` = `goto-line` (i.e., jump to line).  never had a good emacs default and people mapped it differently.. `Ctrl-X Ctrl-J` is also avail just in case that was what you used.. 

* `Ctrl-U` = `PageUp`, in complement to `Ctrl-V` -- this is super convenient, and the "universal" arg thing in emacs isn't supported anyway.  Likewise, Esc-x command stuff is not supported.  This is NOT full emacs :)

* `Ctrl+/` = `Undo` -- this is one of several "standard" keys for undo.  Set the `Emacs Undo` option to enable the "undo the undo" native behavior of emacs, where typing any non-undo key causes all the undo actions to be added to the undo stack, so you can then do redo by just doing more undos at that point.

* `Ctrl-X Ctrl-X`, `Ctrl-X Alt-W`, `Ctrl-X Ctrl-Y` = rectangle versions of cut, copy, and paste, respectively -- can be very handy for repeated edits across multiple lines.

* `Ctrl+[`, `Ctrl+]` = `mark-ring` -- the emacs native commands for going to previous marks (set-mark-command) doesn't have a good default key, so we're using the web standard `Ctrl+[` and `Ctrl+]` (also ⌘ versions on the mac) for prev / next history.  cursor positions are saved "heuristically" at important junctures, not just mark sets (i.e., select toggle, `Ctrl+space`).  these can be extremely handy!  they are also stored with the buffer.

* `Ctrl-S` = interactive search, which works just like in emacs.  this is great for within-file searching (including in the Console and other command outputs).  Use "standard" Command+F for cross-file find / replace.

* `Ctrl-R` = query-replace (instead of `M-%`) -- it is mapped to `Ctrl-R` by default as more mnemonic and easier to type -- it is avail directly in TextView, so has a single-length sequence.  doesn't need full Gide.

* `Ctrl-L` = recenter --  works with 3 different modes as you repeat, as in emacs.

* `Ctrl-T` = transpose letters (also Alt version for words).

# Non-Emacs Versions

The other shortcut maps attempt to use OS-specific conventions as much as possible.  How anyone gets anything done without the emacs navigation keys (Ctrl+F/B/N/P) remains a mystery (do you really lift your hand up and go all the way over to the arrow keys every single time you want to move the cursor??), but it is there..

The one place that is somewhat unconventional is in how we handle the multi-key sequences to activate many of the commands.  In emacs, `Ctrl+X` or `Ctrl+C` are general prefixes that then allow you to use more mnemonic 2nd keys in the sequence to execute various functions (see above for details).  This overall seems preferable to using more complex and obscure single-sequence shortcuts, which often involve so many simultaneous modifiers and such obscure letter mappings that they are likely rarely used in practice.

So, we chose `Ctrl-M` as the general `coMMand` key for these other platforms, as it is not generally used for anything else, and it is mnemonic.  Thus, by analogy with the emacs versions above, there are shortcuts such as the following.  The `Control+` version of the 2nd key is also defined as it is easier to keep the control key down sometimes:

* `Ctrl-M o` = move focus to "other" or next panel
* `Ctrl+M p` = move focus to previous panel
* `Ctrl+M c` = execute command
* `Ctrl+M x` = register copy
* `Ctrl+M g` = register get
* `Ctrl+M i` = indent
* `Ctrl+M k` = close (kill) buffer
* `Ctrl+M t` = comment / uncomment (k, c are taken) (also `Ctrl+/` is supported as used in some other IDE's)

Also, the following emacs-isms (which don't conflict with anything else) are supported and strongly recommended:

* `Ctrl+Spacebar` = start selecting text -- then you can just use any navigation keys to select whatever you want
* `Ctrl+G` = cancel selection and also clear any highlights
* `Ctrl+R` = query-replace
* `Alt+S` = interactive search

