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
<b>9.</b> | <code><b>exec</b> <i>filename</i></code> | Executes a series of commands stored in a file.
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
<code><b>0</b></code> to <code><b>9</b></code>, <code><b>a</b></code> to <code><b>z</b></code>, <code><b>-</b></code>, <code><b>+</b></code>, <code><b>=</b></code>, <code><b>backspace</b></code>, <code><b>tab</b></code>, <code><b>[</b></code>, <code><b>enter</b></code>, <code><b>]</b></code>, <code><b>ctrl</b></code>, <code><b>;</b></code>, <code><b>'</b></code>, <code><b>shift</b></code>, <code><b>capslock</b></code>, <code><b>&#92;</b></code>, <code><b>,</b></code>, <code><b>.</b></code>, <code><b>/</b></code>, <code><b>alt</b></code>, <code><b>space</b></code>, <code><b>scrolllock</b></code>, <code><b>printscreen</b></code>, <code><b>home</b></code>, <code><b>up</b></code>, <code><b>pageup</b></code>, <code><b>left</b></code>, <code><b>right</b></code>, <code><b>end</b></code>, <code><b>down</b></code>, <code><b>pagedown</b></code>, <code><b>insert</b></code>, <code><b>delete</b></code>, <code><b>escape</b></code> |
<code><b>mouse1</b></code> to <code><b>mouse8</b></code>, <code><b>wheelup</b></code>, <code><b>wheeldown</b></code> |
<code><b>dpadup</b></code>, <code><b>dpaddown</b></code>, <code><b>dpadleft</b></code>, <code><b>dpadright</b></code>, <code><b>start</b></code>, <code><b>back</b></code>, <code><b>leftthumb</b></code>, <code><b>rightthumb</b></code>, <code><b>leftshoulder</b></code>, <code><b>rightshoulder</b></code>, <code><b>lefttrigger</b></code>, <code><b>righttrigger</b></code>, <code><b>gamepad1</b></code> to <code><b>gamepad4</b></code> |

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
<code><b>dspistol</b></code>, <code><b>dsshotgn</b></code>, <code><b>dssgcock</b></code>, <code><b>dsdshtgn</b></code>, <code><b>dsdbopn</b></code>, <code><b>dsdbcls</b></code>, <code><b>dsdbload</b></code>, <code><b>dsplasma</b></code>, <code><b>dsbfg</b></code>, <code><b>dssawup</b></code>, <code><b>dssawidl</b></code>, <code><b>dssawful</b></code>, <code><b>dssawhit</b></code>, <code><b>dsrlaunc</b></code>, <code><b>dsrxplod</b></code>, <code><b>dsfirsht</b></code>, <code><b>dsfirxpl</b></code>, <code><b>dspstart</b></code>, <code><b>dspstop</b></code>, <code><b>dsdoropn</b></code>, <code><b>dsdorcls</b></code>, <code><b>dsstnmov</b></code>, <code><b>dsswtchn</b></code>, <code><b>dsswtchx</b></code>, <code><b>dsplpain</b></code>, <code><b>dsdmpain</b></code>, <code><b>dspopain</b></code>, <code><b>dsvipain</b></code>, <code><b>dsmnpain</b></code>, <code><b>dspepain</b></code>, <code><b>dsslop</b></code>, <code><b>dsitemup</b></code>, <code><b>dswpnup</b></code>, <code><b>dsoof</b></code>, <code><b>dstelept</b></code>, <code><b>dsposit1</b></code>, <code><b>dsposit2</b></code>, <code><b>dsposit3</b></code>, <code><b>dsbgsit1</b></code>, <code><b>dsbgsit2</b></code>, <code><b>dssgtsit</b></code>, <code><b>dscacsit</b></code>, <code><b>dsbrssit</b></code>, <code><b>dscybsit</b></code>, <code><b>dsspisit</b></code>, <code><b>dsbspsit</b></code>, <code><b>dskntsit</b></code>, <code><b>dsvilsit</b></code>, <code><b>dsmansit</b></code>, <code><b>dspesit</b></code>, <code><b>dssklatk</b></code>, <code><b>dssgtatk</b></code>, <code><b>dsskepch</b></code>, <code><b>dsvilatk</b></code>, <code><b>dsclaw</b></code>, <code><b>dsskeswg</b></code>, <code><b>dspldeth</b></code>, <code><b>dspdiehi</b></code>, <code><b>dspodth1</b></code>, <code><b>dspodth2</b></code>, <code><b>dspodth3</b></code>, <code><b>dsbgdth1</b></code>, <code><b>dsbgdth2</b></code>, <code><b>dssgtdth</b></code>, <code><b>dscacdth</b></code>, <code><b>dsskldth</b></code>, <code><b>dsbrsdth</b></code>, <code><b>dscybdth</b></code>, <code><b>dsspidth</b></code>, <code><b>dsbspdth</b></code>, <code><b>dsvildth</b></code>, <code><b>dskntdth</b></code>, <code><b>dspedth</b></code>, <code><b>dsskedth</b></code>, <code><b>dsposact</b></code>, <code><b>dsbgact</b></code>, <code><b>dsdmact</b></code>, <code><b>dsbspact</b></code>, <code><b>dsbspwlk</b></code>, <code><b>dsvilact</b></code>, <code><b>dsnoway</b></code>, <code><b>dsbarexp</b></code>, <code><b>dspunch</b></code>, <code><b>dshoof</b></code>, <code><b>dsmetal</b></code>, <code><b>dschgun</b></code>, <code><b>dstink</b></code>, <code><b>dsbdopn</b></code>, <code><b>dsbdcls</b></code>, <code><b>dsitmbk</b></code>, <code><b>dsflame</b></code>, <code><b>dsflamst</b></code>, <code><b>dsgetpow</b></code>, <code><b>dsbospit</b></code>, <code><b>dsboscub</b></code>, <code><b>dsbossit</b></code>, <code><b>dsbospn</b></code>, <code><b>dsbosdth</b></code>, <code><b>dsmanatk</b></code>, <code><b>dsmandth</b></code>, <code><b>dssssit</b></code>, <code><b>dsssdth</b></code>, <code><b>dskeenpn</b></code>, <code><b>dskeendt</b></code>, <code><b>dsskeact</b></code>, <code><b>dsskesit</b></code>, <code><b>dsskeatk</b></code>, <code><b>dsradio</b></code>, <code><b>dsdgsit</b></code>, <code><b>dsdgatk</b></code>, <code><b>dsdgact</b></code>, <code><b>dsdgdth</b></code>, <code><b>dsdgpain</b></code>, <code><b>dssecret</b></code> |

