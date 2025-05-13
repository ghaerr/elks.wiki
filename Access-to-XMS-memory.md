The XMS memory is the one after the first 1024 + 64 KB of memory and usually available only on 286 and above.

## Boot options
* Set `xms=on` in /bootopts to enable XMS memory access
* `xms=int15` - forces the use of XMS using the INT 15 (required on some platforms)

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





















