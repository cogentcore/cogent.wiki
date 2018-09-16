HTML-style URL links are used within Gide in a variety of ways.

# `file:///` links

Standard local `file:///path/to/file` kinds of links automatically bring up the corresponding file in Gide.

Output of [[Commands|Commands]] is marked-up with these links so that you can click on those links to see where errors are, etc.

Following a standard used on github, line number and column number are appended to the url with the pound sign:

* `file:///path/to/file#L10C5` -- refers to line 10, column (char) 5
* `file:///path/to/file#L10-L20` -- refers to lines 10-20 in file
* `file:///path/to/file#L10C5-L20C7` -- refers to line 10, column 5 through line 20, column 7, and so on..
