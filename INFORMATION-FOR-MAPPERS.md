<br>

🚧 This page is under construction. If you'd like to contribute, please [let me know](mailto:brad@doomretro.com).

<br>
<br>
<br>

<a name="DEHACKED-LUMPS"></a>
![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/dehacked-lumps.png)

*DOOM Retro* fully supports both [*DeHackEd*](https://doomwiki.org/wiki/DeHackEd) and [*DeHackEd with BOOM extensions*](http://doomwiki.org/wiki/BEX) patches, in the form of either a <code><b>.deh</b></code> or <code><b>.bex</b></code> file, or a <code><b>DEHACKED</b></code> lump in a PWAD file.

*DeHackEd* support has also been extended to allow for an additional 2,910 states (numbered 1,089 to 3,999), 100 additional things (numbered 150 to 249), 100 additional sprites (numbered 145 to 244) and 200 additional sound effects (numbered 500 to 699, and named <code><b>DSFRE000</b></code> to <code><b>DSFRE199</b></code>). These extensions have since been adopted by a number of other *DOOM* source ports under the moniker “DEHEXTRA”. Examples of these extensions being put to great use include [*SMOOTHED*](https://www.doomworld.com/forum/topic/85991/) and [*Black Ops*](https://www.doomworld.com/forum/topic/84859/).

*DOOM Retro* also supports the following additional entries in <code><b>Thing</b></code> blocks:

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/entry.png) | ![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/description.png)
:--- | :---
<code><b>Gib&nbsp;health</b></code> | -
<code><b>Dropped&nbsp;item</b></code> | -
<code><b>Pickup&nbsp;width</b></code> | -
<code><b>Projectile&nbsp;pass&nbsp;height</b></code> | -
<code><b>Retro&nbsp;bits</b></code> | Can be set to one or more of the following flags:<br><code><b>TRANSLUCENT</b></code>, <code><b>TRANSLUCENT_REDONLY</b></code>, <code><b>TRANSLUCENT_GREENONLY</b></code>, <code><b>TRANSLUCENT_BLUEONLY</b></code>, <code><b>TRANSLUCENT_33</b></code>, <code><b>TRANSLUCENT_50</b></code>, <code><b>TRANSLUCENT_REDWHITEONLY</b></code>, <code><b>TRANSLUCENT_REDTOGREEN_33</b></code>, <code><b>TRANSLUCENT_REDTOBLUE_33</b></code>, <code><b>TRANSLUCENT_BLUE_25</b></code>, <code><b>TRANSLUCENT</b></code>, <code><b>REDTOBLUE</b></code>, <code><b>FLOATBOB</b></code>, <code><b>MIRRORED</b></code>, <code><b>FALLING</b></code>, <code><b>FOOTCLIP</b></code>, <code><b>NOLIQUIDBOB</b></code>, <code><b>FEETARECLIPPED</b></code>, <code><b>CASTSHADOW</b></code>, <code><b>BLOOD</b></code>, <code><b>DONTMAP</b></code>, <code><b>SMOKETRAIL</b></code>, <code><b>CRUSHABLE</b></code>, <code><b>MASSACRE</b></code>, <code><b>DECORATION</b></code>, <code><b>DONTDRAW</b></code> and <code><b>MONSTERMISSILE</b></code>
<code><b>Fullbright</b></code> | -
<code><b>Blood</b></code> | -
<code><b>Shadow&nbsp;offset</b></code> | -
<code><b>Name</b></code> | The name used in obituaries in the [console](https://github.com/bradharding/doomretro/wiki/THE-CONSOLE), and as a parameter for the <code><b>spawn</b></code> and <code><b>kill</b></code> [CCMDs](https://github.com/bradharding/doomretro/wiki/CONSOLE-COMMANDS).

<br>
<br>
<br>

<a name="MAPINFO-LUMPS"></a>
![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/mapinfo-lumps.png)

*DOOM Retro* partially supports <code><b>MAPINFO</b></code> lumps. They need to be in the older format first introduced in *Hexen*, rather than the newer format used by the *ZDoom* family of source ports. These lumps can also be named <code><b>RMAPINFO</b></code> and can contain some entries specific to *DOOM Retro’s* features.

Each entry must begin with <code><b>MAP</b> <i>xy</i>|<b>E</b><i>x</i><b>M</b><i>y</i>|<b>MAP</b><i>xy</i> <b>“</b><i>mapname</i><b>”</b></code> and then one or more of the following:

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/entry.png) | ![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/description.png)
:--- | :---
<code><b>allowmonstertelefrags</b></code> | -
<code><b>author</b> <i>string</i></code> | -
<code><b>compat_corpsegibs</b></code> | -
<code><b>compat_light</b></code> | -
<code><b>compat_limitpain</b></code> | -
<code><b>compat_nopassover</b></code> | -
<code><b>compat_vileghosts</b></code> | -
<code><b>liquid</b> <i>flatname</i></code> | -
<code><b>music</b> <i>lumpname</i></code> | -
<code><b>musiccomposer</b> <i>string</i></code> | -
<code><b>musictitle</b> <i>string</i></code> | -
<code><b>next</b> <i>xy</i>&#124;<b>E</b><i>x</i><b>M</b><i>y</i>&#124;<b>MAP</b><i>xy</i>&#124;<b>ENDGAMEC</b></code> | -
<code><b>nobrightmap</b> <i>texturename</i></code> | -
<code><b>nograduallighting</b></code> | -
<code><b>nojump</b></code> | -
<code><b>noliquid</b> <i>flatname</i></code> | -
<code><b>nomouselook</b></code> or <code><b>nofreelook</b></code> | -
<code><b>par</b> <i>partime</i></code> | -
<code><b>pistolstart</b></code> | -
<code><b>secretnext</b> <i>xy</i>&#124;<b>E</b><i>x</i><b>M</b><i>y</i>&#124;<b>MAP</b><i>xy</i></code> | -
<code><b>sky1</b> <i>texturename</i> <i>scrolldelta</i></code> | -
<code><b>titlepatch</b> <i>patchname</i></code> | -

<br>
<br>
<br>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/bigdivider.png)
