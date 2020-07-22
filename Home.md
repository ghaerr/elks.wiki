The ELKS Wiki (under construction).

## How to use ELKS

1. [Binaries](#Binaries)
    - [Images]()
2. [Building](##Building)
    - [Toolchain]()
    - [Configuration Options]()
3. [Booting](##Booting)
    - [Boot Options]()
    - [Serial Console]()
    - [QEMU]()
    - [Hard Drives]()
4. [Logins](##Logins)
    - [Switching run levels]()
    - [Initial startup run level]()
    - [Single user run levels 1-2]()
    - [Multi user, multi console run levels 3-6]()
    - [Login device management]()
    - [sh vs sash]()
5. [Serial Connectivity](#Serial-Connectivity)
    - [Logins]()
    - [Mouse]()
6. [Networking](#Networking)
    - [Ethernet]()
    - [SLIP]()
    - [Starting networking with net start]()
    - [ktcp Options]()
    - [Netstat / Arp]()
7. [Processes and Memory](#Processes-and-Memory)
   - [ps]()
   - [meminfo]()
   - [chmem]()
8. [Filesystems](#Filesystems)
   - [Minix native filesystem]()
   - [FAT MSDOS compatible filesystem]()
   - [Hard disk partitions]()
9. [Useful Commands](#Useful-Commands)

### Binaries

### Building

### Booting

### Logins

ELKS supports single-user operation, as well as allowing multiple logins over the serial ports as well as virtual consoles.
Virtual consoles all run on the main system display and can be switched between by using the ALT-Fnkey keyboard sequence, for instance ALT-F2 will switch to virtual console 2, which will have another login, if running in a multiuser run level.

Each mode of operation is called a run level and is assigned a number from 1 through 6, and the file `/etc/inittab` specifies which serial port or virtual console should be used for the login, along with some other parameters. The ELKS run levels are:

Run Level | Description | Device(s)
-- | -- | --
1 | Single User Console | tty1 only
2 | Single User Serial | ttyS0 only
3 | Multiuser Console and Serial | tty1,ttyS0
4 | Multiuser Serial | ttyS0,ttyS1
5 | Multiuser Console | tty1,tty2,tty3
6 | Multiuser All | tty1,tty2,tty3,ttyS0,ttyS1

#### Switching run levels

The system can be switched to a new run level by specifying the new run level to init, e.g. `init 3` will switch to multiuser serial.


#### Initial startup run level

The first line in the file /etc/inittab specifies the boot run level. By default, it is set to single user console (run level 1):

    id:1:initdefault:

#### Login Device Management

Additional lines in /etc/inittab specify which commands to run for a series of run levels. For instance, the following line specifies to run `/bin/getty` (the program that prints 'login:') on /dev/ttyS1 at 9600 baud, for run levels 4 and 6:

    s1:46:respawn:/bin/getty /dev/ttyS1 9600

#### sh vs sash shells

Two shells are available on ELKS. The standard shell `sh` is used when logging in as 'root', and provides a BASH-compatible scripting shell with modern capabilities including line editing using the arrow keys and TAB command completion. An alternative shell, `sash` (Stand Alone Shell), is provided for smaller-footprint use and is available when logging in as 'toor'. The file /etc/passwd specifies which shell to run based on login name.


### Serial-Connectivity

### Networking

### Processes-and-Memory

### Filesystems

### Useful-Commands

