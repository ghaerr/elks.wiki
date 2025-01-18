There is currently an optimized port of Doom 1 that runs on 8088. [Doom](https://github.com/FrenkelS/elksdoom) uses direct VGA programming as explained below. Playing the game requires some configuration explained [here](https://github.com/ghaerr/elks/wiki/Increase-available-memory). A bootable downloadable image ELKS + DOOM can be found [here](https://github.com/FrenkelS/elksdoom/issues/2#issuecomment-2331922934).

## Supported graphics modes
* VGA
* CGA (potentially [Tandy's TGA as well](https://github.com/ghaerr/elks/issues/1994#issuecomment-2332152947))
* PC98 (Japanese PC-98 computers)

For the CGA you need to also recompile the x-nano apps with the CGA driver enabled (instead of the default VGA). This is done by unsetting the CONFIG_HW_VGA in your .config. CGA mode means that the IBM 5153 monitor should be supported when used with [suitable CGA card](https://github.com/ghaerr/elks/discussions/1940#discussioncomment-10423727).

## Supported compilers
* ia16-gcc - only small and (experimental) medium model
* Open Watcom - all memory models (compiles [Doom](https://github.com/FrenkelS/elksdoom))

## Several text (ASCII art) based games are available for ELKS
* [ELKSmoria](https://github.com/tyama501/ELKSmoria) port of Moria 1983
* [ELKSAdvent](https://github.com/ghaerr/elks/tree/master/elkscmd/advent/advent.c) port of [Advent](https://en.wikipedia.org/wiki/Colossal_Cave_Adventure) 
* [ttytetris](https://github.com/ghaerr/elks/tree/master/elkscmd/tui/ttytetris.c)
* [ttypong](https://github.com/ghaerr/elks/tree/master/elkscmd/tui/ttypong.c)
* [Ascii Invaders](https://github.com/ghaerr/elks/blob/master/elkscmd/tui/invaders.c)

## There are 3 ways you can program graphical games for ELKS

### 1. Using x-nano
There are several VGA demos based on [X-nano](https://github.com/ghaerr/microwindows) shipped with ELKS. There are at least two games available:
  * nxtetris
  * landmine

More code samples are available in: /elkscmd/nano-X/demos

If the nxlandmine is compiled with the CGA driver enabled (VGA disabled), you need to execute `export MONOMODE` (sets the MONOMODE environment variable). For nxtetris, unsetting this variable gets better graphics.  

### 2. Using direct access to the VGA memory
This method used by [Doom](https://github.com/FrenkelS/elksdoom). The following code switches to VGA mode 0x13, draws two lines, waits 3 seconds and then it switches back to text mode. It can be compiled with `../cross/bin/ia16-elf-gcc ./vgatest.c -o vgatest -melks-libc -mcmodel=small`. Start it with `./vgatest`. It uses the ia16-elf-gcc compiler used to compile the entire ELKS project. 

```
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
You can adapt code from [David Brackeen's VGA tutorial](http://www.brackeen.com/vga/shapes.html) and draw whatever you need on the screen. 

If you are using the native [ELKS' 8086-toolchain](https://github.com/rafael2k/8086-toolchain) then the code must be re-written as:

`#define VGA_256_COLOR_MODE  0x13      /* use to set 256-color mode. */`
`#define TEXT_MODE           0x03      /* use to set 80x25 text mode. */`

`#define SCREEN_WIDTH        320       /* width in pixels of mode 0x13 */`
`#define SCREEN_HEIGHT       200       /* height in pixels of mode 0x13 */`
`#define NUM_COLORS          256       /* number of colors in mode 0x13 */`

`unsigned int sleep(unsigned int seconds);`

`/**************************************************************************`
 `*  set_mode                                                              *`
 `*     Sets the video mode.                                               *`
 `**************************************************************************/`

`void set_mode(int mode)`
`{`
    `asm(`
        `"push   si\n"`
        `"push   di\n"`
        `"push   ds\n"`
        `"push   es\n"`
        `"mov    ax,[bp+4]\n"    /* AH=0, AL=mode */`
        `"int    0x10\n"`
        `"pop    es\n"`
        `"pop    ds\n"`
        `"pop    di\n"`
        `"pop    si\n"`
    `);`
`}`

`/**************************************************************************`
 `*  plot_pixel                                                            *`
 `*    Plot a pixel by directly writing to video memory, with no           *`
 `*    multiplication.                                                     *`
 `**************************************************************************/`

`void writevid(unsigned int offset, unsigned int val)`
`{`
    `asm(`
        `"push   ds\n"`
        `"push   bx\n"`
        `"mov    ax,#0xA000\n"`
        `"mov    ds,ax\n"`
        `"mov    bx,[bp+4]\n"    /* offset */`
        `"mov    al,[bp+6]\n"    /* val */`
        `"mov    [bx],al\n"`
        `"pop    bx\n"`
        `"pop    ds\n"`
    `);`
`}`

`void plot_pixel(int x,int y,unsigned int color)`
`{`
     `/*  y*320 = y*256 + y*64 = y*2^8 + y*2^6   */`
    `int offset = (y<<8)+(y<<6)+x;`
    `writevid(offset, color);`
`}`

`int main()`
`{`
  `set_mode(VGA_256_COLOR_MODE);       /* set the video mode to 256 colors 320 x 200 */`
								 
  `for (int i=0;i<60;i++)`
  	`plot_pixel(100+i,100,5);`

  `for (int i=0;i<60;i++)`
        `plot_pixel(100,100+i,0xA);`

  `sleep(3);`
  
  `set_mode(TEXT_MODE);                /* set the video mode back to text mode. */`

  `return 0;`
`}`

### 3. Using Basic 
Currently two platforms are supported:
* CGA / IBM PC
* PC98 (Japanese PC-98 computers)

As VGA supports CGA graphics, you will be able to draw on a VGA monitor on an IBM PC. Here are some sample codes to draw lines in CGA mode.  
* MODE 1 gets to the graphic mode and MODE 0 gets back to the text mode.  
* COLOR can set the foreground color (0-3) in the first parameter.  
* the second parameter is reserved for the background color, but currently it is not supported.  

```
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

Reference for other Basic commands can be found in Basic's [README](https://github.com/ghaerr/elks/blob/master/elkscmd/basic/README.md). You can also have a look at [snakecga.bas](https://github.com/ghaerr/elks/blob/master/elkscmd/basic/snakecga.bas) port.

## Discussion
More on programming games for ELKS is here: https://github.com/ghaerr/elks/issues/871

