In an attempt to keep *DOOM RETRO’s* interface clean and simple, and consistent with the original version of *DOOM*, *DOOM RETRO* does not contain any additional menus by which to change settings. These settings are instead saved in a text file called `doomretro.cfg`. This file can be found in the same folder as `doomretro.exe`.
<br>
<br>
#### doomretro.cfg
Setting              |                                   |Description
---------------------|-----------------------------------|--------------------------------------------------
`alwaysrun`          |`false`                            |Toggles the “always run” feature on/off. Press the <kbd>CAPSLOCK</kbd> key during a game to change. It is `false` by default.
`bloodsplats`        |`unlimited`                        |The number of blood splats that can appear in a map. It is `unlimited` by default.
`brightmaps`         |`true`                             |Toggles the “brightmaps” feature on/off, where parts of wall textures are fullbright regardless of adjacent lighting. It is `true` by default.
`corpses`            |`mirror<br>|slide<br>|smearblood<br>|moreblood`|Any combination of the following flags separated by a pipe:<br>`mirror` = Corpses are randomly mirrored.<br>`slide` = Corpses react to splash damage from rockets and barrel explosions, and slide along the ground.<br>`smearblood` = Corpses smear blood splats as they slide along the ground.<br>`moreblood` = A pool of blood splats are spawned around decorative corpses when a map starts. All flags are used by default.
`dclick_use`         |`false`                            |Toggles the ability to double-click `mouse_forward` or `mouse_strafe` to use. It is `false` by default.
`episode`            |`"Knee-Deep in the Dead"`          |The last episode to be selected in the menu.
`expansion`          |`"Hell on Earth"`                  |The last expansion to be selected in the menu.
`footclip`           |`true`                             |Toggles the “footclip” feature on/off, where the bottom of most things are clipped, and the player’s view is lowered, when standing in liquid. It is `true` by default.
`fullscreen`         |`true`                             |Toggles between fullscreen and windowed mode. Press <kbd>ALT</kbd> + <kbd>ENTER</kbd> during a game to change.
`gamepad_automap`    |`back`                             |The button on a gamepad to toggle the automap. It is `back` by default.
`gamepad_fire`       |`righttrigger`                     |The button on a gamepad to fire on a gamepad. It is `righttrigger` by default.
`gamepad_lefthanded` |`false`                            |Swaps the behavior of the gamepad’s left and right thumbsticks. It is `false` by default.
`gamepad_menu`       |`start`                            |The button on a gamepad to toggle the menu. It is `start` by default.
`gamepad_prevweapon` |`Y`                                |The button on a gamepad to select the previous weapon. It is `Y` by default.
`gamepad_nextweapon` |`B`                                |The button on a gamepad to select the next weapon. It is `B` by default.
`gamepad_sensitivity`|`16`                               |The sensitivity of the gamepad’s right thumbstick when turning. A value between `0` (which disables movement with the gamepad completely) and `128`, it is `16` by default. Move the “GAMEPAD SENSITIVITY” slider in the Options menu during a game while using a gamepad to change it.
`gamepad_speed`      |`lefttrigger`                      |The button on a gamepad to hold down when moving forward to run. It is `lefttrigger` by default.
`gamepad_use`        |`A`                                |The button on a gamepad to use. It is `A` by default.
`gamepad_vibrate`    |`true`                             |Toggles whether XInput-compatible gamepads vibrate when the player is hit, or fires a weapon. It is `true` by default.
`gamepad_weapon1`    |`none`                             |The button on a gamepad to switch to the fist/chainsaw. It is `none` by default.
`gamepad_weapon2`    |`none`                             |The button on a gamepad to switch to the pistol. It is `none` by default.
`gamepad_weapon3`    |`none`                             |The button on a gamepad to switch to the shotgun/super shotgun. It is `none` by default.
`gamepad_weapon4`    |`none`                             |The button on a gamepad to chaingun to the pistol. It is `none` by default.
`gamepad_weapon5`    |`none`                             |The button on a gamepad to rocket launcher to the pistol. It is `none` by default.
`gamepad_weapon6`    |`none`                             |The button on a gamepad to switch to the plasma rifle. It is `none` by default.
`gamepad_weapon7`    |`none`                             |The button on a gamepad to switch to the BFG 9000. It is `none` by default.
`gamma`              |`0.75`                             |The gamma correction level. Press <kbd>F11</kbd> (or <kbd>SHIFT</kbd> + <kbd>F11</kbd>) during a game to change. It is `0.75` by default.
`graphicdetail`      |`high`                             |The graphic detail level. Toggle the “GRAPHIC DETAIL” option in the Options menu during a game to change it. It is `high` by default.
`grid`               |`false`                            |Toggles the grid on/off in the automap. Press the <kbd>G</kbd> key in the automap during a game to change it. It is `false` by default.
`homindicator`       |`false`                            |Toggles the HOM (“hall of mirrors”) indicator on/off. It is `false` by default.
`hud`                |`true`                             |Toggles the HUD (“heads up display”) in widescreen mode on/off. Press the <kbd>+</kbd> key during a game to switch to widescreen mode, and while in widescreen mode, press the <kbd>+</kbd> and <kbd>–</kbd> keys to toggle the HUD.
`iwadfolder`         |`"."`                              |The folder where an IWAD file was last opened.
`key_down`           |`down`                             |The key to move backward. It is `down` by default.
`key_down2`          |`'s'`                              |A second key to move backward. It is `'s'` by default.
`key_fire`           |`ctrl`                             |The key to fire. It is `ctrl` by default.
`key_left`           |`left`                             |The key to turn to the left. It is `left` by default.
`key_prevweapon`     |`none`                             |The key to select the previous weapon. It is `none` by default.
`key_nextweapon`     |`none`                             |The key to select the next weapon. It is `none` by default.
`key_right`          |`right`                            |The key to turn to the right. It is `right` by default.
`key_speed`          |`shift`                            |The key to hold down when moving forward to run. It is `shift` by default.
`key_strafe`         |`alt`                              |The key to hold down when turning to strafe instead. It is `alt` by default.
`key_strafeleft`     |`'a'`                              |The key to strafe to the left. It is `'a'` by default.
`key_straferight`    |`'d'`                              |The key to strafe to the right. It is `'d'` by default.
`key_up`             |`up`                               |The key to move forward. It is `up` by default.
`key_up2`            |`'w'`                              |A second key to move forward. It is `'w'` by default.
`key_use`            |`space`                            |The key to use. It is `space` by default.
`messages`           |`false`                            |Toggles the display of player messages on/off. Toggle the “MESSAGES” option in the Options menu during a game to change it. It is `false` by default.
`mirrorweapons`      |`false`                            |Toggles weapons dropped by monsters being randomly mirrored on/off. It is `false` by default.
`mouse_acceleration` |`2.00`                             |The amount of mouse acceleration. It is `2.00` by default.
`mouse_fire`         |`left`                             |The button on a mouse to fire. It is `left` by default.
`mouse_forward`      |`none`                             |The button on a mouse to move forward. It is `none` by default.
`mouse_prevweapon`   |`wheelup`                          |The button on a mouse to select the previous weapon. It is `none` by default.
`mouse_nextweapon`   |`wheeldown`                        |The button on a mouse to select the next weapon. It is `none` by default.
`mouse_sensitivity`  |`16`                               |The sensitivity of the mouse’s movement when turning. A value between `0` (which disables movement with the mouse completely) and `128`, it is `16` by default. Move the “MOUSE SENSITIVITY” slider in the Options menu during a game while not using a gamepad to change it.
`mouse_strafe`       |`none`                             |The button on a mouse when moving to strafe. It is `none` by default.
`mouse_threshold`    |`10`                               |The mouse’s threshold. It is `10` by default.
`mouse_use`          |`none`                             |The button on a mouse to use. It is `none` by default.
`music_volume`       |`15`                               |The music volume. A value between `0` and `15`, it is `15` by default. Move the “MUSIC VOLUME” slider in the Sound Volume menu during a game to change it.
`novert`             |`true`                             |Toggles whether vertical movement of the mouse will move the player forward and backward or not. It is `true` by default.
`pixelwidth`         |`2`                                |The width of the pixels when `graphicdetail` is set to `low`. It is `2` by default.
`pixelheight`        |`2`                                |The height of the pixels when `graphicdetail` is set to `low`. It is `2` by default.
`playerbob`          |`75%`                              |The amount of player bob. A value between `0%` and `100%`, it is `75%` by default.
`rotate`             |`true`                             |Toggles “rotate mode” on/off in the automap. Press the <kbd>R</kbd> key in the automap during a game to change it. It is `true` by default.
`runcount`           |`0`                                |The number of times _DOOM RETRO_ is run. An introductory message is displayed when it is set to `0`.
`saturation`         |`0.75`                             |The amount of color saturation. A value between `0.00` (grayscale) and `1.00` (full color), it is `0.75`.
`savegame`           |`0`                                |The last savegame slot to be selected in the menu.
`screensize`         |`7`                                |The size of the screen. A value between `0` and `8`, it is `7` by default. Press the <kbd>+</kbd> and <kbd>–</kbd> keys during a game to change it.
`screenwidth`        |`desktop`                          |The width of the screen resolution to use when starting _DOOM RETRO_. When set to `desktop` (the default), the desktop’s screen resolution is used.
`screenheight`       |`desktop`                          |The height of the screen resolution to use when starting _DOOM RETRO_. When set to `desktop` (the default), the desktop’s screen resolution is used.
`sfx_volume`         |`15`                               |The SFX volume. A value between `0` and `15`, it is `15` by default. Move the “SFX VOLUME” slider in the Sound Volume menu during a game to change it.
`shadows`            |`true`                             |Toggles the display of shadows underneath most things in a map on/off. It is `true` by default.
`skilllevel`         |`"Hurt me plenty."`                |The last skill level to be selected in the menu.
`smoketrails`        |`true`                             |Toggles the display of smoke trails following the rockets of the player and Cyberdemons.  It is `true` by default.
`snd_maxslicetime_ms`|`120`                              |The maximum slice time in milliseconds. It is `120` by default.
`timidity_cfg_path`  |`""`                               |The path of Timidity’s configuration file. It is `""` by default.
`translucency`       |`true`                             |Toggles the use of translucency. It is `true` by default.
`version`            |`"1.6"`                            |The current version of _DOOM RETRO_.
`videodriver`        |`"directx"`                        |The video driver. It is `directx` by default. If initialization of video fails using `directx` at startup, the `windib` video driver is tried instead, and vice versa.
`widescreen`         |`false`                            |Toggles whether widescreen mode is on/off. Press the <kbd>+</kbd> and <kbd>–</kbd> keys during a game to change to/from widescreen mode.
`windowposition`     |`""`                               |The position of the window in windowed mode. The default is `""` by default, and the window is centered on the screen.
`windowwidth`        |`640`                              |The width of the window in windowed mode. It is `640` by default.
`windowheight`       |`480`                              |The height of the window in windowed mode. It is `480` by default.
