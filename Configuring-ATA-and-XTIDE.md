The `/dev/cfa` driver is both a standard direct ATA driver and a driver for the XT-IDE ISA card. The `cfa` direct driver should be faster than the `hda` driver because it skips the BIOS' HDD routines. If you are using an emulator then you need to know which version of XTIDE is emulated. 

Using the `cfa` driver requires setting an exact operational mode. Four modes have been defined + an automatic default mode.

Observe the cf: kernel boot messages for details. Boot from floppy and ensure the ATA CF driver is working correctly by reconfiguring in `/bootopts` the `xtide=` variable between boots until a `mount /dev/cfa1` is successful. After that works, add `root=cfa1` in `/bootopts` and ELKS should boot using the `cfa` driver.

If `xtide=` is not set in `/bootopts`, the `cfa` driver will default to XTCF mode 3 if the system is 8086/8088 based, otherwise standard ATA mode 0. You still need to set the `root=/dev/cfa1`.

```
/* hardware controller access modes, override using xtide= in /bootopts */
xtide=0    standard ATA (default for PC/AT (80286+) systems), ATA at ports 0x300/0x30E, 8-bit I/O
xtide=1    XTIDE rev 1 (before 2012), ATA at ports 0x300/0x30E, 8-bit I/O
xtide=2    XTIDE rev 2 (now standard for XTIDE), XTIDE v1 with registers a0/a3 swapped
xtide=3    XTCF (automatically set for 8088/8086 systems)
```

Modes are set in `/bootopts` with `edit`. Mode 0 is for any standard ATA IDE hard drive - usually a physical IDE disk on a 286/386 with built-in IDE controller. Mode 3 is for the version of XT IDE with built-in compact flash card reader. Modes 0 and 3 are currently the only ones tested. Mode 1 is probably obsolete, so use mode 2 if your card is an XTIDE without built-in CF card reader. 

```
disable=hda
```
This will disable the BIOS hda driver. Good if you decide to use only the cfa driver.

```
disable=cfa
```
This will disable the cfa driver. Good if you want to skip the 3 seconds of ATA probing during boot when using the hda driver.

Here is an example. The https://copy.sh/v86 emulator provides a standard ATA hard drive, so the configuration is:
```
xtide=0
disable=hda
root=cfa1
```

Extras: to boot from direct floppy, use root=df0 in /bootopts.