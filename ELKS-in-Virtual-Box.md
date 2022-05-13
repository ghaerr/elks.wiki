You need to convert the raw hdd .bin images to the virtual box format .vdi:

`VBoxManage.exe convertfromraw --format VDI "d:\temp\hdd.bin" "d:\temp\hdd_vb.vdi"`

In Virtual Box create a new virtual machine for Linux and kernel 2.2. Attach the newly created drive as hdd. You will be able to boot into ELKS.

Be aware that Ethernet networking is not available when running in VirtualBox, which doesn't emulate the ne2k interface.