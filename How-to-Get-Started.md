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

## Cloning the sampgo/base repo
```bash
git clone https://github.com/sampgo/base.git
```

To build your gomode, you can run `make`. It will then produce a shared object (.so) or a dynamic link library (.dll) file, which you can then put in your SAMP server plugins folder. Modify your pawn.json (or server.cfg if you do not use sampctl) and run your server.

Note: You will probably need at minimum, a blank AMX gamemode so that your server can run. Here is some sample code you can use:
```c
#include <a_samp>
main() {}
```