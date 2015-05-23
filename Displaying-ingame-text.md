The description that follows is a very hackish method to display text inside a running GTA2 game. It has not been tested very much and may not even work at all. If you have a better way, please share it.


### Escape-Text
When playing GTA2, the user can press `ESC` to leave the game. The following confirmation text gets displayed:
```
Is that it?
Press the ENTER key to quit play.
Press the ESC key to resume play.
```

#### Always show the text
The exe file can be modified to always show this quit text. At `0xD8725` (Vike's GTA2.exe that we require for G2HR, `0xC8725` in the original GTA2.exe) is a `JMP` instruction, that gets executed when the `ESC`-key has not been pressed yet. We can `NOP` this instruction by writing 6x`0x90` at this address and the text will always get displayed. In the `post-alpha` branch, the function `rpc_apply_always_show_esc_dialog_hack()` takes care of this (in `rpc/rpc.c`).
