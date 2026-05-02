# Graphics support

The Nano-X screen driver is built for VGA or EGA cards. If "EGAMODE=1" is set in the environment, it will assume EGA and run in 640x350 resolution, otherwise it will assume VGA resolution and use 640x480.

Nano-X can be built to use CGA, which was done with some experimentation for IBM PC using a special driver. There is no CGA support for IBM PC using the standard build. The PC98 version of Nano-X uses a driver specific for PC98 and runs in 640x400 resolution. More info on CGA is [available here](https://github.com/ghaerr/elks/discussions/1939#discussioncomment-10235745). And as Tandy graphics is an extension of CGA it could work on Tandy as well.

# Mouse support
You can use either a COM mouse or a PS2 mouse. PS2 mouse support is recent, you need the latest ELKS and Nano-X builds. PS2 mouse is set with `export MOUSE_TYPE=ps2`. For COM mouse you need to have the serial COM mouse on ttyS0 on real hardware, but ttyS1 on QEMU or when QEMU=1 is set in the environment. Nano-x does not start if mouse is not detected. If the mouse port is incorrect then you might get a silent exit where the error message is hidden. If you configure a mouse on COM1 in your emulator then this corresponds to `export MOUSE_PORT=/dev/ttyS0` in ELKS. You can also set the MOUSE_PORT and MOUSE_TYPE in /bootopts file. Check [Troubleshooting](https://github.com/ghaerr/elks/wiki/Nano%E2%80%90X#troubleshooting) below.

# Compilation
Clone: `https://github.com/ghaerr/microwindows`

Go to ELKS' root folder. Type: `. ./env.sh`

Go to `microwindows/src` and type: `make -f Makefile.elks`

Binaries from: `bin/nano-X` will be automatically copied to `/root/elks/elkscmd/rootfs_template/bin`. This means that once you build a new ELKS image the Nano-X binaries will be in ELKS' /bin.

Configuration for ELKS is available in: `microwindows/src/Configs/config.elks`

If there is a problem, perform clean:
```
$ make clean
$ make -f Makefile.elks clean
```

# Usage

Any client application checks to see if the Nano-X server is already running, by checking the existence of the shared named socket at `/tmp/nxsock`. If it doesn't exist, then it fork/execs bin/nano-x to start the server, then connects to it via the named socket. After the nano-X server is running, then subsequent applications do the same check but don't start the server because they see it is already running, and just connect to it to start sending graphics commands.

A graphical desktop environment for ELKS called [NXDSKTOP](https://github.com/toncho11/microwindows) can be started with `nxdsktop`. Another desktop app exists called `nxstart`. Both allow starting other Nano-X applications. Use CTRL+A to exit.

# Troubleshooting
Error messages are sometimes hidden - they are printed, but Nano-X switches quickly to graphics mode and hides them. Incorrect mouse port is usually the main problem.

If Nano-x does not start:

* use `export MOUSE_PORT=none` to disable the mouse temporally and only test if Nano-X can access video memory, change video modes, etc.
* try BOTH `export MOUSE_PORT=/dev/ttyS0` and `export MOUSE_PORT=/dev/ttyS1` for COM mouse
* try export `MOUSE_TYPE=ps2` if your emulator suuports PS2 mouse, [copy86](https://copy.sh/v86) does
* there is a `mouse` program in ELKS. It also checks for MOUSE_PORT variable. Start it, move the mouse. Test both `export MOUSE_PORT=/dev/ttyS0` and `export MOUSE_PORT=/dev/ttyS1` with `mouse`.
* remove the `/tmp/nxsock` if you get "Cannot connect to Nano-X". It indicates that the nano-x is already running and it does not need to be started again (which might be false in you case). Use `rm /tmp/nxsock`.
* by default target display is VGA. If you see a black screen, it might mean that you are writing at A000H, but there is no video memory at this address on your computer. Other display drivers do exist.
* Maybe you do not have unix sockets enabled in ELKS' kernel (enabled by default)

It is possible that your mouse port is incorrect and you get a silent exit which will also leave the `/tmp/nxsock` the first time you try. Once you select the correct mouse port then the left `/tmp/nxsock` will still prevent you from starting - meaning that you need to fix both problems. 

# Notes

* The size of the cursor and its implementation do affect overall performance as discussed [here](https://github.com/ghaerr/microwindows/pull/141).
