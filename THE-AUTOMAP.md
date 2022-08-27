The automap is a top-down representation of the current map and the player’s position within it. It may be opened at any time during a game by pressing the <kbd><b>TAB</b></kbd> key.

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/automap1.png)

The thick red lines in the automap indicate solid walls, while brown lines indicate a change in the floor’s height and yellow lines are a change in the ceiling’s height.

While the automap is open, there are a few additional controls:

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/control.png) | ![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/action.png)
:--- | :---
<kbd><b>TAB</b></kbd>                                       | Closes the automap.
<kbd><b>+</b></kbd> / <kbd><b>&ndash;</b></kbd>                    | Zooms in/out.
<kbd><b>F</b></kbd>                                         | Toggles follow mode.
<kbd><b>R</b></kbd>                                         | Toggles rotate mode.
<kbd><b>G</b></kbd>                                         | Toggles the grid.
<kbd><b>M</b></kbd>                                         | Adds a mark.
<kbd><b>C</b></kbd>                                         | <a name="clearsmarks"></a>Clears mark(s).<sup>[1](#1)</sup>
<kbd><b>0</b></kbd>                                         | Toggles full zoom.
<kbd><b>&uarr;</b></kbd> / <kbd><b>&darr;</b></kbd> / <kbd><b>&larr;</b></kbd> / <kbd><b>&rarr;</b></kbd> | <a name="pans"></a>Pans around the map.<sup>[2](#2)</sup>

<br>
<br>
<br>

<a name="EXTERNAL-AUTOMAP"></a>
![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/external-automap.png)

The automap may be shown on an external display by enabling the <code><b>am_external</b></code> [CVAR](https://github.com/bradharding/doomretro/wiki/CONSOLE-VARIABLES) in the [console](https://github.com/bradharding/doomretro/wiki/THE-CONSOLE).

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/automap2.png)

<br>
<br>
<br>

<a name="PLAYER-PATH"></a>
![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/player-path.png)

The path the player takes and the distance they have traveled may be displayed in the automap by enabling the <code><b>am_path</b></code> [CVAR](https://github.com/bradharding/doomretro/wiki/CONSOLE-VARIABLES) in the [console](https://github.com/bradharding/doomretro/wiki/THE-CONSOLE).

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/automap3.png)

<br>
<br>
<br>

<a name="PLAYER-STATS"></a>
![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/player-stats.png)

The amount of time the player has been in the current map, the monsters they have killed, the items they have picked up and the secrets they have found, may be displayed in the automap by enabling the <code><b>am_playerstats</b></code> [CVAR](https://github.com/bradharding/doomretro/wiki/CONSOLE-VARIABLES) in the [console](https://github.com/bradharding/doomretro/wiki/THE-CONSOLE).

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/automap4.png)

<br>
<br>
<br>
<br>
 
![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/bigdivider.png)

<a name="1"></a><sup>[1](#clearsmarks)</sup>Press the <kbd><b>C</b></kbd> key to clear the last mark added. Hold the key down to clear all of them.<br>
<a name="2"></a><sup>[2](#pans)</sup>The player may only pan around the automap while follow mode is off.