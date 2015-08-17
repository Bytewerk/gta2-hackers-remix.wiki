# Full Development Setup
This tutorial is for people who know the C programming language already. If you just want to do some little scripting on G2HR in Windows, read the [[AutoIt Notes]] instead.


Starting with version 0.4, the meta-mod gets fully cross-compiled from Linux. It might also be possible from windows, but that will require some work. You should have some decent knowledge about GCC/MinGW and C, before you try this. Here are some notes to get you started:

## Required dependencies
  *  sdl2
  *  sdl2_image (only png support required)
  *  sdl2_mixer (only wav support required)

## Linux Notes
This one is much easier, try to build it on Linux whenever possible. You could even run Linux in a virtual machine like [Virtualbox](https://virtualbox.org) to compile the mod.
[Arch Linux](https://archlinux.org) is recommended, because optimized `PKGBUILDs` for the required packages already exist in the `build` folder (other `PKGBUILDs` can be obtained from the [AUR](https://aur.archlinux.org)).
Install all dependencies, then run `make` in the build tree and start hacking on the code and make pull requests!

##### native AutoIt3 syntax highlighting
The Autoit-SciTE doesn't really run well in wine, so you better use a native editor for hacking on the AutoIt3 scripts. Add your own syntax highlighting files here:
* [Geany](https://gist.github.com/robotanarchy/dcc399645e4f36be5de7)

## Windows Notes
This hasn't been tried yet, but it should be possible to build the mod from within Windows with [MSYS2](https://msys2.github.io/), because it uses Arch Linux' `pacman` package-manager, which means that you can use the `PKGBUILDs` from the source tree (in the `build`-folder). Try to build and install all dependencies (you might need to grab some from the [AUR](https://aur.archlinux.org)) and then run `make` inside the root folder of the source tree.

Oh and you'll probably want to use the AutoIt3 compiler natively instead of running it with wine. This will require some Makefile modification (the `src/meta`-component is written in AutoIt3).