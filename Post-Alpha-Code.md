The alpha versions work stable in their limited proof-of-concept like feature set. However, what we really want to have is a fullscreen menu that can be used with game controllers, just like when the game has been started. This requires major code restructuring!

## old structure (up to 0.3.x)
* gamepad_glue
  * proxy_dll *(C++)*
  * sdl_controller_code *(C)*
* splitscreen_mod *(AutoIt3)*

## new components
#### native (SDL2, C)
To get proper controller support on Windows *and* Linux, the SDL controller code must run natively. In the new design, this will become the `native` component, that also talks to all other components below (via TCP sockets).
#### menu (SDL2, C)
Fullscreen menu with controller support. It will only be provided as `win32` executable, so it can run in the same Wine virtual desktop on Linux.
#### injected (C++)
The `proxy_dll` code, that gets injected into all GTA2.exe instances.
#### meta (AutoIt3)
AutoIt3 code from the `splitscreen_mod` will evolve in some kind of server that executes Windows API commands when it is asked to by the `native` part.