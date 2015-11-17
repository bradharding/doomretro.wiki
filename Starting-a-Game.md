<br>
As with all *DOOM* source ports, *DOOM Retro* doesn’t come with any actual maps. Before you can start using *DOOM Retro*, map data (in the form of an “IWAD file”) first needs to be obtained by purchasing an official release of *DOOM* or *DOOM II*, such as through [Steam](http://store.steampowered.com/sub/18397/) or [GOG.com](http://www.gog.com/game/the_ultimate_doom). Once you have a version of *DOOM* installed on your PC, you then need to let *DOOM Retro* know where this data is. There are 2 ways to go about this: by using either the [launcher](#using-the-wad-launcher) or the [command-line](#using-the-command-line).
<br>
<br>
#### Using the WAD Launcher
![](http://2.bp.blogspot.com/-ocmysEC8h3A/ViGSf1y58yI/AAAAAAAAFYw/6WNFDslGVY0/s1600/wadlauncher.png)<br>
The simplest way to start a game in *DOOM Retro* is to just double-click on the `doomretro.exe` icon directly. A dialog box will open asking you “where’s all the data”. Navigate to where the data was installed and select one of the following IWAD files that *DOOM Retro* supports:

IWAD                    |Game
------------------------|-----------------------------------------
`doom1.wad`             |*DOOM Shareware*
`doom.wad`              |*DOOM Registered* or *The Ultimate DOOM*
`doom2.wad`             |*DOOM II: Hell On Earth*
`nerve.wad`<sup>[1](#1)</sup> |*DOOM II: No Rest For The Living*
`plutonia.wad`          |*Final DOOM: The Plutonia Experiment*
`tnt.wad`               |*Final DOOM: TNT – Evilution*

*DOOM Retro* also supports a countless number of third-party WADs — called PWADs (or “Patch WADs”) — made by members of the *DOOM* community over the past 20+ years. PWADs need one of the above IWADs in order to work. To open a PWAD, click on it, and then <kbd>CTRL</kbd>-click on the IWAD from the list above that it was designed for. With the two WAD files selected, click the “Open” button.

If a PWAD is selected on its own, *DOOM Retro* will try to automatically open the IWAD required if both the PWAD and IWAD are in the same folder, or if *DOOM Retro* has previously been shown where the IWAD is.

The next time *DOOM Retro* is run, the folder that you navigated to before will open again.
<br>
<br>
#### Using the Command-line

Alternatively, you may want to create shortcuts for each WAD that you own. To do this, right-click on the `doomretro.exe` icon and then click “Create shortcut”. A new file called `doomretro.exe – Shortcut.lnk` will be created. Right-click on its icon and then click “Properties”. At the end of the text in the “Target” field, add the `–iwad` command-line parameter followed by the full path of your chosen IWAD file. For example:
```
doomretro.exe -iwad C:\DOOM\doom.wad
```
To load a PWAD as well, use the `–file` command-line parameter, like in the following example:
```
doomretro.exe -iwad C:\DOOM2\doom2.wad -file C:\Downloads\breach.wad
```
<br>
<br>
#### Loading DeHackEd Files

*DOOM Retro* also shows *DeHackEd* files with `.deh` and `.bex` extensions in the WAD launcher. Such files may be loaded by <kbd>CTRL</kbd>-clicking on them along with the WAD(s) you’ve selected. If a *DeHackEd* file exists in the same folder as a WAD you’ve selected, and has the same name, it will automatically be loaded by *DOOM Retro*.
<br>
<br>
#### Using Multiple Configs

Under construction.
<br>
<br>
---
<a name="1"></a><sup>1</sup>`nerve.wad` is actually a PWAD, but *DOOM Retro* will treat it as an IWAD. It requires `doom2.wad` to be present in the same folder.