# Graphics support

The Nano-X screen driver is built for VGA or EGA cards. If "EGAMODE=1" is set in the environment, it will assume EGA and run in 640x350 resolution, otherwise it will assume VGA resolution and use 640x480.

Nano-X can be built to use CGA, which was done with some experimentation for IBM PC using a special driver. There is no CGA support for IBM PC using the standard build. The PC98 version of Nano-X uses a driver specific for PC98 and runs in 640x400 resolution. More info on CGA [available here](https://github.com/ghaerr/elks/discussions/1939#discussioncomment-10235745). And as Tandy graphics is an extension of CGA it could work on Tandy as well.

# Compilation
Clone: `https://github.com/ghaerr/microwindows`

Go to ELKS' root folder. Type: `. ./env.sh`

Go to `microwindows/src` and type: `make -f Makefile.elks`

Binaries from: `bin/nano-X` will be automatically copied to `/root/elks/elkscmd/rootfs_template/bin`. This means that once you build a new ELKS image the Nano-X binaries will be in ELKS' /bin.

If there is a problem, perform clean:
```
$ make clean
$ make -f Makefile.elks clean
```

# Usage

Any client application checks to see if the Nano-X server is running, by checking the existence of the shared named socket at /tmp/nxsock. If it doesn't exist, then it fork/execs bin/nano-x to start the server, then connects to it via the named socket. After the nano-X server is running, then subsequent applications do the same check but don't start the server because they see it is already running, and just connect to it to start sending graphics commands.

A desktop app exists called `nxstart`. It creates a graphical desktop with a window manager and a menu that allows you to start other Nano-X applications. You need to have a serial COM mouse available in either real hardware or an emulator.

# Screenshots

![alt](https://private-user-images.githubusercontent.com/11985637/500313646-52b7bd7d-9c6e-4120-8d65-22269f6c51f9.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1MDE4MDQsIm5iZiI6MTc2MTUwMTUwNCwicGF0aCI6Ii8xMTk4NTYzNy81MDAzMTM2NDYtNTJiN2JkN2QtOWM2ZS00MTIwLThkNjUtMjIyNjlmNmM1MWY5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMjYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDI2VDE3NTgyNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPThhZDhlY2IzNGE3MGNkZTdmYTZlNWU1OWI2MWE1YzljYzQ2NWRmYzhiNzAwMGJlZWI3MDljZGFjMDhhNjdhZGYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.nIAiyS0DfnWTg4wRo0xJmkAtDQL8TUcH7ANVc_mfLoE)

