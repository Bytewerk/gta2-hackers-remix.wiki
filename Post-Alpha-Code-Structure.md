The alpha versions work stable in their limited proof-of-concept like feature set. However, what we really want to have is a fullscreen menu that can be used with game controllers, just like when the game has been started. This requires major code restructuring!

## old structure (up to 0.3.x)
* gamepad_glue
  * proxy_dll *(C++)*
  * sdl_controller_code *(C99)*
* splitscreen_mod *(AutoIt3)*

## new components
#### native (SDL2, C99)
To get proper controller support on Windows *and* Linux, the SDL controller code must run natively. In the new design, this will become the `native` component, that also talks to all other components below (via their very own APIs, over TCP sockets).
#### menu (SDL2, C99, win32)
Fullscreen menu with controller support. It will only be provided as `win32` executable, so it can run in the same Wine virtual desktop on Linux.

SDL2 will create the menu window. It is possible to merge the GTA2 windows into that SDL2 window when the game starts, without even showing another window! It will just look like one application :)

A new *menu API* that will have a similar design to the *injected API* will be necessary.
#### injected (C99, win32)
The `proxy_dll` code, that gets injected into all GTA2.exe instances.

*Injected API* is already available in the alpha.
#### meta (AutoIt3, win32)
AutoIt3 code from the `splitscreen_mod` will evolve in some kind of server that executes Windows API commands when it is asked to by the `native` part.

New *meta API* is necessary. It isn't really time critical and should also be easy to parse with AutoIt3, so we'll probably make it text-based.

Note: Maybe it is worth creating a Visual C++ application instead of AutoIt3 code. It would make threads possible, for example and we could re-use more of the C network code. Furthermore this *could* be merged with the menu code into one binary. But this only becomes relevant, when everything else is working already.