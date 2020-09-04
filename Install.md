# First, install GoGi

Gide depends on [GoGi](https://github.com/goki/gi), so first follow the [installation instructions](https://github.com/goki/gi/wiki/Install) for it, including building the standard `widgets` example to make sure everything is working.

This will ensure that your OS-specific dependencies are all working -- again see the notes in the GoGi instructions for those -- *this is critical* and we don't want to have to maintain multiple copies of that info!

# Then install Gide

## Modules version

We're assuming you've read the discussion of go modules in the GoGi install page.  Only a modules version of the install is provided here -- we have found that often the delve debugger changes its API in the current source code without releasing a new version, so definitely use the modules version if you're getting any kind of build errors:

```bash
$ cd <anywhere you want to install>
$ git clone https://github.com/goki/gide
$ cd gide/cmd/gide
$ go build
$ ./gide &
$ go install  # installs into ~/go/bin -- you can also copy gide into /usr/local/bin
```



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

