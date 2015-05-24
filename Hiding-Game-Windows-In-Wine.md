Tried to change the `dwStyle` in [`CreateWindowEx`](https://msdn.microsoft.com/en-us/library/windows/desktop/ms632680(v=vs.85).aspx) and similar functions (`AdjustWindowEx`) in `GTA2.exe` and `dmavideo_original.dll`. Result is that they don't affect the ingame-window at all (probably the network dialogs, but not sure how useful modifying them would be). Some hacking with ollydbg showed, that the CreateWindowEx function gets called from wined3d.dll. Shipping a custom wine-dll-file isn't really that good.

Second approach would be: change the wine theme, so it doesn't display borders (G2HR will run in its own wine prefix anyway). Scratch that, modifying the registry might be enough:

```
[HKCU/Control Panel/Desktop/WindowMetrics]

CaptionHeight=0
CaptionWidth=0
BorderWidth=0
...
```
It doesn't get smaller than a minimum size :/