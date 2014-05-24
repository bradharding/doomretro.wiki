In an attempt to keep *DOOM RETRO’s* interface clean and simple, and consistent with the original version of *DOOM*, *DOOM RETRO* does not contain any additional menus by which to change settings. Those settings are instead saved in a text file called **doomretro.cfg**. This file is stored in the same folder as **doomretro.exe**.
<br>
<br>
#### Configuring the Keyboard

Many keyboard controls may be changed by editing the relevant lines in the **doomretro.cfg** file. Here are the default keyboard settings:
```
key_down                      down
key_down2                     's'
key_fire                      ctrl
key_left                      left
key_nextweapon                none
key_prevweapon                none
key_right                     right
key_speed                     shift
key_strafe                    alt
key_strafeleft                'a'
key_straferight               'd'
key_up                        up
key_up2                       'w'
key_use                       space
```
Replace the values as necessary with any character surrounded by single quotes, or the name of a key (such as **up**, **ctrl** or **space**).
<br>
<br>
#### Configuring a Gamepad

A gamepad may be configured to your liking by editing the relevant lines in the **doomretro.cfg** file. Here are the default gamepad settings:
```
gamepad_automap               back
gamepad_fire                  righttrigger
gamepad_menu                  start
gamepad_nextweapon            b
gamepad_prevweapon            y
gamepad_speed                 lefttrigger
gamepad_use                   a
gamepad_weapon1               none
gamepad_weapon2               none
gamepad_weapon3               none
gamepad_weapon4               none
gamepad_weapon5               none
gamepad_weapon6               none
gamepad_weapon7               none
gamepad_lefthanded            false
gamepad_vibrate               true
```
Other than the last 2 settings (which require values of **true** or **false**), replace the values as necessary with one of these gamepad buttons: **dpadup**, **dpaddown**, **dpadleft**, **dpadright**, **start**, **back**, **leftthumb**, **rightthumb**, **leftshoulder**, **rightshoulder**, **lefttrigger**,  **righttrigger**, **a**, **b**, **x** or **y**.
<br>
<br>
#### Configuring the Display

By default *DOOM RETRO* uses the desktop’s screen resolution. If you experience performance issues while playing, you may benefit by changing the settings **screenwidth** and **screenheight** from their default values (both **desktop**) to values indicating a lower screen resolution, such as **1280** and **800**.