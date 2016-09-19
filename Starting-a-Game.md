<br>
As with all *DOOM* source ports, *DOOM Retro* doesn’t come with any actual maps. Before you can start using *DOOM Retro*, map data (in the form of an “IWAD file”) first needs to be obtained by purchasing an official release of *DOOM* or *DOOM II*, such as through [*Steam*](http://store.steampowered.com/sub/18397/) or [*GOG.com*](http://www.gog.com/game/the_ultimate_doom). (Alternatively, the free shareware version of *DOOM* may be downloaded [here](http://distro.ibiblio.org/pub/linux/distributions/slitaz/sources/packages/d/doom1.wad).) Once you have a version of *DOOM* installed on your PC, you then need to let *DOOM Retro* know where this data is. You can do this by using either the [WAD launcher](#using-the-wad-launcher) or the [command-line](#using-the-command-line).
<br>
<br>
<br>
<a name="using-the-wad=launcher"></a>
![](https://3.bp.blogspot.com/-ch4lmBmE_2c/V1O0eX6n9DI/AAAAAAAAFkI/WaWADoz-rFQuHU-Xg4XQ5vAk7IvuBAqxQCLcB/s1600/wadlauncher.png)

![](http://2.bp.blogspot.com/-ocmysEC8h3A/ViGSf1y58yI/AAAAAAAAFYw/6WNFDslGVY0/s1600/wadlauncher.png)

The simplest way to start a game in *DOOM Retro* is to double-click on the `doomretro.exe` icon directly. A dialog box will open asking you “where’s all the data”. Navigate to where the data was installed and select one of the following IWAD files that *DOOM Retro* supports:

IWAD                    |Game
------------------------|-----------------------------------------
`doom1.wad`             |*DOOM Shareware*
`doom.wad`              |*DOOM Registered* or *The Ultimate DOOM*
`doom2.wad`             |*DOOM II: Hell On Earth*
`nerve.wad`<sup>[1](#1)</sup> |*DOOM II: No Rest For The Living*
`plutonia.wad`          |*Final DOOM: The Plutonia Experiment*
`tnt.wad`               |*Final DOOM: TNT – Evilution*

*DOOM Retro* also supports a countless number of third-party WADs — called PWADs (or “Patch WADs”) — made by members of the *DOOM* community over the past 20+ years. PWADs need one of the above IWADs in order to work<sup>[2](#2)</sup>. To open a PWAD, click on it, and then <kbd>CTRL</kbd>-click on the IWAD from the list above that it was designed for. With the two WAD files selected, click the “Open” button.

If a PWAD is selected on its own, *DOOM Retro* will try to automatically open the IWAD required if both the PWAD and IWAD are in the same folder, or if *DOOM Retro* has previously been shown where the IWAD is.

The next time *DOOM Retro* is run, the folder that you navigated to before will open again.
<br>
<br>
<br>
<a name="using-the-command-line"></a>
![](https://2.bp.blogspot.com/-hfkBAAdNfkc/V1O0bCqJj7I/AAAAAAAAFkA/VznS7TDgHPAVU6hw0EHPBu7H16KKR8PXwCLcB/s1600/commandline.png)

Alternatively, you may want to create shortcuts for each WAD that you own. To do this, right-click on the `doomretro.exe` icon and then click “Create shortcut”. A new file called `doomretro.exe – Shortcut.lnk` will be created. Right-click on its icon and then click “Properties”. At the end of the text in the “Target” field, add the `–iwad` command-line parameter, a space, and then the full path of your chosen IWAD file. For example:
```
doomretro.exe -iwad C:\DOOM\doom.wad
```
To load a PWAD as well, use the `–file` command-line parameter, like in the following example:
```
doomretro.exe -iwad C:\DOOM2\doom2.wad -file C:\doomretro\breach\breach.wad
```
Double-clicking on the shortcut’s icon will then load the WAD(s) with *DOOM Retro*.
<br>
<br>
<br>
<br>
![](https://2.bp.blogspot.com/-XteUcXkdkeo/V8liVumKBDI/AAAAAAAAFpQ/IRjmy2lC4xg237BDenWuNf25xtL9I1I_gCLcB/s1600/bigdivider.png)

<a name="1"></a><sup>1</sup>`nerve.wad` is actually a PWAD, but *DOOM Retro* will treat it as an IWAD. It requires `doom2.wad` to be present in the same folder.<br>
<a name="2"></a><sup>2</sup>PWADs may not be used with *DOOM Shareware*.