One way to install ELKS on physical media is to use the HD images.
Let's take hd32mbr-fat.img. This is a fat image with MBR. 

The procedure is:
- write the image to physical media (your hard drive or hard drive emulator)
- boot from floppy and adjust CHS

Example writing to micro SD card from Windows:
- You can use the [dd command](http://www.chrysocome.net/dd) for Windows. First list your drives with `dd --list`. Find the ID of your drive. It should be something like `\\?\Device\HarddiskVolume66` and marked as "removeable media". Then use the command: `dd if=.\hd32mbr-fat.img of=\\?\Device\HarddiskVolume59 bs=1024 --size --progress`. If you see an error then first format the drive as fat32 and remove the assign drive letter and try again. Next connect your physical media to your computer
- Boot ELKS from floppy with your physical hard drive attached. You need to set the geometry CHS of the image you have had written to the correct one. This is done with the `makeboot `command. Execute the command: `makeboot /dev/hda1`
- `reboot `
You should have a bootable ELKS installation from your hard drive.
