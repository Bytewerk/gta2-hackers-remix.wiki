# 0x665770
The byte at this address loosely increases, when explosions and shots are displayed and decreases again afterwards. We want to use this as rumble effect for the gamecontrollers and the required code is functional already, except that we don't exactly know what the byte does and therefore we can't calculate good rumble parameters yet.

## Observations

* Default value is `12`, but sometimes it does NOT go back to this value!
* The game only adds and substracts values - when we write a 0 there for example, it becomes -1, -2, ... to 5, 6, ... etc.
* Firing a handgun: increases to 13, then back to 12
* Firing a rocket launcher at a target that is directly in front of the player: increases up to 30!
* value doesn't increase when running other players over with cars (but we should be able to detect this via "is user in car" + score delta)