## NEWS
* There is now a C toolchain running under ELKS: https://github.com/ghaerr/8086-toolchain, you compile under ELKS
* There is a VGA graphics and mouse event library available for programming under ELKS. Check the Paint application in /elkscmd/gui that works with mouse.
* There is also Lua for game programming! There is a rotating cube demo! 
* There is currently an optimized port of Doom 1 for ELKS that runs on 8088. [Doom](https://github.com/FrenkelS/elksdoom) uses direct VGA programming as explained below. Playing the game requires some configuration explained [here](https://github.com/ghaerr/elks/wiki/Increase-available-memory). A bootable downloadable image ELKS + DOOM can be found [here](https://github.com/FrenkelS/elksdoom/issues/2#issuecomment-2331922934).
* Lua supports now both VGA and Nano-x graphics.
* A second compiler that can run under ELKS is called DCC: https://github.com/ghaerr/dcc

## Supported graphics modes
* VGA
* EGA
* CGA (potentially [Tandy's TGA as well](https://github.com/ghaerr/elks/issues/1994#issuecomment-2332152947))
* PC98 (Japanese PC-98 computers)

For the CGA you need to also recompile the Nano-x apps with the CGA driver enabled (instead of the default VGA). This is done by unsetting the CONFIG_HW_VGA in your .config. CGA mode means that the IBM 5153 monitor should be supported when used with [suitable CGA card](https://github.com/ghaerr/elks/discussions/1940#discussioncomment-10423727).

## Supported compilers
* ia16-gcc - only small and (experimental) medium model
* Open Watcom - all memory models (compiles [Doom](https://github.com/FrenkelS/elksdoom))
* A [C toolchain](https://github.com/ghaerr/8086-toolchain) that can run under ELKS and produces ELKS binaries. In some respects it is your best option as it allows you to compile and execute directly inside ELKS.
* Lua 5.1 and 5.5 with initial support for VGA and Nano-X graphics.
* DeSmet C for ELKS https://github.com/ghaerr/dcc

## Some graphical utilities and games in are available for ELKS EGA and VGA:
* [paint](https://github.com/ghaerr/elks/tree/master/elkscmd/gui)
* [doom](https://github.com/FrenkelS/elksdoom)

## Several text (ASCII or ANSI 3.64 tty) based games or utilities are available for ELKS
* [ELKSmoria](https://github.com/tyama501/ELKSmoria) port of Moria 1983
* [advent](https://github.com/ghaerr/elks/tree/master/elkscmd/advent/advent.c) port of [Adventure](https://en.wikipedia.org/wiki/Colossal_Cave_Adventure) 
* [tetris](https://github.com/ghaerr/elks/tree/master/elkscmd/tui/tetris.c)
* [ttypong](https://github.com/ghaerr/elks/tree/master/elkscmd/tui/ttypong.c)
* [invaders](https://github.com/ghaerr/elks/blob/master/elkscmd/tui/invaders.c)
* [matrix](https://github.com/ghaerr/elks/blob/master/elkscmd/tui/matrix.c)
* [sl](https://github.com/ghaerr/elks/blob/master/elkscmd/tui/sl.c)
* [ttyclock](https://github.com/ghaerr/elks/blob/master/elkscmd/tui/ttyclock.c)

## There are 4 ways you can program graphical games for ELKS

### 1. Using Nano-X
There are several graphical games and utilities built using Nano-X from the [Microwindows Project](https://github.com/ghaerr/microwindows). These include:
  * nxtetris
  * nxmine
  * nxworld
  * nxclock
  * nxcalc

Nano-X normally runs on VGA at 640x480 resolution, but will work on EGA 640x350 if EGAMODE=1 is set in the environment. 

CGA 320x200 support is available by recompiling the Nano-X applications with CGA_DRIVER=y set in microwindows/src/Makefile.elks. If running nxmine, execute `export MONOMODE=1` to display using two colors for a better look. For nxtetris on CGA, unsetting this variable gets better graphics (320x200 with four colors).  

### 2. Using direct access to the VGA memory
This method used by [Doom](https://github.com/FrenkelS/elksdoom). The following code switches to VGA mode 0x13, draws two lines, waits 3 seconds and then it switches back to text mode. It can be compiled with `../cross/bin/ia16-elf-gcc ./vgatest.c -o vgatest -melks-libc -mcmodel=small`. Start it with `./vgatest`. It uses the ia16-elf-gcc compiler used to compile the entire ELKS project. 

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

#define VGA_256_COLOR_MODE  0x13      /* use to set 256-color mode. */
#define TEXT_MODE           0x03      /* use to set 80x25 text mode. */

#define SCREEN_WIDTH        320       /* width in pixels of mode 0x13 */
#define SCREEN_HEIGHT       200       /* height in pixels of mode 0x13 */
#define NUM_COLORS          256       /* number of colors in mode 0x13 */

#define sgn(x) ((x<0)?-1:((x>0)?1:0)) /* macro to return the sign of a
                                         number */
typedef unsigned char  byte;
typedef unsigned short word;

byte __far *VGA=(byte __far *)0xA0000000L;        /* this points to video VGA memory. */

/**************************************************************************
 *  set_mode                                                              *
 *     Sets the video mode.                                               *
 **************************************************************************/

void set_mode(byte mode)
{
   // SI, DI, BP, ES and probably DS are to be saved
   // cli and sti are used to make a proper BIOS call from ELKS
   __asm__(
  "push %%si;"
  "push %%di;"
  "push %%bp;"
  "push %%es;"
  "cli;"
  "mov %%ah,0;" 
  "mov %%al,%0;" 
  "int $0x10;"
  "sti;"
  "pop %%es;"
  "pop %%bp;"
  "pop %%di;"
  "pop %%si;"
     : /* no outputs */
     : "r" (mode)
     : ); //list of modified registers
}

/**************************************************************************
 *  plot_pixel                                                            *
 *    Plot a pixel by directly writing to video memory, with no           *
 *    multiplication.                                                     *
 **************************************************************************/

void plot_pixel(int x,int y,byte color)
{
  /*  y*320 = y*256 + y*64 = y*2^8 + y*2^6   */
  VGA[(y<<8)+(y<<6)+x]=color;
}

int main()
{
  set_mode(VGA_256_COLOR_MODE);       /* set the video mode to 256 colors 320 x 200 */
								 
  for (int i=0;i<60;i++)
  	plot_pixel(100+i,100,5);

  for (int i=0;i<60;i++)
        plot_pixel(100,100+i,0xA);

  sleep(3);
  
  set_mode(TEXT_MODE);                /* set the video mode back to text mode. */

  return 0;
}
```
You can adapt code from [David Brackeen's VGA tutorial](https://web.archive.org/web/20260203132612/http://www.brackeen.com/vga/shapes.html) and draw whatever you need on the screen. 

If you are using the native [ELKS' 8086-toolchain](https://github.com/rafael2k/8086-toolchain) then the code must be re-written as described [here](https://github.com/ghaerr/elks/issues/2184#issuecomment-2599414853).

### 3. Using Basic
Reference for Basic commands can be found in Basic's [README](https://github.com/ghaerr/elks/blob/master/elkscmd/basic/README.md). 
Currently two graphics platforms are supported:
* IBM compatible PC, [VGA,EGA,CGA](https://github.com/ghaerr/elks/pull/2443)
* PC98 (Japanese PC-98 computers)

```basic
MODE 0  # text mode
MODE 1  # default graphics (EGA if EGAMODE in environment, otherwise VGA)
MODE 2  # VGA 640x480 16 color
MODE 3  # EGA 640x350 16 color
MODE 4  # CGA 320x200 4 color
MODE n  # BIOS mode number n (decimal). This mode doesn't support CLS and also positions 0,0 at top left
```
PC-98 BASIC only supports a single graphics resolution, which is the same using MODE n: 0=text, any n=graphics.

Here are some sample codes to draw lines:  
* `MODE 1` changes the display to graphics mode and `MODE 0` gets back to the text mode
* `COLOR` can set the foreground color (0-3) in the first parameter 
* the second parameter is reserved for the background color, but currently it is not supported

```basic
10 MODE 1
20 COLOR 1,0
30 PLOT 100,50
40 DRAW 200,50
50 DRAW 200,100
60 DRAW 100,100
70 DRAW 100,50
80 COLOR 2,0
90 PLOT 150,150
100 DRAW 100,100
110 PLOT 150,150
120 DRAW 200,100
130 INPUT A$
140 MODE 0
```
![house](https://github.com/user-attachments/assets/471cf556-66b7-495a-961c-87fd373c0757)

You can also have a look at examples such as [snakecga.bas](https://github.com/ghaerr/elks/blob/master/elkscmd/basic/snakecga.bas).

### 4. Using Lua
Lua has been ported to ELKS in https://github.com/rafael2k/lua/. Additional VGA graphics functions have been added to Lua ELKS such as `plot_pixel()` and `plot_line()`. Check the `drawcube.lua` script that displays a rotating 3D cube. You can also compile Lua 5.1 with Nano-X support instead of VGA and run the same `drawcube.lua` under Nano-X:

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/c5013f16-cf97-412a-a72b-256a83c3550e" />

To switch from VGA to Nano-x you need to set these variables` USE_NANOX_BACKEND=1`, `NANOX_DIR=/root/microwindows/src` and recompile. Currently Nano-X support in Lua works best with Lua 5.1.

## Discussion
More on programming games for ELKS is [here](https://github.com/ghaerr/elks/issues/871).

