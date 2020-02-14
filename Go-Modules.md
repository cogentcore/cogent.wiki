Gide includes support for Go Modules:
* https://blog.golang.org/using-go-modules
* https://github.com/golang/go/wiki/Modules

**IMPORTANT:** the `Gide Preferences` has a `GoMod` flag which sets the `GO111MODULE` environmental variable, overriding any setting you might have!

Here are a few key tips for the impatient:

* `go get -u <package>` will update the package to latest *tagged release* (and `go get -u ./...` will update all).

* `go get -u <package>@master` will update to current `git` master (i.e., last committed, pushed version).

* *it is not easy to have modules use the current working copy code in other packages!* -- you can do it by adding `replace my/pkg => ../../my/other/pkg` in your go.mod, but then you have to remember to take that back out before checking in.

* Thus, it is much easier to do development across multiple interdependent packages using the GOPATH (non-modules) approach.  In Gide, you can do this by turning GoMod off, get your work done, then use Makefile commands to update everything in go.mod (see the top-level `Makefile`s in all the `goki` repositories for examples).

* Under modules, the source files for other packages are in: `~/go/pkg/mod/*` -- gide will automatically load those files if you lookup symbols in other packages, etc.


