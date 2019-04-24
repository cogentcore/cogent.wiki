# First, install GoGi

Gide depends on [GoGi](https://github.com/goki/gi), so first follow the [installation instructions](https://github.com/goki/gi/wiki/Install) for it, including building the standard `widgets` example to make sure everything is working.

# Then install Gide

* One step direct install to a bin directory of your choice:
```bash
GOBIN=/path/to/writable/bin go get -u github.com/goki/gide/...   # ignore warnings and just see if it builds
```

* If that doesn't work, here's some individual steps.  First get the source:
```bash
> go get github.com/goki/gide    # ignore any warnings about no go files, etc.
```

* Go to the `cmd/gide` directory and make sure all dependencies are installed (and updated)
```bash
> cd ~/go/src/github.com/goki/gide/cmd/gide    # use `$GOPATH` instead of `~/go` if you have that set
> go get [-u] ./...    # the -u may be needed but will take a lot longer -- try without first..
```

* *Important*: __IGNORE__ any error messages you see from `go get` (including "no go files..") -- the only thing that matters is what happens with go build!  get somehow gets confused with a few things..

* Build the app:
```bash
> go build
```

* If that works, you can run it right there with `./gide` -- if not try the -u in go get..

* Install using `go install` -- this installs in `$GOPATH/bin` (`~/go/bin` by default)

* There is also a `Makefile` with `build` `install` targets

# Mac

* You can install as a regular .app bundle in `/Applications` using the make target:
```bash
> make app-install
```
This just has a script that calls `$GOPATH/bin/gide`  (will default GOPATH to $HOME/go if not otherwise set)

* This actually does seem to be required for running the `go` command within gide: it automatically sets your path for apps when launched (and yes you do have to reboot to get it to take effect):
```bash
sudo launchctl config user path $PATH
```

