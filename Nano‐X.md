# Graphics support
In general Nano-X requires VGA support to be enabled in the kernel compilation: `CONFIG_HW_VGA=y`. But CGA support is [known to work](https://github.com/ghaerr/elks/discussions/1939#discussioncomment-10235745). And as Tandy graphics is an extension of CGA it should work on Tandy as well.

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

A desktop app exists called `nxstart`. It creates a graphical desktop with a menu that allows you to start other Nano-X applications. You need to have a serial COM mouse available in either real hardware or an emulator.

# Screenshots

![alt](https://private-user-images.githubusercontent.com/11985637/500313646-52b7bd7d-9c6e-4120-8d65-22269f6c51f9.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1MDE4MDQsIm5iZiI6MTc2MTUwMTUwNCwicGF0aCI6Ii8xMTk4NTYzNy81MDAzMTM2NDYtNTJiN2JkN2QtOWM2ZS00MTIwLThkNjUtMjIyNjlmNmM1MWY5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMjYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDI2VDE3NTgyNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPThhZDhlY2IzNGE3MGNkZTdmYTZlNWU1OWI2MWE1YzljYzQ2NWRmYzhiNzAwMGJlZWI3MDljZGFjMDhhNjdhZGYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.nIAiyS0DfnWTg4wRo0xJmkAtDQL8TUcH7ANVc_mfLoE)

