The automap is a top-down representation of the current map, and the player’s position within it.

![](https://dl.dropbox.com/s/zol4201ekm9li0u/automap1.png)

While the automap is open, there are a few keys that have special functions:

Control                                              | Action
---------------------------------------------------- | -------------------------------------
<kbd>+</kbd> / <kbd>&ndash;</kbd>                    | Zooms in/out.
<kbd>F</kbd>                                         | Toggles follow mode.
<kbd>R</kbd>                                         | Toggles rotate mode.
<kbd>G</kbd>                                         | Toggles the grid.
<kbd>M</kbd>                                         | Marks a spot.
<kbd>C</kbd>                                         | Clears mark(s).<sup>[1](#1)</sup>
<kbd>0</kbd>                                         | Toggles full zoom.
<kbd>&uarr;</kbd> / <kbd>&darr;</kbd> / <kbd>&larr;</kbd> / <kbd>&rarr;</kbd> | Pans around the map.<sup>[2](#2)</sup>
<kbd>W</kbd> / <kbd>A</kbd> / <kbd>S</kbd> / <kbd>D</kbd> | Pans around the map.<sup>[2](#2)</sup>
<br>
<br>
<a name="the-external-automap"></a>
![](https://dl.dropbox.com/s/bvvdzh4k9rndsrv/the-external-automap.png)

The automap may be shown on an external display by enabling the <code>am_external</code> [CVAR](https://github.com/bradharding/doomretro/wiki/Console-Variables) in the [console](https://github.com/bradharding/doomretro/wiki/The-Console).

![](https://dl.dropbox.com/s/9fq8nucdwpnin1b/automap2.png)
<br>
<br>
<br>
<a name="the-players-path"></a>
![](https://dl.dropbox.com/s/bz6079spj1qv4sj/the-players-path.png)

The path the player takes around a map may be displayed by enabling the <code>am_path</code> [CVAR](https://github.com/bradharding/doomretro/wiki/Console-Variables) in the [console](https://github.com/bradharding/doomretro/wiki/The-Console).

![](https://dl.dropbox.com/s/3y3jc1v7wgda8hr/automap3.png)
<br>
<br>
<br>
![](https://dl.dropbox.com/s/lfc5vpe9jsat0lo/bigdivider.png)

<a name="1"></a><sup>1</sup>Press to clear the last mark, and hold to clear them all.<br>
<a name="2"></a><sup>2</sup>Panning around the automap can only be performed when follow mode is off.<br>