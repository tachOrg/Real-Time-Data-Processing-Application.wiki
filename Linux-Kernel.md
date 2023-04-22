The Kernel is a program
* Often with a name like `vmlinuz-<KERNEL-VERSION>`
* Loaded with a boot loader called GRUB
* Has command line params

Which Kernel I have booted on?
`$ uname -r`

Size of kernel
`$ ls -l vmlinuz-<KERNEL-VERSION>`

## The Software Layers to and from Hardware

* Application call functions in libraries. Some of these functions invoke kernel system calls.
* Some system calls interact with hardware

### Commands for hardware info

* `lshw` and `lspci`
* `lsusb` and `lsbk`
* `lscpu` and `lsdev`

### Commands for hardware control and config

* `hdparm`
* `inb` and `outb`
* `setpci`

### System calls
* functions implemented by the kernel and meant to be called from user space
* There are about 300
* They are called through the standard library (e.g. `libc`)
* Standard library uses architecture dependent means to invoke the system call mechanism
* 