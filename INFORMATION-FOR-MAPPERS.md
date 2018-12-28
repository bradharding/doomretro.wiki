<br>

🚧 Under construction. If you'd like to contribute to this page, please [let me know](mailto:brad@doomretro.com).

<br>
<br>
<br>

<a name="DEHACKED-LUMPS"></a>
![](https://github.com/bradharding/www.doomretro.com/blob/master/wiki/dehacked-lumps.png?raw=true)

*DOOM Retro* fully supports both [*DeHackEd*](https://doomwiki.org/wiki/DeHackEd) and [*DeHackEd with BOOM extensions*](http://doomwiki.org/wiki/BEX) patches, in the form of either a `.deh` or `.bex` file, or a `DEHACKED` lump in a PWAD file.

*DeHackEd* support has been extended to allow for an additional 2,910 states (numbered 1,089 to 3,999), 100 additional things (numbered 150 to 249) and 100 additional sprites (numbered 145 to 244). Examples of this extended support being put to great use can be found by downloading [*Smoothed*](https://www.doomworld.com/vb/wads-mods/85991-smoothed-wip-smooth-monsters-for-doom-retro/) and [*Black Ops*](https://www.doomworld.com/vb/wads-mods/84859-black-ops-smooth-weapons-dehacked-mod-for-doom-retro-and-eternity/) by VGA.

The following additional entries are supported in `Thing` blocks:

1. `Gib health`
2. `Dropped item`
3. `Pickup width`
4. `Projectile pass height`
5. `Retro bits` can be set to one or more of the following flags: `TRANSLUCENT`, `TRANSLUCENT_REDONLY`, `TRANSLUCENT_GREENONLY`, `TRANSLUCENT_BLUEONLY`, `TRANSLUCENT_33`, `TRANSLUCENT_50`, `TRANSLUCENT_REDWHITEONLY`, `TRANSLUCENT_REDTOGREEN_33`, `TRANSLUCENT_REDTOBLUE_33`, `TRANSLUCENT_BLUE_25`, `TRANSLUCENT`, `GREENTORED`, `REDTOBLUE`, `FLOATBOB`, `MIRRORED`, `FALLING`, `ONMOBJ`, `PASSMOBJ`, `RESURRECTING`, `FOOTCLIP`, `NOLIQUIDBOB`, `FEETARECLIPPED`, `CASTSHADOW`, `BLOOD`, `DONTMAP`, `SMOKETRAIL`, `CRUSHABLE`, `MASSACRE`, `DECORATION`, `DONTDRAW` and `MONSTERMISSILE`.
6. `Fullbright`
7. `Blood`
8. `Shadow offset`

<br>
<br>
<br>

<a name="MAPINFO-LUMPS"></a>
![](https://github.com/bradharding/www.doomretro.com/blob/master/wiki/mapinfo-lumps.png?raw=true)

*DOOM Retro* partially supports `MAPINFO` lumps. They need to be in the older format first introduced in *Hexen*, rather than the newer format used by the *ZDoom* family of source ports. These lumps can also be named `RMAPINFO` and can contain some entries specific to *DOOM Retro’s* features.

Each entry must begin with `MAP xy|ExMy|MAPxy "mapname"` followed by one or more of the following:

1. `AUTHOR string`
2. `LIQUID flatname`
3. `MUSIC lumpname`
4. `NEXT xy|ExMy|MAPxy`
5. `NOBRIGHTMAP texturename`
6. `NOJUMP`
7. `NOLIQUID flatname`
8. `NOMOUSELOOK` or `NOFREELOOK`
9. `PAR partime`
10. `PISTOLSTART`
11. `SECRETNEXT xy|ExMy|MAPxy`
12. `SKY1 texturename scrolldelta`
13. `TITLEPATCH patchname`