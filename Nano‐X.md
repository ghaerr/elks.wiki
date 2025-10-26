# Graphics support
In general Nano-X requires VGA support to be enabled in the kernel compilation: `CONFIG_HW_VGA=y`. But CGA support is [known to work](https://github.com/ghaerr/elks/discussions/1939#discussioncomment-10235745). And as Tandy graphics is an extension of CGA it should work on Tandy as well.

# Compilation

Go to ELKS' root folder. Type: `. ./env.sh`

Go to `microwindows/src` and type: `make -f Makefile.elks`

Binaries from: `bin/nano-X` will be automatically copied to `/root/elks/elkscmd/rootfs_template/bin`. This means that once you build a new ELKS image the Nano-X binaries will be in ELKS' /bin.

If there is a problem, perform clean:
```
$ make clean
$ make -f Makefile.elks clean
```

# Usage

A desktop app exists called `nxstart`. It creates a graphical desktop a menu that allows you to start other Nano-X applications. You need to have a serial com mouse available in either real hardware or emulator.

