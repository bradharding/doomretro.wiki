<br>
As with all *DOOM* source ports, *DOOM RETRO* doesn’t come with any actual map data. To start a game in *DOOM RETRO*, this map data (in the form of an “IWAD file”) first needs to be obtained by purchasing an official release of *DOOM* separately, such as through [Steam](http://store.steampowered.com/sub/18397/). Once you have a version of *DOOM* installed on your PC, you then need to tell *DOOM RETRO* where this data is. There are 2 ways to go about this: by using either the [launcher](#using-doom-retros-launcher) or the [command-line](#using-the-command-line).
<br>
<br>
#### Using the WAD Launcher
![](http://1.bp.blogspot.com/-coMPaWx-dG0/UwLLWSuL7dI/AAAAAAAAEm0/0MyxepKmLyg/s1600/wads.png)<br>
The easiest way to start a game in *DOOM RETRO* is to just double-click on the `doomretro.exe` icon directly. A dialog box will open asking you “where’s all the data”. Navigate to where the data was installed and select one of the following IWAD files that *DOOM RETRO* supports:

IWAD File<sup>[1](#1)</sup>   |Game
------------------------|-----------------------------------------
`doom1.wad`             |*DOOM Shareware*
`doom.wad`              |*DOOM Registered* or *The Ultimate DOOM*
`doom2.wad`             |*DOOM II: Hell On Earth*
`nerve.wad`<sup>[2](#2)</sup> |*DOOM II: No Rest For The Living*
`plutonia.wad`          |*Final DOOM: The Plutonia Experiment*
`tnt.wad`               |*Final DOOM: TNT – Evilution*

*DOOM RETRO* also supports a countless number of third-party WADs — called PWADs (or “Patch WADs”) — made by users of *DOOM* over the past 20+ years. These PWADs need to be “Vanilla compatible”, that is, they need to be able to work using the original *DOOM* <sup>1</sup>. PWADs need one of the above IWADs present to work. To open a PWAD, click on it, and then CTRL-click on the IWAD from the list above that it was designed for. With the 2 WAD files selected, click the “Open” button.

If a PWAD is selected on its own, *DOOM RETRO* will try to automatically open the IWAD required if both the PWAD and IWAD are in the same folder, or if *DOOM RETRO* has previously been shown where the IWAD is. For example, say you want to play *Back to Saturn X*. It has a PWAD named `btsx_e1.wad` and you’ve previously placed it in your `Downloads` folder. The IWAD that `btsx_e1.wad` requires, `doom2.wad`, is in another folder called `DOOM2`. First you must navigate to the `DOOM2` folder and open `doom2.wad`. Now that *DOOM RETRO* knows where that IWAD is kept (and you only need to do this once), you can then restart *DOOM RETRO*, navigate to your `Downloads` folder and open `btsx_e1.wad` on its own.

The next time *DOOM RETRO* is opened, the folder that you navigated to before will open again.
<br>
<br>
#### Using the Command-line

Alternatively, you may want to create shortcuts for each WAD that you own. To do this, right-click on the `doomretro.exe` icon and then click “Create shortcut”. A new file called `doomretro.exe – Shortcut.lnk` will be created. Right-click on its icon and then click “Properties”. At the end of the text in the “Target” field, add the `–iwad` command-line parameter followed by the full path of your chosen IWAD file. For example:
```
doomretro.exe -iwad "C:\DOOM\doom.wad"
```
To load a PWAD as well, use the **–file** command-line parameter, like in the following example:
```
doomretro.exe -iwad "C:\DOOM2\doom2.wad" -file "C:\Downloads\btsx_e1.wad"
```
<br>
<br>
---
<a name="1"></a><sup>1</sup>At this stage, *DOOM RETRO* doesn’t support “*BOOM* compatible” WADs (including *Freedoom*), nor WADs designed to be used with *ZDOOM*. Most WADs that say they require a “limit raising” or “limit removing” source port will work however.<br>
<a name="2"></a><sup>2</sup>`nerve.wad` is actually a PWAD, but *DOOM RETRO* will treat it as an IWAD. It does require `doom2.wad` to be present.