The `cfa` driver is both a standard ATA driver and a driver for the XT-IDE ISA card. The `cfa` driver should be faster than the `hda` driver because it skips the BIOS' HDD routines. If you are using an emulator then you need to know which version of XTIDE is emulated. Observe the messages related to cfa while ELKS boots.

```
/* hardware controller access modes, override using xtide= in /bootopts */
xtide=0    standard ATA (default for PC/AT (80286+) systems), ATA at ports 0x300/0x30E, 8-bit I/O
xtide=1    XTIDE rev 1 (before 2012), ATA at ports 0x300/0x30E, 8-bit I/O
xtide=2    XTIDE rev 2 (now standard for XTIDE), XTIDE v1 with registers a0/a3 swapped
xtide=3    XTCF (automatically set for 8088/8086 systems)
```

Modes are set in `/bootopts` with `edit`. Mode 0 is for any standard ATA IDE hard drive - a physical IDE disk on a 286/386 with built-in IDE controller. Mode 3 is for the version of XT IDE with built-in compact flash card reader. Modes 1 and 2 are usually for XT IDE cards that expose an IDE HDD header. On this header you can attach a real IDE disk or an IDE to sdcard converter.

Once you select the correct XTIDE you need to:
```
disable=hda
root=cfa1
```
This will disable the BIOS hda driver and set your root partition to work with the CFA driver. Disabling is needed to avoid interference between drivers. If you make a mistake you won't be able to complete the boot process.

86box seems to implement XTIDE v1. 

The https://copy.sh/v86 emulator provides a standard ATA hard drive, so the configuration is:
```
xtide=0
disable=hda
root=cfa1
```

More info on XTIDE v1 vs v2 is available here: https://github.com/86Box/86Box/discussions/5797

More info on `disable`: https://github.com/ghaerr/elks/pull/2364

Extras: to boot from direct floppy, use root=df0 in /bootopts.