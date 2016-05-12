#### Why does the SFX volume change when I change the music volume?
*DOOM Retro* uses a programming library called [*SDL_mixer*](https://www.libsdl.org/projects/SDL_mixer/) to play its sound effects and music. Unfortunately, since *Windows Vista*, the ability to adjust the volume of MIDI music in *Windows* easily has been removed. The plan is for a future version of *DOOM Retro* to provide a solution to this, but in the meantime try CoolSoft's [*VirtualMIDISynth*](http://coolsoft.altervista.org/en/virtualmidisynth).

#### How do I get the alternate HUD working?
To enable the alternate heads up display, press the <kbd>+</kbd> key during a game to increase the screen size to widescreen mode. Open the [console](https://github.com/bradharding/doomretro/wiki/The-Console) with the <kbd>~</kbd> key, type `r_althud 1` and press <kbd>ENTER</kbd>.

#### Where’s the configuration file?
*DOOM Retro’s* configuration file, called `doomretro.cfg`, is not in the same folder as the executable, as is the case with other source ports. It is instead hidden away in `AppData\Local\DOOM Retro\` for the current *Windows* user. The recommended way of configuring *DOOM Retro* is by changing [CVARs](https://github.com/bradharding/doomretro/wiki/Console-Variables) in the [console](https://github.com/bradharding/doomretro/wiki/The-Console), rather than manually editing this file.