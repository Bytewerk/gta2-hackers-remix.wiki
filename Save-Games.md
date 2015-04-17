To replicate the original GTA2 menu, we'll need to be able to display some information about the players, and also the highscore files. All of them are located in the `player` folder in the `GTA2`-path.

## Files

#### hiscores.hsc
We'll need that.

#### plyslot*.dat
I guess the player names are stored here.


#### plyslot*.svg
These are full save games, we don't need to parse them for the main menu. A check if these files exist is enough to make the "Resume Save Game" button disabled or not.