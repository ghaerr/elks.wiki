The XMS memory is the one after the first 1024 + 64 KB of memory and usually available only on 286 and above. XMS can be used for disk buffers and/or RAM drive.

## Boot options
* Set `xms=on` in /bootopts to enable XMS memory access

ELKS XMS support is totally automatic when `xms=on` is set, and the proper mode of operation, i.e. unreal mode (for 80386+) or LOADALL (for 80286) is used. To force INT 15 on real hardware, use `xms=int15`.

## Configure RAM disk 

```
ramdisk /dev/ssd make 3072 #map /dev/ssd as a RAM disk with size 3MB
mkfs /dev/ssd 3072 #create minix filesystem
mount /dev/ssd /mnt
df /dev/ssd
...
umount /dev/ssd
ramdisk /dev/ssd kill #do not use /dev/ssd as RAM disk 
```





















