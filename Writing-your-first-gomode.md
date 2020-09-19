## Preamble
You will need Go 1.15 or above. Depending on your Operating System, there are different ways you can obtain Go.

Arch (or derivatives of it)
```bash
sudo pacman -S go
```

Windows (with Scoop)
```bash
scoop install go
```

You will also need git. But for the rest of this tutorial, I'm going to assume you've figured out how to install it and already installed it.

## Option 1: Cloning the sampgo/base repo
```bash
git clone https://github.com/sampgo/base.git
```

To build your gomode, you can run `make`. It will then produce a shared object (.so) or a dynamic link library (.dll) file, which you can then put in your SAMP server plugins folder. Modify your pawn.json (or server.cfg if you do not use sampctl) and run your server.

Note: You will probably need at minimum, a blank AMX gamemode so that your server can run. Here is some sample code you can use:
```c
#include <a_samp>
main() {}
```

## Option 2: Creating your own gomode
To create your own gomode, you will have to create a brand new go module. This can be achieved by running:
```
go mod init sourcecontrol.tld/reponame/packagename
```

Afterwards, you may create a main.go file. Following that, you will need to install sampgo.
```
go get -u github.com/sampgo/sampgo
```

This will likely produce an error related to unsupported architecture. This is fine, its all apart of CGo's build process. Word of warning, you will not receive this warning if you are building on a 32 bit system, but this is not a major issue, we will mitigate this in the next few steps.

Populate your main.go with some form of code. You will have to register all of your events in Go's init() function, which is equivalent to SAMP's main() function.

```go
func init() {
    sampgo.On("goModeInit", func() bool {
        sampgo.Print("goModeInit called")
        return true
    }
}
```

Now, because you are writing this code inside your module's `main` package, you need to declare the `main` function. This function is rendered useless when building as a shared library, but for the sake of making the linter happy, we can define it.

```go
func main() {}
```

If your linter hasn't already automatically imported sampgo, import sampgo.

```go
import "github.com/sampgo/sampgo"
```

Now you want to build your gomode. This can be achieved by setting the CGO_ENABLED, GOOS and GOARCH environment variables to 1, your OS and 386 respectively. Do not forget to set the build mode to c-shared! 

Example:
```bash
CGO_ENABLED=1 GOOS=linux GOARCH=386 go build -buildmode=c-shared -o main.so main.go
```

This will now build your gomode. If all goes to plan, you should see that a `main.so` or `main.dll` has been produced. Congratulations!