One way to install ELKS on physical media is to use the HD images.
Let's take hd32mbr-fat.img. This is a fat image with MBR. 

The procedure is:
- write the image to physical media
- boot from floppy and adjust CHS

Example writing to micro SD card from Windows:
- you use the dd command for Windows. First list your drives with `dd --list`. Find the ID of your drive. It should be something like `\\?\Device\HarddiskVolume66` and marked as "removeable media". Then use the command: `dd if=.\hd.img of=\\?\Device\HarddiskVolume59 bs=1024 --size --progress`. If you see an error then format the drive as fat32 and remove the assign drive letter and try again. Next connect your physical media to your computer
- Boot ELKS from floppy. You need to set the geometry of the image you have written to the correct one. This is done with the `makeboot `command. Execute the command: `makeboot /dev/hda1`
- reboot 
You should have a bootable ELKS installation from your hard drive.
