The `cfa` driver is both a standard ATA driver and an XT IDE driver. If you are using an emulator then you need to know which version of XTIDE is emulated. Observe the messages related to cfa while ELKS boots.

```
/* hardware controller access modes, override using xtide= in /bootopts */
#define MODE_ATA        0       /* standard - ATA at ports 0x1F0/0x3F6 */
#define MODE_XTIDEv1    1       /* XTIDE rev1 - ATA at ports 0x300/0x30E, 8-bit I/O */
#define MODE_XTIDEv2    2       /* XTIDE rev2 - XTIDE v1 with registers a0/a3 swapped */
#define MODE_XTCF       3       /* XTCF - XTIDE v1 w/regs << 1 at ports 0x300/0x31C */
```

Modes are set in `/bootopts`. Mode 0 is for any standard ATA IDE hard drive - a physical IDE disk on a 286/386 with built-in IDE controller. Mode 3 is for the version of XT IDE with built-in compact flash card reader. Modes 1 and 2 are for XT IDE cards that expose an IDE HDD header. On this header you can attach a real IDE disk or an IDE to sdcard converter.

Once you select the correct XTIDE you need to:
```
disable=hda
root=cfa
```
This will disable the BIOS hda driver and set your root partition to work with the CFA driver. Disabling is needed to avoid interference between drivers. If you make a mistake you won't be able to complete the boot process.

More info on `disable`: https://github.com/ghaerr/elks/pull/2364