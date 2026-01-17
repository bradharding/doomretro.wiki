![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/introduction.png)
<br>
<br>

*DOOM Retro* is the classic, refined *DOOM* [source port](https://doomwiki.org/wiki/Source_port) for Windows PC. It represents how I like my *DOOM* to be today, in all its dark and gritty, unapologetically pixelated glory. I have strived to craft a unique and cohesive set of compelling features, while continuing to uphold my respect for that classic, nostalgic *DOOM* experience many of us, after all this time, still hold dear.

*DOOM Retro* has been under relentless, meticulous development ever since its debut on December 10, 2013 commemorating *DOOM’s* 20th anniversary, and now, after so many years, I still have absolutely no intention of stopping. Its [source code](https://github.com/bradharding/doomretro) was originally derived from [*Chocolate DOOM*](https://github.com/chocolate-doom/chocolate-doom) but is now very much its own beast. It does include all the usual, obligatory enhancements that you tend to find in those other source ports out there, but it also has so many of its own cool, original ideas that continues to set itself apart.

*DOOM Retro* is and always will be intentionally minimalist in its approach, and so it does a few things differently. It supports all [vanilla](https://doomwiki.org/wiki/Doom_engine#Vanilla_Doom), [limit removing](https://doomwiki.org/wiki/Limit_removing), [*BOOM*](https://doomwiki.org/wiki/Boom), [*MBF*](https://doomwiki.org/wiki/MBF) and [*MBF21*](https://doomwiki.org/wiki/MBF21)-compatible maps and mods. In order to freely implement certain features, and due to the nature of *DOOM* demos, *DOOM Retro* does not support their recording or playback. There is also no multiplayer.

Written in [*C*](https://en.wikipedia.org/wiki/C_(programming_language)) and released as free, [open source](https://en.wikipedia.org/wiki/Open_source) software under version 3 of the [*GNU General Public License*](https://github.com/bradharding/doomretro/wiki/License), *DOOM Retro’s* 120,000 or so lines of code are diligently maintained in this public [*Git*](https://git-scm.com/) repository and regularly compiled into both 32 and 64-bit *Windows* apps using [*Microsoft Visual Studio Community*](https://visualstudio.microsoft.com/vs/community/). Although next to no support is provided, *DOOM Retro’s* source code may also be compiled to run under both [*Linux*](https://ubuntu.com/desktop) and [*macOS*](https://www.apple.com/macos/).

The very latest version of *DOOM Retro* may be downloaded [here](https://github.com/bradharding/doomretro/releases/latest).

<br>

<a name="Features"></a> 

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/features.png)

- [x] A smart, convenient [WAD launcher](https://github.com/bradharding/doomretro/wiki/Starting-a-Game#Using-the-WAD-Launcher) is built in.
- [x] Version 2.32.10 of the [*SDL (Simple DirectMedia Layer)*](https://www.libsdl.org/) library is used.
- [x] A resolution of 640×400 (twice that of the original *DOOM*) is used, accommodating for any screen size while maintaining the correct 4:3 aspect ratio.
- [x] A highly optimized 256-color software renderer is used.
- [x] Every frame is scaled up onto the screen using hardware acceleration with either the [*Direct3D*](https://docs.microsoft.com/windows/win32/direct3d) or [*OpenGL*](https://www.opengl.org/) APIs.
- [x] A widescreen mode is available, easily accessible at any time by pressing the <kbd><b>+</b></kbd> key, and with a choice of two different heads-up displays.
- [x] Windowed and fullscreen modes are switchable at any time by pressing <kbd><b>ALT</b></kbd> + <kbd><b>ENTER</b></kbd>.
- [x] A powerful and unobtrusive [console](https://github.com/bradharding/doomretro/wiki/The-Console) is always available by pressing the <kbd><b>~</b></kbd> key, where all messages are displayed and all settings may be changed.
- [x] The framerate is uncapped.
- [x] Motion blur can be applied when the player turns around quickly.
- [x] MUS, MIDI, MP3, Ogg Vorbis, WAV, FLAC and MOD music lumps are supported.
- [x] There are several alpha, additive and per-pixel translucency effects.
- [x] More blood is spilled when shooting monsters.
- [x] All blood spilled leaves permanent splats on the floor.
- [x] Cacodemons have blue blood, hell knights and barons of hell have green blood, and lost souls have none.
- [x] Blood is spilled during melee attacks from monsters.
- [x] Friendly monsters, including [*MBF*-compatible helper dogs](https://doomwiki.org/wiki/Helper_dog), may be spawned in a map using the <code><b>spawn</b></code> [CCMD](https://github.com/bradharding/doomretro/wiki/Console-Commands).
- [x] Dynamic shadows are cast by monsters.
- [x] Liquid sectors bob up and down.
- [x] Objects are partially submerged and bob up and down, and the player’s view is lowered, when in liquid.
- [x] Brightmaps have been applied to certain wall textures.
- [x] Corpses are randomly mirrored.
- [x] Corpses react to splash damage from nearby rockets and barrel explosions, smearing blood on the floor as they slide about.
- [x] The screen shakes when the player is injured or a nearby barrel explodes.
- [x] The player’s field of view can be between 45&deg; and 135&deg;.
- [x] There are 10 darker gamma correction levels to accommodate for the brighter LCD displays of today (with a darker gamma correction level of 0.90 set as the default).
- [x] There is a low detail mode that emulates the original 320×200 resolution.
- [x] The various limitations of the original *DOOM* are either raised or removed completely.
- [x] There is support for [*DeHackEd*](https://doomwiki.org/wiki/DeHackEd) files and lumps, including those with [*BOOM* extensions](https://doomwiki.org/wiki/BEX).
- [x] *DeHackEd* support has been extended to allow for 2,910 additional states (numbered 1,089 to 3,999), 100 additional map objects (numbered 150 to 249), 100 additional sprites (numbered 145 to 244) and 200 additional sound effects (numbered 500 to 699). These extensions have since been adopted by a number of other *DOOM* source ports under the moniker “DEHEXTRA”.
- [x] [*DSDHacked*](https://doomwiki.org/wiki/DSDHacked) is also supported, allowing an unlimited number of things, states, sprites and sound effects.
- [x] There is partial support for *Hexen*-style [<code><b>MAPINFO</b></code>](https://doomwiki.org/wiki/MAPINFO) lumps.
- [x] There is partial support for [<code><b>UMAPINFO</b></code>](https://doomwiki.org/wiki/UMAPINFO) lumps.
- [x] There is specific support for [*SIGIL* and *SIGIL II*](https://romero.com/sigil) by John Romero (that are automatically loaded if found).
- [x] The maps [*E1M4B: Phobos Mission Control*](https://www.doomworld.com/idgames/levels/doom/Ports/d-f/e1m4b) and [*E1M8B: Tech Gone Bad*](https://www.doomworld.com/idgames/levels/doom/Ports/d-f/e1m8b) by John Romero are included. (These can be played by entering <code><b>map E1M4B</b></code> or <code><b>map E1M8B</b></code> in the [console](https://github.com/bradharding/doomretro/wiki/The-Console) when a *DOOM* or *The Ultimate DOOM* IWAD is loaded.)
- [x] There is specific support for the *BFG Editions* of *DOOM* and *DOOM II: Hell On Earth*, which include Nerve Software’s *No Rest For The Living* expansion (that is automatically loaded if found).
- [x] There is also specific support for:
  - [x] [*Freedoom: Phase 1*](https://freedoom.github.io/) and [*Freedoom: Phase 2*](https://freedoom.github.io/),
  - [x] [*Chex Quest*](https://doomwiki.org/wiki/Chex_Quest),
  - [x] [*HacX: Twitch ‘n Kill*](http://www.drnostromo.com/hacx/),
  - [x] [*REKKR*](http://manbitesshark.com/) and [*REKKR: Sunken Land*](https://store.steampowered.com/app/1715690/REKKR_Sunken_Land/).
- [x] Maps with regular nodes, extended *DeePBSP v4* nodes and extended, compressed and uncompressed *ZDoom* nodes are supported.
- [x] PWADs may be placed in the <code><b>autoload</b></code> folder so they will be automatically loaded each time *DOOM Retro* is run.
- [x] There are various rendering improvements, which include:
  - [x] The removal of many “firelines” and “slime trails”,
  - [x] The removal of “sparkles” along the bottom edge of doors,
  - [x] Better drawn floors and ceilings,
  - [x] Changes in height are drawn more accurately,
  - [x] Smoother, slightly darker and dithered lighting,
  - [x] Light is cast better on the player’s weapon,
  - [x] A better and more consistent “fuzz” effect for spectres, and the player’s weapon when they have a partial invisibility power-up.
- [x] The majority of [“bugs” from the original *DOOM*](https://doomwiki.org/wiki/Engine_bug) have been fixed.
- [x] A “vanilla” mode is available that allows you to easily compare the many but often subtle differences between *DOOM Retro* and the original *DOOM*.
- [x] Keyboard support is improved:
  - [x] The <kbd><b>W</b></kbd> / <kbd><b>A</b></kbd> / <kbd><b>S</b></kbd> / <kbd><b>D</b></kbd> keys are set by default,
  - [x] The <kbd><b>CAPSLOCK</b></kbd> key can be used to “always run”.
- [x] Support has been added for [*DirectInput*](https://docs.microsoft.com/previous-versions/windows/desktop/ee416842(v=vs.85)) and [*XInput*](https://docs.microsoft.com/windows/win32/xinput/getting-started-with-xinput) controllers:
  - [x] *XInput* controllers rumble when the player is injured, fires their weapon, or a barrel explodes nearby,
  - [x] Controllers can be connected in the middle of a game.
- [x] There is improved mouse support:
  - [x] A mouse pointer is displayed that can be used to navigate menus,
  - [x] A higher mouse sensitivity is possible,
  - [x] Vertical mouse movement is disabled by default,
  - [x] The mousewheel can be used to change weapons,
  - [x] A mouselook feature where the vertical position of the player’s weapon is updated dynamically.
- [x] Over 1,400 map-specific fixes for the official *DOOM* and *DOOM II* WADs have been implemented, which include:
  - [x] Missing textures that cause floors and ceilings to “bleed”,
  - [x] Incorrect textures,
  - [x] Misaligned textures,
  - [x] Monsters that are stuck in walls or each other.
- [x] Comprehensive [player](https://github.com/bradharding/doomretro/wiki/Player-Stats) and [map stats](https://github.com/bradharding/doomretro/wiki/Map-Stats) are available.
- [x] Significant changes have been made to the [automap](https://github.com/bradharding/doomretro/wiki/The-Automap):
  - [x] The automap updates dynamically as the player moves around the map,
  - [x] The automap may be shown on an [external display](https://github.com/bradharding/doomretro/wiki/The-Automap#External-Automap),
  - [x] A rotate mode can be toggled on or off using the <kbd><b>R</b></kbd> key, 
  - [x] Solid walls are twice as wide and are drawn over other lines,
  - [x] Secrets are drawn correctly as they are discovered by the player,
  - [x] The [path](https://github.com/bradharding/doomretro/wiki/The-Automap#Player-Path) the player takes around a map can be displayed.
- [x] Several improvements have been made to the menu and player messages.
- [x] Screenshots have been enhanced:
  - [x] Screenshots can be taken at any time using the <kbd><b>PRINTSCREEN</b></kbd> key,
  - [x] Screenshots are saved as PNGs instead of the now obsolete PCX format,
  - [x] Screenshots are the same size as the screen,
  - [x] There is no limit to the number of screenshots that can be taken.
- [x] Several improvements have been made to the monsters’ animations.

<br>

<a name="Screenshots"></a> 

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/screenshots.png)
<br>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/screenshot1.png)
<br>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/screenshot2.png)
<br>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/screenshot3.png)
<br>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/automap1.png)
<br>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/screenshot4.png)
<br>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/screenshot5.png)

<br>
<br>
<br>

![](https://github.com/bradharding/www.doomretro.com/raw/master/wiki/bigdivider.png)