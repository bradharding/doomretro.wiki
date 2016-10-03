![](https://2.bp.blogspot.com/-ZqCT2E5oaZU/V1lJSo7TgeI/AAAAAAAAFlk/HtUKjd84xNYokizUMbsCUS0qsER1Wj62QCLcB/s1600/title.png)

*DOOM Retro* is the classic, refined *DOOM* source port. It represents what I want *DOOM* to be today, in all its dark, gritty, unapologetically pixelated glory. I’ve strived to implement a set of features and a certain level of attention to detail and restraint while still upholding a deference for that classic, nostalgic *DOOM* experience we all hold dear.

*DOOM Retro’s* source code is forked from [*Chocolate DOOM*](http://www.chocolate-doom.org) with enhancements from other *DOOM* source ports, as well as many original ideas.

*DOOM Retro* is deliberately minimalist by design, and does a few things differently when compared with other source ports. It supports vanilla, limit removing and *BOOM*-compatible maps. Please note that in order to freely implement certain features, and due to the nature of *DOOM* demos, *DOOM Retro* does not support demo recording and playback.

*DOOM Retro* is singleplayer only, and runs in *Windows XP* and above. Its [*C*](https://en.wikipedia.org/wiki/C_(programming_language)) source code is maintained using [*Github Desktop*](https://desktop.github.com/) and compiled using [*Microsoft Visual Studio Community 2015*](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx). Although unsupported, *DOOM Retro* can also be compiled under *Linux* and *OS X*.

The latest version of *DOOM Retro* may be downloaded [here](https://github.com/bradharding/doomretro/releases/latest).
<br>
<br>
<br>
<a name="features"></a> 
![](https://3.bp.blogspot.com/-X76x0jmXKPc/V1OCNKTfviI/AAAAAAAAFi4/5RpSlgx-rUYrftgOpcSkQJIp7D0iSvCDgCLcB/s1600/features.png)

- [x] A simple and convenient built-in WAD launcher.
- [x] Uses version 2.0.4 of the [*SDL (Simple DirectMedia Layer)*](http://www.libsdl.org/) library.
- [x] A resolution of 640×400 (twice that of the original *DOOM*), accommodating for any screen size while maintaining the correct 4:3 aspect ratio.
- [x] A 256-color software renderer, scaled up onto the screen using [*Direct3D*](https://en.wikipedia.org/wiki/Direct3D) or [*OpenGL*](https://en.wikipedia.org/wiki/OpenGL) hardware acceleration.
- [x] A widescreen mode with a choice of two different heads-up displays.
- [x] Windowed and fullscreen modes, switchable at any time using <kbd>ALT</kbd> + <kbd>ENTER</kbd>.
- [x] A powerful [console](https://github.com/bradharding/doomretro/wiki/The-Console) is available where all additional settings can be changed, keeping the options menu uncluttered and consistent with the original *DOOM*.
- [x] The framerate is uncapped.
- [x] Motion blur can be applied when the player turns around quickly.
- [x] MIDI, MP3 and Ogg music lumps are supported.
- [x] There are several alpha, additive and per-pixel translucency effects.
- [x] More blood is produced when shooting monsters.
- [x] All blood spilt leaves splats on the floor.
- [x] Cacodemons have blue blood, Hell Knights and Barons of Hell have green blood, Spectres have “fuzzy” blood, and Lost Souls have no blood.
- [x] Dynamic shadows are cast by monsters.
- [x] Liquid sectors bob up and down.
- [x] Objects are partially submerged, and bob up and down, and the player’s view lowered, when in liquid.
- [x] Brightmaps have been applied to certain wall textures.
- [x] Corpses are randomly mirrored.
- [x] Corpses react to splash damage from rockets and barrel explosions, and smear blood on the ground as they slide about.
- [x] The screen shakes when the player is injured.
- [x] There are 10 darker gamma correction levels to accommodate for today’s brighter LCD screens (with gamma correction level 0.75 set as the default).
- [x] The limits of the original *DOOM* are either raised or removed completely.
- [x] There is support for [*DeHackEd*](http://doomwiki.org/wiki/DeHackEd) files and lumps, including those with [*BOOM* extensions](http://doomwiki.org/wiki/BEX).
- [x] There is specific support for the *BFG Editions* of *DOOM* and *DOOM II*, which includes Nerve Software’s *No Rest For The Living* expansion.
- [x] There is also specific support for:
  - [*Freedoom: Phase 1* and *Freedoom: Phase 2*](https://freedoom.github.io/),
  - [*Chex Quest*](http://doomwiki.org/wiki/Chex_Quest),
  - [*HacX: Twitch ‘n Kill*](http://www.drnostromo.com/hacx/).
- [x] Alun “Viggles” Bestor’s [Cacoward 2015](http://www.doomworld.com/22years/best2.php) winner *Breach* is bundled.
- [x] There are various rendering improvements, which include:
  - The removal of many “firelines” and “slime trails”,
  - The removal of “sparkles” along the bottom edge of doors,
  - Better drawn floors and ceilings,
  - Changes in height are drawn more accurately,
  - Smoother lighting,
  - A better and more consistent “fuzz” effect for Spectres and the partial invisibility power-up.
- [x] A majority of the known [“bugs” from the original *DOOM*](http://doomwiki.org/wiki/Engine_bug) have been fixed.
- [x] Keyboard support is improved:
  - The <kbd>W</kbd> / <kbd>A</kbd> / <kbd>S</kbd> / <kbd>D</kbd> keys are set by default,
  - The <kbd>CAPSLOCK</kbd> key can be used to “always run”,
  - The <kbd>WINDOWS</kbd> key is disabled.
- [x] Support has been added for *DirectInput* and *XInput* gamepads:
  - *XInput* gamepads vibrate when the player is injured or fires a weapon,
  - Gamepads can be connected in the middle of a game.
- [x] There is improved mouse support:
  - A higher mouse sensitivity is allowed,
  - Vertical mouse movement is disabled by default,
  - The mouse wheel can be used to change weapons.
- [x] Over 750 level-specific fixes for the original *DOOM* IWADs have been implemented, which include:
  - Missing textures that cause floors and ceilings to “bleed”,
  - Incorrect textures,
  - Misaligned textures,
  - Monsters that are stuck in walls or each other.
- [x] Extensive [player statistics](https://github.com/bradharding/doomretro/wiki/Player-Stats).
- [x] Significant changes have been made to the [automap](https://github.com/bradharding/doomretro/wiki/The-Automap):
  - The automap updates dynamically as the player moves around the map,
  - The automap may be shown on an [external display](https://github.com/bradharding/doomretro/wiki/The-Automap#the-external-automap),
  - A rotate mode can be toggled on/off using the <kbd>R</kbd> key, 
  - Thing triangles are scaled based on the sizes of the things they represent,
  - Solid walls are twice as wide and are drawn over other walls,
  - Secrets are drawn correctly as they are discovered by the player,
  - The [path](https://github.com/bradharding/doomretro/wiki/The-Automap#the-players-path) the player takes around a map can be displayed.
- [x] Several improvements have been made to the menu and message systems.
- [x] Screenshots have been enhanced:
  - Screenshots are saved as PNGs instead of the now obsolete PCX format,
  - Screenshots are the same size as the screen,
  - There is no limit to the number of screenshots that can be taken.
- [x] Several improvements have been made to monster animations.
<br>
<br>

<a name="screenshots"></a> 
![](https://3.bp.blogspot.com/-CnWU_UPE9xA/V1OCNMDZtHI/AAAAAAAAFi8/ZxSua-uMaCMMR2ROvhJoJNnG1vR8WOW5ACLcB/s1600/screenshots.png)
![](https://4.bp.blogspot.com/-kDHwRa3n9-Y/V1OHbqRMAbI/AAAAAAAAFjU/VMzMRt07eT4JEdPzHws_D4fepSuwxKzRACLcB/s1600/screenshot1.png)
![](https://2.bp.blogspot.com/-QSDPAemsQSI/V1OHb0edTOI/AAAAAAAAFjY/K6HBT2SboU4nI4E5UOZuZbGXMKw2ag3LgCLcB/s1600/screenshot2.png)
![](https://1.bp.blogspot.com/-OfGWRUn74q4/V1OHbo_vDyI/AAAAAAAAFjc/uKkLDbuG9do3be28Xq1LMx82zax6vsq2gCLcB/s1600/screenshot3.png)
![](https://2.bp.blogspot.com/-Fxuq-jpNXS8/V5nT2Ht1aII/AAAAAAAAFoM/QVw8Qq1uZxkL26hOTDC3P38UzJu2ffYYwCLcB/s1600/screenshot4.png)
![](https://2.bp.blogspot.com/-kXmYChxJoKo/V1OHcbbI_RI/AAAAAAAAFjk/pXE0S7mFgNId0RvG6aeNkWd2CN3u_ZqgACLcB/s1600/screenshot5.png)