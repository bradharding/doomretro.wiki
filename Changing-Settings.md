In an attempt to keep *DOOM RETRO’s* interface clean and simple, and consistent with the original version of *DOOM*, *DOOM RETRO* does not contain any additional menus by which to change settings, and are instead saved in a text file called **default.cfg**. This file is stored in **AppData\Local\DOOM RETRO** in the current Windows user's personal folder.
<br>
<br>
#### Configuring the Keyboard

Many keyboard controls may be changed by editing the relevant lines in the **default.cfg** file. Here are the default keyboard settings:
```
key_right                     right
key_left                      left
key_up                        up
key_up2                       'w'
key_down                      down
key_down2                     's'
key_strafeleft                'a'
key_straferight               'd'
key_fire                      ctrl
key_use                       space
key_strafe                    alt
key_speed                     shift
key_prevweapon                none
key_nextweapon                none
```
Replace the values as necessary with any character surrounded by single quotes, or the name of a key (such as **up**, **ctrl** or **space**).
<br>
<br>
#### Configuring your Gamepad

Your gamepad may be configured to your liking by editing the relevant lines in the **default.cfg** file. Here are the default gamepad settings:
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
Other than the last 2 settings which require values of **true** or **false**, replace the values as necessary with one of these gamepad buttons: **dpadup**, **dpaddown**, **dpadleft**, **dpadright**, **start**, **back**, **leftthumb**, **rightthumb**, **leftshoulder**, **rightshoulder**, **lefttrigger**,  **righttrigger**, **a**, **b**, **x** or **y**.