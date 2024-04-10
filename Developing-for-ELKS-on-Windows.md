You can clone and compile ELKS inside WSL2 (Windows Subsystem for Linux). It works perfectly.

## Compile
Example: `../cross/bin/ia16-elf-gcc ./vgatest.c -o vgatest -melks-libc -mcmodel=small`

## Edit source code
### Mode 1
You can do the compilation inside WSL2 and access your C files with your favorite Windows editor by using: `\\wsl.localhost\`.

### Mode 2
Using VS Code with WSL2 plugin

### Mode 3 
Using MS Visual Studio with remote execution plugin through SSH.

## Execute

After compilation you can use the following script that will take a newly created 1440-fat ELKS image, mount it, copy your executable (vgatest), unmount it and store it to `c:\Temp`. 

`rm /mnt/c/Temp/fd1440-fat.img`
`sudo mount -t vfat ../image/fd1440-fat.img /mnt/elksimage`
`sudo cp vgatest /mnt/elksimage/`
`sudo umount /mnt/elksimage`
`cp ../image/fd1440-fat.img /mnt/c/Temp`

Next you can either use qemu or write the image to a floppy.


