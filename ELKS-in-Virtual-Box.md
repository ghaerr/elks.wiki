You need to convert the raw hdd .bin images to the virtual box format .vdi:

`VBoxManage.exe convertfromraw --format VDI "d:\temp\hdd.bin" "d:\temp\hdd_vb.vdi"`

Create a new virtual machine for Linux and kernel 2.2. Attach the newly created drive.