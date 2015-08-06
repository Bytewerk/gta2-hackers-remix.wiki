Documentation, of how the [four components](https://github.com/Bytewerk/gta2-hackers-remix/wiki/Post-Alpha-Code-Structure) get started.

#### Original design
```
native -> (wine_wrapper.sh on Linux only) -> menu -> meta
```
Problems:
* On Linux, we'll need a seperate script for preparing the `WINEPREFIX` - right now native waits 20s for the menu component to connect to the TCP socket and shuts down if that doesn't happen (and 20s is not enough to prepare a wine prefix)
* On Windows, the following code was used to start programs:
```C
system("start bin/g2hr_menu.exe");
```
Turns out that, when using this code, a commandline windows appears for a second. This doesn't really look streamlined. Even with `CreateProcess` (Windows API) it wouldn't work right, and before we spend too much time on this, let's take another approach.


#### New execution paths
The idea is now to use different execution paths for Windows and Linux:


##### Linux
```
g2hr_prepare.sh -> native -> wine_wrapper.sh -> meta -> menu
```
* `g2hr_prepare.sh` prepares the wine prefix, that includes installing the necessary libraries (without winetricks?) and setting the wallpaper to black
* `wine_wrapper.sh` starts the virtual wine desktop


##### Windows
```
meta -> native
     -> menu
```
Meta starts native and menu both at the same time. After that, menu tries to connect to the native component each 50ms or so, and the meta component tries to connect to the menu at the same interval. After a short time, both connections should be established and the mod is ready to go.

Nice sideffect: startup may be a bit faster due to parallelization :)

As meta is written in AutoIt, with RunWait no commandline prompt will appear (or at least we can hide it easily!)