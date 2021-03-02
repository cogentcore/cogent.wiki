# First, install GoGi

Gide depends on [GoGi](https://github.com/goki/gi), so first follow the [installation instructions](https://github.com/goki/gi/wiki/Install) for it, including building the standard `widgets` example to make sure everything is working.

This will ensure that your OS-specific dependencies are all working -- again see the notes in the GoGi instructions for those -- *this is critical* and we don't want to have to maintain multiple copies of that info!

# Then install Gide

## Modules version

We're assuming you've read the discussion of go modules in the GoGi install page.  Only a modules version of the install is provided here -- we have found that often the delve debugger changes its API in the current source code without releasing a new version, so definitely use the modules version if you're getting any kind of build errors.

Simple version, with auto-download and build, source ends up in `~/go/pkg/mod/github.com/goki/gide@version`:

```bash
$ go get -v github.com/goki/gide/cmd/gide
```

If you want to explicitly download the source code somewhere, this is the more manual version:

```bash
$ cd <anywhere you want to install>
$ git clone https://github.com/goki/gide
$ cd gide/cmd/gide
$ go build
$ ./gide &
$ go install  # installs into ~/go/bin -- you can also copy gide into /usr/local/bin
```

# Mac

* You can install as a regular .app bundle in `/Applications` using the make target in main dir or `install/mac` subdir:
```bash
$ make app-install
```
This copies executable from ~/go/bin -- need to have done: `go install` first.  Alternatively, you can make a sym link:
```bash
$ make dev-install
```
so it always uses the latest `go install` version.

The releases also has a .dmg of the .app bundle you can download and copy into /Applications as usual.

