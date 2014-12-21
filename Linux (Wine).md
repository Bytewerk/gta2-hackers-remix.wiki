Here are some notes on getting the mod working with Linux.

# GTA2 Wine installation
* install winetricks and run: `winetricks -q directplay vb6run`
* install [Vike's GTA2](http://gtamp.com/gta2/)
* make sure that you have 32bit alsa libs installed for sound

# Running the whole mod in Wine
## [0.3.0-splitscreen_mod](https://github.com/Bytewerk/gta2-hackers-remix/releases/tag/0.3.0-splitscreen_mod)

### What works
* G2HR Alpha GUI
* Merging windows
* [proxy_dll](https://github.com/Bytewerk/gta2-hackers-remix/tree/master/gamepad_glue/proxy_dll) with TCP server

### What doesn't
* Sound is gone as soon as the windows are merged! (0.2.0)
* At least with 0.3.0 sound works, when not merging windows. that is okay, because with wine we can run all wine processes in one window!
* [sdl_controller_code](https://github.com/Bytewerk/gta2-hackers-remix/tree/master/gamepad_glue/sdl_controller_code) (maybe it works better when compiled natively for Linux?) XBox360 Gamepad support isn't that great on Linux altogether.
* Shutting the mod down properly, but you can kill the script in the terminal. We probably can work around this with some shell magic

# Random notes
* Ping seems to be better on wine?
* Network stuff seems to launch faster
* Shutdown doesn't work well
* In one case a reboot was required, before hosting a network game worked again o_O

# Different approaches
We could reimplement parts of the mod to work directly with the X server (or wayland in the future?) and start completely seperated wine prefixes. Maybe that way the sound problem will be solved? However, getting the normal version to work with wine would be the better approach, as Wine is needed for GTA2.exe anyway.