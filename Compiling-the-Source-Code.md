1. Compiling *DOOM Retro* using [*Microsoft Visual Studio Community 2015*](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx) under *Windows*:
  1. Open the solution file, `msvc\doomretro.sln`.
  2. Make sure the `Release` configuration is selected in the toolbar.
  3. Select the `BUILD` menu and then `Build Solution`.
  4. Once compiled, the resulting `doomretro.exe` will be placed in the `msvc\Release\` folder.

2. Compiling *DOOM Retro* on a *Debian*-based *Linux* distribution:
  1. Open the terminal and download the necessary tools:

    ```
    sudo apt-get install libsdl2-dev libsdl2-mixer-dev libsdl2-image-dev
        build-essential pkg-config autotools-dev autoconf git
    ```
  2. Locally clone the source using *git*:

    ```
    sudo git clone https://github.com/bradharding/doomretro.git
    ```
  
  3. Enter the *DOOM Retro* source code directory and build it, using either the makefile or [*CMake*](https://cmake.org/):

    3a. Using the makefile:

      ````
      cd doomretro/src
      sudo make
      ```
      Copy the resulting `doomretro` binary and `res\doomretro.wad` into their own directory.
    
    3b. Using [*CMake*](https://cmake.org/):
    
      ````
      mkdir build
      cd build
      cmake ..
      make
      ````
      
      You can then run `./doomretro` from the `build` directory.

      If you want to install it system wide, then:

      ````
      make install
      ````

      And if you want to install it into a certain directory, (such as to build a package), then:
    
      ````
      make install DESTDIR=/path/to/root
      ````