Here is a complete list of *DOOM Retro’s* console commands (CCMDs).

&nbsp; |  CCMD    | DESCRIPTION
:--- | :--- | :---
<b>1.</b> | <code><b>alias</b>&nbsp;<i>alias</i>&nbsp;[[<b>"</b>]<i>command</i>[<b>;</b> <i>command</i> ...<b>"</b>]]</code> | Creates an <i>alias</i> that executes a string of <i>commands</i>.
<b>2.</b> | <code><b>bind</b>&nbsp;<i>[control](#CONTROL)</i>&nbsp;[<b>+</b><i>[action](#ACTION)</i>&#124;[<b>"</b>]<i>command</i>[<b>;</b> <i>command</i> ...<b>"</b>]]</code> | Binds an [<i>action</i>](#ACTION) or string of <i>commands</i> to a [<i>control</i>](#CONTROL).<sup>[1](#1)</sup>
<b>3.</b> | <code><b>bindlist</b></code> | Shows a list of bound controls.
<b>4.</b> | <code><b>clear</b></code> | Clears the [console](https://github.com/bradharding/doomretro/wiki/THE-CONSOLE).
<b>5.</b> | <code><b>cmdlist</b> [<i>searchstring</i>]</code> | Shows a list of console commands.
<b>6.</b> | <code><b>condump</b> [<i>filename</i><b>.txt</b>]</code> | Dumps the [console](https://github.com/bradharding/doomretro/wiki/THE-CONSOLE) to a file.
<b>7.</b> | <code><b>cvarlist</b> [<i>searchstring</i>]</code> | Shows a list of [console variables](https://github.com/bradharding/doomretro/wiki/CONSOLE-VARIABLES).
<b>8.</b> | <code><b>endgame</b></code> | Ends a game.
<b>9.</b> | <code><b>exec</b> <i>filename</i><b>.cfg</b></code> | Executes a series of commands stored in a file.
<b>10.</b> | <code><b>exitmap</b></code> | Exits the current map.
<b>11.</b> | <code><b>fastmonsters</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles fast monsters.
<b>12.</b> | <code><b>freeze</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles freeze mode.
<b>13.</b> | <code><b>give</b>&nbsp;<b>ammo</b>&#124;<b>armor</b>&#124;<b>health</b>&#124;<b>keys</b>&#124;<b>weapons</b>&#124;<b>all</b>&#124;<i>item</i></code> | Gives <code><b>ammo</b></code>, <code><b>armor</b></code>, <code><b>health</b></code>, <code><b>keys</b></code>, <code><b>weapons</b></code>, or <code><b>all</b></code> or certain <i>[items](#ITEM)</i> to the player.
<b>14.</b> | <code><b>god</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles god mode.
<b>15.</b> | <code><b>help</b></code> | Opens the <i>DOOM Retro Wiki</i>.
<b>16.</b> | <code><b>if</b> <i>CVAR</i> <i>value</i> <b>then</b> [<b>"</b>]<i>command</i>[<b>;</b> <i>command</i> ...<b>"</b>]</code> | If a <i>CVAR</i> equals a <i>value</i> then execute a string of <i>commands</i>.
<b>17.</b> | <code><b>kill</b>&nbsp;<b>player</b>&#124;<b>all</b>&#124;<i>[monster](#MONSTER)</i>&#124;<b>barrels</b>&#124;<b>missiles</b></code> | Kills the <code><b>player</b></code>, <code><b>all</b></code> monsters, a type of <i>[monster](#MONSTER)</i>, or explodes all <code><b>barrels</b></code> or <code><b>missiles</b></code>.
<b>18.</b> | <code><b>load</b>&nbsp;<i>filename</i><b>.save</b></code> | Loads a game from a file.
<b>19.</b> | <code><b>map</b>&nbsp;<b>E</b><i>x</i><b>M</b><i>y</i>&#124;<b>MAP</b><i>xy</i>&#124;<b>first</b>&#124;<b>previous</b>&#124;<b>next</b>&#124;<b>last</b>&#124;<b>random</b></code> | Warps to a map.
<b>20.</b> | <code><b>maplist</b></code> | Shows a list of the maps in the currently loaded WADs.
<b>21.</b> | <code><b>mapstats</b></code> | Shows statistics about the current map.
<b>22.</b> | <code><b>newgame</b></code> | Starts a new game.
<b>23.</b> | <code><b>noclip</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles no clipping mode.
<b>24.</b> | <code><b>nomonsters</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles the presence of monsters in maps.<sup>[2](#2)</sup>
<b>25.</b> | <code><b>notarget</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles monsters not seeing the player as a target.
<b>26.</b> | <code><b>pistolstart</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles the player starting each map with 100% health, no armor, and only a pistol and 50 bullets.<sup>[2](#2)</sup>
<b>27.</b> | <code><b>play</b>&nbsp;<i>[soundeffect](#SOUNDEFFECTS)</i>&#124;<i>[music](#MUSIC)</i></code> | Plays a <i>[sound effect](#SOUNDEFFECTS)</i> or <i>[music](#MUSIC)</i> lump.
<b>28.</b> | <code><b>playerstats</b></code> | Shows [statistics about the player](https://github.com/bradharding/doomretro/wiki/PLAYER-STATS).
<b>29.</b> | <code><b>print "</b><i>message</i><b>"</b></code> | Prints a player <i>message</i>.
<b>30.</b> | <code><b>quit</b></code> | Quits <i>DOOM Retro</i>.
<b>31.</b> | <code><b>regenhealth</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles regenerating the player’s health when below 100%.
<b>32.</b> | <code><b>reset</b> <i>[CVAR](https://github.com/bradharding/doomretro/wiki/CONSOLE-VARIABLES)</i></code> | Resets a <i>[CVAR](https://github.com/bradharding/doomretro/wiki/CONSOLE-VARIABLES)</i> to its default.
<b>33.</b> | <code><b>resetall</b></code> | Resets all [CVARs](https://github.com/bradharding/doomretro/wiki/CONSOLE-VARIABLES) to their defaults.
<b>34.</b> | <code><b>respawnitems</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles respawning items.
<b>35.</b> | <code><b>respawnmonsters</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles respawning monsters.
<b>36.</b> | <code><b>restartmap</b></code> | Restarts the current map.
<b>37.</b> | <code><b>resurrect</b></code> | Resurrects the player.
<b>38.</b> | <code><b>save</b>&nbsp;<i>filename</i><b>.save</b></code> | Saves the game to a file.
<b>39.</b> | <code><b>spawn</b>&nbsp;<i>[monster](#MONSTER)</i>&#124;<i>[item](#ITEM)</i></code> | Spawns a <i>[monster](#MONSTER)</i> or <i>[item](#ITEM)</i>.
<b>40.</b> | <code><b>teleport</b> <i>x</i> <i>y</i></code> | Teleports the player to (<i>x</i>,<i>y</i>) in the current map.
<b>41.</b> | <code><b>thinglist</b></code> | Shows a list of things in the current map.
<b>42.</b> | <code><b>timer</b> <i>minutes</i></code> | Sets a time limit on each map.
<b>43.</b> | <code><b>unbind</b> <i>[control](#CONTROL)</i>&#124;<b>+</b><i>[action](#ACTION)</i></code> | Unbinds the <i>[action](#ACTION)</i> from a <i>[control](#CONTROL)</i>.
<b>44.</b> | <code><b>vanilla</b>&nbsp;[<b>on</b>&#124;<b>off</b>]</code> | Toggles vanilla mode.<sup>[3](#3)</sup>

<br>

<i><a name="ACTION"></a>[actions](#ACTION)</i> |
---------------------------------- |
<code><b>+alwaysrun</b></code>, <code><b>+automap</b></code>, <code><b>+back</b></code>, <code><b>+clearmark</b></code>, <code><b>+console</b></code>, <code><b>+fire</b></code>, <code><b>+followmode</b></code>, <code><b>+forward</b></code>, <code><b>+grid</b></code>, <code><b>+jump</b></code>, <code><b>+left</b></code>, <code><b>+mark</b></code>, <code><b>+maxzoom</b></code>, <code><b>+menu</b></code>, <code><b>+mouselook</b></code>, <code><b>+nextweapon</b></code>, <code><b>+prevweapon</b></code>, <code><b>+right</b></code>, <code><b>+rotatemode</b></code>, <code><b>+run</b></code>, <code><b>+screenshot</b></code>, <code><b>+strafe</b></code>, <code><b>+strafeleft</b></code>, <code><b>+straferight</b></code>, <code><b>+use</b></code>, <code><b>+weapon1</b></code> to <code><b>+weapon7</b></code>, <code><b>+zoomin</b></code>, <code><b>+zoomout</b></code> |

<br>

<i><a name="CONTROL"></a>[controls](#CONTROL)</i> |
---------------------------------- |
<code><b>0</b></code> to <code><b>9</b></code>, <code><b>a</b></code> to <code><b>z</b></code>, <code><b>-</b></code>, <code><b>+</b></code>, <code><b>=</b></code>, <code><b>backspace</b></code>, <code><b>tab</b></code>, <code><b>[</b></code>, <code><b>enter</b></code>, <code><b>]</b></code>, <code><b>ctrl</b></code>, <code><b>;</b></code>, <code><b>'</b></code>, <code><b>shift</b></code>, <code><b>capslock</b></code>, <code><b>&#92;</b></code>, <code><b>,</b></code>, <code><b>.</b></code>, <code><b>/</b></code>, <code><b>alt</b></code>, <code><b>space</b></code>, <code><b>scrolllock</b></code>, <code><b>printscreen</b></code>, <code><b>home</b></code>, <code><b>up</b></code>, <code><b>pageup</b></code>, <code><b>left</b></code>, <code><b>right</b></code>, <code><b>end</b></code>, <code><b>down</b></code>, <code><b>pagedown</b></code>, <code><b>insert</b></code>, <code><b>delete</b></code>, <code><b>escape</b></code>, <code><b>f12</b></code> |
<code><b>mouse1</b></code> to <code><b>mouse8</b></code>, <code><b>wheelup</b></code>, <code><b>wheeldown</b></code> |
<code><b>dpadup</b></code>, <code><b>dpaddown</b></code>, <code><b>dpadleft</b></code>, <code><b>dpadright</b></code>, <code><b>start</b></code>, <code><b>guide</b></code>, <code><b>back</b></code>, <code><b>leftthumb</b></code>, <code><b>rightthumb</b></code>, <code><b>leftshoulder</b></code>, <code><b>rightshoulder</b></code>, <code><b>lefttrigger</b></code>, <code><b>righttrigger</b></code>, <code><b>gamepad1</b></code> to <code><b>gamepad4</b></code> |

<br>

<i><a name="ITEM"></a>[items](#ITEM)</i> |
---------------------------------- |
<code><b>armorbonus</b></code>, <code><b>backpack</b></code>, <code><b>barrel</b></code>, <code><b>berserk</b></code>, <code><b>bfg9000</b></code>, <code><b>bloodymess1</b></code>, <code><b>bloodymess2</b></code>, <code><b>bluearmor</b></code>, <code><b>bluekeycard</b></code>, <code><b>blueskullkey</b></code>, <code><b>boxofbullets</b></code>, <code><b>boxofrockets</b></code>, <code><b>boxofshells</b></code>, <code><b>burningbarrel</b></code>, <code><b>candelabra</b></code>, <code><b>candelstick</b></code>, <code><b>cell</b></code>, <code><b>cellpack</b></code>, <code><b>chaingun</b></code>, <code><b>chainsaw</b></code>, <code><b>clip</b></code>, <code><b>computerareamap</b></code>, <code><b>deadcacodemon</b></code>, <code><b>deaddemon</b></code>, <code><b>deadimp</b></code>, <code><b>deadplayer</b></code>, <code><b>deadshotgunguy</b></code>, <code><b>deadzombieman</b></code>, <code><b>evileye</b></code>, <code><b>fiveskullsshishkebab</b></code>, <code><b>floatingskullrock</b></code>, <code><b>floorlamp</b></code>, <code><b>greenarmor</b></code>, <code><b>hangingleg</b></code>, <code><b>hanginglegblocking</b></code>, <code><b>hangingpairoflegs</b></code>, <code><b>hangingpairoflegsblocking</b></code>, <code><b>hangingtorsobrainremoved</b></code>, <code><b>hangingtorsolookingdown</b></code>, <code><b>hangingtorsolookingup</b></code>, <code><b>hangingtorsoopenskull</b></code>, <code><b>hangingvictimarmsout</b></code>, <code><b>hangingvictimarmsoutblocking</b></code>, <code><b>hangingvictimgutsandbrainsremoved</b></code>, <code><b>hangingvictimgutsremoved</b></code>, <code><b>hangingvictimonelegged</b></code>, <code><b>hangingvictimoneleggedblocking</b></code>, <code><b>hangingvictimtwitching</b></code>, <code><b>hangingvictimtwitchingblocking</b></code>, <code><b>healthbonus</b></code>, <code><b>impaledhuman</b></code>, <code><b>invulnerability</b></code>, <code><b>largebrowntree</b></code>, <code><b>lightamplificationvisor</b></code>, <code><b>medikit</b></code>, <code><b>megasphere</b></code>, <code><b>partialinvisibility</b></code>, <code><b>pileofskullsandcandles</b></code>, <code><b>plasmarifle</b></code>, <code><b>poolofblood</b></code>, <code><b>poolofbloodandbones</b></code>, <code><b>poolofbloodandguts</b></code>, <code><b>poolofbrains</b></code>, <code><b>radiationshieldingsuit</b></code>, <code><b>redkeycard</b></code>, <code><b>redskullkey</b></code>, <code><b>rocket</b></code>, <code><b>rocketlauncher</b></code>, <code><b>shortbluefirestick</b></code>, <code><b>shortgreencolumn</b></code>, <code><b>shortgreencolumnwithbeatingheart</b></code>, <code><b>shortgreenfirestick</b></code>, <code><b>shortredcolumn</b></code>, <code><b>shortredcolumnwithskull</b></code>, <code><b>shortredfirestick</b></code>, <code><b>shorttechnofloorlamp</b></code>, <code><b>shotgun</b></code>, <code><b>shotgunshells</b></code>, <code><b>skullonapole</b></code>, <code><b>soulsphere</b></code>, <code><b>stalagmite</b></code>, <code><b>stimpack</b></code>, <code><b>supershotgun</b></code>, <code><b>tallbluefirestick</b></code>, <code><b>tallgreencolumn</b></code>, <code><b>tallgreenfirestick</b></code>, <code><b>tallredcolumn</b></code>, <code><b>tallredfirestick</b></code>, <code><b>talltechnofloorlamp</b></code>, <code><b>talltechnopillar</b></code>, <code><b>torchedtree</b></code>, <code><b>twitchingimpaledhuman</b></code>, <code><b>yellowkeycard</b></code>, <code><b>yellowskullkey</b></code> |

<br>

<i><a name="MONSTER"></a>[monsters](#MONSTER)</i> |
---------------------------------- |
<code><b>arachnotron</b></code>, <code><b>archvile</b></code>, <code><b>baronofhell</b></code>, <code><b>cacodemon</b></code>, <code><b>commanderkeen</b></code>, <code><b>cyberdemon</b></code>, <code><b>demon</b></code>, <code><b>heavyweapondude</b></code>, <code><b>hellknight</b></code>, <code><b>iconofsin</b></code>, <code><b>imp</b></code>, <code><b>lostsoul</b></code>, <code><b>mancubus</b></code>, <code><b>painelemental</b></code>, <code><b>revenant</b></code>, <code><b>shotgunguy</b></code>, <code><b>spectre</b></code>, <code><b>spidermastermind</b></code>, <code><b>wolfensteinss</b></code>, <code><b>zombieman</b></code> |

<br>

<i><a name="SOUNDEFFECT"></a>[sound effects](#SOUNDEFFECT)</i> |
---------------------------------- |
<code><b>DSPISTOL</b></code>, <code><b>DSSHOTGN</b></code>, <code><b>DSSGCOCK</b></code>, <code><b>DSDSHTGN</b></code>, <code><b>DSDBOPN</b></code>, <code><b>DSDBCLS</b></code>, <code><b>DSDBLOAD</b></code>, <code><b>DSPLASMA</b></code>, <code><b>DSBFG</b></code>, <code><b>DSSAWUP</b></code>, <code><b>DSSAWIDL</b></code>, <code><b>DSSAWFUL</b></code>, <code><b>DSSAWHIT</b></code>, <code><b>DSRLAUNC</b></code>, <code><b>DSRXPLOD</b></code>, <code><b>DSFIRSHT</b></code>, <code><b>DSFIRXPL</b></code>, <code><b>DSPSTART</b></code>, <code><b>DSPSTOP</b></code>, <code><b>DSDOROPN</b></code>, <code><b>DSDORCLS</b></code>, <code><b>DSSTNMOV</b></code>, <code><b>DSSWTCHN</b></code>, <code><b>DSSWTCHX</b></code>, <code><b>DSPLPAIN</b></code>, <code><b>DSDMPAIN</b></code>, <code><b>DSPOPAIN</b></code>, <code><b>DSVIPAIN</b></code>, <code><b>DSMNPAIN</b></code>, <code><b>DSPEPAIN</b></code>, <code><b>DSSLOP</b></code>, <code><b>DSITEMUP</b></code>, <code><b>DSWPNUP</b></code>, <code><b>DSOOF</b></code>, <code><b>DSTELEPT</b></code>, <code><b>DSPOSIT1</b></code>, <code><b>DSPOSIT2</b></code>, <code><b>DSPOSIT3</b></code>, <code><b>DSBGSIT1</b></code>, <code><b>DSBGSIT2</b></code>, <code><b>DSSGTSIT</b></code>, <code><b>DSCACSIT</b></code>, <code><b>DSBRSSIT</b></code>, <code><b>DSCYBSIT</b></code>, <code><b>DSSPISIT</b></code>, <code><b>DSBSPSIT</b></code>, <code><b>DSKNTSIT</b></code>, <code><b>DSVILSIT</b></code>, <code><b>DSMANSIT</b></code>, <code><b>DSPESIT</b></code>, <code><b>DSSKLATK</b></code>, <code><b>DSSGTATK</b></code>, <code><b>DSSKEPCH</b></code>, <code><b>DSVILATK</b></code>, <code><b>DSCLAW</b></code>, <code><b>DSSKESWG</b></code>, <code><b>DSPLDETH</b></code>, <code><b>DSPDIEHI</b></code>, <code><b>DSPODTH1</b></code>, <code><b>DSPODTH2</b></code>, <code><b>DSPODTH3</b></code>, <code><b>DSBGDTH1</b></code>, <code><b>DSBGDTH2</b></code>, <code><b>DSSGTDTH</b></code>, <code><b>DSCACDTH</b></code>, <code><b>DSSKLDTH</b></code>, <code><b>DSBRSDTH</b></code>, <code><b>DSCYBDTH</b></code>, <code><b>DSSPIDTH</b></code>, <code><b>DSBSPDTH</b></code>, <code><b>DSVILDTH</b></code>, <code><b>DSKNTDTH</b></code>, <code><b>DSPEDTH</b></code>, <code><b>DSSKEDTH</b></code>, <code><b>DSPOSACT</b></code>, <code><b>DSBGACT</b></code>, <code><b>DSDMACT</b></code>, <code><b>DSBSPACT</b></code>, <code><b>DSBSPWLK</b></code>, <code><b>DSVILACT</b></code>, <code><b>DSNOWAY</b></code>, <code><b>DSBAREXP</b></code>, <code><b>DSPUNCH</b></code>, <code><b>DSHOOF</b></code>, <code><b>DSMETAL</b></code>, <code><b>DSCHGUN</b></code>, <code><b>DSTINK</b></code>, <code><b>DSBDOPN</b></code>, <code><b>DSBDCLS</b></code>, <code><b>DSITMBK</b></code>, <code><b>DSFLAME</b></code>, <code><b>DSFLAMST</b></code>, <code><b>DSGETPOW</b></code>, <code><b>DSBOSPIT</b></code>, <code><b>DSBOSCUB</b></code>, <code><b>DSBOSSIT</b></code>, <code><b>DSBOSPN</b></code>, <code><b>DSBOSDTH</b></code>, <code><b>DSMANATK</b></code>, <code><b>DSMANDTH</b></code>, <code><b>DSSSSIT</b></code>, <code><b>DSSSDTH</b></code>, <code><b>DSKEENPN</b></code>, <code><b>DSKEENDT</b></code>, <code><b>DSSKEACT</b></code>, <code><b>DSSKESIT</b></code>, <code><b>DSSKEATK</b></code>, <code><b>DSRADIO</b></code>, <code><b>DSDGSIT</b></code>, <code><b>DSDGATK</b></code>, <code><b>DSDGACT</b></code>, <code><b>DSDGDTH</b></code>, <code><b>DSDGPAIN</b></code>, <code><b>DSSECRET</b></code> |

<br>

<i><a name="MUSIC"></a>[music](#MUSIC)</i> |
---------------------------------- |
<code><b>D_E1M1</b></code>, <code><b>D_E1M2</b></code>, <code><b>D_E1M3</b></code>, <code><b>D_E1M4</b></code>, <code><b>D_E1M5</b></code>, <code><b>D_E1M6</b></code>, <code><b>D_E1M7</b></code>, <code><b>D_E1M8</b></code>, <code><b>D_E1M9</b></code>, <code><b>D_E2M1</b></code>, <code><b>D_E2M2</b></code>, <code><b>D_E2M3</b></code>, <code><b>D_E2M4</b></code>, <code><b>D_E2M5</b></code>, <code><b>D_E2M6</b></code>, <code><b>D_E2M7</b></code>, <code><b>D_E2M8</b></code>, <code><b>D_E2M9</b></code>, <code><b>D_E3M1</b></code>, <code><b>D_E3M2</b></code>, <code><b>D_E3M3</b></code>, <code><b>D_E3M4</b></code>, <code><b>D_E3M5</b></code>, <code><b>D_E3M6</b></code>, <code><b>D_E3M7</b></code>, <code><b>D_E3M8</b></code>, <code><b>D_E3M9</b></code>, <code><b>D_INTER</b></code>, <code><b>D_INTRO</b></code>, <code><b>D_BUNNY</b></code>, <code><b>D_VICTOR</b></code>, <code><b>D_INTROA</b></code>, <code><b>D_RUNNIN</b></code>, <code><b>D_STALKS</b></code>, <code><b>D_COUNTD</b></code>, <code><b>D_BETWEE</b></code>, <code><b>D_DOOM</b></code>, <code><b>D_THE_DA</b></code>, <code><b>D_SHAWN</b></code>, <code><b>D_DDTBLU</b></code>, <code><b>D_IN_CIT</b></code>, <code><b>D_DEAD</b></code>, <code><b>D_STLKS2</b></code>, <code><b>D_THEDA2</b></code>, <code><b>D_DOOM2</b></code>, <code><b>D_DDTBL2</b></code>, <code><b>D_RUNNI2</b></code>, <code><b>D_DEAD2</b></code>, <code><b>D_STLKS3</b></code>, <code><b>D_ROMERO</b></code>, <code><b>D_SHAWN2</b></code>, <code><b>D_MESSAG</b></code>, <code><b>D_COUNT2</b></code>, <code><b>D_DDTBL3</b></code>, <code><b>D_AMPIE</b></code>, <code><b>D_THEDA3</b></code>, <code><b>D_ADRIAN</b></code>, <code><b>D_MESSG2</b></code>, <code><b>D_ROMER2</b></code>, <code><b>D_TENSE</b></code>, <code><b>D_SHAWN3</b></code>, <code><b>D_OPENIN</b></code>, <code><b>D_EVIL</b></code>, <code><b>D_ULTIMA</b></code>, <code><b>D_READ_M</b></code>, <code><b>D_DM2TTL</b></code>, <code><b>D_DM2INT</b></code> |

<br>
<br>

![](https://2.bp.blogspot.com/-XteUcXkdkeo/V8liVumKBDI/AAAAAAAAFpQ/IRjmy2lC4xg237BDenWuNf25xtL9I1I_gCLcB/s1600/bigdivider.png)

<a name="1"></a><sup>1</sup>Not all [<i>actions</i>](#ACTION) can be bound to all [<i>controls</i>](#CONTROL).<br>
<a name="2"></a><sup>2</sup>Using this CCMD won’t be effective until the next map.<br>
<a name="3"></a><sup>3</sup>Changes to any [CVARs](https://github.com/bradharding/doomretro/wiki/CONSOLE-VARIABLES) aren’t saved to `doomretro.cfg` while vanilla mode is enabled.
