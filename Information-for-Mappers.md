<br>

> [!NOTE]
> 🚧 This page is under construction. If you'd like to contribute, please [let me know](mailto:brad@doomretro.com).

<br>

<a name="DEHACKED-LUMPS"></a>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/dehacked-lumps.png)

*DOOM Retro* fully supports both [*DeHackEd*](https://doomwiki.org/wiki/DeHackEd) and [*DeHackEd with BOOM extensions*](http://doomwiki.org/wiki/BEX) files, with either a <code><b>.deh</b></code> or <code><b>.bex</b></code> extension, but more commonly as a <code><b>DEHACKED</b></code> lump in a PWAD file.

*DeHackEd* support has been extended to allow for 2,910 additional states (numbered 1,089 to 3,999), 100 additional things (numbered 150 to 249), 100 additional sprites (numbered 145 to 244) and 200 additional sound effects (numbered 500 to 699, and named <code><b>DSFRE000</b></code> to <code><b>DSFRE199</b></code>). These extensions have since been adopted by a number of other *DOOM* source ports under the moniker “DEHEXTRA”. Examples of these extensions being put to great use include [*SMOOTHED*](https://www.doomworld.com/forum/topic/85991/) and [*Black Ops*](https://www.doomworld.com/forum/topic/84859/).

*DOOM Retro* also supports the following additional entries in <code><b>Thing</b></code> blocks:

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/entry.png) | ![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/description.png) | Example |
:--- | :--- | :---
<code><b>Gib&nbsp;health</b></code> | Defines the negative health below which this object enters the extreme death sequence after a single attack (i.e. no SSG shot). The default being less than the negative of the object's spawn health. | <code><b>Gib health = -90</b></code>
<code><b>Dropped&nbsp;item</b></code> | Specifies what item is dropped after the object's death.<br />Items include default ammo items like <code><b>clip</b></code>, <code><b>shotgun</b></code> or <code><b>chaingun</b></code>, but can be expanded to include something like <code><b>soulsphere</b></code>, <code><b>barrel</b></code>, or even <code><b>shotgun guy</b></code>. | <code><b>Dropped item = cyberdemon</b></code>
<code><b>Pickup&nbsp;width</b></code> | The radius in which an object can be picked up from, without altering its actual width. | <code><b>Pickup width = 20</b></code>
<code><b>Projectile&nbsp;pass&nbsp;height</b></code> | Defines the height of the object for the purposes of allowing projectiles to pass through. Look to the example of a tall red torch, that has a <code><b>Height = 68</b></code>, but a <code><b>Projectile pass height = 16</b></code>, meaning that projectiles can pass over the torch. | <code><b>Height = 68</b></code><br /><code><b>Projectile pass height = 16</b></code>
<code><b>Retro&nbsp;bits</b></code> | Can be set to one or more of the following flags:<br><code><b>TRANSLUCENT</b></code>, <code><b>TRANSLUCENT_REDONLY</b></code>, <code><b>TRANSLUCENT_GREENONLY</b></code>, <code><b>TRANSLUCENT_BLUEONLY</b></code>, <code><b>TRANSLUCENT_33</b></code>, <code><b>TRANSLUCENT_50</b></code>, <code><b>TRANSLUCENT_REDWHITEONLY</b></code>, <code><b>TRANSLUCENT_BLUE_25</b></code>, <code><b>FLOATBOB</b></code>, <code><b>PASSMOBJ</b></code>, <code><b>FOOTCLIP</b></code>, <code><b>NOLIQUIDBOB</b></code>, <code><b>CASTSHADOW</b></code>, <code><b>DONTMAP</b></code>, <code><b>CRUSHABLE</b></code>, <code><b>DECORATION</b></code> and <code><b>NOMIRROREDCORPSE</b></code><br /><br />More detail about Retro bits [below](#RETRO-BITS). | **`Retro bits = TRANSLUCENT_GREENONLY+FLOATBOB+DONTMAP`**
<code><b>Fullbright</b></code> | Sets all the object's sprites to be full brightness, no matter the brightness of the surrounding sectors. | **`Fullbright`**
<code><b>Blood&nbsp;color</b></code> | Allows for a monster (or object with **`Retro bits`** including **`DECORATION`**) to have differently colored blood.<br /><br />Currently available blood color values are as follows:<ul><li>0 = Red (normal)</li><li>1 = Grey</li><li>2 = Green</li><li>3 = Blue</li><li>4 = Yellow</li><li>5 = Black</li><li>6 = Purple</li><li>7 = White</li><li>8 = Orange</li> | **`Blood color = 8`**
<code><b>Shadow&nbsp;offset</b></code> | Adjusts the vertical offset of an added shadow set by an object. | **`Shadow offset = 5`**
<code><b>Name</b></code> | The name used in obituaries in the [console](https://github.com/bradharding/doomretro/wiki/The-Console), and as a parameter for the <code><b>spawn</b></code> and <code><b>kill</b></code> [CCMDs](https://github.com/bradharding/doomretro/wiki/Console-Commands). | **`Name = Purple Cat`**

<br>
<br>
<br>

<a name="RETRO-BITS"></a>
![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/retro-bits.png)

## RETRO BITS
*DOOM Retro* has it's own <code><b>Retro Bits</b></code> flag that can be used in <code><b>DEHACKED</b></code> lumps.

Below are the new *DOOM Retro* specific flags that can be used:

Flag | ![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/description.png) | Default Flags
 | :--- | :--- | :---
<code><b>TRANSLUCENT</b></code> | Apply additive translucency. | Mancubus Projectile, Revenant Projectile, Baron / Hell Knight Projectile, and Arch-vile Fire.
<code><b>TRANSLUCENT_REDONLY</b></code> | Apply additive translucency on red only. |  **`LostSoul`**, **`TallRedFirestick`**, **`ShortRedFirestick`**, **`FloorLamp`**, **`Candlestick`**, **`BurningBarrel`**, and **`LightAmplificationVisor`**.
<code><b>TRANSLUCENT_GREENONLY</b></code> | Apply additive translucency on green only. | **`TallGreenFirestick`**, **`ShortGreenFirestick`**, and **`EvilEye`**.
<code><b>TRANSLUCENT_BLUEONLY</b></code> | Apply additive translucency on blue only. | **`TallBlueFirestick`**, **`ShortBlueFirestick`**, **`TallTechnoFloorLamp`**, and **`ShortTechnoFloorLamp`**.
<code><b>TRANSLUCENT_33</b></code> | Apply 33% alpha translucency. | **`SoulSphere`**, **`Invulnerability`**, **`PartialInvisibility`**, **`MegaSphere`**, Revenant rocket smoke, and Bullet puffs.
<code><b>TRANSLUCENT_50</b></code> | Apply 50% alpha translucency. | Smoke trails from rockets.
<code><b>TRANSLUCENT_REDWHITEONLY</b></code> | Apply additive translucency on all red to white. | No object uses this by default.
<code><b>TRANSLUCENT_BLUE_25</b></code> | Apply 33% alpha translucency on all blue. | **`HealthBonus`**.
<code><b>FLOATBOB</b></code> | Object bobs up and down (not relating to liquids). |**`SoulSphere`**, **`Invulnerability`**, **`PartialInvisibility`**, **`RadiationShieldingSuit`**, and **`MegaSphere`**.
<code><b>PASSMOBJ</b></code> | Object is allowed to pass over/under other objects. | **`Cacodemon`**, **`LostSoul`**, **`PainElemental`**, and the Player.
<code><b>FOOTCLIP</b></code> | Object's feet will be clipped in liquid. | Basically every object that is on the floor and doesn't have **`FLOATBOB`**.
<code><b>NOLIQUIDBOB</b></code> | Object won't bob in liquid. | All land monsters, floor decorations, and the player. Weapons, ammo, and keys do NOT have this flag, and therefore bob in liquid.
<code><b>CASTSHADOW</b></code> | Object casts a shadow. | Most everything has a shadow cast by default, except decorations.
<code><b>DONTMAP</b></code> | Object isn't displayed in automap. | No object uses this by default.
<code><b>CRUSHABLE</b></code> | Object can be crushed into blood splats by moving sectors. | All monsters have this on by default.
<code><b>DECORATION</b></code> | Object is a map decoration. If <code><b>Blood color</b></code> is also applied, the decoration will add blood under the decoration. | All decorations (floor and hanging bodies).
<code><b>NOMIRROREDCORPSE</b></code> | Prevents corpse of a monster to ever be mirrored, even when **`r_corpses_mirrored = 1`**. | **`HeavyWeaponDude`** and **`Cyberdemon`**.
*Note that the use of <code><b>Retro Bits</b></code> flag will remove all existing default <code><b>Retro Bits</b></code> on objects.

<br>
<br>
<br>

<a name="MAPINFO-LUMPS"></a>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/mapinfo-lumps.png)

*DOOM Retro* partially supports <code><b>MAPINFO</b></code> lumps. They need to be in the older format first introduced in *Hexen*, rather than the newer format used by the *ZDoom* family of source ports.

A *Doom Retro* specific <code><b>RMAPINFO</b></code> lump can also be used to include some entries specific to *DOOM Retro’s* features.

Each entry must begin with <code><b>MAP</b> <i>xy</i>|<b>E</b><i>x</i><b>M</b><i>y</i>|<b>MAP</b><i>xy</i> <b>“</b><i>mapname</i><b>”</b></code> and then one or more of the following:

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/entry.png) | ![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/description.png)
:--- | :---
<code><b>allowmonstertelefrags</b></code> | This indicates that monsters can telefrag each other or the player on the level. Normally, monsters will never telefrag anything. This is typically used for MAP30 so that monsters from Spawn Cubes do not get stuck in each other. Note this allows for monsters to also be able to telefrag the player.
<code><b>author</b> <i>string</i></code> | -
<code><b>compat_corpsegibs</b></code> or <code><b>compat_vileghosts</b></code> | This allows an arch-vile or similar monster to resurrect corpses under a vertical door or crusher are changed into gibs, essentially turning them into ghost monsters (able to walk through walls and only be killed by splash damage).
<code><b>compat_floormove</b></code> | Restores Doom's original buggy behavior of floor movement. This option undoes a Boom fix to floor movement logic. This option can be useful for Vanilla WADs that have maps that exploit this buggy behavior.
<code><b>compat_light</b></code> | Restores Doom's original behavior of light level changes. Vanilla Doom would look at only the first tagged sector when changing all sectors with the same tag to the highest light level found in neighboring sectors.
<code><b>compat_limitpain</b></code> | Restores Doom's original behavior preventing a pain elemental from spawning lost souls if there are already 21 in the level.
<code><b>compat_nopassover</b></code> | Restores Doom's collision code treated all actors as infinitely tall, making it impossible to jump over or walk under any solid object.
<code><b>compat_useblocking</b></code> | Restores Doom's original behavior of any special line blocking use actions. Many Vanilla WADs rely on this behavior.
<code><b>liquid</b> <i>flatname</i></code> | Allows for a certain flat to have Liquid Bob effect, allowing for objects to be partially submerged and bob up and down, when on a sector with *`flatname`*.
<code><b>music</b> <i>lumpname</i></code> | *`lumpname`* is the name of the music to play while the player is playing the level.
<code><b>musicartist</b> <i>string</i></code> | Used to declare the song artist when the user has turned on **`s_randommusic`**
<code><b>musictitle</b> <i>string</i></code> | Used to declare the song title when the user has turned on **`s_randommusic`**
<code><b>next</b> <i>xy</i>&#124;<b>E</b><i>x</i><b>M</b><i>y</i>&#124;<b>MAP</b><i>xy</i>&#124;<b>ENDGAMEC</b></code> | Defines which map or ending to proceed to after this map is completed after taking the normal exit. Special ENDGAME states are also supported. For more information, check out the **`next`** entry [here](https://zdoom.org/wiki/MAPINFO/Map_definition).
<code><b>nobrightmap</b> <i>texturename</i></code> | Removes the brightmap effect from *`texturename`*.
<code><b>nograduallighting</b></code> | Disables the custom *DOOM Retro* slightly darker and dithered lighting for maps that do not look correct with this lighting.
<code><b>nojump</b></code> | Disallows jumping in a map.
<code><b>noliquid</b> <i>flatname</i></code> | Disables a default flat from using the Liquid Bob effect, allowing for objects to be partially submerged and bob up and down, when on a sector with *`flatname`*. Useful for PWADs that replace the default liquid flats with flats that are not liquid.
<code><b>nomouselook</b></code> or <code><b>nofreelook</b></code> | Disables freelooking (mouselook) and vertical aiming of projectile weapons in a map.
<code><b>par</b> <i>partime</i></code> | *`Partime`* is the number of seconds shown as the level's par in the intermission screen.
<code><b>pistolstart</b></code> | Forces the player to start the map with a new game state. The default being 100 health, 0 armor, a pistol with 50 bullets. Different PWADs may have different new game states.
<code><b>secretnext</b> <i>xy</i>&#124;<b>E</b><i>x</i><b>M</b><i>y</i>&#124;<b>MAP</b><i>xy</i></code> |  Defines which map or ending to proceed to after this map is completed after taking the secret exit. Special ENDGAME states are also supported. For more information, check out the **`secretnext`** entry [here](https://zdoom.org/wiki/MAPINFO/Map_definition).
<code><b>sky1</b> <i>texturename</i> <i>scrolldelta</i></code> | Specifies what sky should be used for the map, with *`texturename`* being the name of the texture to use for the sky, and *`scrolldelta`* (optional) being the rate at which the sky moves left or right (negative or positive number).
<code><b>titlepatch</b> <i>patchname</i></code> | This is the name of a graphic to display on the intermission screen for this level (such as "CWILV00"). It should contain the name of the level. If this is omitted, the intermission screen will create a graphic using the map's nicename.

<br>
<br>
<br>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/bigdivider.png)