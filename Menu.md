The menu should look just like the original one, with only a few differences:
* Add game controller support
* Add mouse support
* New `Split Screen` option, that opens a completely new splitscreen setup screen (which map, game type, players, ...)
* `Options` doesn't open the GTA2manager, but a new screen in the menu where you can actually edit the options (screen resolution, fullscreen? etc.)
* Different/added credits

## Loading original GTA2 resources
### Fonts
Original GTA2 menu font is in `data/fstyle.sty`, for example the `Q` of `QUIT` is here:
```
X: 0
Y: 174
Page: 5
Width: 20
Height: 22
```

You can use the [STY Tool](http://gtamp.com/gta2/tools/) to view the file.

### Background Graphics
The background images consist of a bunch of TGA files in the folder `data/frontend/`. The logical choice would be to use SDL_image to load them, but it loads wrong colors [(bugreport)](https://bugzilla.libsdl.org/show_bug.cgi?id=2840). If this doesn't get fixed, we either have to fix it ourselves, use another library or re-implement TGA parsing from scratch (specific to the TGAs from this folder).

### Other graphics
`data/fstyle.sty` also contains the image for a red circle with a white border, that gets used to select the city you're playing in single player mode ([screenshot](http://static.giantbomb.com/uploads/original/11/112562/1668724-menu.jpg)). So we'll also need this.