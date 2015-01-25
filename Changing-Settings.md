In an attempt to keep *DOOM RETRO’s* menu clean and simple, and consistent with the original version of *DOOM*, *DOOM RETRO* does not contain any additional menus by which to change settings. These settings are instead saved in a text file called `doomretro.cfg`. This file can be found in the same folder as `doomretro.exe`.

Setting              |Default                               |Description
---------------------|--------------------------------------|--------------------------------------------------
`alwaysrun`<sup>[1](#1)</sup>          |`off`                               |Toggles “always run” on/off. Press the <kbd>CAPSLOCK</kbd> key during a game to change.
`animatedliquid`     |`on`                                  |Toggles whether liquid sectors, and the objects that are on them, animate vertically.
`bloodsplats`        |`unlimited`                           |The number of blood splats that can appear in a map.
`brightmaps`         |`on`                                |Toggles “brightmaps” on/off, where parts of wall textures are fully lit regardless of adjacent lighting.
`centerweapon`       |`on`                                |Toggles whether the player’s weapon is centered horizontally when fired.
`corpses`            |`mirror`<br>`|slide`<br>`|smearblood`<br>`|moreblood`|Any combination of the following flags separated by pipes:<br>`mirror` = Corpses are randomly mirrored.<br>`slide` = Corpses react to splash damage from rockets and barrel explosions, sliding along the ground.<br>`smearblood` = Corpses smear blood splats as they slide along the ground.<br>`moreblood` = A pool of blood splats are spawned around decorative corpses when a map starts.
`dclick_use`         |`off`                               |Toggles the ability to double-click the mouse buttons set by `mouse_forward` or `mouse_strafe` to operate doors and switches.
`episode`<sup>[1](#1)</sup>            |`"Knee-Deep in the Dead"`             |The last episode to be selected in the menu.
`expansion`<sup>[1](#1)</sup>          |`"Hell on Earth"`                     |The last expansion to be selected in the menu.
`floatbob`           |`on`                                |Toggles whether floating powerups bob up and down or not.
`footclip`           |`on`                                |Toggles the “footclip” feature on/off, where the bottom of most things are clipped, and the player’s view is lowered, when standing in liquid.
`fullscreen`<sup>[1](#1)</sup>         |`on`                                |Toggles between fullscreen and windowed mode. Press <kbd>ALT</kbd> + <kbd>ENTER</kbd> during a game to change.
`gamepad_automap`    |`back`<sup>[2](#2)</sup>                                |The button on a gamepad to toggle the automap.
`gamepad_automap_clearmark`    |`—`<sup>[2](#2)</sup>                                   |The button on a gamepad to clear mark(s) in the automap.
`gamepad_automap_followmode`    |`—`<sup>[2](#2)</sup>                                   |The button on a gamepad to toggle follow mode in the automap.
`gamepad_automap_grid`    |`—`<sup>[2](#2)</sup>                                   |The button on a gamepad to toggle the grid in the automap.
`gamepad_automap_mark`    |`—`<sup>[2](#2)</sup>                                   |The button on a gamepad to add a mark in the automap.
`gamepad_automap_maxzoom`    |`—`<sup>[2](#2)</sup>                                   |The button on a gamepad to zoom to the maximum in the automap.
`gamepad_automap_rotatemode`    |`—`<sup>[2](#2)</sup>                                   |The button on a gamepad to toggle rotate mode in the automap.
`gamepad_automap_zoomin`    |`—`<sup>[2](#2)</sup>                                   |The button on a gamepad to zoom in in the automap.
`gamepad_automap_zoomout`    |`—`<sup>[2](#2)</sup>                                   |The button on a gamepad to zoom out in the automap.
`gamepad_fire`       |`righttrigger`<sup>[2](#2)</sup>                        |The button on a gamepad to fire on a gamepad.
`gamepad_leftdeadzone` |`24%`                               |The amount of “dead zone” of the gamepad’s left thumbstick.
`gamepad_rightdeadzone` |`26.5%`                               |The amount of “dead zone” of the gamepad’s left thumbstick.
`gamepad_lefthanded` |`off`                               |Swaps the behavior of the gamepad’s left and right thumbsticks.
`gamepad_menu`       |`start`<sup>[2](#2)</sup>                               |The button on a gamepad to toggle the menu.
`gamepad_prevweapon` |`Y`<sup>[2](#2)</sup>                                   |The button on a gamepad to select the previous weapon.
`gamepad_nextweapon` |`B`<sup>[2](#2)</sup>                                   |The button on a gamepad to select the next weapon.
`gamepad_sensitivity`<sup>[1](#1)</sup>|`32`                                  |The sensitivity of the gamepad’s right thumbstick when turning. It is a value between `0` (which disables movement with the gamepad completely) and `128`. Move the “GAMEPAD SENSITIVITY” slider in the Options menu during a game while using a gamepad to change it.
`gamepad_speed`      |`lefttrigger`<sup>[2](#2)</sup>                         |The button on a gamepad to hold down when moving forward to run.
`gamepad_use`        |`A`<sup>[2](#2)</sup>                                   |The button on a gamepad to operate doors and switches.
`gamepad_vibrate`    |`on`                                |Toggles whether XInput-compatible gamepads vibrate when the player is hit, or fires a weapon.
`gamepad_weapon1`    |`—`<sup>[2](#2)</sup>                                |The button on a gamepad to switch to the fist/chainsaw.
`gamepad_weapon2`    |`—`<sup>[2](#2)</sup>                                |The button on a gamepad to switch to the pistol.
`gamepad_weapon3`    |`—`<sup>[2](#2)</sup>                                |The button on a gamepad to switch to the shotgun/super shotgun.
`gamepad_weapon4`    |`—`<sup>[2](#2)</sup>                                |The button on a gamepad to chaingun to the pistol.
`gamepad_weapon5`    |`—`<sup>[2](#2)</sup>                                |The button on a gamepad to rocket launcher to the pistol.
`gamepad_weapon6`    |`—`<sup>[2](#2)</sup>                                |The button on a gamepad to switch to the plasma rifle.
`gamepad_weapon7`    |`—`<sup>[2](#2)</sup>                                |The button on a gamepad to switch to the BFG 9000.
`gammacorrectionlevel`<sup>[1](#1)</sup>              |`0.75`                                |The gamma correction level. Press <kbd>F11</kbd> during a game to increase the level (or <kbd>SHIFT</kbd> + <kbd>F11</kbd> to decrease it).
`graphicdetail`<sup>[1](#1)</sup>      |`high`                                |The graphic detail level. Toggle the “GRAPHIC DETAIL” option in the Options menu during a game to change it.
`grid`<sup>[1](#1)</sup>               |`off`                               |Toggles the grid on/off in the automap. Press the <kbd>G</kbd> key in the automap during a game to change it.
`homindicator`       |`off`                               |Toggles the HOM (“hall of mirrors”) indicator on/off.
`hud`<sup>[1](#1)</sup>                |`on`                                |Toggles the HUD (“heads up display”) in widescreen mode on/off. Press the <kbd>+</kbd> key during a game to switch to widescreen mode, and while in widescreen mode, press the <kbd>+</kbd> and <kbd>–</kbd> keys to toggle the HUD.
`iwadfolder`<sup>[1](#1)</sup>         |`"."`                                 |The folder where an IWAD file was last opened.
`key_automap`    |`tab`                                   |The key to clear mark(s) in the automap.
`key_automap_clearmark`    |`'c'`                                   |The key to clear mark(s) in the automap.
`key_automap_followmode`    |`'f'`                                   |The key to toggle follow mode in the automap.
`key_automap_grid`    |`'g'`                                   |The key to toggle the grid in the automap.
`key_automap_mark`    |`'m'`                                   |The key to add a mark in the automap.
`key_automap_maxzoom`    |`'0'`                                   |The key to zoom to the maximum in the automap.
`key_automap_rotatemode`    |`'r'`                                   |The key to toggle rotate mode in the automap.
`key_automap_zoomin`    |`'+'`                                   |The key to zoom in in the automap.
`key_automap_zoomout`    |`'—'`                                   |The key to zoom out in the automap.
`key_down`           |`down`                                |The key to move backward.
`key_down2`          |`'s'`                                 |A second key to move backward.
`key_fire`           |`ctrl`                                |The key to fire.
`key_left`           |`left`                                |The key to turn to the left.
`key_prevweapon`     |`—`                                |The key to select the previous weapon.
`key_nextweapon`     |`—`                                |The key to select the next weapon.
`key_right`          |`right`                               |The key to turn to the right.
`key_speed`          |`shift`                               |The key to hold down when moving forward to run.
`key_strafe`         |`alt`                                 |The key to hold down when turning to strafe instead.
`key_strafeleft`     |`'a'`                                 |The key to strafe to the left.
`key_strafeleft2`    |`','`                                 |A second key to strafe to the left.
`key_straferight`    |`'d'`                                 |The key to strafe to the right.
`key_straferight2`   |`'.'`                                 |A second key to strafe to the right.
`key_up`             |`up`                                  |The key to move forward.
`key_up2`            |`'w'`                                 |A second key to move forward.
`key_use`            |`space`                               |The key to operate doors and switches.
`key_weapon1`        |`1`                                   |The key to switch to the fist/chainsaw.
`key_weapon2`        |`2`                                   |The key to switch to the pistol.
`key_weapon3`        |`3`                                   |The key to switch to the shotgun/super shotgun.
`key_weapon4`        |`4`                                   |The key to switch to the chaingun.
`key_weapon5`        |`5`                                   |The key to switch to the rocket launcher.
`key_weapon6`        |`6`                                   |The key to switch to the plasma rifle.
`key_weapon7`        |`7`                                   |The key to switch to the BFG 9000.
`mapfixes`           |`linedefs`<br>`|sectors`<br>`|things`<br>`|vertexes`|Toggles map-specific fixes by type.
`messages`<sup>[1](#1)</sup>           |`off`                               |Toggles the display of player messages on/off. Toggle the “MESSAGES” option in the Options menu during a game to change it.
`mirrorweapons`      |`off`                               |Toggles weapons dropped by monsters being randomly mirrored on/off.
`mouse_acceleration` |`2.00`                                |The amount of mouse acceleration when turning.
`mouse_fire`         |`left`                                |The button on a mouse to fire.
`mouse_forward`      |`—`                                |The button on a mouse to move forward.
`mouse_prevweapon`   |`wheelup`                             |The button on a mouse to select the previous weapon.
`mouse_nextweapon`   |`wheeldown`                           |The button on a mouse to select the next weapon.
`mouse_sensitivity`<sup>[1](#1)</sup>  |`16`                                  |The sensitivity of the mouse’s movement when turning. It is a value between `0` (which disables movement with the mouse completely) and `128`. Move the “MOUSE SENSITIVITY” slider in the Options menu during a game while not using a gamepad to change it.
`mouse_strafe`       |`—`                                |The button on a mouse when moving to strafe.
`mouse_threshold`    |`10`                                  |The mouse’s acceleration threshold.
`mouse_use`          |`—`                                |The button on a mouse to operate doors and switches.
`musicvolume`<sup>[1](#1)</sup>       |`100%`                                  |The music volume. It is a value between `0%` and `100%`. Move the “MUSIC VOLUME” slider in the Sound Volume menu during a game to change it.
`novert`             |`on`                                |Toggles whether vertical movement of the mouse will move the player forward and backward or not.
`pixelwidth`         |`2`                                   |The width of the pixels when `graphicdetail` is set to `low`.
`pixelheight`        |`2`                                   |The height of the pixels when `graphicdetail` is set to `low`.
`playerbob`          |`75%`                                 |The amount of player bob. It is a value between `0%` and `100%`.
`rotatemode`<sup>[1](#1)</sup>             |`on`                                |Toggles “rotate mode” on/off in the automap. Press the <kbd>R</kbd> key in the automap during a game to change it.
`runcount`<sup>[1](#1)</sup>           |`0`                                   |The number of times _DOOM RETRO_ is run. An introductory message is displayed when it is set to `0`.
`saturation`         |`1.00`                                |The amount of color saturation. It is value between `0.00` (grayscale) and `1.00` (full color).
`savegame`           |`0`                                   |The last savegame slot to be selected in the menu.
`screensize`<sup>[1](#1)</sup>         |`7`                                   |The size of the screen. It is a value between `0` and `8`. Press the <kbd>+</kbd> and <kbd>–</kbd> keys during a game to change it.
`screenwidth`        |`desktop`                             |The width of the screen resolution to use when starting _DOOM RETRO_. When set to the default, the desktop’s screen resolution is used.
`screenheight`       |`desktop`                             |The height of the screen resolution to use when starting _DOOM RETRO_. When set to the default, the desktop’s screen resolution is used.
`sfxvolume`<sup>[1](#1)</sup>         |`100%`                                  |The SFX volume. It is a value between `0%` and `100%`. Move the “SFX VOLUME” slider in the Sound Volume menu during a game to change it.
`shadows`            |`on`                                |Toggles the display of shadows underneath most things in a map on/off.
`skilllevel`<sup>[1](#1)</sup>         |`"Hurt me plenty."`                   |The last skill level to be selected in the menu.
`smoketrails`            |`player`<br>`|revenant2`<br>`|cyberdemon`|Any combination of the following flags separated by pipes:<br>`player` = Rockets fired by the player have smoke trails.<br>`revenant1` = Non-homing rockets fired by Revenants have smoke trails.<br>`revenant2` = Homing rockets fired by Revenants have smoke trails.<br>`cyberdemon` = Rockets fired by Cyberdemons have smoke trails.
`snd_maxslicetime_ms`|`28`                                  |The maximum slice time in milliseconds.
`timidity_cfg_path`  |`""`                                  |The path of [Timidity’s](http://ieee.uwaterloo.ca/sca/www.cgs.fi/tt/timidity/) configuration file.
`translucency`       |`on`                                |Toggles the use of translucency.
`version`<sup>[3](#3)</sup>            |`"1.6.5"`                             |The current version of _DOOM RETRO_.
`videodriver`        |`"directx"`                           |The video driver. If the initialization of video fails using `"directx"` at startup, the `"windib"` video driver is tried instead, and vice versa.
`widescreen`<sup>[1](#1)</sup>         |`off`                               |Toggles whether widescreen mode is on/off. Press the <kbd>+</kbd> and <kbd>–</kbd> keys during a game to change to/from widescreen mode.
`windowposition` <sup>[1](#1)</sup>     |`""`                                  |The position of the window in windowed mode. When set to the default, the window is centered on the screen.
`windowwidth`<sup>[1](#1)</sup>        |`640`                                 |The width of the window in windowed mode. Resize the window by clicking and dragging its edges when the menu is open.
`windowheight`<sup>[1](#1)</sup>       |`480`                                 |The height of the window in windowed mode. Resize the window by clicking and dragging its edges when the menu is open.

<br>
<br>
---
<a name="1"></a><sup>1</sup>This setting should not be directly edited in `doomretro.cfg`. It is a setting for something that can be changed during a game.<br>
<a name="2"></a><sup>2</sup>The possible values are `—`, `dpadup`, `dpaddown`, `dpadleft`, `dpadright`, `start`, `back`, `leftthumb`, `rightthumb`, `leftshoulder`, `rightshoulder`, `lefttrigger`, `righttrigger`, `A`, `B`, `X` and `Y`.<br>
<a name="3"></a><sup>3</sup>This setting should not be directly edited in `doomretro.cfg`. It is read-only.