<br>

<i><a name="MUSIC"></a>[music](#MUSIC)</i> |
---------------------------------- |
<code><b>d_e1m1</b></code>, <code><b>d_e1m2</b></code>, <code><b>d_e1m3</b></code>, <code><b>d_e1m4</b></code>, <code><b>d_e1m5</b></code>, <code><b>d_e1m6</b></code>, <code><b>d_e1m7</b></code>, <code><b>d_e1m8</b></code>, <code><b>d_e1m9</b></code>, <code><b>d_e2m1</b></code>, <code><b>d_e2m2</b></code>, <code><b>d_e2m3</b></code>, <code><b>d_e2m4</b></code>, <code><b>d_e2m5</b></code>, <code><b>d_e2m6</b></code>, <code><b>d_e2m7</b></code>, <code><b>d_e2m8</b></code>, <code><b>d_e2m9</b></code>, <code><b>d_e3m1</b></code>, <code><b>d_e3m2</b></code>, <code><b>d_e3m3</b></code>, <code><b>d_e3m4</b></code>, <code><b>d_e3m5</b></code>, <code><b>d_e3m6</b></code>, <code><b>d_e3m7</b></code>, <code><b>d_e3m8</b></code>, <code><b>d_e3m9</b></code>, <code><b>d_inter</b></code>, <code><b>d_intro</b></code>, <code><b>d_bunny</b></code>, <code><b>d_victor</b></code>, <code><b>d_introa</b></code>, <code><b>d_runnin</b></code>, <code><b>d_stalks</b></code>, <code><b>d_countd</b></code>, <code><b>d_betwee</b></code>, <code><b>d_doom</b></code>, <code><b>d_the_da</b></code>, <code><b>d_shawn</b></code>, <code><b>d_ddtblu</b></code>, <code><b>d_in_cit</b></code>, <code><b>d_dead</b></code>, <code><b>d_stlks2</b></code>, <code><b>d_theda2</b></code>, <code><b>d_doom2</b></code>, <code><b>d_ddtbl2</b></code>, <code><b>d_runni2</b></code>, <code><b>d_dead2</b></code>, <code><b>d_stlks3</b></code>, <code><b>d_romero</b></code>, <code><b>d_shawn2</b></code>, <code><b>d_messag</b></code>, <code><b>d_count2</b></code>, <code><b>d_ddtbl3</b></code>, <code><b>d_ampie</b></code>, <code><b>d_theda3</b></code>, <code><b>d_adrian</b></code>, <code><b>d_messg2</b></code>, <code><b>d_romer2</b></code>, <code><b>d_tense</b></code>, <code><b>d_shawn3</b></code>, <code><b>d_openin</b></code>, <code><b>d_evil</b></code>, <code><b>d_ultima</b></code>, <code><b>d_read_m</b></code>, <code><b>d_dm2ttl</b></code>, <code><b>d_dm2int</b></code> |

<br>
<br>

![](https://2.bp.blogspot.com/-XteUcXkdkeo/V8liVumKBDI/AAAAAAAAFpQ/IRjmy2lC4xg237BDenWuNf25xtL9I1I_gCLcB/s1600/bigdivider.png)

<a name="1"></a><sup>1</sup>Not all [<i>actions</i>](#ACTION) can be bound to all [<i>controls</i>](#CONTROL).<br>
<a name="2"></a><sup>2</sup>Using this CCMD won’t be effective until the next map.<br>
<a name="3"></a><sup>3</sup>Changes to any [CVARs](https://github.com/bradharding/doomretro/wiki/CONSOLE-VARIABLES) aren’t saved to `doomretro.cfg` while vanilla mode is enabled.
