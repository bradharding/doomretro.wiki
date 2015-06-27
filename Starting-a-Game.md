<br>
As with all *Doom* source ports, *Doom Retro* doesn’t come with any actual map data. To start a game in *Doom Retro*, this map data (in the form of an “IWAD file”) first needs to be obtained by purchasing an official release of *Doom* separately, such as through [Steam](http://store.steampowered.com/sub/18397/). Once you have a version of *Doom* installed on your PC, you then need to tell *Doom Retro* where this data is. There are 2 ways to go about this: by using either the [launcher](#using-the-wad-launcher) or the [command-line](#using-the-command-line).
<br>
<br>
#### Using the WAD Launcher
![](http://4.bp.blogspot.com/-UNLabqNsoe4/VY4DhV6kjzI/AAAAAAAAFMg/k5oYrRVjzX4/s1600/wadlauncher.png)<br>
The simplest way to start a game in *Doom Retro* is to just double-click on the `doomretro.exe` icon directly. A dialog box will open asking you “where’s all the data”. Navigate to where the data was installed and select one of the following IWAD files that *Doom Retro* supports:

IWAD File<sup>[1](#1)</sup>   |Game
------------------------|-----------------------------------------
`doom1.wad`             |*DOOM Shareware*
`doom.wad`              |*DOOM Registered* or *The Ultimate DOOM*
`doom2.wad`             |*DOOM II: Hell On Earth*
`nerve.wad`<sup>[2](#2)</sup> |*DOOM II: No Rest For The Living*
`plutonia.wad`          |*Final DOOM: The Plutonia Experiment*
`tnt.wad`               |*Final DOOM: TNT – Evilution*

*Doom Retro* also supports a countless number of third-party WADs — called PWADs (or “Patch WADs”) — made by users of *Doom* over the past 20+ years. These PWADs need to be “Vanilla compatible”, that is, they need to be able to work using the original *Doom*<sup>1</sup>. PWADs need one of the above IWADs present to work. To open a PWAD, click on it, and then <kbd>CTRL</kbd>-click on the IWAD from the list above that it was designed for. With the two WAD files selected, click the “Open” button.

If a PWAD is selected on its own, *Doom Retro* will try to automatically open the IWAD required if both the PWAD and IWAD are in the same folder, or if *Doom Retro* has previously been shown where the IWAD is. For example, say you want to play *Back to Saturn X*. It has a PWAD named `btsx_e1.wad` and you’ve previously placed it in your `Downloads` folder. The IWAD that `btsx_e1.wad` requires, `doom2.wad`, is in another folder called `DOOM2`. First you must navigate to the `DOOM2` folder and open `doom2.wad`. *Doom Retro* will remember the folder of the last IWAD to be opened successfully, so the next time you run *Doom Retro*, you can just navigate to your `Downloads` folder and open `btsx_e1.wad` on its own.

The next time *Doom Retro* is run, the folder that you navigated to before will open again.
<br>
<br>
#### Using the Command-line

Alternatively, you may want to create shortcuts for each WAD that you own. To do this, right-click on the `doomretro.exe` icon and then click “Create shortcut”. A new file called `doomretro.exe – Shortcut.lnk` will be created. Right-click on its icon and then click “Properties”. At the end of the text in the “Target” field, add the `–iwad` command-line parameter followed by the full path of your chosen IWAD file. For example:
```
doomretro.exe -iwad "C:\DOOM\doom.wad"
```
To load a PWAD as well, use the `–file` command-line parameter, like in the following example:
```
doomretro.exe -iwad "C:\DOOM2\doom2.wad" -file "C:\Downloads\btsx_e1.wad"
```
<br>
<br>
---
<a name="1"></a><sup>1</sup>At this stage, *Doom Retro* doesn’t support “*Boom* compatible” WADs (including *Freedoom*), nor WADs designed to be used with *ZDoom*. Most WADs that say they require a “limit raising” or “limit removing” source port will work however.<br>
<a name="2"></a><sup>2</sup>`nerve.wad` is actually a PWAD, but *Doom Retro* will treat it as an IWAD. It does require `doom2.wad` to be present.