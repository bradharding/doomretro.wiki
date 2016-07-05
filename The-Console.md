*DOOM Retro’s* console is a command-line interface that displays system and player messages, and allows the player to enter [console commands (CCMDs)](https://github.com/bradharding/doomretro/wiki/Console-Commands) and change [console variables (CVARs)](https://github.com/bradharding/doomretro/wiki/Console-Variables). It may be accessed at any time by pressing the <kbd>~</kbd> key. When pressed, the console will appear from the top of the screen and extend downwards to cover half the player’s view, pausing any gameplay. CCMDs and CVARs may then be typed directly at the prompt in the console.

![](https://2.bp.blogspot.com/-K9rJk-BFrcs/V10LvQozOmI/AAAAAAAAFm0/laVNFNuTTNw9A_cx5UAdKDq4YpI-ppF6wCLcB/s1600/screenshot4.png)

While the console is open, there are a few keys and key combinations that have special functions:

Control                                              | Action
---------------------------------------------------- | -------------------------------------
<kbd>&uarr;</kbd> and <kbd>&darr;</kbd>              | Cycle up and down through a history of recently typed [CCMDs](https://github.com/bradharding/doomretro/wiki/Console-Commands) and [CVARs](https://github.com/bradharding/doomretro/wiki/Console-Variables).
<kbd>&larr;</kbd> and <kbd>&rarr;</kbd>              | Move the text caret one character to the left and right in the input.
<kbd>SHIFT</kbd> + <kbd>&larr;</kbd> / <kbd>&rarr;</kbd>              | Select the character to the left and right of the text caret in the input.
<kbd>CTRL</kbd> + <kbd>A</kbd>                       | Select all of the text in the input.
<kbd>CTRL</kbd> + <kbd>C</kbd>                       | Copy the text selected from the input to the clipboard.
<kbd>CTRL</kbd> + <kbd>V</kbd>                       | Paste the text from the clipboard into the input.
<kbd>CTRL</kbd> + <kbd>X</kbd>                       | Cut the text selected from the input to the clipboard.
<kbd>CTRL</kbd> + <kbd>Z</kbd>                       | Undo the last change made to the text in the input.
<kbd>PGUP</kbd> and <kbd>PGDN</kbd>                  | Scroll the text in the console up and down.
<kbd>HOME</kbd>                                      | Move the text caret to the start of the input, or scroll to the top of the console.
<kbd>END</kbd>                                       | Move the text caret to the end of the input, or scroll to the end of the console.
<kbd>SHIFT</kbd> + <kbd>HOME</kbd> / <kbd>END</kbd>              | Select all the text to the left and right of the text caret in the input.
<kbd>TAB</kbd> and <kbd>SHIFT</kbd> + <kbd>TAB</kbd> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | You can type the first part of a [CCMD](https://github.com/bradharding/doomretro/wiki/Console-Commands) or [CVAR](https://github.com/bradharding/doomretro/wiki/Console-Variables) and then press the <kbd>TAB</kbd> key to use the autocomplete feature. This will attempt to complete the partial command with the best match found. You can then continue pressing <kbd>TAB</kbd> to cycle through all matching [CCMDs](https://github.com/bradharding/doomretro/wiki/Console-Commands) and [CVARs](https://github.com/bradharding/doomretro/wiki/Console-Variables) until you find the one you want.
<kbd>~</kbd>                                         | Close the console and return to the game.