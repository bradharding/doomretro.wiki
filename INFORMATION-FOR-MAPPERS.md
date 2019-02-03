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

1. <code><b>Gib health</b></code>
2. <code><b>Dropped item</b></code>
3. <code><b>Pickup width</b></code>
4. <code><b>Projectile pass height</b></code>
5. <code><b>Retro bits</b></code> can be set to one or more of the following flags: <code><b>TRANSLUCENT</b></code>, <code><b>TRANSLUCENT_REDONLY</b></code>, <code><b>TRANSLUCENT_GREENONLY</b></code>, <code><b>TRANSLUCENT_BLUEONLY</b></code>, <code><b>TRANSLUCENT_33</b></code>, <code><b>TRANSLUCENT_50</b></code>, <code><b>TRANSLUCENT_REDWHITEONLY</b></code>, <code><b>TRANSLUCENT_REDTOGREEN_33</b></code>, <code><b>TRANSLUCENT_REDTOBLUE_33</b></code>, <code><b>TRANSLUCENT_BLUE_25</b></code>, <code><b>TRANSLUCENT</b></code>, <code><b>GREENTORED</b></code>, <code><b>REDTOBLUE</b></code>, <code><b>FLOATBOB</b></code>, <code><b>MIRRORED</b></code>, <code><b>FALLING</b></code>, <code><b>ONMOBJ</b></code>, <code><b>PASSMOBJ</b></code>, <code><b>RESURRECTING</b></code>, <code><b>FOOTCLIP</b></code>, <code><b>NOLIQUIDBOB</b></code>, <code><b>FEETARECLIPPED</b></code>, <code><b>CASTSHADOW</b></code>, <code><b>BLOOD</b></code>, <code><b>DONTMAP</b></code>, <code><b>SMOKETRAIL</b></code>, <code><b>CRUSHABLE</b></code>, <code><b>MASSACRE</b></code>, <code><b>DECORATION</b></code>, <code><b>DONTDRAW</b></code> and <code><b>MONSTERMISSILE</b></code>.
6. <code><b>Fullbright</b></code>
7. <code><b>Blood</b></code>
8. <code><b>Shadow offset</b></code>

<br>
<br>
<br>

<a name="MAPINFO-LUMPS"></a>
![](https://github.com/bradharding/www.doomretro.com/blob/master/wiki/mapinfo-lumps.png?raw=true)

*DOOM Retro* partially supports `MAPINFO` lumps. They need to be in the older format first introduced in *Hexen*, rather than the newer format used by the *ZDoom* family of source ports. These lumps can also be named `RMAPINFO` and can contain some entries specific to *DOOM Retro’s* features.

Each entry must begin with <code><b>MAP</b> <i>xy</i>|<b>E</b><i>x</i><b>M</b><i>y</i>|<b>MAP</b><i>xy</i> <b>"</b><i>mapname</i><b>"</b></code> and then one or more of the following:

1. <code><b>AUTHOR</b> <i>string</i></code>
2. <code><b>LIQUID</b> <i>flatname</i></code>
3. <code><b>MUSIC</b> <i>lumpname</i></code>
4. <code><b>MUSICCOMPOSER</b> <i>string</i></code>
5. <code><b>MUSICTITLE</b> <i>string</i></code>
6. <code><b>NEXT</b> <i>xy</i>|<b>E</b><i>x</i><b>M</b><i>y</i>|<b>MAP</b><i>xy</i></code>
7. <code><b>NOBRIGHTMAP</b> <i>texturename</i></code>
8. <code><b>NOJUMP</b></code>
9. <code><b>NOLIQUID</b> <i>flatname</i></code>
10. <code><b>NOMOUSELOOK</b></code> or <code><b>NOFREELOOK</b></code>
11. <code><b>PAR</b> <i>partime</i></code>
12. <code><b>PISTOLSTART</b></code>
13. <code><b>SECRETNEXT</b> <i>xy</i>|<b>E</b><i>x</i><b>M</b><i>y</i>|<b>MAP</b><i>xy</i></code>
14. <code><b>SKY1</b> <i>texturename</i> <i>scrolldelta</i></code>
15. <code><b>TITLEPATCH</b> <i>patchname</i></code>