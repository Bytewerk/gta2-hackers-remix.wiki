The native resolution of GTA2 is 640 x 480.

### Windows
In g2hr.ini, you can set the window resolution:
```
[video]
window_width = 640
window_height = 480
```

### Linux
By default, G2HR will use xrandr to get the desktop resolution of the currently active monitor. You can set a different resolution as parameter to g2hr.sh:
```
g2hr.sh [width] [height]
```

For example:
```
g2hr.sh 640 480
```